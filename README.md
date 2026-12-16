# Kubernetes Notes  
A hands-on Kubernetes lab built on Minikube. A personal CV website is packaged as a non-root NGINX container and used to practise core Kubernetes concepts step by step: Deployments and rolling updates, Horizontal Pod Autoscaling, readiness and liveness probes, ConfigMaps and Secrets, basic-auth protection, resource requests and limits, and monitoring with Prometheus and Grafana.

## Every time  

1. Start Docker Desktop.
2. Start the cluster:

```powershell
minikube start
```

3. Check the pods:

```powershell
kubectl get pods
```

4. Open the site and **leave it running**:

```powershell
minikube service my-cv
```
<p align="center">
<img width="50%"  alt="image" src="https://github.com/user-attachments/assets/a87d5e1b-e896-480a-ac1d-9e2c5b5bab2a" />
</p>

5. Terminal 1: check monitoring

```powershell
kubectl get pods -n monitoring
```

6. Terminal 2: start Grafana

```powershell
kubectl port-forward svc/monitoring-grafana 3000:80 -n monitoring
```
<p align="center">
<img width="75%" alt="image" src="https://github.com/user-attachments/assets/8b85eed4-3c06-4ce3-bd15-03d6d9f4bdd8" />
<img width="75%" alt="image" src="https://github.com/user-attachments/assets/d28dbe44-2571-4949-96bf-21a79d84de8f" />
<img width="75%" alt="image" src="https://github.com/user-attachments/assets/850999cc-9b96-4035-b3f7-0eaf1a750f8f" />
</p>

7. Terminal 3: start Prometheus

```powershell
kubectl port-forward svc/monitoring-kube-prometheus-prometheus 9090:9090 -n monitoring
```

## Useful

Shut the cluster down cleanly (keeps your work):

```powershell
minikube stop
```

Bring it back:

```powershell
minikube start
```

Wipe the whole cluster and start from scratch:

```powershell
minikube delete
```

## When I change something in the deployment

```powershell
kubectl apply -f k8s/deployment.yaml
```

```powershell
kubectl get pods
```

I can also scale it:

```powershell
kubectl scale deployment my-cv --replicas=2
```

## If I change something in the HTML (version 2)

My running pods don't see the change. The HTML is baked into the image, so I have to build a new image and tell Kubernetes to use it.

Kubernetes then does a rolling update. It starts new pods with v2, waits until they're ready, and removes the old v1 pods gradually, so the site stays up.

Build the new image:

```powershell
minikube image build -t mycv:v2 ./app
```

Change the image line in `deployment.yaml`:

```yaml
image: mycv:v2
```

Apply and check:

```powershell
kubectl apply -f k8s/deployment.yaml
```

```powershell
kubectl get pods
```

## Horizontal Pod Autoscaler

```powershell
kubectl autoscale deployment my-cv --cpu-percent=50 --min=2 --max=10
```

```powershell
kubectl get hpa -w
```

### Change the percent setting

```powershell
kubectl delete hpa my-cv
```

```powershell
kubectl autoscale deployment my-cv --cpu=30% --min=2 --max=10
```

### Generate CPU load

```powershell
kubectl run load-generator --image=busybox --restart=Never -- /bin/sh -c "while true; do wget -q -O /dev/null http://my-cv & wget -q -O /dev/null http://my-cv & wget -q -O /dev/null http://my-cv & wget -q -O /dev/null http://my-cv & wait; done"
```

```powershell
kubectl top pods
```

```powershell
kubectl get pods -w
```

```powershell
kubectl get hpa
```

Stop the load:

```powershell
kubectl delete pod load-generator
```

## Readiness and liveness

- **Readiness:** Kubernetes stops sending traffic to an unhealthy pod (`0/1` but still running).
- **Liveness:** Kubernetes restarts an unhealthy container (back to `1/1`).

```powershell
kubectl get pods -w
```

Break the pod on purpose:

