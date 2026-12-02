# TP 10 – Sécuriser le cluster

| Durée | Branche | Correction |
|-------|---------|------------|
| 90 min (11h00 – 12h30) | `tp-10-securite` | `solutions/10-securite/` (`README.md` et `k8s/`) |

## L'incident

> Jeudi, 15h20. Un stagiaire, à qui on avait donné le `kubeconfig` d'administration « pour regarder », a supprimé le Deployment de l'API en voulant nettoyer son namespace de test. Le soir même, un audit montre qu'un pod quelconque du cluster pouvait se connecter directement à PostgreSQL. Léa : « Chacun ses droits, et la base ne parle qu'à l'API. »

> **Où taper les commandes** : toutes les commandes se tapent dans le terminal de **`client`**. Quand une commande doit agir sur un autre nœud, elle commence par `ssh formation@<nœud>` : la commande entre apostrophes s'exécute là-bas, le résultat s'affiche ici, et vous restez sur `client`.

## Objectifs

- Donner à chaque profil (développeur, opérateur, administratrice) les droits dont il a besoin, et pas plus : Role, ClusterRole, RoleBinding, ClusterRoleBinding.
- Utiliser une identité réelle, avec un jeton, et vérifier ses droits.
- Donner aux pods leur propre ServiceAccount, sans jeton inutile.
- Segmenter le trafic entre pods avec des Network Policies.
- Durcir les conteneurs avec un SecurityContext et Pod Security Admission.

## Point de départ

> **Rappel – StatefulSet** (TP 09) : la base est désormais un StatefulSet dont l'unique pod s'appelle toujours `postgres-0` ; `rollout status statefulset postgres` attend qu'il soit prêt.

> **À savoir – `--ignore-not-found` et `jq -r`** : `--ignore-not-found` évite une erreur quand l'objet à supprimer n'existe pas (la commande ne fait alors rien). `jq -r .version` extrait le seul champ `version` de la réponse JSON, sans guillemets (`-r` : texte brut).

**Pourquoi :** vous repartez de la correction du TP 09 (la base en StatefulSet `postgres-0`), identique pour tous, et vous vérifiez que Huiteo répond avant de commencer à le sécuriser.

```bash
# Se placer dans le dépôt de Huiteo
cd ~/huiteo
# Récupérer les branches à jour depuis le dépôt distant
git fetch
# Mettre de côté vos modifications du TP précédent (fichiers nouveaux compris)
git stash -u
# Passer sur la branche de ce TP
git checkout tp-10-securite
# Si la base est encore un Deployment (TP 09 non terminé), le supprimer pour laisser la place au StatefulSet
kubectl -n huiteo delete deployment postgres --ignore-not-found
# Appliquer l'état de départ : base en StatefulSet, API, site
kubectl apply -f k8s/
# Attendre que la base postgres-0 soit prête
kubectl -n huiteo rollout status statefulset postgres
# Attendre que l'API soit prête
kubectl -n huiteo rollout status deployment api
# Vérifier que le site répond en affichant la version de l'API
curl -s http://10.10.0.201/api/info | jq -r .version
```

**Attendu :** `statefulset rolling update complete …` (ou un message équivalent), `deployment "api" successfully rolled out`, puis la version de l'API : `1.1`.

Si vous n'aviez pas fini le TP 09, la base est neuve (un nouveau volume) : l'API recrée les tables, sans rendez-vous.

## Partie A – RBAC (35 min)

### A1. Les identités de l'équipe

> **À savoir – authentification et RBAC** : à chaque requête, l'API Server vérifie d'abord *qui* vous êtes (authentification : certificat, jeton…), puis *ce que vous avez le droit de faire* (autorisation). RBAC (*Role-Based Access Control*) est le système d'autorisation de Kubernetes : on écrit des rôles (des listes de droits) et on les attribue à des identités. Il n'existe que des permissions, jamais d'interdictions : tout ce qui n'est pas donné est refusé.

> **À savoir – ServiceAccount** : une identité gérée par Kubernetes lui-même et rangée dans un namespace. Elle sert normalement aux programmes (les pods) ; ici, faute d'annuaire, elle représente Karim, Sophie et Léa, rangés dans un namespace `equipe`. Pour l'API Server, son nom complet est `system:serviceaccount:<namespace>:<nom>`, par exemple `system:serviceaccount:equipe:karim`. Kubernetes crée un ServiceAccount `default` dans chaque namespace ; la colonne `SECRETS` vaut `0` car aucun jeton n'est stocké d'avance.

> **À savoir – `kubectl auth can-i` et `--as`** : `kubectl auth can-i <verbe> <ressource> -n <namespace>` demande à l'API Server « a-t-on le droit de… ? » et répond `yes` ou `no`, sans rien exécuter. Avec `--as=<identité>`, l'administrateur pose la question *à la place* d'une autre identité (emprunt d'identité, réservé aux comptes qui en ont le droit), sans connaître ses identifiants.

