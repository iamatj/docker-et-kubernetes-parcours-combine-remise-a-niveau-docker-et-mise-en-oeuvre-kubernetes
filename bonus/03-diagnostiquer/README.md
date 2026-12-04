# Bonus 3 – Diagnostiquer : six pannes à réparer

| Durée | Branche | Réponses |
|-------|---------|----------|
| 45 à 60 min, à votre rythme | `bonus` | sous chaque panne, à déplier |

## Ce TP en bref

**Le problème :** en production, la question n'est pas « est-ce que ça va casser ? », mais « quand ça casse, est-ce que je sais trouver pourquoi ? ». Ici, chaque fichier contient **une panne** préparée exprès, parmi les plus fréquentes. Vous la lancez, vous observez le symptôme, vous appliquez la **méthode de diagnostic**, et vous réparez.

| Partie | La panne | Durée |
|--------|----------|-------|
| Préparation | la méthode en 4 commandes | 5 min |
| Panne 1 | le pod ne démarre pas | 7 min |
| Panne 2 | le pod redémarre en boucle | 8 min |
| Panne 3 | le pod n'est jamais lancé | 7 min |
| Panne 4 | le pod tourne, mais le Service ne répond pas | 8 min |
| Panne 5 | le pod est prêt, mais le Service ne répond pas | 7 min |
| Panne 6 | le défi, sans indice | 8 min |

**À la fin**, devant un pod en erreur, vous saurez **quelle commande lancer** selon le statut affiché, et où lire la cause.

**Si vous manquez de temps**, faites les pannes 1, 2 et 5 : ce sont les plus courantes.

## Ce qu'il faut avoir en tête

- Un pod passe par plusieurs **statuts** : `Pending` (en attente d'un nœud), `ContainerCreating` (l'image se télécharge), `Running` (le conteneur tourne).
- `Running` ne veut pas dire « prêt » : la colonne **READY** (`1/1`) dit si le pod peut recevoir du trafic.
- Un **Service** envoie le trafic aux pods qui portent ses labels **et** qui sont prêts : ce sont ses **Endpoints** (bonus 2).
- La plupart des champs d'un pod **ne peuvent pas être modifiés** une fois créé (commande, variables, ressources, sondes). Pour les corriger, on supprime le pod et on le recrée. C'est une des raisons d'utiliser des Deployments, qui le font tout seuls.

## Les commandes de ce TP

| Commande | Ce qu'elle permet |
|----------|-------------------|
| `kubectl get pods` | voir le **statut** : c'est lui qui dit où chercher |
| `kubectl describe pod <nom>` | le détail du pod, et surtout ses **Events**, en bas : ce que Kubernetes a essayé et ce qui a échoué |
| `kubectl events --for pod/<nom>` | seulement les événements de ce pod |
| `kubectl logs <nom>` | ce que l'application a affiché |
| `kubectl logs <nom> --previous` | ce qu'a affiché le conteneur **précédent**, celui qui vient de s'arrêter |
| `kubectl describe service <nom>` | les **Endpoints** du Service : les pods derrière lui |
| `kubectl get pods --show-labels` | les labels des pods, à comparer au `selector` du Service |
| `kubectl delete -f` puis `kubectl apply -f` | recréer un pod après correction de son fichier |

> **Où taper les commandes** : dans le terminal de **`client`** si vous avez encore le lab, sinon sur n'importe quel poste où `kubectl` fonctionne avec un cluster.

## Préparation (5 min)

> **À savoir – la méthode** : on commence **toujours** par `kubectl get pods`. Le statut affiché dit où regarder ensuite :
>
> | Ce que montre `kubectl get pods` | Où chercher la cause |
> |----------------------------------|----------------------|
> | `ErrImagePull`, `ImagePullBackOff` | `kubectl describe pod` : l'image n'a pas pu être téléchargée |
> | `CrashLoopBackOff`, `Error` | `kubectl logs --previous` : l'application s'est arrêtée, elle dit pourquoi |
> | `Pending` | `kubectl describe pod` : aucun nœud ne peut l'accueillir |
> | `CreateContainerConfigError` | `kubectl describe pod` : une ConfigMap ou un Secret manque |
> | `Running` mais `0/1` dans READY | `kubectl describe pod` : la sonde de disponibilité échoue |
> | `Running` et `1/1`, mais le Service ne répond pas | `kubectl describe service` : les Endpoints, puis les labels et les ports |

