# TP 06 – Déployer Huiteo sur Kubernetes

| Durée | Branche | Correction |
|-------|---------|------------|
| 70 min (11h20 – 12h30) | `tp-06-deploiement` | `solutions/06-deploiement/` (`README.md` et `k8s/`) |

## L'incident

> Mardi, 10h. Vendredi, les études ouvrent leurs agendas de décembre. Léa veut Huiteo RDV sur le cluster avant, « et avec plusieurs exemplaires de l'API, au cas où ». Karim a déjà écrit le manifest de la base ; il reste l'API et le site.

> **Où taper les commandes** : toutes les commandes se tapent dans le terminal de **`client`**. Quand une commande doit agir sur un autre nœud, elle commence par `ssh formation@<nœud>` : la commande entre apostrophes s'exécute là-bas, le résultat s'affiche ici, et vous restez sur `client`.

## Objectifs

- Passer de l'impératif (`kubectl create`) au déclaratif (fichiers YAML dans Git, `kubectl apply`).
- Lire et corriger du YAML Kubernetes.
- Déployer les trois composants de Huiteo et les relier par des Services.
- Exposer le site hors du cluster (NodePort, port-forward) et changer le nombre de replicas.

## Point de départ

> **À savoir – `2>/dev/null` et `||`** : `2>/dev/null` jette les messages d'erreur d'une commande. `commande1 || commande2` lance `commande2` seulement si `commande1` a échoué : ici, si le namespace `huiteo` n'existe pas, `kubectl get` échoue et l'`echo` affiche un message rassurant à la place de l'erreur.

**Pourquoi :** vous passez sur la branche du TP, qui contient les fichiers YAML à compléter, et vous vérifiez que le cluster ne contient pas encore Huiteo.

```bash
# Se placer dans le dépôt de Huiteo
cd ~/huiteo
# Récupérer les branches à jour depuis le dépôt distant
git fetch
# Mettre de côté le travail du TP précédent, y compris les fichiers nouveaux
git stash -u
# Passer sur la branche de ce TP
git checkout tp-06-deploiement
# Lister les fichiers fournis pour ce TP
ls tp/06-deploiement
# Vérifier si le namespace huiteo existe déjà, sinon afficher un message rassurant
kubectl get namespace huiteo 2>/dev/null || echo "pas encore de namespace huiteo : normal"
```

**Attendu :** `Switched to branch 'tp-06-deploiement'` ; six fichiers `00-namespace.yaml  10-postgres.yaml  20-api.yaml  30-front.yaml  README.md  yaml-casse.yaml` ; puis `pas encore de namespace huiteo : normal`.

Les images `ghcr.io/iamatj/huiteo-api` et `huiteo-front` (versions `1.0` et `1.1`) sont publiées par le dépôt ; ce sont les mêmes Dockerfile qu'au TP 02.

## Étapes

### 1. De l'impératif au déclaratif (5 min)

> **À savoir – impératif ou déclaratif** : en **impératif**, on tape un ordre (`kubectl create`, `kubectl scale`) ; il n'en reste aucune trace écrite. En **déclaratif**, on écrit l'état voulu dans un fichier YAML, rangé dans Git, et on demande au cluster de s'y conformer (`kubectl apply`, à l'étape 2). Chez Huiteo, c'est le fichier qui fera référence.

> **À savoir – manifest YAML** : un manifest est un fichier qui décrit un objet Kubernetes. Il a toujours la même structure : `apiVersion` et `kind` (quel type d'objet, dans quelle version de l'API : `apps/v1` et `Deployment`), `metadata` (le nom, le namespace, les étiquettes), `spec` (l'état voulu). Dans un Deployment, `spec.selector.matchLabels` dit quels pods sont les siens (par étiquette, comme au TP 05) et `spec.template` est le gabarit des pods à créer, avec ses propres étiquettes. `status` est rempli par le cluster, pas par vous (d'où `status: {}` vide).

> **À savoir – `--dry-run=client -o yaml`** : `--dry-run=client` fait construire l'objet par kubectl sur votre poste **sans l'envoyer** au cluster : rien n'est créé. `-o yaml` l'affiche au format YAML. Ensemble, ils transforment une commande impérative en brouillon de manifest.

**Pourquoi :** plutôt que d'écrire un manifest de zéro, on demande à kubectl le YAML qu'il enverrait pour une commande impérative : c'est un bon brouillon pour le Deployment de l'API.

