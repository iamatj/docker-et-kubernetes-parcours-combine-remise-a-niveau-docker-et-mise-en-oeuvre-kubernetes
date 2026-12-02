# TP 10 – Sécuriser le cluster

| Durée | Branche | Correction |
|-------|---------|------------|
| 90 min (11h00 – 12h30) | `tp-10-securite` | `solutions/10-securite/` (`README.md` et `k8s/`) |

## L'incident

> Jeudi, 15h20. Un stagiaire, à qui on avait donné le `kubeconfig` d'administration « pour regarder », a supprimé le Deployment de l'API en voulant nettoyer son namespace de test. Le soir même, un audit montre qu'un pod quelconque du cluster pouvait se connecter directement à PostgreSQL. Léa : « Chacun ses droits, et la base ne parle qu'à l'API. »

## Objectifs

- Donner à chaque profil (développeur, opérateur, administratrice) les droits dont il a besoin, et pas plus : Role, ClusterRole, RoleBinding, ClusterRoleBinding.
- Utiliser une identité réelle, avec un jeton, et vérifier ses droits.
- Donner aux pods leur propre ServiceAccount, sans jeton inutile.
- Segmenter le trafic entre pods avec des Network Policies.
- Durcir les conteneurs avec un SecurityContext et Pod Security Admission.

## Point de départ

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

**Pourquoi :** les règles de sécurité deviennent des manifestes du dépôt, comme le reste de Huiteo : on les range dans un sous-dossier `k8s/securite/`.

```bash
# Créer le sous-dossier des manifestes de sécurité
mkdir -p k8s/securite
# Copier les identités et les rôles fournis dans ce sous-dossier
cp tp/10-securite/securite/00-equipe.yaml tp/10-securite/securite/10-rbac.yaml k8s/securite/
```

**Attendu :** aucune sortie ; `k8s/securite/` contient `00-equipe.yaml` et `10-rbac.yaml`.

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

**Pourquoi :** plutôt que de tester case par case, on demande la liste de tout ce que Karim peut faire dans `huiteo`.

```bash
# Lister tous les droits de karim dans le namespace huiteo
kubectl auth can-i --list -n huiteo --as=system:serviceaccount:equipe:karim
```

**Attendu :** un tableau `Resources / Non-Resource URLs / Resource Names / Verbs` où l'on retrouve `pods`, `pods/log`, `services`, `endpoints`, `configmaps`, `events` en `[get list watch]`, `deployments.apps`, `replicasets.apps`, `statefulsets.apps` en `[get list watch patch]`, plus les droits de découverte donnés à tout le monde (`selfsubjectaccessreviews…`, `/api`, `/version`…). Aucune ligne `secrets`.

### A4. Se connecter vraiment, avec un jeton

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

**Pourquoi :** les pods aussi ont une identité. On regarde ce que reçoit aujourd'hui un pod de l'API.

```bash
# Lister le dossier où Kubernetes dépose le jeton du pod
kubectl -n huiteo exec deployment/api -- ls /var/run/secrets/kubernetes.io/serviceaccount/
# Afficher le ServiceAccount utilisé par le premier pod de l'API
kubectl -n huiteo get pod -l app=api -o jsonpath='{.items[0].spec.serviceAccountName}{"\n"}'
```

**Attendu :** `ca.crt`, `namespace`, `token` ; puis `default`.

Chaque pod reçoit par défaut le jeton du ServiceAccount `default` de son namespace : un attaquant qui prend la main sur l'API pourrait l'utiliser contre l'API Kubernetes.

**Pourquoi :** on donne à l'API et au site leur propre identité, `api` et `front`, configurées pour ne pas recevoir de jeton.

```bash
# Copier le manifeste des deux ServiceAccounts dans les manifestes de Huiteo
cp tp/10-securite/05-serviceaccounts.yaml k8s/
# Créer les ServiceAccounts api et front (sans montage automatique du jeton)
kubectl apply -f k8s/05-serviceaccounts.yaml
```

**Attendu :** `serviceaccount/api created` et `serviceaccount/front created`.

Dans `k8s/20-api.yaml`, au niveau `spec` du **gabarit de pod** (juste au-dessus de `containers:`), ajoutez `serviceAccountName: api`. Dans `k8s/30-front.yaml`, `serviceAccountName: front`.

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

**Pourquoi :** on rejoue l'audit : un pod quelconque, le « pirate », essaie de joindre l'API et la base.

```bash
# Lancer un pod jetable « pirate » qui appelle l'API puis tente une connexion à PostgreSQL
kubectl -n huiteo run pirate --rm -i --restart=Never --image=mirror.gcr.io/library/busybox:1.37 -- \
  sh -c 'wget -qO- -T 3 http://api:8000/api/info; echo; nc -w 3 postgres 5432 </dev/null && echo "base joignable"'
```

**Attendu :** la réponse JSON de `/api/info` (`version` `1.1`, `hote`, `message`), puis `base joignable`, puis `pod "pirate" deleted`.

Le pod `pirate`, lancé par n'importe qui dans le namespace, joint l'API et la base.

### C2. Tout fermer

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

**Pourquoi :** le volume `tmp` monté plus haut doit être déclaré ; un `emptyDir` suffit pour des fichiers temporaires.

```yaml
      volumes:
        - name: tmp
          emptyDir: {}
```

Faites de même pour `k8s/30-front.yaml` avec `runAsUser: 101` et `runAsGroup: 101` (l'utilisateur nginx de l'image).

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

- Une NetworkPolicy en `Egress` qui interdit à l'API de sortir ailleurs que vers la base et CoreDNS (port 53 UDP/TCP vers `kube-system`).
- `kubectl auth can-i --list --as=system:serviceaccount:huiteo:default -n huiteo` : que peut faire le ServiceAccount par défaut ?