**Pourquoi :** Karim (développeur), Sophie (opératrice) et Léa (administratrice) ont besoin d'une identité dans le cluster. On les crée, puis on constate qu'une identité seule n'a aucun droit.

```bash
# Créer le namespace equipe et les trois ServiceAccounts karim, sophie, lea
kubectl apply -f tp/10-securite/securite/00-equipe.yaml
# Vérifier que les trois identités existent
kubectl -n equipe get serviceaccounts
# Demander à l'API Server si karim peut lister les pods de huiteo
kubectl auth can-i list pods -n huiteo --as=system:serviceaccount:equipe:karim
```

**Attendu :** `namespace/equipe created` et trois `serviceaccount/… created` ; la liste `default`, `karim`, `lea`, `sophie` ; puis `no`.

Réponse : `no`. Une identité sans aucun rôle n'a aucun droit.

> Dans un vrai cluster, Karim, Sophie et Léa seraient des utilisateurs d'un annuaire (OIDC : Entra ID, Keycloak…), et les rôles seraient donnés à des groupes. Ici, on utilise des ServiceAccounts, dont on peut tirer des jetons sans annuaire.

### A2. Le rôle développeur

> **À savoir – `mkdir -p` et `cp`** : `mkdir -p` crée un dossier, sans erreur s'il existe déjà ; `cp fichier1 fichier2 dossier/` copie plusieurs fichiers d'un coup dans un dossier.

**Pourquoi :** les règles de sécurité deviennent des manifestes du dépôt, comme le reste de Huiteo : on les range dans un sous-dossier `k8s/securite/`.

```bash
# Créer le sous-dossier des manifestes de sécurité
mkdir -p k8s/securite
# Copier les identités et les rôles fournis dans ce sous-dossier
cp tp/10-securite/securite/00-equipe.yaml tp/10-securite/securite/10-rbac.yaml k8s/securite/
```

**Attendu :** aucune sortie ; `k8s/securite/` contient `00-equipe.yaml` et `10-rbac.yaml`.

Dans `k8s/securite/10-rbac.yaml`, remplacez `rules: []` du Role `developpeur` par :

> **À savoir – Role, ClusterRole et bindings** : un **Role** est une liste de droits valable dans un seul namespace ; un **ClusterRole**, une liste de droits valable dans tout le cluster (y compris pour les objets sans namespace, comme les nœuds ou les PV). Un rôle seul ne donne rien : un **RoleBinding** l'attribue à une identité dans un namespace, un **ClusterRoleBinding** dans tout le cluster. `cluster-admin` est un ClusterRole fourni par Kubernetes, qui donne tous les droits. Chez Huiteo : Karim reçoit un Role dans `huiteo`, Sophie un ClusterRole, Léa `cluster-admin`.

> **À savoir – une règle RBAC** : chaque règle combine `apiGroups` (la famille d'API : `""` pour le cœur – pods, services… –, `apps` pour les Deployments, ReplicaSets, StatefulSets), `resources` (les types d'objets, en minuscules au pluriel ; `pods/log` est la *sous-ressource* qui donne accès aux journaux) et `verbs` (les actions : `get` lire un objet, `list` les lister, `watch` suivre leurs changements, `patch` en modifier une partie, `update` les remplacer, `create`, `delete`). Les `events` sont les messages affichés en bas de `kubectl describe`.

**Pourquoi :** Karim doit lire ce qui tourne dans `huiteo`, suivre ses logs et relancer une livraison, sans lire les Secrets ni rien supprimer.

```yaml
rules:
  - apiGroups: [""]   # groupe « core » : pods, services, configmaps…
    resources: ["pods", "pods/log", "services", "endpoints", "configmaps", "events"]
    verbs: ["get", "list", "watch"]   # lecture seule ; pas de secrets dans la liste
  - apiGroups: ["apps"]   # groupe des Deployments, ReplicaSets, StatefulSets
    resources: ["deployments", "replicasets", "statefulsets"]
    verbs: ["get", "list", "watch", "patch"]   # patch : permet rollout restart, pas delete
```

Supprimez les lignes de commentaire `TODO`, puis lisez le reste du fichier : le RoleBinding de Karim, le ClusterRole `operateur` et le binding de Sophie, le binding de Léa sur `cluster-admin`.

**Pourquoi :** on applique d'un coup tout le sous-dossier de sécurité ; `-R` parcourt aussi les sous-dossiers.

```bash
# Appliquer les identités, les rôles et les bindings
kubectl apply -R -f k8s/securite/
```

**Attendu :** `namespace/equipe unchanged`, les trois ServiceAccounts `unchanged`, puis `role.rbac.authorization.k8s.io/developpeur created`, `rolebinding.rbac.authorization.k8s.io/developpeur-karim created`, `clusterrole.rbac.authorization.k8s.io/operateur created`, `clusterrolebinding.rbac.authorization.k8s.io/operateur-sophie created`, `clusterrolebinding.rbac.authorization.k8s.io/admin-lea created`.