```bash
# Générer, sans rien créer, le YAML d'un Deployment api de 2 pods, image huiteo-api 1.0, port 8000
kubectl create deployment api --image=ghcr.io/iamatj/huiteo-api:1.0 --replicas=2 --port=8000 --dry-run=client -o yaml
```

**Attendu :** un document YAML qui commence par `apiVersion: apps/v1` et `kind: Deployment`, avec `metadata.name: api`, `spec.replicas: 2`, `spec.selector.matchLabels.app: api`, un `template` dont les `labels` valent `app: api`, un conteneur `huiteo-api` (image `ghcr.io/iamatj/huiteo-api:1.0`, `containerPort: 8000`), et `status: {}` à la fin. Aucune ligne `created`.

Rien n'est créé (`--dry-run=client`) : kubectl affiche le YAML qu'il aurait envoyé. C'est un bon point de départ pour écrire un manifest. Repérez `apiVersion`, `kind`, `metadata`, `spec`, `spec.selector`, `spec.template`.

### 2. Corriger un YAML cassé (10 min)

Le pod de cet exercice va dans le namespace `huiteo` : créez-le d'abord.

> **À savoir – `kubectl apply -f`** : `apply -f <fichier>` envoie le manifest à l'API Server, qui crée l'objet s'il n'existe pas (`created`), le met à jour s'il a changé (`configured`) ou ne fait rien s'il est déjà conforme (`unchanged`). On peut donc relancer `apply` autant de fois qu'on veut. Le dossier `k8s/` contiendra les manifests de Huiteo, versionnés dans Git ; `mkdir -p` le crée sans erreur s'il existe déjà.

> **À savoir – `--dry-run=server`, syntaxe et schéma** : avec `--dry-run=server`, l'objet est envoyé à l'API Server, qui le vérifie entièrement comme pour une vraie création, mais ne l'enregistre pas. Deux sortes d'erreurs peuvent sortir : une **erreur de syntaxe YAML** (le fichier n'est même pas lisible, par exemple une indentation incohérente) et une **erreur de schéma** (le YAML est lisible, mais un champ n'a pas le type attendu par Kubernetes, par exemple du texte là où il faut un nombre). Rappel YAML : `8080` est un nombre, `"8080"` est du texte, et `yes`/`no` sans guillemets sont lus comme vrai/faux.

**Pourquoi :** on prépare le dossier `k8s/`, qui contiendra les fichiers de Huiteo versionnés dans Git, on crée le namespace, puis on fait valider un fichier fautif par l'API Server sans rien créer.

```bash
# Créer le dossier k8s s'il n'existe pas
mkdir -p k8s
# Copier le manifest du namespace dans k8s
cp tp/06-deploiement/00-namespace.yaml k8s/
# Créer le namespace huiteo à partir du fichier
kubectl apply -f k8s/00-namespace.yaml
# Faire valider le fichier cassé par l'API Server, sans le créer
kubectl apply --dry-run=server -f tp/06-deploiement/yaml-casse.yaml
```

**Attendu :** `namespace/huiteo created` ; puis, au premier essai, une erreur de lecture du fichier : `error converting YAML to JSON: yaml: line 13: mapping values are not allowed in this context`. Après chaque correction, l'erreur suivante s'affiche ; à la fin : `pod/essai-yaml created (server dry run)`.

Le fichier contient quatre erreurs. Corrigez-les une par une dans `tp/06-deploiement/yaml-casse.yaml` en relançant la commande après chaque correction, jusqu'à obtenir `pod/essai-yaml created (server dry run)`.

> Le `--dry-run=server` envoie l'objet à l'API Server, qui le valide sans le créer.

**Question 1** – Quelles étaient les quatre erreurs ? Lesquelles sont des erreurs de syntaxe YAML, et lesquelles des erreurs de schéma Kubernetes ?

### 3. Le namespace et la base (8 min)

> **À savoir – Service et ClusterIP** : un pod change d'IP à chaque recréation ; on ne peut donc pas viser un pod directement. Un **Service** donne un **nom** et une **adresse stable** à un groupe de pods, choisis par étiquette (`selector`). Le type par défaut, **ClusterIP**, n'est joignable que de l'intérieur du cluster. `port` est le port du Service, `targetPort` celui du conteneur vers lequel il envoie. Dans `get service`, les colonnes `TYPE`, `CLUSTER-IP` (l'adresse stable) et `PORT(S)` (ici `5432/TCP`, le port de PostgreSQL) le résument.

