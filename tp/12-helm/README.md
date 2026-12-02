# TP 12 – Industrialiser avec Helm

| Durée | Branche | Correction |
|-------|---------|------------|
| 60 min (15h30 – 16h30) | `tp-12-helm` | `solutions/12-helm/` (`README.md` et `helm/huiteo/`) |

Le TP se termine à 16h30 : la clôture (QCM, synthèse, évaluation) occupe les 30 dernières minutes.

## L'incident

> Vendredi, 14h. Léa veut une préproduction pour que le groupement d'études teste les rendez-vous à plusieurs signataires. Karim copie `k8s/` dans `k8s-preprod/`, change le namespace dans 12 fichiers, le message d'accueil, le NodePort, le nombre d'API… et en oublie deux : la préproduction écrit dans la base de production. Il faut un seul modèle, et des valeurs par environnement.

> **Où taper les commandes** : toutes les commandes se tapent dans le terminal de **`client`**. Quand une commande doit agir sur un autre nœud, elle commence par `ssh formation@<nœud>` : la commande entre apostrophes s'exécute là-bas, le résultat s'affiche ici, et vous restez sur `client`.

## À quoi sert Helm

> **À savoir – un modèle, des valeurs par environnement** : la production (`huiteo`, NodePort `30080`) et la préproduction (`huiteo-preprod`, NodePort `30081`, autre message, une seule API) sont les **mêmes** objets avec quelques **paramètres** différents. Helm part d'**un seul modèle**, le chart `huiteo`, où tout ce qui change est **variabilisé** dans `values.yaml` ; chaque environnement **surcharge** ces valeurs avec un fichier `-f` (`values-preprod.yaml`) et avec `--set` (le mot de passe, jamais écrit dans Git).

> **À savoir – des versions** : chaque installation est une **release** ; `helm upgrade` crée une nouvelle révision, `helm history` les liste, `helm rollback` revient à une révision précédente en une commande.

Dans ce TP, vous installez la **préproduction** avec le chart. La **production** reste celle déployée avec les manifests de `k8s/` depuis le TP 06 : vous ne la touchez pas, vous vérifiez seulement qu'elle n'a pas bougé (la question 6 demande lequel des deux garder pour la production).

> **Ouverture – GitOps et Argo CD** (non installé sur le lab, rien à taper) : on range le chart et les valeurs de chaque environnement **dans Git**, et un outil comme **Argo CD**, installé dans le cluster, redéploie automatiquement ce qui est écrit dans Git. Git devient la **source de vérité** ; aujourd'hui, vous faites à la main ce que ces outils automatisent.

## Objectifs

- Comprendre à quoi sert Helm : un seul modèle pour plusieurs environnements, des valeurs par environnement, des versions.
- Utiliser Helm comme client : dépôts, charts, releases.
- Lire la structure d'un chart : `Chart.yaml`, `values.yaml`, `templates/`, helpers.
- Compléter le chart de Huiteo et l'installer avec des valeurs propres à la préproduction.
- Gérer le cycle de vie d'une release : install, upgrade, history, rollback, uninstall.

## Point de départ

> **Rappel** : `git stash -u` met de côté vos modifications locales du TP 11 (récupérables avec `git stash pop`).

> **À savoir – Helm et le chart** : **Helm** est le gestionnaire de paquets de Kubernetes, l'équivalent d'`apt` pour un cluster. Un **chart** est un paquet : des modèles de manifests (`templates/`), des valeurs par défaut (`values.yaml`) et une carte d'identité (`Chart.yaml`). Helm est un simple programme du poste, qui utilise les mêmes droits que `kubectl`.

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

**Attendu :** `Switched to a new branch 'tp-12-helm'` ; `version.BuildInfo{Version:"v4.x.x", …}` ; `Chart.yaml  templates  values.yaml`, puis les modèles `NOTES.txt`, `_helpers.tpl`, `api.yaml`, `configuration.yaml`, `front.yaml`, `ingress.yaml`, `postgres.yaml`.

**Ce que ça montre :** Helm est prêt sur `client`, et le chart a bien la forme annoncée : une carte d'identité, des valeurs par défaut et un dossier de modèles, un par composant de Huiteo.

La production (`k8s/`, namespace `huiteo`) reste en place et n'est pas touchée : la préproduction ira dans le namespace `huiteo-preprod`.

## Étapes

### 1. Helm, vous l'avez déjà utilisé (7 min)

Le lab a installé Traefik et Headlamp avec Helm :

