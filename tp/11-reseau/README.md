# TP 11 – Réseau et exposition avancée

| Durée | Branche | Correction |
|-------|---------|------------|
| 75 min (13h45 – 15h00) | `tp-11-reseau` | `solutions/11-reseau/` (`README.md` et `k8s/reseau/`) |

## L'incident

> Vendredi, 9h. Le groupement de 40 études signe enfin, avec deux conditions : un vrai nom (`huiteo.lab`) en HTTPS, plus de `:30080` ni d'adresse IP. Et Karim voudrait montrer la nouvelle version du site (1.1) à 10 % des visiteurs avant de la livrer à tous. Avec un NodePort par application, ni l'un ni l'autre n'est possible.

> **Où taper les commandes** : toutes les commandes se tapent dans le terminal de **`client`**. Quand une commande doit agir sur un autre nœud, elle commence par `ssh formation@<nœud>` : la commande entre apostrophes s'exécute là-bas, le résultat s'affiche ici, et vous restez sur `client`.

## Objectifs

- Comprendre comment un pod trouve un Service : DNS du cluster, variables d'environnement, IP des pods.
- Publier le site par un nom d'hôte avec un Ingress, et terminer le TLS.
- Voir une limite de l'API Ingress et la dépasser avec Gateway API : une route pondérée 90 / 10.

## Point de départ

> **Rappel** : `kubectl apply -R -f k8s/` applique `k8s/` et ses sous-dossiers ; `rollout status` attend que l'API soit prête.

> **À savoir – ce qu'on relit avant l'`apply`** : dans `k8s/30-front.yaml` (affiché à partir du séparateur `---` par le `sed`), le Service `front` en `NodePort` `30080`, le port que le groupement ne veut plus voir, et son `port: 8080`, que l'Ingress visera. Dans `k8s/securite/20-networkpolicies.yaml`, les quatre Network Policies du TP 10 : tout est fermé (`refus-par-defaut`) sauf le port `8080` des pods `tier: front`, ouvert à tous (`front-ouvert`, sans `from:`), l'API ouverte au seul site (`api-depuis-front`) et la base à la seule API (`postgres-depuis-api`).

> **À savoir – Traefik, ses classes et `/etc/hosts`** : Traefik est le reverse proxy du lab, la porte d'entrée unique du cluster, joignable par un Service LoadBalancer en `10.10.0.200`. L'IngressClass et la GatewayClass `traefik` (objets globaux, sans `-n`) le désignent pour les règles Ingress (partie B) et Gateway API (partie C). Aucun DNS public ne connaît `huiteo.lab` : c'est une ligne de `/etc/hosts` qui envoie ce nom vers Traefik.

**Pourquoi :** vous repartez de l'état corrigé du TP 10 (Huiteo sécurisé : RBAC, Network Policies), vous relisez les deux fichiers qui comptent pour ce TP, puis vous vérifiez que les deux briques du jour sont là : Traefik avec son adresse externe, et le nom `huiteo.lab` connu de votre poste.

```bash
# Se placer dans le dépôt de travail
cd ~/huiteo
# Récupérer les branches à jour depuis le dépôt distant
git fetch
# Mettre de côté vos modifications locales (fichiers non suivis compris) pour changer de branche proprement
git stash -u
# Passer sur la branche du TP 11
git checkout tp-11-reseau
# Lister les fichiers de l'état de départ : k8s/ et son sous-dossier securite/
ls k8s/ k8s/securite/
# Lire le Service front (la partie du fichier après le séparateur ---)
sed -n '/^---/,$p' k8s/30-front.yaml
# Lire les Network Policies du TP 10, lignes numérotées
cat -n k8s/securite/20-networkpolicies.yaml
# Appliquer tout le dossier k8s/ et ses sous-dossiers : l'état de départ du TP
kubectl apply -R -f k8s/
# Attendre que l'API soit entièrement déployée avant de commencer
kubectl -n huiteo rollout status deployment api
# Vérifier que Traefik a bien reçu son adresse externe 10.10.0.200
kubectl -n traefik get service traefik
# Vérifier que les classes Ingress et Gateway « traefik » existent
kubectl get ingressclass,gatewayclass
# Vérifier que le poste sait que huiteo.lab et beta.huiteo.lab pointent vers Traefik
grep huiteo.lab /etc/hosts
```

