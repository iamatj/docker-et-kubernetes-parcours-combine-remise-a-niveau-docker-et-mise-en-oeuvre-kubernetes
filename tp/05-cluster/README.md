# TP 05 – Explorer le cluster

| Durée | Branche | Correction |
|-------|---------|------------|
| 70 min (9h35 – 10h45) | `tp-05-cluster` | `solutions/05-cluster/README.md` |

## L'incident

> Lundi, 9h. Huiteo a loué un cluster Kubernetes de trois machines chez un hébergeur, monté avec kubeadm. Sophie reçoit un fichier `kubeconfig` et un mail : « Votre cluster est prêt. » Avant d'y mettre le moindre rendez-vous, elle veut savoir ce qui tourne, où, et qui décide de quoi.

> **Où taper les commandes** : toutes les commandes se tapent dans le terminal de **`client`**. Quand une commande doit agir sur un autre nœud, elle commence par `ssh formation@<nœud>` : la commande entre apostrophes s'exécute là-bas, le résultat s'affiche ici, et vous restez sur `client`.

## Objectifs

- Se connecter au cluster et lire son architecture : control plane, nœuds, composants système.
- Voir le rôle de chaque composant en action : API Server, scheduler, controller manager, kubelet, container runtime.
- Manipuler les objets fondamentaux : Namespace, Pod, ReplicaSet, Deployment.
- Accéder au cluster de trois façons : kubectl, l'API REST, une interface web.

## Point de départ

> **À savoir – Kubernetes, le cluster et kubectl** : un cluster Kubernetes est un groupe de machines (les **nœuds**) qui font tourner des conteneurs ensemble. Une partie du cluster, le **control plane**, décide (où placer quoi, quoi relancer) ; les autres nœuds exécutent. Au centre du control plane, l'**API Server** est la seule porte d'entrée : tout le monde lui parle en HTTPS. **kubectl** est l'outil en ligne de commande qui envoie vos demandes à cette porte ; il ne lance rien lui-même. **kubeadm** est l'outil qui a servi à monter ce cluster.

> **À savoir – `kubectl version`** : la ligne `Client Version` est la version de kubectl sur votre poste ; la ligne `Server Version` est celle du cluster, obtenue en interrogeant l'API Server (si elle s'affiche, kubectl parle bien au cluster). `Kustomize` est un outil de personnalisation de fichiers YAML intégré à kubectl, dont on ne se servira pas ici.

**Pourquoi :** vous récupérez la branche du TP (votre travail du jour 1 est mis de côté, pas perdu) et vous vérifiez que kubectl parle bien au cluster de Huiteo.

```bash
# Se placer dans le dépôt de Huiteo
cd ~/huiteo
# Récupérer les branches à jour depuis le dépôt distant
git fetch
# Mettre de côté le travail du TP précédent, y compris les fichiers nouveaux
git stash -u
# Passer sur la branche de ce TP
git checkout tp-05-cluster
# Vérifier la version de kubectl (Client) et celle du cluster (Server) : Client et Server en v1.36.x
kubectl version
```

**Attendu :** `Switched to branch 'tp-05-cluster'`, puis trois lignes `Client Version: v1.36.x`, `Kustomize Version: v5.…` et `Server Version: v1.36.x`. Si la ligne `Server Version` manque et qu'une erreur `connection refused` s'affiche, le cluster ne répond pas : prévenez le formateur.

Le cluster a été monté avant la formation par `lab/preparer-lab.sh` (voir `guide-installation-lab.md`) : on ne l'installe pas, on l'exploite.

| Machine | IP | Rôle |
|---------|----|------|
| `client` | 10.10.0.10 | votre poste : kubectl, Helm, navigateur |
| `control-plane` | 10.10.0.10 | control plane : la même machine que `client` |
| `worker-1` | 10.10.0.11 | nœud |
| `worker-2` | 10.10.0.12 | nœud |

Les nœuds sont joignables en SSH depuis `client` avec le compte `formation` : `ssh formation@control-plane`.

## Étapes

### 1. La connexion au cluster (8 min)

> **À savoir – kubeconfig et contexte** : kubectl lit sa configuration dans un fichier appelé **kubeconfig** (par défaut `~/.kube/config`). Il y trouve l'adresse de l'API Server (`server:`), votre identité (`user:`, ici un certificat) et le **contexte** : l'association « tel cluster + tel utilisateur » utilisée par défaut. `kubectl config get-contexts` liste les contextes (l'étoile `*` marque celui en cours), `kubectl config view --minify` affiche la configuration du seul contexte en cours (certificats masqués).

