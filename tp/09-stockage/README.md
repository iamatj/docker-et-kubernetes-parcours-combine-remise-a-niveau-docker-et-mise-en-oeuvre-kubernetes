# TP 09 – Stockage persistant

| Durée | Branche | Correction |
|-------|---------|------------|
| 65 min (9h25 – 10h30) | `tp-09-stockage` | `solutions/09-stockage/` (`README.md` et `k8s/10-postgres.yaml`) |

## L'incident

> Jeudi, 6h50. Le nœud `worker-2` a redémarré pendant la nuit (mise à jour de sécurité). Le pod PostgreSQL a été recréé ailleurs, tout neuf : 47 rendez-vous de signature ont disparu. Léa a passé la matinée au téléphone avec des études en colère : des clients se sont déplacés pour rien.

> **Où taper les commandes** : toutes les commandes se tapent dans le terminal de **`client`**. Quand une commande doit agir sur un autre nœud, elle commence par `ssh formation@<nœud>` : la commande entre apostrophes s'exécute là-bas, le résultat s'affiche ici, et vous restez sur `client`.

## Objectifs

- Comprendre pourquoi un `emptyDir` ne suffit pas pour une base.
- Demander un volume persistant (PVC), le voir provisionné dynamiquement par une StorageClass (PV).
- Comparer les politiques de rétention `Delete` et `Retain`.
- Passer la base en StatefulSet, sans perdre les données.

## Point de départ

