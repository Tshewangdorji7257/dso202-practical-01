# DSO202: Practical 1 Report

## Setting Up a Local Kubernetes Cluster with kind and Deploying First Workloads

**Module:** DSO202: Scaling, Orchestration, Monitoring & Observability  
**Programme:** BE in Software Engineering  
**Practical:** 1   
**Student:** Tshewang Dorji  
**Date:** 20 August 2026

---

# 1. Objective

The aim of the practical was to configure and use a local Kubernetes cluster via **kind (Kubernetes IN Docker)** and `kubectl`. This practical was an introduction to the basic structure of the Kubernetes and showed how workloads are created, scheduled, managed, exposed, monitored, updated and restored.

The cluster that was used had three nodes: one control-plane and two worker nodes. Then, namespaces, ResourceQuota and LimitRange, Pods, Deployments, ReplicaSets, Services, labels and selectors, readiness, rolling updates, rollbacks, troubleshooting, and cluster cleanup were introduced.

The practical covers LO1, LO2 and LO3 and the multi-tenancy aspect of LO5. According to the practical guide, the service-registry aspect of LO5 will be discussed further on in this module, while the persistent storage is covered in Practical 2.

**Sources:** The practical explains that the purpose of the practical was to build a three-node Kubernetes cluster and create, examine, break, and fix Kubernetes objects.

## 2. Environment

| **Component** | **Version / Detail** |
|---|---|
| Operating system | Windows 11 with Docker Desktop and WSL 2 |
| Container runtime | Docker Engine; containerd v2.3.1 inside cluster nodes |
| kind | v0.32.0 |
| kubectl (client) | v1.36.0 |
| Cluster Kubernetes version | v1.36.1 (`kindest/node:v1.36.1`), confirmed via `kubectl get nodes -o wide` |
| Cluster name | `dso202` (context: `kind-dso202`) |
| Working namespace | `dso202-practical-01` |

# 3. Procedure and Observations

## 3.1 Stage 0: Prerequisites and Verification

Before creating the cluster, Docker, kind and kubectl were verified individually. This step is important because an installation or Docker daemon problem should be identified before troubleshooting Kubernetes itself.

The practical requires Docker to provide the container runtime, kind to create and manage the Kubernetes nodes, and kubectl to communicate with the Kubernetes API server. 

### Commands used

```bash
docker info --format '{{.ServerVersion}} {{.OperatingSystem}}'
kind version
kubectl version --client
```

---

## 3.2 Stage 1: Creating the Three-Node Cluster

A three-node cluster named `dso202` was created using the kind configuration file. The cluster consisted of one control-plane node and two worker nodes.

### Command used

```bash
kind create cluster --config cluster/kind-cluster.yaml
```

The practical then verified the cluster and the Docker containers created by kind:

```bash
kind get clusters
kind get nodes --name dso202
docker ps --format 'table {{.Names}}\t{{.Image}}\t{{.Status}}'
kubectl config current-context
```

### Observation

The cluster was created successfully and the kind nodes were represented by Docker containers. The expected Docker container naming pattern was:

- `dso202-control-plane`
- `dso202-worker`
- `dso202-worker2`

The Kubernetes Node object names were configured separately as:

- `control-plane`
- `worker-node-1`
- `worker-node-2`

The practical specifically uses two worker nodes so that Kubernetes scheduling can be observed rather than manually assigning workloads to a particular machine. fileciteturn0file0L143-L181


**kind cluster creation**

```bash
kind create cluster --config cluster/kind-cluster.yaml
```
![alt text](../evidence/image1.png)

*Creation of the three-node Kubernetes cluster using kind.*

**Cluster and Docker nodes**


```bash
kind get clusters
kind get nodes --name dso202
docker ps
```

![alt text](../evidence/image2.png)
![alt text](../evidence/image3.png)

*Verification of the kind cluster and its Docker node containers.*

---

## 3.3 Stage 2: Inspecting the Cluster and Its Components

The cluster was inspected using `kubectl cluster-info`, `kubectl get nodes`, and `kubectl get nodes -o wide`.

