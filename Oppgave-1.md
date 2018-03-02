# Pod
Vi skal nå deploye en enkeltstående pod, også kalt en "naked pod" siden den ikke blir håndtert av en Deployment. Dersom du åpner minikube/01/cheatsheetPod.yml, vil du se at "Kind" er satt til "Pod". Så en create/apply på denne filen vi opprette en Pod

## Oppgave 1a - Deployment av pod
```
kubectl apply -f minikube/01/cheatsheetPod.yml
```

## Oppgave 1b - Oversikt over pods
```
kubectl get pods
```
Når denne kommandoen er kjørt, vil du se noe tilsvarende som på bildet under

![pods](./oppgave1/01_pods.png)

## Oppgave 1c - Kjøre port forward mot pod
Når du kjører portfoward må du spesifisere hvilken pod du går mot og porter slik "local:ekstern"

```
kubectl port-forward cheatsheet 5000:80
```

**Dette vil kjøre opp port-forwardingen i forgrunnen og vil se slik ut**

![port](./oppgave1/02_port.png)

**Åpne localhost:5000 i nettleseren din**

![web](./oppgave1/03_web.png)

### Ferdig!

Rekk opp hånden når du er ferdig