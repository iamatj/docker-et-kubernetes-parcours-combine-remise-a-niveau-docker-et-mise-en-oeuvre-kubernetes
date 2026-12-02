# TP 06 – Déployer Huiteo sur Kubernetes

| Durée | Branche | Correction |
|-------|---------|------------|
| 70 min (11h20 – 12h30) | `tp-06-deploiement` | `solutions/06-deploiement/` (`README.md` et `k8s/`) |

## L'incident

> Mardi, 10h. Vendredi, les études ouvrent leurs agendas de décembre. Léa veut Huiteo RDV sur le cluster avant, « et avec plusieurs exemplaires de l'API, au cas où ». Karim a déjà écrit le manifest de la base ; il reste l'API et le site.

## Objectifs

- Passer de l'impératif (`kubectl create`) au déclaratif (fichiers YAML dans Git, `kubectl apply`).
- Lire et corriger du YAML Kubernetes.
- Déployer les trois composants de Huiteo et les relier par des Services.
- Exposer le site hors du cluster (NodePort, port-forward) et changer le nombre de replicas.

## Point de départ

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

**Pourquoi :** plutôt que d'écrire un manifest de zéro, on demande à kubectl le YAML qu'il enverrait pour une commande impérative : c'est un bon brouillon pour le Deployment de l'API.

```bash
# Générer, sans rien créer, le YAML d'un Deployment api de 2 pods, image huiteo-api 1.0, port 8000
kubectl create deployment api --image=ghcr.io/iamatj/huiteo-api:1.0 --replicas=2 --port=8000 --dry-run=client -o yaml
```

**Attendu :** un document YAML qui commence par `apiVersion: apps/v1` et `kind: Deployment`, avec `metadata.name: api`, `spec.replicas: 2`, `spec.selector.matchLabels.app: api`, un `template` dont les `labels` valent `app: api`, un conteneur `huiteo-api` (image `ghcr.io/iamatj/huiteo-api:1.0`, `containerPort: 8000`), et `status: {}` à la fin. Aucune ligne `created`.

Rien n'est créé (`--dry-run=client`) : kubectl affiche le YAML qu'il aurait envoyé. C'est un bon point de départ pour écrire un manifest. Repérez `apiVersion`, `kind`, `metadata`, `spec`, `spec.selector`, `spec.template`.

### 2. Corriger un YAML cassé (10 min)

Le pod de cet exercice va dans le namespace `huiteo` : créez-le d'abord.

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

Ouvrez `tp/06-deploiement/20-api.yaml` et remplacez chaque `TODO-…` :

| Valeur à remplacer | Par |
|--------------------|-----|
| `TODO-etiquette` | `api` |
| `TODO-image-de-l-api` | `ghcr.io/iamatj/huiteo-api:1.0` |
| `TODO-nom-du-service-postgres` | le nom du Service de la base (`kubectl -n huiteo get svc`) |
| `TODO-port-du-service` | `8000` |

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

**Pourquoi :** le Service `api` n'a qu'une adresse interne ; pour l'essayer, on lance dans le namespace un petit pod qui l'appelle par son nom, puis disparaît.

```bash
# Lancer un pod busybox temporaire qui appelle http://api:8000/api/info, affiche la réponse et se supprime
kubectl -n huiteo run test --rm -i --restart=Never --image=mirror.gcr.io/library/busybox:1.37 -- wget -qO- -T 3 http://api:8000/api/info
```

Attendu : `{"hote":"api-…","message":"Bienvenue sur Huiteo","version":"1.0"}`, puis `pod "test" deleted` (selon la version de kubectl, la ligne peut se terminer par `from huiteo namespace`).

### 5. Le site et le NodePort (10 min)

Dans `tp/06-deploiement/30-front.yaml`, remplacez `TODO-image-du-site` par `ghcr.io/iamatj/huiteo-front:1.0`, puis écrivez le Service à la place du commentaire `TODO`, en vous inspirant de celui de l'API :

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

- `kubectl -n huiteo get pods -o custom-columns=POD:.metadata.name,NŒUD:.spec.nodeName,IP:.status.podIP`
- `kubectl diff -f k8s/` après avoir modifié un fichier : voir ce que `apply` changerait avant de l'appliquer.
