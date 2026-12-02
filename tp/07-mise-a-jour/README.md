# TP 07 – Mettre à jour sans couper

| Durée | Branche | Correction |
|-------|---------|------------|
| 80 min (13h40 – 15h00) | `tp-07-mise-a-jour` | `solutions/07-mise-a-jour/` (`README.md` et `k8s/`) |

## L'incident

> Samedi, 8h02. Karim livre l'API 1.1 avant le rush du week-end. Pendant une minute, une partie des clients voit « API injoignable ». Pire : à 8h20, quelqu'un livre une version `1.2`… qui n'a jamais été publiée. Sophie doit revenir en arrière, vite, sans savoir quelle version tournait juste avant.

> **Où taper les commandes** : toutes les commandes se tapent dans le terminal de **`client`**. Quand une commande doit agir sur un autre nœud, elle commence par `ssh formation@<nœud>` : la commande entre apostrophes s'exécute là-bas, le résultat s'affiche ici, et vous restez sur `client`.

## Objectifs

- Observer une mise à jour progressive (rolling update) et mesurer les erreurs qu'elle provoque.
- Régler la stratégie : `maxSurge`, `maxUnavailable`, `minReadySeconds`.
- Tenir un historique lisible et revenir en arrière (`rollout undo`).
- Exposer le site à l'extérieur du cluster avec un Service LoadBalancer.

## Point de départ