> **À savoir – le fichier de la base** : `10-postgres.yaml` contient **deux objets** séparés par une ligne `---` : un Deployment et un Service, tous deux nommés `postgres`. Dans le Deployment, `env` définit les variables d'environnement du conteneur (comme `-e` avec `docker run`), et `volumes` / `volumeMounts` montent un dossier dans le conteneur (comme `-v`) ; ici, ce dossier est un `emptyDir` : un dossier vide créé sur le nœud pour le pod, qui ne vit qu'aussi longtemps que ce pod.

**Pourquoi :** la base PostgreSQL écrite par Karim doit tourner avant l'API, qui s'y connecte au démarrage.

```bash
# Créer le dossier k8s s'il n'existe pas (déjà fait à l'étape 2 : sans effet)
mkdir -p k8s
# Copier les manifests du namespace et de la base dans k8s
cp tp/06-deploiement/00-namespace.yaml tp/06-deploiement/10-postgres.yaml k8s/
# Appliquer le namespace (déjà créé : rien ne change)
kubectl apply -f k8s/00-namespace.yaml
# Créer le Deployment et le Service de la base
kubectl apply -f k8s/10-postgres.yaml
# Lister le Deployment, le pod et le Service créés dans huiteo
kubectl -n huiteo get deployment,pod,service
# Attendre que le pod de la base soit prêt
kubectl -n huiteo rollout status deployment postgres
```

**Attendu :** `namespace/huiteo unchanged` ; `deployment.apps/postgres created` et `service/postgres created` ; `deployment.apps/postgres` en `0/1` ou `1/1`, un pod `postgres-…` en `ContainerCreating` ou `Running`, `service/postgres` de type `ClusterIP` sur `5432/TCP` ; enfin `deployment "postgres" successfully rolled out`.

Lisez `k8s/10-postgres.yaml`. **Question 2** – Relevez les deux choses que Sophie n'aimerait pas voir en production dans ce fichier.

### 4. L'API (12 min)

