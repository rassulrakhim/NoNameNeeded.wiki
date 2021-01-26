"Sock Shop can be used to illustrate microservices architectures, demonstrate platforms at talks and meetups, or as a training and education tool." [[*]](https://microservices-demo.github.io/docs/)

## Deployment on Kubernetes

Der Shop besteht aus einer Menge von Services. ```complete-demo.yaml``` definiert diese und die zugehörigen Pods mit ihren Containern (mit ```replicas: 1```).

```bash
git clone https://github.com/microservices-demo/microservices-demo.git
cd microservices-demo/deploy/kubernetes

# erstellt den kubernetes namespace
kubectl create namespace sock-shop
# installiert die verschiedenen microservices
kubectl apply -f complete-demo.yaml
```

## Monitoring

Sockshop hat ein Prometheus mit Alertmanager und Grafana Deployment fertig konfiguriert.

```bash
cd microservices-demo/deploy/kubernetes
kubectl create -f ./manifests-monitoring
```

## Last-Test

"The load test packages a test script in a container for Locust that simulates user traffic to Sock Shop, please run it against the front-end service." [[*]](https://microservices-demo.github.io/docs/)

```bash
docker run --net=host weaveworksdemos/load-test -h $frontend-ip[:$port] -r 100 -c 2
```

```bash
$ docker run weaveworksdemos/load-test --help
Usage:
  docker run weaveworksdemos/load-test [ hostname ] OPTIONS

Options:
  -d  Delay before starting
  -h  Target host url, e.g. localhost:80
  -c  Number of clients (default 2)
  -r  Number of requests (default 10)

Description:
  Runs a Locust load simulation against specified host.
```

## Erreichbarkeit von Außen

Es wäre schön, wenn Kubespray einen LoadBalancer mitliefert, der von außen erreichbar ist. Das erfordert weitere Recherche.