### Commands used

```bash
kubectl cluster-info
kubectl get nodes
kubectl get nodes -o wide
kubectl get namespaces
kubectl get pods -n kube-system -o wide
```

### Observation

The cluster reported a running Kubernetes control plane. All three nodes were expected to report `Ready`.

The `kube-system` namespace contained the main Kubernetes control-plane components. The practical identifies `etcd`, `kube-apiserver`, `kube-controller-manager`, and `kube-scheduler` as control-plane components appearing on the control-plane node. `kube-proxy` and `kindnet` appeared on each node. CoreDNS provided cluster DNS. fileciteturn1file7L635-L663


**Kubernetes nodes**


```bash
kubectl get nodes -o wide
```

![alt text](../evidence/image4.png)

*Three Kubernetes nodes showing Ready status and node information.*

**Kubernetes system Pods**


```bash
kubectl get pods -n kube-system -o wide
```

![alt text](../evidence/image5.png)

*Kubernetes control-plane and system Pods running in kube-system.*

---

## 3.4 Stage 3: Namespace, ResourceQuota and LimitRange

A dedicated namespace named `dso202-practical` was created and selected as the default namespace for the current Kubernetes context.

### Commands used

```bash
kubectl apply -f manifests/00-namespace.yaml

kubectl config set-context --current --namespace=dso202-practical

kubectl config view --minify --output 'jsonpath={..namespace}'

kubectl apply -f manifests/01-quota-and-limits.yaml

kubectl describe resourcequota dso202-quota
kubectl describe limitrange dso202-limits
```

A temporary Pod was also used to demonstrate that the LimitRange can automatically supply resource requests and limits.

### Observation

The namespace provided an isolated naming and resource-management boundary. The ResourceQuota limited aggregate resource and object usage, while the LimitRange supplied default CPU and memory requests and limits when they were omitted.

The handout gives the configured limits as CPU minimum `10m`, maximum `1`, default request `50m`, default limit `200m`; memory minimum `16Mi`, maximum `512Mi`, default request `64Mi`, and default limit `128Mi`. 

**Namespace**

```bash
kubectl get namespace dso202-practical
kubectl config view --minify --output 'jsonpath={..namespace}'
```
![alt text](../evidence/image8.png)

*Creation of the practical namespace and selection as the current namespace.*

**ResourceQuota and LimitRange**

```bash
kubectl describe resourcequota dso202-quota
kubectl describe limitrange dso202-limits
```
![alt text](../evidence/image6.png)
![alt text](../evidence/image7.png)

*ResourceQuota and LimitRange configuration for the practical namespace.*

---

## 3.5 Stage 4: Pods

A Pod was first created imperatively to demonstrate the imperative approach. It was then deleted and recreated using the declarative YAML manifest.

### Imperative Pod

```bash
kubectl run web-imperative \
  --image=nginx:1.30-alpine \
  --restart=Never \
  --port=80 \
  --labels='app=web,tier=frontend,managed-by=imperative'
```

The Pod was monitored with:

```bash
kubectl get pod web-imperative --watch
```

The Pod was then deleted:

```bash
kubectl delete pod web-imperative
```

### Declarative Pod

```bash
kubectl apply -f manifests/02-pod-web.yaml
kubectl apply -f manifests/02-pod-web.yaml
kubectl get pod web-pod -o wide
```

Applying the same unchanged manifest a second time demonstrated the declarative behaviour because Kubernetes reported the object as unchanged. 

### Labels and selectors

The Pod labels were inspected using:

```bash
kubectl get pods --show-labels
kubectl get pods -l app=web
kubectl get pods -l tier=frontend,managed-by=declarative
```

Labels allow Kubernetes controllers and Services to identify groups of Pods. 

### Troubleshooting commands

The Pod was also inspected using:

```bash
kubectl logs web-pod --tail=5
kubectl exec -it web-pod -- sh
kubectl exec web-pod -- nginx -v
kubectl port-forward pod/web-pod 8080:80
```

