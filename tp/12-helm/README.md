# TP 12 – Industrialiser avec Helm

| Durée | Branche | Correction |
|-------|---------|------------|
| 60 min (15h30 – 16h30) | `tp-12-helm` | `solutions/12-helm/` (`README.md` et `helm/huiteo/`) |

Le TP se termine à 16h30 : la clôture (QCM, synthèse, évaluation) occupe les 30 dernières minutes.

## L'incident

> Vendredi, 14h. Léa veut une préproduction pour que le groupement d'études teste les rendez-vous à plusieurs signataires. Karim copie `k8s/` dans `k8s-preprod/`, change le namespace dans 12 fichiers, le message d'accueil, le NodePort, le nombre d'API… et en oublie deux : la préproduction écrit dans la base de production. Il faut un seul modèle, et des valeurs par environnement.

> **Où taper les commandes** : toutes les commandes se tapent dans le terminal de **`client`**. Quand une commande doit agir sur un autre nœud, elle commence par `ssh formation@<nœud>` : la commande entre apostrophes s'exécute là-bas, le résultat s'affiche ici, et vous restez sur `client`.

## À quoi sert Helm

> **À savoir – une même application, plusieurs environnements** : Huiteo doit tourner dans deux environnements : la **production**, dans le namespace `huiteo` (NodePort `30080`, message `Rendez-vous de décembre : réservez votre créneau !`), et la **préproduction**, dans le namespace `huiteo-preprod` (NodePort `30081`, message `PRÉPRODUCTION – rendez-vous fictifs`, une seule API). Ce sont les **mêmes** objets (une API, un site, une base PostgreSQL) avec quelques **paramètres** différents. Au lieu de recopier les manifests, Helm part d'**un seul modèle**, le chart `huiteo` : tout ce qui change d'un environnement à l'autre y est **variabilisé**, c'est-à-dire remplacé par une valeur rangée dans `values.yaml`. La première ligne du `values.yaml` du TP le dit : `# Valeurs par défaut : un environnement de démonstration. Surchargez-les avec -f values-<env>.yaml ou --set.` Chaque environnement **surcharge** ces valeurs par défaut : avec un fichier `-f` (ici `values-preprod.yaml`, six lignes) et avec `--set` sur la ligne de commande (ici le mot de passe de la base, qui ne doit pas être écrit dans Git).

> **À savoir – gérer des versions** : chaque installation du chart est une **release** (ici `huiteo`, dans `huiteo-preprod`). Helm en garde l'historique : `helm upgrade` livre une nouvelle version (vous passerez l'API et le site en `1.1`) et crée une nouvelle révision ; `helm history` les liste ; `helm rollback` revient à une révision précédente en une commande.

Dans ce TP, vous installez la **préproduction** avec le chart. La **production** reste celle déployée avec les manifests de `k8s/` depuis le TP 06 : vous ne la touchez pas, vous vérifiez seulement qu'elle n'a pas bougé (la question 6 demande lequel des deux garder pour la production).

> **Ouverture – GitOps et Argo CD** (non installé sur le lab, rien à taper) : la suite logique est de ranger le chart et les fichiers de valeurs de chaque environnement **dans Git**. Un outil **GitOps** comme **Argo CD**, installé dans le cluster, lit ces charts et ces valeurs dans le dépôt, calcule les manifests (comme `helm template`) et redéploie automatiquement, dans chaque environnement, ce qui est écrit dans Git. Git devient la **source de vérité** : on ne lance plus `helm upgrade` à la main, on modifie un fichier de valeurs dans Git, et l'outil met le cluster en conformité. Aujourd'hui, vous faites à la main ce que ces outils automatisent.

## Objectifs

- Comprendre à quoi sert Helm : un seul modèle pour plusieurs environnements, des valeurs par environnement, des versions.
- Utiliser Helm comme client : dépôts, charts, releases.
- Lire la structure d'un chart : `Chart.yaml`, `values.yaml`, `templates/`, helpers.
- Compléter le chart de Huiteo et l'installer avec des valeurs propres à la préproduction.
- Gérer le cycle de vie d'une release : install, upgrade, history, rollback, uninstall.

## Point de départ

