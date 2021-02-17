# Kubernetes

Um auf unserer OpenStack-Cloud Sockshop als Beispiel-Application laufen lassen zu können, brauchen wir Kubernetes als Container Orchestration Tool. Das Aufsetzen von Kubernetes kann relativ einfach über [Kubespray](https://kubespray.io) geschehen.

# Kubespray Deployment

Das Deployment von Kubernetes via Kubespray läuft wie bei OpenStack über Ansible. Eine Anlietung für das Deployment findet man im [Kubespray-GitHub-Repository](https://github.com/kubernetes-sigs/kubespray).
Die Datei __hosts.yaml__ muss dabei angepasst werden zu:

    all:
      hosts:
        node1:
          ansible_host: 10.111.0.193
          ip: 10.0.0.92
          access_ip: 10.0.0.92
        node2:
          ansible_host: 10.111.0.103
          ip: 10.0.0.210
          access_ip: 10.0.0.210
        node3:
          ansible_host: 10.111.0.225
          ip: 10.0.0.172
          access_ip: 10.0.0.172
      children:
        kube-master:
          hosts:
            node1:
            node2:
        kube-node:
          hosts:
            node1:
            node2:
            node3:
        etcd:
          hosts:
            node1:
            node2:
            node3:
        k8s-cluster:
          children:
            kube-master:
            kube-node:
        calico-rr:
          hosts: {}