# TP 09 – Stockage persistant

| Durée | Branche | Correction |
|-------|---------|------------|
| 65 min (9h25 – 10h30) | `tp-09-stockage` | `solutions/09-stockage/` (`README.md` et `k8s/10-postgres.yaml`) |

## L'incident

> Jeudi, 6h50. Le nœud `worker-2` a redémarré pendant la nuit (mise à jour de sécurité). Le pod PostgreSQL a été recréé ailleurs, tout neuf : 47 rendez-vous de signature ont disparu. Léa a passé la matinée au téléphone avec des études en colère : des clients se sont déplacés pour rien.

**La base en 3 temps** : ce TP change trois fois la façon dont Kubernetes gère PostgreSQL.

| Étapes | Objet qui gère la base | Où sont les données | Comment le pod est remplacé |
|--------|------------------------|---------------------|-----------------------------|
| A | Deployment | `emptyDir` : effacé avec le pod | aucune `strategy` dans `k8s/10-postgres.yaml`, donc rolling update par défaut |
| B – C | Deployment | PVC `donnees-postgres` (volume `local-path`, politique `Delete`) | `strategy: Recreate` : un rolling update lancerait un 2e PostgreSQL sur le même volume `RWO` avant d'arrêter le premier |
| D | StatefulSet | PVC `donnees-postgres-0`, créé par le StatefulSet (classe `local-path-retain`) | plus besoin de `Recreate` : un StatefulSet ne lance jamais deux `postgres-0` à la fois (le champ `strategy` n'existe d'ailleurs pas pour lui) |

> **Où taper les commandes** : toutes les commandes se tapent dans le terminal de **`client`**. Quand une commande doit agir sur un autre nœud, elle commence par `ssh formation@<nœud>` : la commande entre apostrophes s'exécute là-bas, le résultat s'affiche ici, et vous restez sur `client`.

## Objectifs

- Comprendre pourquoi un `emptyDir` ne suffit pas pour une base.
- Demander un volume persistant (PVC), le voir provisionné dynamiquement par une StorageClass (PV).
- Comparer les politiques de rétention `Delete` et `Retain`.
- Passer la base en StatefulSet, sans perdre les données.

## Point de départ (10 min)

**Pourquoi :** vous repartez d'un état propre et identique pour tous : la branche du TP contient la base de Huiteo encore stockée dans un `emptyDir`, comme le jour de l'incident.

```bash
# Se placer dans le dépôt de Huiteo
cd ~/huiteo
# Récupérer les branches à jour depuis le dépôt distant
git fetch
# Mettre de côté vos modifications du TP précédent (fichiers nouveaux compris)
git stash -u
# Passer sur la branche de ce TP
git checkout tp-09-stockage
```

**Attendu :** `Saved working directory …` (ou `No local changes to save`), puis `Switched to branch 'tp-09-stockage'`.

**Ce que ça montre :** votre travail du TP 08 est rangé, et vous êtes sur la branche du TP 09, base encore sur `emptyDir`.

### Lire les manifestes avant de les appliquer

> **À savoir – anatomie d'un manifeste Kubernetes** : chaque objet (plusieurs par fichier, séparés par `---`) a les mêmes blocs :
> - `apiVersion` : `groupe/version`. Le groupe de base n'a pas de nom : `v1` (Namespace, ConfigMap, Secret, Service, PVC, Pod) ; les objets qui gèrent des pods sont en `apps/v1` (Deployment, StatefulSet).
> - `kind` : le type d'objet.
> - `metadata` : `name`, `namespace: huiteo`, `labels` (ici `partie-de: huiteo` partout).
> - `spec` : l'état **voulu**. Le `status`, état **réel**, c'est Kubernetes qui l'écrit. La ConfigMap et le Secret ont `data` à la place de `spec`.
>
> `kubectl apply -f k8s/` lit le dossier dans l'ordre alphabétique : le numéro en tête fait créer le namespace (`00`) en premier.

**Pourquoi :** avant d'envoyer quoi que ce soit au cluster, on regarde ce qu'on lui envoie. On commence par les trois fichiers les plus courts.

```bash
# Lister les manifestes de départ (le numéro fixe l'ordre d'application)
ls k8s/
# Le Namespace : apiVersion v1, kind, metadata, et rien d'autre
cat k8s/00-namespace.yaml
# La ConfigMap : rangée dans le namespace huiteo, des valeurs sous data
cat k8s/01-configmap.yaml
```