> **Rappel – changer de branche** : `git stash -u` range vos modifications locales (fichiers non suivis compris, par exemple les poids modifiés de la route du TP 11) ; elles restent récupérables avec `git stash pop`. `git checkout tp-12-helm` passe ensuite sur la branche du TP.

> **À savoir – Helm et le chart** : **Helm** est le gestionnaire de paquets de Kubernetes, l'équivalent d'`apt` pour un cluster. Un **chart** est un paquet : un dossier qui contient des **modèles** de manifests (dossier `templates/`), des **valeurs par défaut** (`values.yaml`) et une carte d'identité (`Chart.yaml`). Helm remplit les modèles avec les valeurs, puis envoie le résultat au cluster. Helm est un simple programme du poste : il n'a aucun composant à installer dans le cluster (il y range seulement l'historique de ses releases, dans des Secrets, étape 1) et utilise les mêmes droits que `kubectl` (le fichier `~/.kube/config`).

**Pourquoi :** vous passez sur la branche du TP 12, qui apporte le chart de Huiteo à compléter, et vous vérifiez que l'outil `helm` est installé sur votre poste.

```bash
# Se placer dans le dépôt de travail
cd ~/huiteo
# Récupérer les branches à jour depuis le dépôt distant
git fetch
# Mettre de côté vos modifications locales (fichiers non suivis compris) pour changer de branche proprement
git stash -u
# Passer sur la branche du TP 12
git checkout tp-12-helm
# Vérifier que Helm est installé et voir sa version
helm version
# Lister les fichiers du chart fourni et de ses modèles
ls tp/12-helm/huiteo tp/12-helm/huiteo/templates
```

**Attendu :** `Switched to a new branch 'tp-12-helm'` ; `helm version` affiche une ligne `version.BuildInfo{Version:"v4.x.x", …}` ; `ls` montre `Chart.yaml`, `templates` et `values.yaml`, puis `NOTES.txt`, `_helpers.tpl`, `api.yaml`, `configuration.yaml`, `front.yaml`, `ingress.yaml` et `postgres.yaml`.

La production (`k8s/`, namespace `huiteo`) reste en place et n'est pas touchée : la préproduction ira dans le namespace `huiteo-preprod`.

## Étapes

### 1. Helm, vous l'avez déjà utilisé (7 min)

Le lab a installé Traefik et Headlamp avec Helm :

> **À savoir – release, révision et dépôt** : une **release** est une installation d'un chart, sous un nom, dans un namespace, avec des valeurs (on peut installer le même chart plusieurs fois sous des noms différents). Chaque `install`, `upgrade` ou `rollback` crée une **révision** numérotée ; Helm garde l'état de chaque révision dans un Secret du namespace, ce qui permet de consulter l'historique et de revenir en arrière. Un **dépôt** (repository) est un site d'où l'on télécharge des charts, déclaré sur le poste avec `helm repo add`.

> **À savoir – les commandes et colonnes de cette étape** : `helm list -A` liste les releases de tous les namespaces (`-A`) : colonnes `REVISION` (numéro de la révision en cours), `STATUS` (`deployed` = installée), `CHART` (nom et version du chart), `APP VERSION` (version de l'application qu'il installe). `helm search repo <dépôt>/<chart>` cherche un chart dans l'index des dépôts déclarés. `helm history` liste les révisions d'une release, et `helm get values` affiche les valeurs **données** à l'installation (`USER-SUPPLIED VALUES`), pas les valeurs par défaut du chart. Comme pour `kubectl`, `-n` choisit le namespace.

**Pourquoi :** avant de construire votre propre chart, vous regardez comment Helm a installé Traefik et Headlamp sur le lab : d'où vient le chart, quelles valeurs ont été données, quel historique existe.

```bash
# Lister les releases Helm de tous les namespaces
helm list -A
# Lister les dépôts de charts déclarés sur ce poste
helm repo list
# Chercher le chart traefik dans ces dépôts et afficher sa dernière version
helm search repo traefik/traefik
# Afficher l'historique des révisions de la release traefik
helm -n traefik history traefik
# Afficher les valeurs données lors de l'installation de traefik
helm -n traefik get values traefik
```

**Attendu :** deux releases, `traefik` (namespace `traefik`) et `headlamp` (namespace `headlamp`), au statut `deployed` ; deux dépôts, `traefik` (`https://traefik.github.io/charts`) et `headlamp` ; une ligne `traefik/traefik` avec sa version de chart et sa version d'application ; au moins une révision `deployed` ; enfin `USER-SUPPLIED VALUES:` suivi des valeurs du lab (`gateway`, `gatewayClass`, `ingressClass`, `providers`, `service` avec l'adresse `10.10.0.200`).