### A3. Vérifier les droits sans se connecter

Complétez le tableau avec `oui` / `non`, en lançant pour chaque case `kubectl auth can-i <verbe> <ressource> -n <namespace> --as=system:serviceaccount:equipe:<nom>` :

Si le temps manque, ne remplissez que la colonne `karim` : la correction donne le tableau complet.

| Action | karim | sophie | lea |
|--------|-------|--------|-----|
| `list pods -n huiteo` | | | |
| `get secrets -n huiteo` | | | |
| `patch deployments -n huiteo` | | | |
| `delete deployments -n huiteo` | | | |
| `list pods -n kube-system` | | | |
| `delete pods -n huiteo` | | | |
| `update deployments --subresource=scale -n huiteo` | | | |
| `create clusterrolebindings` | | | |

> Pour la ligne `scale` : le nombre de replicas d'un Deployment est une **sous-ressource**, `deployments/scale`. Dans `kubectl auth can-i`, on la teste avec `--subresource=scale` ; écrire `deployments/scale` voudrait dire « le Deployment nommé `scale` ».

Exemple pour la première case :

**Pourquoi :** `--as` fait jouer à l'API Server le rôle de Karim, sans avoir besoin de ses identifiants.

```bash
# Karim peut-il lister les pods de huiteo ?
kubectl auth can-i list pods -n huiteo --as=system:serviceaccount:equipe:karim
```

**Attendu :** `yes` (le Role `developpeur` le permet désormais).

Et la vue d'ensemble d'une identité :

> **À savoir – `can-i --list`** : avec `--list`, kubectl affiche tous les droits de l'identité dans le namespace. `Resources` : le type d'objet, suivi de son groupe d'API (`deployments.apps`) ; `Non-Resource URLs` : des adresses de l'API qui ne sont pas des objets (`/version`, `/api`…) ; `Resource Names` : un objet précis si le droit est limité à lui (`[]` = tous) ; `Verbs` : les actions permises. Toute identité authentifiée reçoit en plus quelques droits « de découverte » (lire la version, demander ses propres droits).

**Pourquoi :** plutôt que de tester case par case, on demande la liste de tout ce que Karim peut faire dans `huiteo`.

```bash
# Lister tous les droits de karim dans le namespace huiteo
kubectl auth can-i --list -n huiteo --as=system:serviceaccount:equipe:karim
```

**Attendu :** un tableau `Resources / Non-Resource URLs / Resource Names / Verbs` où l'on retrouve `pods`, `pods/log`, `services`, `endpoints`, `configmaps`, `events` en `[get list watch]`, `deployments.apps`, `replicasets.apps`, `statefulsets.apps` en `[get list watch patch]`, plus les droits de découverte donnés à tout le monde (`selfsubjectaccessreviews…`, `/api`, `/version`…). Aucune ligne `secrets`.

### A4. Se connecter vraiment, avec un jeton

> **À savoir – jeton de ServiceAccount** : `kubectl -n equipe create token karim --duration=2h` demande à l'API Server un jeton (*token*) pour `karim` : une longue chaîne signée (format JWT) qui prouve l'identité et expire au bout de 2 heures. Rien n'est stocké dans le cluster : l'API Server vérifie la signature à chaque requête. `JETON=$( … )` range le jeton dans une variable du shell.

