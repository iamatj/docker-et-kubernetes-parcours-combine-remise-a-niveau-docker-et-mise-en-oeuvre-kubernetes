# TP 08 – Configuration, sondes et diagnostic

| Durée | Branche | Correction |
|-------|---------|------------|
| 75 min (15h30 – 16h45) | `tp-08-configuration` | `solutions/08-configuration/` (`README.md` et `k8s/`) |

## L'incident

> Mercredi, 14h. Un stagiaire a publié le dépôt de Huiteo en public sur GitHub par erreur, trois heures durant : le mot de passe de la base était dedans, en clair, dans deux fichiers. Le même jour, à 16h, la base tombe ; le site, lui, continue d'envoyer les visiteurs vers des API qui répondent « 500 ». Kubernetes ne voit rien : pour lui, les conteneurs tournent.

> **Où taper les commandes** : toutes les commandes se tapent dans le terminal de **`client`**. Quand une commande doit agir sur un autre nœud, elle commence par `ssh formation@<nœud>` : la commande entre apostrophes s'exécute là-bas, le résultat s'affiche ici, et vous restez sur `client`.

## Objectifs

- Organiser et filtrer les ressources avec des étiquettes (labels), des sélecteurs et des annotations.
- Sortir la configuration des images et des manifests : ConfigMap et Secret, et connaître les limites des Secrets.
- Dire à Kubernetes quand un pod est démarré, prêt, vivant : startup, readiness et liveness probes.
- Suivre une méthode de diagnostic sur des pods en erreur.

## Point de départ

> **À savoir – rappels du TP 07** : `10.10.0.201` est l'adresse externe que MetalLB a donnée au Service LoadBalancer `front-lb` : le site y répond sur le port 80, sans passer par l'adresse d'un nœud. `rollout status` suit la mise à jour d'un Deployment et rend la main quand tous ses pods sont à jour et prêts.

**Pourquoi :** vous repartez de la correction du TP 07, appliquée dans le cluster, pour que tout le monde ait le même état.

```bash
# Se placer dans le dépôt Huiteo
cd ~/huiteo
# Récupérer les branches à jour
git fetch
# Mettre de côté vos modifications du TP 07 (fichiers non suivis compris)
git stash -u
# Passer sur la branche de ce TP
git checkout tp-08-configuration
# Appliquer l'état de départ (correction du TP 07)
kubectl apply -f k8s/
# Attendre que l'API soit à jour et prête
kubectl -n huiteo rollout status deployment api
# Vérifier que le site répond sur l'adresse du LoadBalancer
curl -s http://10.10.0.201/api/info
```

**Attendu :** `rollout status` se termine par `deployment "api" successfully rolled out`, et le `curl` renvoie un JSON du type `{"hote":"api-…","message":"Bienvenue sur Huiteo","version":"1.1"}`.

`k8s/` contient la correction du TP 07 (API 1.1, stratégie sans indisponibilité, LoadBalancer).

## Partie A – Étiquettes, sélecteurs, annotations (12 min)

### A1. Filtrer

> **À savoir – étiquettes et sélecteurs** : une étiquette (label) est une paire `clé=valeur` posée sur un objet, par exemple `app=api` sur chaque pod de l'API. Un sélecteur est un filtre sur ces étiquettes : c'est ainsi qu'un Service trouve ses pods et qu'un ReplicaSet compte les siens. Dans kubectl : `--show-labels` ajoute une colonne `LABELS` avec toutes les étiquettes ; `-l app=api` garde les objets dont l'étiquette vaut exactement cette valeur ; `-l 'app in (api,front)'` accepte plusieurs valeurs (les apostrophes protègent les parenthèses du shell) ; `-L app` affiche la valeur de l'étiquette `app` dans une colonne `APP`. L'étiquette `pod-template-hash` est ajoutée par le Deployment pour distinguer les pods de ses différents ReplicaSets.

> **À savoir – `-A` et CoreDNS** : `-A` (TP 05) cherche dans tous les namespaces, et la sortie gagne une colonne `NAMESPACE`. CoreDNS est le serveur DNS interne du cluster : il traduit les noms de Services (`api`, `postgres`) en adresses. Ses pods tournent dans le namespace système `kube-system` et portent l'étiquette `k8s-app=kube-dns` (nom historique).

**Pourquoi :** dans Kubernetes, tout se retrouve par étiquettes : un Service trouve ses pods, un Deployment compte les siens, et vous filtrez vos commandes de la même façon.

```bash
# Lister les pods de Huiteo avec toutes leurs étiquettes
kubectl -n huiteo get pods --show-labels
# Ne garder que les pods dont l'étiquette app vaut api
kubectl -n huiteo get pods -l app=api
# Garder les pods api ou front, et afficher l'étiquette app dans une colonne
kubectl -n huiteo get pods -l 'app in (api,front)' -L app
# Chercher dans tous les namespaces les pods du DNS du cluster
kubectl get pods -A -l k8s-app=kube-dns
```