C'est déjà le principe de ce TP : le chart de Traefik a des centaines de valeurs par défaut, et le lab n'en a surchargé que quelques-unes.

**Question 1** – Que sont un **chart**, une **release**, un **repository** ? D'où viennent les valeurs affichées par `get values` ?

### 2. La structure d'un chart (9 min)

Si vous êtes en retard, sautez ce premier bloc et passez directement au chart de Huiteo, plus bas.

> **À savoir – `helm create` et `helm template`** : `helm create demo` fabrique un chart d'exemple complet dans un dossier `demo`. `helm template <nom-de-release> <chart>` calcule les manifests exactement comme le ferait une installation, mais **les affiche au lieu de les envoyer** au cluster : c'est l'aperçu, sans risque. Dans la ligne de commandes, `&&` enchaîne les commandes (chacune ne s'exécute que si la précédente a réussi), `find demo -type f` liste tous les fichiers du dossier et `sort` les trie ; `head -30` ne garde que les 30 premières lignes.

**Pourquoi :** `helm create` fabrique un chart d'exemple ; il montre la structure type d'un chart et ce que Helm produit à partir de lui.

```bash
# Créer un chart d'exemple dans /tmp, lister ses fichiers, puis revenir dans le dépôt
cd /tmp && helm create demo && find demo -type f | sort && cd ~/huiteo
# Afficher le début des manifests que ce chart produirait, sans rien installer
helm template essai /tmp/demo | head -30
# Supprimer le chart d'exemple
rm -rf /tmp/demo
```

**Attendu :** `Creating demo`, puis la liste des fichiers (`demo/Chart.yaml`, `demo/values.yaml`, `demo/.helmignore`, `demo/templates/deployment.yaml`, `demo/templates/service.yaml`, `demo/templates/_helpers.tpl`, `demo/templates/NOTES.txt`…) ; ensuite les 30 premières lignes de YAML, qui commencent par `---` et `# Source: demo/templates/…`, avec des objets nommés `essai-demo` ; aucune sortie pour `rm`.

`helm template` affiche les manifests produits, sans rien installer.

Ouvrez maintenant le chart de Huiteo :