> **À savoir – kubeconfig, utilisateur et contexte** (contextes vus au TP 05) : le fichier `~/.kube/config` range des *clusters* (adresse de l'API Server), des *utilisateurs* (certificat ou jeton) et des *contextes* (un cluster + un utilisateur + un namespace par défaut). `kubectl config set-credentials` y ajoute un utilisateur, `kubectl config set-context` un contexte ; `--context=karim` utilise ce contexte pour une seule commande, sans changer le contexte courant. Le cluster du lab s'appelle `kubernetes`.

> **À savoir – `Forbidden` et `Unauthorized`** : `Forbidden` signifie « je sais qui vous êtes, mais vous n'avez pas ce droit » (refus RBAC) ; `Unauthorized` signifie « je ne sais pas qui vous êtes » (jeton absent, faux ou expiré). `logs --tail 2` n'affiche que les 2 dernières lignes de journal. `rollout restart` modifie le gabarit du Deployment (il y ajoute une annotation de date) : c'est un `patch`.

**Pourquoi :** `can-i` ne fait que poser la question. Ici, on se connecte réellement en tant que Karim, avec un jeton, et on essaie de reproduire l'incident.

```bash
# Obtenir un jeton de karim valable 2 heures et le garder dans la variable JETON
JETON=$(kubectl -n equipe create token karim --duration=2h)
# Enregistrer dans le kubeconfig un utilisateur « karim » qui s'authentifie avec ce jeton
kubectl config set-credentials karim --token="$JETON"
# Créer un contexte « karim » : ce cluster, cet utilisateur, le namespace huiteo par défaut
kubectl config set-context karim --cluster=kubernetes --user=karim --namespace=huiteo
# En tant que karim : lister les pods (autorisé)
kubectl --context=karim get pods
# En tant que karim : lire les 2 dernières lignes de log de l'API (autorisé)
kubectl --context=karim logs deployment/api --tail 2
# En tant que karim : lister les Secrets (doit être refusé)
kubectl --context=karim get secrets
# En tant que karim : supprimer l'API, comme le stagiaire (doit être refusé)
kubectl --context=karim delete deployment api
# En tant que karim : relancer une livraison de l'API (autorisé, c'est un patch)
kubectl --context=karim rollout restart deployment api
```

**Attendu :** les pods et les logs s'affichent ; `get secrets` et `delete` échouent avec `Forbidden` ; le `rollout restart` (un `patch`) passe. En détail : `User "karim" set.`, `Context "karim" created.` ; la liste des pods de `huiteo` ; deux lignes de log JSON de l'API ; `Error from server (Forbidden): secrets is forbidden: User "system:serviceaccount:equipe:karim" cannot list resource "secrets" …` ; `Error from server (Forbidden): deployments.apps "api" is forbidden: … cannot delete resource "deployments" …` ; enfin `deployment.apps/api restarted`.

> Ne mettez jamais `--token=…` directement sur la ligne de commande avec le contexte d'administration : le certificat d'administrateur du `kubeconfig` serait utilisé en premier, et vous testeriez les droits de l'administrateur.

**Question 1** – Le stagiaire de l'incident aurait-il pu supprimer l'API avec le contexte `karim` ? Et avec celui de Sophie ? Pourquoi Sophie a-t-elle un ClusterRole et Karim un Role ?

**Question 2** – Le jeton est valable 2 heures. Où est-il vérifié, et que se passe-t-il à son expiration ?

## Partie B – L'identité des pods (10 min)

> **À savoir – le jeton monté dans les pods** : par défaut, chaque pod tourne sous le ServiceAccount `default` de son namespace, et Kubernetes dépose dans ses conteneurs, dans `/var/run/secrets/kubernetes.io/serviceaccount/`, de quoi parler à l'API Kubernetes : `token` (le jeton), `ca.crt` (le certificat de l'autorité du cluster) et `namespace`. Le champ `spec.serviceAccountName` du pod indique le ServiceAccount utilisé.

> **Rappel – `kubectl exec`** (TP 09) : `kubectl -n huiteo exec deployment/api -- ls …` lance `ls` à l'intérieur d'un pod de l'API.

**Pourquoi :** les pods aussi ont une identité. On regarde ce que reçoit aujourd'hui un pod de l'API.

```bash
# Lister le dossier où Kubernetes dépose le jeton du pod
kubectl -n huiteo exec deployment/api -- ls /var/run/secrets/kubernetes.io/serviceaccount/
# Afficher le ServiceAccount utilisé par le premier pod de l'API
kubectl -n huiteo get pod -l app=api -o jsonpath='{.items[0].spec.serviceAccountName}{"\n"}'
```

**Attendu :** `ca.crt`, `namespace`, `token` ; puis `default`.

Chaque pod reçoit par défaut le jeton du ServiceAccount `default` de son namespace : un attaquant qui prend la main sur l'API pourrait l'utiliser contre l'API Kubernetes.

> **À savoir – `automountServiceAccountToken: false`** : posé sur un ServiceAccount, ce champ demande à Kubernetes de ne pas monter le jeton dans les pods qui l'utilisent. L'API et le site de Huiteo n'appellent jamais l'API Kubernetes : ils n'ont pas besoin de jeton.

**Pourquoi :** on donne à l'API et au site leur propre identité, `api` et `front`, configurées pour ne pas recevoir de jeton.

```bash
# Copier le manifeste des deux ServiceAccounts dans les manifestes de Huiteo
cp tp/10-securite/05-serviceaccounts.yaml k8s/
# Créer les ServiceAccounts api et front (sans montage automatique du jeton)
kubectl apply -f k8s/05-serviceaccounts.yaml
```

**Attendu :** `serviceaccount/api created` et `serviceaccount/front created`.

Dans `k8s/20-api.yaml`, au niveau `spec` du **gabarit de pod** (juste au-dessus de `containers:`), ajoutez `serviceAccountName: api`. Dans `k8s/30-front.yaml`, `serviceAccountName: front`.

> **À savoir – `serviceAccountName` dans le gabarit** : le champ se place dans `spec.template.spec`, la description des pods. Modifier le gabarit déclenche une nouvelle livraison : de nouveaux pods sont créés avec la nouvelle identité. `command terminated with exit code 2` signifie que la commande lancée dans le conteneur a échoué (ici, `ls` ne trouve pas le dossier).

**Pourquoi :** on applique les Deployments modifiés ; les pods sont recréés avec leur nouvelle identité, et on vérifie que le jeton a disparu.

