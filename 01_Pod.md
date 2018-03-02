# 1. Pod
Også kalt en "naked pod" siden den ikke blir håndtert av en Deployment. Dersom du åpner minikube/01/cheatsheetPod.yml, vil du se at "Kind" er satt til "Pod". Så en create/apply på denne filen vi opprette en Pod

```
kubectl apply -f minikube/01/cheatsheetPod.yml
```

## Oversikt over pods
```
kubectl get pods
```

#TODO: PUTT BILDE HER

## Kjøre port forward mot pod
Når du kjører portfoward må du spesifisere hvilken pod du går mot og porter slik "local:ekstern"

```
kubectl port-forward cheatsheet 5000:80
```


TODO: PUTT BILDE av nettleseren her