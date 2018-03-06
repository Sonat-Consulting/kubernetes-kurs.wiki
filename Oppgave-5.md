I denne delen skal vi sette opp elasticsearch med kibana for logging. Vi skal også sette opp flutend som et daemonSet som plukker opp logger til alle containere og sender dem til elasticsearch clusteret vi skal sette opp. Vi gjenbruker applikasjonen vi deployet i [Oppgave 4](./Oppgave-4)

TODO: Legg inn editering av elk.yml

elasticsearch-0.elasticsearch.john.svc.cluster.local

podname.statefulsetname.namespacename.svc.cluster.local

## Oppgave 5a - Deploye elk stack

```
kubectl apply -f cloud/02/elk.yml
```

TODO: Lim in output bilde her

## Oppgave 5b - Liste services
Se etter kibana, denne servicen skal ha fått en lang public dns fra route53 på aws. Kopier denne ut og lim den inn i nettlesren din
```
kubectl get svc -o wide
```

TODO: lim inn service output

TODO: Lim inn kibana bilde 


## Oppgave 5c - Klargjøre deploy av fluentd

Editer cloud/03/fluentd.yml, legg inn ditt namespace navn

## Oppgave 5d - Deploye fluentd for logging

Fluentd er en DaemonSet, dvs alle podder vil få en fluentd container. Denne tar imot logger fra alle docker containere og vil kunne sende dette til et elasticsearch cluster.



```
kubectl apply -f cloud/03/fluentd.yml
```