**Attendu :** la première commande ajoute une colonne `LABELS` (`app=api,pod-template-hash=…`) ; la deuxième ne montre que les 3 pods `api-…` ; la troisième montre les 3 pods `api` et les 2 pods `front`, avec une colonne `APP` ; la dernière montre 2 pods `coredns-…` dans `kube-system`.

### A2. Ajouter des étiquettes dans les fichiers

> **À savoir – gabarit de pod et `selector`** : dans un Deployment, `spec.template` est le **gabarit**, le modèle de chaque pod (étiquettes, conteneurs) ; `spec.selector` dit quelles étiquettes le Deployment reconnaît comme « ses » pods. Le `selector` est **immuable** : il ne peut plus changer après la création. Ajouter une étiquette au gabarit change le gabarit : c'est une nouvelle révision, et les pods sont remplacés par une mise à jour progressive (TP 07).

Dans le **gabarit de pod** (`spec.template.metadata.labels`, pas le `selector`) de chaque Deployment, ajoutez :

| Fichier | Étiquettes à ajouter sous `app: …` |
|---------|------------------------------------|
| `k8s/10-postgres.yaml` | `tier: donnees` et `partie-de: huiteo` |
| `k8s/20-api.yaml` | `tier: back` et `partie-de: huiteo` |
| `k8s/30-front.yaml` | `tier: front` et `partie-de: huiteo` |

Ne touchez pas au `selector` : il est immuable, `kubectl apply` refuserait la modification. Les étiquettes `tier` serviront aux Network Policies du TP 10.

**Pourquoi :** les étiquettes écrites dans le fichier sont posées sur chaque nouveau pod ; changer le gabarit relance les pods des trois Deployments.

```bash
# Appliquer les trois fichiers modifiés
kubectl apply -f k8s/
# Attendre la fin de la mise à jour de l'API
kubectl -n huiteo rollout status deployment api
# Afficher l'étiquette tier de chaque pod dans une colonne
kubectl -n huiteo get pods -L tier
```

**Attendu :** `deployment.apps/postgres configured`, `deployment.apps/api configured`, `deployment.apps/front configured` ; puis chaque pod a une colonne `TIER` remplie : `back` pour `api-…`, `front` pour `front-…`, `donnees` pour `postgres-…`. Les pods sont récents (âge de quelques secondes ou minutes).

### A3. Mettre un pod en quarantaine

> **À savoir – variable shell et `jsonpath` sur une liste** : `POD=$(commande)` exécute la commande et range ce qu'elle affiche dans la variable `POD` ; `$POD` réutilise ensuite cette valeur. `-o jsonpath='{.items[0].metadata.name}'` lit la liste renvoyée par `get` (`items`), prend le premier élément (`[0]` : on compte à partir de 0) et n'en affiche que le nom.

> **À savoir – `kubectl label` et Endpoints** : `kubectl label pod <pod> app=quarantaine --overwrite` change une étiquette d'un objet qui tourne ; `--overwrite` est obligatoire quand l'étiquette existe déjà. Un pod qui perd `app=api` n'est plus compté par le ReplicaSet (qui en crée un autre pour revenir à 3) ni choisi par le Service. L'objet **Endpoints** (TP 06) porte le nom du Service et liste les adresses des pods prêts qui reçoivent son trafic ; `{.subsets[0].addresses[*].targetRef.name}` en extrait le nom du pod derrière chaque adresse. L'avertissement `v1 Endpoints is deprecated` signale que Kubernetes le remplace peu à peu par les EndpointSlices : l'objet fonctionne toujours.

**Pourquoi :** retirer un pod suspect du trafic sans le tuer, pour l'examiner : il suffit de changer l'étiquette qu'utilisent le Service et le ReplicaSet.

```bash
# Mémoriser dans la variable POD le nom du premier pod de l'API
POD=$(kubectl -n huiteo get pods -l app=api -o jsonpath='{.items[0].metadata.name}')
# Remplacer son étiquette app=api par app=quarantaine
kubectl -n huiteo label pod $POD app=quarantaine --overwrite
# Afficher l'étiquette app de chaque pod
kubectl -n huiteo get pods -L app
# Afficher les noms des pods qui reçoivent le trafic du Service api
kubectl -n huiteo get endpoints api -o jsonpath='{.subsets[0].addresses[*].targetRef.name}{"\n"}'
```

