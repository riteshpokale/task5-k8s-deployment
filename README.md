# Task 5 – Kubernetes Deployment

This repository contains the Kubernetes manifests and Dockerfile used for Task 5.

## Files
- `deployment.yaml` → Deployment for custom Nginx pods
- `service.yaml` → NodePort service to expose Nginx
- `Dockerfile` → Custom Nginx image build instructions
- `index.html` → Custom web page
- `README.md` → Documentation

## Steps
1. Build and push custom Docker image:
   ```bash
   docker build -t ritesh1227/nginx-custom:v2 .
   docker push ritesh1227/nginx-custom:v2
   ```

2. Apply Kubernetes manifests:
   ```bash
   kubectl apply -f deployment.yaml
   kubectl apply -f service.yaml
   ```

3. Access application:
   ```bash
   kubectl port-forward --address 0.0.0.0 svc/web-svc 8085:80
   ```

   Then open in browser:
   ```
   http://<EC2-PUBLIC-IP>:8085
   ```