> **À savoir – ce que contient `20-api.yaml`** : le même schéma que la base, un Deployment puis un Service. Le Deployment passe à l'API la variable `DB_HOST`, le **nom** sous lequel elle cherchera la base : le nom d'un Service suffit, car le DNS du cluster (CoreDNS, vu au TP 05) traduit ce nom en adresse. Le bloc `resources` réserve des ressources au conteneur (`requests` : `cpu: 50m` = 5 % d'un processeur, `memory: 64Mi` = 64 Mio, pris en compte pour choisir le nœud) et fixe un plafond (`limits` : au-delà de 256 Mio de mémoire, le conteneur est arrêté).

Ouvrez `tp/06-deploiement/20-api.yaml` et remplacez chaque `TODO-…` :

| Valeur à remplacer | Par |
|--------------------|-----|
| `TODO-etiquette` | `api` |
| `TODO-image-de-l-api` | `ghcr.io/iamatj/huiteo-api:1.0` |
| `TODO-nom-du-service-postgres` | le nom du Service de la base (`kubectl -n huiteo get svc`) |
| `TODO-port-du-service` | `8000` |

> **À savoir – `-l` et les états d'erreur d'un pod** : `-l app=api` (pour « label ») ne garde que les objets qui portent l'étiquette `app=api` ; c'est le même filtre que le `selector` d'un Service. Si l'image est mal écrite, le pod reste en `InvalidImageName` (nom d'image invalide) ou `ErrImagePull` (image introuvable ou inaccessible) au lieu de `Running`.

**Pourquoi :** une fois le fichier complété, on le range dans `k8s/` et on le fait appliquer : le cluster crée deux pods de l'API et le Service qui les rassemble.

```bash
# Copier le fichier complété de l'API dans k8s
cp tp/06-deploiement/20-api.yaml k8s/
# Créer le Deployment et le Service de l'API
kubectl apply -f k8s/20-api.yaml
# Suivre en direct les pods du namespace huiteo
kubectl -n huiteo get pods -w
```

**Attendu :** `deployment.apps/api created` et `service/api created` ; puis deux pods `api-<suffixe>-<xxxxx>` qui passent en `Running` avec `READY 1/1`, à côté du pod `postgres-…`.

Attendez deux pods `api-…` en `Running` et `READY 1/1`, puis Ctrl+C. Si un pod affiche `InvalidImageName` ou `ErrImagePull`, un `TODO` est resté dans le fichier : `kubectl -n huiteo describe pod -l app=api | grep -A3 Events`.

> **À savoir – `kubectl logs` et Endpoints** : `kubectl logs` affiche le journal d'un conteneur, comme `docker logs` ; avec `deployment/api`, kubectl choisit l'un des pods du Deployment. L'API est servie par **gunicorn**, un serveur web Python, qui écrit ses propres lignes de démarrage. Un objet **Endpoints** est la liste, tenue à jour par Kubernetes, des adresses `IP:port` des pods prêts qu'un Service a sélectionnés : c'est vers elles que le Service envoie le trafic. Kubernetes affiche un avertissement car ce type est remplacé par EndpointSlice ; la commande fonctionne.

**Pourquoi :** on vérifie que l'API a bien trouvé la base, et que le Service `api` connaît ses pods.

```bash
# Afficher les 3 premières lignes du journal d'un pod de l'API (son démarrage)
kubectl -n huiteo logs deployment/api | head -3
# Lister les adresses des pods rattachés au Service api
kubectl -n huiteo get endpoints api
```

**Attendu :** une première ligne JSON avec `"message": "base de données prête"`, suivie des lignes de démarrage du serveur `gunicorn` (`Starting gunicorn 23…`, `Listening at: http://0.0.0.0:8000`) ; puis un avertissement possible (`v1 Endpoints is deprecated…`, sans conséquence) et la ligne `api   10.244.x.x:8000,10.244.y.y:8000`.

Les logs montrent `base de données prête`. `endpoints` liste les IP des deux pods derrière le Service `api`.

Testez le Service depuis l'intérieur du cluster, avec un pod jetable :

> **À savoir – un pod jetable avec `kubectl run`** : `--rm` supprime le pod dès qu'il a fini ; `-i` relie votre terminal au pod pour voir ce qu'il affiche ; `--restart=Never` en fait un pod simple, qui s'exécute une fois et ne redémarre pas. Tout ce qui suit `--` est la commande lancée dans le pod. **busybox** est une image minuscule qui contient les outils de base, dont `wget` (`-qO-` : sans messages, page affichée à l'écran ; `-T 3` : abandon après 3 secondes). Dans le pod, le nom `api` est traduit en adresse du Service par le DNS du cluster.

**Pourquoi :** le Service `api` n'a qu'une adresse interne ; pour l'essayer, on lance dans le namespace un petit pod qui l'appelle par son nom, puis disparaît.

```bash
# Lancer un pod busybox temporaire qui appelle http://api:8000/api/info, affiche la réponse et se supprime
kubectl -n huiteo run test --rm -i --restart=Never --image=mirror.gcr.io/library/busybox:1.37 -- wget -qO- -T 3 http://api:8000/api/info
```

Attendu : `{"hote":"api-…","message":"Bienvenue sur Huiteo","version":"1.0"}`, puis `pod "test" deleted` (selon la version de kubectl, la ligne peut se terminer par `from huiteo namespace`).

### 5. Le site et le NodePort (10 min)

Dans `tp/06-deploiement/30-front.yaml`, remplacez `TODO-image-du-site` par `ghcr.io/iamatj/huiteo-front:1.0`, puis écrivez le Service à la place du commentaire `TODO`, en vous inspirant de celui de l'API :

> **À savoir – NodePort et ses trois ports** : un Service de type **NodePort** garde son adresse interne, et ouvre en plus un même port (entre 30000 et 32767) sur **tous les nœuds** du cluster : un client extérieur peut alors appeler `http://<IP d'un nœud>:<nodePort>`. Il y a donc trois ports à écrire : `port` (celui du Service dans le cluster), `targetPort` (celui du conteneur dans les pods) et `nodePort` (celui ouvert sur chaque machine).

**Pourquoi :** ce Service de type NodePort ouvre le port 30080 sur chaque nœud et l'envoie vers les pods du site : c'est la porte d'entrée des clients des études.

```yaml
apiVersion: v1
kind: Service
metadata:
  name: front              # le nom du Service
  namespace: huiteo
spec:
  type: NodePort           # ouvert sur tous les nœuds, en plus de l'adresse interne
  selector:
    app: front             # envoie vers les pods qui portent l'étiquette app=front
  ports:
    - port: 8080           # port du Service, à l'intérieur du cluster
      targetPort: 8080     # port du conteneur nginx dans les pods
      nodePort: 30080      # port ouvert sur l'IP de chaque nœud (plage 30000-32767)
```

> **À savoir – appliquer un dossier, `get all` et la boucle `curl`** : `kubectl apply -f k8s/` applique tous les fichiers du dossier, dans l'ordre alphabétique (d'où les préfixes `00-`, `10-`…). `kubectl get all` liste les types d'objets les plus courants (pods, Services, Deployments, ReplicaSets), mais pas tous malgré son nom. Dans la boucle `for ip in …; do …; done`, `curl` appelle chaque machine : `-m 2` abandonne après 2 secondes, `-o /dev/null` jette la page, `-w "… %{http_code}"` n'affiche que le code de réponse HTTP (`200` = OK).