> **À savoir – `kubectl cluster-info` et CoreDNS** : `cluster-info` demande au cluster l'adresse de l'API Server et des services de base qu'il publie. On y verra **CoreDNS**, le DNS interne du cluster : il donnera plus tard un nom à chaque application (TP 06).

**Pourquoi :** avant de toucher au cluster, Sophie veut savoir à quel serveur kubectl s'adresse et sous quelle identité : tout ce que vous ferez passera par là.

```bash
# Lister les contextes (cluster + utilisateur) connus de kubectl ; l'étoile marque celui en cours
kubectl config get-contexts
# Afficher la configuration du seul contexte en cours, filtrée sur l'adresse du serveur, l'utilisateur et les noms
kubectl config view --minify | grep -E 'server:|user:|name:'
# Demander au cluster l'adresse de son API Server et de ses services de base
kubectl cluster-info
```

**Attendu :** un seul contexte, `kubernetes-admin@kubernetes`, marqué `*`, avec le cluster `kubernetes` et l'utilisateur `kubernetes-admin` ; la ligne `server: https://10.10.0.10:6443` ; puis `Kubernetes control plane is running at https://10.10.0.10:6443` et `CoreDNS is running at …`.

**Question 1** – À quelle adresse et sur quel port kubectl envoie-t-il ses requêtes ? Avec quelle identité ? Où est rangé ce fichier ?

### 2. Les nœuds (7 min)

> **À savoir – lire le cluster avec kubectl** : les commandes suivent toujours le même modèle, `kubectl <verbe> <type d'objet> [<nom>]`. `get` affiche une liste courte ; `-o wide` y ajoute des colonnes (pour un nœud : `INTERNAL-IP`, `OS-IMAGE`, `KERNEL-VERSION`, `CONTAINER-RUNTIME`). `describe` affiche la fiche complète d'un objet. Dans `get nodes`, `STATUS Ready` signifie que le nœud est en état d'accueillir des conteneurs, `ROLES` indique s'il fait partie du control plane, `VERSION` est la version de Kubernetes installée dessus.

> **À savoir – container runtime** : c'est le moteur qui lance réellement les conteneurs sur chaque nœud. Ici, c'est **containerd** (le moteur que Docker utilise lui-même en dessous, vu au jour 1) : Kubernetes n'a pas besoin de Docker.

> **À savoir – Capacity et Allocatable** : dans la fiche d'un nœud, `Capacity` est ce que la machine possède (processeurs, mémoire, disque, nombre maximal de pods : 110 par défaut) ; `Allocatable` est ce qui reste pour les applications, une fois réservée la part du système. C'est sur `Allocatable` que Kubernetes se base pour placer les applications.

> **À savoir – taint** : une taint (« souillure ») est une marque posée sur un nœud qui repousse les applications, sauf celles qui déclarent explicitement la supporter (une « tolérance »). `node-role.kubernetes.io/control-plane:NoSchedule` veut dire : « ne placez rien ici, sauf ce qui tolère cette marque ». C'est ce qui réserve le control plane aux composants système.

**Pourquoi :** on fait l'inventaire des trois machines louées par Huiteo : leur état, leur version, leurs ressources, et ce qui empêche d'utiliser l'une d'elles pour les applications.

```bash
# Lister les nœuds avec les colonnes détaillées : IP, OS, noyau, container runtime
kubectl get nodes -o wide
# Afficher ce que worker-1 possède (Capacity) et ce qu'il peut donner aux pods (Allocatable)
kubectl describe node worker-1 | grep -A 6 -E '^Capacity|^Allocatable'
# Afficher les taints du control plane, qui repoussent les pods ordinaires
kubectl describe node control-plane | grep -A 2 Taints
```

**Attendu :** trois nœuds `control-plane`, `worker-1`, `worker-2` en `Ready`, en `v1.36.x`, avec `Ubuntu 24.04…` et `containerd://…` ; pour `worker-1`, deux blocs `Capacity:` et `Allocatable:` (cpu, ephemeral-storage, memory, pods: 110…) ; pour `control-plane`, `Taints: node-role.kubernetes.io/control-plane:NoSchedule`.

**Question 2** – Quelle version de Kubernetes, quel container runtime, quel OS ? Pourquoi vos applications ne seront-elles pas placées sur `control-plane` ?

### 3. Le control plane (12 min)

