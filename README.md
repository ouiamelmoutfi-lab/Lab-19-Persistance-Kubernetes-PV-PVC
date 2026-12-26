# Lab 19 — Persistance des données avec Kubernetes : Volumes, PV et PVC

Manifestes Kubernetes complets et application Spring Boot JPA/MySQL conformes aux consignes originales : `demo-emptydir.yaml`, `pv-mysql.yaml` (`10Gi`, `Retain`), `pvc-mysql.yaml`, `mysql-test.yaml`, `mysql-deployment.yaml`, `mysql-service.yaml`, `spring-deployment.yaml`, `spring-service.yaml`, `storageclass-fast.yaml`, `pvc-dynamic.yaml`, et `spring-mysql-app/`.

## Exécution

```bash
kubectl apply -f pv-mysql.yaml -f pvc-mysql.yaml
kubectl get pv,pvc
kubectl create secret generic mysql-pass --from-literal=password=<MOT_DE_PASSE>
kubectl apply -f mysql-deployment.yaml -f mysql-service.yaml
kubectl apply -f spring-deployment.yaml -f spring-service.yaml
kubectl delete pod -l app=spring-demo   # test de persistance
```

## Captures

**Figure 01 — Empaquetage Maven de `spring-mysql-app` et validation des manifestes YAML.**

![Maven et manifestes K8s](captures/01-maven-et-manifestes-k8s.png)

> **Remarque :** Aucun cluster Kubernetes actif n'était configuré sur ce poste lors de la génération. Les tests de binding PV/PVC, de persistance MySQL et l'exercice final nécessitent un cluster actif.

**Figure 02 — Audit structurel complet des manifestes Kubernetes (PyYAML).**

![Audit manifestes K8s](captures/02-audit-manifestes.png)

## Captures GitHub réelles

**Page principale du dépôt GitHub.**

![Dépôt GitHub](captures/03-github-repo.png)