> **À savoir – release, révision, dépôt** : une **release** est une installation d'un chart (un nom, un namespace, des valeurs) ; chaque `install`, `upgrade` ou `rollback` crée une **révision**, gardée dans un Secret du namespace. Un **dépôt** est un site d'où l'on télécharge des charts (`helm repo add`). `helm get values` affiche les valeurs **données** à l'installation, pas les valeurs par défaut du chart.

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

**Attendu :** les releases `traefik` et `headlamp` en `deployed` ; les dépôts `traefik` et `headlamp` ; `traefik/traefik` avec une version de chart et une version d'application ; au moins une révision `deployed` ; `USER-SUPPLIED VALUES:` avec quelques valeurs du lab (`gateway`, `providers`, `service` avec `10.10.0.200`…).

**Ce que ça montre :** Traefik et Headlamp sont des releases Helm, installées depuis un dépôt et suivies par un historique. Le chart de Traefik a des centaines de valeurs par défaut, et le lab n'en a surchargé que quelques-unes : c'est exactement le principe de ce TP.

**Question 1** – Que sont un **chart**, une **release**, un **repository** ? D'où viennent les valeurs affichées par `get values` ?

### 2. La structure d'un chart (9 min)

Si vous êtes en retard, sautez ce premier bloc et passez directement au chart de Huiteo, plus bas.

> **À savoir – `helm create` et `helm template`** : `helm create demo` fabrique un chart d'exemple. `helm template <release> <chart>` calcule les manifests comme une installation, mais **les affiche au lieu de les envoyer** au cluster : c'est l'aperçu, sans risque.

**Pourquoi :** `helm create` fabrique un chart d'exemple ; il montre la structure type d'un chart et ce que Helm produit à partir de lui.

```bash
# Créer un chart d'exemple dans /tmp, lister ses fichiers, puis revenir dans le dépôt
cd /tmp && helm create demo && find demo -type f | sort && cd ~/huiteo
# Afficher le début des manifests que ce chart produirait, sans rien installer
helm template essai /tmp/demo | head -30
# Supprimer le chart d'exemple
rm -rf /tmp/demo
```

**Attendu :** `Creating demo`, puis `demo/Chart.yaml`, `demo/values.yaml`, `demo/templates/deployment.yaml`, `demo/templates/_helpers.tpl`… ; ensuite du YAML commençant par `# Source: demo/templates/…`, avec des objets nommés `essai-demo`.

**Ce que ça montre :** tout chart a la même structure. `helm template` a produit de vrais manifests sans rien installer, et le nom de release `essai` a été injecté dans le nom des objets.

Ouvrez maintenant le chart de Huiteo :

> **À savoir – les fichiers et la syntaxe d'un chart** : dans `Chart.yaml`, `version` est la version **du chart** et `appVersion` celle **de l'application** ; un fichier en `_`, comme `_helpers.tpl`, ne produit aucun manifest mais range des fonctions communes. Dans les modèles, `{{ … }}` est calculé par Helm : `.Values.…` lit une valeur, `.Release.Name` le nom de la release, `include "…"` appelle une fonction de `_helpers.tpl`, et `|` passe le résultat à la fonction suivante (`nindent 4` indente de 4 espaces). `{{- if … }}` … `{{- end }}` n'écrit les lignes entourées que si la condition est vraie.

**Pourquoi :** avant de compléter puis d'installer le chart, vous lisez ses vrais fichiers : sa carte d'identité, ses valeurs par défaut, ses fonctions communes et un modèle, pour voir où chaque valeur variabilisée est utilisée.

```bash
# Afficher la carte d'identité du chart et ses valeurs par défaut
cat tp/12-helm/huiteo/Chart.yaml tp/12-helm/huiteo/values.yaml
# Afficher les fonctions communes (étiquettes, image) utilisées par les modèles
cat tp/12-helm/huiteo/templates/_helpers.tpl
# Afficher le modèle du site, avec les numéros de ligne
cat -n tp/12-helm/huiteo/templates/front.yaml
```

**Attendu :** `Chart.yaml` (`name: huiteo`, `version: 0.1.0`, `appVersion: "1.0"`), puis `values.yaml` (`messageAccueil`, `db`, `api`, `front`, `ingress`) ; `_helpers.tpl` avec `huiteo.labels` et `huiteo.image` ; enfin `front.yaml` numéroté : un `Deployment` puis un `Service`, nommés `front`.

**Ce que ça montre :** tout ce qui peut varier d'un environnement à l'autre est rassemblé dans `values.yaml`, et les modèles ne font que lire ces valeurs. Le détail :