> **À savoir – les fichiers d'un chart** : `Chart.yaml` est la carte d'identité : `name`, `version` (la version **du chart**, à augmenter à chaque modification du paquet) et `appVersion` (la version **de l'application** installée, ici Huiteo 1.0). `values.yaml` contient les valeurs par défaut, tout ce qui peut changer d'un environnement à l'autre. `templates/` contient les modèles ; un fichier qui commence par `_`, comme `_helpers.tpl`, ne produit aucun manifest : il range des fonctions communes réutilisées par les modèles.

> **À savoir – la syntaxe des modèles** : tout ce qui est entre `{{ … }}` est calculé par Helm. `{{ .Values.api.replicas }}` lit une valeur (`api` → `replicas` dans `values.yaml`), `{{ .Release.Name }}` le nom de la release. `{{ include "huiteo.labels" . }}` appelle une fonction définie dans `_helpers.tpl` (le `.` lui passe toutes les données), et `| nindent 4` envoie son résultat à une seconde fonction qui passe à la ligne et décale de 4 espaces, pour que le YAML reste bien indenté. La barre `|` enchaîne ainsi les fonctions, comme dans le shell. `{{- if … }}` … `{{- end }}` n'écrit les lignes qu'il entoure que si la condition est vraie.

**Pourquoi :** avant de compléter puis d'installer le chart, vous lisez ses vrais fichiers : sa carte d'identité, ses valeurs par défaut, ses fonctions communes et un modèle, pour voir où chaque valeur variabilisée est utilisée.

```bash
# Afficher la carte d'identité du chart et ses valeurs par défaut
cat tp/12-helm/huiteo/Chart.yaml tp/12-helm/huiteo/values.yaml
# Afficher les fonctions communes (étiquettes, image) utilisées par les modèles
cat tp/12-helm/huiteo/templates/_helpers.tpl
# Afficher le modèle du site, avec les numéros de ligne
cat -n tp/12-helm/huiteo/templates/front.yaml
```

**Attendu :** `Chart.yaml` (`name: huiteo`, `version: 0.1.0`, `appVersion: "1.0"`), puis `values.yaml` (`messageAccueil`, `db`, `api`, `front`, `ingress`) ; ensuite `_helpers.tpl` avec les deux définitions `huiteo.labels` et `huiteo.image` ; enfin les 60 lignes numérotées de `front.yaml` : un `Deployment` puis un `Service`, tous deux nommés `front`.

Ce que vous lisez, ligne par ligne :

- **`Chart.yaml`** : `name: huiteo` est le nom du chart ; `description: Huiteo RDV, prise de rendez-vous chez le notaire (site, API, PostgreSQL)` dit ce qu'il installe ; `version: 0.1.0` est la version du paquet, `appVersion: "1.0"` celle de Huiteo. Les deux réapparaîtront dans `helm list` (colonnes `CHART` = `huiteo-0.1.0` et `APP VERSION` = `1.0`).
- **`values.yaml`** : la première ligne, `# Valeurs par défaut : un environnement de démonstration. Surchargez-les avec -f values-<env>.yaml ou --set.`, annonce le principe du TP. On y trouve tout ce qui peut varier d'un environnement à l'autre :
  - `messageAccueil: "Bienvenue sur Huiteo"` : le bandeau du site ;
  - sous `db:`, `motDePasse: change-moi`, précédé du commentaire `# À fournir à l'installation : --set db.motDePasse=… (jamais dans Git).` : un mot de passe factice, à remplacer à l'installation ;
  - sous `api:`, `repository: ghcr.io/iamatj/huiteo-api`, `tag: "1.0"` et `replicas: 2` : l'image et le nombre de pods de l'API ;
  - sous `front:`, `replicas: 1`, puis `service:` avec `type: NodePort` et `nodePort: 30090` : un port de démonstration, différent de celui de la production (`30080`) ;
  - `ingress:` avec `enabled: false` : pas d'Ingress par défaut.
- **`_helpers.tpl`** : `{{- define "huiteo.labels" -}}` définit les étiquettes communes, dont `app.kubernetes.io/instance: {{ .Release.Name }}` (le nom de la release) et `helm.sh/chart: {{ .Chart.Name }}-{{ .Chart.Version }}` (qui donnera `huiteo-0.1.0`) ; `{{- define "huiteo.image" -}}` colle `{{ .image.repository }}:{{ .image.tag }}`.
- **`front.yaml`** :
  - ligne 4, `name: front`, et aucune ligne `namespace:` : contrairement à `k8s/30-front.yaml`, qui écrit `namespace: huiteo`, le modèle laisse le namespace au choix de l'installation (`-n huiteo-preprod`, étape 5). C'est ce qui permet d'installer la même application dans un autre environnement ;
  - ligne 6, `{{- include "huiteo.labels" . | nindent 4 }}` : les étiquettes communes, indentées de 4 espaces ;
  - ligne 8, `replicas: {{ .Values.front.replicas }}` : le nombre de pods du site vient de `front.replicas` (`1`) ;
  - ligne 28, `image: {{ fail "TODO 3 … }}` : un trou, que vous remplirez à l'étape 3 ;
  - ligne 53, `type: {{ .Values.front.service.type }}`, et lignes 58 à 60, `{{- if eq .Values.front.service.type "NodePort" }}` / `nodePort: {{ .Values.front.service.nodePort }}` / `{{- end }}` : la ligne `nodePort` n'est écrite que pour un Service de type `NodePort`, avec le port de `values.yaml` (`30090` par défaut, `30081` en préproduction). Un NodePort est ouvert sur tout le cluster : deux environnements ne peuvent pas avoir le même, d'où une valeur par environnement.

Repérez `{{ .Values.… }}`, `{{ .Release.Name }}`, `{{ include "huiteo.labels" . | nindent 4 }}`.

### 3. Compléter le chart (14 min)

> **À savoir – `helm lint` et les TODO** : `helm lint <dossier>` vérifie un chart : sa structure, son `Chart.yaml`, et le calcul de tous les modèles avec les valeurs par défaut. Chaque trou à compléter est écrit `{{ fail "…" }}` : `fail` est une fonction qui arrête volontairement le calcul en affichant son message, ce qui fait échouer `lint` avec l'indication du TODO. Lignes affichées : `[INFO]` (simple conseil), `[ERROR]` (erreur bloquante), puis le bilan `… chart(s) failed`. `cp -r` copie un dossier et tout son contenu.

**Pourquoi :** le chart de Huiteo rejoint le dépôt dans `helm/huiteo/`. `helm lint` vérifie qu'il est correct ; il signale ici les trois trous laissés exprès.

```bash
# Créer le dossier helm/ dans le dépôt
mkdir -p helm
# Copier le chart fourni dans helm/huiteo/
cp -r tp/12-helm/huiteo helm/
# Vérifier le chart (il doit échouer sur TODO 1)
helm lint helm/huiteo
```

**Attendu :** `==> Linting helm/huiteo`, une ligne `[ERROR] templates/: … TODO 1 (tp/12-helm/README.md, étape 3) : replicas doit venir de .Values.api.replicas`, puis `Error: 1 chart(s) linted, 1 chart(s) failed`.

`helm lint` échoue sur `TODO 1`. Complétez les trois `TODO`, en relançant `helm lint helm/huiteo` après chacun :

> **À savoir – `quote` et le helper `huiteo.image`** : `quote` entoure une valeur de guillemets ; c'est indispensable pour un texte qui contient ` : ` (comme le message de Huiteo), sinon le YAML produit serait mal lu. `include "huiteo.image" .Values.front` appelle le helper en lui passant seulement la partie `front` des valeurs : à l'intérieur, `.image.repository` et `.image.tag` désignent donc `front.image.repository` et `front.image.tag`, que le helper colle en `dépôt:tag`.

| TODO | Fichier | Remplacez le `{{ fail … }}` par |
|------|---------|---------------------------------|
| 1 | `helm/huiteo/templates/api.yaml` | `{{ .Values.api.replicas }}` |
| 2 | `helm/huiteo/templates/configuration.yaml` | `{{ .Values.messageAccueil \| quote }}` |
| 3 | `helm/huiteo/templates/front.yaml` | `{{ include "huiteo.image" .Values.front }}` |

> Dans le fichier, la barre verticale du TODO 2 s'écrit sans antislash : `{{ .Values.messageAccueil | quote }}` (l'antislash n'existe que pour l'affichage du tableau).