**Pourquoi :** vous vous placez dans le dossier du TP et dans le namespace `bonus`, et vous lancez le pod `client` qui servira à tester les Services.

```bash
# Aller dans le dossier de ce TP
cd ~/huiteo/bonus/03-diagnostiquer
ls
# Créer le namespace bonus et le choisir par défaut (sans effet s'ils sont déjà en place)
kubectl create namespace bonus
kubectl config set-context --current --namespace=bonus
# Lancer le pod client
kubectl apply -f client.yaml
```

**Attendu :** `client.yaml`, `panne-1.yaml` à `panne-6.yaml` et `README.md` ; `AlreadyExists` pour le namespace si vous venez du bonus 2 ; `pod/client created`.

**Ne lisez pas les fichiers des pannes avant de les lancer** : le but est de trouver la cause **avec les commandes**, comme en production, où personne ne vous dit ce qui ne va pas.

## Panne 1 – le pod ne démarre pas (7 min)

```bash
# Lancer la panne, puis regarder le statut
kubectl apply -f panne-1.yaml
kubectl get pods
```

**Le symptôme :** au bout de quelques secondes, `panne-1   0/1   ErrImagePull`, puis `ImagePullBackOff`.

**Pourquoi :** le statut parle d'image : la cause est dans les événements du pod.

```bash
# Lire le détail du pod : regardez la section Events, tout en bas
kubectl describe pod panne-1
```

**Attendu :** dans `Events`, une ligne `Failed to pull image "mirror.gcr.io/library/busybox:1.99": … not found`, puis `Back-off pulling image`.

`BackOff` veut dire que Kubernetes réessaie, en attendant un peu plus longtemps à chaque échec.

**Quelle est la cause ?**

<details><summary>Réponse</summary>

Le **tag** de l'image n'existe pas : il n'y a pas de busybox `1.99`. Le nœud ne peut pas télécharger l'image. Les autres causes fréquentes du même symptôme : une faute dans le nom de l'image, un registre privé sans identifiants, ou un nœud sans accès à Internet.
</details>

**Réparer :** ouvrez `nano panne-1.yaml`, remplacez `busybox:1.99` par `busybox:1.37`, enregistrez (Ctrl+O, Entrée) et quittez (Ctrl+X).

```bash
# Réappliquer : l'image est un des rares champs modifiables d'un pod
kubectl apply -f panne-1.yaml
kubectl get pods
```

**Attendu :** `pod/panne-1 configured` ; puis `panne-1   1/1   Running`.

**Ce que ça montre :** `ImagePullBackOff` = un problème **d'image** : son nom, son tag, ou l'accès au registre. La cause exacte est dans les **Events** de `describe`.

## Panne 2 – le pod redémarre en boucle (8 min)

```bash
kubectl apply -f panne-2.yaml
kubectl get pods
```

Relancez `kubectl get pods` 3 ou 4 fois, à quelques secondes d'intervalle.

**Le symptôme :** `panne-2   0/1   Error`, puis `CrashLoopBackOff` ; la colonne `RESTARTS` augmente.

**Pourquoi :** le conteneur démarre, puis s'arrête : l'image est bonne, c'est **l'application** qui s'arrête. Elle a sûrement écrit pourquoi dans ses logs.

```bash
# Ce qu'a affiché le dernier conteneur arrêté
kubectl logs panne-2 --previous
# Le détail : regardez Last State et Exit Code
kubectl describe pod panne-2
```