- **`Chart.yaml`** : `version: 0.1.0` (le paquet) et `appVersion: "1.0"` (Huiteo) réapparaîtront dans `helm list` (`huiteo-0.1.0` et `1.0`).
- **`values.yaml`** : la première ligne annonce le principe (`Surchargez-les avec -f values-<env>.yaml ou --set.`). On y trouve :
  - `messageAccueil: "Bienvenue sur Huiteo"` : le bandeau du site ;
  - sous `db:`, `motDePasse: change-moi`, avec le commentaire `--set db.motDePasse=… (jamais dans Git)` : un mot de passe factice, à remplacer à l'installation ;
  - sous `api:`, l'image `ghcr.io/iamatj/huiteo-api`, `tag: "1.0"` et `replicas: 2` ;
  - sous `front:`, `replicas: 1` et un Service `NodePort` sur `30090`, un port de démonstration différent de celui de la production (`30080`) ;
  - `ingress:` avec `enabled: false`.
- **`_helpers.tpl`** : `huiteo.labels` définit les étiquettes communes (dont `app.kubernetes.io/instance: {{ .Release.Name }}`) ; `huiteo.image` colle `{{ .image.repository }}:{{ .image.tag }}`.
- **`front.yaml`** :
  - ligne 4, `name: front`, et aucune ligne `namespace:` (contrairement à `k8s/30-front.yaml`) : c'est l'installation qui choisit l'environnement (`-n huiteo-preprod`, étape 5) ;
  - ligne 6, `{{- include "huiteo.labels" . | nindent 4 }}` : les étiquettes communes ;
  - ligne 8, `replicas: {{ .Values.front.replicas }}` ;
  - ligne 28, `image: {{ fail "TODO 2 … }}` : un trou, à remplir à l'étape 3 ;
  - lignes 58 à 60 : la ligne `nodePort` n'est écrite que pour un Service `NodePort`. Un NodePort est unique dans le cluster, d'où une valeur par environnement.

Repérez `{{ .Values.… }}`, `{{ .Release.Name }}`, `{{ include "huiteo.labels" . | nindent 4 }}`.

### 3. Compléter le chart (14 min)

> **À savoir – `helm lint` et les TODO** : `helm lint` vérifie un chart en calculant tous ses modèles avec les valeurs par défaut. Chaque trou est écrit `{{ fail "…" }}`, qui arrête exprès le calcul : le lint échoue en affichant le TODO à compléter.

**Pourquoi :** le chart de Huiteo rejoint le dépôt dans `helm/huiteo/`. `helm lint` vérifie qu'il est correct ; il signale ici les trois trous laissés exprès.

```bash
# Créer le dossier helm/ dans le dépôt
mkdir -p helm
# Copier le chart fourni dans helm/huiteo/
cp -r tp/12-helm/huiteo helm/
# Vérifier le chart (il doit échouer sur TODO 1)
helm lint helm/huiteo
```

**Attendu :** `[ERROR] templates/: … postgres.yaml … TODO 1 … : le message vient de .Values.messageAccueil, entre guillemets (quote)`, puis `Error: 1 chart(s) linted, 1 chart(s) failed`. L'erreur passe par `postgres.yaml` parce qu'il inclut `configuration.yaml` pour calculer son empreinte : le trou est bien dans `configuration.yaml`.

**Ce que ça montre :** le chart est en place dans le dépôt, et le lint désigne précisément le premier trou à compléter et la valeur attendue.

`helm lint` échoue sur `TODO 1`. Complétez les trois `TODO` dans l'ordre, en relançant `helm lint helm/huiteo` après chacun : le lint passe au trou suivant.

> **À savoir – `quote` et `huiteo.image`** : `quote` entoure la valeur de guillemets, indispensable pour un texte qui contient ` : ` comme le message de Huiteo. `include "huiteo.image" .Values.front` passe au helper la seule partie `front` des valeurs, qu'il transforme en `dépôt:tag`.

| TODO | Fichier | Remplacez le `{{ fail … }}` par |
|------|---------|---------------------------------|
| 1 | `helm/huiteo/templates/configuration.yaml` | `{{ .Values.messageAccueil \| quote }}` |
| 2 | `helm/huiteo/templates/front.yaml` | `{{ include "huiteo.image" .Values.front }}` |
| 3 | `helm/huiteo/templates/api.yaml` | `{{ .Values.api.replicas }}` |

> Dans le fichier, la barre verticale du TODO 1 s'écrit sans antislash : `{{ .Values.messageAccueil | quote }}` (l'antislash n'existe que pour l'affichage du tableau).

Attendu : `1 chart(s) linted, 0 chart(s) failed`. Regardez le résultat :

