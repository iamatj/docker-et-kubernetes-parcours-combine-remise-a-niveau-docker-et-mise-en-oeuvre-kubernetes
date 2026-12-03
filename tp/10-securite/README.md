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

> **Rappel – StatefulSet** (TP 09) : la base est un StatefulSet dont l'unique pod s'appelle toujours `postgres-0`.

**Pourquoi :** vous repartez de la correction du TP 09 (la base en StatefulSet `postgres-0`), identique pour tous ; avant de l'appliquer, vous regardez ce que contient la branche : les manifestes de départ dans `k8s/` et les fichiers fournis par ce TP dans `tp/10-securite/`.

```bash
# Se placer dans le dépôt de Huiteo
cd ~/huiteo
# Récupérer les branches à jour depuis le dépôt distant
git fetch
# Mettre de côté vos modifications du TP précédent (fichiers nouveaux compris)
git stash -u
# Passer sur la branche de ce TP
git checkout tp-10-securite
# Lister les manifestes de départ (la correction du TP 09)
ls k8s/
# Lister les fichiers fournis par ce TP, sous-dossier compris
ls -R tp/10-securite/
# Relire le manifeste de la base avant de l'appliquer
cat k8s/10-postgres.yaml
```

**Attendu :** `Switched to branch 'tp-10-securite'` ; les 7 manifestes de `k8s/` ; dans `tp/10-securite/`, `05-serviceaccounts.yaml` et le sous-dossier `securite/` (`00-equipe.yaml`, `10-rbac.yaml`, `20-networkpolicies.yaml`) ; puis le StatefulSet `postgres`.

**Ce que ça montre :** vous êtes sur la branche du TP avec la base du TP 09, et les fichiers fournis pour les parties A, B et C sont là, prêts à être lus avant d'être appliqués.

> **À lire dans `k8s/10-postgres.yaml`** : `kind: StatefulSet` et `replicas: 1`, d'où l'unique pod `postgres-0` ; dans le gabarit, l'étiquette `tier: donnees`, que les Network Policies viseront en partie C (l'API et le site portent de même `tier: back` et `tier: front`) ; sous `volumeClaimTemplates`, `storageClassName: local-path-retain` : le disque de la base créé au TP 09.

> **À savoir – JSON et `jq -r`** : `/api/info` répond par un document JSON (des paires `"champ": valeur`) ; `jq -r .version` en extrait le seul champ `version`, sans guillemets. `--ignore-not-found` rend la suppression silencieuse si l'objet n'existe pas.

**Pourquoi :** on applique l'état de départ, puis on vérifie que Huiteo répond avant de commencer à le sécuriser.

```bash
# Si la base est encore un Deployment (TP 09 non terminé), le supprimer pour laisser la place au StatefulSet
kubectl -n huiteo delete deployment postgres --ignore-not-found
# Appliquer l'état de départ : base en StatefulSet, API, site
kubectl apply -f k8s/
# Attendre que la base postgres-0 soit prête
kubectl -n huiteo rollout status statefulset postgres
# Attendre que l'API soit prête
kubectl -n huiteo rollout status deployment api
# Afficher la réponse JSON complète de l'API, pour voir ses champs
curl -s http://10.10.0.201/api/info
# Vérifier que le site répond en affichant la version de l'API
curl -s http://10.10.0.201/api/info | jq -r .version
```

**Attendu :** la base et l'API prêtes (`rolling update complete`, `successfully rolled out`) ; une ligne JSON avec `hote`, `message` et `"version":"1.1"` (accents parfois codés, `é`) ; puis `1.1`.

**Ce que ça montre :** Huiteo tourne et répond de bout en bout : c'est l'état « ouvert » qu'on va sécuriser. `jq -r` a tiré du document la seule valeur utile. Si vous n'aviez pas fini le TP 09, la base est neuve : l'API recrée les tables, sans rendez-vous.

## Partie A – RBAC (35 min)

### A1. Les identités de l'équipe

> **À savoir – authentification et RBAC** : à chaque requête, l'API Server vérifie *qui* vous êtes, puis *ce que vous avez le droit de faire* (RBAC). RBAC ne contient que des permissions : tout ce qui n'est pas donné est refusé.

> **À savoir – ServiceAccount et `can-i`** : un ServiceAccount est une identité rangée dans un namespace, nommée `system:serviceaccount:<namespace>:<nom>` ; ici, faute d'annuaire, il représente Karim, Sophie et Léa. `kubectl auth can-i <verbe> <ressource> -n <namespace>` répond `yes` ou `no` sans rien exécuter, et `--as=<identité>` pose la question au nom d'une autre identité.

**Pourquoi :** avant de créer les identités, on lit le fichier fourni qui les décrit.

