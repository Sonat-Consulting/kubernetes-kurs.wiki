# Minikube intro

Vi har laget en applikasjon med navn cheatsheet, denne lister ut kommandoene dere vil få bruk for under kurset og litt til.
Denne oppgaven løser vi i plenum. Her kjører vi opp cheatsheet applikasjonen på minikube.

![02_image](./mini/02_cheat.png)

<<<<<<< HEAD

=======
>>>>>>> 23e1178c705350d19924dc1c9be2d7899f44c318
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
Dette vil se ut som dette
![01_image](./mini/01_cheat.png)
Her mangler det tydeligvis noe...


## 10. Oppgradere image versjon 
```
kubectl set image deployment/cheat cheat=sonatconsulting/kubernetes-cheat:1.2
```

## 11. Oppdatere nettleseren
Du trenger bare å oppdatere nettleseren din, for å treffe oppdatert applikasjon. Du vil da se noe som ser slik ut:

![02_image](./mini/02_cheat.png)