> **À savoir – StorageClass** : une StorageClass est une « fabrique » de volumes : quand une application demande du stockage, c'est elle qui crée le volume, sans intervention d'un administrateur. Elle n'appartient à aucun namespace (pas de `-n`). Dans `kubectl get storageclass` : `PROVISIONER` est le programme qui fabrique les volumes (ici `rancher.io/local-path`, installé sur le lab) ; `RECLAIMPOLICY` dit ce que deviennent les données quand on n'en veut plus (`Delete` ou `Retain`, étape C) ; `VOLUMEBINDINGMODE` dit quand le volume est créé (`WaitForFirstConsumer` : seulement quand un pod l'utilise) ; `ALLOWVOLUMEEXPANSION` dit si on peut l'agrandir ; `(default)` marque la fabrique utilisée quand on n'en précise aucune.

**Pourquoi :** vous repartez d'un état propre et identique pour tous : la branche du TP contient la base de Huiteo encore stockée dans un `emptyDir`, comme le jour de l'incident. On vérifie aussi quelles StorageClass le cluster propose.

```bash
# Se placer dans le dépôt de Huiteo
cd ~/huiteo
# Récupérer les branches à jour depuis le dépôt distant
git fetch
# Mettre de côté vos modifications du TP précédent (fichiers nouveaux compris)
git stash -u
# Passer sur la branche de ce TP
git checkout tp-09-stockage
# Appliquer l'état de départ : namespace, configuration, base, API, site
kubectl apply -f k8s/
# Attendre que l'API soit déployée et prête avant de continuer
kubectl -n huiteo rollout status deployment api
# Lister les StorageClass : les « fabriques » de volumes du cluster
kubectl get storageclass
```

**Attendu :** `deployment "api" successfully rolled out`, puis deux StorageClass : `local-path (default)` et `local-path-retain`, provisionneur `rancher.io/local-path`, mode `WaitForFirstConsumer` ; la première en `RECLAIMPOLICY` `Delete`, la seconde en `Retain`.

Deux StorageClass existent : `local-path` (par défaut) et `local-path-retain`. Elles créent les volumes dans un dossier du nœud (`/opt/local-path-provisioner`) : simple, mais lié à ce nœud. Sur un cloud, une StorageClass créerait un disque réseau.

## Étapes

### A. Constater la perte (8 min)

Prenez deux rendez-vous dans Firefox (<http://10.10.0.201>), puis :

> **À savoir – `emptyDir`** : un volume `emptyDir` est un dossier vide créé sur le nœud quand le pod démarre, et effacé quand le pod est supprimé. Il survit au redémarrage d'un conteneur, pas à la disparition du pod. C'est là que la base de Huiteo range aujourd'hui ses fichiers.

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

> **À savoir – lire `kubectl get pvc`** : `STATUS` vaut `Pending` (demande en attente) ou `Bound` (liée à un PV) ; `VOLUME` donne le nom du PV lié ; `CAPACITY` sa taille ; `ACCESS MODES` `RWO` (*ReadWriteOnce*) : le volume ne peut être monté que par un seul nœud à la fois ; `STORAGECLASS` la fabrique utilisée.

**Pourquoi :** une base a besoin d'un volume qui vit indépendamment du pod. On le demande avec un PersistentVolumeClaim (PVC) ; la StorageClass `local-path` fabriquera le volume (PV) automatiquement.

```bash
# Copier la demande de volume fournie dans le dossier des manifestes
cp tp/09-stockage/11-pvc-postgres.yaml k8s/
# Créer la demande de volume (PVC) « donnees-postgres »
kubectl apply -f k8s/11-pvc-postgres.yaml
# Regarder l'état de la demande
kubectl -n huiteo get pvc
```

**Attendu :** `persistentvolumeclaim/donnees-postgres created`, puis le PVC `donnees-postgres` en `STATUS` `Pending`, sans `VOLUME`, classe `local-path`.

Le PVC est `Pending` : la StorageClass attend qu'un pod l'utilise pour savoir sur quel nœud créer le volume (`WaitForFirstConsumer`).

Modifiez `k8s/10-postgres.yaml` :

1. dans `spec`, sous `replicas: 1`, ajoutez la stratégie qui arrête l'ancien pod avant de lancer le nouveau :

   > **Rappel – stratégie de mise à jour** (TP 07) : par défaut, un Deployment fait un *rolling update* : il lance le nouveau pod avant d'arrêter l'ancien. `Recreate` fait l'inverse : il arrête d'abord les anciens pods, puis crée les nouveaux (courte coupure).

   **Pourquoi :** deux PostgreSQL ne doivent jamais écrire en même temps dans les mêmes fichiers, et le volume ne peut être monté que par un seul nœud à la fois.

   ```yaml
     strategy:
       type: Recreate   # on arrête l'ancien pod avant de créer le nouveau
   ```

2. dans la liste `env` du conteneur, ajoutez (PostgreSQL veut un sous-dossier vide) :

   > **À savoir – `PGDATA`** : variable d'environnement lue par l'image officielle PostgreSQL ; elle indique le dossier où la base range ses fichiers. Par défaut, c'est `/var/lib/postgresql/data`, la racine du volume monté ; on la remplace par un sous-dossier `pgdata` de ce volume. `lost+found` est un dossier que Linux crée à la racine d'un disque formaté.

   **Pourquoi :** PostgreSQL n'initialise qu'un dossier vide, et la racine d'un volume ne l'est pas toujours (`lost+found` sur un disque formaté). L'image officielle recommande donc un sous-dossier du volume.

   ```yaml
               - name: PGDATA
                 value: /var/lib/postgresql/data/pgdata   # sous-dossier du volume
   ```

3. remplacez le volume `emptyDir` en bas du fichier par :

   > **À savoir – `volumes` et `volumeMounts`** : un pod déclare ses volumes en bas du gabarit (`volumes:`, chacun avec un nom et une source : `emptyDir`, PVC…), et chaque conteneur les branche dans son arborescence avec `volumeMounts` (nom + `mountPath`). Le conteneur PostgreSQL monte déjà le volume `donnees` sur `/var/lib/postgresql/data` : on ne change que sa source, `persistentVolumeClaim`, dont `claimName` désigne le PVC à utiliser.

   **Pourquoi :** le volume `donnees` du pod ne sera plus un dossier jetable, mais le volume persistant demandé par le PVC.

   ```yaml
         volumes:
           - name: donnees
             persistentVolumeClaim:
               claimName: donnees-postgres   # le nom du PVC créé plus haut
   ```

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

> **À savoir – affinité de nœud d'un PV** : un volume `local-path` est un dossier sur le disque d'un seul nœud. Le PV porte donc une affinité de nœud (`nodeAffinity`) : tout pod qui l'utilise est obligé de tourner sur ce nœud-là. `.spec.nodeName` d'un pod donne le nœud où il tourne.

> **Rappel – `-o jsonpath` et variables** (TP 05, TP 08) : `-o jsonpath='{…}'` n'affiche qu'un champ précis de l'objet au lieu du tableau ; `VAR=$(commande)` range la sortie d'une commande dans une variable du shell, réutilisée ensuite avec `$VAR` ; `.items[0]` désigne le premier élément quand la commande renvoie une liste.

> **Rappel – `ssh`** (TP 05) : `ssh formation@$NOEUD "…"` exécute la commande entre guillemets sur le nœud dont le nom est dans `$NOEUD`, affiche le résultat ici, et vous restez sur `client`. `sudo` est nécessaire car `/opt/local-path-provisioner` appartient à root ; `| grep donnees-postgres` ne garde que la ligne qui nous intéresse.

**Pourquoi :** un PV `local-path` n'est qu'un dossier sur le disque d'un nœud. On retrouve ce dossier et le nœud qui le porte.

```bash
# Récupérer le nom du PV attaché au PVC de la base
PV=$(kubectl -n huiteo get pvc donnees-postgres -o jsonpath='{.spec.volumeName}')
# Afficher le chemin du volume sur le nœud, et le nom de ce nœud
kubectl get pv $PV -o jsonpath='{.spec.local.path}{.spec.hostPath.path}{"  sur  "}{.spec.nodeAffinity.required.nodeSelectorTerms[0].matchExpressions[0].values[0]}{"\n"}'
# Récupérer le nœud où tourne le pod PostgreSQL
NOEUD=$(kubectl -n huiteo get pod -l app=postgres -o jsonpath='{.items[0].spec.nodeName}')
# [client → $NOEUD] Se connecter à ce nœud et lister le dossier du volume
ssh formation@$NOEUD "sudo ls /opt/local-path-provisioner/ | grep donnees-postgres"
```

**Attendu :** une ligne du type `/opt/local-path-provisioner/pvc-…_huiteo_donnees-postgres  sur  worker-1` (ou `worker-2`), puis, sur le nœud, le dossier `pvc-…_huiteo_donnees-postgres`.

**Question 2** – Pourquoi la stratégie `Recreate` ? Que se passerait-il si le nœud du volume tombait définitivement ?

### C. Rétention : Delete ou Retain (12 min)

> **À savoir – politique de rétention** (*reclaim policy*) : elle décide du sort du PV et de ses données quand on supprime le PVC. `Delete` : le PV et le dossier sont effacés avec la demande. `Retain` : le PV reste, passe en `Released` (libéré mais pas réutilisable) et les données restent sur le disque, à nettoyer à la main. La StorageClass `local-path-retain` crée des volumes en `Retain`.

> **À savoir – `kubectl wait`, `kubectl exec`, `kubectl delete -f`** : `kubectl wait --for=condition=Ready pod/… --timeout=90s` bloque jusqu'à ce que le pod soit prêt, ou abandonne après 90 s. `kubectl exec <pod> -- <commande>` lance une commande à l'intérieur du conteneur d'un pod qui tourne, comme `docker exec` ; ce qui suit `--` est la commande. `kubectl delete -f <fichier>` supprime tous les objets décrits dans le fichier ; un PVC encore utilisé par un pod n'est effacé qu'une fois ce pod arrêté. Le fichier d'essai contient un PVC et un pod busybox (petite image avec les commandes Unix de base) qui écrit la date dans le volume.

**Pourquoi :** la politique de rétention décide du sort des données quand on supprime la demande de volume. On l'essaie sur un petit volume de test en `Retain`, sans toucher à la base.

```bash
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

**Attendu :** `pod/essai-retain condition met` ; une date (ex. `Wed Dec  2 09:52:11 UTC 2026`) ; un second PV `pvc-…`, `RECLAIM POLICY` `Retain`, `CLAIM` `huiteo/essai-retain`, `Bound`. La suppression prend environ 30 secondes (le pod doit s'arrêter). Ensuite, ce PV est en `Released`, toujours présent.

Le PV de `essai-retain` est passé à `Released` : la demande a disparu, mais le volume et ses données restent. Il ne sera pas réutilisé automatiquement.

> **À savoir – filtre jsonpath** : `{.items[?(@.spec.claimRef.name=="essai-retain")].metadata.name}` parcourt tous les PV (`items`), ne garde que ceux dont la demande d'origine (`spec.claimRef.name`) s'appelle `essai-retain` (`?( … )` est un filtre, `@` désigne l'élément testé), et affiche leur nom. `echo $PV_RETAIN` affiche le contenu de la variable : on vérifie toujours ce qu'on va supprimer.

**Pourquoi :** un PV `Released` ne sert plus à rien mais reste là : c'est à l'administrateur de le supprimer à la main.

```bash
# Retrouver le PV qui servait la demande essai-retain
PV_RETAIN=$(kubectl get pv -o jsonpath='{.items[?(@.spec.claimRef.name=="essai-retain")].metadata.name}')
# Vérifier qu'on a bien trouvé un nom
echo $PV_RETAIN
# Supprimer l'objet PV dans Kubernetes
kubectl delete pv $PV_RETAIN
```

**Attendu :** un nom `pvc-…`, puis `persistentvolume "pvc-…" deleted`.

**Question 3** – Le dossier du volume existe-t-il encore sur le nœud après `kubectl delete pv` ? Quelle politique choisir pour la base de Huiteo, et pourquoi ? Avec `Delete`, que se passe-t-il quand on supprime le PVC ?

### D. Un StatefulSet pour la base (25 min)

Un Deployment avec un PVC marche pour **une** base. Un StatefulSet donne à chaque pod un nom stable (`postgres-0`), son propre volume, et un ordre de démarrage : c'est l'objet prévu pour les applications avec état.

> **À savoir – StatefulSet** : un StatefulSet gère des pods comme un Deployment, mais chaque pod a une identité fixe : un nom numéroté (`postgres-0`, `postgres-1`…) qui ne change pas quand le pod est recréé, et son propre volume. `volumeClaimTemplates` est un gabarit de PVC : le StatefulSet crée un PVC par pod, nommé `<gabarit>-<pod>` (ici `donnees-postgres-0`). `serviceName` désigne le Service headless qui donne un nom DNS à chaque pod.

> **À savoir – Service headless** : un Service avec `clusterIP: None` n'a pas d'IP virtuelle et ne répartit pas le trafic : le DNS du cluster renvoie directement l'IP des pods. Avec un StatefulSet, chaque pod obtient ainsi un nom stable `<pod>.<service>.<namespace>.svc.cluster.local`.

Lisez `tp/09-stockage/10-postgres-statefulset.yaml` : repérez `serviceName`, `volumeClaimTemplates`, `storageClassName: local-path-retain`, et le Service `postgres-headless`.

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
