# Kubernetes DevOps Interview Guide
## Comprehensive Interview Questions, Detailed Answers, Practical Commands, and Real-World Production Scenarios

> **Audience:** DevOps Engineers, Linux/System Administrators, Infrastructure Engineers, Platform Engineers, and Senior DevOps Engineers.  
> **Level:** Beginner to Senior / Expert.  
> **Focus:** Enterprise Linux environments, self-managed clusters, production operations, troubleshooting, security, high availability, observability, and disaster recovery.

---

## Table of Contents

1. Kubernetes Fundamentals
2. Kubernetes Architecture
3. Cluster Components and Control Plane Internals
4. Kubernetes Installation and Cluster Lifecycle
5. Nodes, Labels, Taints, and Scheduling
6. Pods and Workload Controllers
7. Deployments, ReplicaSets, and StatefulSets
8. Services, Networking, DNS, and Ingress
9. Storage, Volumes, PV, PVC, and CSI
10. ConfigMaps, Secrets, and Configuration Management
11. Resource Management, Requests, Limits, and QoS
12. Probes, Health Checks, and Application Lifecycle
13. Scheduling, Affinity, Topology, and Disruption Management
14. RBAC, Authentication, Authorization, and Security
15. Network Policies and Cluster Network Security
16. Helm and Package Management
17. Kubernetes with Docker, Container Runtimes, and Registries
18. CI/CD, GitOps, and Kubernetes Deployment Strategies
19. Monitoring, Logging, and Observability
20. Backup, Restore, Upgrade, and Disaster Recovery
21. Troubleshooting and Production Operations
22. High Availability, Scaling, and Capacity Planning
23. Advanced and Senior-Level Interview Questions
24. Real-World Production Scenarios
25. Kubernetes Best Practices
26. Troubleshooting Commands and Operational Runbooks
27. Quick Reference
28. Senior-Level Interview Discussion Topics
29. Final Interview Preparation Checklist

---

# 1. Kubernetes Fundamentals

## Q1. What is Kubernetes?

Kubernetes is an open-source container orchestration platform used to deploy, manage, scale, and operate containerized applications across a cluster of machines.

Its main capabilities include:

- Container workload scheduling.
- Desired-state management and reconciliation.
- Application deployment and rolling updates.
- Horizontal and vertical scaling integrations.
- Service discovery and load balancing.
- Persistent storage orchestration.
- Configuration and secret distribution.
- Health checking and self-healing.
- Resource management and workload isolation.
- Role-based access control and policy enforcement.

Kubernetes does not simply start containers. It continuously compares the actual cluster state with the desired state declared through API objects and takes action to reconcile differences.

## Q2. What problem does Kubernetes solve?

Without an orchestrator, operators must manually manage container placement, restarts, service discovery, scaling, configuration, and failure recovery across multiple hosts.

Kubernetes provides a common control plane for these tasks. For example, an operator can declare that an application should run with three replicas. If a node fails and one replica becomes unavailable, Kubernetes attempts to schedule a replacement on a healthy node, subject to resource and scheduling constraints.

Kubernetes does not guarantee that an application is correct or that every failure can be repaired automatically. Application health checks, sufficient capacity, correct storage, networking, and sound operational design are still required.

## Q3. What is a Kubernetes cluster?

A Kubernetes cluster is a set of machines that run containerized workloads and the Kubernetes control-plane services that manage them.

A cluster normally contains:

- **Control plane:** Stores cluster state and makes scheduling and orchestration decisions.
- **Worker nodes:** Run application Pods.
- **Cluster networking:** Enables communication between Pods, Services, and external clients.
- **Cluster storage integration:** Provides persistent storage when required.

A production cluster may have multiple control-plane nodes and multiple worker nodes for availability and workload capacity.

## Q4. What is the difference between a control plane and a worker node?

| Control Plane | Worker Node |
|---|---|
| Manages cluster state | Runs application workloads |
| Exposes the Kubernetes API | Runs Pods assigned to it |
| Schedules Pods | Hosts kubelet and container runtime |
| Runs controllers | Provides CPU, memory, storage, and network resources |
| Maintains desired state | Reports node and Pod status |

Control-plane components may be deployed as static Pods on control-plane hosts in kubeadm-based clusters. Managed Kubernetes services may hide these components from the customer.

## Q5. What is declarative management in Kubernetes?

Declarative management means describing the desired state rather than issuing a sequence of imperative commands to build the state manually.

Example manifest:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx
  namespace: default
spec:
  replicas: 3
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
        - name: nginx
          image: nginx:1.27
          ports:
            - containerPort: 80
```

Apply and inspect it:

```bash
kubectl apply -f nginx-deployment.yaml
kubectl get deployment nginx
kubectl get pods -l app=nginx
```

The Deployment controller works to maintain three replicas. If a Pod disappears, the controller creates a replacement.

## Q6. What is the difference between imperative and declarative commands?

| Imperative | Declarative |
|---|---|
| Directly requests an operation | Defines the intended object state |
| Useful for quick investigation and one-off tasks | Better for repeatable, reviewable configuration |
| Example: `kubectl create deployment` | Example: `kubectl apply -f deployment.yaml` |
| May be harder to reproduce consistently | Can be version-controlled and reviewed |

Imperative commands are useful operational tools, but production configuration should generally be stored as reviewed manifests or Helm/Kustomize/GitOps configuration.

## Q7. What is a Kubernetes API object?

An API object is a resource stored and managed through the Kubernetes API. Examples include Pods, Deployments, Services, ConfigMaps, Secrets, Nodes, Namespaces, and PersistentVolumeClaims.

A typical manifest contains:

- `apiVersion`: API group and version.
- `kind`: Resource type.
- `metadata`: Name, namespace, labels, and annotations.
- `spec`: Desired state.
- `status`: Observed state, usually maintained by Kubernetes controllers.

## Q8. What is a Namespace?

A Namespace provides a logical scope for namespaced Kubernetes resources. It is commonly used to separate teams, applications, or environments.

Examples:

```bash
kubectl create namespace development
kubectl get namespaces
kubectl get pods -n development
kubectl config set-context --current --namespace=development
```

Namespaces are not, by themselves, a complete security boundary. Use RBAC, NetworkPolicies, ResourceQuotas, LimitRanges, and admission controls to enforce isolation.

## Q9. What is the difference between a Pod and a container?

A container is a runtime instance of an image. A Pod is the smallest deployable Kubernetes unit and can contain one or more tightly coupled containers.

Containers in the same Pod:

- Share the Pod network namespace and IP address.
- Can communicate through `localhost`.
- Can share volumes.
- Are scheduled together onto the same node.
- Have separate container filesystems unless volumes are mounted.

A common design is one main application container per Pod, with sidecars used only when there is a clear operational reason.

## Q10. What is self-healing in Kubernetes?

Self-healing is the set of reconciliation behaviors that attempt to restore declared workload state. Examples include restarting failed containers according to their restart policy, recreating Pods managed by controllers, and replacing Pods when nodes become unavailable.

Self-healing does not fix bad application code, invalid configuration, broken external dependencies, exhausted cluster capacity, or an incorrectly configured persistent volume. Operators must identify the underlying cause.

## Q11. What is the difference between Kubernetes and Docker?

Docker is commonly used to build and run containers and provides tooling around images and container workflows. Kubernetes orchestrates containerized workloads across a cluster.

Kubernetes does not require Docker Engine as its container runtime. Modern Kubernetes nodes commonly use containerd or CRI-O through the Container Runtime Interface (CRI). Docker-built images remain usable because they follow compatible OCI image formats.

## Q12. What is the Container Runtime Interface (CRI)?

CRI is the interface Kubernetes uses to communicate with container runtimes. The kubelet uses CRI to ask the runtime to pull images, create and manage containers, and report container status.

Common CRI-compatible runtimes include containerd and CRI-O. Docker Engine is not a direct CRI runtime in modern Kubernetes; `cri-dockerd` can provide an adapter where Docker Engine is intentionally used.

---

# 2. Kubernetes Architecture

## Q13. Explain Kubernetes architecture.

A Kubernetes cluster is commonly divided into a control plane and worker nodes.

```text
                         Administrators / CI-CD
                                  |
                              kubectl / API
                                  |
                       +----------------------+
                       |   Kubernetes API     |
                       |      Server          |
                       +----------------------+
                         |        |        |
                         |        |        +----------------+
                         |        |                         |
                    +---------+ +-----------+          +---------+
                    |Scheduler| |Controller |          |  etcd   |
                    |         | | Manager   |          |  Store  |
                    +---------+ +-----------+          +---------+
                         |
                 Scheduling decisions
                         |
          +--------------+-------------------+
          |                                  |
     Worker Node 1                      Worker Node 2
   +------------------+               +------------------+
   | kubelet          |               | kubelet          |
   | containerd/CRI-O |               | containerd/CRI-O |
   | kube-proxy*      |               | kube-proxy*      |
   | Pods             |               | Pods             |
   +------------------+               +------------------+
          |                                  |
          +---------- CNI / Service Network -+