> **À savoir – rappels pour repartir (TP 05 et 06)** : `kubectl apply -f k8s/` envoie au cluster tous les fichiers du dossier ; Kubernetes compare et ne modifie que ce qui diffère (d'où `unchanged` ou `configured`). `-n huiteo` vise le namespace de Huiteo. `kubectl rollout status deployment api` suit la mise à jour en cours du Deployment et rend la main quand tous ses pods sont à jour et prêts. Dans `get deployment`, la colonne `READY` se lit « pods prêts / pods demandés ».

**Pourquoi :** vous repartez d'un état propre et identique pour tous : la correction du TP 06, appliquée dans le cluster.

```bash
# Se placer dans le dépôt Huiteo
cd ~/huiteo
# Récupérer les branches à jour depuis le dépôt distant
git fetch
# Mettre de côté vos modifications du TP précédent (fichiers non suivis compris)
git stash -u
# Passer sur la branche de ce TP
git checkout tp-07-mise-a-jour
# Appliquer l'état de départ (correction du TP 06) dans le cluster
kubectl apply -f k8s/
# Attendre que les 3 pods de l'API soient prêts
kubectl -n huiteo rollout status deployment api
# Vérifier les trois Deployments
kubectl -n huiteo get deployment
```

**Attendu :** `kubectl apply` affiche `unchanged` ou `configured` pour chaque objet, `rollout status` se termine par `deployment "api" successfully rolled out`, et `get deployment` montre `api 3/3`, `front 2/2`, `postgres 1/1`.

`k8s/` contient la correction du TP 06 : 3 API, 2 sites, la base. Le site répond sur <http://10.10.0.11:30080>.

## Étapes

### 1. Une sonde qui écoute pendant qu'on agit (5 min)

Un seul terminal : la sonde tourne **en arrière-plan** et écrit dans un fichier ; on le lira après chaque mise à jour.

Les deux fonctions du bloc ci-dessous sont vos outils de mesure pour tout le TP :

- `sonde` vide le fichier `/tmp/sonde.log`, puis lance en arrière-plan (le `&` final) une boucle sans fin : toutes les 0,2 s, `curl` appelle l'API à travers le site (`/api/info` sur le NodePort 30080) et écrit seulement le code HTTP de la réponse (`-w "%{http_code}\n"`), en abandonnant au bout de 2 s (`-m 2`).
- `bilan` arrête la boucle (`kill %1` : le job n° 1 en arrière-plan), attend une demi-seconde, puis compte combien de fois chaque code apparaît (`sort | uniq -c`).

Attention : ces fonctions n'existent que dans le terminal où vous les avez collées. Si vous ouvrez un nouveau terminal, recollez le bloc. Cette « sonde » est un simple client qui mesure de l'extérieur ; elle n'a rien à voir avec les sondes Kubernetes du TP 08.

> **À savoir – fonction bash, arrière-plan et jobs** : une fonction bash est un raccourci : on la définit une fois (`nom() { … }`), puis taper `nom` exécute tout le bloc. Le `&` final lance la boucle **en arrière-plan** : le terminal rend la main tout de suite et affiche `[1] <numéro>` (le numéro de job entre crochets, puis le numéro de processus). `jobs` liste ces tâches de fond du terminal et `kill %1` arrête le job n° 1. Dans le bloc : `: > fichier` vide le fichier, `>>` ajoute à la fin, `sort | uniq -c` trie les lignes puis compte les lignes identiques.

> **À savoir – les codes HTTP** : chaque réponse web porte un code à trois chiffres. `200` = la requête a réussi ; `502` (Bad Gateway) = le site nginx a répondu, mais n'a pas réussi à joindre l'API derrière lui. `000` n'est pas un vrai code : c'est ce que `curl` écrit quand il n'a reçu aucune réponse (ici, au bout de 2 s, à cause de `-m 2`).

**Pourquoi :** pour savoir si une mise à jour coupe le service, il faut un client qui interroge Huiteo en continu pendant qu'elle se déroule, et compter ses échecs.

```bash
# Définir « sonde » : une boucle de curl en arrière-plan qui note chaque code HTTP dans /tmp/sonde.log
sonde() {
  : > /tmp/sonde.log
  while true; do curl -s -m 2 -o /dev/null -w "%{http_code}\n" http://10.10.0.11:30080/api/info; sleep 0.2; done >> /tmp/sonde.log &
}
# Définir « bilan » : arrêter la boucle et compter les codes reçus
bilan() { kill %1 2>/dev/null; sleep 0.5; echo "Réponses :"; sort /tmp/sonde.log | uniq -c; }
# Tester les deux outils : 5 secondes de mesure sans rien changer
sonde; sleep 5; bilan
```

**Attendu :** une ligne `[1] <numéro>` (la boucle est lancée), puis `Réponses :` suivi d'une seule ligne du type `     24 200` (le nombre varie). Uniquement des `200`. `000` voudrait dire « pas de réponse en 2 secondes », `502` « le site n'a pas pu joindre l'API ».

### 2. Une mise à jour avec la stratégie par défaut (12 min)

> **À savoir – rolling update et stratégie** : un Deployment se met à jour quand on change son **gabarit de pod** (`spec.template`, par exemple l'image). Sa **stratégie** (`spec.strategy`) dit comment : `RollingUpdate` (le choix par défaut) remplace les pods petit à petit, `Recreate` les arrête tous avant de lancer les nouveaux. Deux réglages encadrent le RollingUpdate : `maxSurge` = combien de pods **en plus** du nombre demandé sont tolérés pendant la mise à jour, `maxUnavailable` = combien de pods **en moins** ; ils s'écrivent en nombre de pods ou en pourcentage des replicas.

> **À savoir – `-o jsonpath` (rappel du TP 05)** : au lieu d'un tableau, `-o jsonpath='{…}'` n'affiche qu'un champ de l'objet, désigné par son chemin : `{.spec.strategy}` = le champ `strategy` sous `spec`. `{"\n"}` ajoute seulement un retour à la ligne.

> **À savoir – `kubectl set image`** : `kubectl set image deployment/api api=<image>` change, directement dans le cluster, l'image du conteneur nommé `api` (à gauche du `=`) dans le Deployment `api`. C'est une commande **impérative** : le fichier `k8s/20-api.yaml` n'est pas modifié. Une image se désigne par `registre/nom:tag` : ici le registre de GitHub `ghcr.io`, l'image `iamatj/huiteo-api` et la version (tag) `1.1`. Pendant la mise à jour, `rollout status` affiche des lignes `Waiting…` qui disent combien de nouveaux pods sont déjà en place.

**Pourquoi :** voir ce que fait Kubernetes quand on ne lui dit rien sur la façon de mettre à jour, et mesurer les erreurs que vivraient les clients de Huiteo.

```bash
# Afficher la stratégie de mise à jour actuelle du Deployment api
kubectl -n huiteo get deployment api -o jsonpath='{.spec.strategy}{"\n"}'
# Lancer la mesure avant de toucher à quoi que ce soit
sonde
# Demander l'image 1.1 pour le conteneur « api » : cela déclenche la mise à jour
kubectl -n huiteo set image deployment/api api=ghcr.io/iamatj/huiteo-api:1.1
# Suivre la mise à jour jusqu'à la fin
kubectl -n huiteo rollout status deployment api
# Laisser passer quelques requêtes de plus, puis arrêter la mesure et compter
sleep 3; bilan
```

**Attendu :**

- la première commande affiche `{"rollingUpdate":{"maxSurge":"25%","maxUnavailable":"25%"},"type":"RollingUpdate"}`. C'est voulu : `k8s/20-api.yaml` ne définit aucune stratégie, donc Kubernetes applique **sa stratégie par défaut** (mise à jour progressive, 25 % / 25 %) et l'écrit dans l'objet ;
- `set image` affiche `deployment.apps/api image updated` ;
- `rollout status` affiche plusieurs lignes `Waiting for deployment "api" rollout to finish: …`, puis `deployment "api" successfully rolled out` ;
- `bilan` montre surtout des `200`, et en général quelques `502` (parfois des `000`). Le nombre d'erreurs varie d'une fois à l'autre et d'un poste à l'autre.

Une fois la mise à jour terminée, regardez les ReplicaSets :

> **À savoir – ReplicaSet et `-l` (rappels des TP 05 et 06)** : un ReplicaSet est l'objet qui maintient un nombre donné de pods identiques ; le Deployment en crée un par version du gabarit, nommé `api-<suffixe>` (le suffixe est une empreinte du gabarit). `-l app=api` ne garde que les objets dont l'étiquette `app` vaut `api`. Colonnes : `DESIRED` = pods demandés, `CURRENT` = pods existants, `READY` = pods prêts.

**Pourquoi :** un Deployment ne gère pas les pods directement : il passe par un ReplicaSet par version. La mise à jour consiste à faire monter le nouveau et descendre l'ancien.

```bash
# Lister les ReplicaSets de l'API (étiquette app=api)
kubectl -n huiteo get replicaset -l app=api
```

**Attendu :** deux lignes `api-<suffixe>` (le suffixe varie) : l'une avec `DESIRED 0 CURRENT 0 READY 0`, l'autre avec `3 3 3`.

Deux ReplicaSets : l'ancien (version 1.0) descendu à 0, le nouveau (1.1) monté à 3.

**Question 1** – Combien d'erreurs la sonde a-t-elle vues ? Avec `maxSurge: 25%` et `maxUnavailable: 25%` sur 3 replicas, combien de pods au maximum et au minimum pendant la mise à jour ? Pourquoi y a-t-il des erreurs alors qu'il reste toujours des pods ?

### 3. L'historique et le retour arrière (8 min)

> **À savoir – révisions, `rollout history` et `rollout undo`** : chaque nouvelle version du gabarit d'un Deployment est une **révision**, numérotée ; Kubernetes garde les anciens ReplicaSets (à 0 pod), ce qui permet d'y revenir. `rollout history` liste les révisions ; sa colonne `CHANGE-CAUSE` affiche la description de chacune si quelqu'un l'a écrite, sinon `<none>`. `--revision=2` affiche le gabarit complet de la révision 2, et `| grep Image` ne garde que les lignes qui contiennent « Image ». `rollout undo` remet le gabarit de la révision précédente, par une nouvelle mise à jour progressive.

> **À savoir – `jq -r` (rappel)** : `jq` lit du JSON ; `jq -r .version` en extrait le champ `version` et l'affiche brut, sans guillemets.

**Pourquoi :** c'est la situation de Sophie à 8h20 : retrouver ce qui tournait avant, et y revenir en une commande.

```bash
# Afficher la liste des révisions du Deployment api
kubectl -n huiteo rollout history deployment api
# Ouvrir la révision 2 et n'en garder que la ligne de l'image
kubectl -n huiteo rollout history deployment api --revision=2 | grep Image
# Relancer la mesure avant le retour arrière
sonde
# Revenir à la révision précédente (l'image 1.0)
kubectl -n huiteo rollout undo deployment api
# Suivre le retour arrière jusqu'à la fin
kubectl -n huiteo rollout status deployment api
# Arrêter la mesure et compter
sleep 3; bilan
# Demander sa version à l'API, à travers le site
curl -s http://10.10.0.11:30080/api/info | jq -r .version
```

**Attendu :** l'historique montre les révisions `1` et `2`, avec `<none>` dans la colonne `CHANGE-CAUSE` ; la ligne d'image de la révision 2 est `Image: ghcr.io/iamatj/huiteo-api:1.1` ; `rollout undo` affiche `deployment.apps/api rolled back` ; le `bilan` ressemble à celui de l'étape 2 ; le dernier `curl` affiche `1.0`. La colonne `CHANGE-CAUSE` de l'historique est vide : impossible de savoir ce que contenait chaque révision sans l'ouvrir.

### 4. Une stratégie sans indisponibilité, écrite dans le fichier (15 min)

Ouvrez `k8s/20-api.yaml` et modifiez le Deployment :

1. dans `metadata`, sous `namespace: huiteo`, ajoutez :

   > **À savoir – annotation** : une annotation est une paire clé : valeur rangée dans `metadata.annotations` d'un objet, pour le **décrire** (texte libre) ; contrairement à une étiquette, elle ne sert pas à sélectionner des objets. Le Deployment recopie son annotation `kubernetes.io/change-cause` sur le ReplicaSet de chaque nouvelle révision, et c'est elle que `rollout history` affiche dans `CHANGE-CAUSE`.

   **Pourquoi :** cette annotation remplit la colonne `CHANGE-CAUSE` de l'historique : chaque révision dira ce qu'elle contient.

   ```yaml
     annotations:
       kubernetes.io/change-cause: "API 1.1 : rolling update sans indisponibilité"
   ```

2. dans `spec`, sous `replicas: 3`, ajoutez :

   > **À savoir – `minReadySeconds`** : un nouveau pod prêt n'est compté comme **disponible** (colonne `AVAILABLE` de `get deployment`) qu'après être resté prêt pendant `minReadySeconds` secondes (0 par défaut). Avec `maxUnavailable: 0`, Kubernetes attend donc ce délai avant d'arrêter un ancien pod et de passer au suivant. Ici, `maxSurge` et `maxUnavailable` sont donnés en nombre de pods, plus en pourcentage.

   **Pourquoi :** on remplace la stratégie par défaut par une stratégie qui n'arrête jamais un ancien pod avant qu'un nouveau soit disponible.

   ```yaml
     strategy:
       type: RollingUpdate
       rollingUpdate:
         maxSurge: 1          # au plus 1 pod en plus des 3 pendant la mise à jour
         maxUnavailable: 0    # jamais moins de 3 pods disponibles
     minReadySeconds: 5       # un nouveau pod doit tenir 5 s avant de compter comme disponible
   ```

3. remplacez l'image par `ghcr.io/iamatj/huiteo-api:1.1`.

> **À savoir – `kubectl diff` et `grep -E`** : `kubectl diff -f fichier` compare le fichier à l'objet qui tourne dans le cluster et affiche ce que l'`apply` changerait, sans rien appliquer : une ligne qui commence par `-` est une valeur actuelle qui disparaîtrait, une ligne qui commence par `+` une valeur qui serait ajoutée. `grep -E '^[+-] '` filtre avec une expression régulière : les lignes qui **commencent** (`^`) par `+` ou `-` suivi d'un espace, ce qui écarte les en-têtes `+++` et `---` du diff.

**Pourquoi :** cette fois, la mise à jour passe par le fichier, qui reste la référence dans Git ; on relit d'abord ce qui va changer, puis on mesure.

```bash
# Montrer uniquement les lignes que l'apply va ajouter ou retirer dans le cluster
kubectl diff -f k8s/20-api.yaml | grep -E '^[+-] ' 
# Relancer la mesure
sonde
# Appliquer le fichier modifié : nouvelle stratégie, annotation et image 1.1
kubectl apply -f k8s/20-api.yaml
# Suivre la mise à jour, pod par pod
kubectl -n huiteo rollout status deployment api
# Arrêter la mesure et compter
sleep 3; bilan
# Vérifier que la nouvelle révision porte maintenant une description
kubectl -n huiteo rollout history deployment api
```

**Attendu :** le `diff` montre des lignes `+` pour l'annotation, `strategy`, `maxSurge`, `maxUnavailable`, `minReadySeconds`, et l'image `1.0` remplacée par `1.1` (`-` puis `+`) ; `apply` affiche `deployment.apps/api configured` ; le `bilan` montre moins d'erreurs qu'à l'étape 2, en général pas zéro ; l'historique affiche une révision avec `<none>` et la dernière avec `API 1.1 : rolling update sans indisponibilité` (les numéros de révision ont avancé : un retour arrière renumérote les révisions).

Pendant le `rollout status`, la mise à jour avance pod par pod, avec une pause de 5 s après chaque nouveau pod.

**Question 2** – Le nombre d'erreurs a-t-il baissé ? Est-il nul ? Que manque-t-il à Kubernetes pour savoir qu'un nouveau pod est vraiment prêt à recevoir du trafic ? (Réponse complète au TP 08.)

Ajoutez la même `strategy`, le même `minReadySeconds`, et l'annotation `kubernetes.io/change-cause: "site 1.0 : stratégie de mise à jour sans indisponibilité"` à `k8s/30-front.yaml` (gardez l'image `1.0`), puis `kubectl apply -f k8s/30-front.yaml`.

### 5. La version qui n'existe pas (15 min)

> **À savoir – `--timeout`** : `rollout status` attend normalement la fin de la mise à jour, aussi longtemps qu'il le faut ; `--timeout=60s` lui fait abandonner l'attente au bout de 60 s, avec le message `error: timed out waiting for the condition`. Abandonner l'attente n'annule rien : la mise à jour continue, ou reste bloquée, dans le cluster.

**Pourquoi :** rejouer l'erreur de 8h20 (livrer une image qui n'a jamais été publiée) et vérifier que la nouvelle stratégie protège le site.

