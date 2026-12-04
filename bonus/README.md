# Bonus – pour aller plus loin après la formation

Trois TP pour **maîtriser les bases de Kubernetes**, étape par étape, à faire à votre rythme, et une **cheat sheet** avec les commandes et les notions essentielles.

| Contenu | Sujet | Durée |
|---------|-------|-------|
| [`01-du-pod-au-deployment/`](01-du-pod-au-deployment/README.md) | Pod, ReplicaSet, Deployment, construits du plus petit au plus grand ; mise à jour progressive et retour arrière | 45–60 min |
| [`02-services-et-configuration/`](02-services-et-configuration/README.md) | labels, Services, DNS, port-forward, NodePort, ConfigMap, Secret | 50–60 min |
| [`03-diagnostiquer/`](03-diagnostiquer/README.md) | six pannes fréquentes à diagnostiquer et réparer | 45–60 min |
| [`cheat-sheet.md`](cheat-sheet.md) | Docker, Dockerfile, Compose, objets Kubernetes, kubectl, diagnostic, YAML, Helm, pièges | à garder sous la main |

Faites les TP **dans l'ordre** : chacun s'appuie sur le précédent.

## Comment démarrer

Sur la machine `client` du lab, ou sur n'importe quel poste où `kubectl` fonctionne avec un cluster (Docker Desktop, minikube, kind…) :

```bash
# Récupérer la branche bonus
cd ~/huiteo
git fetch
git stash -u
git checkout bonus
# Ouvrir le premier TP
cd bonus/01-du-pod-au-deployment
cat README.md
```

Si vous n'avez pas le dépôt sur votre poste, clonez-le d'abord :

```bash
git clone https://github.com/iamatj/docker-et-kubernetes-parcours-combine-remise-a-niveau-docker-et-mise-en-oeuvre-kubernetes.git ~/huiteo
```

Le plus confortable est de lire les énoncés sur GitHub (branche `bonus`, dossier `bonus/`) et de taper les commandes dans le terminal.

## Ce qui change par rapport aux TP de la formation

- Tout se passe dans un namespace à vous, **`bonus`**, sans toucher à Huiteo.
- Les applications sont de toutes petites images (`busybox`) qui affichent **leur nom et leur version** : on voit tout de suite quel pod répond.
- Chaque TP commence par **ce qu'il faut avoir en tête** et **les commandes utilisées**.
- Les **réponses** aux questions sont sous chaque question, à déplier : essayez d'abord de répondre.
- Le bonus 3 rend le namespace `bonus` à la fin, et vous ramène au namespace `default`.
