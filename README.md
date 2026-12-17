# Storingsmelder

Een klein meldingensysteem voor storingen. De applicatie draait op Kubernetes,
met een PostgreSQL-database ernaast. Het image komt van
`ghcr.io/thibaultucll/storingsmelder` (publiek).

## Wat je nodig hebt

- Een draaiende Kubernetes-cluster (bv. Docker Desktop of kind)
- `kubectl`, ingesteld op die cluster (`kubectl get nodes` toont een node met status `Ready`)
- `git`

## Wat er in `k8s/` staat

| Bestand | Wat |
|---|---|
| `deployment.yaml` | De applicatie: 2 replicas van `storingsmelder:1.0`, luistert op poort 8000 |
| `service.yaml` | Service `storingsmelder`: poort 80 naar poort 8000 van de applicatie |
| `db-deployment.yaml` | De database: 1 replica van `postgres:17` |
| `db-service.yaml` | Service `db` op poort 5432. De applicatie vindt de database via deze naam |

## Opzetten op een cluster

1. Clone de repo en ga in de map staan:

   ```bash
   git clone https://github.com/ThibaultUcll/cloud-computing.git
   cd cloud-computing
   ```

2. Maak een lege namespace aan en zet alles erin:

   ```bash
   kubectl create namespace proef
   kubectl apply -f k8s/ -n proef
   ```

3. Wacht tot alle Pods op `Running` staan:

   ```bash
   kubectl get pods -n proef -w
   ```

   Stoppen met Ctrl+C. De applicatie staat eerst even op `CrashLoopBackOff`,
   omdat ze sneller start dan de database. Kubernetes start ze opnieuw op tot de
   database klaar is. Na ongeveer een halve minuut draait alles.

4. Maak de applicatie bereikbaar vanaf je laptop. Dit commando blijft draaien:

   ```bash
   kubectl port-forward -n proef service/storingsmelder 8000:80
   ```

5. Open <http://localhost:8000> in je browser. Of controleer in een tweede venster:

   ```bash
   curl http://localhost:8000/health
   ```

   Daar hoort `{"opslag":"PostgreSQL","status":"ok"}` te staan.

6. Voor passwoord aan te passen in k8s/secret.yaml.

   ```bash
   openssl rand -hex 16 om een passwoord te genereren.
   ```


## Opruimen

Stop de port-forward met Ctrl+C en verwijder de namespace, met alles erin:

```bash
kubectl delete namespace proef
```

## Het loopt mis

- **Een Pod blijft op `CrashLoopBackOff`:** `kubectl logs -n proef <naam-van-de-pod>` zegt waarom.
- **Een Pod blijft op `ImagePullBackOff`:** de cluster kan het image niet ophalen. Kijk onderaan bij Events in `kubectl describe pod -n proef <naam-van-de-pod>`.
- **De applicatie vindt de database niet:** `kubectl get endpoints -n proef db` hoort een IP-adres te tonen. Staat er `<none>`, dan draait de database-Pod niet.

> Het databasewachtwoord staat nog leesbaar in `k8s/deployment.yaml` en
> `k8s/db-deployment.yaml`. Dat wordt in opdracht 3 een Secret.