```bash
# Relancer la mesure
sonde
# Demander une image 1.2 qui n'existe pas dans le registre
kubectl -n huiteo set image deployment/api api=ghcr.io/iamatj/huiteo-api:1.2
# Suivre la mise à jour, en abandonnant au bout de 60 secondes
kubectl -n huiteo rollout status deployment api --timeout=60s
```

**Attendu :** `deployment.apps/api image updated`, puis la ligne `Waiting for deployment "api" rollout to finish: 1 out of 3 new replicas have been updated...` qui ne bouge plus.

Après 60 s : `error: timed out waiting for the condition`. Diagnostiquez :

> **À savoir – `ErrImagePull`, `ImagePullBackOff` et `Events`** : avant de lancer un conteneur, le kubelet du nœud télécharge son image depuis le registre. Si le téléchargement échoue (ici le tag `1.2` n'existe pas : `not found`), le pod affiche `ErrImagePull`, puis `ImagePullBackOff` : le kubelet réessaie en espaçant de plus en plus les tentatives (c'est le « back-off »). `describe pod` (TP 05) affiche en bas la section `Events`, le journal de ce qui est arrivé au pod ; `sort -u` trie les lignes et supprime les doublons.

**Pourquoi :** la mise à jour est bloquée ; il faut voir quels pods tournent et lire la raison donnée par Kubernetes.

