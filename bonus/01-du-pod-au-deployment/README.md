# Bonus 1 – Du pod au Deployment, du plus petit au plus grand

| Durée | Branche | Réponses |
|-------|---------|----------|
| 45 à 60 min, à votre rythme | `bonus` | sous chaque question, à déplier |

## Ce TP en bref

**Le problème :** pendant la formation, on a écrit des Deployments, et Kubernetes a créé tout seul des ReplicaSets et des pods. Mais pourquoi trois objets ? Ici, on les construit **un par un, du plus petit au plus grand**, et on voit à chaque fois le problème que l'objet suivant résout.

| Partie | Ce que vous faites | Durée |
|--------|--------------------|-------|
| Préparation | un namespace à vous, `bonus` | 5 min |
| A. Le pod seul | lancer un pod, le tester, le supprimer : il ne revient pas | 10 min |
| B. Le ReplicaSet | 3 copies gardées en vie, l'importance des labels, et sa limite : les mises à jour | 15 min |
| C. Le Deployment | la mise à jour progressive et le retour arrière | 15 min |
| D. Le fichier fait foi | ce qui arrive à une commande tapée à la main | 5 min |

**À la fin**, vous saurez expliquer pourquoi on écrit un Deployment, ce qu'il crée, et comment il change de version sans coupure.

**Si vous manquez de temps**, faites A, B et C, et lisez seulement les questions de D.

## Ce qu'il faut avoir en tête