> **À savoir – Pod** : dans Kubernetes, on ne lance pas un conteneur seul, on lance un **pod** : un ou plusieurs conteneurs lancés ensemble, sur le même nœud, avec une seule adresse IP. C'est la plus petite unité que Kubernetes place et surveille. Dans `get pods`, `READY 1/1` compte les conteneurs prêts sur le total, `STATUS` donne l'état (`Running` : en marche), `RESTARTS` le nombre de redémarrages ; avec `-o wide`, on voit aussi l'`IP` du pod et le `NODE` sur lequel il tourne.

> **À savoir – namespace, `-n` et `kube-system`** : un namespace est un dossier logique qui range les objets du cluster ; deux namespaces ne se mélangent pas. L'option `-n <namespace>` dit à kubectl dans quel namespace travailler (sans elle, il utilise `default`). **`kube-system`** est le namespace réservé aux composants du cluster lui-même.

> **À savoir – les composants du control plane** : quatre programmes, chacun dans un pod nommé `<composant>-control-plane`. **kube-apiserver** : l'API Server, la porte d'entrée unique. **etcd** : la base de données qui garde l'état de tout le cluster. **kube-scheduler** : choisit un nœud pour chaque nouveau pod. **kube-controller-manager** : regroupe les « contrôleurs », des boucles qui comparent en permanence l'état voulu à l'état réel et corrigent l'écart.

> **À savoir – les autres pods de `kube-system`** : **coredns** est le DNS interne ; **kube-proxy** programme sur chaque nœud les règles réseau qui permettent de joindre les applications par une adresse stable (les Services, TP 06) ; **calico-node** est l'agent réseau (le **CNI**, l'extension qui donne une IP à chaque pod et relie les pods de nœuds différents) ; **calico-kube-controllers** l'accompagne côté control plane ; **metrics-server** mesure la consommation CPU et mémoire des pods. Les composants système utilisent l'IP de leur nœud (10.10.0.x) ; les pods ordinaires reçoivent de Calico une IP en 10.244.x.x.

> **À savoir – kubelet et pods statiques** : le **kubelet** est l'agent Kubernetes installé sur chaque nœud : il lance les conteneurs des pods qui lui sont confiés, via le container runtime. Il sait aussi lancer des **pods statiques** : des pods décrits dans des fichiers YAML posés dans un dossier du nœud (`/etc/kubernetes/manifests`), qu'il démarre lui-même, sans demander à l'API Server.

> **À savoir – `ssh`** : `ssh formation@control-plane '<commande>'` ouvre une connexion sécurisée vers la machine `control-plane` avec le compte `formation`, y exécute la commande entre apostrophes, affiche le résultat sur `client` et referme la connexion : vous restez sur `client`. Ici, `control-plane` est la même machine que `client`, mais on passe quand même par `ssh`, comme sur un vrai cluster où le control plane est une autre machine.

> **À savoir – `crictl`** : `crictl` est un outil installé sur chaque nœud qui interroge directement le container runtime (containerd), sans passer par Kubernetes : c'est l'équivalent de `docker ps` pour containerd. Il lui faut `sudo`. `crictl ps` liste les conteneurs en marche ; `--name "kube-|etcd"` ne garde que ceux dont le nom contient `kube-` ou `etcd` ; `-o table` affiche un tableau. Le `| cut -c1-110` coupe les lignes trop longues pour l'écran.

> **À savoir – `kubectl get --raw` et `/livez`** : `get --raw <chemin>` envoie une requête brute à un chemin de l'API Server et affiche la réponse telle quelle. `/livez` est le point de santé de l'API Server (« suis-je vivant ? ») ; `?verbose` détaille chaque vérification par une ligne `[+]… ok`.

**Pourquoi :** on regarde le « cerveau » du cluster : les composants qui décident de tout, où ils tournent et qui les a lancés.

```bash
# Lister les pods du namespace système, avec le nœud et l'IP de chacun
kubectl -n kube-system get pods -o wide
# [client → control-plane] Lister les fichiers que le kubelet du control plane lit pour lancer les composants
ssh formation@control-plane 'ls /etc/kubernetes/manifests'
# [client → control-plane] Lister, directement dans containerd, les conteneurs dont le nom contient « kube- » ou « etcd » (largeur coupée à 110 caractères)
ssh formation@control-plane 'sudo crictl ps --name "kube-|etcd" -o table' | cut -c1-110
# Interroger l'API Server sur sa propre santé, en détail, et garder les 5 dernières lignes
kubectl get --raw '/livez?verbose' | tail -5
```

