# Deployment
En deployment håndterer et sett med pods og gjør det mulig å oppskalere/nedskalere en applikasjon. I denne oppgaven skal vi deploye samme applikasjon som i "oppgave1", men denne gangen på rett måte via en "Deployment"

Før vi begynner må kan du slette podden fra forrige oppgave

```
kubectl delete pod cheatsheet
```

## Oppgave 2a
Deploye en deployment

```
kubectl apply -f minikube/02/cheatsheetDeployment.yml
```

### Oversikt over pods
```
kubectl get pods
```

#TODO: PUTT BILDE HER

### Oversikt over deployments

```
kubectl get deployments
```

TODO: putt bilde her

## Oppgave 2b 
 Denne gangen skal vi ikke kjøre port-forwarding som i "Oppgave 1". Her skal vi se på services og hvordan disse kan eksponeres via minikube.

### Liste ut services


```
kubectl get services
```

TODO: PUTT BILDE av svc her

Her kopierer du ut navnet på services og skriver følgende:

```
minikube service cheetsheet
```
Dette vil åpne nettleseren din og vise cheatsheet applikasjonen på en ip addrese på minikube, som kan nåes fra utsiden av virtualbox.

TODO: Legg til skjermbilde her