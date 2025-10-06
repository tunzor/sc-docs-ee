# Deploy Applications with kind

Many organizations use the popular orchestration platform [Kubernetes](https://kubernetes.io/) to deploy, manage, and scale their applications. Kubernetes helps enhance application reliability and availability, helps use compute resources more efficiently, and allows for application portability across any environment where Kubernetes clusters exist, including cloud providers like Amazon Web Services (AWS), Google Cloud Platform (GCP), and Microsoft's Azure.

[kind](https://kind.sigs.k8s.io/) is a tool to create a Kubernetes cluster on your local machine with a single command. It provides an environment for you to develop and test application deployments without requiring additional compute resources in physical datacenters or cloud providers.

In this tutorial, you will start a Kubernetes cluster with `kind` on your local machine, deploy an example application, and connect to the application.

# Prerequisites

To complete this tutorial, you will need the following software installed on your local machine.

- [Go programming language](https://go.dev/doc/install)
- [Docker](https://docs.docker.com/desktop/)
- [kind](https://kind.sigs.k8s.io/docs/user/quick-start)
- [kubectl](https://kubernetes.io/docs/tasks/tools/#kubectl)

# Start the kind Cluster

Start a Kubernetes cluster with kind. This process takes some time to complete.

```shell
$ kind create cluster
Creating cluster "kind" ...
 ✓ Ensuring node image (kindest/node:v1.25.3) 🖼
 ✓ Preparing nodes 📦
 ✓ Writing configuration 📜
 ✓ Starting control-plane 🕹️
 ✓ Installing CNI 🔌
 ✓ Installing StorageClass 💾
Set kubectl context to "kind-kind"
You can now use your cluster with:

kubectl cluster-info --context kind-kind

Have a nice day! 👋
```

Use the `kubectl` Command Line Interface (CLI) tool to test connectivity to the Kubernetes cluster and the Kubernetes Application Programming Interface (API).

```shell
$ kubectl cluster-info --context kind-kind
Kubernetes control plane is running at https://127.0.0.1:61817
CoreDNS is running at https://127.0.0.1:61817/api/v1/namespaces/kube-system/services/kube-dns:dns/proxy

To further debug and diagnose cluster problems, use 'kubectl cluster-info dump'.
```

The output contains the control plane address and additional information about the cluster.

# Deploy the Application

Create a file for the *web* application named **app.yaml**, insert the following configuration, and save the file.

```yml
apiVersion: apps/v1
kind: Deployment
metadata:
  creationTimestamp: null
  labels:
    app: web
  name: web
spec:
  replicas: 1
  selector:
    matchLabels:
      app: web
  strategy: {}
  template:
    metadata:
      creationTimestamp: null
      labels:
        app: web
    spec:
      containers:
      - image: gcr.io/google-samples/hello-app:1.0
        name: hello-app
        resources: {}
status: {}
---
apiVersion: v1
kind: Service
metadata:
  creationTimestamp: null
  labels:
    app: web
  name: web
spec:
  ports:
  - port: 8080
    protocol: TCP
    targetPort: 8080
  selector:
    app: web
  type: NodePort
status:
  loadBalancer: {}
```

The configuration file for the *web* application contains definitions for a Kubernetes [*deployment*](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/) and [*service*](https://kubernetes.io/docs/concepts/services-networking/service/). The deployment definition informs Kubernetes of the desired state of the application. The service definition maps the deployment to port `8080` of the local cluster node with a [NodePort](https://kubernetes.io/docs/concepts/services-networking/service/#type-nodeport). You will access the application with this node port value.

Deploy the *web* application.

```shell
$ kubectl apply -f app.yaml
deployment.apps/web created
service/web created
```

# Access the Application

Before you can access the *web* application, you must open a connection between a port on your local machine and the service inside the Kubernetes cluster. You do this with port forwarding.

The container name is required to set up port forwarding. Issue the following command to get the container name. The command returns no output.

```shell
$ PODNAME=$(kubectl get pods --template '{{range .items}}{{.metadata.name}}{{end}}' --selector=app=web)
```

Start port forwarding with the container name to expose the service to your local network. This command continues executing until you stop it.

```shell
$ kubectl port-forward $PODNAME 8080:8080
Forwarding from 127.0.0.1:8080 -> 8080
Forwarding from [::1]:8080 -> 8080
```

Open [`http://localhost:8080`](http://localhost:8080) in your browser to see the application welcome page.

# Cleanup

Stop port forwarding by pressing `CTRL` and `D` in the terminal session where you issued the `kubectl port-forward` command.

Delete the application.

```shell
$ kubectl delete -f app.yaml
deployment.apps "web" deleted from default namespace
service "web" deleted from default namespace
```

Stop and delete the kind cluster.

```shell
$ kind delete cluster
Deleting cluster "kind" ...
```

# Next Steps

In this tutorial, you started a Kubernetes cluster with `kind` on your local machine, deployed an example application, and connected to the application.

Continue your learning by visiting the following resources.

- [The Kubernetes concepts page](https://kubernetes.io/docs/concepts/) explains important concepts and the components of Kubernetes.
- [The Kubernetes tasks page](https://kubernetes.io/docs/tasks/) contains guides to help you perform common tasks.
- [The Kubernetes reference page](https://kubernetes.io/docs/reference/) contains links to important reference pages including a glossary of terms and the Kubernetes API reference page.