**Attendu :** pas encore de dossier `k8s/reseau/` ; le Service `front` en `NodePort` `30080` ; quatre NetworkPolicy ; des `unchanged` et `deployment "api" successfully rolled out` ; le Service `traefik` en `LoadBalancer` avec `EXTERNAL-IP` `10.10.0.200` (ports `80` et `443`) ; l'IngressClass et la GatewayClass `traefik` (`ACCEPTED True`) ; la ligne `10.10.0.200 huiteo.lab beta.huiteo.lab`.

**Ce que ça montre :** Huiteo n'est encore exposé que par des NodePort, derrière les règles réseau du TP 10. Traefik est prêt à servir de contrôleur Ingress et Gateway API sur une seule adresse, `10.10.0.200`, et votre poste envoie déjà `huiteo.lab` et `beta.huiteo.lab` vers elle.

## Partie A – Le réseau du cluster et la découverte de services (15 min)

### A1. Trois réseaux d'adresses

> **À savoir – CNI et kube-proxy** : chaque pod reçoit une IP donnée par le CNI (ici Calico, une plage par nœud). Un Service reçoit une IP virtuelle stable (`CLUSTER-IP`) que kube-proxy traduit vers l'un de ses pods ; un Service headless (`CLUSTER-IP` à `None`, comme `postgres-headless`) n'en a pas. Le `awk` ne garde que les colonnes utiles ; le nœud `control-plane` est la machine `client`.

**Pourquoi :** dans un cluster, trois plages d'adresses cohabitent (nœuds, pods, Services). Les repérer aide à comprendre qui parle à qui quand le site appelle l'API.

```bash
# Afficher le nom et l'adresse interne (colonne INTERNAL-IP) de chaque nœud
kubectl get nodes -o wide | awk '{print $1, $6}'
# Afficher le nom, l'IP et le nœud de chaque pod de Huiteo (colonnes choisies, robustes même si un pod a redémarré)
kubectl -n huiteo get pods -o custom-columns=NOM:.metadata.name,IP:.status.podIP,NOEUD:.spec.nodeName
# Afficher les Services de Huiteo et leur IP virtuelle (CLUSTER-IP)
kubectl -n huiteo get services
```

**Attendu :** les nœuds en `10.10.0.10` à `10.10.0.12` ; les pods en `10.244.x.x` avec leur nœud ; les Services avec une `CLUSTER-IP`, sauf `postgres-headless` (`None`).

**Ce que ça montre :** trois plages distinctes : les machines en `10.10.0.x`, les pods en `10.244.x.x` (une sous-plage par nœud, donnée par Calico), les Services sur des IP virtuelles en `10.96.x.x` à `10.111.x.x`.

### A2. Pod vers pod, pod vers Service

> **À savoir – `jsonpath`** : l'API renvoie chaque objet comme un document structuré ; pour plusieurs pods, c'est une liste `items:`, et l'adresse de chaque pod est dans `status.podIP`. `-o jsonpath='{.items[0].status.podIP}'` extrait ce seul champ du premier pod, sans retour à la ligne (l'adresse s'affiche collée à l'invite).

**Pourquoi :** le site (`front`) doit joindre l'API. On vérifie les deux chemins possibles : directement vers l'IP d'un pod, et par le nom du Service, qui est celui qu'utilise réellement le site. On commence par voir où se trouve l'adresse d'un pod dans le document renvoyé par l'API, puis on l'extrait.

```bash
# Voir, dans le document YAML des pods de l'API, la liste (items:), chaque pod (kind: Pod) et son adresse (podIP:)
kubectl -n huiteo get pod -l app=api -o yaml | grep -E '^items:|kind: Pod|podIP:'
# Extraire seulement l'adresse du premier pod de la liste, sans variable, pour voir ce que la commande renvoie
kubectl -n huiteo get pod -l app=api -o jsonpath='{.items[0].status.podIP}'
```

**Attendu :** `items:`, puis trois `kind: Pod` suivis chacun de `podIP: 10.244.x.y` ; enfin une seule adresse, collée devant l'invite.

