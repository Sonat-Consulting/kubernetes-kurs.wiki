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

## Oppgave 3e - Åpne applikasjonen
Nå skal du åpne applikasjonen og registrere data i denne.

**1. Liste ut services**

```
kubectl get services
```
![svc](./oppgave3/06_services.png)

**2. Åpne frontend servicen via minikube**

Når du skal åpne service frontend i nettleseren din, må du benytte deg av minikube. Dette må gjøres siden noden din kjører inne i en VM, og ip adressene som blir tildelt en service med ClusterIP/NodePort ikke kan nåes fra utsiden. I allefall ikke uten hjelp.

```
minikube service frontend
```

![service mini](./oppgave3/07_minikube.png)

evt. kan du liste ut urlen slik

```
minikube service frontend --url
```

![browser](./opppgave3/08_browser.png)



**3. Registrer noen meldinger i applikasjonen**

![messages](./oppgave3/09_Messages.png)