* kube-proxy may be replaced by an implementation-specific dataplane.
```

The API server is the central entry point. The scheduler selects nodes for unscheduled Pods. Controllers reconcile actual state with desired state. etcd stores cluster state. On workers, kubelet ensures assigned Pods are running through the container runtime.

## Q14. What are the main control-plane components?

| Component | Responsibility |
|---|---|
| kube-apiserver | Exposes and validates the Kubernetes API |
| etcd | Distributed key-value store for cluster state |
| kube-scheduler | Selects a suitable node for each unscheduled Pod |
| kube-controller-manager | Runs controllers that reconcile resources |
| cloud-controller-manager | Integrates with cloud-provider APIs when applicable |

The exact deployment model varies between self-managed and managed Kubernetes services.

## Q15. What is kube-apiserver?

The API server is the front end of the Kubernetes control plane. It handles REST API requests from kubectl, controllers, kubelets, and other clients.

It performs authentication, authorization, admission control, request validation, and persistence interactions with etcd.

Useful commands:

```bash
kubectl cluster-info
kubectl get --raw='/readyz?verbose'
kubectl get --raw='/livez?verbose'
kubectl get pods -n kube-system -o wide
```

For a kubeadm cluster, API server static Pod manifests are commonly located under `/etc/kubernetes/manifests/` on control-plane nodes.

## Q16. What is etcd?

etcd is a strongly consistent distributed key-value store used by Kubernetes to persist cluster state, including resource definitions, configuration, and metadata.

Operational considerations:

- Protect etcd with network isolation and TLS.
- Back up etcd regularly.
- Monitor disk latency, database size, and member health.
- Maintain quorum when operating multiple members.
- Test restore procedures.
- Do not edit etcd data files manually.

Useful commands when etcdctl is correctly configured:

```bash
ETCDCTL_API=3 etcdctl endpoint health
ETCDCTL_API=3 etcdctl endpoint status --write-out=table
ETCDCTL_API=3 etcdctl member list --write-out=table
```

The required endpoints and certificate paths depend on the cluster deployment.

## Q17. What is kube-scheduler?

The scheduler watches for Pods that have no assigned node. It filters nodes that do not meet the Pod's requirements and scores feasible nodes to select a placement.

Scheduling inputs include:

- CPU and memory requests.
- Node selectors and node affinity.
- Taints and tolerations.
- Pod affinity and anti-affinity.
- Topology spread constraints.
- Volume topology and storage constraints.
- Scheduling policies and resource availability.

A Pod remaining in `Pending` may indicate that no node satisfies its scheduling constraints.

## Q18. What is kube-controller-manager?

It runs controllers that continuously compare desired state with observed state and take corrective action.

Examples include:

- Deployment/ReplicaSet-related reconciliation.
- Node lifecycle management.
- EndpointSlice management.
- Job and CronJob control.
- Service account token-related controllers, depending on version and configuration.

Controllers are control loops, not one-time scripts.

## Q19. What is kubelet?

kubelet is the node agent. It watches for Pods assigned to its node and ensures their containers and related resources are running according to the Pod specification.

It communicates with the API server and the container runtime, mounts volumes, executes configured probes, and reports node and Pod status.

Useful commands on a Linux node:

```bash
systemctl status kubelet
journalctl -u kubelet -n 200 --no-pager
journalctl -u kubelet -f
```

## Q20. What is kube-proxy?

kube-proxy is a node-level component that implements Service networking behavior by programming network rules or using an appropriate dataplane mode. Depending on the cluster networking solution, kube-proxy may be replaced or omitted.

Common modes historically include iptables and IPVS. The exact mode and implementation depend on Kubernetes version and cluster configuration.

## Q21. What is the role of the CNI plugin?

The Container Network Interface (CNI) plugin provides Pod networking. It is responsible for connecting Pods to the cluster network and implementing the network behavior required by the chosen plugin.

Examples include Calico, Cilium, and Flannel. Features differ: some provide NetworkPolicy enforcement, routing, encryption, eBPF dataplanes, or advanced observability.

If the CNI is unhealthy, Pods may remain in `ContainerCreating`, networking may fail, or nodes may become `NotReady`.

## Q22. What is the difference between a CNI plugin and kube-proxy?

The CNI provides Pod network connectivity and, depending on the implementation, network policy and routing functions. kube-proxy traditionally implements Service virtual IP forwarding. Some CNI/eBPF solutions can implement Service routing without kube-proxy.

They solve related but distinct networking responsibilities.

## Q23. What are static Pods?

Static Pods are managed directly by kubelet from manifest files on a node rather than being created through a normal workload controller. kubeadm commonly uses static Pods for control-plane components.

Typical location:

```bash
ls -l /etc/kubernetes/manifests/
```

Do not casually edit or delete these files. A malformed manifest can stop a critical control-plane component.

---

# 3. Cluster Components and Control Plane Internals

## Q24. What happens when you run `kubectl apply -f deployment.yaml`?

A typical flow is:

1. kubectl reads the manifest and sends an API request to kube-apiserver.
2. The API server authenticates and authorizes the caller.
3. Admission controls may validate or mutate the request.
4. The API server validates the object and persists the desired state in etcd.
5. The Deployment controller observes the new Deployment and creates or updates a ReplicaSet.
6. The ReplicaSet controller creates Pods to satisfy the replica count.
7. The scheduler assigns each unscheduled Pod to a suitable node.
8. The kubelet on each selected node observes the assigned Pod.
9. The container runtime pulls the image and creates containers.
10. CNI networking and volume setup are performed as required.
11. The kubelet reports status and executes configured health probes.
12. Controllers continue reconciling the workload.

This explains why a successful `kubectl apply` does not mean the application is already running or healthy. Always inspect rollout and Pod status.

## Q25. What is reconciliation?

Reconciliation is the continuous process of comparing desired state with observed state and making changes to reduce the difference.

For example, if a Deployment specifies four replicas but only three Pods exist, the ReplicaSet controller attempts to create another Pod. If a Pod is deleted manually, its controller may recreate it.

## Q26. What is the difference between desired state and current state?

- **Desired state:** What the resource specification declares, usually in `spec`.
- **Current/observed state:** What Kubernetes currently observes, commonly represented in `status` and related resources.

Use:

```bash
kubectl get deployment my-app -o yaml
kubectl describe deployment my-app
kubectl get pods -l app=my-app -o wide
```

## Q27. What is an EndpointSlice?

EndpointSlices represent network endpoints associated with a Service. They provide a scalable way to track backend addresses and ports. Service routing components use this information to direct traffic to eligible Pods.

Inspect them with:

```bash
kubectl get endpointslices -n production
kubectl describe endpointslice <name> -n production
```

An empty or unexpected EndpointSlice can indicate Service selector mismatch, Pod readiness issues, or endpoint controller problems.

## Q28. What are admission controllers?

Admission controllers intercept API requests after authentication and authorization but before persistence. They can validate, reject, or mutate requests.

Examples of policy areas include Pod security, defaulting, resource constraints, and organizational policy. Modern clusters may use built-in admission plugins and admission webhooks.

A webhook outage or timeout can cause API requests to fail, so admission webhooks must be operated with availability and timeout behavior in mind.

## Q29. What is the difference between authentication, authorization, and admission?

- **Authentication:** Who is making the request?
- **Authorization:** Is that identity allowed to perform this action on this resource?
- **Admission:** Should the requested object be accepted, rejected, or modified according to policy?

These are separate stages in API request processing.

---

# 4. Kubernetes Installation and Cluster Lifecycle

## Q30. What are common Kubernetes installation methods?

Common approaches include:

- kubeadm on Linux virtual machines or physical servers.
- Managed Kubernetes services from cloud providers.
- Distribution-specific platforms such as OpenShift or Rancher-managed Kubernetes.
- Lightweight distributions for edge or constrained environments.
- Kubernetes installed through automation and infrastructure provisioning tools.

For a self-managed enterprise Linux environment, kubeadm is a common upstream-supported bootstrap tool. The chosen method must match operational support, networking, storage, upgrade, and availability requirements.

## Q31. What is kubeadm?

kubeadm is a tool for bootstrapping a Kubernetes cluster and managing selected lifecycle operations such as control-plane initialization and node joining.

Typical commands:

```bash
kubeadm version
kubeadm init --config kubeadm-config.yaml
kubeadm token create --print-join-command
kubeadm join <API_SERVER>:6443 --token <TOKEN> --discovery-token-ca-cert-hash sha256:<HASH>
```

The exact configuration depends on Kubernetes version, CRI runtime, CNI, certificates, and network design. Do not copy a join token or certificate hash from an unrelated cluster.

## Q32. What prerequisites should be checked before installing Kubernetes on Linux?

Typical checks include:

- Supported Linux distribution and kernel.
- Hostname and stable IP addressing.
- DNS and time synchronization.
- Required network connectivity and firewall rules.
- Container runtime installation and CRI configuration.
- Swap configuration according to the selected kubelet configuration and Kubernetes release requirements.
- Kernel modules and sysctl settings required by the network plugin.
- CPU, memory, and disk capacity.
- Consistent Kubernetes package versions.
- Trusted package repositories and image registry access.

Useful checks:

```bash
hostnamectl
ip -br address
ip route
getent hosts <api-server-name>
timedatectl
free -h
lsblk
df -h
systemctl status containerd
systemctl status kubelet
```

## Q33. What is the role of the container runtime during installation?

The runtime starts and manages containers on each node. kubelet communicates with it through CRI. Common choices are containerd and CRI-O.

For containerd:

```bash
systemctl status containerd
containerd --version
crictl info
crictl ps -a
```

`crictl` must be configured to use the correct CRI endpoint. A running containerd service alone does not prove that kubelet can use it successfully.

## Q34. What is the purpose of `kubeadm init`?

`kubeadm init` initializes the first control-plane node. It performs bootstrap operations such as generating certificates, writing static Pod manifests, configuring the local API endpoint, and producing instructions for joining nodes.

After initialization, configure an administrator kubeconfig and install a compatible CNI plugin before expecting normal Pod networking.

Example kubeconfig setup for the current user:

```bash
mkdir -p "$HOME/.kube"
sudo cp -i /etc/kubernetes/admin.conf "$HOME/.kube/config"
sudo chown "$(id -u):$(id -g)" "$HOME/.kube/config"
kubectl get nodes
```

The admin kubeconfig is highly privileged. Do not distribute it to routine users or CI/CD jobs.

## Q35. Why is a CNI plugin required after kubeadm initialization?

kubeadm bootstraps the control plane but does not choose and install every cluster network implementation. A compatible CNI plugin is needed to provide Pod networking. Until networking is correctly installed, nodes may remain `NotReady` and CoreDNS may not become healthy.

Follow the CNI project's compatibility and installation instructions for the exact Kubernetes version and network CIDR.

## Q36. How do you add a worker node to a cluster?

On a control-plane node, generate a join command:

```bash
kubeadm token create --print-join-command
```

Run the generated command on the worker node with the required privileges. Then verify from an authorized administrative context:

```bash
kubectl get nodes -o wide
kubectl describe node <worker-node>
```

If joining fails, check time synchronization, DNS, port 6443 reachability, token validity, CA hash, runtime configuration, and kubelet logs.

## Q37. How do you drain a node for maintenance?

Drain evicts eligible Pods from a node so workloads can be rescheduled elsewhere.

```bash
kubectl cordon <node-name>
kubectl drain <node-name> --ignore-daemonsets
```

Depending on workload and storage design, you may need to handle local data, PodDisruptionBudgets, unmanaged Pods, or emptyDir volumes. Do not add `--delete-emptydir-data` or force flags automatically; understand the data-loss and availability impact first.

After maintenance:

```bash
kubectl uncordon <node-name>
kubectl get nodes
```

## Q38. How do you upgrade a kubeadm cluster?

A safe upgrade is planned and performed one supported version step at a time, following the Kubernetes version-skew and kubeadm upgrade policies.

High-level process:

1. Read release notes and version-skew policy.
2. Verify backups, especially etcd and critical application data.
3. Confirm cluster health and available capacity.
4. Upgrade the first control-plane node using the supported kubeadm procedure.
5. Upgrade kubelet and kubectl packages as required.
6. Upgrade additional control-plane nodes in the supported order.
7. Drain and upgrade worker nodes in controlled batches.
8. Validate CNI, CSI, CoreDNS, ingress, monitoring, and workloads.
9. Review deprecated APIs and application compatibility.

Do not jump across unsupported minor versions or upgrade all nodes simultaneously.

## Q39. How do you verify cluster health after an upgrade?

```bash
kubectl get nodes -o wide
kubectl get pods -A
kubectl get componentstatuses  # Deprecated/removed in modern releases; do not rely on it.
kubectl get --raw='/readyz?verbose'
kubectl get --raw='/livez?verbose'
kubectl get events -A --sort-by=.metadata.creationTimestamp
```

Also validate application endpoints, storage mounts, DNS, CNI behavior, ingress, and monitoring/alerting. A healthy API server alone does not prove that application services are healthy.

---

# 5. Nodes, Labels, Taints, and Scheduling

## Q40. What is a Node?

A Node is a machine that provides compute resources to the cluster. It may be a physical server or virtual machine.

Inspect nodes:

```bash
kubectl get nodes -o wide
kubectl describe node <node-name>
kubectl top nodes
```

Node conditions include `Ready`, `MemoryPressure`, `DiskPressure`, and `PIDPressure`.

## Q41. What is a node label?

Labels are key-value metadata used to organize and select Kubernetes objects. Node labels can influence scheduling through `nodeSelector`, node affinity, and other mechanisms.

```bash
kubectl label node worker-01 workload=database
kubectl get nodes --show-labels
kubectl get nodes -l workload=database
```

Use stable, meaningful labels and avoid using labels as a substitute for security controls.

## Q42. What is a taint and toleration?

A taint is applied to a node to repel Pods unless they have a matching toleration. A toleration allows a Pod to be considered for scheduling on a tainted node; it does not guarantee that the Pod will be scheduled there.

Example:

```bash
kubectl taint nodes worker-01 dedicated=database:NoSchedule
```

Pod toleration:

```yaml
spec:
  tolerations:
    - key: dedicated
      operator: Equal
      value: database
      effect: NoSchedule
```

Common effects:

- `NoSchedule`: New non-tolerating Pods are not scheduled there.
- `PreferNoSchedule`: Scheduler tries to avoid the node when possible.
- `NoExecute`: Non-tolerating Pods may be evicted, and new ones are not scheduled.

## Q43. What is the difference between nodeSelector and node affinity?

`nodeSelector` is a simple label match. Node affinity provides more expressive required and preferred scheduling rules.

Example:

```yaml
spec:
  affinity:
    nodeAffinity:
      requiredDuringSchedulingIgnoredDuringExecution:
        nodeSelectorTerms:
          - matchExpressions:
              - key: disktype
                operator: In
                values: [ssd]
```

Use required rules for hard placement constraints and preferred rules for soft preferences.

## Q44. What is Pod affinity and anti-affinity?

Pod affinity attracts a Pod toward nodes that already run matching Pods. Pod anti-affinity discourages or prevents placement near matching Pods.

Common uses:

- Co-locate tightly communicating components.
- Spread replicas across nodes or zones.
- Reduce the impact of a node failure.

Pod anti-affinity can make Pods unschedulable if the cluster does not have enough eligible topology domains. Prefer topology spread constraints for many replica-spreading use cases.

## Q45. What are topology spread constraints?

Topology spread constraints distribute Pods across topology domains such as nodes or zones to improve availability.

Example:

```yaml
spec:
  topologySpreadConstraints:
    - maxSkew: 1
      topologyKey: kubernetes.io/hostname
      whenUnsatisfiable: DoNotSchedule
      labelSelector:
        matchLabels:
          app: web
```

The topology labels must exist on nodes. Understand `maxSkew` and `whenUnsatisfiable` because strict constraints can prevent scheduling when capacity is insufficient.

## Q46. What is a PodDisruptionBudget (PDB)?

A PDB defines the minimum available or maximum unavailable number of replicas during supported voluntary disruptions, such as a node drain.

Example:

```yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: web-pdb
  namespace: production
spec:
  minAvailable: 2
  selector:
    matchLabels:
      app: web
```

A PDB does not prevent involuntary failures such as a sudden hardware outage. An overly strict PDB can block maintenance operations, so configure it with replica count and recovery capacity in mind.

---

# 6. Pods and Workload Controllers

## Q47. What is a Pod lifecycle?

A Pod commonly moves through phases such as `Pending`, `Running`, `Succeeded`, or `Failed`. `Unknown` may appear when the node state cannot be determined.

These phases are not a complete description of container health. Inspect container state and conditions:

```bash
kubectl get pod <pod-name> -n <namespace> -o wide
kubectl describe pod <pod-name> -n <namespace>
kubectl get pod <pod-name> -n <namespace> -o yaml
```

Container states include `Waiting`, `Running`, and `Terminated`.

## Q48. What is the difference between Pod phase and container state?

Pod phase summarizes the Pod's high-level lifecycle. Container state describes an individual container's current runtime state and may include a reason such as `CrashLoopBackOff`, `ImagePullBackOff`, or `ContainerCreating`.

A Pod can have phase `Running` while one of its containers is restarting or not ready. Check readiness conditions and each container state.

## Q49. What is a ReplicaSet?

A ReplicaSet ensures that a specified number of matching Pod replicas are running. It is usually managed by a Deployment rather than created directly for ordinary stateless applications.

```bash
kubectl get replicasets -n production
kubectl describe rs <replicaset-name> -n production
```

## Q50. What is a Deployment?

A Deployment manages stateless application replicas through ReplicaSets. It supports declarative updates, scaling, rollout status, rollout history, and rollback.

```bash
kubectl create deployment web --image=nginx:1.27
kubectl scale deployment/web --replicas=4
kubectl rollout status deployment/web
kubectl rollout history deployment/web
kubectl rollout undo deployment/web
```

## Q51. What is a DaemonSet?

A DaemonSet ensures that a copy of a Pod runs on each eligible node, or on nodes selected by its scheduling rules.

Common uses:

- Log collection agents.
- Node monitoring agents.
- CNI components.
- Storage or security agents.

```bash
kubectl get daemonsets -A
kubectl describe daemonset <name> -n <namespace>
```

## Q52. What is a StatefulSet?

A StatefulSet manages Pods that require stable identities and often persistent storage. It provides stable ordinal names, stable network identity when paired with a headless Service, and ordered deployment/scaling behavior according to its policy.

Common use cases include databases and clustered systems, but StatefulSet alone does not make an application highly available. The application must support clustering, replication, recovery, and consistent storage behavior.

## Q53. What is a Job?

A Job creates one or more Pods and tracks successful completion. It is appropriate for finite tasks such as migrations, batch processing, and one-time administrative work.

```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: db-migration
spec:
  backoffLimit: 3
  template:
    spec:
      restartPolicy: Never
      containers:
        - name: migrate
          image: example/migrator:1.0
          command: ["/app/migrate"]