```bash
# Lister les manifestes de sécurité fournis
ls tp/10-securite/securite/
# Lire le fichier des identités de l'équipe
cat tp/10-securite/securite/00-equipe.yaml
```

**Attendu :** `00-equipe.yaml  10-rbac.yaml  20-networkpolicies.yaml`, puis un Namespace et trois ServiceAccounts séparés par `---`.

**Ce que ça montre :** le fichier ne décrit que des identités, aucun droit.

> **À lire dans `00-equipe.yaml`** : le commentaire du début (« Dans un vrai cluster, ce seraient des utilisateurs d'un annuaire (OIDC) ; ici, des ServiceAccounts dont on tire des jetons ») ; `kind: Namespace`, `name: equipe` ; puis trois `kind: ServiceAccount` (`karim`, `sophie`, `lea`) avec `namespace: equipe`.

**Pourquoi :** Karim (développeur), Sophie (opératrice) et Léa (administratrice) ont besoin d'une identité dans le cluster. On les crée, puis on constate qu'une identité seule n'a aucun droit.

```bash
# Créer le namespace equipe et les trois ServiceAccounts karim, sophie, lea
kubectl apply -f tp/10-securite/securite/00-equipe.yaml
# Vérifier que les trois identités existent
kubectl -n equipe get serviceaccounts
# Demander à l'API Server si karim peut lister les pods de huiteo
kubectl auth can-i list pods -n huiteo --as=system:serviceaccount:equipe:karim
```

**Attendu :** `namespace/equipe created` et trois `serviceaccount/… created` ; `default`, `karim`, `lea`, `sophie` ; puis `no`.

**Ce que ça montre :** les trois identités existent (`default` est créé d'office dans chaque namespace), mais Karim ne peut même pas lister les pods : une identité sans rôle n'a aucun droit.

### A2. Le rôle développeur

**Pourquoi :** les règles de sécurité deviennent des manifestes du dépôt, comme le reste de Huiteo : on les range dans un sous-dossier `k8s/securite/`.

```bash
# Créer le sous-dossier des manifestes de sécurité
mkdir -p k8s/securite
# Copier les identités et les rôles fournis dans ce sous-dossier
cp tp/10-securite/securite/00-equipe.yaml tp/10-securite/securite/10-rbac.yaml k8s/securite/
```

**Attendu :** aucune sortie.

**Ce que ça montre :** identités et rôles sont désormais dans le dépôt, sous `k8s/securite/`.

> **À savoir – Role, ClusterRole et bindings** : un **Role** donne des droits dans un seul namespace, un **ClusterRole** dans tout le cluster (nœuds et PV compris) ; un **RoleBinding** ou **ClusterRoleBinding** attribue ce rôle à une identité. `cluster-admin`, fourni par Kubernetes, donne tous les droits.

> **À savoir – une règle RBAC** : chaque règle combine `apiGroups` (`""` pour pods, services… ; `apps` pour Deployments, ReplicaSets, StatefulSets), `resources` (`pods/log` = les journaux) et `verbs` (`get`, `list`, `watch` pour lire ; `patch`, `update`, `create`, `delete` pour agir).

**Pourquoi :** avant de compléter et d'appliquer les rôles, on lit le fichier fourni en entier : il contient déjà tout, sauf les droits de Karim.

```bash
# Vérifier le contenu du sous-dossier de sécurité
ls k8s/securite/
# Lire les rôles et les bindings fournis
cat k8s/securite/10-rbac.yaml
```

**Attendu :** `00-equipe.yaml  10-rbac.yaml`, puis 77 lignes : Role, RoleBinding, ClusterRole et deux ClusterRoleBindings, séparés par `---`.

**Ce que ça montre :** les droits de Sophie et Léa sont déjà écrits ; seul le Role de Karim est vide, et aucun rôle ne mentionne `secrets`.

> **À savoir – qui a quel rôle chez Huiteo** (ce que décrit `k8s/securite/10-rbac.yaml`, une fois le TODO de Karim complété) :
>
> | Personne | Identité (ServiceAccount) | Rôle | Type de rôle | Donné par | Où | Peut | Ne peut pas |
> |---|---|---|---|---|---|---|---|
> | Karim, développeur | `equipe/karim` | `developpeur` | Role | RoleBinding `developpeur-karim` | namespace `huiteo` seulement | lire pods, journaux, Services, ConfigMaps, événements ; lire et modifier (`patch`) les Deployments | lire les Secrets, supprimer quoi que ce soit, agir hors de `huiteo` |
> | Sophie, opératrice | `equipe/sophie` | `operateur` | ClusterRole | ClusterRoleBinding `operateur-sophie` | tout le cluster | tout lire (sauf les Secrets), supprimer un pod, changer le nombre de replicas (`deployments/scale`), vider un nœud | lire les Secrets, modifier un Deployment ou les droits |
> | Léa, administratrice | `equipe/lea` | `cluster-admin` | ClusterRole fourni par Kubernetes | ClusterRoleBinding `admin-lea` | tout le cluster | tout | rien d'interdit |
>
> La chaîne est toujours la même : une **identité** reçoit un **rôle** par un **binding** ; le rôle est une liste de règles « sur ces ressources (`resources`, dans tel groupe d'API `apiGroups` : `""` pour pods, Services, Secrets… ; `apps` pour les Deployments), ces actions (`verbs`) ». Les verbes : `get` lire un objet, `list` lister, `watch` suivre les changements, `patch`/`update` modifier, `delete` supprimer, `create` créer. Tout ce qui n'est pas écrit est refusé.


> **À lire dans `10-rbac.yaml`** :
> - `kind: Role`, `name: developpeur`, `namespace: huiteo` : `rules: []`, aucun droit encore ; les `# TODO` disent quoi mettre.
> - `kind: RoleBinding`, `name: developpeur-karim` : `subjects` = le ServiceAccount `karim` de `equipe`, `roleRef` = le Role `developpeur`.
> - `kind: ClusterRole`, `name: operateur`, sans namespace : lecture de presque tout (dont `nodes`, `persistentvolumes`), `delete` sur `pods`, `get`/`update`/`patch` sur `deployments/scale` et `statefulsets/scale`, `patch` sur `nodes`, `create` sur `pods/eviction`. Pas de `secrets`.
> - `kind: ClusterRoleBinding` : `operateur-sophie` (vers `operateur`) et `admin-lea` (vers `cluster-admin`).

Dans `k8s/securite/10-rbac.yaml`, remplacez `rules: []` du Role `developpeur` par :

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

Supprimez les lignes de commentaire `TODO` ; le reste du fichier (le RoleBinding de Karim, le ClusterRole `operateur` et le binding de Sophie, le binding de Léa sur `cluster-admin`), lu plus haut, ne change pas.

**Pourquoi :** on relit le Role modifié, puis on applique d'un coup tout le sous-dossier de sécurité ; `-R` parcourt aussi les sous-dossiers.

```bash
# Relire le Role developpeur modifié (les 15 premières lignes du fichier)
head -15 k8s/securite/10-rbac.yaml
# Appliquer les identités, les rôles et les bindings
kubectl apply -R -f k8s/securite/
```

**Attendu :** `rules:` et ses deux règles, plus de `TODO`, `---` en dernière ligne ; puis les identités `unchanged` et `developpeur`, `developpeur-karim`, `operateur`, `operateur-sophie`, `admin-lea` `created`.

**Ce que ça montre :** les trois profils ont maintenant chacun leur rôle et leur binding ; la sécurité est devenue du code, appliqué comme le reste.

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

> Pour la ligne `scale` : le nombre de replicas d'un Deployment est une **sous-ressource**, testée avec `--subresource=scale` ; écrire `deployments/scale` viserait un Deployment nommé `scale`.

Exemple pour la première case :

**Pourquoi :** `--as` fait jouer à l'API Server le rôle de Karim, sans avoir besoin de ses identifiants.

```bash
# Karim peut-il lister les pods de huiteo ?
kubectl auth can-i list pods -n huiteo --as=system:serviceaccount:equipe:karim
```

**Attendu :** `yes`.

**Ce que ça montre :** la même question qu'en A1 donnait `no` ; le Role `developpeur` et son binding ont suffi à ouvrir ce droit, et lui seul.

Et la vue d'ensemble d'une identité :

> **À savoir – `can-i --list`** : affiche tous les droits de l'identité dans le namespace (`Resources`, `Verbs`…). Les lignes `selfsubject…`, `/api`, `/version` sont des droits « de découverte » donnés à toute identité authentifiée.

**Pourquoi :** plutôt que de tester case par case, on demande la liste de tout ce que Karim peut faire dans `huiteo`.

```bash
# Lister tous les droits de karim dans le namespace huiteo
kubectl auth can-i --list -n huiteo --as=system:serviceaccount:equipe:karim
```

**Attendu :** `pods`, `pods/log`, `services`, `endpoints`, `configmaps`, `events` en `[get list watch]` ; `deployments.apps`, `replicasets.apps`, `statefulsets.apps` en `[get list watch patch]` ; les droits de découverte ; aucune ligne `secrets`.

**Ce que ça montre :** les droits de Karim sont exactement les deux règles écrites en A2 : il peut modifier un Deployment (`patch`), mais ni le supprimer ni lire les Secrets.

### A4. Se connecter vraiment, avec un jeton

> **À savoir – jeton de ServiceAccount** : `kubectl create token` fabrique un jeton signé (JWT) qui prouve l'identité et expire au bout de `--duration` ; rien n'est stocké, l'API Server vérifie la signature à chaque requête. `JETON=$( … )` range le jeton dans une variable pour ne pas recopier à la main plusieurs centaines de caractères.

> **À savoir – contexte et refus** : `set-credentials` ajoute un utilisateur au kubeconfig, `set-context` un contexte (cluster + utilisateur + namespace), et `--context=karim` l'utilise pour une seule commande. `Forbidden` = « je sais qui vous êtes, c'est non » ; `Unauthorized` = « je ne sais pas qui vous êtes ». `rollout restart` est un `patch`.

**Pourquoi :** `can-i` ne fait que poser la question. Ici, on se connecte réellement en tant que Karim, avec un jeton, et on essaie de reproduire l'incident.

```bash
# Voir ce que renvoie la demande de jeton, sans le ranger
kubectl -n equipe create token karim --duration=2h
# Obtenir un jeton de karim valable 2 heures et le garder dans la variable JETON
JETON=$(kubectl -n equipe create token karim --duration=2h)
# Afficher le contenu de la variable
echo $JETON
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

**Attendu :** un jeton `eyJ…` (trois parties séparées par des points), puis un autre avec `echo` ; `User "karim" set.`, `Context "karim" created.` ; les pods et deux lignes de log ; `Forbidden` sur `get secrets` et sur `delete deployment` ; `deployment.apps/api restarted`.

**Ce que ça montre :** connecté avec son propre jeton, Karim lit et relance une livraison, mais l'API Server refuse la lecture des Secrets et la suppression : avec ce contexte, l'incident du stagiaire n'aurait pas eu lieu.

> Ne mettez jamais `--token=…` directement sur la ligne de commande avec le contexte d'administration : le certificat d'administrateur passerait en premier, et vous testeriez les droits de l'administrateur.

**Question 1** – Le stagiaire de l'incident aurait-il pu supprimer l'API avec le contexte `karim` ? Et avec celui de Sophie ? Pourquoi Sophie a-t-elle un ClusterRole et Karim un Role ?

**Question 2** – Le jeton est valable 2 heures. Où est-il vérifié, et que se passe-t-il à son expiration ?

## Partie B – L'identité des pods (10 min)

> **À savoir – le jeton monté dans les pods** : chaque pod tourne par défaut sous le ServiceAccount `default` et reçoit dans `/var/run/secrets/kubernetes.io/serviceaccount/` un jeton pour parler à l'API Kubernetes. Le champ `spec.serviceAccountName` du pod dit quelle identité il utilise.

> **À savoir – `-o yaml` et `-o jsonpath`** : `-o yaml` affiche le document complet du pod, où `grep` retrouve la ligne voulue ; `-o jsonpath='{.items[0].spec.serviceAccountName}'` extrait ce seul champ du premier pod de la liste.

**Pourquoi :** les pods aussi ont une identité. On regarde ce que reçoit aujourd'hui un pod de l'API.

```bash
# Lister le dossier où Kubernetes dépose le jeton du pod
kubectl -n huiteo exec deployment/api -- ls /var/run/secrets/kubernetes.io/serviceaccount/
# Voir où se trouve le champ serviceAccountName dans le document complet des pods de l'API
kubectl -n huiteo get pod -l app=api -o yaml | grep serviceAccountName
# Afficher le ServiceAccount utilisé par le premier pod de l'API
kubectl -n huiteo get pod -l app=api -o jsonpath='{.items[0].spec.serviceAccountName}{"\n"}'
```

**Attendu :** `ca.crt`, `namespace`, `token` ; trois `serviceAccountName: default` ; puis `default`.

**Ce que ça montre :** chaque pod de l'API tourne sous `default` et porte un jeton dont il n'a pas l'usage : un attaquant qui prendrait la main sur l'API pourrait s'en servir contre l'API Kubernetes.

> **À savoir – `automountServiceAccountToken: false`** : posé sur un ServiceAccount, ce champ empêche le dépôt du jeton dans ses pods. L'API et le site de Huiteo n'appellent jamais l'API Kubernetes.

**Pourquoi :** on donne à l'API et au site leur propre identité, `api` et `front`, configurées pour ne pas recevoir de jeton. On lit d'abord le fichier fourni.

```bash
# Lire le manifeste des deux ServiceAccounts fourni par le TP
cat tp/10-securite/05-serviceaccounts.yaml
```

**Attendu :** 14 lignes : deux ServiceAccounts séparés par `---`.

**Ce que ça montre :** une identité par composant, chacune sans jeton monté.

> **À lire dans `05-serviceaccounts.yaml`** : le commentaire « aucun des deux n'a besoin de parler à l'API Kubernetes » ; deux `kind: ServiceAccount` (`name: api`, `name: front`) dans `namespace: huiteo` ; `automountServiceAccountToken: false` au premier niveau (un ServiceAccount n'a pas de `spec`).

```bash
# Copier le manifeste des deux ServiceAccounts dans les manifestes de Huiteo
cp tp/10-securite/05-serviceaccounts.yaml k8s/
# Créer les ServiceAccounts api et front (sans montage automatique du jeton)
kubectl apply -f k8s/05-serviceaccounts.yaml
```

**Attendu :** `serviceaccount/api created` et `serviceaccount/front created`.

**Ce que ça montre :** les identités existent avant que les Deployments les désignent ; sans elles, les nouveaux pods ne pourraient pas être créés.

Dans `k8s/20-api.yaml`, ajoutez `serviceAccountName: api` **au même niveau que `containers:`** (6 espaces), juste avant cette ligne : c'est un réglage du **gabarit de pod**. Dans `k8s/30-front.yaml`, `serviceAccountName: front`.

> **À savoir – `serviceAccountName` dans le gabarit** : le champ se place dans `spec.template.spec` ; modifier le gabarit recrée les pods avec la nouvelle identité.

**Pourquoi :** on relit les deux lignes ajoutées, on applique les Deployments modifiés ; les pods sont recréés avec leur nouvelle identité, et on vérifie que le jeton a disparu.

```bash
# Relire les lignes serviceAccountName ajoutées, avec leur numéro de ligne
grep -n serviceAccountName k8s/20-api.yaml k8s/30-front.yaml
# Appliquer les manifestes modifiés (API et site avec leur ServiceAccount)
kubectl apply -f k8s/
# Attendre que les nouveaux pods de l'API soient prêts
kubectl -n huiteo rollout status deployment api
# Relister le dossier du jeton dans un pod de l'API
kubectl -n huiteo exec deployment/api -- ls /var/run/secrets/kubernetes.io/serviceaccount/
```

**Attendu :** `k8s/20-api.yaml:29:      serviceAccountName: api` et `k8s/30-front.yaml:28:      serviceAccountName: front` ; `api` et `front` `configured` ; `successfully rolled out` ; puis `No such file or directory` (et `command terminated with exit code 2`).

**Ce que ça montre :** les nouveaux pods tournent sous `api` et ne reçoivent plus de jeton : il n'y a plus rien à voler pour atteindre l'API Kubernetes.

**Question 3** – Dans quel cas un pod a-t-il besoin d'un jeton et de droits RBAC ? Donnez un exemple tiré du lab.

## Partie C – Network Policies (25 min)

### C1. Aujourd'hui, tout le monde parle à tout le monde

> **À savoir – le pod « pirate »** : `kubectl run … --rm -i --restart=Never` lance un pod busybox jetable qui affiche sa sortie puis disparaît. `wget -T 3` tente de lire l'API, `nc -w 3 postgres 5432` d'ouvrir une connexion à la base ; `&&` n'affiche « base joignable » que si elle réussit. `api` et `postgres` sont les noms des Services.

**Pourquoi :** on rejoue l'audit : un pod quelconque, le « pirate », essaie de joindre l'API et la base.

```bash
# Lancer un pod jetable « pirate » qui appelle l'API puis tente une connexion à PostgreSQL
kubectl -n huiteo run pirate --rm -i --restart=Never --image=mirror.gcr.io/library/busybox:1.37 -- \
  sh -c 'wget -qO- -T 3 http://api:8000/api/info; echo; nc -w 3 postgres 5432 </dev/null && echo "base joignable"'
```

**Attendu :** le JSON de `/api/info` (`"version":"1.1"`), `base joignable`, puis `pod "pirate" deleted`.

**Ce que ça montre :** n'importe quel pod du namespace joint directement l'API et la base, sans passer par le site : c'est exactement la faille de l'audit.

### C2. Tout fermer

> **À savoir – NetworkPolicy** : un pare-feu entre pods. `podSelector` choisit les pods protégés (`{}` = tous), `policyTypes: ["Ingress"]` filtre leur trafic entrant, et les règles `ingress` disent qui peut entrer ; tout le reste est bloqué, et les autorisations s'additionnent. Sur le lab, c'est Calico, le plugin réseau, qui les applique.

> **À savoir – lire la sortie** : dans `get networkpolicy`, `POD-SELECTOR` vide = tous les pods. Le `curl` n'affiche que le code HTTP : `502` ou `504` = nginx n'obtient pas de réponse de l'API.

**Pourquoi :** avant d'appliquer un pare-feu, on lit ses règles.

```bash
# Lire les Network Policies fournies
cat tp/10-securite/securite/20-networkpolicies.yaml
```

**Attendu :** 28 lignes : deux NetworkPolicies séparées par `---`, puis un commentaire `TODO`.

**Ce que ça montre :** le fichier ferme tout et n'ouvre que le site ; rien n'ouvre encore l'API ni la base.

> **À lire dans `20-networkpolicies.yaml`** :
> - `kind: NetworkPolicy`, `namespace: huiteo` : une politique ne protège que les pods de son namespace.
> - `refus-par-defaut` : `podSelector: {}` et **aucune** ligne `ingress:` : rien n'entre nulle part.
> - `front-ouvert` : vise `tier: front` ; sa règle n'a que `ports` / `port: 8080`, sans `from` : tout le monde peut entrer, mais seulement sur 8080.
> - Le `TODO` annonce `api-depuis-front` et `postgres-depuis-api` (étape C3).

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

**Attendu :** `refus-par-defaut` et `front-ouvert` `created` ; `front-ouvert` (`tier=front`) et `refus-par-defaut` (sélecteur vide) ; puis `504` ou `502`.

**Ce que ça montre :** le site répond encore, mais il ne joint plus l'API : Calico applique bien les politiques, et une règle de sécurité trop large vient de provoquer une panne.

### C3. Ouvrir ce qui doit l'être

> **À savoir – ouvrir un chemin** : dans une règle `ingress`, `from` liste les sources autorisées (ici, les pods qui portent une étiquette donnée) et `ports` les ports autorisés. Les étiquettes `tier` du TP 08 servent de repère : `front` (site), `back` (API), `donnees` (base).

**Pourquoi :** les politiques choisissent les pods par leurs étiquettes : on vérifie dans les manifestes les étiquettes `tier` réellement posées sur les gabarits de pods.

```bash
# Retrouver les étiquettes tier des gabarits de la base, de l'API et du site
grep -n "tier:" k8s/10-postgres.yaml k8s/20-api.yaml k8s/30-front.yaml
```

**Attendu :** `k8s/10-postgres.yaml:19:        tier: donnees`, `k8s/20-api.yaml:26:        tier: back`, `k8s/30-front.yaml:25:        tier: front`.

**Ce que ça montre :** ce sont ces trois valeurs exactes que les nouvelles politiques doivent viser.

Ajoutez à la fin de `k8s/securite/20-networkpolicies.yaml`, à la place du commentaire `TODO` :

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

> **Rappel – sondes** (TP 08) : un pod dont la sonde de disponibilité échoue passe en `0/1` et ne reçoit plus de trafic. Dans le script du pirate, `||` n'exécute la suite que si la commande précédente a échoué.

**Pourquoi :** on relit les noms, étiquettes et ports du fichier complété, on applique les deux ouvertures, puis on vérifie les deux côtés : le service marche à nouveau, et le pirate reste dehors.

```bash
# Relire les noms, les étiquettes et les ports des quatre politiques
grep -n -E "name:|tier:|port:" k8s/securite/20-networkpolicies.yaml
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

**Attendu :** les quatre politiques avec leurs étiquettes et ports (8080, 8000, 5432) ; `api-depuis-front` et `postgres-depuis-api` `created` ; `5` ; pour le pirate, `API fermée` et `base fermée` ; depuis le site, `{"statut":"ok"}`.

**Ce que ça montre :** le chemin site → API → base fonctionne de nouveau, mais seulement lui : le pirate n'a ni `tier: front` ni `tier: back` et reste dehors, alors qu'un vrai pod du site passe.

**Question 4** – Les sondes du kubelet (`/readyz`, `pg_isready`) passent-elles encore ? Pourquoi ? Et la résolution DNS du pirate, qui sort vers CoreDNS ?

**Question 5** – Le pirate lance un pod avec l'étiquette `tier: front`. Que se passe-t-il ? Qu'est-ce qui l'en empêcherait ?

## Partie D – Durcir les conteneurs (20 min)

### D1. Pod Security Admission

> **À savoir – Pod Security Admission (PSA)** : l'API Server compare chaque nouveau pod à un niveau (`privileged`, `baseline`, `restricted`) fixé par des étiquettes `pod-security.kubernetes.io/<mode>=<niveau>` sur le namespace ; `enforce` refuse, `warn` avertit, `audit` journalise. `--dry-run=server` fait tout vérifier sans rien enregistrer.

**Pourquoi :** avant d'imposer un niveau de sécurité au namespace, on demande à Kubernetes, sans rien changer, quels pods actuels seraient refusés au niveau le plus strict.

```bash
# Simuler (dry-run côté serveur) le niveau restricted sur le namespace huiteo
kubectl label --dry-run=server --overwrite namespace huiteo pod-security.kubernetes.io/enforce=restricted
```

**Attendu :** des `Warning:` pour `api-…`, `front-…` et `postgres-0`, avec les raisons (`allowPrivilegeEscalation != false`, `unrestricted capabilities`, `runAsNonRoot != true`, `seccompProfile`) ; puis `namespace/huiteo labeled (server dry run)`.

**Ce que ça montre :** aucun pod de Huiteo ne passerait le niveau `restricted` aujourd'hui, et Kubernetes dit précisément quels réglages manquent ; rien n'a été modifié.

Ajoutez dans `k8s/00-namespace.yaml`, dans `labels:`, **au même niveau que `partie-de: huiteo`** (4 espaces) :

**Pourquoi :** on refuse tout pod en dessous du niveau `baseline`, et on avertit pour tout pod en dessous de `restricted`.

```yaml
    pod-security.kubernetes.io/enforce: baseline   # refuse les pods dangereux (privilégiés…)
    pod-security.kubernetes.io/warn: restricted    # avertit pour ce qui n'est pas « restricted »
```

**Pourquoi :** on relit le manifeste du namespace, puis on applique ces étiquettes au namespace.

```bash
# Relire le manifeste du namespace complété
cat k8s/00-namespace.yaml
# Appliquer les étiquettes Pod Security au namespace huiteo
kubectl apply -f k8s/00-namespace.yaml
```

**Attendu :** sous `labels:`, trois étiquettes alignées sur 4 espaces (`partie-de: huiteo` et les deux nouvelles) ; puis `namespace/huiteo configured`, parfois précédé d'avertissements.

**Ce que ça montre :** le namespace refuse désormais les pods dangereux et signale ceux qui ne sont pas `restricted` ; les pods déjà lancés continuent de tourner.

### D2. Le SecurityContext de l'API

> [!IMPORTANT]
> **Trois blocs à ajouter, à trois niveaux différents.** L'indentation dit à quel niveau appartient chaque bloc (2 espaces par niveau, jamais de tabulation) ; l'ordre des lignes à l'intérieur d'un niveau n'a pas d'importance.
>
> | Bloc | Où | Indentation |
> |---|---|---|
> | 1. `securityContext` du **pod** | **au même niveau que `containers:`** et `serviceAccountName:`, entre les deux | 6 espaces |
> | 2. `securityContext` du **conteneur** + `volumeMounts` | **au même niveau que `image:` et `resources:`**, dans le conteneur, juste avant `resources:` | 10 espaces |
> | 3. `volumes` | **au même niveau que `containers:`**, tout en bas du gabarit | 6 espaces |

**Bloc 1.** Dans `k8s/20-api.yaml`, **au même niveau que `containers:`** et `serviceAccountName: api` (6 espaces), entre les deux :

> **À savoir – SecurityContext du pod** : il règle les droits des processus, comme les options `docker run` du conteneur `front-durci` du TP 04. Au niveau du pod : `runAsNonRoot` refuse un conteneur root, `runAsUser` / `runAsGroup` fixent l'utilisateur (10001 = l'utilisateur `huiteo` de l'image de l'API), `seccompProfile: RuntimeDefault` filtre les appels système dangereux.

**Pourquoi :** tous les conteneurs du pod tournent sous un utilisateur non root précis, avec le filtre d'appels système par défaut.

```yaml
      securityContext:
        runAsNonRoot: true        # refuse de démarrer si l'image tourne en root
        runAsUser: 10001          # l'utilisateur huiteo de l'image de l'API
        runAsGroup: 10001
        seccompProfile:
          type: RuntimeDefault    # filtre d'appels système du runtime
```

**Bloc 2.** Dans le conteneur `api`, **au même niveau que `image:` et `resources:`** (10 espaces), juste avant `resources:` :

> **À savoir – SecurityContext du conteneur** : `allowPrivilegeEscalation: false` (= `--security-opt no-new-privileges`), `readOnlyRootFilesystem: true` (= `--read-only`) et `capabilities: drop: ["ALL"]` (= `--cap-drop ALL`) : pas de gain de privilèges, image en lecture seule, aucune capacité Linux.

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

**Bloc 3.** **Au même niveau que `containers:`** (6 espaces), tout en bas du gabarit :

> **Rappel – `emptyDir`** (TP 09) : un dossier vide lié à la vie du pod ; il joue le rôle du `--tmpfs /tmp` du TP 04.

**Pourquoi :** le volume `tmp` monté plus haut doit être déclaré ; un `emptyDir` suffit pour des fichiers temporaires.

```yaml
      volumes:
        - name: tmp
          emptyDir: {}
```

Le fichier de l'API doit maintenant ressembler à ceci (extrait, les lignes inchangées sont remplacées par `…`) :

```yaml
  template:
    metadata:
      …
    spec:
      serviceAccountName: api
      securityContext:                    # bloc 1 : niveau pod (6 espaces)
        runAsNonRoot: true
        runAsUser: 10001
        runAsGroup: 10001
        seccompProfile:
          type: RuntimeDefault
      containers:
        - name: api
          image: ghcr.io/iamatj/huiteo-api:1.1
          …                               # envFrom, env, ports, sondes : inchangés
          securityContext:                # bloc 2 : niveau conteneur (10 espaces)
            allowPrivilegeEscalation: false
            readOnlyRootFilesystem: true
            capabilities:
              drop: ["ALL"]
          volumeMounts:
            - name: tmp
              mountPath: /tmp
          resources:
            …
      volumes:                            # bloc 3 : niveau pod (6 espaces)
        - name: tmp
          emptyDir: {}
```

**Le site :** faites **les trois mêmes blocs, aux mêmes endroits**, dans `k8s/30-front.yaml`. Les blocs 2 et 3 sont identiques ; dans le bloc 1, mettez `runAsUser: 101` et `runAsGroup: 101` (l'utilisateur nginx de l'image : `app/front/Dockerfile` part de `nginx-unprivileged` et finit par `USER 101`).

Avant d'appliquer, faites vérifier les deux fichiers par l'API :

```bash
# Vérifier les deux fichiers sans rien changer (une erreur d'indentation apparaît ici)
kubectl apply -f k8s/20-api.yaml -f k8s/30-front.yaml --dry-run=server
```

**Attendu :** `deployment.apps/api configured (server dry run)` et `deployment.apps/front configured (server dry run)`, sans erreur. Une erreur `unknown field` ou `did not find expected key` désigne le bloc mal placé.

> **À savoir – `id` et `touch`** : `id` affiche l'utilisateur du processus ; `touch` crée un fichier vide, donc teste si un dossier est inscriptible. `/app` est le dossier du code de l'API.

**Pourquoi :** on relit les blocs ajoutés (une erreur d'indentation se voit ici), on applique le durcissement, puis on vérifie que l'API tourne bien en non root, ne peut plus écrire dans son code, peut encore écrire dans `/tmp`, et que le site fonctionne toujours.

```bash
# Relire les deux blocs securityContext de chaque fichier et les 6 lignes qui suivent
grep -n -A6 "securityContext:" k8s/20-api.yaml k8s/30-front.yaml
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

**Attendu :** deux blocs `securityContext:` par fichier (pod sur 6 espaces, conteneur sur 10) ; `api` et `front` `configured` puis `successfully rolled out` ; `uid=10001(huiteo)` et `touch: cannot touch '/app/pirate': Read-only file system` ; `/tmp inscriptible` ; `1.1` ; enfin un seul avertissement, pour `postgres-0`.

**Ce que ça montre :** l'API tourne en non root, ne peut plus modifier son code et n'écrit que dans `/tmp`, sans que le service soit touché ; l'API et le site passent maintenant `restricted`. Seule la base, dont l'image démarre en root pour préparer ses données, reste en défaut : c'est pourquoi le namespace reste en `baseline`.

**Question 6** – Pourquoi `readOnlyRootFilesystem` impose-t-il un volume sur `/tmp` ? Qu'apporte-t-il face à une faille dans l'API ?

## Fin du TP

> **Rappel – contexte courant** (TP 05) : `kubectl config use-context` change le contexte par défaut ; `kubernetes-admin@kubernetes` est celui d'administration.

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

**Attendu :** des `unchanged` (ou `configured`) ; 3 pods `api-…`, 2 `front-…` et `postgres-0`, tous `1/1 Running` ; `Switched to context "kubernetes-admin@kubernetes".` ; `05-serviceaccounts.yaml` et `securite/` (3 fichiers) dans `k8s/`.

**Ce que ça montre :** toute la sécurité (identités, rôles, politiques, durcissement) est décrite dans le dépôt et s'applique d'une commande, avec une application qui tourne. Depuis ce TP, `k8s/` a un sous-dossier : on applique avec `kubectl apply -R -f k8s/`.

## Questions de fin

7. Citez trois façons dont un `kubeconfig` d'administration finit entre de mauvaises mains, et la parade pour chacune.
8. RBAC, Network Policies, SecurityContext : contre quoi protège chacun ?

## Bonus

> **À savoir – `Egress`** : `policyTypes: ["Egress"]` filtre le trafic *sortant* des pods sélectionnés, avec des règles `egress` / `to`. CoreDNS, le DNS du cluster, tourne dans le namespace `kube-system`.

- Une NetworkPolicy en `Egress` qui interdit à l'API de sortir ailleurs que vers la base et CoreDNS (port 53 UDP/TCP vers `kube-system`).
- `kubectl auth can-i --list --as=system:serviceaccount:huiteo:default -n huiteo` : que peut faire le ServiceAccount par défaut ?