> **À savoir – filtrer le rendu** : `grep -E` ne garde que les lignes qui contiennent l'un des motifs (`|` = ou).

**Pourquoi :** vous vérifiez, sans rien installer, que les trois valeurs complétées arrivent bien dans les manifests produits.

```bash
# Produire les manifests et ne garder que les types d'objets, les images, les nombres de pods et le message
helm template huiteo helm/huiteo --namespace huiteo-preprod | grep -E '^kind:|image:|replicas:|MESSAGE'
```

**Attendu :** les `kind:` (`Secret`, `ConfigMap`, quatre `Service`, deux `Deployment`, un `StatefulSet`) ; `MESSAGE_ACCUEIL: "Bienvenue sur Huiteo"` ; `replicas: 2` pour l'API ; les images `huiteo-api:1.0`, `huiteo-front:1.0` et `postgres:17-alpine`.

**Ce que ça montre :** vos trois TODO sont pris en compte : le nombre d'API, le message et l'image du site viennent maintenant de `values.yaml`. Sans surcharge, le chart produit l'environnement de démonstration par défaut.

### 4. Les valeurs de la préproduction (5 min)

Créez `helm/huiteo/values-preprod.yaml` :

> **À savoir – superposer des valeurs** : un fichier donné avec `-f` se pose **par-dessus** `values.yaml`, clé par clé : on n'y écrit que ce qui change, avec la même indentation. `--set clé.sous-clé=valeur` fait la même chose pour une seule valeur.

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

**Attendu :** `MESSAGE_ACCUEIL: "PRÉPRODUCTION – rendez-vous fictifs"`, `nodePort: 30081` et trois `replicas: 1`.

**Ce que ça montre :** les six lignes de `values-preprod.yaml` ont remplacé le message, le nombre d'API et le NodePort ; tout le reste vient toujours de `values.yaml`. Ce petit fichier remplace les douze fichiers recopiés par Karim.

**Question 2** – Dans quel ordre Helm combine-t-il `values.yaml`, `-f values-preprod.yaml` et `--set` ?

### 5. Installer (9 min)

> **À savoir – `helm install`** : `helm install <release> <chart>` installe le chart ; `-n huiteo-preprod --create-namespace` choisit (et crée) l'environnement, `-f` et `--set` donnent les valeurs, `--wait` attend que les pods soient prêts. `kubectl get all` n'inclut pas les PVC, d'où le `,pvc`.