```bash
# Lister les pods de l'API et leur état
kubectl -n huiteo get pods -l app=api
# Lire le détail des pods et ne garder que l'image et les messages d'erreur, sans doublons
kubectl -n huiteo describe pod -l app=api | grep -E 'Image:|Failed|Back-off' | sort -u
# Arrêter la mesure et compter
sleep 3; bilan
```

**Attendu :** quatre pods : trois `1/1 Running` (les anciens, en 1.1) et un `0/1 ErrImagePull` ou `ImagePullBackOff` ; dans le `describe`, les deux images (`…:1.1` et `…:1.2`) et des messages `Failed to pull image "ghcr.io/iamatj/huiteo-api:1.2": … not found` et `Back-off pulling image …` ; le `bilan` ne montre que des `200`.

Un nouveau pod est en `ErrImagePull` puis `ImagePullBackOff` : `ghcr.io/iamatj/huiteo-api:1.2: not found`. Les trois anciens pods tournent toujours.

**Question 3** – Le site a-t-il été coupé ? Grâce à quel réglage ? Qu'aurait fait la stratégie par défaut ?

Revenez à la dernière version qui marchait :

**Pourquoi :** Kubernetes bloque la mise à jour mais ne revient pas en arrière tout seul : c'est à vous de le demander.

