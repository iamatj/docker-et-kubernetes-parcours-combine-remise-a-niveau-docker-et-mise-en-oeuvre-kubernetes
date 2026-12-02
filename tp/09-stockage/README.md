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

**Attendu :** `Saved working directory and index state …` (ou `No local changes to save`), puis `Switched to branch 'tp-09-stockage'`.

### Lire les manifestes avant de les appliquer

> **À savoir – anatomie d'un manifeste Kubernetes** : un manifeste est un fichier YAML qui décrit un ou plusieurs objets (séparés par une ligne `---`, comme le Deployment et le Service de `10-postgres.yaml`). Chaque objet commence par les mêmes blocs :
> - `apiVersion` : le groupe d'API qui définit ce type d'objet, et sa version, sous la forme `groupe/version`. Les objets de base de Kubernetes appartiennent au groupe « core », qui n'a pas de nom : on n'écrit alors que la version, `apiVersion: v1` (Namespace, ConfigMap, Secret, Service ; dans ce TP aussi le PersistentVolumeClaim et le Pod). Les objets qui gèrent des pods pour vous sont dans le groupe nommé `apps` : `apiVersion: apps/v1` (le Deployment, et le StatefulSet de l'étape D).
> - `kind` : le type d'objet (`kind: Namespace`, `kind: Deployment`…).
> - `metadata` : l'identité de l'objet. `name` (son nom, ex. `name: huiteo-config`), `namespace: huiteo` (le namespace où il est rangé ; absent de `00-namespace.yaml`, car un Namespace n'est rangé dans aucun namespace), `labels` (étiquettes libres : ici `partie-de: huiteo` sur chaque objet, filtrables avec `-l`). `20-api.yaml` ajoute des `annotations` (notes, comme `kubernetes.io/change-cause`, lue par `rollout history` au TP 07).
> - `spec` : l'état **voulu** (« je veux `replicas: 3` pods de l'image `huiteo-api:1.1` »). Vous n'écrivez jamais de `status` : c'est Kubernetes qui remplit ce bloc avec l'état **réel**, et il travaille sans arrêt à rapprocher le réel du voulu. Dans nos fichiers, la ConfigMap et le Secret n'ont pas de `spec` mais un bloc `data` (ils ne font que stocker des valeurs), et le Namespace s'arrête à `metadata`.
>
> Tous les fichiers Kubernetes suivront ce format, y compris ceux fournis dans ce TP. `kubectl apply -f k8s/` lit le dossier dans l'ordre alphabétique : le numéro en tête de chaque fichier fait créer le namespace (`00`) avant les objets qui y vivent.

**Pourquoi :** avant d'envoyer quoi que ce soit au cluster, on regarde ce qu'on lui envoie. On commence par les trois fichiers les plus courts.

```bash
# Lister les manifestes de départ (le numéro fixe l'ordre d'application)
ls k8s/
# Le Namespace : apiVersion v1, kind, metadata, et rien d'autre
cat k8s/00-namespace.yaml
# La ConfigMap : rangée dans le namespace huiteo, des valeurs sous data
cat k8s/01-configmap.yaml
```

**Attendu :** `00-namespace.yaml  01-configmap.yaml  02-secret.yaml  10-postgres.yaml  20-api.yaml  30-front.yaml  31-front-lb.yaml` ; puis `apiVersion: v1`, `kind: Namespace`, `metadata:` avec `name: huiteo` et `labels:` `partie-de: huiteo` ; puis `apiVersion: v1`, `kind: ConfigMap`, `name: huiteo-config`, `namespace: huiteo`, et sous `data:` les clés `DB_HOST: postgres`, `DB_NAME: huiteo`, `MESSAGE_ACCUEIL`.

> **À savoir – `type: Opaque` d'un Secret** : le `type` d'un Secret dit quel genre de contenu il porte. `Opaque` est le type générique : des paires clé-valeur libres (ici `DB_USER` et `DB_PASSWORD`), dont Kubernetes ne vérifie pas le contenu. C'est le type que produit `kubectl create secret generic`, la commande citée en commentaire en tête de `02-secret.yaml` ; c'est le bon choix pour un identifiant et un mot de passe de base. D'autres types existent pour des contenus précis, que Kubernetes contrôle : au TP 11, `kubectl create secret tls` fabriquera un Secret de type `kubernetes.io/tls`, qui doit contenir les clés `tls.crt` et `tls.key` (autre exemple : `kubernetes.io/dockerconfigjson` pour les identifiants d'un registre d'images). Sous `data`, les valeurs sont en base64 : `aHVpdGVv` est simplement `huiteo` encodé. Comme le rappelle le commentaire du fichier, base64 n'est pas un chiffrement.

```bash
# Le Secret : type Opaque et valeurs encodées en base64 sous data
cat k8s/02-secret.yaml
```

**Attendu :** quatre lignes de commentaire (`# Généré par : kubectl -n huiteo create secret generic huiteo-db …`), puis `apiVersion: v1`, `kind: Secret`, `name: huiteo-db`, `type: Opaque`, et sous `data:` `DB_USER: aHVpdGVv` et `DB_PASSWORD: TmVpZ2UtMjAyNg==`.

> **À savoir – lire un Deployment** : dans `spec`, `replicas` est le nombre de pods voulu, `selector.matchLabels` (`app: postgres`) dit quels pods sont les siens, et `template` est le gabarit des pods à créer, avec son propre `metadata` (les étiquettes, dont `app: postgres`) et son propre `spec`. Dans ce gabarit, `containers:` est une **liste** (chaque élément commence par `- name:`) : un pod peut contenir plusieurs conteneurs, qui partagent alors la même adresse IP (ils se joignent par `localhost`) et peuvent monter les mêmes volumes. Ici, chaque pod n'a qu'un conteneur (`- name: postgres`, `- name: api`).

> **À savoir – `strategy` et `minReadySeconds`** (TP 07) : `20-api.yaml` contient
> `strategy:` / `type: RollingUpdate` / `rollingUpdate:` / `maxSurge: 1` / `maxUnavailable: 0`, puis `minReadySeconds: 5`. `RollingUpdate` remplace les pods petit à petit : `maxSurge: 1` autorise 1 pod **en plus** des 3 pendant la mise à jour (4 au maximum), `maxUnavailable: 0` interdit d'en avoir **moins** de 3 disponibles. `minReadySeconds: 5` : un nouveau pod prêt ne compte comme disponible qu'après être resté prêt 5 secondes ; Kubernetes attend donc ce délai avant d'arrêter un ancien pod, ce qui écarte un pod qui planterait juste après son démarrage. L'autre valeur de `type` est `Recreate` : arrêter **tous** les anciens pods, puis créer les nouveaux (courte coupure). `10-postgres.yaml` n'a pas de `strategy` : Kubernetes y applique le rolling update par défaut. On y ajoutera `Recreate` à l'étape B.

**Pourquoi :** la base et l'API sont les deux objets qu'on va manipuler aujourd'hui. On y repère les blocs de l'anatomie et les champs ci-dessus.

```bash
# La base : un Deployment (apps/v1) et un Service (v1) séparés par ---
cat k8s/10-postgres.yaml
# L'API : stratégie de mise à jour, minReadySeconds, liste containers
cat k8s/20-api.yaml
```

**Attendu :** pour la base, `apiVersion: apps/v1`, `kind: Deployment`, `replicas: 1`, pas de `strategy`, un seul conteneur `- name: postgres` (image `mirror.gcr.io/library/postgres:17-alpine`), sa liste `env` (`POSTGRES_DB`, `POSTGRES_USER`, `POSTGRES_PASSWORD`), `volumeMounts` (`donnees` sur `/var/lib/postgresql/data`), et tout en bas `volumes:` avec `emptyDir: {}` ; puis `---` et un `kind: Service` en `apiVersion: v1`. Pour l'API : `replicas: 3`, le bloc `strategy` ci-dessus, `minReadySeconds: 5`, un seul conteneur `- name: api` ; puis `---` et son Service.

### Appliquer l'état de départ

> **À savoir – StorageClass** : une StorageClass est une « fabrique » de volumes : quand une application demande du stockage, c'est elle qui crée le volume, sans intervention d'un administrateur. Elle n'appartient à aucun namespace (pas de `-n`). Dans `kubectl get storageclass` : `PROVISIONER` est le programme qui fabrique les volumes (ici `rancher.io/local-path`, installé sur le lab) ; `RECLAIMPOLICY` dit ce que deviennent les données quand on n'en veut plus (`Delete` ou `Retain`, étape C) ; `VOLUMEBINDINGMODE` dit quand le volume est créé (`WaitForFirstConsumer` : seulement quand un pod l'utilise) ; `ALLOWVOLUMEEXPANSION` dit si on peut l'agrandir ; `(default)` marque la fabrique utilisée quand on n'en précise aucune.

**Pourquoi :** on envoie au cluster les manifestes qu'on vient de lire, puis on vérifie quelles StorageClass le cluster propose.

```bash
# Appliquer l'état de départ : namespace, configuration, base, API, site
kubectl apply -f k8s/
# Attendre que l'API soit déployée et prête avant de continuer
kubectl -n huiteo rollout status deployment api
# Lister les StorageClass : les « fabriques » de volumes du cluster
kubectl get storageclass
```

**Attendu :** `deployment "api" successfully rolled out`, puis deux StorageClass : `local-path (default)` et `local-path-retain`, provisionneur `rancher.io/local-path`, mode `WaitForFirstConsumer` ; la première en `RECLAIMPOLICY` `Delete`, la seconde en `Retain`.

Deux StorageClass existent : `local-path` (par défaut) et `local-path-retain`. Elles créent les volumes dans un dossier du nœud (`/opt/local-path-provisioner`) : simple, mais lié à ce nœud. Sur un cloud, une StorageClass créerait un disque réseau.

### Voulu et réel : l'objet tel que l'API le renvoie

> **À savoir – JSON et `jsonpath`** : chaque objet Kubernetes est un document structuré, avec des champs imbriqués (`spec.replicas`, `status.phase`…). On l'écrit en YAML, plus lisible ; l'API, elle, le stocke et le renvoie en JSON (accolades et guillemets), le format d'échange des programmes. `-o json` (ou `-o yaml`) affiche l'objet entier tel que le cluster le connaît, **avec son `status`** et les champs que Kubernetes a ajoutés. `-o jsonpath='{.status.phase}'` va chercher un seul champ précis dans ce document, en suivant le chemin depuis la racine (le `.` de départ). On s'en sert beaucoup dans ce TP parce qu'on a besoin de **valeurs exactes** à réutiliser dans la commande suivante ou dans un script (le nom généré d'un volume, le nœud d'un pod), pas d'un tableau à lire à l'œil. `{"\n"}` ajoute simplement un retour à la ligne. L'API de Huiteo parle aussi JSON : à l'étape A, `jq` comptera les éléments de la liste qu'elle renvoie.

**Pourquoi :** on voit de ses yeux la différence entre ce qu'on a écrit (`spec`) et ce que Kubernetes constate (`status`).

```bash
# Le Namespace tel que l'API le renvoie : du JSON, avec ce que Kubernetes a ajouté
kubectl get namespace huiteo -o json
# Un seul champ de ce document : l'état réel du namespace
kubectl get namespace huiteo -o jsonpath='{.status.phase}{"\n"}'
# Voulu (spec) et réel (status) côte à côte pour l'API
kubectl -n huiteo get deployment api -o jsonpath='{.spec.replicas}{" voulus, "}{.status.readyReplicas}{" prêts"}{"\n"}'
```

**Attendu :** un document JSON avec `"apiVersion": "v1"`, `"kind": "Namespace"`, un `"metadata"` plus riche que notre fichier (`creationTimestamp`, `uid`, une étiquette `kubernetes.io/metadata.name` ajoutée à côté de `partie-de`), et à la fin `"status": { "phase": "Active" }` ; puis `Active` ; puis `3 voulus, 3 prêts`.

## Étapes

### A. Constater la perte (6 min)

Prenez deux rendez-vous dans Firefox (<http://10.10.0.201>), puis :

> **À savoir – `emptyDir`** : un volume `emptyDir` est un dossier vide créé sur le nœud quand le pod démarre, et effacé quand le pod est supprimé. Il survit au redémarrage d'un conteneur, pas à la disparition du pod. C'est là que la base de Huiteo range aujourd'hui ses fichiers (`emptyDir: {}` en bas de `k8s/10-postgres.yaml`).

> **Rappel – `curl`, `jq`, `-l`** : `curl -s` interroge l'API sans barre de progression et `jq length` compte les éléments de la liste JSON renvoyée ; `-l app=postgres` sélectionne les pods par leur étiquette (TP 08), sans taper leur nom ; le Deployment recrée aussitôt un pod supprimé ; `sleep 5` attend 5 secondes.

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

**Attendu :** `2`, puis `0`. Entre les deux : `pod "postgres-…" deleted` et `deployment "postgres" successfully rolled out`.

**Question 1** – Où était stockée la base ? Pourquoi un `emptyDir` disparaît-il avec le pod, et dans quel cas est-il quand même utile ?

### B. Un PVC pour la base (17 min)

> **À savoir – PVC et PV** : un PersistentVolumeClaim (PVC) est une *demande* de stockage faite par l'application : « je veux 1 Gi, pour un seul nœud à la fois ». Le PersistentVolume (PV) est le *volume réel* qui répond à cette demande ; ici, la StorageClass le fabrique automatiquement (provisionnement dynamique). Le PVC vit dans le namespace `huiteo`, le PV appartient au cluster entier. Pensez à un bon de commande (le PVC) et au colis livré (le PV).

> **À savoir – le fichier `11-pvc-postgres.yaml`** : même anatomie que les autres. `apiVersion: v1` (groupe « core »), `kind: PersistentVolumeClaim`, `metadata` avec `name: donnees-postgres` et `namespace: huiteo`. Dans `spec` : `accessModes: ["ReadWriteOnce"]` (une liste écrite entre crochets, équivalente à une liste à tirets), `storageClassName: local-path` (la fabrique à utiliser) et `resources.requests.storage: 1Gi` (la taille demandée).

> **À savoir – lire `kubectl get pvc`** : `STATUS` vaut `Pending` (demande en attente) ou `Bound` (liée à un PV) ; `VOLUME` donne le nom du PV lié ; `CAPACITY` sa taille ; `ACCESS MODES` `RWO` (*ReadWriteOnce*) : le volume ne peut être monté que par un seul nœud à la fois ; `STORAGECLASS` la fabrique utilisée.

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

**Attendu :** `10-postgres-statefulset.yaml  11-pvc-postgres.yaml  README.md  pvc-essai-retain.yaml` ; le contenu du PVC décrit ci-dessus ; `persistentvolumeclaim/donnees-postgres created`, puis le PVC `donnees-postgres` en `STATUS` `Pending`, sans `VOLUME`, classe `local-path`.

Le PVC est `Pending` : la StorageClass attend qu'un pod l'utilise pour savoir sur quel nœud créer le volume (`WaitForFirstConsumer`).

Modifiez `k8s/10-postgres.yaml` (trois changements, tous dans le Deployment, au-dessus du `---`) :

1. dans `spec`, juste sous `replicas: 1`, ajoutez la stratégie qui arrête l'ancien pod avant de lancer le nouveau. `strategy:` commence à **2 espaces**, exactement comme `replicas:` et `selector:` ; `type:` à 4 espaces :

   > **Rappel – stratégie de mise à jour** (TP 07, et `20-api.yaml` lu au départ) : par défaut, un Deployment fait un *rolling update* : il lance le nouveau pod avant d'arrêter l'ancien. `Recreate` fait l'inverse : il arrête d'abord les anciens pods, puis crée les nouveaux (courte coupure).

   **Pourquoi :** deux PostgreSQL ne doivent jamais écrire en même temps dans les mêmes fichiers. Or `RWO` limite le volume à un seul **nœud**, pas à un seul pod : un rolling update démarrerait le nouveau PostgreSQL sur ce même nœud, branché sur le même volume, avant d'arrêter l'ancien.

   ```yaml
     strategy:
       type: Recreate   # on arrête l'ancien pod avant de créer le nouveau
   ```

2. à la **fin** de la liste `env` du conteneur, après le bloc `- name: POSTGRES_PASSWORD` (après sa ligne `key: DB_PASSWORD`) et avant `ports:`, ajoutez une entrée au même niveau que les autres `- name:` (12 espaces avant le tiret) :

   > **À savoir – `PGDATA`** : variable d'environnement lue par l'image officielle PostgreSQL ; elle indique le dossier où la base range ses fichiers. Sans elle, c'est `/var/lib/postgresql/data`, c'est-à-dire la racine du volume `donnees` (le `mountPath` du conteneur). Avec `PGDATA`, PostgreSQL range ses fichiers dans un sous-dossier dédié de ce volume, `pgdata`, qu'on verra ensuite sur le nœud.

   **Pourquoi :** la base occupe un sous-dossier qui lui est réservé dans le volume ; c'est aussi le réglage que vous retrouverez dans le StatefulSet de l'étape D (mêmes lignes `- name: PGDATA`).

   ```yaml
               - name: PGDATA
                 value: /var/lib/postgresql/data/pgdata   # sous-dossier du volume
   ```

3. tout en bas du Deployment, dans `volumes:`, remplacez la ligne `emptyDir: {}` du volume `donnees` par le bloc `persistentVolumeClaim` (même retrait que `emptyDir`, 10 espaces) :

   > **À savoir – `volumes` et `volumeMounts`** : un pod déclare ses volumes en bas du gabarit (`volumes:`, chacun avec un nom et une source : `emptyDir`, PVC…), et chaque conteneur les branche dans son arborescence avec `volumeMounts` (nom + `mountPath`). Le conteneur PostgreSQL monte déjà le volume `donnees` sur `/var/lib/postgresql/data` : on ne change que sa source, `persistentVolumeClaim`, dont `claimName` désigne le PVC à utiliser.

   **Pourquoi :** le volume `donnees` du pod ne sera plus un dossier jetable, mais le volume persistant demandé par le PVC.

   ```yaml
         volumes:
           - name: donnees
             persistentVolumeClaim:
               claimName: donnees-postgres   # le nom du PVC créé plus haut
   ```

**Aperçu** : voici le Deployment après les trois changements (les parties inchangées sont résumées par des lignes `# (…)`). Comparez avec votre fichier : `strategy` sous `replicas`, `PGDATA` en dernier dans `env`, `persistentVolumeClaim` à la place de `emptyDir: {}`.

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

> **À savoir – `--dry-run=server`** : avec cette option, `kubectl apply` envoie le fichier à l'API, qui le vérifie entièrement (noms de champs, place de chaque ligne) **sans rien modifier** dans le cluster. Une erreur d'indentation se voit ici, par exemple `unknown field "spec.template.spec.containers[0].env[3].strategy"` ou `error converting YAML to JSON`, avec le champ ou la ligne en cause.

**Pourquoi :** une faute d'indentation est vite arrivée dans un YAML modifié à la main. On fait vérifier le fichier par l'API avant de l'appliquer pour de bon.

```bash
# Faire vérifier le fichier modifié par l'API, sans rien changer dans le cluster
kubectl apply -f k8s/10-postgres.yaml --dry-run=server
```

**Attendu :** `deployment.apps/postgres configured (server dry run)` et `service/postgres unchanged (server dry run)`, sans erreur. En cas d'erreur, corrigez le fichier d'après l'aperçu et relancez la vérification.

> **À savoir – lire `kubectl get pv`** : pas de `-n`, un PV n'appartient à aucun namespace. Son nom `pvc-…` est généré automatiquement. `RECLAIM POLICY` dit ce qui arrivera au volume quand son PVC sera supprimé ; `STATUS` `Bound` : il est réservé à une demande ; `CLAIM` donne cette demande sous la forme `namespace/nom-du-pvc`.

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

**Attendu :** `deployment "postgres" successfully rolled out` ; le PVC `donnees-postgres` en `Bound`, `VOLUME` `pvc-…`, `CAPACITY` `1Gi`, `ACCESS MODES` `RWO`, classe `local-path` ; un PV `pvc-…` en `Bound`, `RECLAIM POLICY` `Delete`, `CLAIM` `huiteo/donnees-postgres`.

Le PVC est `Bound` à un PV créé automatiquement (`pvc-…`), de classe `local-path`, politique `Delete`.

Prenez un rendez-vous, puis recommencez la panne :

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

Le nombre est le même avant et après. Allez voir le volume sur le disque :

> **À savoir – affinité de nœud d'un PV** : un volume `local-path` est un dossier sur le disque d'un seul nœud. Le PV porte donc une affinité de nœud (`nodeAffinity`) : tout pod qui l'utilise est obligé de tourner sur ce nœud-là. `.spec.nodeName` d'un pod donne le nœud où il tourne. Selon la version du provisionneur, le chemin du dossier est rangé dans `.spec.local.path` ou dans `.spec.hostPath.path` : la commande ci-dessous demande les deux, celui qui n'existe pas n'affiche rien.

> **Rappel – `-o jsonpath` et variables** (TP 05, TP 08) : `-o jsonpath='{…}'` n'affiche qu'un champ précis de l'objet ; `-o yaml` montre l'objet entier, pour repérer où se trouve ce champ. `VAR=$(commande)` range la sortie d'une commande dans une variable du shell, réutilisée ensuite avec `$VAR` ; `echo $VAR` affiche ce qu'elle contient. On lance d'abord la commande seule pour voir ce qu'elle renvoie, puis on range la valeur, puis on vérifie la variable. On stocke pour réutiliser la valeur dans les commandes suivantes sans la recopier à la main : les noms générés comme `pvc-3f2a…` sont longs, et une faute de frappe est vite faite. `.items[0]` désigne le premier élément quand la commande renvoie une liste (`-l app=postgres` renvoie une liste de pods, même s'il n'y en a qu'un). Sans `{"\n"}`, la valeur affichée par jsonpath est collée au début de l'invite du shell : c'est normal.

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

**Attendu :** le PVC en YAML, avec sous `spec:` la ligne `volumeName: pvc-…` et sous `status:` `phase: Bound` ; puis ce même `pvc-…` seul (collé à l'invite) ; puis, après `echo`, `pvc-…` sur sa propre ligne ; enfin une ligne du type `/opt/local-path-provisioner/pvc-…_huiteo_donnees-postgres  sur  worker-1` (ou `worker-2`).

> **Rappel – `ssh`** (TP 05) : `ssh formation@$NOEUD "…"` exécute la commande entre guillemets sur le nœud dont le nom est dans `$NOEUD`, affiche le résultat ici, et vous restez sur `client`. Les variables entre guillemets (`$NOEUD`, `$PV`) sont remplacées par leur valeur sur `client`, avant l'envoi. `${PV}` s'écrit avec des accolades parce qu'il est suivi de `_` : sans elles, le shell chercherait une variable nommée `PV_huiteo_…`. `sudo` est nécessaire car `/opt/local-path-provisioner` appartient à root ; `| grep donnees-postgres` ne garde que la ligne qui nous intéresse.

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

**Attendu :** `worker-1` (ou `worker-2`), collé à l'invite, puis le même nom après `echo` (le même que dans la ligne `… sur …` précédente) ; sur le nœud, le dossier `pvc-…_huiteo_donnees-postgres` ; enfin son contenu : `pgdata`, le sous-dossier où PostgreSQL range ses fichiers.

**Question 2** – Pourquoi la stratégie `Recreate` ? Que se passerait-il si le nœud du volume tombait définitivement ?

### C. Rétention : Delete ou Retain (9 min)

> **À savoir – politique de rétention** (*reclaim policy*) : elle décide du sort du PV et de ses données quand on supprime le PVC. `Delete` : le PV et le dossier sont effacés avec la demande. `Retain` : le PV reste, passe en `Released` (libéré mais pas réutilisable) et les données restent sur le disque, à nettoyer à la main. La StorageClass `local-path-retain` crée des volumes en `Retain`.

> **À savoir – le fichier `pvc-essai-retain.yaml`** : deux objets séparés par `---`. D'abord un PVC `essai-retain` (`apiVersion: v1`, `storageClassName: local-path-retain`, `storage: 100Mi`). Puis un Pod (`apiVersion: v1`, `kind: Pod`, créé directement, sans Deployment) dont l'unique conteneur `ecrivain` (image busybox, petite image avec les commandes Unix de base) lance `command: ["sh", "-c", "date > /donnees/preuve.txt; sleep 3600"]` : il écrit la date dans le volume, puis attend une heure. Le volume `donnees` du pod a pour source `persistentVolumeClaim` / `claimName: essai-retain` et il est monté sur `/donnees`.

> **À savoir – `kubectl wait`, `kubectl exec`, `kubectl delete -f`** : `kubectl wait --for=condition=Ready pod/… --timeout=90s` bloque jusqu'à ce que le pod soit prêt, ou abandonne après 90 s. `kubectl exec <pod> -- <commande>` lance une commande à l'intérieur du conteneur d'un pod qui tourne, comme `docker exec` ; ce qui suit `--` est la commande. `kubectl delete -f <fichier>` supprime tous les objets décrits dans le fichier ; un PVC encore utilisé par un pod n'est effacé qu'une fois ce pod arrêté.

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

**Attendu :** le contenu du fichier décrit ci-dessus ; `persistentvolumeclaim/essai-retain created` et `pod/essai-retain created` ; `pod/essai-retain condition met` ; une date (ex. `Wed Dec  2 09:52:11 UTC 2026`) ; un second PV `pvc-…`, `RECLAIM POLICY` `Retain`, `CLAIM` `huiteo/essai-retain`, `Bound`. La suppression prend environ 30 secondes (le pod doit s'arrêter). Ensuite, ce PV est en `Released`, toujours présent.

Le PV de `essai-retain` est passé à `Released` : la demande a disparu, mais le volume et ses données restent. Il ne sera pas réutilisé automatiquement.

> **À savoir – filtre jsonpath** : `{.items[?(@.spec.claimRef.name=="essai-retain")].metadata.name}` parcourt tous les PV (`items`), ne garde que ceux dont la demande d'origine (`spec.claimRef.name`) s'appelle `essai-retain` (`?( … )` est un filtre, `@` désigne l'élément testé), et affiche leur nom. Comme à l'étape B, on lance la commande seule, puis on range son résultat dans `PV_RETAIN`, et `echo $PV_RETAIN` affiche le contenu de la variable : on vérifie toujours ce qu'on va supprimer.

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

**Attendu :** un nom `pvc-…` (collé à l'invite), le même nom après `echo`, puis `persistentvolume "pvc-…" deleted`.

**Question 3** – Le dossier du volume existe-t-il encore sur le nœud après `kubectl delete pv` ? Quelle politique choisir pour la base de Huiteo, et pourquoi ? Avec `Delete`, que se passe-t-il quand on supprime le PVC ?

### D. Un StatefulSet pour la base (21 min)

Un Deployment avec un PVC marche pour **une** base. Un StatefulSet donne à chaque pod un nom stable (`postgres-0`), son propre volume, et un ordre de démarrage : c'est l'objet prévu pour les applications avec état.

> **À savoir – StatefulSet** : un StatefulSet gère des pods comme un Deployment, mais chaque pod a une identité fixe : un nom numéroté (`postgres-0`, `postgres-1`…) qui ne change pas quand le pod est recréé, et son propre volume. `volumeClaimTemplates` est un gabarit de PVC : le StatefulSet crée un PVC par pod, nommé `<gabarit>-<pod>` (ici `donnees-postgres-0`). `serviceName` désigne le Service headless qui donne un nom DNS à chaque pod.

> **À savoir – Service headless** : un Service avec `clusterIP: None` n'a pas d'IP virtuelle et ne répartit pas le trafic : le DNS du cluster renvoie directement l'IP des pods. Avec un StatefulSet, chaque pod obtient ainsi un nom stable `<pod>.<service>.<namespace>.svc.cluster.local`.

**Pourquoi :** ce fichier va remplacer la base ; on le lit en entier avant de le copier et de l'appliquer. `cat -n` numérote les lignes, pour suivre l'explication ci-dessous.

```bash
# Lire le StatefulSet fourni, lignes numérotées
cat -n tp/09-stockage/10-postgres-statefulset.yaml
```

**Attendu :** 91 lignes, trois objets séparés par `---` (lignes 62 et 76) : un StatefulSet, le Service `postgres`, le Service `postgres-headless`.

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

Le StatefulSet aura un **nouveau** volume. Pour garder les rendez-vous, on sauvegarde la base, puis on la restaure :

> **À savoir – `pg_dump` et redirections** : `pg_dump` est l'outil de sauvegarde de PostgreSQL : il écrit toute la base sous forme de SQL (création des tables, puis données en blocs `COPY`) sur sa sortie standard. `deployment/postgres` laisse kubectl choisir un pod du Deployment. Le `>` est interprété par votre shell sur `client` : `/tmp/huiteo.sql` est créé sur `client`, pas dans le pod. Ensuite, `$?` vaut le code de retour de la commande précédente (`0` = succès), `wc -l` compte les lignes d'un fichier, `grep -c` compte les lignes qui contiennent un motif (`\|` veut dire « ou »).

**Pourquoi :** on va remplacer la base et son volume. Avant de toucher à quoi que ce soit, on fait une sauvegarde et on vérifie qu'elle est bonne.

```bash
# Sauvegarder la base huiteo (utilisateur huiteo) dans un fichier sur votre poste
kubectl -n huiteo exec deployment/postgres -- pg_dump -U huiteo huiteo > /tmp/huiteo.sql
# Vérifier la sauvegarde : code de retour, nombre de lignes, nombre de blocs de données
echo "code de retour : $?"; wc -l /tmp/huiteo.sql; grep -c 'INSERT\|COPY' /tmp/huiteo.sql
```

**Attendu :** `code de retour : 0`, un fichier de quelques dizaines à une centaine de lignes, et un compte non nul (pg_dump écrit des blocs `COPY`, au moins un par table : `2`).

Le code de retour doit être `0` et le fichier non vide. Ensuite, remplacez la base :

> **À savoir – suivre un StatefulSet** : `kubectl rollout status statefulset postgres` attend que les pods du StatefulSet soient prêts, comme pour un Deployment. `kubectl get statefulset,pod,pvc -l app=postgres` affiche trois types d'objets d'un coup (séparés par des virgules), filtrés par la même étiquette.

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

**Attendu :** `deployment.apps "postgres" deleted`, `persistentvolumeclaim "donnees-postgres" deleted` ; `statefulset.apps/postgres created`, `service/postgres unchanged` (ou `configured`), `service/postgres-headless created` ; `statefulset rolling update complete 1 pods at revision postgres-…` ; `statefulset.apps/postgres` `1/1`, `pod/postgres-0` `1/1 Running`, PVC `donnees-postgres-0` `Bound`, classe `local-path-retain`.

Le PVC s'appelle `donnees-postgres-0` (le nom du gabarit + le nom du pod). **Ne rechargez pas le site maintenant** : à la première requête, l'API recréerait des tables vides. Restaurez :

> **À savoir – `psql` et `exec -i`** : `psql` est le client en ligne de commande de PostgreSQL : il exécute le SQL qu'on lui donne (`-U` utilisateur, `-d` base). `kubectl exec -i` relie l'entrée standard de votre terminal au conteneur, et `< /tmp/huiteo.sql` envoie le fichier de `client` sur cette entrée : `psql` rejoue ainsi la sauvegarde. `-v ON_ERROR_STOP=1` l'arrête à la première erreur.

> **Rappel – `rollout restart`** (TP 08) : recrée progressivement tous les pods d'un Deployment, sans changer leur image.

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

**Attendu :** des lignes `SET`, `CREATE TABLE`, `ALTER TABLE`, `COPY 5`, `COPY n`, `setval`… sans `ERROR` ; `deployment.apps/api restarted` ; `deployment "api" successfully rolled out` ; le même nombre de rendez-vous qu'avant la sauvegarde.

Les rendez-vous sont revenus. Si `psql` s'est arrêté sur `relation "etude" already exists`, l'API a recréé les tables entre-temps : videz la base (`kubectl -n huiteo exec postgres-0 -- psql -U huiteo -d huiteo -c 'DROP TABLE rendez_vous, etude;'`) et relancez la restauration.

Testez la résistance :

> **Rappel – `-w`** (TP 05) : `kubectl get … -w` (*watch*) reste ouvert et affiche une nouvelle ligne à chaque changement d'état ; Ctrl+C pour en sortir.

**Pourquoi :** on vérifie la promesse du StatefulSet : un pod supprimé revient avec le même nom et le même volume.

```bash
# Supprimer le pod de la base
kubectl -n huiteo delete pod postgres-0
# Suivre en direct le retour du pod (Ctrl+C pour arrêter)
kubectl -n huiteo get pods -l app=postgres -w
```

**Attendu :** `postgres-0` passe par `Terminating`, puis réapparaît sous le même nom : `Pending`, `ContainerCreating`, `Running` `0/1`, puis `1/1`.

Le pod revient **sous le même nom**, avec le même volume. Ctrl+C, puis vérifiez le nombre de rendez-vous.

> **À savoir – pod jetable et `nslookup`** : `kubectl run test --rm -i --restart=Never --image=… -- <commande>` (TP 06) lance un pod unique, affiche sa sortie, puis le supprime. `nslookup` demande au DNS du cluster (CoreDNS, joignable à l'IP `10.96.0.10`) l'adresse qui correspond à un nom. Le nom complet d'un pod de StatefulSet est `<pod>.<service headless>.<namespace>.svc.cluster.local`.

**Pourquoi :** grâce au Service headless, chaque pod du StatefulSet a son propre nom DNS stable. On l'interroge depuis un pod jetable.

```bash
# Lancer un pod busybox temporaire qui résout le nom DNS de postgres-0
kubectl -n huiteo run test --rm -i --restart=Never --image=mirror.gcr.io/library/busybox:1.37 -- nslookup postgres-0.postgres-headless.huiteo.svc.cluster.local
```

**Attendu :** l'adresse du serveur DNS (`10.96.0.10`), puis `Name: postgres-0.postgres-headless.huiteo.svc.cluster.local` et `Address:` l'IP du pod `postgres-0` (la même que dans `kubectl -n huiteo get pod postgres-0 -o wide`), puis `pod "test" deleted`.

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

**Attendu :** `statefulset.apps/postgres` `1/1`, `deployment.apps/api` `3/3`, `deployment.apps/front` `2/2`, et le seul PVC `donnees-postgres-0` en `Bound` ; dans `k8s/`, plus de `11-pvc-postgres.yaml`.

## Questions de fin

6. Stateful ou stateless : classez l'API, le site, la base, et dites lesquels on peut multiplier sans précaution.
7. `kubectl scale statefulset postgres --replicas=3` donne-t-il une base répliquée ? Que faudrait-il ?

## Bonus

> **À savoir – `custom-columns` et CronJob** : `-o custom-columns=TITRE:.chemin,…` construit un tableau avec les colonnes de votre choix, chacune lue dans un champ de l'objet. Un CronJob lance un Job (un pod qui s'exécute jusqu'au bout) à heure fixe, comme `cron` sous Linux : par exemple une sauvegarde chaque nuit.

- `kubectl get pv -o custom-columns=NOM:.metadata.name,CLASSE:.spec.storageClassName,RETENTION:.spec.persistentVolumeReclaimPolicy,ETAT:.status.phase,DEMANDE:.spec.claimRef.name`
- Un CronJob qui fait un `pg_dump` chaque nuit dans un PVC dédié : quel piège avec `pg_dump | gzip` ?
