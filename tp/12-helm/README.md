# TP 12 – Industrialiser avec Helm

| Durée | Branche | Correction |
|-------|---------|------------|
| 60 min (15h30 – 16h30) | `tp-12-helm` | `solutions/12-helm/` (`README.md` et `helm/huiteo/`) |

Le TP se termine à 16h30 : la clôture (QCM, synthèse, évaluation) occupe les 30 dernières minutes.

## L'incident

> Vendredi, 14h. Léa veut une préproduction pour que le groupement d'études teste les rendez-vous à plusieurs signataires. Karim copie `k8s/` dans `k8s-preprod/`, change le namespace dans 12 fichiers, le message d'accueil, le NodePort, le nombre d'API… et en oublie deux : la préproduction écrit dans la base de production. Il faut un seul modèle, et des valeurs par environnement.

## Objectifs

- Utiliser Helm comme client : dépôts, charts, releases.
- Lire la structure d'un chart : `Chart.yaml`, `values.yaml`, `templates/`, helpers.
- Compléter le chart de Huiteo et l'installer avec des valeurs propres à la préproduction.
- Gérer le cycle de vie d'une release : install, upgrade, history, rollback, uninstall.

## Point de départ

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

### 1. Helm, vous l'avez déjà utilisé (8 min)

Le lab a installé Traefik et Headlamp avec Helm :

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

**Attendu :** deux releases, `traefik` (namespace `traefik`) et `headlamp` (namespace `headlamp`), au statut `deployed` ; deux dépôts, `traefik` (`https://traefik.github.io/charts`) et `headlamp` ; une ligne `traefik/traefik` avec sa version de chart et sa version d'application ; au moins une révision `deployed` ; enfin `USER-SUPPLIED VALUES:` suivi des valeurs du lab (`gatewayClass`, `ingressClass`, `providers`, `service` avec l'adresse `10.10.0.200`).

**Question 1** – Que sont un **chart**, une **release**, un **repository** ? D'où viennent les valeurs affichées par `get values` ?

### 2. La structure d'un chart (7 min)

Si vous êtes en retard, sautez ce premier bloc et passez directement au chart de Huiteo, plus bas.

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

**Pourquoi :** vous lisez la carte d'identité du chart, ses valeurs par défaut et ses fonctions communes avant de le compléter.

```bash
# Afficher la carte d'identité du chart et ses valeurs par défaut
cat tp/12-helm/huiteo/Chart.yaml tp/12-helm/huiteo/values.yaml
# Afficher les fonctions communes (étiquettes, image) utilisées par les modèles
cat tp/12-helm/huiteo/templates/_helpers.tpl
```

**Attendu :** `Chart.yaml` (`name: huiteo`, `version: 0.1.0`, `appVersion: "1.0"`), puis `values.yaml` (`messageAccueil`, `db`, `api`, `front`, `ingress`) ; enfin `_helpers.tpl` avec les deux définitions `huiteo.labels` et `huiteo.image`.

Repérez `{{ .Values.… }}`, `{{ .Release.Name }}`, `{{ include "huiteo.labels" . | nindent 4 }}`.

### 3. Compléter le chart (15 min)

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

| TODO | Fichier | Remplacez le `{{ fail … }}` par |
|------|---------|---------------------------------|
| 1 | `helm/huiteo/templates/api.yaml` | `{{ .Values.api.replicas }}` |
| 2 | `helm/huiteo/templates/configuration.yaml` | `{{ .Values.messageAccueil \| quote }}` |
| 3 | `helm/huiteo/templates/front.yaml` | `{{ include "huiteo.image" .Values.front }}` |

> Dans le fichier, la barre verticale du TODO 2 s'écrit sans antislash : `{{ .Values.messageAccueil | quote }}` (l'antislash n'existe que pour l'affichage du tableau).

Attendu : `1 chart(s) linted, 0 chart(s) failed`. Regardez le résultat :

**Pourquoi :** vous vérifiez, sans rien installer, que les trois valeurs complétées arrivent bien dans les manifests produits.

```bash
# Produire les manifests et ne garder que les types d'objets, les images, les nombres de pods et le message
helm template huiteo helm/huiteo --namespace huiteo-preprod | grep -E '^kind:|image:|replicas:|MESSAGE'
```

**Attendu :** les lignes `kind:` des objets (`Secret`, `ConfigMap`, quatre `Service`, deux `Deployment`, un `StatefulSet`), `MESSAGE_ACCUEIL: "Bienvenue sur Huiteo"`, `replicas: 2` pour l'API et `replicas: 1` pour le site et PostgreSQL, et les images `ghcr.io/iamatj/huiteo-api:1.0`, `ghcr.io/iamatj/huiteo-front:1.0`, `mirror.gcr.io/library/postgres:17-alpine`.

### 4. Les valeurs de la préproduction (5 min)

Créez `helm/huiteo/values-preprod.yaml` :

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

### 5. Installer (8 min)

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

### 6. Mettre à jour, revenir en arrière (12 min)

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

- `helm package helm/huiteo` puis `helm push huiteo-0.1.0.tgz oci://ghcr.io/<compte>/charts` (après `helm registry login ghcr.io`).
- `helm upgrade --install` : une seule commande pour la première installation et les suivantes, idéale en CI.
- `helm diff` (un plugin) : voir ce qu'un `upgrade` changerait.
