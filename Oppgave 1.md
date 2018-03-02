# 1. Pod
Også kalt en "naked pod" siden den ikke blir håndtert av en Deployment. Dersom du åpner minikube/01/cheatsheetPod.yml, vil du se at "Kind" er satt til "Pod". Så en create/apply på denne filen vi opprette en Pod

```
kubectl apply -f minikube/01/cheatsheetPod.yml
```

## Oversikt over pods
```
kubectl get pods
```
Når denne kommandoen er kjørt, vil du se noe tilsvarende som på bildet under

![pods](./oppgave1/01_pods.png)

## Kjøre port forward mot pod
Når du kjører portfoward må du spesifisere hvilken pod du går mot og porter slik "local:ekstern"

```
kubectl port-forward cheatsheet 5000:80
```
Dette vil kjøre opp port-forwardingen i forgrunnen og vil se slik ut

![port](./oppgave1/01_pods.png)

Åpne localhost:5000 i nettleseren din

TODO: PUTT BILDE av nettleseren her