Attendu : `1 chart(s) linted, 0 chart(s) failed`. Regardez le résultat :

> **À savoir – filtrer le rendu** : `--namespace huiteo-preprod` indique à `helm template` le namespace visé (il remplit `.Release.Namespace`, utilisé par exemple dans `NOTES.txt`). `grep -E '^kind:|image:|replicas:|MESSAGE'` ne garde que les lignes qui contiennent l'un de ces motifs (`|` = ou, `^kind:` = ligne qui commence par `kind:`).

**Pourquoi :** vous vérifiez, sans rien installer, que les trois valeurs complétées arrivent bien dans les manifests produits.

```bash
# Produire les manifests et ne garder que les types d'objets, les images, les nombres de pods et le message
helm template huiteo helm/huiteo --namespace huiteo-preprod | grep -E '^kind:|image:|replicas:|MESSAGE'
```

**Attendu :** les lignes `kind:` des objets (`Secret`, `ConfigMap`, quatre `Service`, deux `Deployment`, un `StatefulSet`), `MESSAGE_ACCUEIL: "Bienvenue sur Huiteo"`, `replicas: 2` pour l'API et `replicas: 1` pour le site et PostgreSQL, et les images `ghcr.io/iamatj/huiteo-api:1.0`, `ghcr.io/iamatj/huiteo-front:1.0`, `mirror.gcr.io/library/postgres:17-alpine`.