**Attendu :** `pod/api-… labeled` ; dans la liste, le pod mis en quarantaine a `APP quarantaine`, et un nouveau pod `api-…` (âge de quelques secondes) est apparu ; la dernière commande affiche trois noms de pods, dont **pas** celui de `$POD` (kubectl peut aussi afficher l'avertissement `Warning: v1 Endpoints is deprecated…` : il est sans conséquence).

Le pod `$POD` tourne toujours, mais il n'est plus dans les endpoints du Service, et le ReplicaSet a créé un remplaçant. On peut maintenant l'examiner tranquillement (`logs`, `exec`), puis le supprimer :

> **À savoir – pod sans propriétaire** : un pod créé par un ReplicaSet a ce ReplicaSet pour propriétaire, qui le recrée s'il disparaît. Le pod en quarantaine n'a plus l'étiquette attendue : le ReplicaSet l'a relâché, il n'a plus de propriétaire, et `kubectl delete pod` le supprime pour de bon.

**Pourquoi :** une fois l'enquête finie, le pod en quarantaine ne sert plus à rien ; plus aucun contrôleur ne le gère, il faut le supprimer soi-même.

```bash
# Supprimer le pod mis en quarantaine
kubectl -n huiteo delete pod $POD
```

**Attendu :** `pod "api-…" deleted` ; il reste 3 pods `api`.

### A4. Une annotation

> **À savoir – `kubectl annotate`** : rappel du TP 07 : une annotation décrit un objet, sans servir à le sélectionner. `kubectl annotate <type> <nom> clé=valeur` en pose une sur un objet qui tourne ; le préfixe `huiteo.lab/` joue le rôle d'un espace de noms, pour éviter les collisions avec les annotations d'autres outils. Kubernetes et kubectl posent aussi les leurs : `deployment.kubernetes.io/revision` (numéro de la révision en cours) et `kubectl.kubernetes.io/last-applied-configuration` (copie du dernier fichier appliqué). `| jq` sans filtre met simplement le JSON en forme.

**Pourquoi :** une annotation décrit un objet (ici, qui en est responsable) sans servir à le sélectionner.

```bash
# Ajouter au Deployment api l'annotation du responsable
kubectl -n huiteo annotate deployment api huiteo.lab/responsable="Karim Benali"
# Afficher toutes les annotations du Deployment, mises en forme par jq
kubectl -n huiteo get deployment api -o jsonpath='{.metadata.annotations}' | jq
```

**Attendu :** `deployment.apps/api annotated`, puis un JSON qui contient au moins `"huiteo.lab/responsable": "Karim Benali"`, `"kubernetes.io/change-cause": "API 1.1 : rolling update sans indisponibilité"` et `"deployment.kubernetes.io/revision": "…"`.

**Question 1** – Quelle différence entre une étiquette et une annotation ? Pourquoi la quarantaine marche-t-elle ?

Reportez l'annotation dans `k8s/20-api.yaml` (`metadata.annotations`, à côté de `kubernetes.io/change-cause`), sinon elle n'existe que dans le cluster.

## Partie B – ConfigMap et Secret (23 min)

### B1. La ConfigMap

> **À savoir – ConfigMap** : une ConfigMap est un objet Kubernetes qui ne contient que de la configuration non sensible, sous forme de paires clé → valeur dans sa section `data`. Les pods la lisent en variables d'environnement ou en fichiers : on change la configuration sans reconstruire l'image ni réécrire le Deployment. `describe configmap` affiche chaque clé, une ligne `----`, puis sa valeur.

**Pourquoi :** le message d'accueil et l'adresse de la base ne doivent plus être écrits en dur dans le Deployment : on les range dans une ConfigMap, un objet qui ne contient que de la configuration.

```bash
# Copier le squelette de ConfigMap fourni dans le dossier des manifests
cp tp/08-configuration/01-configmap.yaml k8s/
```

**Attendu :** rien ne s'affiche ; `k8s/01-configmap.yaml` existe.

Remplacez le `TODO` de `MESSAGE_ACCUEIL` par `Rendez-vous de décembre : réservez votre créneau !`, puis :

**Pourquoi :** créer la ConfigMap dans le cluster et relire son contenu.

```bash
# Créer la ConfigMap huiteo-config
kubectl apply -f k8s/01-configmap.yaml
# Afficher son contenu clé par clé
kubectl -n huiteo describe configmap huiteo-config
```

**Attendu :** `configmap/huiteo-config created`, puis une section `Data` avec trois clés : `DB_HOST` (`postgres`), `DB_NAME` (`huiteo`) et `MESSAGE_ACCUEIL` (`Rendez-vous de décembre : réservez votre créneau !`).

### B2. Le Secret

> **À savoir – Secret et base64** : un Secret ressemble à une ConfigMap, mais il est prévu pour les données sensibles : on peut en restreindre la lecture (droits RBAC, TP 10). Ses valeurs sont stockées **encodées en base64**, une simple transcription en caractères lisibles, **pas un chiffrement** : `base64 -d` les décode. `generic` est le type de Secret clé/valeur ; `--from-literal=CLÉ=valeur` fournit chaque clé.

> **À savoir – `--dry-run=client -o yaml`, `>` et `\`** : `--dry-run=client` fabrique l'objet sans l'envoyer au cluster (TP 06), `-o yaml` l'affiche en YAML et `> k8s/02-secret.yaml` écrit ce texte dans le fichier au lieu de l'écran. Le `\` en fin de ligne continue la même commande sur la ligne suivante. `; echo` ajoute un retour à la ligne, pour que l'invite ne se colle pas au mot de passe décodé.

**Pourquoi :** le mot de passe de la base va dans un Secret, un objet à part dont l'accès peut être restreint ; on génère son fichier avec kubectl plutôt que de l'écrire à la main.

```bash
# Générer le manifeste du Secret huiteo-db sans le créer, et l'écrire dans k8s/02-secret.yaml
kubectl -n huiteo create secret generic huiteo-db \
  --from-literal=DB_USER=huiteo --from-literal=DB_PASSWORD=Neige-2026 \
  --dry-run=client -o yaml > k8s/02-secret.yaml
# Relire le fichier généré
cat k8s/02-secret.yaml
# Créer le Secret dans le cluster
kubectl apply -f k8s/02-secret.yaml
# Relire le mot de passe stocké, et le décoder
kubectl -n huiteo get secret huiteo-db -o jsonpath='{.data.DB_PASSWORD}' | base64 -d; echo
```

**Attendu :** le fichier contient `kind: Secret`, `name: huiteo-db`, `namespace: huiteo` et une section `data` avec `DB_PASSWORD: TmVpZ2UtMjAyNg==` et `DB_USER: aHVpdGVv` ; `apply` affiche `secret/huiteo-db created` ; la dernière commande affiche `Neige-2026` en clair.

**Question 2** – Le mot de passe est-il chiffré dans `k8s/02-secret.yaml` ? Qui peut le lire dans le cluster ? Ce fichier devrait-il être dans Git ?

### B3. Les utiliser

Dans `k8s/20-api.yaml`, remplacez tout le bloc `env:` du conteneur par :

> **À savoir – variables d'environnement** : une variable d'environnement est une paire `NOM=valeur` que le système donne à un processus quand il démarre ; l'API de Huiteo y lit sa configuration (`DB_HOST`, `DB_PASSWORD`…). Dans un manifest, `env` les écrit une par une, et `envFrom` les importe d'un coup depuis une ConfigMap (`configMapRef`) ou un Secret (`secretRef`).

**Pourquoi :** `envFrom` transforme **toutes** les clés de la ConfigMap et du Secret en variables d'environnement du conteneur, avec le même nom ; c'est exactement ce qu'attend l'API (`DB_HOST`, `DB_NAME`, `MESSAGE_ACCUEIL`, `DB_USER`, `DB_PASSWORD`).

```yaml
          envFrom:
            - configMapRef:
                name: huiteo-config   # toutes les clés de la ConfigMap
            - secretRef:
                name: huiteo-db       # toutes les clés du Secret
```

Dans `k8s/10-postgres.yaml`, remplacez le bloc `env:` par :

> **À savoir – `valueFrom`** : dans `env`, `name` est le nom de la variable vue par le conteneur, et `valueFrom` dit d'où vient sa valeur : `configMapKeyRef` (une clé d'une ConfigMap) ou `secretKeyRef` (une clé d'un Secret), avec `name` = l'objet lu et `key` = la clé lue. C'est ce qui permet de renommer une clé.

**Pourquoi :** l'image PostgreSQL attend d'autres noms (`POSTGRES_*`) ; avec `env` et `valueFrom`, on prend les clés une par une et on leur donne le nom voulu.

```yaml
          env:
            - name: POSTGRES_DB         # nom vu par le conteneur
              valueFrom:
                configMapKeyRef:
                  name: huiteo-config   # objet lu
                  key: DB_NAME          # clé lue
            - name: POSTGRES_USER
              valueFrom:
                secretKeyRef:
                  name: huiteo-db
                  key: DB_USER
            - name: POSTGRES_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: huiteo-db
                  key: DB_PASSWORD
```

> **À savoir – `grep -rn` et `emptyDir`** : `grep -rn "texte" k8s/` cherche le texte dans tous les fichiers du dossier (`-r` : récursif) et affiche, pour chaque résultat, le fichier et le numéro de ligne (`-n`). PostgreSQL range ses données dans un volume `emptyDir` : un dossier temporaire qui naît et disparaît avec le pod (voir la note plus bas).

**Pourquoi :** vérifier que le mot de passe a disparu des fichiers, appliquer, puis contrôler que l'API lit bien le message de la ConfigMap.

```bash
# Chercher le mot de passe en clair dans k8s/ : rien ne doit s'afficher (dans 02-secret.yaml, il est encodé en base64)
grep -rn "Neige-2026" k8s/
# Appliquer tous les fichiers
kubectl apply -f k8s/
# Attendre le redémarrage de la base
kubectl -n huiteo rollout status deployment postgres
# Attendre la mise à jour de l'API
kubectl -n huiteo rollout status deployment api
# Lire le message d'accueil renvoyé par l'API
curl -s http://10.10.0.201/api/info | jq -r .message
```

**Attendu :** le `grep` n'affiche rien ; `apply` affiche `configured` pour `postgres` et `api` (et `unchanged` pour le reste) ; les deux `rollout status` se terminent par `successfully rolled out` ; le `curl` affiche `Rendez-vous de décembre : réservez votre créneau !`.

> PostgreSQL a redémarré (son gabarit a changé) : la base est repartie vide, à cause de l'`emptyDir`. C'est l'incident du TP 09 ; ici, l'API recrée les tables toute seule.

### B4. Changer la configuration

Changez le message dans `k8s/01-configmap.yaml` (par exemple `Derniers créneaux avant le 31 décembre !`), puis :

> **À savoir – `kubectl rollout restart`** : `rollout restart deployment api` remplace tous les pods de l'API par des pods neufs, sans changer d'image : kubectl ajoute au gabarit une annotation horodatée (`kubectl.kubernetes.io/restartedAt`), ce qui déclenche une mise à jour progressive, avec la stratégie du TP 07. Le message `deployment.apps/api restarted` confirme la demande.

**Pourquoi :** vérifier quand un changement de ConfigMap arrive réellement dans l'API.

```bash
# Mettre à jour la ConfigMap dans le cluster
kubectl apply -f k8s/01-configmap.yaml
# Relire le message : c'est encore l'ancien
curl -s http://10.10.0.201/api/info | jq -r .message
# Relancer progressivement tous les pods de l'API
kubectl -n huiteo rollout restart deployment api
# Attendre la fin du redémarrage
kubectl -n huiteo rollout status deployment api
# Relire le message : c'est maintenant le nouveau
curl -s http://10.10.0.201/api/info | jq -r .message
```

**Attendu :** `configmap/huiteo-config configured` ; le premier `curl` affiche **encore** `Rendez-vous de décembre : réservez votre créneau !` ; `deployment.apps/api restarted` puis `successfully rolled out` ; le second `curl` affiche le nouveau message (`Derniers créneaux avant le 31 décembre !`).

**Question 3** – Pourquoi le message n'a-t-il changé qu'après le `rollout restart` ? Citez une façon de faire en sorte que ce soit automatique.

## Partie C – Les sondes (20 min)

### C1. Un démarrage lent sans startupProbe

Dans `k8s/20-api.yaml`, sous `envFrom` (même indentation), ajoutez une variable qui simule un démarrage de 40 s, et deux sondes sous `ports` :

> **À savoir – `DELAI_DEMARRAGE`** : une variable propre à l'API de Huiteo, pas à Kubernetes, prévue pour la formation : l'API attend ce nombre de secondes avant de démarrer vraiment. On l'ajoute dans un bloc `env`, à côté d'`envFrom` : les deux se cumulent.

**Pourquoi :** `DELAI_DEMARRAGE` fait attendre l'API 40 s avant d'écouter, comme une application lente à démarrer.

```yaml
          env:
            - name: DELAI_DEMARRAGE
              value: "40"   # l'API attend 40 s avant d'écouter
```

> **À savoir – les sondes (probes)** : une sonde est un test que le **kubelet** (l'agent Kubernetes de chaque nœud) fait régulièrement sur un conteneur. `httpGet` : il appelle ce chemin sur ce port ; un code de 200 à 399 compte comme un succès. `periodSeconds` = intervalle entre deux tests ; `failureThreshold` = nombre d'échecs consécutifs avant d'agir. L'API de Huiteo offre deux chemins : `/healthz` répond dès que l'API tourne, `/readyz` vérifie en plus que la base répond (sinon `503`).

**Pourquoi :** la readinessProbe dit au Service quand envoyer du trafic au pod ; la livenessProbe dit au kubelet quand redémarrer le conteneur.

```yaml
          readinessProbe:
            httpGet:
              path: /readyz       # répond 200 seulement si la base répond (SELECT 1)
              port: 8000
            periodSeconds: 5      # un test toutes les 5 s
            failureThreshold: 2   # 2 échecs de suite : le pod sort du Service
          livenessProbe:
            httpGet:
              path: /healthz      # répond 200 dès que l'API tourne, sans toucher la base
              port: 8000
            periodSeconds: 5
            failureThreshold: 3   # 3 échecs de suite (15 s) : le conteneur est redémarré
```

> **À savoir – `RESTARTS`, `CrashLoopBackOff` et événements** : `RESTARTS` compte les redémarrages du conteneur à l'intérieur du même pod (`3 (5s ago)` : 3 fois, la dernière il y a 5 s) ; `READY 0/1` = le conteneur n'est pas prêt. Quand un conteneur redémarre en boucle, le kubelet espace les relances et le pod affiche `CrashLoopBackOff`. Dans les `Events` de `describe`, `Liveness probe failed` signale un échec de sonde et `Killing` l'arrêt du conteneur ; `head -3` ne garde que les 3 premières lignes.

**Pourquoi :** observer ce que fait une livenessProbe sur une application qui met plus de temps à démarrer qu'elle n'en tolère.

```bash
# Appliquer le fichier : un nouveau pod démarre avec le délai de 40 s et les deux sondes
kubectl apply -f k8s/20-api.yaml
# Laisser une minute à Kubernetes
sleep 60
# Regarder l'état des pods de l'API
kubectl -n huiteo get pods -l app=api
# Chercher dans les événements les échecs de la liveness et les redémarrages, sans doublons
kubectl -n huiteo describe pods -l app=api | grep -E 'Liveness probe failed|Killing' | sort -u | head -3
```

**Attendu :** trois pods `1/1 Running` (les anciens) et un nouveau en `0/1`, `Running` ou `CrashLoopBackOff`, avec un `RESTARTS` de 1 ou plus ; dans les événements, des lignes `Liveness probe failed: Get "http://…:8000/healthz": dial tcp …: connect: connection refused` et `Killing … Container api failed liveness probe, will be restarted`.

Le nouveau pod redémarre en boucle (`RESTARTS` augmente) : la liveness probe le tue au bout de 15 s, avant la fin de son démarrage de 40 s. Les anciens pods tournent toujours (`maxUnavailable: 0`).

### C2. La startupProbe

Ajoutez, avant la `readinessProbe` :

> **À savoir – startupProbe** : une troisième sonde, réservée au démarrage. Elle se règle comme les deux autres (`httpGet`, `periodSeconds`, `failureThreshold`) ; si elle échoue `failureThreshold` fois de suite, le conteneur est redémarré. Elle laisse donc au plus `periodSeconds × failureThreshold` secondes pour démarrer.

**Pourquoi :** la startupProbe laisse le temps de démarrer : tant qu'elle n'a pas réussi, la liveness et la readiness ne sont pas testées.

```yaml
          startupProbe:
            httpGet:
              path: /healthz
              port: 8000
            periodSeconds: 2      # un test toutes les 2 s
            failureThreshold: 30  # jusqu'à 30 échecs : 60 s pour démarrer
```

**Pourquoi :** vérifier que, avec la startupProbe, le pod lent démarre sans être tué.

```bash
# Appliquer le fichier avec la startupProbe
kubectl apply -f k8s/20-api.yaml
# Suivre la mise à jour jusqu'au bout (2 à 3 minutes)
kubectl -n huiteo rollout status deployment api
```

**Attendu :** `deployment.apps/api configured`, puis des lignes `Waiting for deployment "api" rollout to finish: …` pendant 2 à 3 minutes, et enfin `deployment "api" successfully rolled out`. `kubectl -n huiteo get pods -l app=api` montre 3 pods `1/1 Running` avec `RESTARTS 0`.

Chaque nouveau pod met environ 45 s à devenir prêt, sans redémarrer. **Question 4** – Que fait chacune des trois sondes, et que se passe-t-il quand elle échoue ?

Remettez `DELAI_DEMARRAGE` à `"5"`, puis `kubectl apply -f k8s/20-api.yaml`.

Ajoutez au site (`k8s/30-front.yaml`, sous `ports`) une readinessProbe et une livenessProbe `httpGet` sur `/healthz`, port `8080`, `periodSeconds: 5` et `10`, puis `kubectl apply -f k8s/30-front.yaml`.

### C3. Une mise à jour sans aucune erreur

> **À savoir – rappel de la « sonde » du TP 07** : `sonde` et `bilan` sont les deux fonctions bash du TP 07 (une boucle de `curl` lancée en arrière-plan avec `&`, puis l'arrêt avec `kill %1` et le comptage des codes HTTP avec `sort | uniq -c`), réécrites sur une ligne chacune. Ce client de mesure n'a rien à voir avec les sondes Kubernetes de cette partie. `rollout restart` (B4) joue le rôle d'une livraison.

**Pourquoi :** refaire la mesure du TP 07, cette fois avec des sondes : le Service n'envoie plus de trafic à un pod qui n'est pas prêt. La sonde (la boucle de `curl`) vise maintenant l'adresse du LoadBalancer.

```bash
# Définir « sonde » : une boucle de curl en arrière-plan sur 10.10.0.201 qui note chaque code HTTP
sonde() { : > /tmp/sonde.log; while true; do curl -s -m 2 -o /dev/null -w "%{http_code}\n" http://10.10.0.201/api/info; sleep 0.2; done >> /tmp/sonde.log & }
# Définir « bilan » : arrêter la boucle et compter les codes
bilan() { kill %1 2>/dev/null; sleep 0.5; sort /tmp/sonde.log | uniq -c; }
# Lancer la mesure
sonde
# Relancer progressivement les pods de l'API, comme pour une livraison
kubectl -n huiteo rollout restart deployment api
# Suivre la mise à jour jusqu'au bout
kubectl -n huiteo rollout status deployment api
# Arrêter la mesure et compter
sleep 3; bilan
```

**Attendu :** `deployment.apps/api restarted`, puis `deployment "api" successfully rolled out`, et un bilan d'une seule ligne du type `    310 200`. Uniquement des `200`, contrairement au TP 07.

### C4. Une configuration fausse, sans panne visible

> **À savoir – `kubectl set env`** : `kubectl set env deployment/api DB_HOST=postgres-ancien` ajoute ou modifie une variable dans le bloc `env` du gabarit, directement dans le cluster (commande impérative, comme `set image` au TP 07). Une variable de `env` l'emporte sur la même clé venue d'`envFrom`. Le gabarit change : nouvelle révision, nouvelle mise à jour progressive. Dans `STATUS`, `Error` = le conteneur s'est arrêté en erreur.

**Pourquoi :** rejouer une livraison avec une erreur de configuration (une mauvaise adresse de base) et voir ce que voient les clients.

```bash
# Lancer la mesure
sonde
# Donner à l'API une adresse de base qui n'existe pas (déclenche une mise à jour)
kubectl -n huiteo set env deployment/api DB_HOST=postgres-ancien
# Laisser 45 secondes au nouveau pod
sleep 45
# Regarder l'état des pods de l'API
kubectl -n huiteo get pods -l app=api
# Arrêter la mesure et compter
bilan
```

**Attendu :** `deployment.apps/api env updated` ; trois pods `1/1 Running` (les anciens) et un nouveau en `0/1`, `Error` ou `CrashLoopBackOff`, avec des `RESTARTS` ; le bilan ne montre que des `200`.

Le site marche toujours (que des `200`). **Ne vous fiez pas qu'au navigateur** : la livraison est-elle allée au bout ?

> **À savoir – `--timeout` et `logs` sur plusieurs pods** : `--timeout=10s` (TP 07) fait abandonner l'attente de `rollout status` au bout de 10 s, sans annuler la mise à jour. `kubectl logs -l app=api` lit les journaux de tous les pods qui portent l'étiquette ; `--tail 2` = seulement les 2 dernières lignes de chacun ; `--prefix` met devant chaque ligne `[pod/<pod>/<conteneur>]`. `grep -i` cherche sans tenir compte des majuscules, `head -2` garde les 2 premières lignes.

**Pourquoi :** vérifier la livraison du point de vue de Kubernetes et lire ce que dit l'application, puis revenir en arrière.

```bash
# Demander si la mise à jour est terminée, en n'attendant que 10 secondes
kubectl -n huiteo rollout status deployment api --timeout=10s
# Lire les 2 dernières lignes de log de chaque pod de l'API et chercher les erreurs de connexion à la base
kubectl -n huiteo logs -l app=api --tail 2 --prefix | grep -i injoignable | head -2
# Revenir à la révision précédente (DB_HOST correct)
kubectl -n huiteo rollout undo deployment api
# Attendre la fin du retour arrière
kubectl -n huiteo rollout status deployment api
```

**Attendu :** `Waiting for deployment "api" rollout to finish: 1 out of 3 new replicas have been updated...` puis `error: timed out waiting for the condition` ; une ou deux lignes de log préfixées par `[pod/api-…/api]` contenant `base injoignable (essai 3/3)` ; `deployment.apps/api rolled back` puis `deployment "api" successfully rolled out`.

**Question 5** – Pourquoi le site a-t-il continué à marcher ? Qu'aurait-il fallu pour que l'équipe soit prévenue ?

## Partie D – Diagnostiquer (20 min)

> **À savoir – le script de pannes et les statuts à reconnaître** : `bash tp/08-configuration/pannes.sh` exécute un script fourni, qui supprime puis recrée le namespace `diagnostic` et y installe quatre applications cassées exprès ; tout reste à part de `huiteo`. Statuts : `ErrImagePull` / `ImagePullBackOff` = image introuvable (TP 07) ; `CreateContainerConfigError` = le conteneur ne peut pas être créé, car une ConfigMap, un Secret ou une clé qu'il demande est introuvable ; `Error` / `CrashLoopBackOff` = l'application s'arrête, et redémarre en boucle.

**Pourquoi :** le script crée un namespace `diagnostic` avec quatre applications cassées volontairement ; vous les réparez en suivant une méthode.

```bash
# Créer le namespace diagnostic et ses quatre applications en panne (relançable)
bash tp/08-configuration/pannes.sh
# Voir l'état de leurs pods
kubectl -n diagnostic get pods
```

**Attendu :** `Namespace « diagnostic » prêt : 4 applications (agenda, rappels, vitrine, statistiques).`, puis cinq pods : `agenda-…` en `ErrImagePull` ou `ImagePullBackOff`, `rappels-…` en `CreateContainerConfigError`, deux `vitrine-…` en `1/1 Running`, `statistiques-…` en `Error` ou `CrashLoopBackOff`.

> **À savoir – les commandes de la méthode** : `-o wide` (TP 05) ajoute le nœud et l'IP de chaque pod. Dans `describe pod`, `State` est l'état actuel du conteneur, `Last State` son état avant le dernier redémarrage (avec `Reason` et `Exit Code`), et `Events` la liste de ce qui lui est arrivé. `logs --previous` lit le journal du conteneur **précédent**, celui qui vient de s'arrêter. `get events --sort-by=.lastTimestamp` liste les événements du namespace, triés par date. `get endpoints` montre, pour chaque Service, les adresses des pods qui reçoivent son trafic : `ENDPOINTS` à `<none>` = un Service sans pod derrière.

Quatre applications sont en panne : `agenda`, `rappels`, `vitrine`, `statistiques`. Pour chacune, suivez la méthode, dans cet ordre, et arrêtez-vous dès que vous avez la cause :

Si le temps manque, traitez au moins deux pannes, en commençant par `agenda` et `vitrine` : la correction détaille les quatre.

| Étape | Commande | Ce qu'on cherche |
|-------|----------|------------------|
| 1. État | `kubectl -n diagnostic get pods -o wide` | `STATUS`, `READY`, `RESTARTS` |
| 2. Détail | `kubectl -n diagnostic describe pod <pod>` | la section `Events` en bas, `State` / `Last State`, `Reason` |
| 3. Logs | `kubectl -n diagnostic logs <pod>` (et `--previous` après un redémarrage) | le message d'erreur de l'application |
| 4. Événements | `kubectl -n diagnostic get events --sort-by=.lastTimestamp` | ce qui s'est passé, dans l'ordre |
| 5. Réseau | `kubectl -n diagnostic get endpoints`, puis un `wget` depuis un pod jetable | un Service sans pod derrière |

Pour la vitrine, testez le Service depuis un pod jetable :

> **À savoir – le pod jetable** : `kubectl run test --image=…busybox:1.37` crée un pod unique nommé `test` (busybox : une petite image remplie d'outils, TP 06). `--restart=Never` en fait un pod simple, jamais relancé ; `-i` affiche sa sortie dans votre terminal ; `--rm` le supprime dès la fin. Après `--` vient la commande lancée dans le pod : `wget -qO- -T 3 <URL>` télécharge la page et l'affiche (`-q` sans bavardage, `-O-` vers l'écran, `-T 3` abandon après 3 s). `vitrine` est le nom du Service, que CoreDNS traduit en adresse.

**Pourquoi :** les pods de la vitrine ont l'air sains ; seul un vrai client, à l'intérieur du cluster, montre que le Service ne répond pas.

```bash
# Lancer un pod busybox temporaire qui appelle le Service vitrine, puis disparaît
kubectl -n diagnostic run test --rm -i --restart=Never --image=mirror.gcr.io/library/busybox:1.37 -- wget -qO- -T 3 http://vitrine:8080/
```

**Attendu :** tant que la panne n'est pas corrigée, une erreur `wget: can't connect to remote host (…): Connection refused` ou `wget: download timed out`, puis `pod "test" deleted` ; une fois corrigée, la page HTML d'accueil de nginx (`<title>Welcome to nginx!</title>`).

> **À savoir – `kubectl edit` et `kubectl set`** : `kubectl edit <type> <nom>` ouvre l'objet du cluster en YAML dans un éditeur ; dès que vous enregistrez et quittez, la modification est appliquée. `kubectl set image` et `kubectl set env` (vus plus haut) changent un champ précis sans éditeur. Ces corrections ne touchent que le cluster, pas un fichier.

Pour chaque panne, notez : le symptôme, la commande qui a donné la cause, la cause, et la correction. Corrigez avec `kubectl -n diagnostic edit …` (éditeur `vi` : `i` pour écrire, `Échap` puis `:wq` pour enregistrer) ou `kubectl -n diagnostic set …`, et vérifiez que tout passe en `Running` et `READY`.

**Question 6** – Remplissez le tableau pour les quatre pannes.

Nettoyage :

> **À savoir – supprimer un namespace** : `kubectl delete namespace diagnostic` supprime le namespace **et tout ce qu'il contient** (Deployments, pods, Services, Secret) ; cela prend quelques secondes. `jobs` (TP 07) liste les tâches encore en arrière-plan dans ce terminal.

**Pourquoi :** supprimer les applications d'exercice et vérifier qu'aucune boucle de `curl` ne tourne encore.

```bash
# Supprimer le namespace diagnostic et tout ce qu'il contient
kubectl delete namespace diagnostic
# Lister les jobs en arrière-plan : aucune sonde ne doit rester ; sinon kill %1
jobs
```

**Attendu :** `namespace "diagnostic" deleted` (après quelques secondes) ; `jobs` n'affiche rien.

## Questions de fin

> **Rappel – DaemonSet** : objet vu au TP 05 (étape 4). `kubectl get daemonsets -A` liste ceux de tous les namespaces, avec les colonnes `DESIRED`, `CURRENT` et `READY`, qui se lisent comme pour un ReplicaSet.

7. Les nœuds du cluster font tourner `calico-node` et `kube-proxy` : `kubectl get daemonsets -A`. Qu'est-ce qu'un DaemonSet, et dans quel cas Huiteo en écrirait-elle un ?
8. Karim veut que deux pods de l'API ne soient jamais sur le même nœud. Quel mécanisme utiliser ?

## Bonus

> **À savoir – volume de ConfigMap** : dans un pod, `volumes` déclare une source de fichiers (par exemple `configMap: {name: huiteo-config}`), et `volumeMounts`, dans le conteneur, la monte dans un dossier : chaque clé devient un fichier. `-o jsonpath='{.items[0].spec.containers[0].env}'` affiche le bloc `env` du premier conteneur du premier pod de la liste.

- Montez la ConfigMap comme fichier (`volumes` + `volumeMounts`) dans un pod busybox : le fichier se met-il à jour quand la ConfigMap change ?
- `kubectl -n huiteo get pods -l app=api -o jsonpath='{.items[0].spec.containers[0].env}'` après `set env` puis `undo`.