```bash
# Appliquer les manifestes modifiés (API et site avec leur ServiceAccount)
kubectl apply -f k8s/
# Attendre que les nouveaux pods de l'API soient prêts
kubectl -n huiteo rollout status deployment api
# Relister le dossier du jeton dans un pod de l'API
kubectl -n huiteo exec deployment/api -- ls /var/run/secrets/kubernetes.io/serviceaccount/
```

**Attendu :** `No such file or directory` : le ServiceAccount `api` a `automountServiceAccountToken: false`. En détail : `deployment.apps/api configured`, `deployment.apps/front configured` ; `deployment "api" successfully rolled out` ; puis `ls: cannot access '/var/run/secrets/kubernetes.io/serviceaccount/': No such file or directory` et `command terminated with exit code 2`.

**Question 3** – Dans quel cas un pod a-t-il besoin d'un jeton et de droits RBAC ? Donnez un exemple tiré du lab.

## Partie C – Network Policies (25 min)

### C1. Aujourd'hui, tout le monde parle à tout le monde

> **À savoir – le pod « pirate »** : `kubectl run … --rm -i --restart=Never` (TP 06) lance un pod busybox jetable qui affiche sa sortie puis disparaît ; le `\` en fin de ligne poursuit la commande sur la ligne suivante. `sh -c '…'` exécute un petit script : `wget -qO- -T 3 <url>` télécharge une page et l'affiche (`-O-`), sans message (`-q`), en 3 s au plus (`-T 3`) ; `nc -w 3 postgres 5432` tente une connexion TCP vers la base (3 s au plus), et `</dev/null` lui donne une entrée vide pour qu'il n'attende rien au clavier. `&&` n'exécute la suite que si la commande précédente a réussi.

> **Rappel – noms de Service** (TP 06) : dans le namespace, `api` et `postgres` sont les noms DNS des Services ; `api:8000` joint l'API directement, sans passer par le site.

**Pourquoi :** on rejoue l'audit : un pod quelconque, le « pirate », essaie de joindre l'API et la base.

```bash
# Lancer un pod jetable « pirate » qui appelle l'API puis tente une connexion à PostgreSQL
kubectl -n huiteo run pirate --rm -i --restart=Never --image=mirror.gcr.io/library/busybox:1.37 -- \
  sh -c 'wget -qO- -T 3 http://api:8000/api/info; echo; nc -w 3 postgres 5432 </dev/null && echo "base joignable"'
```

**Attendu :** la réponse JSON de `/api/info` (`version` `1.1`, `hote`, `message`), puis `base joignable`, puis `pod "pirate" deleted`.

Le pod `pirate`, lancé par n'importe qui dans le namespace, joint l'API et la base.

### C2. Tout fermer

> **À savoir – NetworkPolicy** : une NetworkPolicy est un pare-feu entre pods, écrit en YAML. `podSelector` choisit les pods qu'elle protège par leurs étiquettes (`{}`, vide, = tous les pods du namespace) ; `policyTypes: ["Ingress"]` dit qu'elle filtre le trafic *entrant* ; les règles `ingress` listent ce qui a le droit d'entrer. Dès qu'un pod est sélectionné par au moins une politique, tout ce qu'aucune politique n'autorise est bloqué ; les autorisations de plusieurs politiques s'additionnent.

> **À savoir – CNI** : le réseau des pods est fourni par un plugin réseau (CNI, *Container Network Interface*) ; sur le lab, c'est Calico. C'est lui qui applique réellement les NetworkPolicies : Kubernetes se contente de les enregistrer.

> **À savoir – lire la sortie** : dans `kubectl get networkpolicy`, `POD-SELECTOR` montre les pods visés (`<none>` = sélecteur vide, donc tous). `curl -m 5 -o /dev/null -w "%{http_code}\n"` (TP 06) abandonne après 5 s et n'affiche que le code HTTP : `502` (*Bad Gateway*) ou `504` (*Gateway Timeout*) signifient que nginx, le site, n'a pas pu obtenir de réponse de l'API derrière lui.

**Pourquoi :** on applique la règle de tout pare-feu : d'abord tout fermer, en ne laissant ouvert que le site, puis on observe la conséquence.

```bash
# Copier les Network Policies fournies dans le dossier de sécurité
cp tp/10-securite/securite/20-networkpolicies.yaml k8s/securite/
# Appliquer « refus-par-defaut » et « front-ouvert »
kubectl apply -f k8s/securite/20-networkpolicies.yaml
# Lister les Network Policies du namespace
kubectl -n huiteo get networkpolicy
# Appeler l'API à travers le site et n'afficher que le code HTTP (5 s maximum)
curl -s -m 5 -o /dev/null -w "%{http_code}\n" http://10.10.0.201/api/info
```

**Attendu :** `networkpolicy.networking.k8s.io/refus-par-defaut created` et `…/front-ouvert created` ; deux lignes, `front-ouvert` (`POD-SELECTOR` `tier=front`) et `refus-par-defaut` (`POD-SELECTOR` vide) ; puis `504` ou `502`.

Le fichier contient `refus-par-defaut` (plus rien n'entre dans les pods de `huiteo`) et `front-ouvert` (le site reste joignable sur 8080). Résultat : `504` ou `502`. Le site répond, mais il ne joint plus l'API : on vient de reproduire une panne.

> Les Network Policies ne marchent que si le plugin réseau (CNI) les applique. Calico le fait ; d'autres (flannel seul) les acceptent sans rien appliquer.

### C3. Ouvrir ce qui doit l'être

Ajoutez à la fin de `k8s/securite/20-networkpolicies.yaml`, à la place du commentaire `TODO` :

> **À savoir – ouvrir un chemin** : dans une règle `ingress`, `from` liste les sources autorisées (ici avec `podSelector` : les pods du même namespace qui portent telle étiquette) et `ports` les ports autorisés. Les étiquettes `tier` posées au TP 08 servent de repère : `tier: front` pour le site, `tier: back` pour l'API, `tier: donnees` pour la base. Le `---` sépare deux objets dans un même fichier.

**Pourquoi :** on ouvre seulement les chemins dont Huiteo a besoin : le site vers l'API sur 8000, l'API vers la base sur 5432. Tout le reste reste fermé.

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: api-depuis-front
  namespace: huiteo
spec:
  podSelector:   # les pods protégés : l'API
    matchLabels:
      tier: back
  policyTypes: ["Ingress"]   # on filtre le trafic entrant
  ingress:
    - from:
        - podSelector:   # seuls les pods du site peuvent entrer
            matchLabels:
              tier: front
      ports:
        - port: 8000
---
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: postgres-depuis-api
  namespace: huiteo
spec:
  podSelector:   # les pods protégés : la base
    matchLabels:
      tier: donnees
  policyTypes: ["Ingress"]
  ingress:
    - from:
        - podSelector:   # seuls les pods de l'API peuvent entrer
            matchLabels:
              tier: back
      ports:
        - port: 5432
```

