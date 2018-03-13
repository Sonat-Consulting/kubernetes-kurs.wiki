# Oppgave 3 
I denne oppgaven skal vi deploye en gjestebok applikasjon på Minikube. Denne applikasjonen består av 4 elementer.

1. Backend deployment
2. Backend service
3. Frontend deployment
4. Frontend service

Denne applikasjonen består av en enkel php-frontend og en redis backend. Vi skal deploye denne applikasjonen i 2 deler.

![application](./oppgave3/09_Messages.png)


## Oppgave 3a - Deploye backend

Filen som inneholder backend komponentene, vil rulle ut en deployment og en service som eksponerer backend poddene.

```
kubectl apply -f minikube/03/backend.yml
```
![backend](./oppgave3/01_DeployBack.png)

## Oppgave 3b -  Liste ut pods
Her skal du liste ut alle podder du har tilgjengelig på minikube. Du vil se at du har en "redis-master" og et antall "redis-slave" podder.

```
kubectl get pods
```

![pods1](./oppgave3/03_pods.png)

## Oppgave 3c Liste ut deployments

Det ble også opprettet en deployment når du rullet ut backend. Disse kan du liste ut slik.

```
kubectl get deployments
```
![deployments1](./oppgave3/04_deployments.png)


## Oppgave 3d - Deploye frontend

Frontend delen, har både en deployment og en service slik som backen. Poddene som blir oppretet av denne deploymenten, konsumerer backenden via servicen i steg 3a.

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

Når du skal åpne service frontend i nettleseren din, må du benytte deg av minikube. 

```
minikube service frontend
```

![service mini](./oppgave3/07_minikube.png)

evt. kan du liste ut urlen slik

```
minikube service frontend --url
```

![url](./oppgave3/10_minikube_url.png)


![browser](./oppgave3/08_browser.png)



**3. Registrer noen meldinger i applikasjonen**

![messages](./oppgave3/09_Messages.png)

Du er nå ferdig med Oppgave 3