    EVERY TIME
1.start Docker Desktop
2.minikube start
3.kubectl get pods
4.minikube service my-cv AND LEAVE IT RUNNING

5.Terminal 1 — Check monitoring
kubectl get pods -n monitoring

6.Terminal 2 — Start Grafana
kubectl port-forward svc/monitoring-grafana 3000:80 -n monitoring

7.Terminal 3 — Start Prometheus
kubectl port-forward svc/monitoring-kube-prometheus-prometheus 9090:9090 -n monitoring

    USEFUL
minikube stop      # shut the cluster down cleanly (keeps your work)
minikube start     # bring it back
minikube delete    # wipe the whole cluster and start from scratch

    WHEN I CHANGE SOMETHING IN DEPLOYMENT
kubectl apply -f k8s/deployment.yaml
kubectl get pods
    I CAN DO THAT ALSO
kubectl scale deployment my-cv --replicas=2


    IF I CHANGE SOMETHING IN THE HTML (I DO VERSION2) 
My running pods don’t see the change. The HTML is baked into the image, so I have to build a new image and tell Kubernetes to use it.
Kubernetes then does a rolling update. It starts new pods with v2, waits until they’re ready, and removes the old v1 pods one at a time, so the site never goes down.
minikube image build -t mycv:v2 ./app
Change the image line in deployment.yaml: image: mycv:v2
kubectl apply -f k8s/deployment.yaml
kubectl get pods

    HORIZONTAL PODS AUTOSCALER
kubectl autoscale deployment my-cv --cpu-percent=50 --min=2 --max=10
kubectl get hpa -w 
    TO CHANGE THE PERCENT SETTING
kubectl delete hpa my-cv
kubectl autoscale deployment my-cv --cpu=30% --min=2 --max=10
    GENERATE CPU LOAD
kubectl run load-generator --image=busybox --restart=Never -- /bin/sh -c "while true; do wget -q -O /dev/null http://my-cv & wget -q -O /dev/null http://my-cv & wget -q -O /dev/null http://my-cv & wget -q -O /dev/null http://my-cv & wait; done"
kubectl top pods
kubectl get pods -w
kubectl get hpa
kubectl delete pod load-generator


    READINESS: Kubernetes stops sending traffic to an unhealthy pod.    (0/1 but still running)
    LIVENESS: Kubernetes restarts an unhealthy container.               (1/1)
kubectl get pods -w
kubectl exec my-cv-6f4559c9bb-mkl5k -- sh -c "mv /usr/share/nginx/html/index.html /usr/share/nginx/html/index.bak"
kubectl describe pod my-cv-6f4559c9bb-mkl5k
kubectl exec my-cv-6f4559c9bb-mkl5k -- ls -la /usr/share/nginx/html/    (the index.html is restored)


    CONFIGMAPS: How to give your application configuration without rebuilding its Docker image.
kubectl create configmap my-cv-config --from-literal=APP_ENV=development --from-literal=APP_COLOR=blue --from-literal=APP_VERSION=1.0
kubectl get configmaps
kubectl describe configmap my-cv-config

    connect the ConfigMap to the deployment.yaml then:
kubectl apply -f deployment.yaml
kubectl exec my-cv-5dd98db958-g6dsw -- printenv APP_COLOR

    when i edit, i have to restart the deployment 
kubectl edit configmap my-cv-config
kubectl rollout restart deployment my-cv
kubectl get pods
kubectl exec my-cv-9b7f58c56-v78b5 -- printenv APP_COLOR

    HOW TO CHANGE COLOR IN THE BROWSER WITHOUT REBUILDING THE IMAGE
    create config.json with the values and add js in html 
    mount the configmap as a volume in deployment.yaml
    change the APP_COLOR variable to my custom in config.json 
kubectl create configmap my-cv-config --from-literal=APP_ENV=development --from-literal=APP_VERSION=1.0 --from-file=config.json -o yaml --dry-run=client | kubectl apply -f -
kubectl get pods
kubectl exec my-cv-5b64d68874-d9hml -- cat /usr/share/nginx/html/config.json
    build new image (because we changed the code not only the color), change the deployment and apply, then rollout and get pods and see the change in the broswer with refresh

    AFTER THE FIRST TIME WE DO THIS:
    Change color in config.json 
    Update the ConfigMap:
kubectl create configmap my-cv-config --from-literal=APP_ENV=development --from-literal=APP_VERSION=1.0 --from-file=config.json=.\app\config.json -o yaml --dry-run=client | kubectl apply -f -
    Restart your Deployment:
kubectl rollout restart deployment/my-cv
kubectl rollout status deployment/my-cv
    Refresh your browser!

    SECRETS: we will authenticate the page with username and password
docker run --rm httpd:2.4-alpine htpasswd -nbB admin 'YOUR PASSWORD' 
New-Item -ItemType Directory -Force .\k8s\secrets
Set-Content -Path .\k8s\secrets\auth -Value 'PASTE_COMPLETE_OUTPUT_HERE' -NoNewline
kubectl create secret generic my-cv-auth --from-file=auth=.\k8s\secrets\auth

    create a nginx.config
    do changes in deployment.yaml to mount the secret and use the nginx.config
kubectl get secret my-cv-auth
kubectl create configmap my-cv-nginx-config --from-file=default.conf=.\k8s\nginx.conf
kubectl get configmap my-cv-nginx-config
kubectl apply -f k8s/deployment.yaml
kubectl rollout status deployment/my-cv
kubectl get pods
minikube service my-cv

    open Kubernetes Dashboard
minikube dashboard