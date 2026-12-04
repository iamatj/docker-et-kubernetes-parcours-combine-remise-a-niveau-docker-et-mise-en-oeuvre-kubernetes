# Bonus 2 – Joindre et configurer : labels, Services, ConfigMap, Secret

| Durée | Branche | Réponses |
|-------|---------|----------|
| 50 à 60 min, à votre rythme | `bonus` | sous chaque question, à déplier |

## Ce TP en bref

**Le problème :** au bonus 1, les pods tournent, mais pour les joindre on devait entrer dedans. Leur adresse IP change à chaque remplacement, et leur configuration (version, message) est écrite en dur dans le Deployment. Ici, on leur donne **une adresse stable**, on les rend **joignables de l'extérieur**, et on sort leur **configuration** du Deployment.

| Partie | Ce que vous faites | Durée |
|--------|--------------------|-------|
| Préparation | relancer le Deployment du bonus 1 et un pod de test | 5 min |
| A. Les IP changent | constater le problème | 5 min |
| B. Le Service | une adresse stable et un nom DNS, répartis entre les pods | 10 min |
| C. Un Service cassé | le diagnostiquer par les labels | 10 min |
| D. Joindre depuis l'extérieur | port-forward et NodePort | 10 min |
| E. La ConfigMap | sortir la configuration, et la faire prendre en compte | 10 min |
| F. Le Secret | un mot de passe, et ce que « secret » veut dire | 10 min |

**À la fin**, vous saurez exposer une application, trouver pourquoi un Service ne répond pas, et changer la configuration d'une application sans reconstruire son image.

**Si vous manquez de temps**, faites A, B, C et E, et lisez seulement les questions de D et F.

## Ce qu'il faut avoir en tête

- Un **Deployment** crée un ReplicaSet, qui garde N **pods** en vie (bonus 1).
- Chaque pod a sa propre **adresse IP**, mais un pod remplacé en reçoit une **nouvelle**.
- Un **label** (`app: web`) sert à **retrouver** des objets. Un ReplicaSet compte ses pods par label ; un Service va faire pareil.
- Les variables d'environnement (`VERSION`, `MESSAGE`…) sont lues par le programme **au démarrage** du conteneur.

## Les commandes de ce TP

| Commande | Ce qu'elle permet |
|----------|-------------------|
| `kubectl get pods -o wide` | voir l'IP et le nœud de chaque pod |
| `kubectl get pods --show-labels` | voir les labels de chaque pod |
| `kubectl get service` | lister les Services (type, IP, ports) |
| `kubectl describe service` | le détail d'un Service, dont la ligne **Endpoints** : les pods derrière lui |
| `kubectl exec client -- wget -qO- http://web` | tester le Service depuis un pod du cluster |
| `kubectl exec client -- nslookup web` | demander au DNS du cluster l'adresse d'un nom |
| `kubectl port-forward service/web 8080:80` | ouvrir un tunnel de votre poste vers le Service, le temps du test |
| `kubectl create secret generic` | créer un Secret depuis la ligne de commande |
| `kubectl rollout restart deployment` | redémarrer tous les pods d'un Deployment, progressivement |
| `kubectl exec … -- printenv NOM` | afficher une variable d'environnement dans un conteneur |

> **Où taper les commandes** : dans le terminal de **`client`** si vous avez encore le lab, sinon sur n'importe quel poste où `kubectl` fonctionne avec un cluster.

## Préparation (5 min)

**Pourquoi :** vous vous placez dans le dossier du TP, vous vérifiez que vous travaillez bien dans le namespace `bonus`, et vous lancez le Deployment du bonus 1 ainsi qu'un pod `client` qui servira à tester.

```bash
# Aller dans le dossier de ce TP
cd ~/huiteo/bonus/02-services-et-configuration
ls
# Créer le namespace bonus et le choisir par défaut (sans effet s'ils sont déjà en place)
kubectl create namespace bonus
kubectl config set-context --current --namespace=bonus
# Lancer le Deployment web et le pod client
kubectl apply -f deployment.yaml
kubectl apply -f client.yaml
kubectl get pods
```

**Attendu :** la liste des fichiers ; `AlreadyExists` pour le namespace si vous venez du bonus 1, ce n'est pas grave ; `deployment.apps/web created` ; `pod/client created` ; trois pods `web-…` et un pod `client`, tous `Running`.

**Ce que ça montre :** le décor est en place : trois pods web à joindre, et un pod `client` à l'intérieur du cluster, d'où l'on va faire les tests.

## A. Les IP changent (5 min)

**Pourquoi :** vous notez les adresses IP des pods, vous remplacez un pod, et vous comparez.