```

## Q54. What is a CronJob?

A CronJob creates Jobs on a schedule using cron syntax.

```yaml
apiVersion: batch/v1
kind: CronJob
metadata:
  name: nightly-report
spec:
  schedule: "0 2 * * *"
  concurrencyPolicy: Forbid
  successfulJobsHistoryLimit: 3
  failedJobsHistoryLimit: 3
  jobTemplate:
    spec:
      template:
        spec:
          restartPolicy: OnFailure
          containers:
            - name: report
              image: example/report:1.0
              command: ["/app/run-report"]
```

Consider time zones, concurrency policy, missed schedules, job deadlines, and idempotency.

## Q55. When should you use Deployment, StatefulSet, DaemonSet, Job, or CronJob?

| Workload | Typical purpose |
|---|---|
| Deployment | Stateless long-running application |
| StatefulSet | Workload needing stable identity and/or persistent volume association |
| DaemonSet | One Pod per eligible node |
| Job | Finite task that should complete |
| CronJob | Scheduled finite task |

Choose based on workload lifecycle and data requirements, not merely because one controller is familiar.

---

# 7. Deployments, ReplicaSets, and StatefulSets

## Q56. What is a rolling update?

A rolling update gradually replaces old Pods with new Pods while respecting Deployment update settings such as `maxSurge` and `maxUnavailable`.

Example:

```yaml
spec:
  replicas: 4
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 1
```

The values control how many additional Pods may be created and how many may be unavailable during an update. Readiness probes and application compatibility are essential to a safe rollout.

## Q57. How do you roll back a Deployment?

```bash
kubectl rollout history deployment/my-app -n production
kubectl rollout history deployment/my-app --revision=3 -n production
kubectl rollout undo deployment/my-app -n production
kubectl rollout status deployment/my-app -n production
```

Rollback restores a previous Pod template revision. It does not automatically reverse database schema changes, external side effects, or incompatible data migrations.

## Q58. What is a failed rollout and how do you investigate it?

Start with:

```bash
kubectl rollout status deployment/my-app -n production
kubectl describe deployment my-app -n production
kubectl get rs -n production -l app=my-app
kubectl get pods -n production -l app=my-app -o wide
kubectl get events -n production --sort-by=.metadata.creationTimestamp
```

Then inspect Pod events, container logs, image availability, resource requests, probes, secrets, volumes, and node capacity. Do not roll back blindly before understanding whether the issue is in the image, configuration, infrastructure, or external dependency.

## Q59. What is a headless Service and why is it used with StatefulSets?

A headless Service is created with `clusterIP: None`. It does not allocate a normal virtual IP. Instead, DNS can return individual Pod addresses for the selected endpoints.

StatefulSets often use a headless Service to provide stable DNS identities for Pods, for example:

```text
postgres-0.database.default.svc.cluster.local
postgres-1.database.default.svc.cluster.local
```

The actual DNS name depends on the StatefulSet, Service, namespace, and cluster domain.

---

# 8. Services, Networking, DNS, and Ingress

## Q60. What is a Kubernetes Service?

A Service provides a stable virtual network endpoint for a set of Pods selected by labels. Pod IPs can change as Pods are replaced; clients should normally connect through a Service rather than hard-coding Pod IP addresses.

## Q61. What are the main Service types?

| Type | Purpose |
|---|---|
| ClusterIP | Internal cluster virtual IP; default type |
| NodePort | Exposes a port on each eligible node |
| LoadBalancer | Requests an external load balancer from an implementation/provider |
| ExternalName | Maps a Service name to an external DNS name |

Example:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: web
  namespace: production
spec:
  type: ClusterIP
  selector:
    app: web
  ports:
    - name: http
      port: 80
      targetPort: 8080
      protocol: TCP
```

## Q62. What is the difference between `port`, `targetPort`, and `nodePort`?

- `port`: Port exposed by the Service.
- `targetPort`: Port on the selected Pod/container endpoint.
- `nodePort`: Port exposed on nodes for a NodePort Service.

They are not necessarily the same number.

## Q63. How does Service discovery work?

Kubernetes DNS provides records for Services. A normal Service resolves to its virtual IP. A headless Service resolves to endpoint addresses. Pods can typically access Services by DNS names such as:

```text
service-name.namespace.svc.cluster.local
```

The cluster domain can differ from `cluster.local`.

## Q64. What is CoreDNS?

CoreDNS is commonly deployed as the cluster DNS service. It resolves Kubernetes Service and Pod-related DNS records and can forward other queries according to its configuration.

```bash
kubectl get pods -n kube-system -l k8s-app=kube-dns
kubectl get service -n kube-system kube-dns
kubectl logs -n kube-system deployment/coredns
```

A CoreDNS issue can affect service discovery even when Pod-to-Pod IP connectivity works.

## Q65. What is Ingress?

Ingress is an API resource that describes HTTP and HTTPS routing from outside the cluster to Services. It requires an Ingress controller to implement the rules.

An Ingress object alone does not create a working load balancer or proxy.

Example:

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: web
  namespace: production
spec:
  ingressClassName: nginx
  rules:
    - host: app.example.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: web
                port:
                  number: 80
```

## Q66. What is the difference between Ingress and a Service of type LoadBalancer?

A LoadBalancer Service generally exposes one Service through an external load-balancing implementation. Ingress provides HTTP/HTTPS host and path routing and can route multiple applications through a shared controller/load-balancer endpoint.

The appropriate design depends on the cluster environment, traffic type, controller, TLS requirements, and availability needs.

## Q67. What is a NetworkPolicy?

A NetworkPolicy defines rules for controlling traffic to and/or from selected Pods. It requires a network plugin that supports NetworkPolicy enforcement.

Example default-deny ingress policy:

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-ingress
  namespace: production
spec:
  podSelector: {}
  policyTypes:
    - Ingress
```

A policy object without an enforcing CNI may have no effect. Design allow rules carefully so DNS, monitoring, ingress, and application dependencies remain reachable.

## Q68. How do you troubleshoot a Service that cannot reach its Pods?

Check:

```bash
kubectl get svc <service-name> -n <namespace> -o yaml
kubectl get pods -n <namespace> --show-labels
kubectl get endpointslice -n <namespace> -l kubernetes.io/service-name=<service-name>
kubectl describe svc <service-name> -n <namespace>
```

Verify selector labels, Pod readiness, `targetPort`, protocol, NetworkPolicies, CNI health, and application listening address. An application bound only to `127.0.0.1` inside its container may not accept traffic arriving through the Pod IP.

## Q69. How do you troubleshoot cluster DNS?

Run a temporary diagnostic Pod using an approved image:

```bash
kubectl run dns-test -n default --rm -it \
  --image=busybox:1.36 --restart=Never -- sh
```

Inside it:

```sh
cat /etc/resolv.conf
nslookup kubernetes.default
nslookup web.production.svc.cluster.local
```

Then inspect CoreDNS Pods, logs, Service endpoints, upstream resolvers, NetworkPolicies, and node networking. Use an image available in your internal registry in restricted environments.

## Q70. What is MTU and why can it matter in Kubernetes networking?

MTU is the maximum packet size for a network interface. Overlay encapsulation can reduce the effective payload MTU. A mismatch may cause fragmented or dropped packets and produce intermittent connectivity problems, especially for larger packets.

Check interface MTU and CNI configuration on nodes. Validate the actual network path rather than changing MTU values without understanding the underlying physical and overlay network.

---

# 9. Storage, Volumes, PV, PVC, and CSI

## Q71. Why does Kubernetes need persistent storage?

A container's writable layer is not a reliable place for data that must survive container replacement. Persistent storage allows application data to outlive an individual Pod/container lifecycle.

## Q72. What is a Volume?

A Volume provides storage that can be mounted into containers in a Pod. Different volume types have different lifecycle and persistence properties. `emptyDir` is tied to the Pod's lifetime on a node; persistent volumes can outlive individual Pods.

## Q73. What is PersistentVolume (PV)?

A PersistentVolume is a cluster resource representing storage provisioned by an administrator or dynamically through a StorageClass and CSI provisioner.

## Q74. What is PersistentVolumeClaim (PVC)?

A PVC is a user's request for storage with requirements such as capacity, access modes, and possibly a StorageClass. Kubernetes binds it to a suitable PV or triggers dynamic provisioning.

## Q75. What is a StorageClass?

A StorageClass describes a class of storage and identifies a provisioner and parameters for dynamic volume provisioning.

```bash
kubectl get storageclass
kubectl describe storageclass <storage-class>
```

## Q76. What are common PV access modes?

- `ReadWriteOnce` (RWO): Read-write mounting by a single node at a time; it does not necessarily mean only one Pod.
- `ReadOnlyMany` (ROX): Read-only mounting by many nodes, if supported.
- `ReadWriteMany` (RWX): Read-write mounting by many nodes, if supported.
- `ReadWriteOncePod` (RWOP): Read-write mounting by a single Pod, when supported by the CSI driver and Kubernetes version.

Support depends on the storage backend and CSI driver.

## Q77. What is the Container Storage Interface (CSI)?

CSI is a standard interface that allows storage vendors to integrate storage systems with Kubernetes. CSI drivers can provision, attach, mount, resize, and snapshot volumes according to their capabilities.

Inspect CSI components:

```bash
kubectl get csidrivers
kubectl get pods -A | grep -i csi
kubectl get volumeattachments
```

## Q78. What is the difference between static and dynamic provisioning?

- **Static provisioning:** An administrator creates PV resources in advance.
- **Dynamic provisioning:** A PVC references a StorageClass and the provisioner creates storage automatically.

Dynamic provisioning reduces manual work but requires a correctly configured StorageClass and healthy CSI infrastructure.

## Q79. What happens when a PVC remains Pending?

Possible causes include:

- No matching PV for static provisioning.
- Missing or incorrect StorageClass.
- CSI provisioner unavailable.
- Unsupported access mode or volume size.
- Storage backend quota or capacity exhaustion.
- Topology constraints or delayed binding behavior.

Investigate:

```bash
kubectl describe pvc <pvc-name> -n <namespace>
kubectl get pv
kubectl get storageclass
kubectl get events -n <namespace> --sort-by=.metadata.creationTimestamp
kubectl get pods -A | grep -i csi
```

## Q80. What is the reclaim policy?

The PV reclaim policy controls what happens to the underlying storage asset after a claim is released. Common policies are `Retain`, `Delete`, and (legacy/deprecated behavior) `Recycle` in older contexts. Use the supported policies for the current Kubernetes version and storage provisioner.

`Retain` preserves the storage for manual recovery or reuse. `Delete` may remove the backing storage asset. Confirm backend behavior before changing reclaim policies.

## Q81. What is volume expansion?

Some StorageClasses and CSI drivers support expanding a PVC. Expansion usually requires `allowVolumeExpansion: true` and a compatible backend/filesystem. Follow the storage vendor's procedure and verify the filesystem resize completed.

## Q82. How do you troubleshoot a volume mount failure?

```bash
kubectl describe pod <pod-name> -n <namespace>
kubectl describe pvc <pvc-name> -n <namespace>
kubectl get pv
kubectl get volumeattachments
kubectl get events -n <namespace> --sort-by=.metadata.creationTimestamp
```

Inspect CSI controller/node logs, node kernel logs, backend health, attachment limits, filesystem errors, permissions, and topology. Avoid deleting PV/PVC resources as a first troubleshooting step because this can cause data loss.

---

# 10. ConfigMaps, Secrets, and Configuration Management

## Q83. What is a ConfigMap?

A ConfigMap stores non-confidential configuration data as key-value pairs or files. It can be consumed as environment variables, command arguments, or mounted files.

```bash
kubectl create configmap app-config \
  --from-literal=LOG_LEVEL=info \
  -n production
kubectl get configmap app-config -n production -o yaml
```

## Q84. What is a Secret?

A Secret stores sensitive values such as passwords, tokens, and certificates. By default, Secret data is base64-encoded in API representations; base64 is not encryption.

Protect Secrets with encryption at rest, strict RBAC, secure backup handling, and external secret-management integration where appropriate.

## Q85. What is the difference between ConfigMap and Secret?

| ConfigMap | Secret |
|---|---|
| Non-confidential configuration | Sensitive configuration |
| Values are stored as ordinary configuration data | Data is base64-encoded in API representations |
| Not intended for credentials | Intended for credentials and sensitive values |
| Requires access control | Requires especially strict access control |

Neither resource should be treated as secure merely because it exists in Kubernetes.

## Q86. How can a Pod consume a ConfigMap?

As environment variables:

```yaml
spec:
  containers:
    - name: app
      image: example/app:1.0
      envFrom:
        - configMapRef:
            name: app-config
```

As a mounted volume:

