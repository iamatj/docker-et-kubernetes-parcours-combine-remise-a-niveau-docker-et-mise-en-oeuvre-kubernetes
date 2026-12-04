# Cheat sheet – Docker et Kubernetes

Les commandes et les notions essentielles de la formation, sur une page. Les noms en `<…>` sont à remplacer.

**Sommaire :** [Docker](#docker) · [Dockerfile](#dockerfile) · [Docker Compose](#docker-compose) · [Kubernetes : les objets](#kubernetes--les-objets) · [kubectl](#kubectl) · [Diagnostiquer](#diagnostiquer) · [Le YAML](#le-yaml) · [Helm](#helm) · [Les pièges](#les-pièges)

---

## Docker

### Les mots

| Mot | En une phrase |
|-----|---------------|
| **Image** | un modèle figé : un programme et tout ce qu'il lui faut, en couches |
| **Conteneur** | une image qui tourne, isolée du reste de la machine |
| **Registre** | là où l'on stocke et partage les images (Docker Hub, ghcr.io, un registre privé) |
| **Tag** | la version d'une image : `nginx:1.28-alpine` |
| **Volume** | un espace de stockage qui survit au conteneur |
| **Réseau** | les conteneurs d'un même réseau se joignent par leur nom |

### Les images

| Commande | Ce qu'elle fait |
|----------|-----------------|
| `docker pull <image>:<tag>` | télécharger une image |
| `docker image ls` | lister les images présentes |
| `docker build -t <nom>:<tag> .` | construire une image à partir du Dockerfile du dossier courant |
| `docker build --build-arg VERSION=1.1 -t <nom>:1.1 .` | construire en passant un argument au Dockerfile |
| `docker tag <image> <registre>/<nom>:<tag>` | donner un autre nom à une image, par exemple pour la pousser |
| `docker login <registre>` | s'identifier auprès d'un registre |
| `docker push <registre>/<nom>:<tag>` | envoyer une image vers un registre |
| `docker image history <image>` | voir les couches d'une image et leur taille |
| `docker image inspect <image>` | tout le détail d'une image |
| `docker rmi <image>` | supprimer une image |
| `trivy image <image>` | chercher les failles connues dans une image |

### Les conteneurs

| Commande | Ce qu'elle fait |
|----------|-----------------|
| `docker run -d --name <nom> -p 8080:80 <image>` | lancer un conteneur en arrière-plan, port 8080 de la machine vers le port 80 du conteneur |
| `docker run --rm -it <image> sh` | lancer un conteneur jetable avec un terminal, supprimé à la sortie |
| `docker ps` | les conteneurs qui tournent (`-a` : aussi les arrêtés) |
| `docker logs <nom>` | ce que le conteneur a affiché (`-f` : en continu) |
| `docker exec -it <nom> sh` | ouvrir un terminal dans un conteneur qui tourne |
| `docker stop <nom>` / `docker start <nom>` / `docker restart <nom>` | arrêter, démarrer, redémarrer |
| `docker rm <nom>` | supprimer un conteneur arrêté (`-f` : même s'il tourne) |
| `docker inspect <nom>` | tout le détail : IP, volumes, variables… |
| `docker stats --no-stream` | la consommation CPU et mémoire de chaque conteneur |
| `docker cp <nom>:/chemin ./` | copier un fichier entre le conteneur et la machine |

Les options utiles de `docker run` :

| Option | Effet |
|--------|-------|
| `-d` | en arrière-plan |
| `--name <nom>` | donner un nom au conteneur |
| `-p 8080:80` | publier un port : **machine:conteneur** |
| `-e CLE=valeur` | une variable d'environnement |
| `-v <volume>:/chemin` | monter un volume dans le conteneur |
| `--network <réseau>` | brancher le conteneur sur un réseau |
| `--rm` | supprimer le conteneur quand il s'arrête |
| `--restart unless-stopped` | le relancer automatiquement |

### Volumes, réseaux, ménage

| Commande | Ce qu'elle fait |
|----------|-----------------|
| `docker volume create <nom>` / `docker volume ls` / `docker volume rm <nom>` | gérer les volumes |
| `docker network create <nom>` / `docker network ls` | gérer les réseaux |
| `docker system df` | la place prise par les images, conteneurs et volumes |
| `docker system prune` | supprimer ce qui ne sert plus (conteneurs arrêtés, images sans nom…) |
| `docker volume prune` | supprimer les volumes inutilisés : **attention aux données** |

---

## Dockerfile

| Instruction | Rôle |
|-------------|------|
| `FROM <image>` | l'image de départ (`FROM … AS build` : une étape nommée) |
| `WORKDIR /app` | le dossier de travail pour la suite |
| `COPY <source> <dest>` | copier des fichiers dans l'image (`COPY --from=build` : depuis une autre étape) |
| `RUN <commande>` | exécuter une commande pendant la construction (installer des paquets…) |
| `ENV CLE=valeur` | une variable d'environnement, présente aussi à l'exécution |
| `ARG CLE` | un argument, seulement pendant la construction (`--build-arg`) |
| `EXPOSE 8080` | documente le port écouté (ne publie rien) |
| `USER <utilisateur>` | l'utilisateur qui lance le programme : **pas root** |
| `CMD ["prog", "arg"]` | la commande lancée au démarrage (remplaçable au `docker run`) |
| `ENTRYPOINT ["prog"]` | le programme lancé au démarrage, `CMD` lui sert d'arguments |

Les bonnes pratiques :
- un **tag précis** (`python:3.13-slim`), jamais `latest` ;
- les instructions qui changent le moins **en haut** (dépendances avant le code), pour profiter du cache ;
- un **multi-stage** : on construit dans une étape, on ne copie que le résultat dans une image légère ;
- un **`.dockerignore`** pour ne pas envoyer `.git`, les secrets ou les fichiers inutiles ;
- un utilisateur **non root** (`USER`) ;
- un scan avec **Trivy** avant de livrer.

---

## Docker Compose

| Commande | Ce qu'elle fait |
|----------|-----------------|
| `docker compose up -d` | créer et lancer tous les services du `compose.yaml` |
| `docker compose up -d --build` | pareil, en reconstruisant les images |
| `docker compose ps` | l'état des services |
| `docker compose logs -f <service>` | les logs d'un service, en continu |
| `docker compose exec <service> sh` | un terminal dans un service |
| `docker compose config` | le fichier final, après calcul : pour vérifier |
| `docker compose down` | tout arrêter et supprimer (`-v` : **les volumes aussi**) |

---

## Kubernetes : les objets

### Du plus petit au plus grand

| Objet | Son travail | Le problème qu'il laisse |
|-------|-------------|--------------------------|
| **Conteneur** | faire tourner une image | — |
| **Pod** | un ou plusieurs conteneurs, une IP, sur un nœud | s'il meurt, personne ne le relance |
| **ReplicaSet** | garder N pods en vie, reconnus **par label** | il ne sait pas changer de version |
| **Deployment** | changer de version progressivement, revenir en arrière | — |

On écrit le **Deployment** ; il crée le ReplicaSet, qui crée les pods.

### Les autres objets

| Objet | Son travail |
|-------|-------------|
| **Namespace** | un rangement logique : les objets d'une équipe ou d'un environnement |
| **Service** | une adresse et un nom DNS stables devant des pods (trouvés par label) |
| **ConfigMap** | la configuration, hors de l'image |
| **Secret** | les données sensibles (base64, **pas chiffré**) |
| **PersistentVolumeClaim (PVC)** | une demande de disque (« 1 Gi, en lecture-écriture ») |
| **PersistentVolume (PV)** | le disque réel, qui répond à un PVC |
| **StorageClass** | la façon de créer les disques à la demande (`reclaimPolicy` : `Delete` ou `Retain`) |
| **StatefulSet** | comme un Deployment, mais avec des noms stables et un disque par pod : pour les bases |
| **Ingress** / **HTTPRoute** | l'entrée HTTP(S) du cluster : un nom de domaine vers un Service |
| **NetworkPolicy** | qui a le droit de parler à qui, entre pods |
| **ServiceAccount**, **Role**, **RoleBinding** | les identités et leurs droits (RBAC) |

### Les types de Service

| Type | Joignable depuis | Exemple |
|------|------------------|---------|
| **ClusterIP** (par défaut) | l'intérieur du cluster seulement | une API, une base |
| **NodePort** | en plus, un port (30000–32767) sur chaque nœud | `http://<nœud>:30080` |
| **LoadBalancer** | en plus, une adresse externe (cloud, MetalLB) | `http://10.10.0.201` |

Un nom de Service se joint par `<service>` dans le même namespace, `<service>.<namespace>` ailleurs.

### Les composants du cluster

| Composant | Où | Rôle |
|-----------|----|------|
| **API Server** | control plane | la porte d'entrée : `kubectl` ne parle qu'à lui |
| **etcd** | control plane | la base de données de l'état du cluster |
| **Scheduler** | control plane | choisit le nœud de chaque nouveau pod |
| **Controller manager** | control plane | les boucles qui rattrapent l'écart entre voulu et réel |
| **kubelet** | chaque nœud | lance les pods du nœud et les surveille (sondes) |
| **kube-proxy** | chaque nœud | fait suivre le trafic des Services vers les pods |
| **CoreDNS** | des pods | le DNS interne : `web` → l'IP du Service |

---

## kubectl

Sur le lab, `k` est un raccourci de `kubectl`. Toutes les commandes acceptent `-n <namespace>`.

### Se repérer

| Commande | Ce qu'elle fait |
|----------|-----------------|
| `kubectl config get-contexts` | les clusters connus, et celui utilisé (`*`) |
| `kubectl config set-context --current --namespace=<ns>` | choisir le namespace par défaut |
| `kubectl get nodes -o wide` | les nœuds, leurs IP, leur version |
| `kubectl get namespaces` | les namespaces |
| `kubectl api-resources` | tous les types d'objets du cluster |
| `kubectl explain deployment.spec.strategy` | la documentation d'un champ, sans quitter le terminal |

### Lire

| Commande | Ce qu'elle fait |
|----------|-----------------|
| `kubectl get pods` | lister (aussi : `deploy`, `rs`, `svc`, `cm`, `secret`, `pvc`, `pv`, `ingress`, `all`…) |
| `kubectl get pods -o wide` | plus de colonnes : IP, nœud |
| `kubectl get pods --show-labels` | avec les labels |
| `kubectl get pods -l app=web` | seulement les objets qui portent ce label |
| `kubectl get pods -w` | suivre les changements en direct (Ctrl+C pour sortir) |
| `kubectl get pods -A` | dans tous les namespaces |
| `kubectl get deployment <nom> -o yaml` | l'objet complet, tel que le cluster le voit |
| `kubectl describe <type> <nom>` | le détail, avec les **Events** en bas |
| `kubectl events --for pod/<nom>` | les événements d'un objet |

### Créer, modifier, supprimer

| Commande | Ce qu'elle fait |
|----------|-----------------|
| `kubectl apply -f <fichier>` | créer ou mettre à jour depuis un fichier (`-f <dossier>` : tous ses fichiers ; `-R` : sous-dossiers compris) |
| `kubectl apply -f <fichier> --dry-run=server` | faire valider par le cluster, sans rien créer |
| `kubectl diff -f <fichier>` | voir ce qu'`apply` changerait |
| `kubectl delete -f <fichier>` | supprimer ce que décrit le fichier |
| `kubectl delete <type> <nom>` | supprimer un objet |
| `kubectl create deployment <nom> --image=<image> --dry-run=client -o yaml` | générer un brouillon de YAML, sans rien créer |
| `kubectl create namespace <nom>` | créer un namespace |
| `kubectl create configmap <nom> --from-literal=CLE=valeur` | créer une ConfigMap |
| `kubectl create secret generic <nom> --from-literal=CLE=valeur` | créer un Secret, sans l'écrire dans un fichier |
| `kubectl label pod <nom> cle=valeur --overwrite` | poser ou changer un label |
| `kubectl scale deployment <nom> --replicas=5` | changer le nombre de pods (sera écrasé par le prochain `apply`) |
| `kubectl edit <type> <nom>` | modifier dans un éditeur : pour dépanner seulement |

### Mettre à jour

| Commande | Ce qu'elle fait |
|----------|-----------------|
| `kubectl rollout status deployment <nom>` | suivre une mise à jour jusqu'au bout |
| `kubectl rollout history deployment <nom>` | les révisions |
| `kubectl rollout undo deployment <nom>` | revenir à la révision précédente (`--to-revision=N`) |
| `kubectl rollout restart deployment <nom>` | redémarrer progressivement tous les pods (pour relire une ConfigMap) |
| `kubectl set image deployment/<nom> <conteneur>=<image>:<tag>` | changer l'image en une commande |

### Entrer, tester

| Commande | Ce qu'elle fait |
|----------|-----------------|
| `kubectl logs <pod>` | les logs (`-f` : en continu ; `--previous` : le conteneur d'avant ; `-c <conteneur>` : si plusieurs) |
| `kubectl logs deployment/<nom>` | les logs d'un des pods du Deployment |
| `kubectl exec -it <pod> -- sh` | un terminal dans un conteneur |
| `kubectl exec deployment/<nom> -- printenv` | une commande dans un des pods du Deployment |
| `kubectl run test --rm -it --restart=Never --image=busybox:1.37 -- sh` | un pod jetable pour tester depuis l'intérieur |
| `kubectl port-forward service/<nom> 8080:80` | un tunnel de votre poste vers un Service (Ctrl+C pour fermer) |
| `kubectl cp <pod>:/chemin ./fichier` | copier un fichier depuis un pod |
| `kubectl auth can-i delete pods --as=<utilisateur>` | vérifier un droit (RBAC) |

---

## Diagnostiquer

On commence **toujours** par `kubectl get pods` : le statut dit où chercher.

| Ce que vous voyez | Ce que ça veut dire | Où chercher |
|-------------------|---------------------|-------------|
| `Pending` | aucun nœud ne convient (CPU, mémoire, taint, volume) | `describe pod` (Events) |
| `ContainerCreating` longtemps | image lourde, ou volume qui ne se monte pas | `describe pod` |
| `ErrImagePull`, `ImagePullBackOff` | image introuvable : nom, tag, registre, identifiants | `describe pod` |
| `CreateContainerConfigError` | une ConfigMap ou un Secret manque | `describe pod` |
| `CrashLoopBackOff`, `Error` | l'application s'arrête toute seule | `logs --previous`, puis `describe pod` (Exit Code) |
| `OOMKilled` (code 137) | dépassement de la limite mémoire | `describe pod`, augmenter `limits.memory` |
| `Running` mais `0/1` | la sonde de disponibilité échoue | `describe pod` (Readiness, Events) |
| `1/1`, Service muet, pas d'Endpoints | le `selector` ne correspond pas aux labels | `describe service`, `get pods --show-labels` |
| `1/1`, Service muet, Endpoints présents | mauvais `targetPort`, ou une NetworkPolicy bloque | `describe service`, `get networkpolicy` |
| tout marche en interne, pas dans le navigateur | Ingress, DNS, `/etc/hosts`, cache du navigateur | `curl`, fenêtre privée |

L'ordre quand « ça ne marche pas » : **pods → Service → test interne → accès externe**.

Les sondes :

| Sonde | Question posée | Si elle échoue |
|-------|----------------|----------------|
| `startupProbe` | a-t-il fini de démarrer ? | les autres sondes attendent ; au bout du délai, redémarrage |
| `readinessProbe` | peut-il recevoir du trafic ? | retiré des Endpoints, **pas** redémarré |
| `livenessProbe` | est-il encore vivant ? | **redémarré** |

---

## Le YAML

### Les règles

- L'indentation se fait **avec des espaces, jamais de tabulation**, 2 espaces par niveau.
- Les éléments d'une liste commencent par `- `.
- `8080` est un nombre, `"8080"` est du texte ; `yes`, `no`, `on`, `off` sans guillemets sont lus comme vrai ou faux.
- Un texte qui contient ` : ` ou `#` se met entre guillemets.
- Plusieurs objets dans un fichier : séparés par une ligne `---`.

### Un Deployment et son Service

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
spec:
  replicas: 3
  selector:
    matchLabels:
      app: web              # le Deployment cherche les pods app: web…
  template:
    metadata:
      labels:
        app: web            # …et colle app: web sur ceux qu'il crée
    spec:
      containers:           # au même niveau que containers: (6 espaces) : securityContext, volumes, serviceAccountName
      - name: web
        image: ghcr.io/nginx/nginx-unprivileged:1.28-alpine
        ports:              # au même niveau que image: (8 espaces) : env, envFrom, resources, probes, volumeMounts
        - containerPort: 8080
        envFrom:
        - configMapRef:
            name: web-config
        resources:
          requests:
            cpu: 50m        # m = millième de processeur
            memory: 64Mi
          limits:
            memory: 128Mi
        readinessProbe:
          httpGet:
            path: /
            port: 8080
---
apiVersion: v1
kind: Service
metadata:
  name: web
spec:
  selector:
    app: web                # les pods à servir : mêmes labels que le template
  ports:
  - port: 80                # le port du Service
    targetPort: 8080        # le port du conteneur
```

Pour connaître la place d'un champ : `kubectl explain deployment.spec.template.spec.containers`.

---

## Helm

| Mot | En une phrase |
|-----|---------------|
| **Chart** | un paquet : des modèles (`templates/`), des valeurs par défaut (`values.yaml`), une carte d'identité (`Chart.yaml`) |
| **Values** | les paramètres qui changent d'un environnement à l'autre |
| **Release** | une installation d'un chart, sous un nom, dans un namespace |
| **Révision** | une version d'une release : chaque `upgrade` ou `rollback` en crée une |

| Commande | Ce qu'elle fait |
|----------|-----------------|
| `helm lint <chart>` | vérifier le chart, sans rien installer |
| `helm template <release> <chart> -f values-preprod.yaml` | afficher le YAML produit, sans l'envoyer |
| `helm install <release> <chart> -n <ns> --create-namespace -f values-preprod.yaml` | installer |
| `helm upgrade <release> <chart> -n <ns> -f values-preprod.yaml --set db.motDePasse=…` | mettre à jour : nouvelle révision |
| `helm upgrade --install …` | installer ou mettre à jour, selon le cas |
| `helm list -n <ns>` | les releases installées |
| `helm history <release> -n <ns>` | les révisions |
| `helm rollback <release> <révision> -n <ns>` | revenir à une révision (en crée une nouvelle) |
| `helm uninstall <release> -n <ns>` | désinstaller (les PVC d'un StatefulSet restent) |
| `helm repo add <nom> <url>` puis `helm repo update` | ajouter un dépôt de charts |

Dans les modèles : `{{ .Values.api.replicas }}` lit une valeur, `{{ .Release.Name }}` le nom de la release, `{{ include "…" . }}` appelle une fonction de `_helpers.tpl`, `| quote` ajoute des guillemets.

---

## Les pièges

| Piège | Le symptôme | La solution |
|-------|-------------|-------------|
| **L'indentation YAML** | `error converting YAML to JSON`, ou `unknown field "…"` | compter les espaces : un champ va **au même niveau que** ses voisins |
| **Un champ au mauvais niveau** | `unknown field "spec.template.spec.containers[0].resources.securityContext"` | le chemin dans le message dit où le champ a été lu |
| **`selector` ≠ labels** | Service sans Endpoints | `describe service` et `get pods --show-labels` |
| **ConfigMap modifiée, rien ne change** | l'application garde l'ancienne valeur | `kubectl rollout restart deployment <nom>` |
| **Secret « secret »** | base64 décodé en une commande | protéger par les droits (RBAC), jamais dans Git |
| **`kubectl scale` ou `edit` à la main** | écrasé au prochain `apply` ou `helm upgrade` | modifier le fichier, puis l'appliquer |
| **NetworkPolicy « refus par défaut »** | `504 Gateway Time-out`, délai dépassé | une règle pour **chaque** flux : site → API, API → base |
| **Cache du navigateur** | la nouvelle version n'apparaît pas | fenêtre privée, ou F12 > Réseau > Désactiver le cache ; `curl` ne ment pas |
| **`helm uninstall` et les données** | les PVC d'un StatefulSet restent | les supprimer à la main si on veut vraiment tout effacer |
| **`reclaimPolicy: Delete`** | supprimer le PVC efface le disque | `Retain` pour les données importantes |
| **Le tag `latest`** | on ne sait pas quelle version tourne | toujours un tag précis |
