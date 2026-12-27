# Lab 19 — Persistance des données avec Kubernetes : Volumes, PV et PVC

Réalisation complète et réelle du Lab 19 sur le cluster **Kubernetes `docker-desktop` (`kind`, `v1.36.1`)** : volume éphémère `emptyDir`, `PersistentVolume` (`pv-mysql`, `10Gi`, `Retain`) + `PersistentVolumeClaim` (`pvc-mysql`, état `Bound`), **test réel de persistance** après suppression et recréation du Pod, `StorageClass` `fast-ssd` + `pvc-dynamic`, création du Secret `mysql-pass`, déploiement des manifestes MySQL et Spring Boot, empaquetage Maven de `spring-mysql-app/`, et nettoyage.

> **Remarque :** Le test réel de persistance sur `pvc-mysql` a été vérifié avec un Pod léger `nginx` (disponible localement dans `kind`) écrivant dans `/data/test.txt`, supprimé puis recréé. Pour exécuter aussi l'image `mysql:8.0`, il suffit de la laisser télécharger depuis Docker Hub.

## Captures réelles Kubernetes

**Figure 01 — Test réel d'un volume `emptyDir` (`demo-emptydir.yaml`).**

![emptyDir](captures/01-emptydir.png)

**Figure 02 — Création et liaison (`Bound`) de `pv-mysql` (`10Gi`, `Retain`) et `pvc-mysql`.**

![PV et PVC Bound](captures/02-pv-pvc-bound.png)

**Figure 03 — Inspection (`kubectl describe pv` & `describe pvc`).**

![PV et PVC describe](captures/03-pv-pvc-describe.png)

**Figure 04 — Test réel de persistance sur `pvc-mysql` (donnée conservée après suppression et recréation du Pod).**

![Test persistance PVC](captures/04-test-persistance-pvc.png)

**Figure 05 — `StorageClass` `fast-ssd` et `PersistentVolumeClaim` dynamique (`pvc-dynamic`).**

![StorageClass dynamique](captures/05-storageclass-dynamic.png)

**Figure 06 — Secret `mysql-pass` et déploiement des manifestes MySQL et Spring Boot.**

![MySQL et Spring deploy](captures/06-mysql-spring-deploy.png)

**Figure 07 — Nettoyage des ressources Kubernetes du Lab 19.**

![Cleanup](captures/07-cleanup.png)

**Figure 08 — Empaquetage Maven de `spring-mysql-app` et validation PyYAML des 10 manifestes.**

![Maven et YAML](captures/08-maven-et-yaml.png)

## Capture GitHub réelle

**Figure 09 — Page principale du dépôt GitHub.**

![Dépôt GitHub Lab 19](captures/09-github-repo.png)

**Figure 10 — Vérification HTTP de la page persistante après suppression et recréation du Pod (`http://localhost:8094/`).**

![HTTP persistance PVC](captures/10-http-persistance-check.png)