**Ce que ça montre :** l'adresse d'un pod est un champ précis du document renvoyé par l'API ; `jsonpath` sait l'en extraire seul, prêt à être réutilisé.

> **À savoir – la variable, `exec` et les EndpointSlices** : `IP_API=$( … )` range l'adresse dans une variable de ce terminal, pour la réutiliser sans la recopier. `kubectl exec deployment/front -- wget …` lance l'appel depuis un pod du site, le seul autorisé à joindre l'API (`api-depuis-front`, TP 10). Un Service suit la liste de ses pods prêts dans des objets EndpointSlice.

```bash
# Mémoriser l'IP du premier pod de l'API dans la variable IP_API
IP_API=$(kubectl -n huiteo get pod -l app=api -o jsonpath='{.items[0].status.podIP}')
# Afficher le contenu de la variable
echo $IP_API
# Depuis un pod du site, appeler l'API directement sur l'IP de ce pod
kubectl -n huiteo exec deployment/front -- wget -qO- -T 3 http://$IP_API:8000/healthz
# Depuis un pod du site, appeler l'API par le nom du Service « api »
kubectl -n huiteo exec deployment/front -- wget -qO- -T 3 http://api:8000/healthz
# Afficher la liste des pods (endpoints) vers lesquels le Service « api » répartit le trafic
kubectl -n huiteo get endpointslices -l kubernetes.io/service-name=api
```

**Attendu :** `echo` redonne la même adresse `10.244.x.y` ; les deux `wget` affichent `{"statut":"ok"}` ; l'EndpointSlice de `api` liste le port `8000` et les IP des trois pods.

**Ce que ça montre :** les deux chemins marchent : en direct vers l'IP d'un pod (le CNI route entre nœuds), ou par le nom du Service, que kube-proxy répartit vers les pods listés dans l'EndpointSlice. Seul le nom du Service reste valable quand les pods sont recréés.

### A3. Le DNS du cluster

> **À savoir – CoreDNS et le pod jetable** : CoreDNS, le DNS du cluster (`10.96.0.10`), nomme chaque Service `<service>.<namespace>.svc.cluster.local` ; la ligne `search` de `/etc/resolv.conf` permet d'écrire un nom court. Le pod `dns` (busybox) est supprimé à la fin (`--rm`) ; l'avertissement `PodSecurity` éventuel n'empêche rien.

**Pourquoi :** c'est le DNS du cluster (CoreDNS) qui transforme le nom `api` en adresse. Un pod jetable `busybox` permet de regarder sa configuration et de poser des questions au DNS.

```bash
# Lancer un pod busybox jetable qui affiche sa configuration DNS, résout deux noms complets et montre l'adresse trouvée pour « api »
kubectl -n huiteo run dns --rm -i --restart=Never --image=mirror.gcr.io/library/busybox:1.37 -- \
  sh -c 'cat /etc/resolv.conf; nslookup api.huiteo.svc.cluster.local; nslookup traefik.traefik.svc.cluster.local; ping -c1 -W1 api | head -1'
```

**Attendu :** `search huiteo.svc.cluster.local svc.cluster.local cluster.local`, `nameserver 10.96.0.10`, `options ndots:5` ; une adresse pour chaque `nslookup` ; `PING api (10.x.x.x)` avec la `CLUSTER-IP` de `api` vue en A1 ; `pod "dns" deleted…`. Des lignes `Can't find … No answer` peuvent s'ajouter : c'est la recherche d'une adresse IPv6, qui n'existe pas ici, c'est normal.

**Ce que ça montre :** chaque pod interroge CoreDNS, qui connaît les Services de tous les namespaces sous leur nom complet. Le nom court `api` est complété grâce aux suffixes `search` et donne l'IP virtuelle du Service (le ping lui-même ne reçoit pas de réponse : une IP de Service ne répond pas à ICMP).

**Question 1** – Que contient `search` dans `/etc/resolv.conf` ? Pourquoi `api` suffit-il depuis `huiteo`, et que faut-il écrire depuis un autre namespace ?

### A4. Les variables d'environnement