**Attendu :** dans `kube-system`, notamment `etcd-control-plane`, `kube-apiserver-control-plane`, `kube-controller-manager-control-plane`, `kube-scheduler-control-plane` en `Running` sur `control-plane`, plus `coredns-…`, `kube-proxy-…`, `calico-node-…`, `calico-kube-controllers-…` et `metrics-server-…` ; quatre fichiers : `etcd.yaml`, `kube-apiserver.yaml`, `kube-controller-manager.yaml`, `kube-scheduler.yaml` ; un tableau `crictl` avec les conteneurs `etcd`, `kube-apiserver`, `kube-controller-manager`, `kube-scheduler` (et `kube-proxy`) en `Running` ; des lignes `[+]… ok` puis `livez check passed`.

Vous devez reconnaître quatre composants, chacun dans un pod nommé `<composant>-control-plane` : `kube-apiserver`, `etcd`, `kube-scheduler`, `kube-controller-manager`.

**Question 3** – Ces pods n'appartiennent à aucun Deployment. Qui les lance, à partir de quoi ? Pourquoi ne peuvent-ils pas être lancés par l'API Server comme les autres ?

### 4. Les nœuds de travail (8 min)

> **À savoir – services systemd** (rappel du jour 1) : sur Linux, systemd démarre et surveille les programmes de fond, appelés services. `systemctl is-active <service>` répond `active` s'il tourne, une ligne par service. Sur chaque nœud, **kubelet** et **containerd** sont des services systemd, pas des pods : ils doivent tourner avant que le moindre pod puisse exister.

> **À savoir – DaemonSet** : un DaemonSet est un objet Kubernetes qui garantit **un pod sur chaque nœud** (ou sur chaque nœud choisi). Si l'on ajoute un nœud, il y reçoit automatiquement son pod. C'est ainsi que `calico-node` (le réseau des pods) et `kube-proxy` (les règles réseau des Services) sont présents partout. Dans `get daemonsets`, `DESIRED` est le nombre de pods voulus (un par nœud éligible), `CURRENT` ceux qui existent, `READY` ceux qui sont prêts, `UP-TO-DATE` ceux qui sont à la dernière version, `AVAILABLE` ceux qui sont disponibles, `NODE SELECTOR` la condition sur les nœuds (`kubernetes.io/os=linux` : les nœuds Linux). Ici `DESIRED` vaut 3 car il y a trois nœuds Linux, et ces pods tolèrent la taint du control plane.

**Pourquoi :** c'est sur `worker-1` et `worker-2` que tourneront les rendez-vous de Huiteo ; on y regarde ce qui doit être présent avant le moindre pod.

```bash
# [client → worker-1] Vérifier que les deux services systemd de base tournent sur worker-1
ssh formation@worker-1 'systemctl is-active kubelet containerd'
# [client → worker-1] Lister les conteneurs qui tournent sur worker-1, vus par containerd
ssh formation@worker-1 'sudo crictl ps -o table' | cut -c1-110
# Lister les DaemonSets du namespace système (un pod par nœud)
kubectl -n kube-system get daemonsets
```

**Attendu :** deux lignes `active` ; un tableau `crictl` avec au moins `calico-node` et `kube-proxy` ; deux DaemonSets, `calico-node` et `kube-proxy`, avec `DESIRED 3`, `READY 3`.

**Question 4** – Quel composant tourne en service systemd sur chaque nœud, et lesquels tournent en pods ? À quoi servent `kube-proxy` et `calico-node` ?

### 5. Namespaces et objets (5 min)

> **À savoir – les namespaces du cluster** : `default` reçoit les objets créés sans `-n` ; `kube-system` contient les composants du cluster ; `kube-public` contient quelques informations lisibles par tous ; `kube-node-lease` sert aux nœuds à signaler régulièrement qu'ils sont vivants. Les autres (`headlamp`, `metallb-system`, `traefik`, `local-path-storage`…) ont été créés par le lab, un par outil installé. `STATUS Active` : le namespace est utilisable.

> **À savoir – les types d'objets, `api-resources` et `explain`** : tout ce que gère Kubernetes est un **objet** d'un certain type (Pod, Node, Namespace…). `kubectl api-resources` liste les types connus : `NAME` (le nom à taper), `SHORTNAMES` (l'abréviation : `po` pour pods, `svc` pour services), `APIVERSION` (la version de l'API qui le décrit), `NAMESPACED` (`true` s'il vit dans un namespace ; un nœud, lui, n'appartient à aucun namespace), `KIND` (le nom du type dans les fichiers YAML). `--namespaced=true` ne garde que les types rangés dans un namespace. `kubectl explain <type>.<champ>.<sous-champ>` affiche la documentation d'un champ, sans Internet.

