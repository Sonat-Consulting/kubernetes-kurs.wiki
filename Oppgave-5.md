I denne delen skal vi sette opp elasticsearch med kibana for logging. Vi skal også sette opp flutend som et daemonSet som plukker opp logger til alle containere og sender dem til elasticsearch clusteret vi skal sette opp. Vi gjenbruker applikasjonen vi deployet i [Oppgave 4](./Oppgave-4)

TODO: Legg inn editering av elk.yml

elasticsearch-0.elasticsearch.john.svc.cluster.local

podname.statefulsetname.namespacename.svc.cluster.local

## Oppgave 5a - Editere elk.yml

Før du begynner på denne oppgaven, må du editere cloud/elk.yml filen. På linje 52 er det spesifiesert dns navn på alle noder i elasticsearch-klusteret du skal til å sette opp. Her må du legge inn navnet på ditt namespace i [dittnamespace] plassholderen (husk å fjerne brackets []). Dette skal gjøres for elasticsearch-0, elasticsearch-1 og elasticsearch-2, så det kan være du må scrolle litt i editoren din.

![elk_config](./oppgave5/01_es_config.png)


## Oppgave 5b - Deploye elk stack

```
kubectl apply -f cloud/02/elk.yml
```
![elk_apply](./oppgave5/02_elk_apply.png)

## Oppgave 5c - Liste services
Se etter kibana, denne servicen skal ha fått en lang public dns fra route53 på aws. Kopier denne ut og lim den inn i nettlesren din
```
kubectl get svc -o wide
```

TODO: lim inn service output

TODO: Lim inn kibana bilde 


## Oppgave 5d - Deploye fluentd for logging

Fluentd er et DaemonSet, dvs alle noder vil få en fluentd pod. Denne tar imot logger fra alle docker containere og vil kunne sende dette til et elasticsearch cluster.


```
kubectl apply -f cloud/03/fluentd.yml
```

## Oppgave 5e - Sjekke tilstand på cluster



## Oppgave 5f - Opprette index pattern