```bash
# Voir les pods avec leur IP
kubectl get pods -o wide
# Supprimer un des pods web (copiez un nom de la liste)
kubectl delete pod web-xxxxx-xxxxx
# Revoir les IP
kubectl get pods -o wide
```

**Attendu :** le pod remplaçant a un **nouveau nom** et une **nouvelle IP**.

**Ce que ça montre :** on ne peut pas écrire l'IP d'un pod dans la configuration d'une autre application : elle change à chaque remplacement. Il faut une adresse qui, elle, ne change pas.

## B. Le Service (10 min)

> **À savoir – le Service** : un **Service** est une **adresse stable** devant un groupe de pods. Il a une IP fixe et un **nom DNS** (son nom, ici `web`). Il trouve ses pods **par label**, avec son `selector`, et répartit les requêtes entre eux. La liste des pods qu'il a trouvés s'appelle ses **Endpoints**, et elle se met à jour toute seule. Par défaut, il est de type **ClusterIP** : joignable seulement depuis l'intérieur du cluster.

> **À savoir – `port` et `targetPort`** : `port` est le port sur lequel le Service écoute (ici 80) ; `targetPort` est le port du conteneur vers lequel il renvoie (ici 8080, celui de `httpd`).

**Pourquoi :** vous lisez le Service, vous le créez, et vous regardez quels pods il a trouvés.

```bash
# Afficher le Service
cat service.yaml
# Créer le Service
kubectl apply -f service.yaml
# Voir son type et son IP
kubectl get service web
# Voir les pods qu'il a trouvés : ligne Endpoints
kubectl describe service web
# Comparer avec les IP des pods
kubectl get pods -o wide
```

**Attendu :** un `selector` `app: web`, `port: 80` et `targetPort: 8080` ; `service/web created` ; `web   ClusterIP   10.96.x.y   <none>   80/TCP` ; dans `describe`, `Endpoints:` avec **trois** adresses en `:8080`, les mêmes IP que les trois pods web.

**Ce que ça montre :** le Service a trouvé tout seul les trois pods qui portent `app: web`. Le pod `client` n'a pas ce label : il n'est pas dans la liste.

**Pourquoi :** vous joignez le Service **par son nom**, depuis le pod `client`, plusieurs fois.

```bash
# Demander la page au Service web, depuis le pod client
kubectl exec client -- wget -qO- http://web
```

Relancez cette commande 4 ou 5 fois (flèche du haut, puis Entrée).

**Attendu :** `Bonjour depuis web-…, version 1`, avec un **nom de pod qui change** d'une fois à l'autre.

**Ce que ça montre :** un seul nom, `web`, et les requêtes sont **réparties** entre les pods. Le client n'a besoin de connaître ni les pods, ni leur nombre, ni leurs IP.

> **À savoir – le DNS du cluster** : chaque Service a un nom complet : `<service>.<namespace>.svc.cluster.local`. Depuis le même namespace, le nom court (`web`) suffit ; depuis un autre namespace, on écrit `web.bonus`.

**Pourquoi :** vous demandez au DNS du cluster à quelle adresse correspond le nom `web`.

```bash
# Demander au DNS l'adresse du nom web
kubectl exec client -- nslookup web
```

**Attendu :** une ligne `Name: web.bonus.svc.cluster.local` suivie de `Address: 10.96.x.y`, la même IP que dans `kubectl get service web`. Des lignes `NXDOMAIN` peuvent apparaître avant : ce sont des essais avec d'autres suffixes, c'est normal.

**Ce que ça montre :** le nom `web` désigne l'IP **du Service**, pas celle d'un pod. Elle ne change pas, même si tous les pods sont remplacés.

**Pourquoi :** vous remplacez un pod et vous vérifiez que le Service suit.

```bash
# Supprimer un pod web (copiez un nom)
kubectl delete pod web-xxxxx-xxxxx
# Revoir les Endpoints du Service
kubectl describe service web
# Le Service répond toujours
kubectl exec client -- wget -qO- http://web
```

**Attendu :** toujours trois Endpoints, dont une **nouvelle** IP ; la page répond.

**Ce que ça montre :** la liste des Endpoints se met à jour toute seule. Le client n'a rien remarqué.

### Questions

**1. Le pod `client` est dans le namespace `bonus`. Comment un pod d'un autre namespace joindrait-il ce Service ?**

<details><summary>Réponse</summary>

Avec le nom `web.bonus`, ou le nom complet `web.bonus.svc.cluster.local`. Le nom court `web` ne marche que dans le même namespace.
</details>

**2. Si on passe le Deployment à 10 pods, faut-il modifier le Service ?**