**Attendu :** les logs affichent `Démarrage de l'application` puis `ERREUR : la variable DB_HOST est vide, impossible de joindre la base de données` ; dans `describe`, `Last State: Terminated`, `Reason: Error`, `Exit Code: 1`.

Si `--previous` répond qu'il n'y a pas de conteneur précédent, le pod n'a pas encore redémarré : lancez `kubectl logs panne-2` sans l'option.

**Quelle est la cause ?**

<details><summary>Réponse</summary>

L'application a besoin d'une variable d'environnement `DB_HOST`, qui n'est pas fournie. Elle s'arrête avec le code `1` (erreur), Kubernetes la relance, elle s'arrête encore… C'est le `CrashLoopBackOff`. En vrai, c'est souvent une ConfigMap oubliée, un mot de passe faux, ou une base pas encore prête.
</details>

**Réparer :** ouvrez `nano panne-2.yaml` et ajoutez ce bloc **au même niveau que `image:` (4 espaces)**, juste en dessous de la ligne `image:` :

```yaml
    env:
    - name: DB_HOST
      value: postgres
```

Les variables d'un pod ne sont pas modifiables : on le supprime et on le recrée.

```bash
# Recréer le pod avec le fichier corrigé
kubectl delete -f panne-2.yaml
kubectl apply -f panne-2.yaml
kubectl get pods
kubectl logs panne-2
```

**Attendu :** `pod "panne-2" deleted`, `pod/panne-2 created` ; puis `panne-2   1/1   Running` ; dans les logs, `Connexion à la base postgres : OK`.

Si `apply` répond `error converting YAML to JSON`, l'indentation du bloc n'est pas bonne : `env:` doit commencer exactement sous le `i` de `image:`.

**Ce que ça montre :** `CrashLoopBackOff` = l'application **s'arrête toute seule**. La réponse est presque toujours dans `kubectl logs --previous`.

## Panne 3 – le pod n'est jamais lancé (7 min)

```bash
kubectl apply -f panne-3.yaml
kubectl get pods
```

**Le symptôme :** `panne-3   0/1   Pending`, et ça ne bouge pas, même après une minute.

**Pourquoi :** `Pending` veut dire que le pod n'a été placé sur **aucun nœud**. C'est le **scheduler**, le composant qui choisit le nœud, qui explique pourquoi dans les événements.

```bash
# Lire les événements du pod
kubectl events --for pod/panne-3
```

**Attendu :** une ligne `FailedScheduling` : `0/3 nodes are available: 1 node(s) had untolerated taint {node-role.kubernetes.io/control-plane: }, 2 Insufficient cpu.` (les chiffres dépendent de votre cluster).

`kubectl describe pod panne-3` affiche la même chose, dans sa section `Events`.

**Quelle est la cause ?**

<details><summary>Réponse</summary>

Le pod **réserve** (`requests`) `cpu: "64"`, soit **64 processeurs entiers**. Aucun nœud n'en a autant. Il fallait écrire `64m` : `m` veut dire millième de processeur, donc 64m = 0,064 processeur. Le control plane, lui, est exclu par sa **taint** : il refuse les applications.
</details>

**Réparer :** ouvrez `nano panne-3.yaml`, remplacez `cpu: "64"` par `cpu: 64m`, enregistrez et quittez.

```bash
# Les ressources d'un pod ne sont pas modifiables : on le recrée
kubectl delete -f panne-3.yaml
kubectl apply -f panne-3.yaml
kubectl get pods
```

**Attendu :** `panne-3   1/1   Running`.

**Ce que ça montre :** `Pending` = aucun nœud ne convient. Le scheduler dit pourquoi dans les événements : pas assez de CPU ou de mémoire, une taint, un volume introuvable…

## Panne 4 – le pod tourne, mais le Service ne répond pas (8 min)

```bash
kubectl apply -f panne-4.yaml
kubectl get pods
# Tester le Service depuis le pod client
kubectl exec client -- wget -qO- http://panne-4
```