```yaml
spec:
  containers:
    - name: app
      image: example/app:1.0
      volumeMounts:
        - name: config
          mountPath: /etc/app/config
          readOnly: true
  volumes:
    - name: config
      configMap:
        name: app-config
```

Environment variables injected at container start do not update in an already running process when the ConfigMap changes. Mounted ConfigMap files may update eventually, but the application must reload them if needed.

## Q87. How do you create a Secret safely?

Avoid putting real secrets directly into shell history, chat, source control, or shared manifests. Use a secure secret-management workflow. For an interactive operational example:

```bash
kubectl create secret generic db-credentials \
  --from-file=username=./db-user \
  --from-file=password=./db-password \
  -n production
```

Restrict who can read the Secret and ensure the files and terminal environment are protected.

## Q88. What is encryption at rest for Kubernetes Secrets?

Encryption at rest protects sensitive API data stored in etcd. It must be configured at the API server and supported by the cluster's key-management process. Back up encryption configuration and keys securely; losing required keys can make stored data unreadable.

## Q89. How do you update application configuration safely?

Use version-controlled manifests or a controlled configuration deployment process. Understand whether the application reads configuration dynamically or only at startup. For environment-variable changes, Pods usually need to be recreated. Use a Deployment rollout and validate the new version.

Avoid manually editing live resources as the only source of truth when GitOps or declarative configuration is in use.

---

# 11. Resource Management, Requests, Limits, and QoS

## Q90. What are CPU and memory requests?

Requests represent the resources Kubernetes uses primarily for scheduling decisions. A Pod's requested CPU and memory must fit the node's allocatable capacity along with other scheduling constraints.

## Q91. What are CPU and memory limits?

Limits define resource ceilings enforced by the runtime/kernel mechanisms. CPU limits can throttle execution. Memory limits can cause a container to be terminated with an OOM kill if it exceeds the allowed memory.

Example:

```yaml
resources:
  requests:
    cpu: "250m"
    memory: "256Mi"
  limits:
    cpu: "1"
    memory: "512Mi"
```

## Q92. What does `250m` CPU mean?

Kubernetes CPU is expressed in cores. `1000m` equals one CPU core; `250m` equals one quarter of a core. CPU is a compressible resource, so CPU contention commonly causes throttling rather than immediate container termination.

## Q93. What are Kubernetes QoS classes?

Kubernetes assigns Pods one of three Quality of Service classes:

- **Guaranteed:** Every container has CPU and memory requests equal to limits, with the required values set.
- **Burstable:** The Pod does not meet Guaranteed criteria but has at least one resource request or limit.
- **BestEffort:** No CPU or memory requests/limits are specified for containers.

QoS affects eviction behavior under node resource pressure. It is not a substitute for capacity planning.

## Q94. What is OOMKilled?

`OOMKilled` indicates that a container was terminated due to an out-of-memory condition. It may have exceeded its memory limit or the node may have experienced memory pressure.

Investigate:

```bash
kubectl describe pod <pod-name> -n <namespace>
kubectl get pod <pod-name> -n <namespace> -o jsonpath='{.status.containerStatuses[*].lastState}'
kubectl top pod <pod-name> -n <namespace> --containers
kubectl top nodes
```

Also inspect application memory behavior, recent releases, node pressure, and historical monitoring data. Increasing the limit without diagnosing a leak can postpone rather than solve the problem.

## Q95. What is ResourceQuota?

ResourceQuota limits aggregate resource consumption in a Namespace, such as CPU, memory, Pods, PVCs, or object counts.

## Q96. What is LimitRange?

LimitRange can set default resource requests/limits and enforce minimum or maximum resource values for objects in a Namespace.

ResourceQuota and LimitRange help prevent one team or workload from consuming all shared cluster capacity.

---

# 12. Probes, Health Checks, and Application Lifecycle

## Q97. What is a liveness probe?

A liveness probe determines whether a container should be restarted. It should detect a condition from which the process cannot recover without restart.

## Q98. What is a readiness probe?

A readiness probe determines whether a container is ready to receive traffic. A failed readiness probe removes the Pod from eligible Service endpoints, but does not by itself restart the container.

## Q99. What is a startup probe?

A startup probe gives slow-starting applications additional time to initialize. While it has not succeeded, liveness and readiness probes are not used in the normal way for that container.

Example:

```yaml
containers:
  - name: app
    image: example/app:1.0
    startupProbe:
      httpGet:
        path: /health/startup
        port: 8080
      periodSeconds: 10
      failureThreshold: 30
    readinessProbe:
      httpGet:
        path: /health/ready
        port: 8080
      periodSeconds: 5
      failureThreshold: 3
    livenessProbe:
      httpGet:
        path: /health/live
        port: 8080
      periodSeconds: 10
      failureThreshold: 3
```

## Q100. What is the difference between readiness and liveness?

| Readiness | Liveness |
|---|---|
| Controls whether the Pod receives Service traffic | Controls whether kubelet restarts the container |
| Can fail during temporary dependency unavailability | Should detect an unrecoverable process condition |
| Does not normally restart the container | Repeated failure triggers restart |

A poorly designed liveness probe that checks every external dependency can cause restart loops during a dependency outage and make the incident worse.

## Q101. What happens when a readiness probe fails?

The Pod is marked not ready and is excluded from normal Service endpoint traffic while the condition persists. The container is not automatically restarted solely because readiness fails.

## Q102. What is graceful termination?

When a Pod is terminated, Kubernetes normally marks it for deletion, runs lifecycle handling such as `preStop` where configured, sends the termination signal to the container process, and waits up to the configured grace period before forceful termination.

Applications should handle SIGTERM, stop accepting new work, finish or safely abandon in-flight requests, and exit within the grace period.

---

# 13. Scheduling, Affinity, Topology, and Disruption Management

## Q103. What does `Pending` mean for a Pod?

`Pending` means the Pod has been accepted by the cluster but one or more containers have not yet been set up and made ready to run. It may be waiting for scheduling, storage, image pulling, or another prerequisite.

Check:

```bash
kubectl describe pod <pod-name> -n <namespace>
kubectl get events -n <namespace> --sort-by=.metadata.creationTimestamp
kubectl get nodes
kubectl describe node <node-name>
```

## Q104. What causes `FailedScheduling`?

Common causes:

- Insufficient CPU or memory based on requests.
- Node selector or affinity cannot be satisfied.
- Untolerated taints.
- Pod anti-affinity or topology spread constraints.
- PVC topology or volume binding restrictions.
- Node unschedulable or not ready.

Read the scheduler event message; it usually identifies the constraints that excluded nodes.

## Q105. What is preemption?

Preemption allows the scheduler to consider evicting lower-priority Pods to make room for a higher-priority Pod, if the policy and constraints permit it. PriorityClass should be used carefully because high-priority workloads can disrupt lower-priority services.

## Q106. What is a PriorityClass?

A PriorityClass assigns a priority value to Pods and influences scheduling and preemption decisions. It does not reserve capacity automatically. Critical system workloads and business applications should have deliberate priority policies.

---

# 14. RBAC, Authentication, Authorization, and Security

## Q107. What is RBAC?

Role-Based Access Control (RBAC) authorizes users, groups, or service accounts to perform actions on Kubernetes resources.

Core RBAC resources:

- Role: Permissions within one Namespace.
- ClusterRole: Permissions that can apply cluster-wide or be reused in bindings.
- RoleBinding: Grants a Role or ClusterRole within a Namespace.
- ClusterRoleBinding: Grants a ClusterRole at cluster scope.

## Q108. What is the difference between Role and ClusterRole?

A Role is namespaced. A ClusterRole is cluster-scoped and can define permissions for cluster-scoped resources or be bound within a Namespace. The binding object determines the scope of the grant.

## Q109. What is a ServiceAccount?

A ServiceAccount is an identity for a process running in a Pod or another Kubernetes client. Pods can use a ServiceAccount to authenticate to the Kubernetes API.

Create and inspect:

```bash
kubectl create serviceaccount app-sa -n production
kubectl get serviceaccounts -n production
```

Use a dedicated ServiceAccount for each workload where practical, and grant only the required permissions.

## Q110. How do you check whether an identity can perform an action?

```bash
kubectl auth can-i get pods -n production
kubectl auth can-i create deployments -n production
kubectl auth can-i list secrets -n production --as=system:serviceaccount:production:app-sa
```

The caller must have permission to impersonate the requested identity when using `--as`.

## Q111. What is the principle of least privilege?

Grant only the minimum permissions required for a user, group, or ServiceAccount to perform its task. Avoid using `cluster-admin` for routine automation or application workloads.

## Q112. How should kubeconfig files be protected?

Kubeconfig files may contain client certificates, tokens, or references to authentication plugins. Protect them with strict filesystem permissions, secure storage, short-lived credentials where supported, and access auditing. Never place an administrator kubeconfig in a public repository or an unrestricted CI/CD variable.

## Q113. What is Pod Security Admission?

Pod Security Admission is a built-in mechanism that applies Pod Security Standards at the Namespace level using modes such as `enforce`, `audit`, and `warn`. It helps restrict risky Pod configurations.

Example labels (choose the appropriate policy level for the workload):

```bash
kubectl label namespace production \
  pod-security.kubernetes.io/enforce=baseline \
  pod-security.kubernetes.io/audit=restricted \
  pod-security.kubernetes.io/warn=restricted
```

Validate existing workloads before enabling enforcement in production. A policy that is too strict can prevent legitimate workloads from being created.

## Q114. Why should privileged containers be restricted?

Privileged containers can receive broad access to host devices and kernel capabilities. A compromised privileged container may create a path to compromise the node and potentially other workloads. Use privileged mode only for narrowly justified infrastructure components and isolate those workloads.

## Q115. How do you secure the Kubernetes API server?

Important controls include:

- Strong authentication and TLS.
- Least-privilege RBAC.
- Network restrictions to the API endpoint.
- Audit logging.
- Secure admission policies.
- Encryption at rest for sensitive data.
- Regular patching and version upgrades.
- Protection of control-plane certificates and kubeconfigs.
- Monitoring API server availability and suspicious access.

---

# 15. Network Policies and Cluster Network Security

## Q116. Does Kubernetes isolate Pods from each other by default?

Kubernetes networking generally permits Pod-to-Pod communication by default unless the network implementation or policies restrict it. Use NetworkPolicies and a supporting CNI to implement workload network segmentation.

## Q117. How would you implement default-deny ingress and then allow only required traffic?

First create a default-deny ingress policy for the namespace, then add narrowly scoped allow policies for approved sources and ports. Validate DNS, monitoring, ingress-controller, and application dependency flows. NetworkPolicy behavior can differ by plugin, especially around host-network Pods and policy extensions.

## Q118. How do you troubleshoot a NetworkPolicy blocking traffic?

1. Identify source and destination Pods and namespaces.
2. Check labels selected by the policy.
3. Review both ingress and egress policies.
4. Confirm the CNI enforces NetworkPolicy.
5. Check DNS and required service ports.
6. Test connectivity from an approved diagnostic Pod.
7. Review CNI logs and flow observability if available.

```bash
kubectl get networkpolicy -A
kubectl describe networkpolicy <policy-name> -n <namespace>
kubectl get pods -n <namespace> --show-labels
```

Do not disable all network policies as a permanent troubleshooting fix.

---

# 16. Helm and Package Management

## Q119. What is Helm?

Helm is a package manager for Kubernetes. It packages related Kubernetes manifests into charts and supports values-based configuration, release history, upgrades, and rollbacks.

## Q120. What is a Helm chart?

A chart is a collection of files that describe a Kubernetes application. Common chart elements include `Chart.yaml`, `values.yaml`, and templates under `templates/`.

## Q121. What is the difference between a chart, release, and repository?

- **Chart:** Packaged Kubernetes application definition.
- **Release:** An installed instance of a chart in a cluster.
- **Repository:** A location from which charts can be distributed.

## Q122. How do you install and upgrade a Helm release?

```bash
helm repo add stable https://charts.example.com
helm repo update
helm search repo my-chart
helm show values stable/my-chart
helm install my-release stable/my-chart -n production --create-namespace
helm list -n production
helm upgrade my-release stable/my-chart -n production -f values-prod.yaml
```

Use a trusted chart source and review rendered manifests before applying changes.

## Q123. How do you inspect and roll back a Helm release?

```bash
helm status my-release -n production
helm history my-release -n production
helm get values my-release -n production
helm get manifest my-release -n production
helm rollback my-release 2 -n production
```

A Helm rollback does not automatically reverse external database migrations or data changes.

## Q124. What is the difference between Helm and Kustomize?

Helm uses charts and templating with values. Kustomize applies declarative overlays and patches to base manifests without requiring a template language. Both can be used to manage environment-specific Kubernetes configuration. Choose based on maintainability, reuse, and team workflow.

---

# 17. Kubernetes with Docker, Container Runtimes, and Registries

## Q125. Does Kubernetes require Docker Engine?

No. Kubernetes uses CRI-compatible runtimes such as containerd or CRI-O. Images built with Docker are generally compatible because modern container images follow OCI formats.

## Q126. How does a Kubernetes node pull a private image?

The kubelet asks the container runtime to pull the image. Credentials can be provided through an `imagePullSecret`, credential provider, or an environment-specific identity mechanism.

Example:

```bash
kubectl create secret docker-registry registry-auth \
  --docker-server=registry.example.com \
  --docker-username='<username>' \
  --docker-password='<token>' \
  -n production
```

Reference it in the Pod specification:

```yaml
spec:
  imagePullSecrets:
    - name: registry-auth
```

