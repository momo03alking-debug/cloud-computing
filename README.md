# Storingsmelder mohammed abusulttan r1121088

1. Clonen van de repo

git clone https://github.com/momo03alking-debug/cloud-computing.git
cd cloud-computing

2. Opzetten op een Kubernetes-cluster

kubectl apply -f k8s/

3. Pods controleren

kubectl get pods

4. Applicatie openen

kubectl port-forward service/storingsmelder 8000:80

Ga daarna naar http://localhost:8000/health of http://localhost:8000 in je browser.

---

Vorige opzet met Docker Compose:

2. Een .env file aanmaken

cp .env.example .env

Vul de variabelen in.

3. Starten van applicatie

docker compose up -d --build

4. Ga naar de web pagina

Ga naar http://localhost:8000