```powershell
kubectl exec my-cv-6f4559c9bb-mkl5k -- sh -c "mv /usr/share/nginx/html/index.html /usr/share/nginx/html/index.bak"
```

```powershell
kubectl describe pod my-cv-6f4559c9bb-mkl5k
```

Check that `index.html` is restored:

```powershell
kubectl exec my-cv-6f4559c9bb-mkl5k -- ls -la /usr/share/nginx/html/
```

## ConfigMaps

How to give your application configuration without rebuilding its Docker image.

```powershell
kubectl create configmap my-cv-config --from-literal=APP_ENV=development --from-literal=APP_COLOR=blue --from-literal=APP_VERSION=1.0
```

```powershell
kubectl get configmaps
```

```powershell
kubectl describe configmap my-cv-config
```

Connect the ConfigMap in `deployment.yaml`, then:

```powershell
kubectl apply -f k8s/deployment.yaml
```

```powershell
kubectl exec my-cv-5dd98db958-g6dsw -- printenv APP_COLOR
```

### After editing, restart the deployment

```powershell
kubectl edit configmap my-cv-config
```

```powershell
kubectl rollout restart deployment my-cv
```

```powershell
kubectl get pods
```

```powershell
kubectl exec my-cv-9b7f58c56-v78b5 -- printenv APP_COLOR
```

## Change the color in the browser without rebuilding the image

### First time

1. Create `config.json` with the values and add the JavaScript in the HTML.
2. Mount the ConfigMap as a volume in `deployment.yaml`.
3. Set `APP_COLOR` to my custom color in `config.json`.
4. Update the ConfigMap:

```powershell
kubectl create configmap my-cv-config --from-literal=APP_ENV=development --from-literal=APP_VERSION=1.0 --from-file=config.json=.\app\config.json -o yaml --dry-run=client | kubectl apply -f -
```

```powershell
kubectl get pods
```

```powershell
kubectl exec my-cv-5b64d68874-d9hml -- cat /usr/share/nginx/html/config.json
```

5. Build a new image (the code changed, not only the color), change the image in the deployment, apply, restart, check the pods and refresh the browser.

### After the first time

1. Change the color in `config.json`.
2. Update the ConfigMap:

```powershell
kubectl create configmap my-cv-config --from-literal=APP_ENV=development --from-literal=APP_VERSION=1.0 --from-file=config.json=.\app\config.json -o yaml --dry-run=client | kubectl apply -f -
```

3. Restart the deployment:

```powershell
kubectl rollout restart deployment/my-cv
```

```powershell
kubectl rollout status deployment/my-cv
```

4. Refresh the browser.

## Secrets

Protect the page with a username and password.

Generate the password hash:

```powershell
docker run --rm httpd:2.4-alpine htpasswd -nbB admin 'YOUR PASSWORD'
```

Create the folder:

```powershell
New-Item -ItemType Directory -Force .\k8s\secrets
```

Save the output:

```powershell
Set-Content -Path .\k8s\secrets\auth -Value 'PASTE_COMPLETE_OUTPUT_HERE' -NoNewline
```

Create the Secret:

```powershell
kubectl create secret generic my-cv-auth --from-file=auth=.\k8s\secrets\auth
```

Create `k8s\nginx.conf`, then change `deployment.yaml` to mount the Secret and use that config.

```powershell
kubectl get secret my-cv-auth
```

```powershell
kubectl create configmap my-cv-nginx-config --from-file=default.conf=.\k8s\nginx.conf
```

```powershell
kubectl get configmap my-cv-nginx-config
```

```powershell
kubectl apply -f k8s/deployment.yaml
```

```powershell
kubectl rollout status deployment/my-cv
```

```powershell
kubectl get pods
```

```powershell
minikube service my-cv
```
<p align="center">
<img width="50%" alt="image" src="https://github.com/user-attachments/assets/c6278aaa-f9e0-4171-ae02-25369b179c30" />
</p>  

## Kubernetes Dashboard

```powershell
minikube dashboard
```