- Une **image** est un modèle figé (un programme et tout ce qu'il lui faut). Un **conteneur** est une image qui tourne.
- Un **cluster** est un ensemble de machines, les **nœuds**. On ne parle jamais aux nœuds : on parle à l'**API Server**, avec `kubectl`.
- On décrit ce qu'on veut dans un **fichier YAML** (le manifest), et Kubernetes fait en sorte que la réalité y corresponde.
- Un **namespace** est un rangement : les objets de ce TP iront dans `bonus`, à l'écart du reste.
- Un **label** est une étiquette `clé: valeur` collée sur un objet, par exemple `app: web`. Elle sert à **retrouver** des objets.

## Les commandes de ce TP

| Commande | Ce qu'elle permet |
|----------|-------------------|
| `kubectl create namespace` | créer un namespace |
| `kubectl config set-context --current --namespace=…` | choisir le namespace utilisé par défaut, pour ne plus taper `-n` |
| `kubectl apply -f fichier.yaml` | créer ou mettre à jour les objets décrits dans un fichier |
| `kubectl get` | lister des objets (`-o wide` : plus de colonnes, `--show-labels` : les labels) |
| `kubectl describe` | le détail d'un objet, avec ses **événements** en bas |
| `kubectl logs` | ce que le conteneur a affiché |
| `kubectl exec … -- commande` | lancer une commande **dans** le conteneur |
| `kubectl delete` | supprimer |
| `kubectl label` | ajouter ou changer un label |
| `kubectl scale` | changer le nombre de copies |
| `kubectl rollout status / history / undo` | suivre une mise à jour, voir l'historique, revenir en arrière |

> **Où taper les commandes** : dans le terminal de **`client`** si vous avez encore le lab, sinon sur n'importe quel poste où `kubectl` fonctionne avec un cluster (Docker Desktop, minikube, kind…). Sur le lab, `k` est un raccourci de `kubectl` : les deux marchent.

## Préparation (5 min)

> **À savoir – le namespace par défaut** : sans `-n`, `kubectl` travaille dans le namespace `default`. `kubectl config set-context --current --namespace=bonus` change ce choix pour toutes les commandes suivantes : plus besoin d'écrire `-n bonus` partout. On reviendra à `default` à la fin du bonus 3.

**Pourquoi :** vous récupérez les fichiers du TP et vous créez un namespace à vous, pour ne rien mélanger avec Huiteo.

```bash
# Se placer dans le dépôt et récupérer la branche bonus
cd ~/huiteo
git fetch
git stash -u
git checkout bonus
# Aller dans le dossier de ce TP et voir les fichiers fournis
cd bonus/01-du-pod-au-deployment
ls
# Créer le namespace bonus et le choisir par défaut
kubectl create namespace bonus
kubectl config set-context --current --namespace=bonus
```

**Attendu :** `Switched to a new branch 'bonus'` ; six fichiers : `deployment-v2.yaml  deployment.yaml  pod.yaml  README.md  replicaset-v2.yaml  replicaset.yaml` ; `namespace/bonus created` ; `Context "…" modified.`

Si le namespace existe déjà (`AlreadyExists`), ce n'est pas grave : continuez.

**Ce que ça montre :** vous êtes dans un espace vide, à vous. Toutes les commandes suivantes y travaillent.

## A. Le pod seul (10 min)

> **À savoir – le pod** : un **pod** est la plus petite chose que Kubernetes lance. Il contient un conteneur (parfois plusieurs, qui partagent alors la même adresse IP). Il reçoit une **adresse IP** et tourne sur **un nœud**. Un pod tout seul n'a **personne pour le surveiller**.

> **À savoir – lire un manifest** : chaque manifest a quatre parties. `apiVersion` et `kind` disent quel type d'objet. `metadata` donne son nom et ses labels. `spec` décrit ce qu'on veut.

**Pourquoi :** vous lisez le manifest du pod avant de le lancer.

```bash
# Afficher le manifest du pod
cat pod.yaml
```

**Attendu :** `kind: Pod`, `name: web`, le label `app: web`, puis un conteneur `web` avec l'image `busybox`, une variable `VERSION` qui vaut `"1"`, et une petite commande qui écrit une page web puis lance le serveur `httpd` sur le port `8080`.

**Ce que ça montre :** ce pod sert une page qui affiche **son propre nom** et **sa version**. Ce sera pratique pour savoir quel pod répond, et dans quelle version.

**Pourquoi :** vous lancez le pod, vous regardez où il tourne, puis vous le testez de l'intérieur.

```bash
# Créer le pod à partir du fichier
kubectl apply -f pod.yaml
# Lister les pods, avec l'adresse IP et le nœud
kubectl get pods -o wide
# Lire ce que le conteneur a affiché au démarrage
kubectl logs web
# Demander la page au serveur, depuis l'intérieur du conteneur
kubectl exec web -- wget -qO- http://localhost:8080
```

**Attendu :** `pod/web created` ; une ligne `web   1/1   Running` avec une IP (sur le lab, `10.244.x.y`) et un nœud (`worker-1` ou `worker-2`) ; `Serveur web prêt sur le port 8080, version 1` ; `Bonjour depuis web, version 1`.

Si le statut est `ContainerCreating`, l'image est en cours de téléchargement : relancez `kubectl get pods -o wide` quelques secondes plus tard.

Le `--` sépare la commande `kubectl` de la commande à lancer dans le conteneur. `wget -qO- adresse` télécharge une page et l'affiche, comme `curl`.

**Ce que ça montre :** le pod tourne sur un nœud, avec sa propre adresse IP, et il sert bien sa page.

**Pourquoi :** vous supprimez le pod, comme le ferait une panne, et vous regardez si quelqu'un le relance.

```bash
# Supprimer le pod
kubectl delete pod web
# Lister les pods
kubectl get pods
```

**Attendu :** `pod "web" deleted` ; puis `No resources found in bonus namespace.`

**Ce que ça montre :** un pod seul **ne revient pas**. Si son nœud tombe en panne, l'application s'arrête et personne ne la relance. C'est le problème que résout l'objet suivant.

### Questions

**1. Pourquoi le pod n'est-il pas revenu ?**

<details><summary>Réponse</summary>

Parce qu'aucun **contrôleur** ne le surveille. Kubernetes ne relance un pod que si un objet est chargé de garder un certain nombre de copies en vie. Un pod créé seul n'en a pas.
</details>

**2. Le pod a une adresse IP. Peut-on s'en servir pour joindre l'application ?**

<details><summary>Réponse</summary>

Pas de façon fiable : un nouveau pod reçoit une **nouvelle IP**. Pour une adresse stable, il faut un **Service**, c'est le bonus 2.
</details>

## B. Le ReplicaSet (15 min)

> **À savoir – le ReplicaSet** : un **ReplicaSet** garde **N copies** d'un pod en vie. Il contient trois choses : `replicas` (combien de copies), `selector` (comment **reconnaître** ses pods : par leurs labels) et `template` (le **modèle** des pods à créer). En permanence, il **compte** les pods qui portent ses labels, et en crée ou en supprime pour revenir au bon nombre.

**Pourquoi :** vous comparez le ReplicaSet au pod de la partie A.

```bash
# Afficher le manifest du ReplicaSet
cat replicaset.yaml
```

**Attendu :** `kind: ReplicaSet`, `replicas: 3`, un `selector` avec `app: web`, et un `template` qui contient exactement le pod de `pod.yaml`, décalé de 4 espaces.

**Ce que ça montre :** le ReplicaSet **emballe** le pod. Le label `app: web` apparaît deux fois : dans `selector` (ce qu'il cherche) et dans `template` (ce qu'il colle sur les pods qu'il crée). Les deux doivent correspondre.

**Pourquoi :** vous lancez le ReplicaSet et vous supprimez un de ses pods pour voir sa réaction.

```bash
# Créer le ReplicaSet
kubectl apply -f replicaset.yaml
# Voir le ReplicaSet : combien de pods voulus, combien prêts
kubectl get replicaset
# Voir les 3 pods et leurs labels
kubectl get pods --show-labels
```

**Attendu :** `replicaset.apps/web created` ; une ligne `web   3   3   3` (DESIRED, CURRENT, READY) ; trois pods `web-xxxxx`, chacun avec `app=web`.

Les noms des pods sont le nom du ReplicaSet suivi de 5 caractères au hasard.

Supprimez maintenant **un** des pods. Remplacez `web-xxxxx` par un nom de votre liste :

```bash
# Supprimer un des pods (copiez un nom de la liste précédente)
kubectl delete pod web-xxxxx
# Lister les pods
kubectl get pods
```

**Attendu :** `pod "web-xxxxx" deleted` ; puis toujours **3 pods**, dont un tout récent (colonne `AGE` de quelques secondes).

**Ce que ça montre :** le ReplicaSet a vu qu'il en manquait un et l'a **remplacé**. C'est ce qui manquait au pod seul.

> **À savoir – `kubectl label --overwrite`** : `kubectl label pod <nom> app=isole --overwrite` remplace la valeur du label `app` sur ce pod. `--overwrite` est obligatoire quand le label existe déjà.

**Pourquoi :** vous vérifiez que le ReplicaSet reconnaît ses pods **uniquement par leurs labels**, en changeant le label d'un pod.

```bash
# Changer le label d'un des pods (copiez un nom de la liste)
kubectl label pod web-xxxxx app=isole --overwrite
# Lister les pods et leurs labels
kubectl get pods --show-labels
```

**Attendu :** `pod/web-xxxxx labeled` ; puis **4 pods** : trois avec `app=web` (dont un nouveau) et celui que vous avez modifié, avec `app=isole`.

**Ce que ça montre :** le ReplicaSet ne voyait plus que 2 pods `app=web`, alors il en a créé un troisième. Le pod `app=isole` tourne toujours, mais **plus personne ne le surveille**. Un ReplicaSet ne connaît pas ses pods par leur nom : il les **compte par label**. C'est la même mécanique pour les Services et les NetworkPolicies.

```bash
# Supprimer le pod isolé (son nom est dans la liste)
kubectl delete pod web-xxxxx
```

**Pourquoi :** vous changez le nombre de copies d'une commande.

```bash
# Passer à 5 copies
kubectl scale replicaset web --replicas=5
# Lister les pods
kubectl get pods
```

**Attendu :** `replicaset.apps/web scaled` ; **5 pods** `Running`.

**Ce que ça montre :** changer le nombre de copies, c'est changer un chiffre. Le ReplicaSet fait le reste.

### La limite du ReplicaSet : changer de version

**Pourquoi :** vous livrez une « version 2 » en changeant la variable `VERSION` dans le modèle du ReplicaSet, et vous regardez si les pods suivent.

```bash
# Voir la seule différence entre les deux fichiers
diff replicaset.yaml replicaset-v2.yaml
# Appliquer la version 2
kubectl apply -f replicaset-v2.yaml
# Demander la page à un des pods du ReplicaSet
kubectl exec replicaset/web -- wget -qO- http://localhost:8080
```

**Attendu :** `diff` affiche deux lignes : `<` pour l'ancien fichier (`value: "1"`) et `>` pour le nouveau (`value: "2"`). Puis `replicaset.apps/web configured`, et pourtant `Bonjour depuis web-xxxxx, version 1`.

Le fichier dit `replicas: 3` : en l'appliquant, le ReplicaSet est aussi repassé de 5 à 3 pods. On y revient en partie D.

`kubectl exec replicaset/web` choisit un des pods du ReplicaSet pour vous : pas besoin de copier un nom.

**Ce que ça montre :** le modèle a changé, mais **les pods existants sont restés en version 1**. Le ReplicaSet ne regarde que le **nombre** de pods, pas leur contenu : il en a 3, il est satisfait.

**Pourquoi :** vous supprimez un pod pour voir avec quel modèle le remplaçant est créé.

```bash
# Supprimer un des pods (copiez un nom de la liste de kubectl get pods)
kubectl get pods
kubectl delete pod web-xxxxx
# Lister les pods : repérez le plus récent (AGE le plus petit)
kubectl get pods
# Interroger le nouveau pod (copiez son nom)
kubectl exec web-yyyyy -- wget -qO- http://localhost:8080
```

**Attendu :** le nouveau pod répond `version 2`. Les 2 autres sont toujours en `version 1`.

**Ce que ça montre :** seuls les **nouveaux** pods prennent le nouveau modèle. Pour passer tout le monde en version 2, il faudrait supprimer les pods un par un, à la main, en surveillant que l'application reste disponible. C'est exactement ce que fait le Deployment, automatiquement.

**Pourquoi :** vous supprimez le ReplicaSet avant de passer au Deployment.

```bash
# Supprimer le ReplicaSet
kubectl delete -f replicaset.yaml
# Lister les pods
kubectl get pods
```

**Attendu :** `replicaset.apps "web" deleted` ; puis `No resources found` (ou quelques pods en `Terminating`, qui disparaissent en quelques secondes).

**Ce que ça montre :** les pods appartiennent à leur ReplicaSet. Quand il disparaît, ses pods disparaissent avec lui.

### Questions

**3. Un pod porte le label `app: web` mais a été créé à la main, avant le ReplicaSet. Que fait le ReplicaSet ?**

<details><summary>Réponse</summary>

Il le **compte** comme un des siens, puisqu'il porte le bon label. Avec `replicas: 3`, il n'en crée donc que 2. C'est pour ça qu'un label doit être choisi avec soin : deux applications avec le même label se mélangent.
</details>

**4. Pourquoi le ReplicaSet ne met-il pas à jour les pods qui tournent déjà ?**

<details><summary>Réponse</summary>

Son seul travail est de garder **le bon nombre** de pods. Il ne compare pas leur contenu au modèle. Gérer les versions, c'est le rôle du Deployment.
</details>

## C. Le Deployment (15 min)

> **À savoir – le Deployment** : un **Deployment** gère les **versions**. On lui donne le même contenu qu'un ReplicaSet. Lui crée un ReplicaSet pour la version en cours. Quand le modèle change, il crée **un nouveau ReplicaSet** pour la nouvelle version, augmente le nouveau et diminue l'ancien **petit à petit** : c'est la **mise à jour progressive** (rolling update). L'ancien ReplicaSet est gardé, à 0 pod, pour pouvoir revenir en arrière.

**Pourquoi :** vous vérifiez que le Deployment a le même contenu que le ReplicaSet, puis vous le lancez et vous regardez ce qu'il crée.

```bash
# Comparer le Deployment au ReplicaSet de la partie B
diff replicaset.yaml deployment.yaml
# Créer le Deployment
kubectl apply -f deployment.yaml
# Voir les trois niveaux en une commande
kubectl get deployment,replicaset,pods
```

**Attendu :** `diff` ne montre que les commentaires et la ligne `kind:` (`ReplicaSet` devient `Deployment`). Puis `deployment.apps/web created`, et trois blocs : le Deployment `web` (`3/3`), **un** ReplicaSet `web-6d8f9c7b5` (le nom change chez vous) et trois pods `web-6d8f9c7b5-xxxxx`.

**Ce que ça montre :** on écrit **un** objet, le Deployment, et on en obtient trois niveaux. Les noms le montrent : le pod porte le nom du ReplicaSet, qui porte le nom du Deployment.

**Pourquoi :** vous vérifiez qui contrôle qui.

```bash
# Le détail d'un pod (copiez un nom), regardez la ligne Controlled By
kubectl describe pod web-6d8f9c7b5-xxxxx
# Le détail du ReplicaSet (copiez son nom), même ligne
kubectl describe replicaset web-6d8f9c7b5
```

**Attendu :** pour le pod, `Controlled By:  ReplicaSet/web-6d8f9c7b5` ; pour le ReplicaSet, `Controlled By:  Deployment/web`.

**Ce que ça montre :** la chaîne est **Deployment → ReplicaSet → pods**. Chacun surveille le niveau en dessous.

### Livrer la version 2

**Pourquoi :** vous livrez la version 2, cette fois avec le Deployment, et vous suivez la mise à jour.

```bash
# Voir la seule différence avec la version 1
diff deployment.yaml deployment-v2.yaml
# Appliquer la version 2
kubectl apply -f deployment-v2.yaml
# Suivre la mise à jour jusqu'à la fin
kubectl rollout status deployment web
# Voir les ReplicaSets
kubectl get replicaset
# Demander la page à un des pods
kubectl exec deployment/web -- wget -qO- http://localhost:8080
```

**Attendu :** `value: "1"` devient `value: "2"` ; `deployment.apps/web configured` ; quelques lignes `Waiting for deployment "web" rollout to finish…`, puis `successfully rolled out` ; **deux** ReplicaSets : l'ancien à `0 0 0` et un nouveau à `3 3 3` ; enfin `version 2`.

**Ce que ça montre :** cette fois, **tous** les pods sont passés en version 2, sans rien supprimer à la main. Le Deployment a créé un nouveau ReplicaSet et vidé l'ancien progressivement : à tout moment, des pods répondaient.

### Revenir en arrière

**Pourquoi :** la version 2 « pose problème » : vous revenez à la précédente en une commande.

```bash
# Voir l'historique des versions du Deployment
kubectl rollout history deployment web
# Revenir à la version précédente
kubectl rollout undo deployment web
kubectl rollout status deployment web
# Voir les ReplicaSets
kubectl get replicaset
# Vérifier la version servie
kubectl exec deployment/web -- wget -qO- http://localhost:8080
```

**Attendu :** deux révisions, `1` et `2` (la colonne `CHANGE-CAUSE` vaut `<none>`, c'est normal) ; `deployment.apps/web rolled back` ; `successfully rolled out` ; l'**ancien** ReplicaSet est repassé à `3 3 3`, le nouveau à `0 0 0` ; `version 1`.

**Ce que ça montre :** le retour arrière est rapide, parce que l'ancien ReplicaSet était **gardé**, prêt à resservir.

### Questions

**5. Pourquoi l'ancien ReplicaSet reste-t-il à 0 pod au lieu d'être supprimé ?**

<details><summary>Réponse</summary>

Pour permettre le **retour arrière** : il contient le modèle de l'ancienne version. Le Deployment en garde 10 par défaut (champ `revisionHistoryLimit`).
</details>

**6. Je supprime un pod du Deployment. Qui le recrée : le Deployment ou le ReplicaSet ?**

<details><summary>Réponse</summary>

Le **ReplicaSet**. Le Deployment ne gère que les versions ; compter les pods reste le travail du ReplicaSet. Chacun son niveau.
</details>

**7. Et si je supprime le Deployment ?**

<details><summary>Réponse</summary>

Ses ReplicaSets et leurs pods sont supprimés avec lui, puisque chaque niveau appartient à celui du dessus.
</details>

## D. Le fichier fait foi (5 min)

**Pourquoi :** vous changez le nombre de pods avec une commande, puis vous réappliquez le fichier.

```bash
# Passer à 5 pods avec une commande
kubectl scale deployment web --replicas=5
kubectl get pods
# Réappliquer le fichier, qui dit replicas: 3
kubectl apply -f deployment.yaml
kubectl get pods
```

**Attendu :** 5 pods après `scale` ; `deployment.apps/web configured` après `apply` ; puis de nouveau **3 pods** (deux en `Terminating` pendant quelques secondes).

**Ce que ça montre :** la commande tapée à la main a été **écrasée** par le fichier. Pour un changement durable, on modifie le fichier (rangé dans Git) et on l'applique. Les commandes comme `scale` servent à dépanner, pas à décrire l'état voulu.

### Question

**8. Un collègue fait `kubectl scale` en production pour tenir un pic de trafic. Une heure plus tard, la CI réapplique les fichiers. Que se passe-t-il ?**

<details><summary>Réponse</summary>

Le nombre de pods revient à celui du fichier, au milieu du pic. Il fallait modifier le fichier, ou mettre en place un autoscaler (HorizontalPodAutoscaler) qui ajuste le nombre de pods tout seul.
</details>

## Nettoyage

```bash
# Supprimer le Deployment, et donc ses ReplicaSets et ses pods
kubectl delete -f deployment.yaml
```

**Attendu :** `deployment.apps "web" deleted`.

Gardez le namespace `bonus` : le bonus 2 l'utilise.

## Ce qu'il faut retenir

| Objet | Son travail | Le problème qu'il laisse |
|-------|-------------|--------------------------|
| **Pod** | faire tourner un conteneur, avec une IP, sur un nœud | s'il meurt, personne ne le relance |
| **ReplicaSet** | garder N pods en vie, reconnus **par leurs labels** | il ne sait pas changer de version |
| **Deployment** | changer de version **progressivement**, et revenir en arrière | — |

En pratique, **on écrit seulement le Deployment**. Il crée le ReplicaSet, qui crée les pods.