Avoid placing real credentials directly in shell history. Use an approved secure method to create and rotate registry credentials.

## Q127. What causes ImagePullBackOff?

Common causes include:

- Incorrect image name or tag.
- Image does not exist.
- Registry authentication failure.
- Network or DNS failure from the node.
- TLS trust failure for a private registry.
- Registry rate limiting or outage.
- Runtime configuration problem.

Investigate:

```bash
kubectl describe pod <pod-name> -n <namespace>
crictl images
journalctl -u containerd -n 200 --no-pager
```

Test registry DNS, connectivity, certificate trust, and credentials from the node/runtime context, not only from an administrator's laptop.

## Q128. What is the difference between `ImagePullPolicy: Always` and `IfNotPresent`?

- `Always`: The runtime resolves the image reference through the registry when starting the container; cached layers may still be reused.
- `IfNotPresent`: The runtime uses a locally available image if present and otherwise pulls it.
- `Never`: The runtime must already have the image locally.

Use immutable image tags or digests for reliable production deployments. Mutable tags can make rollbacks and reproducibility difficult.

## Q129. What is an image digest?

An image digest is a content-addressed identifier for an image manifest. Pinning by digest ensures that a deployment references a specific image content rather than a mutable tag.

---

# 18. CI/CD, GitOps, and Kubernetes Deployment Strategies

## Q130. How does CI/CD deploy applications to Kubernetes?

A typical pipeline:

1. Checks out source code.
2. Runs tests and quality/security checks.
3. Builds a container image.
4. Tags and pushes the image to a registry.
5. Updates Kubernetes manifests or Helm values.
6. Authenticates to the target cluster using a scoped identity.
7. Applies the change or updates the GitOps repository.
8. Waits for rollout and performs post-deployment validation.

Production deployment credentials should be isolated, least-privileged, and restricted to approved branches/environments.

## Q131. What is GitOps?

GitOps is an operating model in which Git stores the desired state of applications and infrastructure. A reconciliation controller continuously compares the cluster with the repository state and applies approved changes.

Common tools include Argo CD and Flux. GitOps improves auditability and repeatability but requires clear ownership, secret management, drift handling, and emergency-change procedures.

## Q132. What is the difference between push-based and pull-based deployment?

- **Push-based:** CI/CD connects to the cluster and applies changes.
- **Pull-based:** An in-cluster GitOps controller retrieves desired state from Git and reconciles the cluster.

Pull-based GitOps can reduce the need to expose cluster credentials to external CI runners. Both models require secure identity, review, and audit controls.

## Q133. What is a rolling deployment in Kubernetes?

A Deployment gradually replaces old Pods with new Pods. Configure `maxSurge`, `maxUnavailable`, readiness probes, resource capacity, and termination behavior to control rollout safety.

## Q134. What is a blue-green deployment?

Blue-green deployment maintains two application versions/environments. The new version is deployed and validated separately, then traffic is switched to it. It can support fast traffic rollback but may require extra capacity and careful database compatibility planning.

## Q135. What is a canary deployment?

A canary deployment sends a limited portion of traffic to a new version, observes health and business metrics, and gradually increases exposure if results are acceptable. It commonly requires an ingress controller, service mesh, or progressive delivery controller capable of traffic splitting.

## Q136. What is the difference between rollout rollback and GitOps reconciliation?

A manual `kubectl rollout undo` changes the live Deployment template. If Git remains the source of truth and still declares the newer version, a GitOps controller may reconcile the cluster back to the Git-declared state. In GitOps workflows, revert the source change or use the controller's supported rollback mechanism so desired state remains consistent.

---

# 19. Monitoring, Logging, and Observability

## Q137. What should be monitored in a Kubernetes cluster?

At minimum, monitor:

- API server availability and latency.
- etcd health, latency, disk usage, and quorum.
- Node readiness, CPU, memory, disk, inode, and network usage.
- Pod restarts, readiness, OOM kills, and pending duration.
- Deployment availability and rollout failures.
- PVC capacity and storage latency.
- DNS and CNI health.
- Ingress/controller errors and request latency.
- Application metrics, logs, and traces.
- Certificate expiration and backup success.

## Q138. What is the difference between metrics, logs, and traces?

- **Metrics:** Numeric time-series data used for trends, alerting, and capacity analysis.
- **Logs:** Timestamped event records that explain what happened.
- **Traces:** Follow a request across multiple services and show latency and dependency relationships.

They complement each other and should be correlated using consistent labels, timestamps, and trace identifiers where possible.

## Q139. What is Prometheus?

Prometheus is a monitoring and alerting toolkit that collects time-series metrics, commonly by scraping HTTP endpoints. Kubernetes monitoring commonly uses Prometheus with exporters and service discovery.

## Q140. What is Grafana?

Grafana visualizes metrics and other observability data through dashboards and supports alerting integrations. It is commonly used with Prometheus in Kubernetes environments.

## Q141. What is Alertmanager?

Alertmanager handles alert grouping, deduplication, routing, silencing, and notification delivery for Prometheus alerts.

## Q142. What is kube-state-metrics?

kube-state-metrics exposes metrics about Kubernetes object state, such as Deployments, Pods, Nodes, and PVCs. It complements node-level and application-level metrics; it is not a replacement for them.

## Q143. What is Metrics Server?

Metrics Server collects resource usage metrics from kubelets and exposes them through the Kubernetes Metrics API. It supports commands such as `kubectl top` and can provide metrics for the resource metrics pipeline used by autoscaling. It is not a full historical monitoring system.

## Q144. How do you monitor Pod resource usage?

```bash
kubectl top nodes
kubectl top pods -A
kubectl top pod <pod-name> -n <namespace> --containers
```

These commands require a functioning Metrics API provider. For historical analysis, use a monitoring system such as Prometheus.

## Q145. How do you collect Kubernetes logs?

Container logs can be read with:

```bash
kubectl logs <pod-name> -n <namespace>
kubectl logs <pod-name> -n <namespace> -c <container-name>
kubectl logs <pod-name> -n <namespace> --previous
kubectl logs -f deployment/<deployment-name> -n <namespace>
```

For centralized logging, a node-level agent commonly collects container logs and forwards them to a backend such as Elasticsearch/OpenSearch or another log platform. Ensure log rotation, retention, access control, and sensitive-data handling are designed.

## Q146. What is the difference between `kubectl logs` and node/container-runtime logs?

`kubectl logs` retrieves container logs through the Kubernetes API and kubelet. Node-level runtime and system logs are needed when the kubelet, runtime, CNI, or node itself is failing and the API path cannot provide enough information.

On Linux:

```bash
journalctl -u kubelet -n 200 --no-pager
journalctl -u containerd -n 200 --no-pager
journalctl -k -n 200 --no-pager
```

---

# 20. Backup, Restore, Upgrade, and Disaster Recovery

## Q147. What must be backed up in a self-managed Kubernetes cluster?

A complete recovery strategy may include:

- etcd snapshots and encryption configuration/keys.
- Kubernetes manifests and GitOps repositories.
- Persistent application data and storage snapshots.
- Cluster certificates and required PKI material, protected securely.
- CNI, CSI, ingress, and other platform configuration.
- External dependencies and secret-manager configuration.
- DNS, load balancer, firewall, and infrastructure definitions.

An etcd snapshot does not back up all external persistent volume data. Treat application data backup as a separate requirement.

## Q148. How do you create an etcd snapshot?

A typical etcd v3 command (endpoint and certificate paths vary):

```bash
ETCDCTL_API=3 etcdctl snapshot save /secure-backup/etcd-snapshot.db \
  --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/server.crt \
  --key=/etc/kubernetes/pki/etcd/server.key
```

Verify the snapshot using the supported etcd tooling for the installed version, copy it off the control-plane host, encrypt it, and test restore in an isolated environment.

## Q149. What is the difference between backup and disaster recovery?

Backup creates recoverable copies of data and configuration. Disaster recovery is the complete plan to restore service after a major failure, including infrastructure provisioning, data restoration, DNS/network changes, application validation, and communication.

Define and test Recovery Time Objective (RTO) and Recovery Point Objective (RPO).

## Q150. How do you plan a Kubernetes upgrade?

- Review Kubernetes release notes and version-skew policy.
- Check deprecated and removed APIs.
- Validate CNI, CSI, ingress, admission webhooks, and add-on compatibility.
- Test in a non-production cluster.
- Back up etcd and application data.
- Confirm capacity for draining nodes.
- Upgrade control plane and workers in the supported order.
- Validate workloads and platform services.
- Monitor error rates and latency after the upgrade.

## Q151. Why is restoring etcd not the same as restoring the whole cluster?

etcd stores Kubernetes API state, but it does not necessarily contain external storage data, registry images, external databases, DNS/load-balancer configuration, or all host-level dependencies. Full recovery requires restoring the platform infrastructure and application data as well as Kubernetes state.

---

# 21. Troubleshooting and Production Operations

## Q152. What is your general Kubernetes troubleshooting methodology?

Use a layered approach:

1. Confirm the impact and scope: one Pod, one namespace, one node, or the whole cluster?
2. Check resource status and events.
3. Inspect the owning controller and desired replica count.
4. Inspect Pod conditions and container states.
5. Review current and previous logs.
6. Check scheduling, node capacity, and node conditions.
7. Check image registry, configuration, Secrets, and volumes.
8. Check Service selectors, EndpointSlices, DNS, CNI, NetworkPolicies, and ingress.
9. Check external dependencies and application-level health.
10. Apply the smallest safe corrective action and verify recovery.
11. Record the root cause and preventive actions.

Useful first commands:

```bash
kubectl get pods -A -o wide
kubectl get nodes -o wide
kubectl get events -A --sort-by=.metadata.creationTimestamp
kubectl get deployments,statefulsets,daemonsets -A
kubectl get svc,endpointslices,ingress -A
```

## Q153. How do you troubleshoot CrashLoopBackOff?

CrashLoopBackOff means a container repeatedly exits and Kubernetes is delaying subsequent restart attempts. It is a symptom, not the root cause.

```bash
kubectl describe pod <pod-name> -n <namespace>
kubectl logs <pod-name> -n <namespace> --all-containers
kubectl logs <pod-name> -n <namespace> -c <container-name> --previous
kubectl get pod <pod-name> -n <namespace> -o yaml
```

Check:

- Application exit code and logs.
- Incorrect command or arguments.
- Missing configuration or Secret.
- Permission and filesystem issues.
- Failed startup/liveness probe.
- OOMKilled status.
- Dependency or network failure.
- Incompatible image or runtime behavior.

Do not simply delete the Pod repeatedly; its controller will recreate it without fixing the cause.

## Q154. How do you troubleshoot ImagePullBackOff?

Inspect the Pod event message first:

```bash
kubectl describe pod <pod-name> -n <namespace>
```

Verify image registry, repository, tag/digest, `imagePullSecrets`, ServiceAccount configuration, DNS, network access, TLS trust, registry rate limits, and container runtime logs on the affected node.

## Q155. How do you troubleshoot a Pod stuck in ContainerCreating?

Possible causes include volume mount/attach failure, CNI setup failure, sandbox creation failure, runtime problems, or image preparation.

```bash
kubectl describe pod <pod-name> -n <namespace>
kubectl get events -n <namespace> --sort-by=.metadata.creationTimestamp
journalctl -u kubelet -n 200 --no-pager
journalctl -u containerd -n 200 --no-pager
```

Follow the specific event reason. Check CSI and CNI components when the event points to networking or storage.

## Q156. How do you troubleshoot a Node in NotReady state?

```bash
kubectl describe node <node-name>
kubectl get pods -A -o wide | grep <node-name>
systemctl status kubelet
journalctl -u kubelet -n 300 --no-pager
systemctl status containerd
journalctl -u containerd -n 200 --no-pager
free -h
df -h
ip -br address
ip route
```

Investigate kubelet connectivity to the API server, runtime health, disk/memory pressure, certificates, time synchronization, CNI health, and host networking. Do not reboot a node before assessing workload impact and storage attachment behavior.

## Q157. How do you troubleshoot a Service returning 503 or no endpoints?

```bash
kubectl get svc <service-name> -n <namespace> -o yaml
kubectl get pods -n <namespace> --show-labels
kubectl get endpointslices -n <namespace> -l kubernetes.io/service-name=<service-name>
kubectl describe pod <pod-name> -n <namespace>
```

Check Service selector, Pod labels, readiness, target port, application listening address, NetworkPolicy, ingress-controller routing, and backend health.

## Q158. How do you troubleshoot a Pod stuck in Pending?

```bash
kubectl describe pod <pod-name> -n <namespace>
kubectl get events -n <namespace> --sort-by=.metadata.creationTimestamp
kubectl describe nodes
kubectl get pvc -n <namespace>
```

Check scheduler messages, CPU/memory requests, taints/tolerations, node affinity, topology constraints, PDB implications for capacity, and PVC binding.

## Q159. How do you troubleshoot a PVC stuck in Pending?

```bash
kubectl describe pvc <pvc-name> -n <namespace>
kubectl get storageclass
kubectl get pv
kubectl get pods -A | grep -i csi
kubectl get events -n <namespace> --sort-by=.metadata.creationTimestamp
```

Check StorageClass name, provisioner, CSI controller, storage backend, capacity, access mode, topology, and delayed binding requirements.

## Q160. How do you troubleshoot high CPU or memory usage?

```bash
kubectl top nodes
kubectl top pods -A --sort-by=cpu
kubectl top pods -A --sort-by=memory
kubectl describe pod <pod-name> -n <namespace>
```