> **À savoir** : au démarrage d'un pod, Kubernetes ajoute `<NOM>_SERVICE_HOST` et `<NOM>_SERVICE_PORT` pour chaque Service qui existe **déjà** dans son namespace.

**Pourquoi :** Kubernetes injecte aussi, au démarrage de chaque pod, des variables qui donnent l'adresse des Services. On les regarde pour comprendre pourquoi on leur préfère le DNS.

```bash
# Afficher, dans un pod de l'API, les variables qui décrivent les Services postgres et front
kubectl -n huiteo exec deployment/api -- sh -c 'env | grep -E "^(POSTGRES|FRONT)_SERVICE" | sort'
```

**Attendu :** `FRONT_SERVICE_HOST`, `FRONT_SERVICE_PORT=8080`, `POSTGRES_SERVICE_HOST`, `POSTGRES_SERVICE_PORT=5432`, avec les IP vues en A1.

**Ce que ça montre :** le pod connaît l'adresse des Services présents à sa création, figée dans des variables ; c'est l'ancien mécanisme, que le DNS remplace.

**Question 2** – Pourquoi ces variables sont-elles moins fiables que le DNS ?

## Partie B – Ingress et TLS (25 min)

### B1. Le certificat

Un certificat autosigné pour `huiteo.lab`, valable 30 jours, rangé dans un Secret de type TLS :

> **À savoir – certificat et Secret TLS** : en HTTPS, le serveur présente un certificat (« je suis `huiteo.lab` », signé par un émetteur) et garde la clé privée ; un certificat autosigné est signé par sa propre clé, d'où l'avertissement du navigateur. `openssl req -x509 … -nodes` fabrique la clé (sans mot de passe, pour que Traefik la lise) et le certificat ; `kubectl create secret tls` les range dans le Secret `huiteo-tls`, que l'Ingress citera.

**Pourquoi :** le groupement exige HTTPS. Traefik a besoin d'un certificat et de sa clé privée pour `huiteo.lab` ; on les fabrique sur le poste, on relit le certificat, puis on les range dans un Secret du namespace `huiteo`.

```bash
# Créer un dossier pour le certificat (hors du dépôt Git) et s'y placer
mkdir -p ~/tls && cd ~/tls
# Fabriquer une clé privée et un certificat autosigné de 30 jours pour huiteo.lab
openssl req -x509 -newkey rsa:2048 -nodes -days 30 -keyout huiteo.key -out huiteo.crt \
  -subj "/CN=huiteo.lab" -addext "subjectAltName=DNS:huiteo.lab"
# Relire le certificat fabriqué : propriétaire, signataire, dates de validité
openssl x509 -in huiteo.crt -noout -subject -issuer -dates
# Ranger le certificat et la clé dans un Secret de type TLS nommé huiteo-tls
kubectl -n huiteo create secret tls huiteo-tls --cert=huiteo.crt --key=huiteo.key
# Vérifier que le Secret existe et qu'il contient deux données
kubectl -n huiteo get secret huiteo-tls
# Voir le type du Secret et ses deux clés (tailles seulement, pas le contenu)
kubectl -n huiteo describe secret huiteo-tls
# Revenir dans le dépôt
cd ~/huiteo
```

**Attendu :** `subject=CN = huiteo.lab` et `issuer=CN = huiteo.lab`, `notAfter=` dans 30 jours ; `secret/huiteo-tls created` ; le Secret de type `kubernetes.io/tls` avec `DATA` à `2` ; dans le `describe`, `tls.crt:` et `tls.key:` avec leur taille en `bytes`.

**Ce que ça montre :** sujet et émetteur identiques : le certificat est autosigné. Le certificat et sa clé sont maintenant dans le cluster, sous le nom `huiteo-tls`, et pas dans Git : une clé privée n'a rien à y faire.

### B2. L'Ingress