**Pourquoi :** on applique tout le dossier `k8s/` d'un coup, puis on vérifie que le site répond sur le port 30080 des trois machines.

```bash
# Copier le fichier complété du site dans k8s
cp tp/06-deploiement/30-front.yaml k8s/
# Appliquer tous les fichiers du dossier k8s (seuls ceux du site sont nouveaux)
kubectl apply -f k8s/
# Lister tous les objets courants du namespace huiteo
kubectl -n huiteo get all
# Interroger le port 30080 de chacune des trois machines et afficher le code HTTP
for ip in 10.10.0.10 10.10.0.11 10.10.0.12; do curl -s -m 2 -o /dev/null -w "$ip : %{http_code}\n" http://$ip:30080/; done
```

**Attendu :** `deployment.apps/front created` et `service/front created`, le reste `unchanged` ; dans `get all`, 5 pods `Running` (1 `postgres`, 2 `api`, 2 `front`), les Services `api` et `postgres` en `ClusterIP`, `front` en `NodePort` avec `8080:30080/TCP`, et les Deployments `api 2/2`, `front 2/2`, `postgres 1/1` ; puis trois lignes `10.10.0.10 : 200`, `10.10.0.11 : 200`, `10.10.0.12 : 200`.

Attendu : `200` sur les trois adresses, même `control-plane`, qui ne fait tourner aucun pod du site.

Ouvrez <http://10.10.0.11:30080> dans Firefox : les études s'affichent, le pied de page indique `site 1.0 · API 1.0 · servi par api-…`. Prenez un rendez-vous.

**Question 3** – Pourquoi le site répond-il sur l'IP de `control-plane` ? Quel composant rend cela possible ?

### 6. Port-forward : l'accès du développeur (5 min)

> **À savoir – rappel du TP 05 : `port-forward`, `&` et `kill %1`** : `kubectl port-forward service/front 8080:8080` ouvre un tunnel du port 8080 de votre poste (à gauche) vers le port 8080 du Service (à droite), à travers l'API Server, avec vos droits kubectl. Le `&` le lance en arrière-plan, `kill %1` l'arrête. Le site nginx fait suivre les adresses `/api/…` vers le Service `api` : appeler `/api/info` sur le site interroge donc l'API.

**Pourquoi :** Karim a besoin d'atteindre le site depuis son poste pour déboguer, sans rien ouvrir sur le réseau : le port-forward passe par l'API Server.

```bash
# Rediriger en arrière-plan le port 8080 de votre poste vers le Service front
kubectl -n huiteo port-forward service/front 8080:8080 >/dev/null 2>&1 &
# Laisser une seconde à la redirection pour s'établir
sleep 1
# Appeler l'API à travers le site, via la redirection locale
curl -s http://localhost:8080/api/info
# Arrêter la redirection lancée en arrière-plan
kill %1
```

**Attendu :** `[1] <numéro>` au lancement ; puis `{"hote":"api-…","message":"Bienvenue sur Huiteo","version":"1.0"}` ; après `kill %1`, rien, ou `[1]+ Terminated …`.

**Question 4** – NodePort ou port-forward : lequel donner aux clients de Huiteo, lequel à Karim pour déboguer ?

### 7. Plus d'exemplaires (12 min)

