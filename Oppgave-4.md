## Oppgave 4a - Context

Vi har satt opp et cluster på AWS (Amazon Web Services) for å få tilgang til dette må du laste ned en context fil. Denne finner du her: https://files.skaugeweb.net/

## Oppgave 4b - Koble opp mot aws cluster

I eksempelet under har jeg lagt aws.yml filen i katalogen **/Users/Modulus/.kube.aws**. Du referer til området hvor du har lagret filen når du gjennomfører oppgaven. Clusteret heter k8s.skaugeweb.net og der knyttet til et domene som er registert på vår aws konto.

**Legge in miljøvariabel for context**
Guide for å sette opp context finnes både til Mac og Windows under.

[Contexts](./Context)

```
kubectl config get-contexts 
```
![contexts](./oppgave4/02_contexts.png)

For å bruke k8s.skaugeweb.net clusteret
```
kubectl config use-context k8s.skaugeweb.net 
kubectl get nodes
```

## Oppgave 4c - Namespaces

Før du begynner å løse oppgaver her, **må** du opprette og aktivere et namespace

**1. Opprette namespace**

```
kubectl create namespace "dittnavn"
```
![create namespace](./oppgave4/02_namespace_created.png)

**2. Aktivere namespace**

```
kubectl config set-context k8s.skaugeweb.net --namespace="dittnavn" 
```
![use namespace](./oppgave4/03_use_namespace.png)

**3. Liste context med aktivt namespace**

```
kubectl config get-contexts 
```
![context with ns](./oppgave4/04_config_with_ns.png)


## Oppgave 4d - Deployment av cheatsheet på aws

I denne delen skal du deploye cheatsheet applikasjonen på aws og kjøre port-forwarding til en av poddene som blir opprettet.

```
 kubectl apply -f cloud\01\cheatsheetDeployment.yml
```

![deploycheat](./oppgave4/02_aws_cheat.png)

## Oppgave 4e - Port forwarding

**1. Liste ut podder**

```
kubectl get pods
```

![pods](./oppgave4/03_aws_pods.png)

**2. Port forwarde**

Husk å bytte ut pod-navnet med det du får på utlistingen fra forrige steg

```
kubectl port-forward cheatsheet-6f4bbbf658-6vxlj 5000:80
```

![port](./oppgave4/04_aws_port.png)

**3. Åpne localhost:5000 i nettleseren din**

![browser](./oppgave4/05_localhost.png)

*Trykk ctrl+c når du er ferdig*




## Oppgave 4f - Deployment av guestbook

I denne delen av oppgaven, skal du deploye samme applikasjon som i forrige oppgave. Men vi har lagt på flere instillinger med tanke på cpu og minne begrensninger. Her i denne delen av oppgavene, er også alt av konfigurasjon lagt inn i en enkelt fil.


**1. Deploye gjestebok applikasjonen**

```
kubectl apply -f cloud/01/guestbook.yml
```
![guestbook apply](./oppgave4/07_guestbook_output.png)

**2. Liste ut services**

Her lister vi ut servis, legg til "-o wide" flagget for å vise all tekst. Dette er for å se hele dns navnet på frontend servicen.
```
kubectl get services -o wide
```
![guestbook svc](./oppgave4/08a_service_wide.png)

**3. Åpne frontend i nettleseren**

Kopier ut urlen til frontend servicen og lim denne inn i nettleseren.

![guestbook gui](./oppgave4/08b_guestbook_gui.png)

**4. Registrer noen meldinger**

![messages](./oppgave4/09_guestbook_gui_messages.png)

## Oppgave 4g - Skalere frontend og backend

I denne oppgaven skal dere skalere frontend og backend poddene, dette gjøres via editering av filen "cloud/01/guestbook.yml". Åpne denne i en editor du har tilgjengelig.

**1. Skalere opp frontend**

Scroll til du finner Deployment spesifikasjonen for "frontend". Endre replicas fra 1 til 3

![before scale front](./oppgave4/10_guestbook_before_scaling.png)

Denne skal nå se slik ut:

![after scale front](./oppgave4/11_guestbook_after_scaling.png)

**2. Skalere opp backend**

Scroll til du finner deployment for "redis-slave". Endre replicas fra 1 til 3

![before scale back](./oppgave4/12_redis_slave_before_scaling.png)

Denne skal nå se slik ut:

![after scale back](./oppgave4/13_redis_slave_after_scaling.png)

Lagre filen og gjør klar til å kjøre ut oppdateringen.

**3. Oppdatere replicas**

```
kubectl apply -f cloud/01/guestbook.yml
```

![apply after](./oppgave4/14_guestbook_scaling_apply.png)


**4. Liste ut deployments og pods etter skalering**

```
kubectl get deployment
```
![deployments](./oppgave4/15deployment_after_scaling.png)

```
kubectl get pods
```
![pods](./oppgave4/16_pods_after_scaling.png)

**5. Logge på en redis pod og liste ut meldinger**

Husk å bytte ut podden i exec kommandoen med en pod du finner i din liste.

```
kubectl get pods
kubectl exec -it redis-slave-626262626123123-qmr bash
redis-cli get messages
```
![redis messages](./oppgave4/17_redis_cli_messages.png)

*For å logge av skriv "exit"*

Du er nå ferdig med oppgave 4. Ikke slette noen av tingene du har opprettet i denne oppgaven, de skal gjenbrukes i [Oppgave 5](./Oppgave-5)




