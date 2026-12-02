# TP 11 – Réseau et exposition avancée

| Durée | Branche | Correction |
|-------|---------|------------|
| 75 min (13h45 – 15h00) | `tp-11-reseau` | `solutions/11-reseau/` (`README.md` et `k8s/reseau/`) |

## L'incident

> Vendredi, 9h. Le groupement de 40 études signe enfin, avec deux conditions : un vrai nom (`huiteo.lab`) en HTTPS, plus de `:30080` ni d'adresse IP. Et Karim voudrait montrer la nouvelle version du site (1.1) à 10 % des visiteurs avant de la livrer à tous. Avec un NodePort par application, ni l'un ni l'autre n'est possible.

## Objectifs

- Comprendre comment un pod trouve un Service : DNS du cluster, variables d'environnement, IP des pods.
- Publier le site par un nom d'hôte avec un Ingress, et terminer le TLS.
- Voir une limite de l'API Ingress et la dépasser avec Gateway API : une route pondérée 90 / 10.

## Point de départ

**Pourquoi :** vous repartez de l'état corrigé du TP 10 (Huiteo sécurisé : RBAC, Network Policies) et vous vérifiez que les deux briques du jour sont là : Traefik avec son adresse externe, et le nom `huiteo.lab` connu de votre poste.

```bash
# Se placer dans le dépôt de travail
cd ~/huiteo
# Récupérer les branches à jour depuis le dépôt distant
git fetch
# Mettre de côté vos modifications locales (fichiers non suivis compris) pour changer de branche proprement
git stash -u
# Passer sur la branche du TP 11
git checkout tp-11-reseau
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

**Attendu :** des lignes `unchanged` ou `configured` pour l'`apply`, puis `deployment "api" successfully rolled out` ; le Service `traefik` de type `LoadBalancer` avec `EXTERNAL-IP` `10.10.0.200` et les ports `80` et `443` ; une IngressClass `traefik` et une GatewayClass `traefik` (colonne `ACCEPTED` à `True`) ; enfin la ligne `10.10.0.200 huiteo.lab beta.huiteo.lab` du fichier `/etc/hosts`.

Traefik est installé sur le lab : il sert à la fois de contrôleur **Ingress** (IngressClass `traefik`) et de contrôleur **Gateway API** (GatewayClass `traefik`). Son Service LoadBalancer a l'adresse `10.10.0.200`. Le fichier `/etc/hosts` du poste fait pointer `huiteo.lab` et `beta.huiteo.lab` vers cette adresse.

## Partie A – Le réseau du cluster et la découverte de services (15 min)

### A1. Trois réseaux d'adresses

**Pourquoi :** dans un cluster, trois plages d'adresses cohabitent (nœuds, pods, Services). Les repérer aide à comprendre qui parle à qui quand le site appelle l'API.

```bash
# Afficher le nom et l'adresse interne (colonne INTERNAL-IP) de chaque nœud
kubectl get nodes -o wide | awk '{print $1, $6}'
# Afficher le nom, l'IP et le nœud de chaque pod de Huiteo
kubectl -n huiteo get pods -o wide | awk '{print $1, $6, $7}'
# Afficher les Services de Huiteo et leur IP virtuelle (CLUSTER-IP)
kubectl -n huiteo get services
```

**Attendu :** les nœuds `control-plane`, `worker-1` et `worker-2` en `10.10.0.10` à `10.10.0.12` ; chaque pod avec une IP en `10.244.x.x` et le nœud qui l'héberge ; les Services `api`, `front`, `front-lb`, `postgres` avec une `CLUSTER-IP`, et `postgres-headless` avec `None`.

Les nœuds sont en `10.10.0.x`, les pods en `10.244.x.x` (une plage par nœud, donnée par Calico), les Services en `10.96.x.x` à `10.111.x.x`.

### A2. Pod vers pod, pod vers Service

**Pourquoi :** le site (`front`) doit joindre l'API. On vérifie les deux chemins possibles : directement vers l'IP d'un pod, et par le nom du Service, qui est celui qu'utilise réellement le site.

```bash
# Mémoriser l'IP du premier pod de l'API dans la variable IP_API
IP_API=$(kubectl -n huiteo get pod -l app=api -o jsonpath='{.items[0].status.podIP}')
# Depuis un pod du site, appeler l'API directement sur l'IP de ce pod
kubectl -n huiteo exec deployment/front -- wget -qO- -T 3 http://$IP_API:8000/healthz
# Depuis un pod du site, appeler l'API par le nom du Service « api »
kubectl -n huiteo exec deployment/front -- wget -qO- -T 3 http://api:8000/healthz
# Afficher la liste des pods (endpoints) vers lesquels le Service « api » répartit le trafic
kubectl -n huiteo get endpointslices -l kubernetes.io/service-name=api
```

**Attendu :** les deux `wget` affichent `{"statut":"ok"}` ; l'EndpointSlice `api-xxxxx` liste le port `8000` et les IP des trois pods de l'API.

Les deux marchent : en direct vers l'IP d'un pod (le CNI route entre nœuds), ou par le Service (kube-proxy répartit vers les endpoints).

### A3. Le DNS du cluster

**Pourquoi :** c'est le DNS du cluster (CoreDNS) qui transforme le nom `api` en adresse. Un pod jetable `busybox` permet de regarder sa configuration et de poser des questions au DNS.

```bash
# Lancer un pod busybox jetable qui affiche sa configuration DNS, résout deux noms complets et montre l'adresse trouvée pour « api »
kubectl -n huiteo run dns --rm -i --restart=Never --image=mirror.gcr.io/library/busybox:1.37 -- \
  sh -c 'cat /etc/resolv.conf; nslookup api.huiteo.svc.cluster.local; nslookup traefik.traefik.svc.cluster.local; ping -c1 -W1 api | head -1'