> **Rappel – sondes** (TP 08) : le kubelet de chaque nœud vérifie régulièrement les conteneurs (`/readyz` pour l'API, `pg_isready` pour la base) ; un pod dont la sonde de disponibilité échoue passe en `0/1` et ne reçoit plus de trafic. `/healthz` est l'adresse de santé de l'API. Dans le script du pirate, `||` n'exécute la suite que si la commande précédente a échoué.

**Pourquoi :** on applique les deux ouvertures, puis on vérifie les deux côtés : le service marche à nouveau, et le pirate reste dehors.

```bash
# Appliquer les deux nouvelles Network Policies
kubectl apply -f k8s/securite/20-networkpolicies.yaml
# Vérifier que le site rejoint l'API, qui rejoint la base : compter les études
curl -s -m 5 http://10.10.0.201/api/etudes | jq length
# Relancer le pirate : il doit être bloqué vers l'API et vers la base
kubectl -n huiteo run pirate --rm -i --restart=Never --image=mirror.gcr.io/library/busybox:1.37 -- \
  sh -c 'wget -qO- -T 3 http://api:8000/api/info || echo "API fermée"; nc -w 3 postgres 5432 </dev/null && echo "base joignable" || echo "base fermée"'
# Depuis un pod du site, appeler l'API : ce chemin-là doit rester ouvert
kubectl -n huiteo exec deployment/front -- wget -qO- -T 3 http://api:8000/healthz
```

**Attendu :** `5` études ; pour le pirate, `API fermée` et `base fermée` ; depuis le site, `{"statut":"ok"}`. En détail : `…/refus-par-defaut unchanged`, `…/front-ouvert unchanged`, `…/api-depuis-front created`, `…/postgres-depuis-api created` ; `5` ; pour le pirate, un message d'expiration de `wget` (`download timed out`), `API fermée`, `base fermée`, `pod "pirate" deleted` ; depuis le site, `{"statut":"ok"}`.

**Question 4** – Les sondes du kubelet (`/readyz`, `pg_isready`) passent-elles encore ? Pourquoi ? Et la résolution DNS du pirate, qui sort vers CoreDNS ?

**Question 5** – Le pirate lance un pod avec l'étiquette `tier: front`. Que se passe-t-il ? Qu'est-ce qui l'en empêcherait ?

## Partie D – Durcir les conteneurs (20 min)

### D1. Pod Security Admission

> **À savoir – Pod Security Admission (PSA)** : un contrôle intégré à l'API Server, qui compare chaque nouveau pod d'un namespace à un niveau de sécurité : `privileged` (aucune restriction), `baseline` (interdit les réglages dangereux : conteneur privilégié, accès au réseau ou aux dossiers du nœud…), `restricted` (bonnes pratiques strictes : non root, sans capacités Linux…). On le règle par des étiquettes sur le namespace, `pod-security.kubernetes.io/<mode>=<niveau>`, avec trois modes : `enforce` refuse les pods non conformes, `warn` affiche un avertissement, `audit` le note dans le journal d'audit.

> **À savoir – `kubectl label --dry-run=server --overwrite`** : `kubectl label` pose une étiquette sur un objet ; `--overwrite` autorise à remplacer une valeur existante ; `--dry-run=server` (TP 06) fait faire à l'API Server toutes ses vérifications sans rien enregistrer. Les avertissements nomment les réglages manquants, détaillés en D2 : `allowPrivilegeEscalation`, `capabilities`, `runAsNonRoot`, `seccompProfile`.

**Pourquoi :** avant d'imposer un niveau de sécurité au namespace, on demande à Kubernetes, sans rien changer, quels pods actuels seraient refusés au niveau le plus strict.

```bash
# Simuler (dry-run côté serveur) le niveau restricted sur le namespace huiteo
kubectl label --dry-run=server --overwrite namespace huiteo pod-security.kubernetes.io/enforce=restricted
```

**Attendu :** des lignes `Warning: existing pods in namespace "huiteo" violate the new PodSecurity enforce level "restricted:latest"`, puis une ligne par groupe de pods (`api-…`, `front-…`, `postgres-0`) avec les raisons (`allowPrivilegeEscalation != false`, `unrestricted capabilities`, `runAsNonRoot != true`, `seccompProfile`), et enfin `namespace/huiteo labeled (server dry run)`. Rien n'est modifié.

Kubernetes liste les pods qui seraient refusés en profil `restricted`, et pourquoi (`allowPrivilegeEscalation`, `capabilities`, `runAsNonRoot`, `seccompProfile`).

Ajoutez dans `k8s/00-namespace.yaml`, sous `labels:` :

**Pourquoi :** on refuse tout pod en dessous du niveau `baseline`, et on avertit pour tout pod en dessous de `restricted`.

```yaml
    pod-security.kubernetes.io/enforce: baseline   # refuse les pods dangereux (privilégiés…)
    pod-security.kubernetes.io/warn: restricted    # avertit pour ce qui n'est pas « restricted »
```

**Pourquoi :** on applique ces étiquettes au namespace.

```bash
# Appliquer les étiquettes Pod Security au namespace huiteo
kubectl apply -f k8s/00-namespace.yaml
```

**Attendu :** `namespace/huiteo configured`, éventuellement précédé d'avertissements sur les pods existants (ils ne sont pas arrêtés).

### D2. Le SecurityContext de l'API

Dans `k8s/20-api.yaml`, au niveau `spec` du gabarit (à côté de `serviceAccountName: api`) :

> **À savoir – SecurityContext du pod** : le `securityContext` règle les droits des processus du conteneur, comme les options `docker run --user`, `--read-only`, `--cap-drop ALL` du TP 04. Placé dans le `spec` du gabarit, il vaut pour tous les conteneurs du pod : `runAsNonRoot: true` refuse de démarrer un conteneur qui tournerait en root ; `runAsUser` / `runAsGroup` fixent l'UID et le GID Linux (10001 = l'utilisateur `huiteo` créé dans l'image de l'API) ; `seccompProfile: RuntimeDefault` active le filtre d'appels système (*seccomp*) par défaut du runtime de conteneurs, qui bloque les appels au noyau Linux rarement utiles et dangereux.