> **À savoir – l'Ingress** : un Ingress est une règle d'entrée HTTP (« tel nom d'hôte et tel chemin vont vers tel Service ») ; il ne reçoit rien lui-même, c'est le contrôleur désigné par `ingressClassName` (ici Traefik) qui l'applique.

**Pourquoi :** on regarde les fichiers fournis avec le TP, on prépare le dossier `k8s/reseau/` qui accueillera les objets réseau de Huiteo, et on y copie le squelette de l'Ingress.

```bash
# Lister les quatre fichiers réseau fournis avec le TP
ls tp/11-reseau/reseau/
# Créer le dossier des objets réseau dans k8s/
mkdir -p k8s/reseau
# Copier le squelette de l'Ingress dans ce dossier
cp tp/11-reseau/reseau/10-ingress.yaml k8s/reseau/
```

**Attendu :** `10-ingress.yaml  20-gateway.yaml  21-front-canary.yaml  22-httproute.yaml`, puis aucune sortie.

**Ce que ça montre :** le squelette de l'Ingress est en place dans `k8s/reseau/`, prêt à être lu et complété.

> **À savoir – ce que contient `10-ingress.yaml`** : pour le nom d'hôte (lignes 14 et 17, encore en `TODO-nom-du-site`), Traefik (`ingressClassName: traefik`) présente le certificat du Secret `huiteo-tls` (`tls:`) et envoie tous les chemins (`path: /`, `Prefix`) vers le Service `front` sur le port `8080` (`backend`, lignes 22-26). Le commentaire de la ligne 1 dit « remplacez, puis copiez » : on a copié d'abord, on modifie donc la copie.

```bash
# Lire l'Ingress copié, lignes numérotées
cat -n k8s/reseau/10-ingress.yaml
```

**Attendu :** 26 lignes, avec `TODO-nom-du-site` aux lignes 14 et 17.

**Ce que ça montre :** l'Ingress relie un nom d'hôte, un certificat et le Service `front` ; il ne manque que le nom, que l'API refuserait tel quel.

Dans `k8s/reseau/10-ingress.yaml`, remplacez les deux `TODO-nom-du-site` par `huiteo.lab`. Relisez le fichier : `ingressClassName`, `tls`, `rules`, le `backend` vers le Service `front` sur le port `8080`.

```bash
# Vérifier les deux lignes modifiées (hosts et host)
grep -n host k8s/reseau/10-ingress.yaml
```

**Attendu :** `14:    - hosts: ["huiteo.lab"]` et `17:    - host: huiteo.lab`.

**Ce que ça montre :** le certificat et la règle visent le même nom, `huiteo.lab`.

> **À savoir – les options de `curl`** : `-k` accepte un certificat inconnu, `--cacert` fait confiance à notre certificat précis (vérification complète), `-v` affiche le certificat reçu (`subject`, `issuer`), sur la sortie d'erreur, d'où `2>&1`.

**Pourquoi :** on crée la règle d'entrée « `huiteo.lab` vers le Service `front` », puis on vérifie que le site répond par son nom, en HTTPS, avec le bon certificat.

```bash
# Créer l'Ingress dans le cluster
kubectl apply -f k8s/reseau/10-ingress.yaml
# Vérifier l'Ingress : sa classe, son nom d'hôte, ses ports
kubectl -n huiteo get ingress
# Appeler l'API par le nom huiteo.lab en HTTPS, sans vérifier le certificat (-k)
curl -sk https://huiteo.lab/api/info
# Même appel, en faisant cette fois confiance à notre certificat
curl -s --cacert ~/tls/huiteo.crt https://huiteo.lab/api/info
# Afficher le sujet et l'émetteur du certificat présenté par Traefik
curl -sv --cacert ~/tls/huiteo.crt https://huiteo.lab/ 2>&1 | grep -E 'subject:|issuer:'
```

**Attendu :** l'Ingress `huiteo`, classe `traefik`, hôte `huiteo.lab`, ports `80, 443` (`ADDRESS` `10.10.0.200`, parfois vide quelques secondes) ; les deux `curl` renvoient le JSON de l'API (`version` `1.1`) ; enfin `subject: CN=huiteo.lab` et `issuer: CN=huiteo.lab`.

**Ce que ça montre :** le site répond par son nom, en HTTPS, sans `:30080` ni IP : Traefik a lu l'Ingress, présente notre certificat (vérifié avec `--cacert`) et relaie vers `front`, qui transmet `/api/…` à l'API.

Ouvrez <https://huiteo.lab> dans Firefox : acceptez l'avertissement (certificat autosigné), le site s'affiche.

> Si `curl` renvoie `404 page not found`, Traefik n'a pas trouvé de route : vérifiez le nom (`kubectl -n huiteo describe ingress huiteo`) et l'IngressClass.

**Question 3** – Qui termine le TLS ? Le trafic entre Traefik et le pod `front` est-il chiffré ? Pourquoi la Network Policy `front-ouvert` laisse-t-elle passer Traefik ?

### B3. Une limite de l'API Ingress

Karim veut envoyer 10 % des visiteurs vers la version 1.1 du site. Cherchez dans la spécification :

> **À savoir** : `kubectl explain` affiche la documentation officielle d'un champ, lue dans le schéma de l'API ; ici le `backend` d'un chemin (lignes 22-26 de `k8s/reseau/10-ingress.yaml`).

**Pourquoi :** avant de chercher une solution, on regarde ce que l'API Ingress permet réellement pour un chemin donné.

```bash
# Afficher la documentation du champ backend d'un chemin d'Ingress
kubectl explain ingress.spec.rules.http.paths.backend
```

**Attendu :** `IngressBackend` avec deux champs seulement, `resource` et `service`.

**Ce que ça montre :** un chemin d'Ingress n'a qu'**un** backend, sans poids. Faire du 90 / 10 avec un Ingress demande des annotations propres à chaque contrôleur, donc non portables.

**Question 4** – Citez deux autres limites de l'API Ingress.

## Partie C – Gateway API (30 min)

### C1. Les rôles

Gateway API sépare les responsabilités en trois objets :

| Objet | Qui le gère | Ici |
|-------|-------------|-----|
| `GatewayClass` | le fournisseur du contrôleur | `traefik`, installé par le lab |
| `Gateway` | l'équipe plateforme : un point d'entrée, ses ports, ses noms | `huiteo`, à créer |
| `HTTPRoute` | l'équipe applicative : les règles de routage vers ses Services | `huiteo-beta`, à créer |

### C2. La version canari et la Gateway

> **À savoir – canari et Gateway** : un canari fait tourner la nouvelle version à côté de l'ancienne et ne reçoit qu'une petite part du trafic ; si elle pose problème, peu de visiteurs sont touchés. Une Gateway est un point d'entrée pris en charge par le contrôleur de sa GatewayClass ; elle déclare des listeners (protocole, port, nom d'hôte, routes autorisées).

