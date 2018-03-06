# Minikube intro

Denne delen løser vi i plenum. Her kjører vi opp cheatsheet applikasjonen på minikube.

TODO: Legg inn bilde av cheathseet

1. minikube start
2. kubectl run cheat --port=80 --image=sonatconsulting/kubernetes-cheat:0.1
3. kubectl get deployment
4. kubectl get pod
5. kubectl get service
6. kubectl expose deployment cheat --type=NodePort
7. kubectl get service
8. minikube service list
9. minikube service cheat
10. kubectl set image deployment/cheat cheat=sonatconsulting/kubernetes-cheat:0