**Pourquoi :** avant de créer quoi que ce soit, on se donne un espace d'essai séparé, `essai`, et on apprend à trouver soi-même les objets et leurs champs.

```bash
# Lister les namespaces existants
kubectl get namespaces
# Créer un namespace d'essai pour ce TP, qu'on supprimera à la fin
kubectl create namespace essai
# Lister les 15 premiers types d'objets qui vivent dans un namespace
kubectl api-resources --namespaced=true | head -15
# Afficher la documentation du champ image d'un conteneur de pod
kubectl explain pod.spec.containers.image
```

**Attendu :** les namespaces `default`, `kube-system`, `kube-public`, `kube-node-lease` et ceux du lab (`headlamp`, `metallb-system`, `traefik`, `local-path-storage`…), tous `Active` ; `namespace/essai created` ; un tableau `NAME SHORTNAMES APIVERSION NAMESPACED KIND` (`configmaps cm`, `pods po`, `services svc`…) ; la fiche `FIELD: image <string>` avec sa description.

### 6. Un Pod, seul (10 min)

> **À savoir – `kubectl run`** : `kubectl run <nom> --image=<image>` crée un pod unique, comme un `docker run` : personne ne le surveille ni ne le recrée. L'image `nginx-unprivileged` est un nginx qui tourne sans droits d'administrateur ; il ne peut donc pas écouter sur le port 80 et écoute sur **8080**. `--port 8080` indique ce port dans la description du pod.

> **À savoir – `-w` et les états d'un pod** : l'option `-w` (watch) ne rend pas la main : kubectl affiche une nouvelle ligne à chaque changement, jusqu'à Ctrl+C. Un pod passe par `Pending` (accepté, pas encore placé ni démarré), `ContainerCreating` (le nœud est choisi, l'image se télécharge et le conteneur se crée), puis `Running`. L'IP en `10.244.…` lui est donnée par Calico.

**Pourquoi :** on lance un pod « à la main », sans rien pour le surveiller, pour voir le travail du scheduler et du kubelet.

```bash
# Créer un pod nginx nommé hello dans le namespace essai, qui écoute sur le port 8080
kubectl -n essai run hello --image=ghcr.io/nginx/nginx-unprivileged:1.28-alpine --port 8080
# Suivre en direct l'état du pod, avec son nœud et son IP
kubectl -n essai get pod hello -o wide -w
```

**Attendu :** `pod/hello created`, puis le pod passe de `Pending` à `ContainerCreating` puis `Running`, avec une IP en `10.244.…` et un nœud `worker-1` ou `worker-2`. La commande ne rend pas la main : c'est normal.

Attendez `Running` puis Ctrl+C.