**Pourquoi :** pour le test de Karim, il faut deux choses : la version 1.1 du site qui tourne à côté de la 1.0 (le « canari »), et un point d'entrée Gateway API pour `beta.huiteo.lab`. On copie les deux fichiers, on les lit, puis on les applique.

```bash
# Copier la Gateway et le Deployment canari dans k8s/reseau/
cp tp/11-reseau/reseau/20-gateway.yaml tp/11-reseau/reseau/21-front-canary.yaml k8s/reseau/
```

**Attendu :** aucune sortie.

**Ce que ça montre :** `k8s/reseau/` contient maintenant l'Ingress, la Gateway et le canari.

> **À savoir – ce que contiennent les deux fichiers** : `21-front-canary.yaml` crée un Deployment `front-canary` d'un pod en `huiteo-front:1.1` (ligne 30), étiqueté `app: front-canary` et `tier: front` : le Service `front` (`app: front`) ne le voit pas, et il garde le durcissement du TP 10 ; puis un Service interne `front-canary` sur `8080`. `20-gateway.yaml` crée la Gateway `huiteo` (`gatewayClassName: traefik`) avec un listener HTTP sur le port `8000` (l'entrée `web` de Traefik, publiée sur 80), pour le seul nom `beta.huiteo.lab`, et n'accepte que les routes du même namespace (`from: Same`).

```bash
# Lire le Deployment et le Service du canari, lignes numérotées
cat -n k8s/reseau/21-front-canary.yaml
# Lire la Gateway, lignes numérotées
cat -n k8s/reseau/20-gateway.yaml
```

