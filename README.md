# Kubernetes Lab 21.

Name: Asia Etrat
Roll Number: 21

## What I Did
1. Created a simple website (index.html) with my name and roll number.
2. Built a Docker image: myweb:1.0
3. Created a Kind Kubernetes cluster named lab21.
4. Loaded the Docker image into the cluster.
5. Applied deployment.yaml and service.yaml. 3 pods started running.
6. Opened the website in browser using port-forward on localhost:8080. It showed Version 1.
7. Deleted one pod. Kubernetes automatically created a new pod. This is self-healing.
8. Scaled the deployment from 3 to 5 pods.
9. Changed the website to Version 2 and built a new image: myweb:2.0
10. Did a rolling update. The website updated to Version 2 without downtime.

## Commands Used
docker build -t myweb:1.0 .
kind create cluster --name lab21
kind load docker-image myweb:1.0 --name lab21
kubectl apply -f k8s/
kubectl get pods,svc
kubectl port-forward svc/web21 8080:80
kubectl scale deployment/web21 --replicas=5
docker build -t myweb:2.0 .
kind load docker-image myweb:2.0 --name lab21
kubectl set image deployment/web21 web=myweb:2.0
kubectl rollout status deployment/web21

## Screenshots
S1: 3 pods Running and service created
S2: Website in browser showing Version 1
S3: Self-healing, deleted pod replaced automatically
S4: Scaling to 5 pods
S5: Rolling update successfully rolled out
S6: Website in browser showing Version 2
