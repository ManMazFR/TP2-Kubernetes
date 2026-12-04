# TP2 Kubernetes — Pods, Deployments, Services, Volumes et Scheduling

Dépôt des manifests YAML utilisés pour le TP2.

## Environnement

- Windows, Docker Desktop, WSL 2
- Minikube v1.39.0, profil `tp2`, deux nœuds `tp2` et `tp2-m02`
- Kubernetes v1.37.0, CNI Kindnet

## Index

| Exercice | Fichier dans `tp2/` |
|---|---|
| 0.2 | 00-namespace.yaml |
| 1.1–1.2 | 01-pod-web.yaml, 02-deployment-web.yaml |
| 2.1 | 03-pod-sidecar.yaml |
| 2.2 | 04-pod-init.yaml |
| 3.2 | 03-2-replicaset.yaml |
| 4.1–4.3 | 04-1-api.yaml |
| 4.4 | 04-4-api-recreate.yaml |
| 5.1–5.4 | 05-1-service-api.yaml |
| 5.5 | 05-5-portal.yaml |
| 6 | 06-1-namespaces.yaml, 06-1-api.yaml |
| 7.2 | 07-2-hostpath.yaml |
| 7.3 | 07-3-files.yaml |
| 8.1 | 08-1-nodename.yaml |
| 8.2 | 08-2-nodeselector.yaml |
| 8.3 | 08-3-affinity.yaml |
| 9 | 09-intranet.yaml |

## Ordre de déploiement

Appliquer les fichiers par exercice. Le portail de l’exercice 5.5 et celui du défi final utilisent le même NodePort 30080. Libérer ce port avant le défi et vérifier que le nœud de stockage porte le label `role=storage`.