Compare current usage with requests/limits and historical monitoring. Identify hot processes and application behavior. Check CPU throttling, memory leaks, OOM events, node pressure, and noisy neighbors. Scale only after determining whether the bottleneck is application, configuration, or cluster capacity.

## Q161. How do you troubleshoot kubelet not starting?

```bash
systemctl status kubelet
journalctl -u kubelet -n 300 --no-pager
kubelet --version
crictl info
ls -l /var/lib/kubelet/config.yaml
ls -l /etc/kubernetes/kubelet.conf
```

Check configuration syntax, API endpoint connectivity, certificates, CRI socket, cgroup driver compatibility, swap settings as required by the release, and package/version mismatch. Avoid deleting `/var/lib/kubelet` as a generic fix.

## Q162. How do you troubleshoot CoreDNS failures?

```bash
kubectl get pods -n kube-system -l k8s-app=kube-dns -o wide
kubectl describe deployment coredns -n kube-system
kubectl logs deployment/coredns -n kube-system
kubectl get svc kube-dns -n kube-system
kubectl get endpointslices -n kube-system -l kubernetes.io/service-name=kube-dns
```

Check CoreDNS Pod health, upstream DNS reachability, Corefile, NetworkPolicies, CNI, node resolver settings, and resource limits.

## Q163. How do you troubleshoot an Ingress returning 404 or 502?

Check:

```bash
kubectl get ingress -A
kubectl describe ingress <ingress-name> -n <namespace>
kubectl get pods,svc,endpointslices -n <namespace>
kubectl get pods -A | grep -i ingress
```

For 404, inspect host/path rules, IngressClass, and controller routing. For 502, inspect backend endpoints, application port, readiness, protocol/TLS settings, and controller logs. Also verify external DNS and load balancer reachability.

## Q164. How do you troubleshoot certificate expiration or TLS errors?

Check the certificate served by the endpoint and the Kubernetes Secret referenced by the Ingress/controller. Verify SANs, issuer chain, expiration, key/certificate match, secret namespace/name, and controller reload behavior.

```bash
openssl s_client -connect app.example.com:443 -servername app.example.com </dev/null
kubectl get secret <tls-secret> -n <namespace>
kubectl describe ingress <ingress-name> -n <namespace>
```

Do not disable TLS verification as a permanent workaround.

## Q165. What should you do when the API server is unavailable?

Determine whether the problem is client-side, network/load balancer, API server process, etcd, or certificates. Check control-plane host health and API endpoint connectivity. On kubeadm clusters inspect static Pod status through the runtime if the API is unavailable:

```bash
crictl ps -a
crictl logs <container-id>
journalctl -u kubelet -n 300 --no-pager
ss -lntp | grep 6443
```

Check etcd health and control-plane logs. Avoid restarting all control-plane components simultaneously; preserve etcd quorum and make one controlled change at a time.

---

# 22. High Availability, Scaling, and Capacity Planning

## Q166. What does high availability mean in Kubernetes?

High availability aims to keep the cluster control plane and application services available despite component or node failures. It requires redundancy, health monitoring, failure-domain awareness, sufficient spare capacity, and tested recovery procedures.

## Q167. How do you design a highly available control plane?

A common self-managed design includes:

- Multiple control-plane nodes across independent failure domains where possible.
- A stable API endpoint through a load balancer or highly available virtual IP.
- An etcd topology that maintains quorum and tolerates the intended failure count.
- Redundant network paths and reliable time synchronization.
- Protected certificates and tested etcd backups.
- Monitoring and documented recovery procedures.

Three etcd members can tolerate one member failure while retaining quorum, assuming the members are independent and healthy. Do not place all control-plane nodes in one failure domain and call the architecture highly available.

## Q168. What is etcd quorum?

For an etcd cluster of N voting members, quorum is `floor(N/2) + 1`. A majority must be available to commit changes. Losing quorum can make the Kubernetes API unable to persist state changes.

Avoid adding an odd/even number of members without understanding the failure tolerance and latency implications. More members increase coordination overhead.

## Q169. How do you make an application highly available?

- Run multiple replicas.
- Spread replicas across nodes and zones.
- Configure readiness and liveness probes correctly.
- Set resource requests and suitable limits.
- Use PodDisruptionBudgets for voluntary disruptions.
- Use redundant ingress/load balancing.
- Ensure storage and database layers are highly available.
- Validate graceful shutdown and startup behavior.
- Monitor service-level indicators and test failure scenarios.

Three replicas on one node are not resilient to that node's failure.

## Q170. What is Horizontal Pod Autoscaler (HPA)?

HPA adjusts the replica count of a scalable workload based on observed metrics such as CPU, memory, or custom/external metrics.

Example:

```bash
kubectl autoscale deployment web --cpu-percent=70 --min=2 --max=10
kubectl get hpa -A
kubectl describe hpa web
```

HPA requires an appropriate metrics source. CPU utilization is calculated relative to resource requests, so missing or unrealistic requests can produce unexpected behavior.

## Q171. What is Vertical Pod Autoscaler (VPA)?

VPA recommends or adjusts CPU and memory requests/limits for containers, depending on its mode and configuration. It complements HPA but must be designed carefully; changing resource requests can cause Pod restarts or rescheduling.

## Q172. What is Cluster Autoscaler?

Cluster Autoscaler adjusts the number of worker nodes in supported environments based on unschedulable Pods and underutilized nodes. It needs integration with the underlying infrastructure provider or node provisioning mechanism.

HPA scales Pods; Cluster Autoscaler scales nodes. They solve different capacity layers.

## Q173. What is capacity planning?

Capacity planning estimates required CPU, memory, storage, network, and failure headroom based on workload demand and growth. Include resource requests, peak usage, replicas, system overhead, DaemonSets, maintenance drains, and failure scenarios.

A cluster that is fully utilized during normal operation may have no capacity to recover from a node failure.

---

# 23. Advanced and Senior-Level Interview Questions

## Q174. How would you investigate intermittent application latency in Kubernetes?

Start by defining the affected service, time window, request path, and latency percentile. Correlate application metrics/traces with Pod CPU throttling, memory pressure, node I/O, network retransmits, DNS latency, ingress/controller metrics, and downstream dependency latency.

Compare affected and healthy replicas/nodes. Check recent deployments and configuration changes. Do not assume Kubernetes itself is the cause merely because the application runs in a cluster.

## Q175. How do you design multi-tenant Kubernetes clusters?

Use namespace boundaries with RBAC, ResourceQuotas, LimitRanges, NetworkPolicies, Pod Security Admission, admission policies, and controlled node placement. For stronger isolation, consider dedicated node pools or separate clusters based on threat model, regulatory requirements, and operational cost.

Namespaces alone do not provide hard multi-tenant isolation.

## Q176. How do you handle secrets in a large enterprise Kubernetes environment?

Use an approved central secret manager or external secrets integration where appropriate, short-lived credentials when supported, strict RBAC, encryption at rest, audit logging, rotation, and controlled delivery to workloads. Prevent secrets from entering Git, container images, logs, or unencrypted backups.

## Q177. How do you plan zero-downtime deployments?

Use multiple replicas, readiness probes, sufficient rollout capacity, graceful termination, backward-compatible application and database changes, connection draining, and post-deployment health checks. Test failure and rollback behavior. “Zero downtime” is a service-level objective that must be validated end to end, not guaranteed by setting a Deployment strategy alone.

## Q178. How do you manage database workloads on Kubernetes?

First decide whether Kubernetes is the right operational platform for the database. If running it in-cluster, use an operator or supported architecture, StatefulSets where appropriate, persistent storage with tested performance and failure semantics, backups, replication, anti-affinity/topology spread, monitoring, and tested restore procedures. A StatefulSet alone does not provide database clustering or safe failover.

## Q179. How do you investigate etcd performance problems?

Inspect member health, leader changes, request latency, disk fsync latency, database size/fragmentation, network latency, and control-plane load. Verify storage performance and avoid placing etcd on slow or contended disks. Follow the etcd and Kubernetes operational guidance for the installed versions.

## Q180. How do you investigate API server latency?

Review API server request latency and error metrics, audit logs, admission webhook latency, etcd latency, client request volume, and control-plane resource usage. Determine whether a slow admission webhook or etcd operation is delaying requests. Avoid disabling admission controls without a risk assessment.

## Q181. How do you safely change a CNI plugin or cluster network configuration?

Treat it as a high-risk platform change. Review the vendor-supported migration procedure, compatibility, address ranges, MTU, routing, NetworkPolicy behavior, and rollback path. Test in a representative non-production cluster, preserve out-of-band node access, and migrate in a controlled sequence. A CNI change can disrupt all Pod networking.

## Q182. What is a service mesh and when would you use one?

A service mesh provides infrastructure-level capabilities such as service-to-service traffic management, mutual TLS, retries, traffic policy, and telemetry. It adds operational complexity and resource overhead. Adopt it when the required capabilities justify that complexity, not simply because the cluster is Kubernetes.

## Q183. How do you prevent configuration drift?

Store desired state in version control, use reviewed changes and a reconciliation tool such as GitOps, restrict manual production changes, audit API activity, and define an emergency-change process that is reconciled back into source control.

## Q184. How do you plan a cluster version upgrade with minimal risk?

Inventory all add-ons and APIs, test the target version, validate backup/restore, confirm version-skew policy, upgrade one supported step at a time, drain workers in batches, preserve spare capacity, and verify workloads after each stage. Keep a rollback or recovery plan appropriate to the upgrade mechanism; Kubernetes control-plane downgrades are not generally a routine rollback strategy.

## Q185. What is the difference between availability and durability?

Availability is the ability to serve requests when needed. Durability is the ability to preserve data over time and failures. A replicated application may be highly available while its persistent data is not durable; a durable backup may exist while the service remains unavailable during restoration.

---

# 24. Real-World Production Scenarios

The scenarios below use a consistent operational approach: understand impact, gather evidence, identify the failing layer, apply a controlled fix, and verify service recovery. Commands use example names; replace them with the actual cluster, namespace, and workload values.

## Scenario 1: A Pod Is Stuck in CrashLoopBackOff After a Deployment

### Situation

A new application release is deployed. The Deployment exists, but new Pods repeatedly restart and the application is unavailable.

### Investigation

```bash
kubectl get pods -n production -o wide
kubectl describe pod <pod-name> -n production
kubectl logs <pod-name> -n production --all-containers
kubectl logs <pod-name> -n production -c <container-name> --previous
kubectl get events -n production --sort-by=.metadata.creationTimestamp
```

Check the exit code, previous container logs, startup/liveness probes, OOMKilled status, command/arguments, mounted configuration, Secrets, permissions, and external dependencies.

### Possible root causes

- Invalid application configuration.
- Missing environment variable or Secret.
- Application cannot connect to its database.
- Incorrect container command or entrypoint.
- Liveness probe starts too early or checks the wrong endpoint.
- Memory limit is too low.
- Application exits because of a migration or startup error.

### Solution

Correct the specific configuration or application issue. If the release itself is defective and service impact is ongoing, use a controlled rollback:

```bash
kubectl rollout history deployment/my-app -n production
kubectl rollout undo deployment/my-app -n production
kubectl rollout status deployment/my-app -n production
```

Then validate application logs, readiness, Service endpoints, and user-facing health. Record the root cause and add a pre-production test or probe/configuration validation to prevent recurrence.

---

## Scenario 2: Pods Are Stuck in ImagePullBackOff

### Situation

A deployment references a private image in an internal registry. Pods cannot start.

### Investigation

```bash
kubectl describe pod <pod-name> -n production
kubectl get secret -n production
kubectl get serviceaccount default -n production -o yaml
```

On the affected node:

```bash
getent hosts registry.example.com
curl -vk https://registry.example.com/v2/
crictl images
journalctl -u containerd -n 200 --no-pager
```

### Possible root causes

- Incorrect image path, tag, or digest.
- Missing or invalid imagePullSecret.
- Secret is in a different Namespace.
- ServiceAccount does not reference the required pull secret.
- Registry DNS, firewall, routing, or TLS trust problem.
- Registry credentials expired or lack pull permission.

### Solution

Correct the image reference and create/update the registry credential through the approved secure process. Attach the pull secret to the workload or intended ServiceAccount. If TLS trust is the problem, install the trusted CA in the container runtime's trust configuration on every relevant node. Do not use insecure registry mode as a permanent workaround.

Verify by recreating or rolling out the Pods and confirming successful image pull and readiness.

---

## Scenario 3: A Kubernetes Node Becomes NotReady

### Situation

One worker node changes to `NotReady`, and several application Pods on that node become unavailable.

### Investigation

```bash
kubectl get nodes -o wide
kubectl describe node <node-name>
kubectl get pods -A -o wide | grep <node-name>
```

On the node:

```bash
systemctl status kubelet
journalctl -u kubelet -n 300 --no-pager
systemctl status containerd
journalctl -u containerd -n 200 --no-pager
free -h
df -h
ip -br address
ip route
```

### Possible root causes

- Kubelet stopped or cannot reach the API server.
- Container runtime failure.
- Disk pressure or inode exhaustion.
- Memory pressure.
- CNI failure.
- Expired or invalid certificates.
- Host network, DNS, or time synchronization issue.
- Hardware or hypervisor problem.

### Solution

Identify whether the issue is host-wide, kubelet-specific, runtime-specific, or network-related. If the node is unsafe for workloads, cordon it. Drain only after evaluating PDBs, local storage, and workload impact. Repair the underlying host or platform issue, confirm the node is healthy, and uncordon it.

```bash
kubectl cordon <node-name>
# Perform controlled remediation and maintenance.
kubectl get node <node-name>
kubectl uncordon <node-name>
```