**Pourquoi :** tous les conteneurs du pod tournent sous un utilisateur non root précis, avec le filtre d'appels système par défaut.

```yaml
      securityContext:
        runAsNonRoot: true        # refuse de démarrer si l'image tourne en root
        runAsUser: 10001          # l'utilisateur huiteo de l'image de l'API
        runAsGroup: 10001
        seccompProfile:
          type: RuntimeDefault    # filtre d'appels système du runtime
```

Dans le conteneur `api`, juste au-dessus de `resources:` :

> **À savoir – SecurityContext du conteneur** : placé dans un conteneur, il complète celui du pod. `allowPrivilegeEscalation: false` empêche un processus d'obtenir plus de droits que son parent (programmes *setuid* comme `sudo`) ; `readOnlyRootFilesystem: true` met le système de fichiers de l'image en lecture seule ; `capabilities: drop: ["ALL"]` retire toutes les *capacités* Linux, ces morceaux du pouvoir de root (changer le propriétaire d'un fichier, ouvrir un port inférieur à 1024…) que le runtime accorde par défaut.

**Pourquoi :** le conteneur ne peut ni gagner de privilèges, ni écrire dans son image, ni garder de capacités Linux ; seul `/tmp` reste inscriptible.

```yaml
          securityContext:
            allowPrivilegeEscalation: false   # pas de sudo / setuid
            readOnlyRootFilesystem: true      # l'image est en lecture seule
            capabilities:
              drop: ["ALL"]                   # aucune capacité Linux
          volumeMounts:
            - name: tmp
              mountPath: /tmp                 # le seul dossier inscriptible
```

Et à la fin du gabarit, au même niveau que `containers:` :

> **Rappel – `emptyDir`** (TP 09) : un dossier vide lié à la vie du pod ; parfait pour des fichiers temporaires.

**Pourquoi :** le volume `tmp` monté plus haut doit être déclaré ; un `emptyDir` suffit pour des fichiers temporaires.

```yaml
      volumes:
        - name: tmp
          emptyDir: {}
```

Faites de même pour `k8s/30-front.yaml` avec `runAsUser: 101` et `runAsGroup: 101` (l'utilisateur nginx de l'image).

> **À savoir – `id` et `touch`** : `id` affiche l'utilisateur et les groupes du processus (`uid=…`, `gid=…`) ; `touch` crée un fichier vide, ce qui teste si un dossier est inscriptible. `/app` est le dossier du code de l'API dans l'image.

**Pourquoi :** on applique le durcissement, puis on vérifie que l'API tourne bien en non root, ne peut plus écrire dans son code, peut encore écrire dans `/tmp`, et que le site fonctionne toujours.

```bash
# Appliquer les Deployments durcis
kubectl apply -f k8s/
# Attendre que les nouveaux pods de l'API soient prêts
kubectl -n huiteo rollout status deployment api
# Attendre que les nouveaux pods du site soient prêts
kubectl -n huiteo rollout status deployment front
# Dans l'API : afficher l'utilisateur, puis tenter d'écrire dans le dossier du code
kubectl -n huiteo exec deployment/api -- sh -c 'id; touch /app/pirate'
# Dans l'API : vérifier que /tmp reste inscriptible
kubectl -n huiteo exec deployment/api -- sh -c 'touch /tmp/ok && echo "/tmp inscriptible"'
# Vérifier que le site et l'API répondent toujours
curl -s http://10.10.0.201/api/info | jq -r .version
# Refaire la simulation du niveau restricted : qui reste en défaut ?
kubectl label --dry-run=server --overwrite namespace huiteo pod-security.kubernetes.io/enforce=restricted
```

**Attendu :** `uid=10001`, `Read-only file system` pour `/app`, `/tmp inscriptible`, le site répond. La dernière commande ne signale plus que `postgres-0` : l'image PostgreSQL démarre en root pour préparer son dossier de données, c'est pourquoi le namespace reste en `baseline`. En détail : `deployment.apps/api configured`, `deployment.apps/front configured` ; les deux `successfully rolled out` ; `uid=10001(huiteo) gid=10001 groups=10001`, puis `touch: cannot touch '/app/pirate': Read-only file system` et `command terminated with exit code 1` ; `/tmp inscriptible` ; `1.1` ; enfin un seul avertissement, pour `postgres-0`, et `namespace/huiteo labeled (server dry run)`.

**Question 6** – Pourquoi `readOnlyRootFilesystem` impose-t-il un volume sur `/tmp` ? Qu'apporte-t-il face à une faille dans l'API ?

## Fin du TP

> **Rappel – contexte courant** (TP 05) : `kubectl config use-context` change le contexte utilisé par défaut ; `kubernetes-admin@kubernetes` est le contexte d'administration du lab. `ls -R` liste un dossier et ses sous-dossiers, comme `-R` pour `kubectl apply`.

**Pourquoi :** on réaligne le cluster sur tout le dossier `k8s/` (sous-dossier `securite/` compris), on vérifie que tout tourne, et on revient au contexte d'administration.

```bash
# Appliquer tous les manifestes, sous-dossiers compris
kubectl apply -R -f k8s/
# Vérifier que tous les pods de huiteo sont prêts
kubectl -n huiteo get pods
# Revenir au contexte d'administration
kubectl config use-context kubernetes-admin@kubernetes
# Lister le dossier des manifestes et ses sous-dossiers
ls -R k8s/
```

**Attendu :** des lignes `unchanged` (ou `configured`) ; 3 pods `api-…`, 2 pods `front-…` et `postgres-0`, tous `1/1 Running` ; `Switched to context "kubernetes-admin@kubernetes".` ; dans `k8s/`, `05-serviceaccounts.yaml` et un sous-dossier `securite/` avec `00-equipe.yaml`, `10-rbac.yaml`, `20-networkpolicies.yaml`.

Depuis ce TP, `k8s/` a un sous-dossier : on applique avec `kubectl apply -R -f k8s/`.

## Questions de fin

7. Citez trois façons dont un `kubeconfig` d'administration finit entre de mauvaises mains, et la parade pour chacune.
8. RBAC, Network Policies, SecurityContext : contre quoi protège chacun ?

## Bonus

> **À savoir – `Egress`** : `policyTypes: ["Egress"]` filtre le trafic *sortant* des pods sélectionnés, avec des règles `egress` / `to`. CoreDNS, le DNS du cluster, tourne dans le namespace `kube-system`.

- Une NetworkPolicy en `Egress` qui interdit à l'API de sortir ailleurs que vers la base et CoreDNS (port 53 UDP/TCP vers `kube-system`).
- `kubectl auth can-i --list --as=system:serviceaccount:huiteo:default -n huiteo` : que peut faire le ServiceAccount par défaut ?
