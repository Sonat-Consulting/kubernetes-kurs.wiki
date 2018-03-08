# Minikube intro

Denne delen løser vi i plenum. Her kjører vi opp cheatsheet applikasjonen på minikube.

TODO: Legg inn bilde av cheathseet

## 1. Starte minikube
```
minikube start
```

## 2. Deploye cheatsheet
```
kubectl run cheat --port=80 --image=sonatconsulting/kubernetes-cheat:0.1
```

## 3. Liste deployments
```
kubectl get deployment
```

## 4. Liste pods
```
kubectl get pod
```

## 5. Liste services
```
kubectl get service
```
## 6. eksponere deployment
```
kubectl expose deployment cheat --type=NodePort
```

## 7. Liste services
```
kubectl get service
```

## 8. List services på minikube
```
minikube service list
```

## 9. Åpne servicen i nettleseren via minikube
```
minikube service cheat
```


## 10. Oppgradere image versjon 
```
kubectl set image deployment/cheat cheat=sonatconsulting/kubernetes-cheat:1.2
```

