# Oppgave 3 
I denne oppgaven skal vi deploye en gjestebok applikasjon på Minikube. Denne applikasjonen består av 4 elementer.

1. Backend deployment
2. Backend service
3. Frontend deployment
4. Frontend service

Denne applikasjonen består av en enkel php-frontend og en redis backend. Vi skal deploye denne applikasjonen i 2 deler.

![application](./oppgave3/09_Messages.png)


## Oppgave 3a - Deploye backend

```
kubectl apply -f minikube/03/backend.yml
```
![backend](./oppgave3/01_DeployBack.png)

## Oppgave 3b -  Liste ut pods
TODO: mere utfyllende tekst

```
kubectl get pods
```

![pods1](./oppgave3/03_pods.png)

## Oppgave 3c Liste ut deployments

```
kubectl get deployments
```
![deployments1](./oppgave3/04_deployments.png)


## Oppgave 3d - Deploye frontend

```
kubectl apply -f minikube/03/frontend.yml
```
![frontend](./oppgave3/02_DeployFront.png)