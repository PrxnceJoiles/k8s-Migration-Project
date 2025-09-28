# Kubernetes Migration Project

Migration of a multi-service application stack from Docker Compose to Kubernetes, implementing a complete container orchestration solution with external accessibility and service mesh architecture

## Kubernetes Commands

## retrieve all objects 

```
kubectl get all -n <namespace name>
```

## Debugging objects in specific namespace

```
kubectl describe statefulset redis-master-statefulset -n <namespace name>
```

## Viewing pods in a specific namespace

```
kubectl get pods -n <namespace name>
```

## Viewing logs for a sepcific object(stateful set)

```
kubectl logs redis-replica-statefulset-0 -n <namespace name>
```

## Viewing services in specific namespace

```
kubectl get svc -n <namespace name>
```

## Describing a specific statefulset or pod
```
kubectl describe statefulset es01-elastic-statefulset -n <namespace name>
```

```
kubectl describe pod es01-elastic-statefulset-0 -n <namespace name>
```


## Troubleshooting issues that may arise when applying

```
kubectl apply --dry-run=client -f stateful-es01.yaml
```

## Port-forwarding 

### Redis Commander

```
kubectl port-forward svc/redis-commander-ui 8081:8081 -n <namespace name>
```


### kibana

```
kubectl port-forward svc/kibana-service 5601:5601 -n <namespace name>
```

### Deployment Inspection

```
kubectl describe replicaset traefik-557c99c7b8 -n space1
```

### Find your cluster IP

```
kubectl get nodes -o wide
```


### Portforwarding Traefik - ClusterIP

```
kubectl port-forward svc/traefik-service 80:80 -n space1
```

### Tunneling Traefik - LoadBalancer

#### cehck external IP
```
kubectl get svc traefik-service -n space1
```

#### tunnel
```
minikube tunnel
```

### Deleting Ingress

```
kubectl delete ingress whoami-ingress redis-ingress kibana-ingress -n space1
```

### Clean rollout 

```
kubectl rollout restart deployment traefik -n space1
```