**Pourquoi (avant d'installer) :** vous relisez ce que vous allez installer : le chart complété, qui contient maintenant votre fichier de valeurs, et les six lignes qui font la différence avec les valeurs par défaut.

```bash
# Lister le chart complété : values-preprod.yaml est à côté de values.yaml
ls helm/huiteo
# Relire les valeurs de préproduction qui vont surcharger values.yaml
cat helm/huiteo/values-preprod.yaml
```

**Attendu :** `Chart.yaml  templates  values-preprod.yaml  values.yaml` ; puis le fichier de l'étape 4 (message, `replicas: 1`, `nodePort: 30081`), sans mot de passe.

**Ce que ça montre :** seules trois valeurs vont changer ; le mot de passe n'est pas dans le fichier, il arrive par `--set` dans la commande suivante.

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

**Attendu :** `STATUS: deployed`, `REVISION: 1` et le texte de `NOTES.txt` (site sur `http://10.10.0.11:30081/`) ; la release `huiteo`, chart `huiteo-0.1.0`, application `1.0` ; `api-…`, `front-…` et `postgres-0` en `Running`, `front` en `8080:30081/TCP`, PVC `donnees-postgres-0` en `Bound` ; `"message": "PRÉPRODUCTION – rendez-vous fictifs"` et `"version": "1.0"` ; en production, `Rendez-vous de décembre : réservez votre créneau !`. Un ou deux `RESTARTS` sur les pods `api` sont possibles : ils ont démarré avant que la base soit prête, et Kubernetes les a relancés.

**Ce que ça montre :** une seule commande a créé toute la préproduction (API, site, base et son disque) avec ses propres valeurs, et la production sur `30080` n'a pas bougé. La même application tourne dans deux namespaces, avec des objets de mêmes noms et des paramètres différents.

Ouvrez <http://10.10.0.11:30081>.

### 6. Mettre à jour, revenir en arrière (11 min)

> **À savoir – `helm upgrade`** : `helm upgrade` recalcule les manifests et applique les différences (mise à jour progressive des pods). Il repart des valeurs par défaut du chart : il faut redonner `-f` et le mot de passe.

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

**Attendu :** `Release "huiteo" has been upgraded` et `REVISION: 2` ; `1.1` (site en bleu) ; révision 1 `superseded`, révision 2 `deployed` ; `USER-SUPPLIED VALUES:` avec les tags `1.1`, le mot de passe et les valeurs de préproduction.

**Ce que ça montre :** l'`upgrade` a livré la 1.1 en créant une révision 2 ; Helm garde la révision 1 et toutes les valeurs données, mot de passe compris (lisible par qui lit les Secrets du namespace).

Revenez à la révision 1 :

> **À savoir – `helm rollback`** : `helm rollback <release> <révision>` réinstalle les manifests et les valeurs d'une révision précédente, en créant une **nouvelle** révision.

**Pourquoi :** si la nouvelle version pose problème, Helm revient à une révision précédente en une commande, avec exactement ses valeurs.

```bash
# Revenir à la révision 1 et attendre que tout soit prêt
helm -n huiteo-preprod rollback huiteo 1 --wait
# Lire de nouveau la version de l'API
curl -s http://10.10.0.11:30081/api/info | jq -r .version
# Afficher l'historique : le retour en arrière crée une nouvelle révision
helm -n huiteo-preprod history huiteo
```

**Attendu :** `Rollback was a success!` ; `1.0` ; révisions 1 et 2 `superseded`, révision 3 `deployed` avec `Rollback to 1`.

**Ce que ça montre :** une commande a suffi pour revenir à la 1.0. Le retour en arrière ne réécrit pas l'historique : il ajoute une révision 3, copie de la 1.

**Question 3** – Pourquoi faut-il redonner `-f values-preprod.yaml` et `--set db.motDePasse=…` à chaque `upgrade` ? Que propose `--reuse-values`, et quel est son piège ?

**Question 4** – Changez seulement le message (`--set messageAccueil="Groupes : -20 %"` dans un `upgrade`). Les pods de l'API redémarrent-ils ? Grâce à quelle ligne du chart ?

### 7. Désinstaller (5 min)

> **À savoir – `helm uninstall` et les volumes** : `helm uninstall` supprime les objets créés par la release et son historique. Le PVC de PostgreSQL, lui, a été créé par le StatefulSet (`volumeClaimTemplates`, TP 09), pas par Helm : il n'est pas supprimé, pour protéger les données.

**Pourquoi :** vous supprimez la release et regardez ce que Helm laisse derrière lui.

```bash
# Supprimer la release et tous les objets qu'elle a créés
helm -n huiteo-preprod uninstall huiteo
# Voir ce qui reste dans le namespace
kubectl -n huiteo-preprod get all,pvc
```

**Attendu :** `release "huiteo" uninstalled` ; il ne reste que `persistentvolumeclaim/donnees-postgres-0` en `Bound` (des pods en `Terminating` quelques secondes).

**Ce que ça montre :** Helm a supprimé tout ce qu'il avait créé, mais pas le disque de la base, fabriqué par le StatefulSet : un `uninstall` ne détruit pas les données.

**Question 5** – Est-ce un bien ou un mal ? Comment le supprimer, et que fallait-il faire pour le garder sciemment ?

> **À savoir – supprimer un namespace** : `kubectl delete namespace` supprime tout ce que contient le namespace, PVC compris ; avec `local-path` (politique `Delete`, TP 09), les données sont effacées.

**Pourquoi :** supprimer le namespace efface tout ce qu'il contient, PVC compris : la préproduction disparaît entièrement.

```bash
# Supprimer le namespace de préproduction et tout ce qu'il contient
kubectl delete namespace huiteo-preprod
```

**Attendu :** `namespace "huiteo-preprod" deleted` (après quelques secondes).

**Ce que ça montre :** la préproduction a entièrement disparu, données comprises ; la production, dans `huiteo`, reste intacte.

## Questions de fin

6. Le chart Huiteo et les manifests de `k8s/` décrivent la même application : lequel garder pour la production, et pourquoi ?
7. Où publier le chart pour que d'autres équipes l'installent avec `helm install` ?

## Bonus

> **À savoir – publier un chart** : `helm package` fabrique une archive `.tgz` du chart, qu'un registre OCI comme `ghcr.io` peut stocker à côté des images (`helm push`). Un **plugin** ajoute une commande à Helm.

- `helm package helm/huiteo` puis `helm push huiteo-0.1.0.tgz oci://ghcr.io/<compte>/charts` (après `helm registry login ghcr.io`).
- `helm upgrade --install` : une seule commande pour la première installation et les suivantes, idéale en CI.
- `helm diff` (un plugin) : voir ce qu'un `upgrade` changerait.