> **À savoir – répartition par le Service et la boucle de comptage** : quand un Service a plusieurs pods derrière lui, il répartit les connexions entre eux, au hasard. Le champ `hote` de `/api/info` donne le nom du pod qui a répondu. `$(seq 20)` produit les nombres de 1 à 20 (donc 20 tours de boucle) ; `jq -r .hote` extrait ce champ de la réponse JSON ; `sort | uniq -c` compte les réponses par pod (vu au TP 05). `kubectl scale` (vu au TP 05) est une commande impérative.

**Pourquoi :** Léa veut plusieurs exemplaires de l'API ; on en demande 4 par une commande, puis on vérifie que le Service répartit les requêtes entre eux.

```bash
# Passer l'API à 4 pods, par une commande impérative
kubectl -n huiteo scale deployment api --replicas=4
# Lister les pods de l'API avec leur nœud
kubectl -n huiteo get pods -l app=api -o wide
# Envoyer 20 requêtes au site et compter combien de fois chaque pod de l'API a répondu
for i in $(seq 20); do curl -s http://10.10.0.11:30080/api/info | jq -r .hote; done | sort | uniq -c
```

**Attendu :** `deployment.apps/api scaled` ; quatre pods `api-…` en `Running`, sur `worker-1` et `worker-2` ; puis quatre lignes du type `5 api-<suffixe>-<xxxxx>` (les nombres varient, leur total fait 20).

Les 20 requêtes sont réparties entre les 4 pods. Rechargez la page dans Firefox : le nom du pod dans le pied de page change.

Maintenant, réappliquez les fichiers :

**Pourquoi :** on rejoue les fichiers de `k8s/`, comme le ferait un collègue ou un outil de déploiement, et on regarde ce que devient le `scale`.

```bash
# Réappliquer tous les fichiers du dossier k8s
kubectl apply -f k8s/
# Afficher le Deployment de l'API et son nombre de pods
kubectl -n huiteo get deployment api
```

**Attendu :** `deployment.apps/api configured`, les autres objets `unchanged` ; puis `api   2/2   2   2   …` : le nombre de pods est revenu à celui du fichier.

**Question 5** – Combien de replicas après `kubectl apply` ? Pourquoi ? Que faut-il faire pour que Huiteo garde durablement 3 API ?

Faites-le : mettez `replicas: 3` dans `k8s/20-api.yaml`, puis `kubectl apply -f k8s/20-api.yaml` et vérifiez `3/3`.

### 8. Un aperçu de ce qui nous attend (3 min)

> **À savoir – supprimer par étiquette** : `kubectl delete pod -l app=postgres` supprime tous les pods qui portent l'étiquette `app=postgres` (ici, l'unique pod de la base), sans avoir à recopier son nom. Le Deployment `postgres` en recrée un aussitôt, comme au TP 05.

**Pourquoi :** on simule la perte du pod de la base (redémarrage, panne de nœud) pour voir ce que deviennent les rendez-vous.

```bash
# Supprimer le pod de la base (le Deployment en recrée un aussitôt)
kubectl -n huiteo delete pod -l app=postgres
# Attendre que le nouveau pod de la base soit prêt
kubectl -n huiteo rollout status deployment postgres
# Lister les rendez-vous enregistrés, à travers le site
curl -s http://10.10.0.11:30080/api/rendez-vous
```

**Attendu :** `pod "postgres-…" deleted` ; `deployment "postgres" successfully rolled out` ; puis `[]` : la liste des rendez-vous est vide. Si une erreur s'affiche à la place, la base finit de démarrer : relancez le `curl` quelques secondes plus tard.

**Question 6** – Où est passé votre rendez-vous ? (On le corrigera au TP 09.) Pourquoi le site a-t-il continué à afficher les études ?

Gardez tout en place : le TP 07 part de cet état.

## Questions de fin

7. Que se passe-t-il si le `selector` d'un Deployment ne correspond pas aux étiquettes de son gabarit de pod ?
8. Comment l'API trouve-t-elle la base avec seulement `DB_HOST=postgres` ?

## Bonus

- `kubectl -n huiteo get pods -o custom-columns=POD:.metadata.name,NŒUD:.spec.nodeName,IP:.status.podIP` (`custom-columns` : vous choisissez vos colonnes, sous la forme `TITRE:chemin.du.champ`)
- `kubectl diff -f k8s/` après avoir modifié un fichier : voir ce que `apply` changerait avant de l'appliquer.