> **À savoir – les événements (Events)** : à chaque étape importante, les composants du cluster laissent un **événement** attaché à l'objet concerné. `kubectl describe pod` les affiche en bas de la fiche, dans un tableau : `Type` (`Normal` ou `Warning`), `Reason` (ce qui s'est passé : `Scheduled`, `Pulling`, `Pulled`, `Created`, `Started`), `Age`, `From` (qui l'a fait : `default-scheduler` ou `kubelet`), `Message`. Le `sed -n '/^Events/,$p'` n'affiche que la partie qui va de la ligne `Events` jusqu'à la fin.

**Pourquoi :** les événements du pod montrent qui a fait quoi, dans l'ordre.

```bash
# Afficher seulement la partie Events de la description du pod, jusqu'à la fin
kubectl -n essai describe pod hello | sed -n '/^Events/,$p'
```

**Attendu :** un tableau `Type  Reason  Age  From  Message` avec les lignes `Scheduled` (From `default-scheduler`, « Successfully assigned essai/hello to worker-… »), `Pulling`, `Pulled`, `Created`, `Started` (From `kubelet`).

Les événements racontent l'histoire : `Scheduled` (par `default-scheduler`, qui a choisi un nœud), `Pulled`, `Created`, `Started` (par le kubelet de ce nœud).

**Pourquoi :** on supprime ce pod pour voir si quelqu'un le remplace.

```bash
# Supprimer le pod hello
kubectl -n essai delete pod hello
# Lister les pods restants dans le namespace essai
kubectl -n essai get pods
```

**Attendu :** `pod "hello" deleted` (quelques secondes d'attente), puis `No resources found in essai namespace.`

Le pod a disparu, et personne ne le recrée.

### 7. Un Deployment, qui veille (12 min)

> **À savoir – Deployment, ReplicaSet et réconciliation** : au lieu de lancer des pods, on décrit un **état voulu** (« 3 pods de telle image ») et des contrôleurs le maintiennent : c'est la **réconciliation**. Un **ReplicaSet** garde en vie un nombre donné de pods identiques : s'il en manque, il en crée. Un **Deployment** crée et pilote le ReplicaSet (un par version de l'application, utile pour les mises à jour du TP 07) : c'est l'objet qu'on utilise au quotidien. Les noms s'emboîtent : Deployment `hello`, ReplicaSet `hello-<suffixe>`, pods `hello-<suffixe>-<5 caractères>`.

> **À savoir – label et selector** : un **label** (étiquette) est une paire `clé=valeur` collée sur un objet, par exemple `app=hello`. Un **selector** est un filtre sur ces étiquettes : c'est ainsi qu'un ReplicaSet reconnaît « ses » pods. Dans la colonne `SELECTOR` de `get -o wide`, vous verrez `app=hello` (et `pod-template-hash=…`, une étiquette ajoutée pour distinguer les versions).

> **À savoir – `--replicas`, `rollout status` et plusieurs types à la fois** : `--replicas=3` fixe le nombre de pods voulus. `kubectl rollout status deployment <nom>` attend que tous les pods du Deployment soient prêts, puis rend la main. `get deployment,replicaset,pod` (types séparés par des virgules, sans espace) liste trois types d'objets en une commande ; pour le ReplicaSet, `DESIRED` est le nombre voulu, `CURRENT` le nombre existant, `READY` le nombre prêt.

**Pourquoi :** cette fois, on demande un état (« 3 exemplaires ») à un Deployment, et on laisse les contrôleurs le maintenir : c'est ainsi que Huiteo tournera.

```bash
# Créer un Deployment hello de 3 pods nginx, port 8080
kubectl -n essai create deployment hello --image=ghcr.io/nginx/nginx-unprivileged:1.28-alpine --replicas=3 --port 8080
# Attendre que les 3 pods soient prêts
kubectl -n essai rollout status deployment hello
# Lister ensemble le Deployment, son ReplicaSet et ses pods, en détail
kubectl -n essai get deployment,replicaset,pod -o wide
```

**Attendu :** `deployment.apps/hello created`, puis `deployment "hello" successfully rolled out` ; `deployment.apps/hello` en `3/3`, un `replicaset.apps/hello-<suffixe>` avec `DESIRED 3 CURRENT 3 READY 3`, et trois pods `hello-<suffixe>-<5 caractères>` en `Running`, répartis sur `worker-1` et `worker-2`.

Supprimez un pod (prenez son nom dans la liste) et regardez :

> **À savoir – `-o jsonpath`, variable shell et `--wait=false`** : l'API répond en JSON ; `-o jsonpath='{…}'` extrait un seul champ de cette réponse. `{.items[0].metadata.name}` se lit « dans la liste (`items`), le premier élément (`[0]`), son nom (`metadata.name`) ». `POD=$( … )` range le résultat de la commande dans une variable shell `POD`, réutilisée ensuite avec `$POD`. `--wait=false` rend la main tout de suite, sans attendre que le pod soit complètement arrêté ; pendant son arrêt, il s'affiche en `Terminating`.

**Pourquoi :** on retire un pod au Deployment, sans attendre, et on observe la réaction du cluster.

```bash
# Ranger dans la variable POD le nom du premier pod du namespace
POD=$(kubectl -n essai get pods -o jsonpath='{.items[0].metadata.name}')
# Supprimer ce pod sans attendre la fin de son arrêt
kubectl -n essai delete pod $POD --wait=false
# Suivre en direct la liste des pods
kubectl -n essai get pods -w
```

**Attendu :** `pod "hello-…" deleted`, puis dans la liste suivie, l'ancien pod passe en `Terminating` et un nouveau pod `hello-…` (nom inconnu jusque-là, `AGE` de quelques secondes) apparaît en `ContainerCreating` puis `Running`.

Un nouveau pod apparaît en quelques secondes. Ctrl+C.

> **À savoir – `ownerReferences`, boucle jsonpath et `scale`** : chaque objet créé par un autre porte, dans `metadata.ownerReferences`, le type (`kind`) et le nom de son propriétaire. `{range .items[*]} … {end}` est une boucle jsonpath : elle répète ce qui est entre les deux pour chaque élément de la liste, et `{"\n"}` ajoute un retour à la ligne. `kubectl scale deployment <nom> --replicas=5` change le nombre de pods voulu.

**Pourquoi :** on lit les liens de propriété (`ownerReferences`) pour comprendre qui possède qui, puis on change le nombre d'exemplaires.

```bash
# Pour chaque pod, afficher son nom et son propriétaire (type/nom)
kubectl -n essai get pod -o jsonpath='{range .items[*]}{.metadata.name}{" → "}{.metadata.ownerReferences[0].kind}/{.metadata.ownerReferences[0].name}{"\n"}{end}'
# Afficher le propriétaire du ReplicaSet
kubectl -n essai get replicaset -o jsonpath='{.items[0].metadata.ownerReferences[0].kind}{"/"}{.items[0].metadata.ownerReferences[0].name}{"\n"}'
# Passer le Deployment de 3 à 5 pods
kubectl -n essai scale deployment hello --replicas=5
# Voir les 5 pods et leurs nœuds
kubectl -n essai get pods -o wide
```

**Attendu :** trois lignes `hello-<suffixe>-<xxxxx> → ReplicaSet/hello-<suffixe>` ; puis `Deployment/hello` ; `deployment.apps/hello scaled` ; cinq pods `Running`, tous sur `worker-1` ou `worker-2` (souvent 3 et 2), aucun sur `control-plane`.

**Question 5** – Qui a recréé le pod supprimé ? Dessinez la chaîne Deployment → ReplicaSet → Pod, et dites quel contrôleur s'occupe de quoi. Sur quels nœuds sont les 5 pods ?

### 8. L'API REST (5 min)

> **À savoir – l'API REST de Kubernetes** : chaque type d'objet a une adresse HTTP sur l'API Server. Les types de base (pods, services, namespaces…) sont sous `/api/v1/…` ; les autres sont rangés par **groupe** et version, sous `/apis/<groupe>/<version>/…` (les Deployments : `/apis/apps/v1/…`). Puis viennent le namespace et le type : `/api/v1/namespaces/essai/pods`. La réponse est un document JSON dont la liste d'objets est dans `items`.

> **À savoir – `-v=6`** : l'option `-v` (verbosité) fait écrire à kubectl son journal interne ; au niveau 6, il affiche chaque requête HTTP envoyée (méthode `GET`, URL, code de réponse `200 OK`). Ce journal part sur la sortie d'erreur, d'où le `2>&1` qui le renvoie dans le tube vers `grep`. Avec `jq` (vu au jour 1), `.items[]` parcourt la liste des objets ; `-r` affiche le texte sans guillemets.

> **À savoir – `kubectl proxy`, `&`, `jobs` et `kill %1`** : `kubectl proxy` ouvre sur votre poste un relais HTTP (ici sur le port 8001) vers l'API Server, qui ajoute vos identifiants à chaque requête : un simple `curl` sur `http://localhost:8001` suffit alors. Le `&` final lance la commande **en arrière-plan** : le terminal vous rend la main et affiche `[1] <numéro>` (1 = numéro de la tâche). `jobs` liste ces tâches, `kill %1` arrête la tâche n° 1. `sort | uniq -c` trie puis compte les lignes identiques.

**Pourquoi :** kubectl n'est qu'un client de l'API REST de Kubernetes ; on regarde les requêtes HTTP qu'il envoie, puis on interroge l'API soi-même.

```bash
# Lister les pods en mode bavard (niveau 6) et garder les 2 premières requêtes GET vers l'API
kubectl -n essai get pods -v=6 2>&1 | grep -E 'GET.*https' | head -2
# Lire les Deployments directement par leur chemin d'API, et en tirer « nom : prêts/demandés »
kubectl get --raw /apis/apps/v1/namespaces/essai/deployments | jq -r '.items[] | "\(.metadata.name) : \(.status.readyReplicas)/\(.spec.replicas)"'
# Ouvrir en arrière-plan un relais local vers l'API sur le port 8001, qui ajoute vos identifiants
kubectl proxy --port 8001 >/dev/null 2>&1 &
# Laisser une seconde au relais pour démarrer
sleep 1
# Interroger l'API avec un simple curl, et compter les pods par nœud
curl -s http://localhost:8001/api/v1/namespaces/essai/pods | jq -r '.items[].spec.nodeName' | sort | uniq -c
# Arrêter le relais lancé en arrière-plan
kill %1
```

**Attendu :** une ou deux lignes de journal contenant `GET` et `https://10.10.0.10:6443/api/v1/namespaces/essai/pods?limit=500` avec `200 OK` ; `hello : 5/5` ; `[1] <numéro>` au lancement du relais ; deux lignes de décompte, par exemple `3 worker-1` et `2 worker-2` ; enfin rien, ou `[1]+ Terminated …`.

`kubectl proxy` tourne en arrière-plan le temps de la requête ; `kill %1` l'arrête.

### 9. L'interface web : Headlamp (3 min)

Le Dashboard Kubernetes historique a été retiré par le projet ; l'interface web recommandée est Headlamp, installée sur le lab.

> **À savoir – ServiceAccount et jeton** : un **compte de service** (ServiceAccount) est une identité Kubernetes donnée à un programme, et non à une personne. `kubectl create token <compte>` fabrique pour ce compte un **jeton** (une longue chaîne signée qui commence par `eyJ…`), valable ici 4 heures (`--duration=4h`). Headlamp n'a aucun droit propre : c'est avec ce jeton qu'il parlera à l'API Server.

> **À savoir – Service et `port-forward`** : un **Service** est une adresse stable devant un groupe de pods (on les étudie au TP 06) ; `svc/headlamp` désigne le Service `headlamp`. `kubectl port-forward svc/headlamp 4466:80` relie le port 4466 de votre poste (à gauche du `:`) au port 80 du Service (à droite), en passant par l'API Server : rien n'est ouvert sur le réseau. Lancé avec `&`, il tourne en arrière-plan jusqu'à `kill %1`.

**Pourquoi :** certaines personnes de Huiteo préféreront une interface graphique ; elle passe par la même API, avec un jeton d'identification.

```bash
# Fabriquer un jeton de connexion pour le compte de service headlamp, valable 4 heures
kubectl -n headlamp create token headlamp --duration=4h
# Rediriger en arrière-plan le port 4466 de votre poste vers le Service headlamp
kubectl -n headlamp port-forward svc/headlamp 4466:80 >/dev/null 2>&1 &
```

**Attendu :** une longue chaîne commençant par `eyJ…` (le jeton, à copier) ; puis `[1] <numéro>`.

Ouvrez <http://localhost:4466> dans Firefox, collez le jeton, et retrouvez le Deployment `hello` dans le namespace `essai`. Arrêtez ensuite la redirection : `kill %1`.

> Si `svc/headlamp` n'existe pas (`kubectl -n headlamp get svc`), Headlamp n'a pas été installé sur ce lab : passez cette étape.

## Nettoyage

> **À savoir – supprimer un namespace** : `kubectl delete namespace` supprime le namespace **et tout ce qu'il contient** (ici le Deployment, son ReplicaSet et ses pods) ; la commande attend la fin, quelques secondes. `jobs` (vu à l'étape 8) doit ensuite ne rien afficher.

**Pourquoi :** on rend le cluster propre pour le TP suivant, et on vérifie qu'aucun relais (proxy, port-forward) ne tourne encore.

```bash
# Supprimer le namespace essai et tout ce qu'il contient
kubectl delete namespace essai
# Lister les tâches en arrière-plan : aucune tâche en arrière-plan ne doit rester
jobs
```

**Attendu :** `namespace "essai" deleted` (après quelques secondes), puis aucune ligne pour `jobs`.

## Questions de fin

6. Où est stocké l'état du cluster ? Que se passe-t-il pour les applications déjà lancées si `control-plane` s'arrête ? Et si `worker-1` s'arrête ?
7. Minikube, kubeadm, K3s, EKS / AKS / GKE : lequel choisir pour un poste de développeur, un cluster sur ses propres serveurs, un objet connecté, la production de Huiteo chez un cloud ?

## Bonus

- `kubectl get events -A --sort-by=.lastTimestamp | tail` : les derniers événements de tout le cluster (`-A` : tous les namespaces à la fois ; `--sort-by=.lastTimestamp` : trié par date du dernier passage).
- `ssh formation@control-plane 'sudo cat /etc/kubernetes/manifests/kube-apiserver.yaml' | grep -E 'etcd-servers|service-cluster-ip-range|authorization-mode'` (`[client → control-plane]` : on lit le manifest du pod statique de l'API Server et on y cherche l'adresse d'etcd, la plage d'adresses des Services et le mode d'autorisation)