Do not immediately reboot or delete the node object without checking storage and workload consequences.

---

## Scenario 4: Application Is Running but Users Receive 503 Errors

### Situation

Pods show `Running`, but users receive HTTP 503 through the application endpoint.

### Investigation

```bash
kubectl get ingress,svc,endpointslices -n production
kubectl get pods -n production --show-labels
kubectl describe ingress <ingress-name> -n production
kubectl describe svc <service-name> -n production
kubectl get events -n production --sort-by=.metadata.creationTimestamp
```

Check ingress-controller logs and application logs. Test the Service from an in-cluster diagnostic Pod.

### Possible root causes

- Service selector does not match Pod labels.
- No ready endpoints because readiness probes fail.
- Incorrect `targetPort`.
- Application listens only on localhost.
- Ingress backend Service/port is wrong.
- NetworkPolicy blocks traffic.
- Application is overloaded or its dependency is unavailable.

### Solution

Fix the selector, port, readiness endpoint, application bind address, or policy according to evidence. Confirm EndpointSlices contain the expected ready addresses. Validate traffic both from inside the cluster and through the external ingress endpoint.

---

## Scenario 5: PVC Remains Pending and the Application Cannot Start

### Situation

A StatefulSet Pod remains Pending because its PVC is not bound.

### Investigation

```bash
kubectl get pvc -n database
kubectl describe pvc <pvc-name> -n database
kubectl get pv
kubectl get storageclass
kubectl get pods -A | grep -i csi
kubectl get events -n database --sort-by=.metadata.creationTimestamp
```

### Possible root causes

- Incorrect or missing StorageClass.
- CSI provisioner is unavailable.
- Storage backend has no capacity.
- Unsupported access mode.
- Topology or zone mismatch.
- Backend credentials or network connectivity failure.

### Solution

Fix the StorageClass or CSI/backend issue. Verify the provisioner and storage system health. Do not delete the PVC or PV as a first action; determine the reclaim policy and data-retention impact. Once the claim binds and the volume mounts, validate filesystem ownership, application startup, and data integrity.

---

## Scenario 6: CoreDNS Is Running but Service Names Do Not Resolve

### Situation

Pods can communicate by Pod IP, but requests to Kubernetes Service DNS names fail.

### Investigation

```bash
kubectl get pods -n kube-system -l k8s-app=kube-dns -o wide
kubectl logs deployment/coredns -n kube-system
kubectl get svc kube-dns -n kube-system
kubectl get endpointslices -n kube-system -l kubernetes.io/service-name=kube-dns
```

From a diagnostic Pod:

```bash
cat /etc/resolv.conf
nslookup kubernetes.default
nslookup my-service.production.svc.cluster.local
```

### Possible root causes

- CoreDNS configuration or process failure.
- CoreDNS Service has no ready endpoints.
- CNI or NetworkPolicy blocks DNS traffic.
- Incorrect Pod DNS policy or resolver configuration.
- Upstream DNS forwarding issue.
- Node-level network problem.

### Solution

Fix the specific CoreDNS, Service endpoint, network, or upstream resolver issue. Verify both cluster-local names and external DNS names. Do not restart all CoreDNS Pods before checking whether the underlying issue is shared network connectivity or configuration.

---

## Scenario 7: Deployment Is Stuck During a Rolling Update

### Situation

A Deployment update begins but never completes. Old Pods remain while new Pods are not becoming available.

### Investigation

```bash
kubectl rollout status deployment/my-app -n production
kubectl describe deployment my-app -n production
kubectl get rs -n production -l app=my-app
kubectl get pods -n production -l app=my-app -o wide
kubectl get events -n production --sort-by=.metadata.creationTimestamp
```

### Possible root causes

- New Pods fail readiness checks.
- Insufficient CPU/memory capacity for `maxSurge`.
- Image pull failure.
- PVC or Secret mount failure.
- Pod scheduling constraints.
- Application startup failure.
- `maxUnavailable`/`maxSurge` configuration is unsuitable.

### Solution

Identify why the new ReplicaSet cannot become available. Correct the underlying issue or roll back if the new version is defective. Ensure rollout capacity, readiness probes, and update strategy are appropriate. Verify that the previous version remains healthy during the recovery.

---

## Scenario 8: A Pod Is OOMKilled Repeatedly

### Situation

A container restarts and its last termination reason is `OOMKilled`.

### Investigation

```bash
kubectl describe pod <pod-name> -n production
kubectl top pod <pod-name> -n production --containers
kubectl top nodes
kubectl get pod <pod-name> -n production -o yaml
```

Review historical memory graphs, container limits, application heap settings, and node pressure.

### Possible root causes

- Memory leak.
- Memory limit too low for normal workload.
- Sudden traffic increase.
- Runtime heap configured larger than container memory.
- Unbounded cache or batch operation.
- Node-level memory pressure.

### Solution

Determine whether usage is expected or abnormal. Fix a leak or unbounded workload where possible. Set realistic requests and limits based on measured behavior. Align JVM or other runtime memory settings with the container limit. Validate under representative load rather than only increasing memory blindly.

---

## Scenario 9: `kubectl drain` Is Blocked by a PodDisruptionBudget

### Situation

A worker node must be patched, but `kubectl drain` cannot evict one or more Pods because a PDB would be violated.

### Investigation

```bash
kubectl get pdb -A
kubectl describe pdb <pdb-name> -n <namespace>
kubectl get pods -n <namespace> -o wide
kubectl get deployment,statefulset -n <namespace>
```

### Possible root causes

- Too few healthy replicas.
- PDB `minAvailable` or `maxUnavailable` is too restrictive.
- Some replicas are already unhealthy.
- Replacement Pods cannot schedule due to insufficient capacity or constraints.

### Solution

Restore the required healthy replicas and ensure the cluster has capacity to reschedule them. If a temporary PDB change is necessary, obtain the appropriate approval, understand the availability risk, make the smallest change, perform maintenance, and restore the intended policy. Do not bypass PDB protection by default.

---

## Scenario 10: Kubernetes API Server Is Unavailable

### Situation

Administrators cannot run kubectl commands because the API endpoint is unreachable or returns errors.

### Investigation

From an administrator host:

```bash
getent hosts <api-endpoint>
curl -vk https://<api-endpoint>:6443/readyz
```

On control-plane nodes:

```bash
ss -lntp | grep 6443
crictl ps -a
crictl logs <api-server-container-id>
journalctl -u kubelet -n 300 --no-pager
```

Check etcd:

```bash
ETCDCTL_API=3 etcdctl endpoint health
ETCDCTL_API=3 etcdctl endpoint status --write-out=table
```

### Possible root causes

- Load balancer or VIP failure.
- API server static Pod failure.
- etcd quorum loss or storage latency.
- Expired certificates.
- Control-plane node resource exhaustion.
- Firewall, DNS, or routing issue.

### Solution

Identify the failed layer and recover it without destroying quorum. If etcd is unhealthy, follow the version-specific etcd recovery procedure and preserve existing data. Do not delete etcd data directories or reset control-plane nodes as an exploratory action. After API recovery, verify node health, controllers, DNS, and application services.

---

## Scenario 11: Pods Cannot Communicate Across Worker Nodes

### Situation

Pods on the same node communicate, but cross-node Pod traffic fails.

### Investigation

```bash
kubectl get pods -A -o wide
kubectl get nodes -o wide
kubectl get pods -n kube-system -o wide
```

On affected nodes:

```bash
ip -br address
ip route
ip link
ip route get <remote-pod-ip>
```

Review CNI daemon logs and firewall/security-group rules. Verify required encapsulation or routing ports and MTU.

### Possible root causes

- CNI agent failure.
- Missing routes or tunnel connectivity.
- Firewall blocks overlay traffic.
- MTU mismatch.
- IP address pool exhaustion or overlap.
- NetworkPolicy denies traffic.

### Solution

Repair the CNI or underlying network configuration according to the selected plugin's design. Validate Pod-to-Pod traffic across nodes, Service routing, DNS, and NetworkPolicy enforcement. Avoid manually adding routes unless that is part of the supported CNI architecture.

---

## Scenario 12: Ingress Works for One Host but Returns 404 for Another

### Situation

Several applications share an ingress controller. One hostname works, while another returns 404.

### Investigation

```bash
kubectl get ingress -A
kubectl describe ingress <ingress-name> -n <namespace>
kubectl get ingressclass
kubectl get svc,endpointslices -n <namespace>
```

Check DNS resolution and the HTTP Host header. Inspect ingress-controller logs and configuration.

### Possible root causes

- Incorrect host rule.
- DNS points to the wrong load balancer.
- Incorrect IngressClass.
- Path type or path rule mismatch.
- Ingress object exists in the wrong Namespace.
- Controller does not watch the relevant class/namespace.

### Solution

Correct the host/path/class configuration and DNS record. Verify the route with the intended Host header and confirm the backend Service has ready endpoints.

---

## Scenario 13: A ConfigMap Was Updated but the Application Still Uses Old Values

### Situation

An operator changes a ConfigMap, but the application behavior does not change.

### Investigation

```bash
kubectl get configmap app-config -n production -o yaml
kubectl describe pod <pod-name> -n production
kubectl get pod <pod-name> -n production -o yaml
```

Determine whether the value is consumed as an environment variable or mounted file and whether the application supports dynamic reload.

### Possible root causes

- Environment variables are fixed when the container starts.
- Application does not reload mounted configuration.
- Wrong ConfigMap or Namespace was updated.
- Pod references a different key or file path.
- Deployment rollout did not occur.

### Solution

Trigger a controlled rollout when environment variables or startup-only configuration changes. For mounted files, verify the projected volume update and application reload behavior. Consider a checksum annotation in the Pod template so configuration changes trigger a Deployment rollout.

---

## Scenario 14: Cluster CPU Is Available but Pods Remain Pending

### Situation

Monitoring shows spare CPU across the cluster, but new Pods cannot be scheduled.

### Investigation

```bash
kubectl describe pod <pod-name> -n <namespace>
kubectl get nodes --show-labels
kubectl describe nodes
kubectl get pvc -n <namespace>
```

### Possible root causes

- Pod memory request cannot fit.
- Node selector or affinity excludes available nodes.
- Untolerated taints.
- Pod anti-affinity or topology constraints.
- PVC topology or volume binding issue.
- Nodes are cordoned or not Ready.
- Resource requests, not current usage, determine scheduling feasibility.

### Solution

Use the scheduler event message to identify the blocking constraint. Correct an invalid selector/toleration, add appropriate capacity, or adjust the workload's requests/placement policy based on measured requirements. Do not lower requests blindly; they are part of reliable capacity planning.

---

## Scenario 15: A Kubernetes Upgrade Causes an Add-on to Fail

### Situation

After a cluster upgrade, an ingress controller, CNI, CSI driver, or monitoring component becomes unhealthy.

### Investigation

```bash
kubectl get nodes
kubectl get pods -A
kubectl get events -A --sort-by=.metadata.creationTimestamp
kubectl describe pod <failed-addon-pod> -n <namespace>
kubectl logs <failed-addon-pod> -n <namespace> --previous
```

Compare the deployed add-on version with its compatibility matrix for the Kubernetes version. Review removed APIs, admission webhook errors, CRD versions, and image availability.

### Possible root causes

- Add-on version is not compatible.
- Deprecated API was removed.
- CRDs were not upgraded correctly.
- Webhook certificates or endpoints are invalid.
- CNI/CSI components use unsupported configuration.

### Solution

Follow the add-on vendor's supported upgrade sequence. Restore compatibility using a supported version/configuration and validate dependent workloads. For future upgrades, maintain an add-on compatibility matrix and test the complete platform stack before production rollout.

---

## Scenario 16: Application Deployment Succeeds but the Application Is Unavailable

### Situation

The CI/CD job reports success and `kubectl apply` completes, but users cannot access the application.

### Investigation

```bash
kubectl get deployment,pods,svc,endpointslices,ingress -n production
kubectl rollout status deployment/my-app -n production
kubectl logs deployment/my-app -n production --all-containers --tail=100
kubectl get events -n production --sort-by=.metadata.creationTimestamp
```

Test the application through the Service from inside the cluster and through the external endpoint.

### Possible root causes

- CI job only applied manifests and did not verify application health.
- Pods are not Ready.
- Service selector or port is wrong.
- Ingress/DNS/load balancer is misconfigured.
- Missing configuration or Secret.
- Database or external dependency is unavailable.
- NetworkPolicy blocks traffic.

### Solution

Add rollout status checks, readiness validation, smoke tests, and endpoint checks to the pipeline. A successful `kubectl apply` confirms API acceptance, not end-to-end application availability.

---

## Scenario 17: etcd Loses Quorum

### Situation

The control plane cannot persist changes because too few etcd voting members are available.

### Investigation

Use the supported etcd client configuration to inspect member list, endpoint health, and endpoint status. Check each etcd host's disk, network, process, and logs.

### Possible root causes

- Multiple control-plane hosts failed.
- Network partition between etcd members.
- Disk full or severe I/O latency.
- Certificate or peer communication failure.
- Incorrect member configuration.

### Solution

Preserve surviving member data and follow the exact etcd disaster-recovery procedure for the deployed topology and version. Do not remove members or restore a snapshot without understanding cluster membership and data-loss implications. After quorum is restored, verify API server readiness and cluster controllers.

---

## Scenario 18: A Production Secret Is Accidentally Exposed

### Situation

A developer commits a Kubernetes Secret manifest or prints a credential in CI logs.

### Immediate actions