**Le symptôme :** `panne-4   0/1   Running` : le pod tourne, mais n'est **pas prêt**. Le `wget` échoue (`Connection refused` ou délai dépassé).

**Pourquoi :** le conteneur tourne, mais Kubernetes estime qu'il ne peut pas recevoir de trafic. C'est le rôle de la **sonde de disponibilité** (`readinessProbe`) : tant qu'elle échoue, le pod est retiré des Endpoints du Service.

```bash
# Les Endpoints du Service
kubectl describe service panne-4
# Le détail du pod : regardez Readiness et les Events
kubectl describe pod panne-4
```

**Attendu :** `Endpoints:` vide pour le Service ; pour le pod, une ligne `Readiness: http-get http://:8081/` et, dans `Events`, `Readiness probe failed: … dial tcp 10.244.x.y:8081: connect: connection refused`.

**Quelle est la cause ?**

<details><summary>Réponse</summary>

La sonde interroge le port **8081**, alors que le serveur écoute sur le **8080** (`containerPort: 8080`). La sonde échoue toujours, le pod n'est jamais prêt, et le Service n'a aucun pod vers qui envoyer le trafic. L'application, elle, marchait très bien.
</details>

**Réparer :** dans `nano panne-4.yaml`, sous `readinessProbe:`, remplacez `port: 8081` par `port: 8080`, enregistrez et quittez.

```bash
# Les sondes d'un pod ne sont pas modifiables : on le recrée
kubectl delete -f panne-4.yaml
kubectl apply -f panne-4.yaml
kubectl get pods
kubectl exec client -- wget -qO- http://panne-4
```

**Attendu :** `panne-4   1/1   Running` après quelques secondes ; `Bonjour depuis panne-4`.

**Ce que ça montre :** `Running` mais `0/1` = la **sonde de disponibilité** échoue. Le Service n'envoie le trafic qu'aux pods **prêts**.

## Panne 5 – le pod est prêt, mais le Service ne répond pas (7 min)

```bash
kubectl apply -f panne-5.yaml
kubectl get pods
kubectl exec client -- wget -qO- http://panne-5
```

**Le symptôme :** `panne-5   1/1   Running` : tout a l'air bien. Mais le `wget` échoue.

**Pourquoi :** le pod est prêt, donc le problème est **entre le Service et le pod** : on regarde les Endpoints, puis on compare le `selector` aux labels.

```bash
# Le Service a-t-il trouvé le pod ?
kubectl describe service panne-5
# Quels labels porte le pod ?
kubectl get pods --show-labels
```

**Attendu :** `Endpoints:` vide ; `Selector: app=panne5` pour le Service ; `app=panne-5` pour le pod.

**Quelle est la cause ?**

<details><summary>Réponse</summary>

Il manque un tiret dans le `selector` du Service : `panne5` au lieu de `panne-5`. Le Service cherche des pods qui n'existent pas. C'est la panne de Service la plus fréquente.
</details>

**Réparer :** dans `nano panne-5.yaml`, dans le Service, remplacez `app: panne5` par `app: panne-5`, enregistrez et quittez.

```bash
# Le selector d'un Service est modifiable : un apply suffit
kubectl apply -f panne-5.yaml
kubectl describe service panne-5
kubectl exec client -- wget -qO- http://panne-5
```

**Attendu :** `service/panne-5 configured` (le pod, lui, est `unchanged`) ; une adresse dans `Endpoints` ; `Bonjour depuis panne-5`.

**Ce que ça montre :** pod prêt + Service sans Endpoints = le `selector` ne correspond pas aux labels.

## Panne 6 – le défi (8 min)

Cette fois, pas d'indice : appliquez la méthode.

```bash
kubectl apply -f panne-6.yaml
kubectl get pods
kubectl exec client -- wget -qO- http://panne-6
```

Le symptôme : les pods sont `1/1 Running`, mais le Service ne répond pas. Trouvez la cause, corrigez le fichier, réappliquez, et vérifiez que `wget` affiche `Bonjour depuis panne-6-…`.