The practical uses `kubectl logs`, `kubectl exec`, and `kubectl port-forward` as important debugging operations. 

### Observation

The Pod was successfully scheduled to a worker node and reached the `Running` state. The Pod's node was selected by the Kubernetes scheduler rather than specified directly in the Pod manifest.


**Pod running**

```bash
kubectl get pod web-pod -o wide
```
![alt text](../evidence/image10.png)

*web-pod running on a worker node.*

**Pod labels**

```bash
kubectl get pods --show-labels
```
![alt text](../evidence/image11.png)

*Labels assigned to the web Pod.*

**Pod logs / exec**

```bash
kubectl logs web-pod --tail=5
```
![alt text](../evidence/image12.png)

*Inspection of the running nginx Pod using kubectl debugging commands.*

---

## 3.6 Stage 5: Deployments

A Deployment was created using the declarative manifest:

```bash
kubectl apply -f manifests/03-deployment-web.yaml
kubectl rollout status deployment/web-deployment
```
![alt text](../evidence/image13.png)

The relationship between Deployment, ReplicaSet and Pods was inspected using:

```bash
kubectl get deployment,replicaset,pod -l app=web
```
![alt text](../evidence/image.png)

### Observation

The Deployment maintained three replicas through a ReplicaSet. The ownership chain was:

```text
Deployment
    |
    v
ReplicaSet
    |
    v
Pods
```

The Deployment therefore provided a higher level of management than a directly created Pod.

### Self-healing

One Pod was deliberately deleted:

```bash
victim=$(kubectl get pods -l app=web -o jsonpath='{.items[0].metadata.name}')
kubectl delete pod "$victim"
kubectl get pods -l app=web
```
![alt text](../evidence/image-1.png)

A replacement Pod was automatically created by the ReplicaSet.

### Scaling

The Deployment was temporarily scaled to five replicas:

```bash
kubectl scale deployment web-deployment --replicas=5
kubectl get deployment web-deployment
```
![alt text](../evidence/image-2.png)

It was then returned to the declared state by reapplying the manifest.

### Rolling update

The image was changed to:

```bash
kubectl set image deployment/web-deployment web=nginx:1.31-alpine
kubectl rollout status deployment/web-deployment
```
![alt text](../evidence/image-3.png)

The rollout history was inspected:

```bash
kubectl rollout history deployment/web-deployment
```
![alt text](../evidence/image-4.png)

The previous revision was restored using:

```bash
kubectl rollout undo deployment/web-deployment
kubectl rollout status deployment/web-deployment
```
![alt text](../evidence/image-5.png)

### Failed rollout and recovery

A deliberately invalid image was used:

```bash
kubectl set image deployment/web-deployment web=nginx:9.99-does-not-exist
kubectl rollout status deployment/web-deployment --timeout=60s
```
![alt text](../evidence/image-11.png)

This caused the new Pod to enter an image-pull failure state. The Deployment was then recovered with:

```bash
kubectl rollout undo deployment/web-deployment
kubectl rollout status deployment/web-deployment
```
![alt text](../evidence/image-6.png)

Finally, the declared manifest was reapplied:

```bash
kubectl apply -f manifests/03-deployment-web.yaml
kubectl diff -f manifests/03-deployment-web.yaml
```
![alt text](../evidence/image-7.png)

### Observation

The Deployment demonstrated self-healing, scaling, rolling updates and rollback. The deliberate failed rollout also demonstrated that a properly configured rolling update can prevent healthy replicas from being removed while the new version is unable to become ready.

**Deployment and ReplicaSet**

```bash
kubectl get deployment,replicaset,pod -l app=web
```
![alt text](../evidence/image-8.png)

*Deployment, ReplicaSet and Pod ownership relationship.*

**Self-healing**

![alt text](../evidence/image-9.png)

*Automatic replacement of a deleted Pod by the ReplicaSet.*

**Rolling update**

```bash
kubectl rollout status deployment/web-deployment
kubectl get replicaset -l app=web
```
![alt text](../evidence/image-10.png)