**Attendu :** sept fichiers, de `00-namespace.yaml` à `31-front-lb.yaml` ; le Namespace (`apiVersion: v1`, `kind: Namespace`, un `metadata` et rien d'autre) ; la ConfigMap `huiteo-config`, `namespace: huiteo`, avec sous `data:` `DB_HOST: postgres` et `DB_NAME: huiteo`.

**Ce que ça montre :** même les objets les plus simples suivent l'anatomie ci-dessus. La ConfigMap donne à l'API l'adresse de la base : `postgres`, le nom de son Service.

> **À savoir – `type: Opaque` d'un Secret** : `Opaque` est le type générique, des clés libres (`DB_USER`, `DB_PASSWORD`) que Kubernetes ne vérifie pas ; c'est ce que produit `kubectl create secret generic`. Les valeurs sous `data` sont en base64 (`aHVpdGVv` = `huiteo`) : encodées, pas chiffrées.

```bash
# Le Secret : type Opaque et valeurs encodées en base64 sous data
cat k8s/02-secret.yaml
```

**Attendu :** `kind: Secret`, `name: huiteo-db`, `type: Opaque`, et sous `data:` `DB_USER: aHVpdGVv` et `DB_PASSWORD: TmVpZ2UtMjAyNg==`.

**Ce que ça montre :** un Secret a la même forme qu'une ConfigMap ; ses valeurs sont seulement encodées, toute personne qui lit le fichier peut les décoder.

> **À savoir – lire un Deployment** : `replicas` est le nombre de pods voulu, `selector.matchLabels` dit quels pods sont les siens, `template` est le gabarit des pods (avec sa liste `containers:`, ici un conteneur par pod). `strategy` dit comment remplacer les pods : `RollingUpdate`, petit à petit (dans `20-api.yaml`, `maxSurge: 1` et `maxUnavailable: 0` : jamais moins de 3 pods disponibles ; `minReadySeconds: 5` : un pod neuf doit rester prêt 5 s pour compter), ou `Recreate`, tout arrêter puis relancer. `10-postgres.yaml` n'a pas de `strategy` : rolling update par défaut ; on y ajoutera `Recreate` à l'étape B.

**Pourquoi :** la base et l'API sont les deux objets qu'on va manipuler aujourd'hui. On y repère les blocs de l'anatomie et les champs ci-dessus.

```bash
# La base : un Deployment (apps/v1) et un Service (v1) séparés par ---
cat k8s/10-postgres.yaml
# L'API : stratégie de mise à jour, minReadySeconds, liste containers
cat k8s/20-api.yaml
```

**Attendu :** pour la base, `apiVersion: apps/v1`, `kind: Deployment`, `replicas: 1`, pas de `strategy`, un conteneur `- name: postgres` qui monte `donnees` sur `/var/lib/postgresql/data`, et tout en bas `emptyDir: {}` ; puis `---` et un `kind: Service`. Pour l'API : `replicas: 3`, le bloc `strategy`, `minReadySeconds: 5`.

**Ce que ça montre :** la base range ses fichiers dans un `emptyDir`, la cause de l'incident ; et faute de `strategy`, elle serait remplacée en rolling update, comme l'API.

### Appliquer l'état de départ

> **À savoir – StorageClass** : une « fabrique » de volumes, sans namespace : quand une application demande du stockage, elle crée le volume. `RECLAIMPOLICY` dit ce que deviennent les données quand on n'en veut plus (`Delete` ou `Retain`, étape C) ; `VOLUMEBINDINGMODE` `WaitForFirstConsumer` : le volume n'est créé que lorsqu'un pod l'utilise ; `(default)` marque la fabrique utilisée quand on n'en précise aucune.

**Pourquoi :** on envoie au cluster les manifestes qu'on vient de lire, puis on vérifie quelles StorageClass le cluster propose.

```bash
# Appliquer l'état de départ : namespace, configuration, base, API, site
kubectl apply -f k8s/
# Attendre que l'API soit déployée et prête avant de continuer
kubectl -n huiteo rollout status deployment api
# Lister les StorageClass : les « fabriques » de volumes du cluster
kubectl get storageclass
```

**Attendu :** `deployment "api" successfully rolled out`, puis `local-path (default)` en `Delete` et `local-path-retain` en `Retain`, toutes deux `rancher.io/local-path` et `WaitForFirstConsumer`.

**Ce que ça montre :** Huiteo tourne dans son état de départ. Le cluster a deux fabriques qui créent un dossier sur un nœud (`/opt/local-path-provisioner`) et ne diffèrent que par le sort des données ; sur un cloud, une StorageClass créerait un disque réseau.

### Voulu et réel : l'objet tel que l'API le renvoie

> **À savoir – JSON et `jsonpath`** : l'API stocke et renvoie les objets en JSON ; `-o json` affiche l'objet entier tel que le cluster le connaît, **avec son `status`**. `-o jsonpath='{.status.phase}'` en extrait un seul champ, pour réutiliser une valeur exacte dans la commande suivante ; `{"\n"}` ajoute un retour à la ligne.

**Pourquoi :** on voit de ses yeux la différence entre ce qu'on a écrit (`spec`) et ce que Kubernetes constate (`status`).

```bash
# Le Namespace tel que l'API le renvoie : du JSON, avec ce que Kubernetes a ajouté
kubectl get namespace huiteo -o json
# Un seul champ de ce document : l'état réel du namespace
kubectl get namespace huiteo -o jsonpath='{.status.phase}{"\n"}'
# Voulu (spec) et réel (status) côte à côte pour l'API
kubectl -n huiteo get deployment api -o jsonpath='{.spec.replicas}{" voulus, "}{.status.readyReplicas}{" prêts"}{"\n"}'
```

**Attendu :** un JSON plus riche que notre fichier (`creationTimestamp`, `uid`, étiquette `kubernetes.io/metadata.name`) qui finit par `"status": { "phase": "Active" }` ; puis `Active` ; puis `3 voulus, 3 prêts`.

**Ce que ça montre :** Kubernetes complète l'objet et écrit lui-même le `status`, que vous n'avez jamais écrit. `jsonpath` met côte à côte le voulu (`spec.replicas`) et le réel (`status.readyReplicas`).

## Étapes

### A. Constater la perte (6 min)

> [!WARNING]
> **À ne pas oublier : prenez deux rendez-vous dans Firefox** (<http://10.10.0.201>) **avant de continuer.** Sans eux, le compteur reste à `0` et l'étape ne montre rien.

Puis :

> **À savoir – `emptyDir`** : un dossier vide créé sur le nœud au démarrage du pod et effacé avec lui ; il survit au redémarrage d'un conteneur, pas à la disparition du pod. C'est là que la base range aujourd'hui ses fichiers.

> **Rappel – `curl`, `jq`, `-l`** : `curl -s … | jq length` compte les rendez-vous renvoyés par l'API ; `-l app=postgres` vise le pod par son étiquette, et le Deployment en recrée aussitôt un neuf.

**Pourquoi :** on rejoue l'incident de jeudi. La base garde ses fichiers dans un `emptyDir`, qui naît et meurt avec le pod : si le pod disparaît, les rendez-vous aussi.

```bash
# Compter les rendez-vous enregistrés (vous venez d'en prendre deux)
curl -s http://10.10.0.201/api/rendez-vous | jq length
# Simuler la panne : supprimer le pod PostgreSQL (le Deployment en recrée un)
kubectl -n huiteo delete pod -l app=postgres
# Attendre que le nouveau pod PostgreSQL soit prêt
kubectl -n huiteo rollout status deployment postgres
# Laisser quelques secondes à la base pour accepter les connexions
sleep 5
# Recompter les rendez-vous après la panne
curl -s http://10.10.0.201/api/rendez-vous | jq length
```

**Attendu :** `2`, puis `0`.

**Ce que ça montre :** le Deployment a bien recréé la base, mais avec un `emptyDir` neuf et vide : les rendez-vous sont partis avec l'ancien pod, exactement comme jeudi.

**Question 1** – Où était stockée la base ? Pourquoi un `emptyDir` disparaît-il avec le pod, et dans quel cas est-il quand même utile ?

### B. Un PVC pour la base (17 min)

> **À savoir – PVC et PV** : un PersistentVolumeClaim (PVC, rangé dans le namespace) est une *demande* de stockage ; le PersistentVolume (PV, sans namespace) est le *volume réel* que la StorageClass fabrique pour y répondre : le bon de commande et le colis livré. `11-pvc-postgres.yaml` demande `1Gi` en `ReadWriteOnce` (`RWO` : un seul nœud à la fois) à la classe `local-path`. Dans `kubectl get pvc`, `STATUS` passe de `Pending` (en attente) à `Bound` (lié au PV indiqué dans `VOLUME`).

**Pourquoi :** une base a besoin d'un volume qui vit indépendamment du pod. On le demande avec un PersistentVolumeClaim (PVC) ; la StorageClass `local-path` fabriquera le volume (PV) automatiquement. On lit d'abord la demande fournie.

```bash
# Lister les fichiers fournis par le TP
ls tp/09-stockage/
# Lire la demande de volume avant de l'appliquer
cat tp/09-stockage/11-pvc-postgres.yaml
# Copier la demande de volume fournie dans le dossier des manifestes
cp tp/09-stockage/11-pvc-postgres.yaml k8s/
# Créer la demande de volume (PVC) « donnees-postgres »
kubectl apply -f k8s/11-pvc-postgres.yaml
# Regarder l'état de la demande
kubectl -n huiteo get pvc
```

**Attendu :** quatre fichiers dans `tp/09-stockage/` ; `persistentvolumeclaim/donnees-postgres created` ; le PVC `donnees-postgres` en `Pending`, sans `VOLUME`.

**Ce que ça montre :** la demande est enregistrée, mais aucun volume n'existe encore : avec `WaitForFirstConsumer`, la fabrique attend qu'un pod utilise le PVC pour savoir sur quel nœud le créer.

Modifiez `k8s/10-postgres.yaml` (trois changements, tous dans le Deployment, au-dessus du `---`) :

1. ajoutez la stratégie qui arrête l'ancien pod avant de lancer le nouveau, **au même niveau que `replicas: 1`** (2 espaces, comme `replicas:` et `selector:`), entre ces deux lignes ; `type:` est à l'intérieur, à 4 espaces :

   > **Rappel – stratégie de mise à jour** : un rolling update lance le nouveau pod avant d'arrêter l'ancien ; `Recreate` arrête l'ancien d'abord.

   **Pourquoi :** deux PostgreSQL ne doivent jamais écrire en même temps dans les mêmes fichiers. Or `RWO` limite le volume à un seul **nœud**, pas à un seul pod : un rolling update démarrerait le nouveau PostgreSQL sur ce même nœud, branché sur le même volume, avant d'arrêter l'ancien.

   ```yaml
     strategy:
       type: Recreate   # on arrête l'ancien pod avant de créer le nouveau
   ```

2. à la **fin** de la liste `env` du conteneur, après le bloc `- name: POSTGRES_PASSWORD` (après sa ligne `key: DB_PASSWORD`) et avant `ports:`, ajoutez une entrée au même niveau que les autres `- name:` (12 espaces avant le tiret) :

   > **À savoir – `PGDATA`** : indique à l'image PostgreSQL le dossier où ranger ses fichiers ; ici un sous-dossier `pgdata` du volume, qu'on verra sur le nœud.

   **Pourquoi :** la base occupe un sous-dossier qui lui est réservé dans le volume ; c'est aussi le réglage que vous retrouverez dans le StatefulSet de l'étape D (mêmes lignes `- name: PGDATA`).

   ```yaml
               - name: PGDATA
                 value: /var/lib/postgresql/data/pgdata   # sous-dossier du volume
   ```

3. tout en bas du Deployment, dans `volumes:`, remplacez la ligne `emptyDir: {}` du volume `donnees` par le bloc `persistentVolumeClaim` (même retrait que `emptyDir`, 10 espaces) :

   > **À savoir – `volumes` et `volumeMounts`** : le pod déclare ses volumes (`volumes:`) et le conteneur les monte (`volumeMounts`). Le montage `donnees` reste le même ; seule sa source change : le PVC nommé par `claimName`.

   **Pourquoi :** le volume `donnees` du pod ne sera plus un dossier jetable, mais le volume persistant demandé par le PVC.

   ```yaml
         volumes:
           - name: donnees
             persistentVolumeClaim:
               claimName: donnees-postgres   # le nom du PVC créé plus haut
   ```

**Aperçu** : voici le Deployment après les trois changements (les parties inchangées sont résumées par des lignes `# (…)`). Comparez avec votre fichier : `strategy` au même niveau que `replicas`, `PGDATA` en dernier dans `env`, `persistentVolumeClaim` à la place de `emptyDir: {}`.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: postgres
  # (namespace et labels inchangés)
spec:
  replicas: 1
  strategy:
    type: Recreate
  selector:
    matchLabels:
      app: postgres
  template:
    # (metadata du gabarit inchangé)
    spec:
      containers:
        - name: postgres
          image: mirror.gcr.io/library/postgres:17-alpine
          env:
            # (POSTGRES_DB et POSTGRES_USER inchangés)
            - name: POSTGRES_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: huiteo-db
                  key: DB_PASSWORD
            - name: PGDATA
              value: /var/lib/postgresql/data/pgdata
          ports:
            - containerPort: 5432
          # (readinessProbe inchangée)
          volumeMounts:
            - name: donnees
              mountPath: /var/lib/postgresql/data
      volumes:
        - name: donnees
          persistentVolumeClaim:
            claimName: donnees-postgres
```

> **À savoir – `--dry-run=server`** : l'API vérifie entièrement le fichier **sans rien modifier** dans le cluster. Une faute d'indentation y apparaît (`unknown field …` ou `error converting YAML to JSON`), avec le champ ou la ligne en cause.

**Pourquoi :** une faute d'indentation est vite arrivée dans un YAML modifié à la main. On fait vérifier le fichier par l'API avant de l'appliquer pour de bon.

```bash
# Faire vérifier le fichier modifié par l'API, sans rien changer dans le cluster
kubectl apply -f k8s/10-postgres.yaml --dry-run=server
```

**Attendu :** `deployment.apps/postgres configured (server dry run)` et `service/postgres unchanged (server dry run)`, sans erreur. En cas d'erreur, corrigez le fichier d'après l'aperçu et relancez la vérification.

**Ce que ça montre :** l'API accepte vos trois changements ; seul le Deployment changera, le Service reste tel quel. Rien n'est encore appliqué.

> **À savoir – `kubectl get pv`** : pas de `-n`, un PV n'appartient à aucun namespace. Son nom `pvc-…` est généré ; `RECLAIM POLICY` dit ce qui arrivera au volume quand son PVC sera supprimé, `CLAIM` donne ce PVC (`namespace/nom`).

**Pourquoi :** on applique la nouvelle version de la base. Le pod qui utilise le PVC déclenche la création du volume sur son nœud.

```bash
# Appliquer la base modifiée (Recreate, PGDATA, volume persistant)
kubectl apply -f k8s/10-postgres.yaml
# Attendre que le nouveau pod PostgreSQL soit prêt
kubectl -n huiteo rollout status deployment postgres
# Revoir la demande de volume : elle doit être satisfaite
kubectl -n huiteo get pvc
# Lister les volumes persistants (objets sans namespace)
kubectl get pv
```

**Attendu :** `deployment "postgres" successfully rolled out` ; le PVC `donnees-postgres` en `Bound` sur un `pvc-…` (`1Gi`, `RWO`) ; le PV `pvc-…` en `Bound`, `RECLAIM POLICY` `Delete`, `CLAIM` `huiteo/donnees-postgres`.

**Ce que ça montre :** le premier pod qui utilise le PVC a déclenché la fabrication du volume : la demande est satisfaite par un PV créé automatiquement, en politique `Delete` (classe `local-path`).

> [!WARNING]
> **À ne pas oublier : prenez un rendez-vous dans Firefox avant de continuer.** C'est lui qui doit survivre à la panne.

Puis recommencez la panne :

**Pourquoi :** on vérifie que le volume persistant tient sa promesse : les données survivent à la disparition du pod.

```bash
# Compter les rendez-vous avant la panne
curl -s http://10.10.0.201/api/rendez-vous | jq length
# Rejouer la panne : supprimer le pod PostgreSQL
kubectl -n huiteo delete pod -l app=postgres
# Attendre que le pod recréé soit prêt
kubectl -n huiteo rollout status deployment postgres
# Laisser quelques secondes à la base pour accepter les connexions
sleep 5
# Recompter les rendez-vous après la panne
curl -s http://10.10.0.201/api/rendez-vous | jq length
```

**Attendu :** le même nombre avant et après (par exemple `1` et `1`).

**Ce que ça montre :** cette fois, le pod recréé retrouve le même volume : les données vivent dans le PV, plus dans le pod.

Allez voir le volume sur le disque :

> **À savoir – un volume sur un nœud** : un PV `local-path` est un dossier sur un seul nœud, et son affinité de nœud (`nodeAffinity`) oblige tout pod qui l'utilise à tourner sur ce nœud. Selon la version du provisionneur, son chemin est dans `.spec.local.path` ou dans `.spec.hostPath.path` : la commande demande les deux, celui qui manque n'affiche rien.

> **Rappel – ranger une valeur dans une variable** (TP 05, TP 08) : `VAR=$(commande)` range la sortie d'une commande, `echo $VAR` la vérifie ; on lance d'abord la commande seule pour voir ce qu'elle renvoie, et on évite ainsi de recopier à la main un nom comme `pvc-3f2a…`. Sans `{"\n"}`, la valeur s'affiche collée à l'invite : c'est normal.

**Pourquoi :** un PV `local-path` n'est qu'un dossier sur le disque d'un nœud. On retrouve d'abord le nom de ce PV, puis son dossier et le nœud qui le porte.

```bash
# Voir le PVC entier en YAML : le nom du PV est dans spec.volumeName
kubectl -n huiteo get pvc donnees-postgres -o yaml
# Lire seulement ce champ : le nom du PV attaché au PVC de la base
kubectl -n huiteo get pvc donnees-postgres -o jsonpath='{.spec.volumeName}'
# Récupérer le nom du PV attaché au PVC de la base
PV=$(kubectl -n huiteo get pvc donnees-postgres -o jsonpath='{.spec.volumeName}')
# Vérifier ce que contient la variable
echo $PV
# Afficher le chemin du volume sur le nœud, et le nom de ce nœud
kubectl get pv $PV -o jsonpath='{.spec.local.path}{.spec.hostPath.path}{"  sur  "}{.spec.nodeAffinity.required.nodeSelectorTerms[0].matchExpressions[0].values[0]}{"\n"}'
```

**Attendu :** `volumeName: pvc-…` sous `spec:` ; ce même nom seul (collé à l'invite), puis après `echo` ; enfin `/opt/local-path-provisioner/pvc-…_huiteo_donnees-postgres  sur  worker-1` (ou `worker-2`).

**Ce que ça montre :** le nom généré du PV est rangé dans `$PV` sans être recopié ; et ce PV n'est qu'un dossier sur le disque d'un seul nœud.

> **Rappel – `ssh`** (TP 05) : `ssh formation@$NOEUD "…"` exécute la commande sur le nœud et affiche le résultat ici. `$NOEUD` et `${PV}` sont remplacés sur `client` avant l'envoi (accolades car `PV` est suivi de `_`). `.items[0]` prend le premier pod de la liste renvoyée par `-l`.

**Pourquoi :** le pod de la base tourne forcément sur le nœud du volume (affinité). On récupère ce nœud, puis on va voir le dossier du volume et ce qu'il contient.

```bash
# Voir sur quel nœud tourne le pod PostgreSQL
kubectl -n huiteo get pod -l app=postgres -o jsonpath='{.items[0].spec.nodeName}'
# Récupérer le nœud où tourne le pod PostgreSQL
NOEUD=$(kubectl -n huiteo get pod -l app=postgres -o jsonpath='{.items[0].spec.nodeName}')
# Vérifier ce que contient la variable
echo $NOEUD
# [client → $NOEUD] Se connecter à ce nœud et lister le dossier du volume
ssh formation@$NOEUD "sudo ls /opt/local-path-provisioner/ | grep donnees-postgres"
# [client → $NOEUD] Lister le contenu de ce dossier : le sous-dossier pgdata choisi par PGDATA
ssh formation@$NOEUD "sudo ls /opt/local-path-provisioner/${PV}_huiteo_donnees-postgres"
```

**Attendu :** `worker-1` (ou `worker-2`), le même nœud que dans la ligne `… sur …` ; sur ce nœud, le dossier `pvc-…_huiteo_donnees-postgres` ; enfin son contenu : `pgdata`.

**Ce que ça montre :** la base tourne bien sur le nœud qui porte son volume, et ses fichiers sont dans le sous-dossier `pgdata` choisi par `PGDATA`.

**Question 2** – Pourquoi la stratégie `Recreate` ? Que se passerait-il si le nœud du volume tombait définitivement ?

### C. Rétention : Delete ou Retain (9 min)

> **À savoir – politique de rétention** (*reclaim policy*) : quand on supprime le PVC, `Delete` efface le PV et ses données ; `Retain` garde le PV, qui passe en `Released` (libéré mais pas réutilisable), et les données, à nettoyer à la main. `pvc-essai-retain.yaml` crée un PVC `essai-retain` en `local-path-retain` et un Pod busybox qui écrit la date dans `/donnees/preuve.txt`, sur ce volume.

> **À savoir – `kubectl wait` et `kubectl exec`** : `wait --for=condition=Ready` attend que le pod soit prêt (90 s au plus) ; `exec <pod> -- <commande>` lance une commande dans son conteneur, comme `docker exec`.

**Pourquoi :** la politique de rétention décide du sort des données quand on supprime la demande de volume. On l'essaie sur un petit volume de test en `Retain`, sans toucher à la base. On lit d'abord le fichier d'essai.

```bash
# Lire le fichier d'essai : un PVC en local-path-retain et un pod qui écrit dedans
cat tp/09-stockage/pvc-essai-retain.yaml
# Créer un PVC en local-path-retain et un pod qui écrit la date dedans
kubectl apply -f tp/09-stockage/pvc-essai-retain.yaml
# Attendre que le pod d'essai soit prêt (90 s maximum)
kubectl -n huiteo wait --for=condition=Ready pod/essai-retain --timeout=90s
# Lire le fichier écrit par le pod dans le volume
kubectl -n huiteo exec essai-retain -- cat /donnees/preuve.txt
# Lister les PV : celui d'essai-retain est apparu, en Retain
kubectl get pv
# Supprimer le pod et sa demande de volume
kubectl delete -f tp/09-stockage/pvc-essai-retain.yaml
# Relister les PV pour voir ce qu'est devenu le volume
kubectl get pv
```

**Attendu :** `pod/essai-retain condition met` ; une date (ex. `Wed Dec  2 09:52:11 UTC 2026`) ; un second PV `100Mi`, `Retain`, `CLAIM` `huiteo/essai-retain` ; la suppression prend environ 30 secondes (le pod doit s'arrêter), puis ce PV est en `Released`, toujours présent.

**Ce que ça montre :** le pod a bien écrit dans un volume en `Retain`. La demande supprimée, le PV reste là en `Released` : Kubernetes garde les données et ne redonne ce volume à personne.

> **À savoir – filtre jsonpath** : `?(@.spec.claimRef.name=="essai-retain")` ne garde que le PV dont la demande d'origine s'appelait `essai-retain`. On vérifie toujours avec `echo` ce qu'on va supprimer.

**Pourquoi :** un PV `Released` ne sert plus à rien mais reste là : c'est à l'administrateur de le supprimer à la main.

```bash
# Voir le nom du PV qui servait la demande essai-retain
kubectl get pv -o jsonpath='{.items[?(@.spec.claimRef.name=="essai-retain")].metadata.name}'
# Retrouver le PV qui servait la demande essai-retain
PV_RETAIN=$(kubectl get pv -o jsonpath='{.items[?(@.spec.claimRef.name=="essai-retain")].metadata.name}')
# Vérifier qu'on a bien trouvé un nom
echo $PV_RETAIN
# Supprimer l'objet PV dans Kubernetes
kubectl delete pv $PV_RETAIN
```

**Attendu :** un nom `pvc-…` (collé à l'invite), le même après `echo`, puis `persistentvolume "pvc-…" deleted`.

**Ce que ça montre :** un PV `Released` ne disparaît pas tout seul : on l'a retrouvé par sa demande d'origine, puis supprimé à la main.

**Question 3** – Le dossier du volume existe-t-il encore sur le nœud après `kubectl delete pv` ? Quelle politique choisir pour la base de Huiteo, et pourquoi ? Avec `Delete`, que se passe-t-il quand on supprime le PVC ?

### D. Un StatefulSet pour la base (21 min)

Un Deployment avec un PVC marche pour **une** base. Un StatefulSet donne à chaque pod un nom stable (`postgres-0`), son propre volume, et un ordre de démarrage : c'est l'objet prévu pour les applications avec état.

> **À savoir – StatefulSet et Service headless** : un StatefulSet donne à chaque pod une identité fixe : un nom numéroté (`postgres-0`) qui ne change pas quand le pod est recréé, et son propre PVC, créé depuis `volumeClaimTemplates` (`donnees-postgres-0`). Son `serviceName` désigne un Service headless (`clusterIP: None`) : pas d'IP virtuelle, le DNS renvoie directement l'IP de chaque pod, sous le nom `<pod>.<service>.<namespace>.svc.cluster.local`.

**Pourquoi :** ce fichier va remplacer la base ; on le lit en entier avant de le copier et de l'appliquer. `cat -n` numérote les lignes, pour suivre l'explication ci-dessous.

```bash
# Lire le StatefulSet fourni, lignes numérotées
cat -n tp/09-stockage/10-postgres-statefulset.yaml
```

**Attendu :** 91 lignes, trois objets séparés par `---` (lignes 62 et 76) : un StatefulSet, le Service `postgres`, le Service `postgres-headless`.

**Ce que ça montre :** ce seul fichier remplace le Deployment et le PVC écrit à la main ; le tableau ci-dessous détaille les différences.

**Ce qu'on lit, ligne par ligne, comparé au Deployment de l'étape B :**

| Lignes du fichier | Ce que ça dit | Différence avec le Deployment de l'étape B |
|-------------------|---------------|--------------------------------------------|
| 2-3 `apiVersion: apps/v1`, `kind: StatefulSet` | même groupe `apps` que le Deployment, autre type d'objet | `kind: Deployment` |
| 5 `name: postgres` | le pod s'appellera `postgres-0` (nom du StatefulSet + numéro) | le pod avait un nom aléatoire (`postgres-7c9f…-x2kq`), nouveau à chaque recréation |
| 10 `serviceName: postgres-headless` | le Service headless qui donnera un nom DNS à **chaque** pod | n'existait pas |
| 11-20 `replicas: 1`, `selector`, `template` (`app: postgres`) | identiques à votre Deployment | identiques |
| 22 `terminationGracePeriodSeconds: 30` | 30 s laissées à PostgreSQL pour s'arrêter proprement avant d'être tué | non précisé |
| 24-52 conteneur `postgres`, `env` avec `PGDATA` (42-43), `volumeMounts` `donnees` sur `/var/lib/postgresql/data` | le même conteneur que celui de l'étape B | identique, y compris `PGDATA` |
| (aucune ligne) | pas de `strategy` : ce champ n'existe pas pour un StatefulSet, qui ne lance jamais deux `postgres-0` à la fois | `strategy: Recreate` ajouté à la main |
| (aucune ligne) | pas de bloc `volumes:` dans le gabarit | `volumes:` / `persistentVolumeClaim` / `claimName: donnees-postgres` |
| 53-61 `volumeClaimTemplates`, `name: donnees`, `accessModes: ["ReadWriteOnce"]`, `storageClassName: local-path-retain`, `storage: 1Gi` | un gabarit de PVC : le StatefulSet crée **lui-même** le PVC `donnees-postgres-0` (`donnees` + `-` + `postgres-0`), en `Retain` | le PVC `donnees-postgres` était créé à la main (`11-pvc-postgres.yaml`), en `local-path` (`Delete`) |
| 63-75 Service `postgres` | le Service normal, inchangé : il garde le nom `postgres` que l'API utilise (`DB_HOST: postgres` dans la ConfigMap) | identique |
| 77-91 Service `postgres-headless`, `clusterIP: None` | pas d'IP virtuelle : un nom DNS par pod, `postgres-0.postgres-headless` | n'existait pas |

**Ce qu'on observera ensuite :** le pod s'appellera `postgres-0` et son PVC `donnees-postgres-0` ; un `postgres-0` supprimé reviendra **sous le même nom et avec le même volume** ; `nslookup postgres-0.postgres-headless.huiteo.svc.cluster.local` renverra l'IP de ce pod.

**Pourquoi c'est l'objet adapté à une base :** une base n'est pas un pod interchangeable : elle possède ses données. Le StatefulSet attache durablement un volume à une identité (`postgres-0` ↔ `donnees-postgres-0`), ne la lance jamais en double, l'arrête proprement, et lui donne une adresse DNS à elle. Il ne réplique pas la base pour autant (question 7).

Le StatefulSet aura un **nouveau** volume. Pour garder les rendez-vous, on sauvegarde la base, puis on la restaure.

> [!WARNING]
> **À ne pas oublier : vérifiez qu'il y a des rendez-vous à sauvegarder** : `curl -s http://10.10.0.201/api/rendez-vous | jq length` doit afficher au moins `1`. Sinon, prenez-en un dans Firefox maintenant : avec `0`, la restauration ne prouvera rien.


> **À savoir – `pg_dump`** : l'outil de sauvegarde de PostgreSQL écrit toute la base en SQL (les tables, puis les données en blocs `COPY`). Le `>` est lu par le shell de `client` : `/tmp/huiteo.sql` est créé sur votre poste, pas dans le pod. `$?` donne le code de retour de la commande précédente (`0` = succès).

**Pourquoi :** on va remplacer la base et son volume. Avant de toucher à quoi que ce soit, on fait une sauvegarde et on vérifie qu'elle est bonne.

```bash
# Sauvegarder la base huiteo (utilisateur huiteo) dans un fichier sur votre poste
kubectl -n huiteo exec deployment/postgres -- pg_dump -U huiteo huiteo > /tmp/huiteo.sql
# Vérifier la sauvegarde : code de retour, nombre de lignes, nombre de blocs de données
echo "code de retour : $?"; wc -l /tmp/huiteo.sql; grep -c 'INSERT\|COPY' /tmp/huiteo.sql
```

**Attendu :** `code de retour : 0`, un fichier d'une centaine de lignes au plus, et `2` (un bloc `COPY` par table).

**Ce que ça montre :** la sauvegarde a réussi et contient les données des deux tables : on peut maintenant toucher à l'ancienne base.

Ensuite, remplacez la base :

> **À savoir – suivre un StatefulSet** : `rollout status statefulset postgres` attend ses pods comme pour un Deployment ; `get statefulset,pod,pvc -l app=postgres` affiche trois types d'objets d'un coup, filtrés par la même étiquette.

**Pourquoi :** la sauvegarde est vérifiée, on peut retirer l'ancienne base (Deployment et PVC) et installer le StatefulSet à sa place.

```bash
# Supprimer l'ancienne base (le Deployment)
kubectl -n huiteo delete deployment postgres
# Supprimer son PVC : en politique Delete, le PV et les données partent avec
kubectl -n huiteo delete pvc donnees-postgres
# Retirer le manifeste du PVC, qui ne sert plus
rm k8s/11-pvc-postgres.yaml
# Remplacer le manifeste de la base par le StatefulSet
cp tp/09-stockage/10-postgres-statefulset.yaml k8s/10-postgres.yaml
# Créer le StatefulSet et les deux Services (postgres et postgres-headless)
kubectl apply -f k8s/10-postgres.yaml
# Attendre que le pod postgres-0 soit prêt
kubectl -n huiteo rollout status statefulset postgres
# Voir ensemble le StatefulSet, son pod et son volume
kubectl -n huiteo get statefulset,pod,pvc -l app=postgres
# Lister toutes les demandes de volume du namespace
kubectl -n huiteo get pvc
```

**Attendu :** `deployment.apps "postgres" deleted`, `persistentvolumeclaim "donnees-postgres" deleted` ; `statefulset.apps/postgres created`, `service/postgres unchanged` (ou `configured`), `service/postgres-headless created` ; `pod/postgres-0` `1/1 Running` ; un seul PVC, `donnees-postgres-0`, `Bound`, classe `local-path-retain`.

**Ce que ça montre :** `postgres-0` et `donnees-postgres-0` : le StatefulSet a créé lui-même un pod au nom fixe et son propre disque ; le Service `postgres` est inchangé, donc l'API trouve la base sans rien modifier. L'ancien PVC, en `Delete`, est parti avec ses données : la sauvegarde est leur seule copie.

**Ne rechargez pas le site maintenant** : à la première requête, l'API recréerait des tables vides. Restaurez :

> **À savoir – restaurer avec `psql`** : `psql` rejoue la sauvegarde dans la nouvelle base ; `-v ON_ERROR_STOP=1` l'arrête à la première erreur.

> **Rappel – `rollout restart`** (TP 08) : recrée les pods un par un.

**Pourquoi :** on remet les données dans la base neuve, puis seulement on redémarre l'API, pour qu'elle ne crée pas de tables vides avant la restauration.

```bash
# Rejouer la sauvegarde dans postgres-0 ; ON_ERROR_STOP arrête tout à la première erreur
kubectl -n huiteo exec -i postgres-0 -- psql -U huiteo -d huiteo -v ON_ERROR_STOP=1 < /tmp/huiteo.sql
# Redémarrer l'API pour qu'elle ouvre des connexions neuves vers la nouvelle base
kubectl -n huiteo rollout restart deployment api
# Attendre que les nouveaux pods de l'API soient prêts
kubectl -n huiteo rollout status deployment api
# Compter les rendez-vous : ils doivent être revenus
curl -s http://10.10.0.201/api/rendez-vous | jq length
```

**Attendu :** des `CREATE TABLE`, `COPY 5`, `COPY n`… **sans aucun `ERROR`** ; `deployment "api" successfully rolled out` ; le même nombre de rendez-vous qu'avant la sauvegarde.

**Ce que ça montre :** les rendez-vous ont traversé le changement d'objet grâce à la sauvegarde ; l'API, relancée seulement après, s'est reconnectée à une base déjà remplie.

Si `psql` s'est arrêté sur `relation "etude" already exists`, l'API a recréé les tables entre-temps : videz la base (`kubectl -n huiteo exec postgres-0 -- psql -U huiteo -d huiteo -c 'DROP TABLE rendez_vous, etude;'`) et relancez la restauration.

Testez la résistance :

> **Rappel – `-w`** (TP 05) : reste ouvert et affiche une ligne à chaque changement d'état ; Ctrl+C pour en sortir.

**Pourquoi :** on vérifie la promesse du StatefulSet : un pod supprimé revient avec le même nom et le même volume.

```bash
# Supprimer le pod de la base
kubectl -n huiteo delete pod postgres-0
# Suivre en direct le retour du pod (Ctrl+C pour arrêter)
kubectl -n huiteo get pods -l app=postgres -w
```

**Attendu :** `postgres-0` passe par `Terminating`, puis réapparaît sous le même nom jusqu'à `1/1` `Running`.

**Ce que ça montre :** le StatefulSet recrée le pod avec la même identité, donc rattaché au même PVC `donnees-postgres-0` : c'est ce qui a manqué jeudi.

Ctrl+C, puis vérifiez le nombre de rendez-vous.

> **À savoir – pod jetable et `nslookup`** : `kubectl run test --rm -i --restart=Never` (TP 06) lance un pod unique, affiche sa sortie puis le supprime ; `nslookup` demande au DNS du cluster (`10.96.0.10`) l'adresse qui correspond à un nom.

**Pourquoi :** grâce au Service headless, chaque pod du StatefulSet a son propre nom DNS stable. On l'interroge depuis un pod jetable.

```bash
# Lancer un pod busybox temporaire qui résout le nom DNS de postgres-0
kubectl -n huiteo run test --rm -i --restart=Never --image=mirror.gcr.io/library/busybox:1.37 -- nslookup postgres-0.postgres-headless.huiteo.svc.cluster.local
```

**Attendu :** le serveur DNS `10.96.0.10`, puis `Name: postgres-0.postgres-headless.huiteo.svc.cluster.local` et `Address:` l'IP du pod `postgres-0` (`10.244.x.y`), puis `pod "test" deleted`. Une ligne `** server can't find … AAAA` est sans gravité.

**Ce que ça montre :** le Service headless donne à `postgres-0` un nom DNS à lui, qui mène directement à l'IP du pod.

**Question 4** – Que donne le DNS pour `postgres-0.postgres-headless` ? À quoi sert un Service sans ClusterIP (`clusterIP: None`) ?

**Question 5** – Pourquoi la restauration se fait-elle avant de redémarrer l'API ? Que se serait-il passé dans l'autre ordre ?

## Fin du TP

**Pourquoi :** on vérifie l'état final : la base est un StatefulSet avec son volume `donnees-postgres-0`, et le manifeste du PVC intermédiaire a disparu du dossier.

```bash
# Vérifier qu'il reste le StatefulSet, les Deployments api et front, et un seul PVC
kubectl -n huiteo get statefulset,deployment,pvc
# Lister les manifestes : plus de 11-pvc-postgres.yaml
ls k8s/
```

**Attendu :** `statefulset.apps/postgres` `1/1`, `deployment.apps/api` `3/3`, `deployment.apps/front` `2/2`, un seul PVC `donnees-postgres-0` en `Bound` ; dans `k8s/`, plus de `11-pvc-postgres.yaml`.

**Ce que ça montre :** le cluster et le dossier `k8s/` décrivent le même état : la base est un StatefulSet avec son propre volume, et plus aucun manifeste ne parle de l'ancien PVC.

## Questions de fin

6. Stateful ou stateless : classez l'API, le site, la base, et dites lesquels on peut multiplier sans précaution.
7. `kubectl scale statefulset postgres --replicas=3` donne-t-il une base répliquée ? Que faudrait-il ?

## Bonus

> **À savoir – `custom-columns` et CronJob** : `-o custom-columns=TITRE:.chemin,…` construit un tableau avec les colonnes de votre choix, chacune lue dans un champ de l'objet. Un CronJob lance un Job (un pod qui s'exécute jusqu'au bout) à heure fixe, comme `cron` sous Linux : par exemple une sauvegarde chaque nuit.

- `kubectl get pv -o custom-columns=NOM:.metadata.name,CLASSE:.spec.storageClassName,RETENTION:.spec.persistentVolumeReclaimPolicy,ETAT:.status.phase,DEMANDE:.spec.claimRef.name`
- Un CronJob qui fait un `pg_dump` chaque nuit dans un PVC dédié : quel piège avec `pg_dump | gzip` ?