**Attendu :** 68 lignes pour le canari (un `Deployment` puis un `Service`, tous deux `front-canary`) ; 17 lignes pour la Gateway (listener `http`, port `8000`, `beta.huiteo.lab`).

**Ce que ça montre :** la 1.1 aura son propre Deployment et son propre Service, à l'écart du site 1.0 ; la Gateway ouvre une entrée distincte pour `beta.huiteo.lab`, `huiteo.lab` restant à l'Ingress.

```bash
# Créer le Deployment et le Service front-canary (site 1.1, un seul pod)
kubectl apply -f k8s/reseau/21-front-canary.yaml
# Créer la Gateway huiteo, qui écoute pour beta.huiteo.lab
kubectl apply -f k8s/reseau/20-gateway.yaml
# Attendre que le pod canari soit prêt
kubectl -n huiteo rollout status deployment front-canary
# Vérifier que Traefik a pris en charge la Gateway
kubectl -n huiteo get gateway huiteo
```

**Attendu :** `front-canary` et `huiteo` `created` ; `deployment "front-canary" successfully rolled out` ; la Gateway `huiteo`, classe `traefik`, `PROGRAMMED` à `True` (`ADDRESS` `10.10.0.200` ou vide).

**Ce que ça montre :** la 1.1 tourne à côté de la 1.0 sans recevoir encore de visiteurs, et `PROGRAMMED True` prouve que Traefik a mis en place le nouveau point d'entrée.

**Question 5** – Pourquoi le pod `front-canary` est-il joignable malgré les Network Policies ?

### C3. La route pondérée

> **À savoir – la HTTPRoute** : une HTTPRoute s'attache à une Gateway (`parentRefs`), pour des noms (`hostnames`), et envoie le trafic vers des Services (`backendRefs`) ; chaque backend reçoit une part proportionnelle à son `weight`.

**Pourquoi :** on copie le squelette de la route et on le lit ; c'est elle qui portera les poids 90 / 10.

```bash
# Copier le squelette de la HTTPRoute dans k8s/reseau/
cp tp/11-reseau/reseau/22-httproute.yaml k8s/reseau/
```

**Attendu :** aucune sortie.

**Ce que ça montre :** le squelette de la route est en place dans `k8s/reseau/`.

> **À savoir – ce que contient `22-httproute.yaml`** : la route `huiteo-beta`, dans le namespace de la Gateway (exigé par `from: Same`), s'attache à la Gateway `huiteo` pour `beta.huiteo.lab` et répartit tous les chemins entre `front` et `front-canary` sur `8080`. Les deux `weight` (lignes 20 et 23, encore en `TODO`) sont le champ qui manquait à l'Ingress en B3.

```bash
# Lire la HTTPRoute copiée, lignes numérotées
cat -n k8s/reseau/22-httproute.yaml
```

**Attendu :** 23 lignes, avec `TODO-poids-de-front` ligne 20 et `TODO-poids-du-canari` ligne 23.

**Ce que ça montre :** une seule règle cite deux Services, chacun avec son poids : ce que l'Ingress ne savait pas exprimer.

Remplacez les deux poids : `90` pour `front`, `10` pour `front-canary`.

```bash
# Vérifier les deux poids modifiés
grep -n weight k8s/reseau/22-httproute.yaml
```

**Attendu :** `20:          weight: 90` et `23:          weight: 10`.

**Ce que ça montre :** la route demande 90 % pour la 1.0 et 10 % pour la 1.1.

> **À savoir – l'état de la route et le comptage** : `Accepted` dit que la Gateway prend la route, `ResolvedRefs` que les Services cités existent. La boucle envoie 100 requêtes sur `/version.txt` (`1.0` ou `1.1`), et `sort | uniq -c` compte les réponses par version.

**Pourquoi :** on attache la route à la Gateway, on vérifie qu'elle est acceptée, puis on mesure la répartition réelle sur 100 requêtes.

```bash
# Créer la route pondérée
kubectl apply -f k8s/reseau/22-httproute.yaml
# Vérifier la route et le nom d'hôte qu'elle sert
kubectl -n huiteo get httproute huiteo-beta
# Lire l'état de la route : acceptée par la Gateway, Services cibles trouvés
kubectl -n huiteo describe httproute huiteo-beta | grep -A3 -E 'Accepted|ResolvedRefs' | head -8
# Envoyer 100 requêtes et compter les versions reçues
for i in $(seq 100); do curl -s http://beta.huiteo.lab/version.txt; done | sort | uniq -c
```