```

**Attendu :** éventuellement un avertissement `Warning: would violate PodSecurity "restricted:latest"` (le namespace avertit, sans refuser) ; puis le contenu de `/etc/resolv.conf` (`search huiteo.svc.cluster.local svc.cluster.local cluster.local`, `nameserver 10.96.0.10`, `options ndots:5`) ; pour chaque `nslookup`, un bloc `Name:` / `Address:` avec l'IP du Service ; la ligne `PING api (10.x.x.x): 56 data bytes` ; enfin `pod "dns" deleted`.

> Le pod `dns` est bloqué en entrée par les Network Policies du TP 10, mais il peut sortir : c'est suffisant pour interroger CoreDNS. `nslookup` de busybox n'utilise pas la liste `search` : on lui donne le nom complet. `ping` passe par la résolution normale du système, qui l'utilise : sa première ligne montre l'adresse trouvée pour `api` (le ping lui-même ne reçoit pas de réponse, une IP de Service ne répond pas à ICMP).

**Question 1** – Que contient `search` dans `/etc/resolv.conf` ? Pourquoi `api` suffit-il depuis `huiteo`, et que faut-il écrire depuis un autre namespace ?

### A4. Les variables d'environnement

**Pourquoi :** Kubernetes injecte aussi, au démarrage de chaque pod, des variables qui donnent l'adresse des Services. On les regarde pour comprendre pourquoi on leur préfère le DNS.

```bash
# Afficher, dans un pod de l'API, les variables qui décrivent les Services postgres et front
kubectl -n huiteo exec deployment/api -- sh -c 'env | grep -E "^(POSTGRES|FRONT)_SERVICE" | sort'
```

**Attendu :** quatre lignes : `FRONT_SERVICE_HOST=10.x.x.x`, `FRONT_SERVICE_PORT=8080`, `POSTGRES_SERVICE_HOST=10.x.x.x`, `POSTGRES_SERVICE_PORT=5432` (les IP sont celles affichées par `kubectl -n huiteo get services`).

**Question 2** – Pourquoi ces variables sont-elles moins fiables que le DNS ?

## Partie B – Ingress et TLS (25 min)

### B1. Le certificat

Un certificat autosigné pour `huiteo.lab`, valable 30 jours, rangé dans un Secret de type TLS :

**Pourquoi :** le groupement exige HTTPS. Traefik a besoin d'un certificat et de sa clé privée pour `huiteo.lab` ; on les fabrique sur le poste, puis on les range dans un Secret du namespace `huiteo`.

```bash
# Créer un dossier pour le certificat (hors du dépôt Git) et s'y placer
mkdir -p ~/tls && cd ~/tls
# Fabriquer une clé privée et un certificat autosigné de 30 jours pour huiteo.lab
openssl req -x509 -newkey rsa:2048 -nodes -days 30 -keyout huiteo.key -out huiteo.crt \
  -subj "/CN=huiteo.lab" -addext "subjectAltName=DNS:huiteo.lab"
