# Storingsmelder mohammed abusulttan r1121088

1. Clonen van de repo

```bash
git clone https://github.com/momo03alking-debug/cloud-computing.git
cd cloud-computing
```

2. Opzetten op een Kubernetes-cluster

```bash
kubectl apply -f k8s/
```

3. Pods controleren

```bash
kubectl get pods
```

4. Applicatie openen

```bash
kubectl port-forward service/storingsmelder 8000:80
```

Ga daarna naar http://localhost:8000/health of http://localhost:8000 in je browser.

---

Vorige opzet met Docker Compose:

2. Een .env file aanmaken

```bash
cp .env.example .env
```

Vul de variabelen in.

3. Starten van applicatie

```bash
docker compose up -d --build
```

4. Ga naar de web pagina

Ga naar http://localhost:8000

## Secret aanmaken
Kopieer `k8s/secret.example.yaml` naar `k8s/secret.yaml` en vul de waarden in voor je `kubectl apply -f k8s/` uitvoert.
