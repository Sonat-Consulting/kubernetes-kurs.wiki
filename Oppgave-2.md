# Deployment
En deployment håndterer et sett med pods og gjør det mulig å oppskalere/nedskalere en applikasjon. I denne oppgaven skal vi deploye samme applikasjon som i [Oppgave 1](./Oppgave-1), men denne gangen på rett måte via en "Deployment"

Før vi begynner kan du slette podden fra forrige oppgave

```
kubectl delete pod cheatsheet
```

## Oppgave 2a

I denne delen skal du rulle ut en deployment av cheatsheet applikasjonen fra [Oppgave 1](./Oppgave-1,)

**1. Deployment**

```
kubectl apply -f minikube/02/cheatsheetDeployment.yml
```
![deployment](./oppgave2/01_deployment.png)

**2. Oversikt over pods**

```
kubectl get pods
```
![pods](./oppgave2/02_pods.png)

**3. Oversikt over deployments**

```
kubectl get deployments
```
![deployments](./oppgave2/03_deployments.png)

## Oppgave 2b 
 Denne gangen skal vi ikke kjøre port-forwarding som i [Oppgave 1](./Oppgave-1). Her skal vi se på services og hvordan disse kan eksponeres via minikube.

**1. Liste ut services**

```
kubectl get services
```
![services](./oppgave2/04_services.png)


**2. Aksess til service fra browser**
Her kopierer du ut navnet på services og skriver følgende:

```
minikube service cheetsheet
```
Dette vil åpne nettleseren din og vise cheatsheet applikasjonen på en ip addrese på minikube, som kan nåes fra utsiden av virtualbox.

![minikube](./oppgave2/05_minikube.png)

Du er nå ferdig  med oppgave 2