<details><summary>Réponse</summary>

Non. Les nouveaux pods portent `app: web`, le Service les ajoute tout seul à ses Endpoints.
</details>

## C. Un Service cassé (10 min)

**Pourquoi :** vous créez un second Service qui contient une erreur, et vous constatez le symptôme.

```bash
# Créer le Service web-casse
kubectl apply -f service-casse.yaml
# Essayer de le joindre
kubectl exec client -- wget -qO- http://web-casse
```

**Attendu :** `service/web-casse created` ; puis une erreur : `wget: can't connect to remote host (10.96.x.y): Connection refused` (ou, selon le cluster, un délai dépassé) et `command terminated with exit code 1`.

Le nom DNS fonctionne (`wget` a trouvé l'IP `10.96.x.y`), mais derrière, personne ne répond.

**Pourquoi :** vous suivez la méthode de diagnostic d'un Service : d'abord ses Endpoints, puis les labels.

```bash
# 1. Le Service a-t-il trouvé des pods ?
kubectl describe service web-casse
# 2. Quels labels portent les pods ?
kubectl get pods --show-labels
```

**Attendu :** `Endpoints:` est **vide** (`<none>` ou rien) ; la ligne `Selector:` dit `app=wbe`, alors que les pods portent `app=web`.

**Ce que ça montre :** un Service sans Endpoints, c'est presque toujours un `selector` qui ne correspond aux labels d'aucun pod prêt. Une seule lettre suffit.

**Pourquoi :** vous corrigez le fichier, vous le réappliquez et vous vérifiez.

Ouvrez le fichier avec `nano service-casse.yaml`, remplacez `app: wbe` par `app: web`, puis enregistrez (Ctrl+O, Entrée) et quittez (Ctrl+X).

```bash
# Réappliquer le Service corrigé
kubectl apply -f service-casse.yaml
# Vérifier les Endpoints, puis la page
kubectl describe service web-casse
kubectl exec client -- wget -qO- http://web-casse
```

**Attendu :** `service/web-casse configured` ; trois Endpoints ; la page répond.

```bash
# Supprimer ce Service, il ne sert plus
kubectl delete -f service-casse.yaml
```

### Question

**3. Un Service a des Endpoints, mais la connexion est refusée quand même. Que vérifier ?**

<details><summary>Réponse</summary>

Le **`targetPort`** : il doit être le port sur lequel le conteneur écoute vraiment (ici 8080). Les Endpoints affichent ce port : `10.244.x.y:80` au lieu de `:8080` trahit l'erreur.
</details>

## D. Joindre depuis l'extérieur (10 min)

> **À savoir – deux façons de sortir du cluster** : `kubectl port-forward` ouvre un **tunnel temporaire** de votre poste vers un Service ou un pod, à travers l'API Server, le temps que la commande tourne. C'est pour **tester**, jamais pour les utilisateurs. Un Service de type **NodePort** ouvre un port (entre 30000 et 32767) **sur chaque nœud** du cluster, en permanence.

**Pourquoi :** vous ouvrez un tunnel vers le Service, et vous le testez depuis votre poste.

Ouvrez un **deuxième terminal**. Dans le premier, lancez :

```bash
# Ouvrir un tunnel : le port 8080 de votre poste mène au port 80 du Service web
kubectl port-forward service/web 8080:80
```

Dans le second terminal :

```bash
# Demander la page à travers le tunnel
curl http://localhost:8080
```

**Attendu :** le premier terminal affiche `Forwarding from 127.0.0.1:8080 -> 8080` et reste bloqué, c'est normal ; le second affiche `Bonjour depuis web-…, version 1`.

Revenez au premier terminal et arrêtez le tunnel avec **Ctrl+C**.

**Ce que ça montre :** le tunnel marche sur n'importe quel cluster, mais seulement tant que la commande tourne, et seulement depuis votre poste. Un port-forward choisit **un seul pod** au départ : relancer `curl` donne toujours le même nom.

**Pourquoi :** vous ouvrez un port permanent sur les nœuds, avec un Service NodePort.

```bash
# Afficher et créer le Service NodePort
cat service-nodeport.yaml
kubectl apply -f service-nodeport.yaml
kubectl get service web-nodeport
# Sur le lab : joindre le site par chacun des deux workers
curl http://10.10.0.11:30100
curl http://10.10.0.12:30100
```

**Attendu :** `type: NodePort` et `nodePort: 30100` ; `service/web-nodeport created` ; `web-nodeport   NodePort   10.96.x.y   <none>   80:30100/TCP` ; la page répond sur **les deux** nœuds.

Hors du lab, remplacez l'adresse par celle d'un de vos nœuds (`kubectl get nodes -o wide`, colonne `INTERNAL-IP`). Avec Docker Desktop, c'est `localhost`.

**Ce que ça montre :** le port 30100 est ouvert sur **tous** les nœuds, même ceux qui n'ont pas de pod web : le nœud fait suivre vers un pod, où qu'il soit.

```bash
# Supprimer le Service NodePort
kubectl delete -f service-nodeport.yaml
```

### Question

**4. Quelle différence entre ClusterIP, NodePort et LoadBalancer ?**

<details><summary>Réponse</summary>

- **ClusterIP** (par défaut) : joignable seulement depuis le cluster. Pour une API ou une base.
- **NodePort** : en plus, un port ouvert sur chaque nœud. Pratique, mais les ports sont imposés (30000–32767).
- **LoadBalancer** : en plus, une **adresse externe** fournie par le cloud ou par MetalLB (sur le lab, `10.10.0.201`). C'est ce qu'on donne aux utilisateurs, souvent derrière un Ingress.

Les trois s'emboîtent : un LoadBalancer crée un NodePort, qui crée un ClusterIP.
</details>

## E. La ConfigMap (10 min)

> **À savoir – la ConfigMap** : une **ConfigMap** range de la configuration (des paires `clé: valeur`) **hors de l'image** et hors du Deployment. Avec `envFrom` + `configMapRef`, toutes ses clés deviennent des variables d'environnement du conteneur. On change ainsi la configuration **sans reconstruire l'image**.

**Pourquoi :** vous lisez la ConfigMap et la nouvelle version du Deployment, qui va la lire.

```bash
# Afficher la ConfigMap
cat configmap.yaml
# Ce qui change dans le Deployment
diff deployment.yaml deployment-config.yaml
```

**Attendu :** deux clés, `VERSION: "3"` et `MESSAGE: "Bonjour depuis la ConfigMap"` ; dans le `diff`, le bloc `env:` (VERSION écrit en dur) est remplacé par `envFrom:` → `configMapRef:` → `name: web-config`, et la page affiche maintenant `$MESSAGE`.

**Ce que ça montre :** le Deployment ne contient plus aucune valeur : il dit seulement **où** les trouver.

**Pourquoi :** vous créez la ConfigMap **avant** le Deployment qui la lit, puis vous vérifiez.

```bash
# Créer la ConfigMap, puis appliquer le Deployment qui la lit
kubectl apply -f configmap.yaml
kubectl apply -f deployment-config.yaml
kubectl rollout status deployment web
# Demander la page
kubectl exec client -- wget -qO- http://web
```

**Attendu :** `configmap/web-config created` ; `deployment.apps/web configured` ; `successfully rolled out` ; `Bonjour depuis la ConfigMap (pod web-…, version 3)`.

**Ce que ça montre :** la version et le message viennent maintenant de la ConfigMap.

**Pourquoi :** vous changez le message dans la ConfigMap, et vous regardez si l'application suit.

```bash
# La seule différence : le message
diff configmap.yaml configmap-v2.yaml
# Appliquer la nouvelle ConfigMap
kubectl apply -f configmap-v2.yaml
# Demander la page
kubectl exec client -- wget -qO- http://web
```

**Attendu :** `configmap/web-config configured` ; mais la page affiche **toujours** `Bonjour depuis la ConfigMap`.

**Ce que ça montre :** la ConfigMap a changé, mais les conteneurs ont lu leurs variables **à leur démarrage**. Ils ne les relisent pas.

**Pourquoi :** vous redémarrez les pods pour qu'ils relisent la configuration.

```bash
# Redémarrer progressivement tous les pods du Deployment
kubectl rollout restart deployment web
kubectl rollout status deployment web
# Demander la page
kubectl exec client -- wget -qO- http://web
```

**Attendu :** `deployment.apps/web restarted` ; `successfully rolled out` ; `Nouveau message de la ConfigMap (…)`.

**Ce que ça montre :** pour des variables d'environnement, changer la ConfigMap **ne suffit pas** : il faut redémarrer les pods. `rollout restart` le fait progressivement, sans coupure.

### Questions

**5. J'ai appliqué le Deployment avant de créer la ConfigMap. Que se passe-t-il ?**

<details><summary>Réponse</summary>

Les nouveaux pods restent en `CreateContainerConfigError` : `kubectl describe pod` indique `configmap "web-config" not found`. Dès que la ConfigMap est créée, ils démarrent.
</details>

**6. Pourquoi mettre la configuration dans une ConfigMap plutôt que dans l'image ?**

<details><summary>Réponse</summary>

Pour utiliser **la même image** partout (test, préproduction, production) et ne changer que la configuration de chaque environnement. On ne reconstruit pas l'image pour changer un message ou une adresse.
</details>

## F. Le Secret (10 min)

> **À savoir – le Secret** : un **Secret** fonctionne comme une ConfigMap, mais il est fait pour les données sensibles (mots de passe, clés). Les valeurs sont stockées en **base64**. Le base64 n'est **pas** un chiffrement : c'est un simple encodage, que tout le monde peut décoder. La protection vient des **droits** : on limite qui a le droit de lire les Secrets (RBAC).

**Pourquoi :** vous créez un Secret **par une commande**, pour qu'aucun mot de passe ne soit écrit dans un fichier rangé dans Git.

```bash
# Créer un Secret avec une clé MOT_DE_PASSE
kubectl create secret generic web-secret --from-literal=MOT_DE_PASSE=Neige-2026
# Afficher le Secret tel qu'il est stocké
kubectl get secret web-secret -o yaml
```

**Attendu :** `secret/web-secret created` ; dans le YAML, sous `data:`, `MOT_DE_PASSE: TmVpZ2UtMjAyNg==`.

> **À savoir – le `|` (pipe)** : `commande1 | commande2` envoie ce qu'affiche la première commande à la seconde. Ici, `echo` affiche le texte encodé, et `base64 --decode` le décode.

**Pourquoi :** vous vérifiez qu'un Secret se lit sans aucune clé.

```bash
# Décoder la valeur du Secret
echo TmVpZ2UtMjAyNg== | base64 --decode
```

**Attendu :** `Neige-2026`.

**Ce que ça montre :** quiconque peut lire le Secret peut lire le mot de passe. Ce qui protège un Secret, c'est **qui a le droit de le lire**.

**Pourquoi :** vous donnez le Secret à l'application, et vous vérifiez que la variable est bien dans le conteneur.

```bash
# Ce qui change dans le Deployment : le Secret s'ajoute à la ConfigMap
diff deployment-config.yaml deployment-secret.yaml
# Appliquer
kubectl apply -f deployment-secret.yaml
kubectl rollout status deployment web
# Afficher la variable dans un des conteneurs
kubectl exec deployment/web -- printenv MOT_DE_PASSE
```

**Attendu :** le `diff` ajoute `- secretRef:` → `name: web-secret` sous `envFrom:` ; `successfully rolled out` ; `Neige-2026`.

**Ce que ça montre :** dans le conteneur, la valeur est **en clair**, prête à être utilisée par l'application. Le Secret évite seulement d'écrire le mot de passe dans l'image ou dans Git.

### Questions

**7. Peut-on ranger un Secret en YAML dans Git, puisqu'il est encodé ?**

<details><summary>Réponse</summary>

**Non** : le base64 se décode en une commande. On crée le Secret par une commande (comme ici), ou avec un outil qui chiffre ou va chercher la valeur ailleurs : Sealed Secrets, External Secrets, Vault.
</details>

**8. Qui peut lire ce Secret dans le cluster ?**

<details><summary>Réponse</summary>

Toute personne ou ServiceAccount qui a le droit `get` sur les `secrets` du namespace, **et aussi** toute personne qui peut créer un pod dans ce namespace, puisqu'elle peut y monter le Secret et l'afficher. C'est pour ça qu'on donne ces droits avec parcimonie.
</details>

## Nettoyage

```bash
# Supprimer tous les objets décrits par les fichiers du dossier
kubectl delete -f . --ignore-not-found
# Supprimer le Secret, créé par une commande
kubectl delete secret web-secret
```

**Attendu :** des lignes `deleted` ; `secret "web-secret" deleted`.

`-f .` prend **tous** les fichiers YAML du dossier courant ; `--ignore-not-found` évite une erreur pour ceux déjà supprimés.

Gardez le namespace `bonus` : le bonus 3 l'utilise.

## Ce qu'il faut retenir

| Objet | Son travail | À ne pas oublier |
|-------|-------------|------------------|
| **Service** | une adresse et un nom stables devant des pods, trouvés **par label** | pas d'Endpoints = le `selector` ne correspond à aucun pod prêt |
| **port-forward** | un tunnel de votre poste, pour tester | ce n'est pas un Service |
| **NodePort** | un port ouvert sur chaque nœud | ports 30000–32767 |
| **ConfigMap** | la configuration hors de l'image | les variables sont lues au démarrage : `rollout restart` |
| **Secret** | les données sensibles | base64 n'est pas un chiffrement ; la protection, ce sont les droits |
