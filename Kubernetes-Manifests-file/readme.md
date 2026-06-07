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




