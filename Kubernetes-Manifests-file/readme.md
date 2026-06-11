This project use minikube cluster in codespace so first download 
1. minikube
2. docker 
3. kubectl

then

```shell
minikube start --nodes=2 --driver=docker
```
Go to the database manifest file to run mongo db pod

```shell
kubectl create namespace three-tier #create namespace given in files
kubectl apply -f secrets.yaml
kubectl apply -f pv.yaml
kubectl apply -f pvc.yaml
kubectl apply -f deployment.yaml
kubectl apply -f service.yaml
or
kubectl apply -f .
```

Go to backend manifest files and enter
```shell
kubectl apply -f .
```
Now check backend is connected to mongodb db or not. if not start troubleshoooting
```shell
kubectl logs <backend-pod> -n three-tier

Listening the port
backend connected
```


Go to Frontend manifest files and enter
```shell
kubectl apply -f .
kubectl rollout restart deployment frontend -n three-tier #for restart the pods
kubectl rollout status deployment frontend -n three-tier
```
ingress port forward-
```shell
kubectl port-forward -n ingress-nginx svc/ingress-nginx-controller 8080:80
```
For test frontend works without ingress in codespace or not with mongodb connection. open terminals then start port forwardiing of frontend
```shell
kubectl port-forward svc/frontend 3000:3000 -n three-tier
```

We port-forwarded the backend because the browser cannot access a Kubernetes `ClusterIP` service directly.

The frontend runs in your browser, so it needs a public URL to call the API.

`kubectl port-forward svc/api 3500:3500 -n three-tier` 
created a reachable HTTPS URL through Codespaces ands set public port
Without forwarding port **3500**, the frontend UI would load, but API requests (Add Task, Get Tasks) would fail.

test it that data going in  mongo db-
connect to mongo
```shell
kubectl exec -it $(kubectl get pod -n three-tier -l app=mongodb -o jsonpath='{.items[0].metadata.name}') -n three-tier -- mongo -u admin -p password123 --authenticationDatabase admin
```
use todo
show collections

db.tasks.find().pretty()
or
db.tasks.count()