<details><summary>Indice</summary>

Cette fois, le Service **a** des Endpoints. Regardez bien le port qu'ils affichent.
</details>

<details><summary>Réponse</summary>

`kubectl describe service panne-6` montre des Endpoints en `10.244.x.y:80`. Or le serveur écoute sur le port **8080**. Le `targetPort` du Service vaut `80` au lieu de `8080` : le Service envoie le trafic au bon pod, mais **sur le mauvais port**, où personne n'écoute.

Correction : dans le Service, `targetPort: 8080`, puis `kubectl apply -f panne-6.yaml` (`service/panne-6 configured`).
</details>

## Questions pour finir

**1. Un pod est en `CrashLoopBackOff`. `kubectl logs` est vide. Où chercher ?**

<details><summary>Réponse</summary>

`kubectl logs --previous`, pour le conteneur qui vient de s'arrêter ; puis `kubectl describe pod` : l'`Exit Code` et la `Reason` de `Last State`. `Reason: OOMKilled` (code 137) veut dire que le conteneur a dépassé sa **limite de mémoire** et a été tué : il faut augmenter `limits.memory` ou corriger une fuite mémoire.
</details>

**2. Un pod est en `CreateContainerConfigError`. Que s'est-il passé ?**

<details><summary>Réponse</summary>

Il utilise une **ConfigMap ou un Secret qui n'existe pas** (ou une clé absente). `kubectl describe pod` le dit dans les Events, par exemple `configmap "web-config" not found`. On crée l'objet manquant, et le pod démarre tout seul.
</details>

**3. Pourquoi a-t-on dû supprimer et recréer les pods des pannes 2, 3 et 4, mais pas celui de la panne 1 ?**

<details><summary>Réponse</summary>

Presque tout dans un pod est **figé** à sa création : commande, variables, ressources, sondes. L'image fait partie des rares exceptions. Avec un **Deployment**, on modifie le modèle et il remplace les pods tout seul, progressivement : c'est une raison de plus de ne jamais créer de pods seuls en production.
</details>

**4. Dans quel ordre vérifier quand « le site ne marche pas » ?**

<details><summary>Réponse</summary>

Du plus proche de l'application au plus loin :

1. **Les pods** : `kubectl get pods`. Sont-ils `Running` et `1/1` ?
2. **Le Service** : `kubectl describe service`. A-t-il des Endpoints, sur le bon port ?
3. **Le test interne** : `wget` depuis un pod du cluster. Si ça marche, le problème est plus loin.
4. **L'accès externe** : Ingress, NodePort, LoadBalancer, DNS, NetworkPolicy, et même le cache du navigateur.
</details>

## Nettoyage

```bash
# Supprimer tout ce que les fichiers de ce dossier ont créé
kubectl delete -f . --ignore-not-found
# Revenir au namespace default pour les prochaines commandes
kubectl config set-context --current --namespace=default
# Supprimer le namespace bonus et tout ce qui pourrait y rester
kubectl delete namespace bonus
```

**Attendu :** des lignes `deleted` ; `Context "…" modified.` ; `namespace "bonus" deleted`.

## Ce qu'il faut retenir

| Ce que vous voyez | Ce que ça veut dire | La commande |
|-------------------|---------------------|-------------|
| `ImagePullBackOff` | l'image ne se télécharge pas | `describe pod` (Events) |
| `CrashLoopBackOff` | l'application s'arrête toute seule | `logs --previous` |
| `Pending` | aucun nœud ne convient | `describe pod` ou `events` |
| `Running` `0/1` | la sonde de disponibilité échoue | `describe pod` (Readiness, Events) |
| `1/1`, Service muet, pas d'Endpoints | `selector` ≠ labels | `describe service`, `get pods --show-labels` |
| `1/1`, Service muet, Endpoints présents | mauvais `targetPort` | `describe service` (port des Endpoints) |

Et dans tous les cas : **on lit le message d'erreur en entier** avant de toucher à quoi que ce soit.