### 4. Les valeurs de la préproduction (5 min)

Créez `helm/huiteo/values-preprod.yaml` :

> **À savoir – superposer des valeurs** : un fichier de valeurs supplémentaire, donné avec `-f`, se pose **par-dessus** `values.yaml`, clé par clé : on n'y écrit que ce qui change, avec la même arborescence (même indentation) que dans `values.yaml`. Une option `--set clé.sous-clé=valeur` fait la même chose pour une seule valeur, directement sur la ligne de commande. Le `nodePort` est le port ouvert sur tous les nœuds pour un Service de type NodePort (la production utilise `30080`).

**Pourquoi :** ce fichier ne contient que ce qui distingue la préproduction ; tout le reste vient des valeurs par défaut du chart.

```yaml
# Le bandeau qui montre qu'on est en préproduction
messageAccueil: "PRÉPRODUCTION – rendez-vous fictifs"
api:
  # Une seule API suffit en préproduction
  replicas: 1
front:
  service:
    # Un autre NodePort que la production (30080)
    nodePort: 30081
```

**Pourquoi :** vous vérifiez que les valeurs de la préproduction remplacent bien les valeurs par défaut.

```bash
# Produire les manifests avec les valeurs de préproduction et ne garder que les lignes qui changent
helm template huiteo helm/huiteo -f helm/huiteo/values-preprod.yaml | grep -E 'replicas:|nodePort:|MESSAGE'
```

**Attendu :** `MESSAGE_ACCUEIL: "PRÉPRODUCTION – rendez-vous fictifs"`, `nodePort: 30081` et trois lignes `replicas: 1` (API, site, PostgreSQL).

**Question 2** – Dans quel ordre Helm combine-t-il `values.yaml`, `-f values-preprod.yaml` et `--set` ?

### 5. Installer (9 min)

> **À savoir – les options de `helm install`** : `helm install <release> <chart>` installe le chart sous ce nom de release. `-n huiteo-preprod` choisit le namespace, que `--create-namespace` crée s'il n'existe pas ; `-f` ajoute le fichier de valeurs ; `--set db.motDePasse=…` donne le mot de passe sur la ligne de commande, pour qu'il ne soit jamais écrit dans Git ; `--wait` attend que les pods soient prêts avant de rendre la main, et `--timeout 3m` abandonne au bout de 3 minutes. À la fin, Helm affiche le texte de `templates/NOTES.txt` (les informations utiles après installation).

> **À savoir – `get all,pvc` et `jq`** : `kubectl get all` regroupe pods, Services, Deployments, ReplicaSets et StatefulSets, mais **pas** les PVC (demandes de volume, TP 09), d'où le `,pvc` ajouté ; un PVC `Bound` est relié à un volume réel. `jq` met en forme une réponse JSON ; `jq -r .message` n'en extrait que le champ `message`, sans guillemets (`-r`, raw). Le NodePort d'un Service s'ouvre sur **tous** les nœuds : `10.10.0.11` (worker-1) n'est qu'un choix parmi d'autres.