```bash
# Revenir à la révision précédente (la 1.1)
kubectl -n huiteo rollout undo deployment api
# Attendre que le retour arrière soit terminé
kubectl -n huiteo rollout status deployment api
# Relire l'historique après le retour arrière
kubectl -n huiteo rollout history deployment api
# Vérifier la version servie
curl -s http://10.10.0.11:30080/api/info | jq -r .version
```

**Attendu :** `deployment.apps/api rolled back`, puis `deployment "api" successfully rolled out` (rapide : les pods 1.1 tournent déjà, seul le pod en échec est supprimé) ; l'historique a une nouvelle révision en dernière ligne ; le `curl` affiche `1.1`. **Question 4** – Après `undo`, `kubectl apply -f k8s/` changerait-il quelque chose ? Pourquoi est-il préférable de corriger le fichier puis de l'appliquer, plutôt que de taper `set image` ?

### 6. Un LoadBalancer (15 min)

Créez `k8s/31-front-lb.yaml` :

> **À savoir – Service LoadBalancer et MetalLB** : un Service `type: LoadBalancer` demande une **adresse externe** devant le cluster. Kubernetes ne la fabrique pas lui-même : sur un cloud, c'est le répartiteur de charge du fournisseur ; sur notre lab, c'est **MetalLB**, déjà installé. MetalLB pioche une adresse dans son pool (`10.10.0.200` à `10.10.0.220`) et répond aux requêtes ARP pour elle sur le réseau du lab, pour que les paquets envoyés à cette adresse arrivent sur un nœud. L'annotation `metallb.io/loadBalancerIPs` réclame une adresse précise du pool. `port` = le port exposé par le Service, `targetPort` = le port où écoute le conteneur.