*Successful rolling update and creation of a new ReplicaSet.*

**Rollback**

```bash
kubectl rollout undo deployment/web-deployment
kubectl rollout status deployment/web-deployment
kubectl get deployment web-deployment \
  -o jsonpath='{.spec.template.spec.containers[0].image}{"\n"}'
```
![alt text](../evidence/image-6.png)

*Successful rollback to the previous nginx image.*

**Failed rollout**

Show the `ImagePullBackOff` Pod and the rollout timeout.
![alt text](../evidence/image-12.png)

*Deliberate failed rollout caused by a non-existent container image.*

---

## 3.7 Stage 6: Services

Services were used to provide stable access to the application even though individual Pod IP addresses can change.

### ClusterIP Service

The ClusterIP Service was created with:

```bash
kubectl apply -f manifests/04-service-clusterip.yaml
kubectl get service web-clusterip
kubectl get endpointslice -l kubernetes.io/service-name=web-clusterip
```
![alt text](../evidence/image-13.png)

A client Pod was then used to test internal DNS and connectivity:

```bash
kubectl apply -f manifests/06-pod-client.yaml
kubectl wait --for=condition=Ready pod/client-pod --timeout=60s
kubectl exec client-pod -- nslookup web-clusterip
kubectl exec client-pod -- wget -qO- http://web-clusterip | head -4
```
![alt text](../evidence/image-14.png)
![alt text](../evidence/image-15.png)

### Observation

The Service provided a stable ClusterIP and DNS name. The EndpointSlice contained the ready application Pods selected by the Service.

The Service DNS name followed the Kubernetes format:

```text
<service-name>.<namespace>.svc.cluster.local
```

The practical demonstrates that the ClusterIP resolves to the Service address rather than directly to a Pod IP. fileciteturn3file0L81-L150

### Load balancing

Requests were sent repeatedly through the ClusterIP Service. The responses demonstrated that multiple Pods could serve requests.

### Readiness

One Pod was deliberately made unready by removing its `index.html` file:

```bash
target=$(kubectl get pods -l app=web -o jsonpath='{.items[0].metadata.name}')
kubectl exec "$target" -- rm -f /usr/share/nginx/html/index.html
sleep 15
kubectl get pod "$target"
kubectl get endpointslice -l kubernetes.io/service-name=web-clusterip
```
![alt text](../evidence/image-16.png)

The Pod remained running but was removed from the EndpointSlice because its readiness probe failed.

### NodePort Service

The NodePort Service was created using:

```bash
kubectl apply -f manifests/05-service-nodeport.yaml
kubectl get service
```
![alt text](../evidence/image-17.png)

The application was then accessed from the host:

```bash
curl -s http://localhost:30080
```
![alt text](../evidence/image-18.png)

### LoadBalancer demonstration

A LoadBalancer Service was also created temporarily:

```bash
kubectl create service loadbalancer lb-demo --tcp=80:80
kubectl get service lb-demo
kubectl delete service lb-demo
```
![alt text](../evidence/image-19.png)

The `EXTERNAL-IP` remained `<pending>` because the local kind cluster did not have a cloud provider capable of provisioning an external load balancer. fileciteturn3file0L244-L307


---

## 3.8 Stage 7: Cleanup and Reproducibility

The entire practical was subsequently recreated using:

```bash
kubectl apply -f manifests/
kubectl get all
```

This demonstrated that the repository contained the configuration required to reproduce the practical. 


### Observation

The cluster was successfully removed and the repository remained as the reproducible source of the Kubernetes configuration.

**Reproducibility**

```bash
kubectl apply -f manifests/
kubectl get all
```
![alt text](../evidence/image-21.png)
![alt text](../evidence/image.png)

*Recreating the practical from the repository manifests.*

# 4. Analysis