**Pourquoi (avant d'installer) :** vous relisez ce que vous allez installer : le chart complété, qui contient maintenant votre fichier de valeurs, et les six lignes qui font la différence avec les valeurs par défaut.

```bash
# Lister le chart complété : values-preprod.yaml est à côté de values.yaml
ls helm/huiteo
# Relire les valeurs de préproduction qui vont surcharger values.yaml
cat helm/huiteo/values-preprod.yaml
```

**Attendu :** `Chart.yaml  templates  values-preprod.yaml  values.yaml` ; puis le fichier de l'étape 4 : `messageAccueil: "PRÉPRODUCTION – rendez-vous fictifs"` remplace `"Bienvenue sur Huiteo"`, `replicas: 1` sous `api:` remplace `2`, `nodePort: 30081` sous `front:` / `service:` remplace `30090`. Le mot de passe n'y est pas : il est donné par `--set` dans la commande suivante.

**Pourquoi :** vous créez la release `huiteo` dans son propre namespace avec les valeurs de préproduction et un mot de passe donné à la ligne de commande, puis vous vérifiez que la préproduction répond et que la production n'a pas bougé.

```bash
# Installer le chart sous le nom huiteo dans huiteo-preprod, avec les valeurs de préproduction, et attendre que tout soit prêt
helm install huiteo helm/huiteo -n huiteo-preprod --create-namespace \
  -f helm/huiteo/values-preprod.yaml --set db.motDePasse=Preprod-2026 --wait --timeout 3m
# Afficher la release dans son namespace
helm -n huiteo-preprod list
# Afficher les objets créés et le volume de la base
kubectl -n huiteo-preprod get all,pvc
# Appeler l'API de la préproduction par son NodePort 30081
curl -s http://10.10.0.11:30081/api/info | jq
# Lire le message de la production sur le NodePort 30080
curl -s http://10.10.0.11:30080/api/info | jq -r .message
```

**Attendu :** `STATUS: deployed`, `REVISION: 1` et le texte de `NOTES.txt` (site sur `http://10.10.0.11:30081/`) ; la release `huiteo`, révision `1`, chart `huiteo-0.1.0`, version d'application `1.0` ; les pods `api-…`, `front-…` et `postgres-0` en `Running`, les Services `api`, `front` (`8080:30081/TCP`), `postgres`, `postgres-headless`, et le PVC `donnees-postgres-0` en `Bound` ; un JSON avec `"message": "PRÉPRODUCTION – rendez-vous fictifs"` et `"version": "1.0"` ; enfin le message de production, `Rendez-vous de décembre : réservez votre créneau !`.

Attendu : la préproduction répond sur `30081` avec le message `PRÉPRODUCTION – rendez-vous fictifs` et l'API `1.0` ; la production, sur `30080`, n'a pas bougé. Ouvrez <http://10.10.0.11:30081>.

Vous avez maintenant la même application dans deux namespaces, `huiteo` et `huiteo-preprod`, avec des objets de mêmes noms (`api`, `front`, `postgres`) et des paramètres différents.

### 6. Mettre à jour, revenir en arrière (11 min)

> **À savoir – `helm upgrade`** : `helm upgrade` recalcule les manifests d'une release existante et applique seulement les différences (ici, une mise à jour progressive des pods). Il repart des valeurs par défaut du chart et n'ajoute que ce qu'on lui donne : il faut donc redonner `-f` et le mot de passe. Chaque `--set` change une valeur : `api.image.tag=1.1` choisit l'image 1.1 de l'API. Dans `helm history`, la colonne `STATUS` vaut `deployed` pour la révision en cours et `superseded` (remplacée) pour les anciennes ; `DESCRIPTION` dit ce qui l'a créée.

**Pourquoi :** vous livrez la version 1.1 en préproduction par un `upgrade`, ce qui crée une nouvelle révision de la release, puis vous regardez son historique et ses valeurs.

```bash
# Mettre à jour la release en version 1.1, en redonnant les valeurs de préproduction et le mot de passe
helm upgrade huiteo helm/huiteo -n huiteo-preprod -f helm/huiteo/values-preprod.yaml \
  --set db.motDePasse=Preprod-2026 --set api.image.tag=1.1 --set front.image.tag=1.1 --wait
# Lire la version de l'API de préproduction
curl -s http://10.10.0.11:30081/api/info | jq -r .version
# Afficher l'historique des révisions
helm -n huiteo-preprod history huiteo
# Afficher les valeurs données à la révision en cours
helm -n huiteo-preprod get values huiteo
```

**Attendu :** un message `Release "huiteo" has been upgraded…` et `REVISION: 2` ; puis `1.1` ; un historique de deux lignes (révision 1 `superseded` `Install complete`, révision 2 `deployed` `Upgrade complete`) ; enfin `USER-SUPPLIED VALUES:` avec `api.image.tag: 1.1`, `db.motDePasse: Preprod-2026`, `front.image.tag: 1.1`, `messageAccueil`, `api.replicas: 1` et `front.service.nodePort: 30081`.

Attendu : `1.1`, et le site en bleu. Revenez à la révision 1 :

> **À savoir – `helm rollback`** : `helm rollback <release> <révision>` réinstalle les manifests et les valeurs d'une révision précédente. Il ne réécrit pas l'histoire : il crée une **nouvelle** révision, copie de l'ancienne, avec la description `Rollback to <n>`.

**Pourquoi :** si la nouvelle version pose problème, Helm revient à une révision précédente en une commande, avec exactement ses valeurs.

```bash
# Revenir à la révision 1 et attendre que tout soit prêt
helm -n huiteo-preprod rollback huiteo 1 --wait
# Lire de nouveau la version de l'API
curl -s http://10.10.0.11:30081/api/info | jq -r .version
# Afficher l'historique : le retour en arrière crée une nouvelle révision
helm -n huiteo-preprod history huiteo
```

**Attendu :** un message `Rollback was a success!…` ; puis `1.0` ; un historique de trois révisions : 1 et 2 `superseded`, 3 `deployed` avec la description `Rollback to 1`.

**Question 3** – Pourquoi faut-il redonner `-f values-preprod.yaml` et `--set db.motDePasse=…` à chaque `upgrade` ? Que propose `--reuse-values`, et quel est son piège ?

**Question 4** – Changez seulement le message (`--set messageAccueil="Groupes : -20 %"` dans un `upgrade`). Les pods de l'API redémarrent-ils ? Grâce à quelle ligne du chart ?

### 7. Désinstaller (5 min)

> **À savoir – `helm uninstall` et les volumes du StatefulSet** : `helm uninstall` supprime tous les objets que la release a créés, ainsi que son historique. Mais le PVC de PostgreSQL n'a pas été créé par Helm : c'est le **StatefulSet** qui l'a fabriqué à partir de son modèle de volume (`volumeClaimTemplates`, TP 09). Helm ne le connaît donc pas, et Kubernetes, par défaut, ne supprime pas ces PVC avec le StatefulSet, pour protéger les données.

**Pourquoi :** vous supprimez la release et regardez ce que Helm laisse derrière lui.

```bash
# Supprimer la release et tous les objets qu'elle a créés
helm -n huiteo-preprod uninstall huiteo
# Voir ce qui reste dans le namespace
kubectl -n huiteo-preprod get all,pvc
```

**Attendu :** `release "huiteo" uninstalled` ; puis une seule ligne d'objet : `persistentvolumeclaim/donnees-postgres-0` en `Bound` (des pods en `Terminating` peuvent encore apparaître quelques secondes).

Il ne reste que le PVC `donnees-postgres-0` : Helm ne supprime pas les volumes créés par un StatefulSet.

**Question 5** – Est-ce un bien ou un mal ? Comment le supprimer, et que fallait-il faire pour le garder sciemment ?

> **À savoir – supprimer un namespace** : `kubectl delete namespace` supprime le namespace et **tous** les objets qu'il contient, PVC compris. Avec la StorageClass `local-path` (politique `Delete`, TP 09), le volume réel est effacé avec son PVC : les données de la préproduction disparaissent.

**Pourquoi :** supprimer le namespace efface tout ce qu'il contient, PVC compris : la préproduction disparaît entièrement.

```bash
# Supprimer le namespace de préproduction et tout ce qu'il contient
kubectl delete namespace huiteo-preprod
```

**Attendu :** `namespace "huiteo-preprod" deleted` (la commande peut prendre quelques secondes).

## Questions de fin

6. Le chart Huiteo et les manifests de `k8s/` décrivent la même application : lequel garder pour la production, et pourquoi ?
7. Où publier le chart pour que d'autres équipes l'installent avec `helm install` ?

## Bonus

> **À savoir – publier un chart** : `helm package` fabrique une archive `.tgz` du chart. Un **registre OCI** (comme `ghcr.io`, celui des images de Huiteo) peut stocker des charts à côté des images : `helm registry login` s'y connecte, `helm push` y envoie l'archive. Un **plugin** est une commande supplémentaire qu'on ajoute à Helm (`helm plugin install …`).

- `helm package helm/huiteo` puis `helm push huiteo-0.1.0.tgz oci://ghcr.io/<compte>/charts` (après `helm registry login ghcr.io`).
- `helm upgrade --install` : une seule commande pour la première installation et les suivantes, idéale en CI.
- `helm diff` (un plugin) : voir ce qu'un `upgrade` changerait.
