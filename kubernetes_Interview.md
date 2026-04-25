![Kubernetes Architecture](k8simage.png)

**K8's Basic**
1) What is Kubernetes?

  Kubernetes (often abbreviated as K8s) is an open-source platform for automating deployment, scaling, and management of containerized applications.

2. What problem does Kubernetes solve?
   
  It helps manage containers at scale—handling deployment, load balancing, scaling, and self-healing.

4. What is a container?

  A lightweight, standalone package that includes everything needed to run an application (code, runtime, libraries).

**Core Components**

4. What is a Pod?

  The smallest deployable unit in Kubernetes. A Pod can contain one or more containers sharing storage and network.

6. What is a Node?

  A machine (virtual or physical) where Pods run.

8. What is a Cluster?
`
  A group of nodes managed together by Kubernetes.

9. What is the Control Plane?

  The brain of Kubernetes that manages cluster state (API server, scheduler, controller manager).

**Kubernetes Objects**

8. What is a Deployment?

  A resource used to manage and update Pods declaratively.

9. What is a Service?

  An abstraction that exposes Pods and enables communication between them.

10. What is a Namespace?

  A way to divide cluster resources between multiple users or teams.

**Scaling & Updates**

11. What is auto-scaling?

  Automatically adjusting the number of Pods based on load.

12. What is a rolling update?

  Updating an application gradually without downtime.

**Networking**

13. How do Pods communicate?

  Each Pod gets its own IP and can communicate directly within the cluster.

14. What is a ClusterIP?

  A Service type that exposes the service internally within the cluster.

**Configuration & Storage**

15. What is a ConfigMap?

  Used to store non-sensitive configuration data.

16. What is a Secret?

  Used to store sensitive data like passwords or tokens.

17. What is a Volume?

  Provides persistent storage for Pods.

**Practical Questions**

18. How do you deploy an application in Kubernetes?

  Using YAML/JSON manifests with kubectl apply.

19. What is kubectl?

  A CLI tool to interact with Kubernetes clusters.

20. How do you check running Pods?

  Using: kubectl get pods

**Troubleshooting Basics**

21. How do you debug a Pod?

  Check logs (kubectl logs) and describe (kubectl describe pod).

22. What happens if a Pod crashes?

  Kubernetes automatically restarts it (depending on restart policy).

**Conceptual Understanding**

23. What is desired state in Kubernetes?

  The state you define in configuration files; Kubernetes ensures the actual state matches it.

24. What is self-healing?

  Kubernetes replaces failed Pods automatically.
