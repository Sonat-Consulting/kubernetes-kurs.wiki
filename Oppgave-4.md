## Oppgave 4a - Context

Vi har satt opp et cluster på AWS (Amazon Web Services) for å få tilgang til dette må du laste ned en context fil. Denne finner du her: https://files.skaugeweb.net/



## Oppgave 4b - Koble opp mot aws cluster
I eksempelet under har jeg lagt aws.yml filen i katalogen **/Users/Modulus/.kube.aws**. Du referer til området hvor du har lagret filen når du gjennomfører oppgaven. Stien i --kubeconfig under er bare for å vise et eksempel. Clusteret heter k8s.skaugeweb.net og der knyttet til et domene som er registert på vår aws konto.

```
kubectl config get-contexts --kubeconfig=/Users/Modulus/.kube/aws.yml
```
![contexts](./contexts/4_contexts.PNG)

For å bruke k8s.skaugeweb.net clusteret
```
kubectl config use-context k8s.skaugeweb.net --kubeconfig=/Users/Modulus/.kube.yml
kubectl get nodes
```

## Oppgave 4c - Namespaces
Før du begynner å løse oppgaver her, må du opprette og aktivere et namespace

**For å opprette namespace**
```
kubectl create namespace "dittnavn"
```

**For å aktivere namespace**
```
kubectl set-context k8s.skaugeweb.net --namespace="dittnavn" --kubeconfig=/Users/Modulus/.kube.yml
```

**For å liste context med aktivt namespace**
```
kubectl config get-contexts --kubeconfig=/Users/Modulus/.kube.yml
```
TODO: Putt bilde av context liste


## Oppgave 4d - Deployment av cheatsheet på aws
I denne delen skal du deploye cheatsheet applikasjonen på aws og kjøre port-forwarding til en av poddene som blir opprettet.

## Oppgave 4e - Port forwarding



## Oppgave 4f - Deployment og skalering av guestbook
I denne delen av oppgaven, skal du deploye samme applikasjon som i forrige oppgave. Men vi har lagt på flere instillinger med tanke på cpu og minne begrensninger. Her i denne delen av oppgavene, er også alt av konfigurasjon lagt inn i en enkelt fil.

```
kubectl apply -f cloud/01/guestbook.yml
```

TODO: Lim inn bilde av resultat her

