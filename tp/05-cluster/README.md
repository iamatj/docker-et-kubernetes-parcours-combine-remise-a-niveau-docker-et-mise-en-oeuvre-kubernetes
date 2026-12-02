# TP 05 – Explorer le cluster

| Durée | Branche | Correction |
|-------|---------|------------|
| 70 min (9h35 – 10h45) | `tp-05-cluster` | `solutions/05-cluster/README.md` |

## L'incident

> Lundi, 9h. Huiteo a loué un cluster Kubernetes de trois machines chez un hébergeur, monté avec kubeadm. Sophie reçoit un fichier `kubeconfig` et un mail : « Votre cluster est prêt. » Avant d'y mettre le moindre rendez-vous, elle veut savoir ce qui tourne, où, et qui décide de quoi.

## Objectifs

- Se connecter au cluster et lire son architecture : control plane, nœuds, composants système.
- Voir le rôle de chaque composant en action : API Server, scheduler, controller manager, kubelet, container runtime.
- Manipuler les objets fondamentaux : Namespace, Pod, ReplicaSet, Deployment.
- Accéder au cluster de trois façons : kubectl, l'API REST, une interface web.

## Point de départ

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

**Pourquoi :** on regarde le « cerveau » du cluster : les composants qui décident de tout, où ils tournent et qui les a lancés.

```bash
# Lister les pods du namespace système, avec le nœud et l'IP de chacun
kubectl -n kube-system get pods -o wide
# Lister les fichiers que le kubelet du control plane lit pour lancer les composants
ssh formation@control-plane 'ls /etc/kubernetes/manifests'
# Lister, directement dans containerd, les conteneurs dont le nom contient « kube- » ou « etcd » (largeur coupée à 110 caractères)
ssh formation@control-plane 'sudo crictl ps --name "kube-|etcd" -o table' | cut -c1-110
# Interroger l'API Server sur sa propre santé, en détail, et garder les 5 dernières lignes
kubectl get --raw '/livez?verbose' | tail -5
```

**Attendu :** dans `kube-system`, notamment `etcd-control-plane`, `kube-apiserver-control-plane`, `kube-controller-manager-control-plane`, `kube-scheduler-control-plane` en `Running` sur `control-plane`, plus `coredns-…`, `kube-proxy-…`, `calico-node-…`, `calico-kube-controllers-…` et `metrics-server-…` ; quatre fichiers : `etcd.yaml`, `kube-apiserver.yaml`, `kube-controller-manager.yaml`, `kube-scheduler.yaml` ; un tableau `crictl` avec les conteneurs `etcd`, `kube-apiserver`, `kube-controller-manager`, `kube-scheduler` (et `kube-proxy`) en `Running` ; des lignes `[+]… ok` puis `livez check passed`.

Vous devez reconnaître quatre composants, chacun dans un pod nommé `<composant>-control-plane` : `kube-apiserver`, `etcd`, `kube-scheduler`, `kube-controller-manager`.

**Question 3** – Ces pods n'appartiennent à aucun Deployment. Qui les lance, à partir de quoi ? Pourquoi ne peuvent-ils pas être lancés par l'API Server comme les autres ?

### 4. Les nœuds de travail (8 min)

**Pourquoi :** c'est sur `worker-1` et `worker-2` que tourneront les rendez-vous de Huiteo ; on y regarde ce qui doit être présent avant le moindre pod.

```bash
# Vérifier que les deux services systemd de base tournent sur worker-1
ssh formation@worker-1 'systemctl is-active kubelet containerd'
# Lister les conteneurs qui tournent sur worker-1, vus par containerd
ssh formation@worker-1 'sudo crictl ps -o table' | cut -c1-110
# Lister les DaemonSets du namespace système (un pod par nœud)
kubectl -n kube-system get daemonsets
```

**Attendu :** deux lignes `active` ; un tableau `crictl` avec au moins `calico-node` et `kube-proxy` ; deux DaemonSets, `calico-node` et `kube-proxy`, avec `DESIRED 3`, `READY 3`.

**Question 4** – Quel composant tourne en service systemd sur chaque nœud, et lesquels tournent en pods ? À quoi servent `kube-proxy` et `calico-node` ?

### 5. Namespaces et objets (5 min)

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

**Pourquoi :** on lance un pod « à la main », sans rien pour le surveiller, pour voir le travail du scheduler et du kubelet.

```bash
# Créer un pod nginx nommé hello dans le namespace essai, qui écoute sur le port 8080
kubectl -n essai run hello --image=ghcr.io/nginx/nginx-unprivileged:1.28-alpine --port 8080
# Suivre en direct l'état du pod, avec son nœud et son IP
kubectl -n essai get pod hello -o wide -w
```

**Attendu :** `pod/hello created`, puis le pod passe de `Pending` à `ContainerCreating` puis `Running`, avec une IP en `10.244.…` et un nœud `worker-1` ou `worker-2`. La commande ne rend pas la main : c'est normal.

Attendez `Running` puis Ctrl+C.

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

- `kubectl get events -A --sort-by=.lastTimestamp | tail` : les derniers événements de tout le cluster.
- `ssh formation@control-plane 'sudo cat /etc/kubernetes/manifests/kube-apiserver.yaml' | grep -E 'etcd-servers|service-cluster-ip-range|authorization-mode'`