**Attendu :** la route `huiteo-beta` pour `["beta.huiteo.lab"]` ; `Accepted` et `ResolvedRefs` en `Status: True` ; `90 1.0` et `10 1.1`, à une ou deux près : Traefik alterne selon les poids, il ne tire pas au hasard.

**Ce que ça montre :** la route est attachée à la Gateway et ses deux Services sont trouvés ; Traefik répartit réellement le trafic selon les poids, sans annotation propre au contrôleur.

Ouvrez <http://beta.huiteo.lab> dans Firefox (tapez bien `http://` : `beta` n'a pas de HTTPS ; si Firefox propose une exception de certificat, refusez et retapez `http://`) et rechargez : de temps en temps, le site apparaît en bleu (version 1.1).

### C4. Basculer progressivement

Passez les poids à `50` / `50`, appliquez, recomptez. Puis à `0` / `100`.

**Pourquoi :** c'est ainsi qu'on livre une nouvelle version sans risque : on augmente sa part du trafic par paliers, en modifiant seulement les poids de la route (lignes 20 et 23 de `k8s/reseau/22-httproute.yaml`).

```bash
# Appliquer les nouveaux poids de la route
kubectl apply -f k8s/reseau/22-httproute.yaml
# Envoyer 100 requêtes et compter les versions reçues
for i in $(seq 100); do curl -s http://beta.huiteo.lab/version.txt; done | sort | uniq -c
```

**Attendu :** `huiteo-beta configured` ; à 50 / 50, environ moitié `1.0`, moitié `1.1` ; à 0 / 100, `100 1.1`.

**Ce que ça montre :** changer deux nombres suffit à déplacer le trafic, sans toucher aux pods ni aux Services.

**Question 6** – Une fois la 1.1 validée, quelle est la suite propre : que changer dans `k8s/30-front.yaml`, et que faire de `front-canary` ?

Remettez `90` / `10` dans le fichier et appliquez : c'est l'état de la correction.

## Fin du TP

**Pourquoi :** on réapplique tout `k8s/` (y compris `k8s/reseau/`) pour que le cluster corresponde exactement aux fichiers, puis on vérifie les trois objets d'exposition créés aujourd'hui.

```bash
# Réappliquer tout le dossier k8s/ et ses sous-dossiers
kubectl apply -R -f k8s/
# Afficher l'Ingress, la Gateway et la HTTPRoute de Huiteo
kubectl -n huiteo get ingress,gateway,httproute
```

**Attendu :** des `unchanged` (`configured` pour la route si ses poids avaient changé) ; l'Ingress `huiteo` (`huiteo.lab`, `80, 443`), la Gateway `huiteo` (`PROGRAMMED True`), la HTTPRoute `huiteo-beta` (`["beta.huiteo.lab"]`).

**Ce que ça montre :** le cluster correspond aux fichiers du dépôt : le public passe par l'Ingress en HTTPS, la bêta par la Gateway et sa route pondérée, toutes deux servies par Traefik sur une seule adresse.

## Questions de fin

7. Ingress ou Gateway API pour un nouveau projet ? Ingress va-t-il disparaître ?
8. Pourquoi a-t-on encore besoin d'un Service LoadBalancer (celui de Traefik) quand on utilise un Ingress ?

## Bonus

> **À savoir** : Traefik reçoit HTTP sur son entrée `web` (port interne 8000, publié sur 80) et HTTPS sur `websecure` (8443, publié sur 443) ; `curl -sI` n'affiche que les en-têtes de la réponse.

- Redirection HTTP vers HTTPS : `curl -sI http://huiteo.lab/` répond-il ? Comment Traefik le permettrait (entrée `web` redirigée vers `websecure`) ?
- Ajoutez à la Gateway un listener HTTPS (port 8443, `tls.certificateRefs` vers `huiteo-tls`) et une seconde HTTPRoute pour `huiteo.lab`.