# Ranger le certificat et la clé dans un Secret de type TLS nommé huiteo-tls
kubectl -n huiteo create secret tls huiteo-tls --cert=huiteo.crt --key=huiteo.key
# Vérifier que le Secret existe et qu'il contient deux données
kubectl -n huiteo get secret huiteo-tls
# Revenir dans le dépôt
cd ~/huiteo
```

**Attendu :** `openssl` affiche quelques lignes de progression (ou rien) et crée `huiteo.key` et `huiteo.crt` ; puis `secret/huiteo-tls created` ; enfin le Secret `huiteo-tls` de type `kubernetes.io/tls` avec `DATA` à `2`.

Le certificat n'est pas dans Git : une clé privée n'a rien à y faire.

### B2. L'Ingress

**Pourquoi :** on prépare le dossier `k8s/reseau/` qui accueillera les objets réseau de Huiteo, et on y copie le squelette de l'Ingress fourni avec le TP.

```bash
# Créer le dossier des objets réseau dans k8s/
mkdir -p k8s/reseau
# Copier le squelette de l'Ingress dans ce dossier
cp tp/11-reseau/reseau/10-ingress.yaml k8s/reseau/
```

**Attendu :** aucune sortie ; le fichier `k8s/reseau/10-ingress.yaml` existe.

Dans `k8s/reseau/10-ingress.yaml`, remplacez les deux `TODO-nom-du-site` par `huiteo.lab`. Lisez le fichier : `ingressClassName`, `tls`, `rules`, le `backend` vers le Service `front` sur le port `8080`.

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

**Attendu :** `ingress.networking.k8s.io/huiteo created` ; l'Ingress `huiteo`, classe `traefik`, hôte `huiteo.lab`, ports `80, 443` (adresse `10.10.0.200`, la colonne `ADDRESS` peut rester vide quelques secondes) ; les deux `curl` renvoient le JSON de l'API (`hote`, `message`, `version` `1.1`) ; le dernier affiche `subject: CN=huiteo.lab` et `issuer: CN=huiteo.lab` (autosigné : sujet et émetteur sont identiques).

Attendu : l'API répond, et le certificat présenté a pour sujet `CN=huiteo.lab`. Ouvrez <https://huiteo.lab> dans Firefox : acceptez l'avertissement (certificat autosigné), le site s'affiche.

> Si `curl` renvoie `404 page not found`, Traefik n'a pas trouvé de route : vérifiez le nom (`kubectl -n huiteo describe ingress huiteo`) et l'IngressClass.

**Question 3** – Qui termine le TLS ? Le trafic entre Traefik et le pod `front` est-il chiffré ? Pourquoi la Network Policy `front-ouvert` laisse-t-elle passer Traefik ?

### B3. Une limite de l'API Ingress

Karim veut envoyer 10 % des visiteurs vers la version 1.1 du site. Cherchez dans la spécification :

**Pourquoi :** avant de chercher une solution, on regarde ce que l'API Ingress permet réellement pour un chemin donné.

```bash
# Afficher la documentation du champ backend d'un chemin d'Ingress
kubectl explain ingress.spec.rules.http.paths.backend
```

**Attendu :** la description de `IngressBackend` avec deux champs seulement, `resource` et `service` : aucun champ de poids, aucune liste de backends.

Il n'y a qu'**un** backend par chemin, sans poids. Pour faire du 90 / 10 avec un Ingress, il faut des annotations propres à chaque contrôleur (Traefik, NGINX… chacun la sienne), donc non portables.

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

**Pourquoi :** pour le test de Karim, il faut deux choses : la version 1.1 du site qui tourne à côté de la 1.0 (le « canari »), et un point d'entrée Gateway API pour `beta.huiteo.lab`.

```bash
# Copier la Gateway et le Deployment canari dans k8s/reseau/
cp tp/11-reseau/reseau/20-gateway.yaml tp/11-reseau/reseau/21-front-canary.yaml k8s/reseau/
# Créer le Deployment et le Service front-canary (site 1.1, un seul pod)
kubectl apply -f k8s/reseau/21-front-canary.yaml
# Créer la Gateway huiteo, qui écoute pour beta.huiteo.lab
kubectl apply -f k8s/reseau/20-gateway.yaml
# Attendre que le pod canari soit prêt
kubectl -n huiteo rollout status deployment front-canary
# Vérifier que Traefik a pris en charge la Gateway
kubectl -n huiteo get gateway huiteo
```

**Attendu :** `deployment.apps/front-canary created`, `service/front-canary created`, `gateway.gateway.networking.k8s.io/huiteo created` ; puis `deployment "front-canary" successfully rolled out` ; enfin la Gateway `huiteo`, classe `traefik`, `PROGRAMMED` à `True` (la colonne `ADDRESS` peut montrer `10.10.0.200` ou rester vide).

La Gateway doit afficher `PROGRAMMED True`. Son écoute est sur le port `8000` : c'est le port de l'entrée `web` de Traefik, publiée sur le port 80 par son Service.

**Question 5** – Pourquoi le pod `front-canary` est-il joignable malgré les Network Policies ?

### C3. La route pondérée

**Pourquoi :** on copie le squelette de la route ; c'est elle qui portera les poids 90 / 10.

```bash
# Copier le squelette de la HTTPRoute dans k8s/reseau/
cp tp/11-reseau/reseau/22-httproute.yaml k8s/reseau/
```

**Attendu :** aucune sortie ; le fichier `k8s/reseau/22-httproute.yaml` existe.

Remplacez les deux poids : `90` pour `front`, `10` pour `front-canary`.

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

**Attendu :** `httproute.gateway.networking.k8s.io/huiteo-beta created` ; la route `huiteo-beta` avec `HOSTNAMES` `["beta.huiteo.lab"]` ; dans le `describe`, des lignes `Reason: Accepted`, `Status: True`, `Type: Accepted` (et `ResolvedRefs`) ; enfin deux lignes du type `     91 1.0` et `      9 1.1` (le partage exact varie autour de 90 / 10).

Attendu : environ 90 réponses `1.0` et 10 réponses `1.1`. Ouvrez <http://beta.huiteo.lab> et rechargez : de temps en temps, le site apparaît en bleu (version 1.1).

### C4. Basculer progressivement

Passez les poids à `50` / `50`, appliquez, recomptez. Puis à `0` / `100`.

**Pourquoi :** c'est ainsi qu'on livre une nouvelle version sans risque : on augmente sa part du trafic par paliers, en modifiant seulement les poids de la route.

```bash
# Appliquer les nouveaux poids de la route
kubectl apply -f k8s/reseau/22-httproute.yaml
# Envoyer 100 requêtes et compter les versions reçues
for i in $(seq 100); do curl -s http://beta.huiteo.lab/version.txt; done | sort | uniq -c
```

**Attendu :** `httproute.gateway.networking.k8s.io/huiteo-beta configured` ; à 50 / 50, environ 50 `1.0` et 50 `1.1` ; à 0 / 100, une seule ligne `    100 1.1`.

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

**Attendu :** des lignes `unchanged` (ou `configured` pour la route si ses poids avaient changé) ; puis l'Ingress `huiteo` (`huiteo.lab`, ports `80, 443`), la Gateway `huiteo` (`PROGRAMMED True`) et la HTTPRoute `huiteo-beta` (`["beta.huiteo.lab"]`).

## Questions de fin

7. Ingress ou Gateway API pour un nouveau projet ? Ingress va-t-il disparaître ?
8. Pourquoi a-t-on encore besoin d'un Service LoadBalancer (celui de Traefik) quand on utilise un Ingress ?

## Bonus

- Redirection HTTP vers HTTPS : `curl -sI http://huiteo.lab/` répond-il ? Comment Traefik le permettrait (entrée `web` redirigée vers `websecure`) ?
- Ajoutez à la Gateway un listener HTTPS (port 8443, `tls.certificateRefs` vers `huiteo-tls`) et une seconde HTTPRoute pour `huiteo.lab`.
