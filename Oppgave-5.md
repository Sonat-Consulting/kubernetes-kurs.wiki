I denne delen skal vi sette opp elasticsearch med kibana for logging. Vi skal også sette opp flutend som et daemonSet som plukker opp logger til alle containere og sender dem til elasticsearch clusteret vi skal sette opp. Vi gjenbruker applikasjonen vi deployet i [Oppgave 4](./Oppgave-4), så ikke fjerne oppsett herfra.


## Oppgave 5a - Editere elk.yml

I dette steget skal du editere cloud/02/elk.yml filen. Bla deg ned til StatefulSet definisjonen for elasticsearch, her må du bytte ut alle [dittnamespace] med det du valgte i [Oppgave 4](./Oppgave-4). 

![elk_config](./oppgave5/01_es_config.png)

```
value: "elasticsearch-0.elasticsearch.[dittnamespace].svc.cluster.local,elasticsearch-1.elasticsearch.[dittnamespace].svc.cluster.local,elasticsearch-2.elasticsearch.[dittnamespace].svc.cluster.local"
```

*Byttes da til (husk dette er et eksempel, bytt ut "john" med ditt namespace navn):*

```
value: "elasticsearch-0.elasticsearch.john.svc.cluster.local,elasticsearch-1.elasticsearch.john.svc.cluster.local,elasticsearch-2.elasticsearch.john.svc.cluster.local"
```

## Oppgave 5b - Deploye elk stack
I dette steget skal du kjøre deployment av et elasticsearch cluster, som bruker StatefulSet typen til kubernetes. Det vil også bli rullet ut et kibana dashboard, der du kan aksessere data som blir lagret til elasticsearch.

```
kubectl apply -f cloud/02/elk.yml
```
![elk_apply](./oppgave5/02_elk_apply.png)

## Oppgave 5c - Liste services
Se etter kibana, denne servicen skal ha fått en lang public dns fra route53 på aws. Kopier denne ut og lim den inn i nettleseren din

**1. Liste ut services med navn kibana**
```
kubectl get svc kibana -o wide
```

![service kibana](./oppgave5/03_kibana_service.png)


**2. Kopier dns navnet og lim dette inn i nettleseren din**

![kibana](./oppgave5/04_kibana.png)

## Oppgave 5d - Sjekke tilstand på cluster

**1. Liste ut pods**

```
kubectl get pods
```
![kibana pods](./oppgave5/06_pods_kibana.png)

**2. Velge en av kibana poddene og logge inn på denne**

Logge på en av kibana instansene. Huske å benytte en av poddene fra forrige steg.

```
kubectl exec -it kibana-86fff65cd-ccjsd bash
```

Så kan du kjøre helse sjekk på clusteret

```
curl elasticsearch:9200/_cluster/health?pretty
```

![kibana health](./oppgave5/07_kibana_cluster_health.png)



## Oppgave 5e - Deploye fluentd for logging

Fluentd er et DaemonSet, dvs alle noder vil få en fluentd pod. Denne tar imot logger fra alle docker containere og vil kunne sende dette til et elasticsearch cluster.


```
kubectl apply -f cloud/03/fluentd.yml
```
![fluentd](./oppgave5/05_fluentd_apply.png)

## Oppgave 5f - Opprette index pattern

I forrige steg aktiverte vi logging fra alle pods i kubernetes clusteret vårt. I denne delen skal vi opprette et index pattern i kibana. Så vi kan finne logger via kibana.

**1. Liste ut services med navn kibana**
```
kubectl get svc kibana -o wide
```

![kibana svc](./oppgave5/03_kibana_service.png)

**2. Åpne dns i nettleseren din**

![kibana browser](./oppgave5/04_kibana.png)

**3. Trykk på "managment"**

Når fanen åpner seg, trykker du på "Index Patterns"

![kibana man](./oppgave5/08_kibana_man.png)

**4. Trykk på "Index Patterns"**

![kibana index patt](./oppgave5/09_index_pattern.png)

**5. Fyll ut "index pattern" som på bildet under**

![kibana index pattern done](./oppgave5/10_kibana_index_pattern_done.png)

Velg så "Time filter" som følger:

![Time filter](./oppgave5/11_kibana_time_filter.png)

Dette vil resultere i en oppsummeringsside som ser slik ut:

![done well almost](./oppgave5/12_kibana_done.png)

**6. Åpne kibana "Discover" og lek deg litt rundt**

![log1](./oppgave5/13_log1.png)

![log2](./oppgave5/14_log_2.png)


*Da er du helt ferdig med alle oppgavene*

*Se i cloud/extra om du har lyst å leke med en annen applikasjon*