1. Revoke or rotate the exposed credential immediately.
2. Identify affected systems, users, and workloads.
3. Review API audit logs, CI logs, and access records.
4. Notify the responsible security and service owners.
5. Remove the exposed value from repositories/log retention where feasible, recognizing that history or copies may remain.
6. Review RBAC, encryption at rest, secret delivery, and pipeline permissions.
7. Add secret scanning and preventive controls.

### Important

Deleting the manifest or removing the value from the latest Git commit does not make the credential safe. Rotation/revocation is the first priority.

---

# 25. Kubernetes Best Practices

## 25.1 Cluster Architecture

- Use a supported Kubernetes distribution and documented lifecycle process.
- Design control-plane and etcd availability around independent failure domains.
- Keep API server access restricted and monitored.
- Separate platform components and application workloads where appropriate.
- Maintain spare capacity for node failures and maintenance.
- Standardize cluster add-ons and version compatibility.
- Keep cluster networking and storage architecture documented.

## 25.2 Workload Design

- Use Deployments for stateless services and StatefulSets only when stable identity/storage behavior is required.
- Define CPU and memory requests based on measurements.
- Set suitable limits where appropriate.
- Configure readiness, liveness, and startup probes correctly.
- Use multiple replicas for critical services.
- Spread replicas across nodes and failure domains.
- Implement graceful shutdown and disruption budgets.
- Use immutable image tags or digests.
- Keep containers minimally privileged and use non-root users where possible.

## 25.3 Networking

- Use Services instead of hard-coded Pod IPs.
- Use NetworkPolicies with a CNI that enforces them.
- Restrict ingress and egress to required flows.
- Monitor CoreDNS, CNI, ingress, and load balancer health.
- Validate MTU and routing across the full path.
- Use TLS for external and sensitive internal communication where required.

## 25.4 Storage and Data Protection

- Use supported CSI drivers and documented StorageClasses.
- Understand access modes, topology, reclaim policy, and expansion behavior.
- Back up application data independently from etcd.
- Encrypt and protect backups.
- Test restore procedures regularly.
- Never delete PV/PVC resources without understanding data-retention consequences.

## 25.5 Security

- Apply least-privilege RBAC.
- Use dedicated ServiceAccounts for workloads.
- Avoid cluster-admin credentials in applications and CI/CD.
- Enable encryption at rest for Secrets.
- Use Pod Security Admission or an equivalent policy system.
- Restrict privileged containers, host namespaces, hostPath mounts, and Linux capabilities.
- Rotate credentials and certificates.
- Enable audit logging and monitor sensitive operations.
- Scan images and pin trusted image versions.

## 25.6 Operations and Reliability

- Monitor control plane, nodes, workloads, storage, and application SLIs.
- Centralize logs and preserve relevant audit records.
- Maintain etcd and application data backups.
- Test upgrades and restores in non-production environments.
- Use GitOps or version-controlled manifests for desired state.
- Document incident response and recovery procedures.
- Avoid ad-hoc changes that are not reflected in the source of truth.
- Validate application health after every deployment.

---

# 26. Troubleshooting Commands and Operational Runbooks

## 26.1 Cluster Overview

```bash
kubectl cluster-info
kubectl get nodes -o wide
kubectl get namespaces
kubectl get pods -A -o wide
kubectl get deployments -A
kubectl get statefulsets -A
kubectl get daemonsets -A
kubectl get jobs,cronjobs -A
```

## 26.2 Events and Resource Details

```bash
kubectl get events -A --sort-by=.metadata.creationTimestamp
kubectl describe node <node-name>
kubectl describe pod <pod-name> -n <namespace>
kubectl describe deployment <deployment-name> -n <namespace>
kubectl get <resource> <name> -n <namespace> -o yaml
```

## 26.3 Pod Logs and Debugging

```bash
kubectl logs <pod-name> -n <namespace>
kubectl logs <pod-name> -n <namespace> -c <container-name>
kubectl logs <pod-name> -n <namespace> --previous
kubectl logs -f deployment/<deployment-name> -n <namespace>
kubectl exec -it <pod-name> -n <namespace> -- /bin/sh
kubectl debug pod/<pod-name> -n <namespace> -it --image=<approved-debug-image>
```

## 26.4 Deployments and Rollouts

```bash
kubectl rollout status deployment/<name> -n <namespace>
kubectl rollout history deployment/<name> -n <namespace>
kubectl rollout undo deployment/<name> -n <namespace>
kubectl rollout restart deployment/<name> -n <namespace>
kubectl scale deployment/<name> --replicas=3 -n <namespace>
kubectl get rs -n <namespace>
```

## 26.5 Services, DNS, and Ingress

```bash
kubectl get svc -A
kubectl get endpointslices -A
kubectl get ingress -A
kubectl get ingressclass
kubectl get pods -n kube-system -o wide
kubectl logs deployment/coredns -n kube-system
```

## 26.6 Storage

```bash
kubectl get pv
kubectl get pvc -A
kubectl get storageclass
kubectl get csidrivers
kubectl get volumeattachments
kubectl describe pvc <pvc-name> -n <namespace>
```

## 26.7 Resource Usage

```bash
kubectl top nodes
kubectl top pods -A
kubectl top pod <pod-name> -n <namespace> --containers
kubectl describe node <node-name>
```

## 26.8 RBAC and Security

```bash
kubectl get roles,rolebindings -A
kubectl get clusterroles,clusterrolebindings
kubectl get serviceaccounts -A
kubectl auth can-i get pods -n <namespace>
kubectl auth can-i --list -n <namespace>
kubectl get networkpolicies -A
```

## 26.9 Node-Level Linux Troubleshooting

```bash
systemctl status kubelet
journalctl -u kubelet -n 200 --no-pager
journalctl -u kubelet -f
systemctl status containerd
journalctl -u containerd -n 200 --no-pager
crictl info
crictl ps -a
crictl pods
crictl images
free -h
df -h
df -i
top
ss -tulpn
ip -br address
ip route
 timedatectl
```

## 26.10 kubeadm and etcd Operations

```bash
kubeadm version
kubeadm token list
kubeadm certs check-expiration
kubeadm upgrade plan
kubeadm upgrade apply <version>

ETCDCTL_API=3 etcdctl endpoint health
ETCDCTL_API=3 etcdctl endpoint status --write-out=table
ETCDCTL_API=3 etcdctl member list --write-out=table
```

Use the correct etcd endpoints and certificate paths for the cluster. Run upgrade and certificate operations only as part of a reviewed maintenance procedure.

## 26.11 Useful Output and Filtering

```bash
kubectl get pods -A --field-selector=status.phase=Pending
kubectl get pods -A | grep -E 'CrashLoopBackOff|ImagePullBackOff|Error'
kubectl get pods -A -o custom-columns='NAMESPACE:.metadata.namespace,NAME:.metadata.name,NODE:.spec.nodeName,PHASE:.status.phase'
kubectl get nodes -o json
kubectl explain deployment.spec.strategy
kubectl api-resources
kubectl api-versions
```

---

# 27. Quick Reference

| Topic | Important Concept / Resource |
|---|---|
| Container Orchestration | Kubernetes |
| Cluster API | kube-apiserver |
| Cluster State | etcd |
| Scheduling | kube-scheduler |
| Reconciliation | kube-controller-manager |
| Node Agent | kubelet |
| Container Runtime | containerd / CRI-O |
| Runtime Interface | CRI |
| Pod Networking | CNI |
| Service Routing | kube-proxy or alternative dataplane |
| Smallest Deployable Unit | Pod |
| Stateless Workload | Deployment |
| Stable Identity / Storage | StatefulSet |
| Per-Node Agent | DaemonSet |
| Batch Workload | Job |
| Scheduled Batch Workload | CronJob |
| Stable Service Endpoint | Service |
| HTTP Routing | Ingress + Ingress Controller |
| Service Discovery | CoreDNS |
| Network Segmentation | NetworkPolicy |
| Persistent Storage Request | PVC |
| Persistent Storage Resource | PV |
| Dynamic Storage Definition | StorageClass |
| Storage Integration | CSI |
| Non-sensitive Configuration | ConfigMap |
| Sensitive Configuration | Secret |
| Access Control | RBAC |
| Workload Identity | ServiceAccount |
| Container Health | Probes |
| Resource Scheduling | Requests |
| Resource Ceiling | Limits |
| Namespace Governance | ResourceQuota / LimitRange |
| Voluntary Disruption | PodDisruptionBudget |
| Package Management | Helm |
| Declarative Overlay | Kustomize |
| Desired-State Delivery | GitOps |
| Metrics | Prometheus |
| Dashboards | Grafana |
| Log Collection | Fluent Bit / Filebeat / agents |
| Resource Metrics API | Metrics Server |
| Cluster Object Metrics | kube-state-metrics |
| Pod Scaling | HPA |
| Resource Recommendation/Adjustment | VPA |
| Node Scaling | Cluster Autoscaler |
| Cluster Bootstrap | kubeadm |
| Cluster State Backup | etcd snapshot |
| Workload Recovery | Replica controllers / rollout |
| Container Logs | `kubectl logs` |
| Node Agent Logs | `journalctl -u kubelet` |

---

# 28. Senior-Level Interview Discussion Topics

A Senior DevOps, Platform Engineer, or System Administrator should be able to explain and defend practical decisions about the following:

1. Designing a highly available control plane and etcd topology.
2. Selecting a CNI plugin and planning Pod networking.
3. Designing node pools, labels, taints, and workload placement.
4. Managing cluster upgrades and version compatibility.
5. Designing storage classes and CSI integration for production workloads.
6. Operating StatefulSets and database workloads safely.
7. Implementing RBAC and workload identity with least privilege.
8. Enforcing Pod security and NetworkPolicies.
9. Designing resource requests, limits, quotas, and capacity headroom.
10. Implementing reliable readiness, liveness, and startup probes.
11. Designing rolling, blue-green, and canary deployment strategies.
12. Integrating Kubernetes with CI/CD and private container registries.
13. Implementing GitOps and preventing configuration drift.
14. Monitoring API server, etcd, kubelet, CNI, CSI, and applications.
15. Troubleshooting CrashLoopBackOff, ImagePullBackOff, Pending, and NotReady states.
16. Diagnosing DNS, Service, Ingress, and cross-node networking problems.
17. Planning etcd backup, application data backup, and disaster recovery.
18. Managing certificates, Secrets, and encryption at rest.
19. Designing multi-tenant cluster governance.
20. Scaling workloads and nodes based on real demand.
21. Operating PDBs and safe node maintenance procedures.
22. Diagnosing resource pressure, CPU throttling, and OOM kills.
23. Managing CNI/CSI/Ingress add-on lifecycle and compatibility.
24. Responding to API server or etcd incidents without data loss.
25. Establishing production runbooks, SLOs, and incident postmortems.

## Final Interview Preparation Checklist

- [ ] Explain Kubernetes fundamentals and declarative desired-state management.
- [ ] Explain control-plane and worker-node architecture.
- [ ] Describe API server, etcd, scheduler, controllers, kubelet, and runtime.
- [ ] Explain CRI, CNI, CSI, and kube-proxy responsibilities.
- [ ] Bootstrap a cluster with the selected installation method.
- [ ] Join, drain, cordon, and uncordon worker nodes safely.
- [ ] Explain node labels, taints, tolerations, and affinity.
- [ ] Create and troubleshoot Pods, Deployments, ReplicaSets, StatefulSets, and DaemonSets.
- [ ] Explain Jobs and CronJobs.
- [ ] Configure Services, DNS, Ingress, and NetworkPolicies.
- [ ] Troubleshoot CoreDNS and cross-node Pod connectivity.
- [ ] Configure PVs, PVCs, StorageClasses, and CSI drivers.
- [ ] Explain ConfigMaps, Secrets, and encryption at rest.
- [ ] Configure requests, limits, QoS, ResourceQuotas, and LimitRanges.
- [ ] Configure startup, readiness, and liveness probes correctly.
- [ ] Use PDBs and topology spread constraints for availability.
- [ ] Implement RBAC and least-privilege ServiceAccounts.
- [ ] Secure the API server, nodes, containers, and workload network.
- [ ] Package and deploy applications with Helm or Kustomize.
- [ ] Integrate private registries and troubleshoot image pulls.
- [ ] Deploy through CI/CD and understand GitOps reconciliation.
- [ ] Implement monitoring, logging, alerting, and capacity planning.
- [ ] Create and validate etcd and application data backups.
- [ ] Plan and execute supported cluster upgrades.
- [ ] Troubleshoot CrashLoopBackOff, ImagePullBackOff, Pending, OOMKilled, and NotReady.
- [ ] Troubleshoot Services, Ingress, DNS, storage, and CNI failures.
- [ ] Design highly available control planes and production workloads.
- [ ] Solve real-world production incidents using evidence-driven runbooks.

---

## Interview Answering Framework

For operational and scenario-based questions, structure the answer in this order:

1. **Impact:** What is unavailable or degraded, and how broad is the impact?
2. **Scope:** Is the issue limited to one container, Pod, node, Namespace, cluster component, or external dependency?
3. **Evidence:** Which resource status, event, log, metric, or network test supports the diagnosis?
4. **Root cause:** Explain the technical reason rather than naming only the visible symptom.
5. **Safe remediation:** Apply the smallest controlled change and consider availability/data-loss risk.
6. **Verification:** Confirm recovery from both Kubernetes and user/application perspectives.
7. **Prevention:** Add monitoring, testing, policy, capacity, documentation, or automation to prevent recurrence.

A strong senior-level answer explains not only which command to run, but why it is being run, what output is expected, what alternative causes are possible, and how the proposed fix could affect production.