**Pourquoi :** le NodePort oblige les clients à viser l'adresse d'un nœud et un port exotique ; un Service LoadBalancer donne au site de Huiteo une adresse stable, sur le port 80.

```yaml
apiVersion: v1
kind: Service
metadata:
  name: front-lb
  namespace: huiteo
  annotations:
    metallb.io/loadBalancerIPs: 10.10.0.201   # adresse demandée à MetalLB, dans son pool
spec:
  type: LoadBalancer      # demande une adresse externe
  selector:
    app: front            # mêmes pods que le Service front
  ports:
    - port: 80            # port exposé sur 10.10.0.201
      targetPort: 8080    # port d'écoute du conteneur nginx
```

> **À savoir – les colonnes de `get service`** : `TYPE` = ClusterIP, NodePort ou LoadBalancer ; `CLUSTER-IP` = l'adresse virtuelle interne du Service ; `EXTERNAL-IP` = l'adresse externe (`<none>` si le type n'en a pas, `<pending>` tant qu'elle n'est pas attribuée) ; `PORT(S)` `80:3xxxx/TCP` = port 80 du Service et port de nœud `3xxxx` choisi automatiquement : un LoadBalancer reçoit aussi un NodePort et une ClusterIP.

**Pourquoi :** créer le Service, vérifier l'adresse obtenue, puis passer par elle pour joindre l'API.

```bash
# Créer le Service LoadBalancer
kubectl apply -f k8s/31-front-lb.yaml
# Lister les Services du namespace et leurs adresses
kubectl -n huiteo get service
# Appeler l'API à travers la nouvelle adresse, sur le port 80
curl -s http://10.10.0.201/api/info
```

**Attendu :** `service/front-lb created` ; dans la liste, `front-lb` de type `LoadBalancer` avec `EXTERNAL-IP 10.10.0.201` et `PORT(S) 80:3xxxx/TCP` (le second port varie) ; le `curl` renvoie un JSON du type `{"hote":"api-…","message":"Bienvenue sur Huiteo","version":"1.1"}`. `front-lb` a l'`EXTERNAL-IP` `10.10.0.201`, et le site répond sur le port 80 de cette adresse. Ouvrez <http://10.10.0.201> dans Firefox.

**Question 5** – Qui a donné cette adresse ? Que verrait-on sur un cluster kubeadm sans MetalLB, et sur un cluster managé (AKS, EKS, GKE) ?

**Question 6** – Comparez ClusterIP, NodePort et LoadBalancer : qui peut joindre chacun, et lequel s'appuie sur lequel ?

## Fin du TP

> **À savoir – plusieurs types d'objets d'un coup** : `kubectl get deployment,service` liste les deux types en une commande (types séparés par une virgule, sans espace). `jobs`, vu à l'étape 1, liste les tâches encore en arrière-plan dans ce terminal.

**Pourquoi :** ne laisser aucune boucle de `curl` tourner en arrière-plan, et vérifier l'état que le TP 08 reprendra.

```bash
# Lister les jobs en arrière-plan : aucune sonde ne doit tourner ; sinon : kill %1
jobs
# Vérifier les Deployments et les Services en place
kubectl -n huiteo get deployment,service
```

**Attendu :** `jobs` n'affiche rien ; `api 3/3`, `front 2/2`, `postgres 1/1`, et les Services `api`, `front`, `front-lb` (avec `10.10.0.201`) et `postgres`.

Gardez tout en place : le TP 08 part de cet état.

## Questions de fin

7. Comment mettre une mise à jour en pause à mi-chemin pour vérifier quelques pods avant de continuer ?
8. Une base de données en Deployment peut-elle être mise à jour avec `maxSurge: 1` ? Quel risque ?

## Bonus

> **À savoir – `rollout pause` et `rollout resume`** : `rollout pause` suspend la mise à jour progressive d'un Deployment ; les modifications du gabarit faites ensuite sont enregistrées mais pas déployées. `rollout resume` relance la mise à jour avec tout ce qui a été accumulé.

- `kubectl -n huiteo rollout pause deployment api`, `set image … 1.0`, observer, puis `rollout resume`.
- `kubectl -n huiteo get replicaset -l app=api` : combien d'anciens ReplicaSets sont conservés, et quel champ du Deployment règle ce nombre ?
