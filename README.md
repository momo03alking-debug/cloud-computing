$bt = '```'
@"
# Storingsmelder mohammed abusulttan r1121088

1. Clonen van de repo

$bt`bash
git clone [https://github.com/momo03alking-debug/cloud-computing.git](https://github.com/momo03alking-debug/cloud-computing.git)
cd cloud-computing
$bt

2. Opzetten op een Kubernetes-cluster

$bt`bash
kubectl apply -f k8s/
$bt

3. Pods controleren

$bt`bash
kubectl get pods
$bt

4. Applicatie openen

$bt`bash
kubectl port-forward service/storingsmelder 8000:80
$bt

Ga daarna naar http://localhost:8000/health of http://localhost:8000 in je browser.

---

Vorige opzet met Docker Compose:

2. Een .env file aanmaken

$bt`bash
cp .env.example .env
$bt

Vul de variabelen in.

3. Starten van applicatie

$bt`bash
docker compose up -d --build
$bt

4. Ga naar de web pagina

Ga naar http://localhost:8000
"@ | Set-Content -Path README.md -Encoding utf8