Kubernetes enables the scheduling of Pods on multiple worker nodes through an example of a three-node cluster, instead of launching the Pods manually on one node. A Pod refers to the smallest instance in the Kubernetes system which can run one or more containers, and a Deployment is tasked with controlling Pods and executing predefined processes such as self-healing, scaling and upgrade processes. The connection exists in that Deployment controls a ReplicaSet, which has control over Pods. Labels facilitate the management of Pods since Kubernetes distinguishes and classifies them through labels while Services select desired Pods by using their labels. Service is essential since it maintains Pods’ accessibility being unaware of the changes in their IP addresses caused by the restart of Pods as it ensures stable access to Pods.

Normally a ClusterIP Service is used within the cluster while a NodePort Service is meant for reaching Kubernetes through its node and port numbers such as 30080 in this practice. The LoadBalancer Service stayed  as the experiment was conducted with a local kind cluster without a cloud load balance providing company.

ResourceQuota restrict the resources that can be utilized in a namespace and LimitRange give basic and the upper limit of CPU and memory, thus managing the resource utilization. Readiness also plays a key role in allowing Kubernetes to know if Pods can actually receive requests. This was seen when the index.html content was deleted; since the readiness check was unsuccessful, the service stopped sending requests to the Pod, even if it was still operating normally. At the end of the failed deployment rollout, we learnt that if there is no updated container image available, then the new Pod will not be ready. However, the already operational Pods stay functional, and there can be a rollback of the Deployment.

# 5. Reflection

The most important aspect of this practical was the distinction between direct Pod creation and the deployment and management of an application via the Deployment controller. A Pod created directly is the workload instance itself, while a Deployment sets the desired state of application deployment and uses a ReplicaSet to ensure the required number of replicas.

One of the most helpful troubleshooting sessions was the intentionally broken Deployment rollout. An invalid image for the nginx container led to an image pull failure and thus illustrated how the rollout can stall without immediately deleting all of the running application replicas. The issue could have been troubleshooted with the help of commands such as `kubectl get pods` and `kubectl describe pod`, followed by `kubectl rollout undo`.

Finally, one more thing that should be mentioned was the connection between the Services and the concepts of readiness and EndpointSlices. It is possible for a Pod to stay `Running` yet to be out of Service traffic because of a failed readiness check.

# 6. Refferences
Kubernetes. (n.d.). *Kubernetes documentation*. [https://kubernetes.io/docs/](https://kubernetes.io/docs/)

Kubernetes. (n.d.). *Labels and selectors*. [https://kubernetes.io/docs/concepts/overview/working-with-objects/labels/](https://kubernetes.io/docs/concepts/overview/working-with-objects/labels/)

Kubernetes. (n.d.). *Liveness, readiness, and startup probes*. [https://kubernetes.io/docs/concepts/configuration/liveness-readiness-startup-probes/](https://kubernetes.io/docs/concepts/configuration/liveness-readiness-startup-probes/)

Kubernetes. (n.d.). *Nodes*. [https://kubernetes.io/docs/concepts/architecture/nodes/](https://kubernetes.io/docs/concepts/architecture/nodes/)

Kubernetes. (n.d.). *Deployments*. [https://kubernetes.io/docs/concepts/workloads/controllers/deployment/](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/)

Kubernetes. (n.d.). *ReplicaSets*. [https://kubernetes.io/docs/concepts/workloads/controllers/replicaset/](https://kubernetes.io/docs/concepts/workloads/controllers/replicaset/)

Kubernetes. (n.d.). *Services, load balancing, and networking*. [https://kubernetes.io/docs/concepts/services-networking/service/](https://kubernetes.io/docs/concepts/services-networking/service/)

Kubernetes. (n.d.). *Resource quotas*. [https://kubernetes.io/docs/concepts/policy/resource-quotas/](https://kubernetes.io/docs/concepts/policy/resource-quotas/)

Kubernetes. (n.d.). *Limit ranges*. [https://kubernetes.io/docs/concepts/policy/limit-range/](https://kubernetes.io/docs/concepts/policy/limit-range/)

Kubernetes. (n.d.). *kind*. [https://kind.sigs.k8s.io/](https://kind.sigs.k8s.io/)
