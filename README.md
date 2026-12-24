# Kubernetes & Container Security Workshop

A hands-on workshop that introduces containers, Kubernetes architecture, and practical security controls using a simple Python Flask application and Google Colab.

The material is designed for **IT auditors, IT risk professionals, cybersecurity practitioners, and technology teams** who need to understand what containers and Kubernetes do before assessing their security.

[![Open in Google Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/priandoyo/kubernetes/blob/main/kubernetes.ipynb)

**Notebook:** [kubernetes.ipynb](kubernetes.ipynb)

---

## 1. Workshop Objectives

By completing this workshop, participants should be able to:

- Explain the relationship between an application, container image, container, Pod, Node, and Kubernetes cluster.
- Build and inspect a simple container image.
- Understand how Kubernetes Deployments maintain application replicas.
- Explain how a Kubernetes Service provides a stable network endpoint.
- Recognize important workload security controls, including non-root execution, Linux capabilities, seccomp, RBAC, NetworkPolicy, and Secrets.
- Collect basic technical evidence and translate configuration weaknesses into audit observations.

The workshop follows a practical learning sequence:

```text
Application
    |
    v
Container Image
    |
    v
Container
    |
    v
Pod
    |
    v
Kubernetes Deployment / Service
    |
    v
Kubernetes Cluster
    |
    v
Security Assessment
```

---

## 2. Workshop Structure — 9 Cells

The notebook is organized into nine large cells for easy administration. Each cell represents one workshop module. Execute them in order.

| Cell | Module | What Participants Do | Main Learning Outcome |
|---|---|---|---|
| 1 | Environment Setup | Inspect Colab/Linux; install Docker, kubectl, and KIND | Understand the lab environment and required tools |
| 2 | Build and Run a Container | Create a Flask app and Dockerfile; build and run an image | Understand images, containers, ports, and application runtime |
| 3 | Container Security Scanning | Inspect the image/container and scan with Trivy | Understand image vulnerabilities and software supply-chain hygiene |
| 4 | Kubernetes Cluster | Create or connect to a cluster; inspect nodes and namespaces | Understand cluster, control plane, worker node, and Pod |
| 5 | Kubernetes Deployment | Create a Deployment and Service | Understand Pods, replicas, desired state, and service discovery |
| 6 | Application Testing and Self-Healing | Access the service, delete Pods, observe replacement | Understand availability and controller reconciliation |
| 7 | Kubernetes Security Hardening | Apply workload security context, RBAC, and NetworkPolicy manifests | Understand least privilege and workload isolation |
| 8 | Secrets Management and Security Audit | Create a demo Secret, inspect Kubernetes resources, complete an audit checklist | Understand evidence collection and configuration review |
| 9 | Cleanup and Knowledge Assessment | Remove lab resources and answer review questions | Consolidate learning and leave the lab clean |

### Cell 1 — Environment Setup

The first cell inspects the Colab Linux runtime and prepares the command-line tools.

- **Docker:** Container image building and container execution.
- **kubectl:** Command-line client for the Kubernetes API.
- **KIND:** Kubernetes IN Docker; creates a local Kubernetes cluster using Docker.

Participants should understand that installing the Docker CLI is not the same as successfully starting the Docker daemon.

### Cell 2 — Build and Run a Container

Participants create a small Flask application with three HTTP endpoints:

- `/` — Returns a greeting and the container hostname.
- `/health` — Returns a simple health response.
- `/about` — Returns an application environment setting.

A Dockerfile packages the application and its Python dependency into an image named `k8s-security-demo:v1`. The image is then run as a container, with port 8080 published for local testing.

**Key concepts:** Dockerfile, base image, image layers, container, port mapping, and application process.

### Cell 3 — Container Security Scanning

Participants inspect the image and running container, review container logs, and use **Trivy** to scan the image for HIGH and CRITICAL vulnerabilities.

Discussion points:

- Is the base image maintained and supported?
- Are application dependencies pinned and patched?
- Does the image run as root?
- Are vulnerabilities assessed before deployment?
- Is there a process to remediate or formally accept findings?

A vulnerability scan is one source of evidence; it does not by itself prove that an image is safe.

### Cell 4 — Kubernetes Cluster

Participants create a KIND cluster when the Colab runtime supports Docker, or connect to a disposable remote cluster.

They inspect:

- Cluster information and current Kubernetes context.
- Nodes and their status.
- Namespaces.
- Pods across namespaces.

**Core definitions:**

| Term | Explanation |
|---|---|
| Cluster | A Kubernetes environment managed through the Kubernetes API |
| Control Plane | Components that manage cluster state and scheduling |
| Node | A machine that runs Kubernetes workloads |
| Pod | The smallest Kubernetes object that can be deployed; it contains one or more containers |
| Container | The application runtime packaged from an image |

### Cell 5 — Kubernetes Deployment

Participants create two Kubernetes resources:

- **Deployment:** Declares that Kubernetes should maintain two replicas of the application.
- **Service:** Selects Pods labelled `app: demo-web` and provides a stable in-cluster endpoint on port 80, forwarding to container port 8080.

This cell demonstrates how Kubernetes configuration describes the desired state rather than requiring an operator to start each application process manually.

### Cell 6 — Application Testing and Self-Healing

Participants use `kubectl port-forward` to access the application through the Kubernetes Service.

They then delete the application Pods and inspect the workload again. The Deployment controller attempts to create replacement Pods to return to the requested replica count.

**Security and audit discussion:** Self-healing supports availability, but it is not itself a security control. A principal with excessive Kubernetes permissions may also be able to delete or modify workloads.

### Cell 7 — Kubernetes Security Hardening

This cell introduces three important security control areas.

**A. Container and Pod Security Context**

The sample manifest demonstrates:

- `runAsNonRoot`, `runAsUser`, and `runAsGroup`.
- `allowPrivilegeEscalation: false`.
- `readOnlyRootFilesystem: true`.
- Dropping Linux capabilities.
- `seccompProfile: RuntimeDefault`.
- Disabling automatic ServiceAccount token mounting for this workload.

The sample image may need to be rebuilt to support UID 10001 and a read-only filesystem. A security setting should be validated against actual runtime behavior, not merely accepted because the manifest was applied.

**B. Role-Based Access Control (RBAC)**

The notebook creates a ServiceAccount and a namespace-scoped Role that can `get`, `list`, and `watch` Pods. A RoleBinding assigns that Role to the ServiceAccount.

The permission checks illustrate least privilege: the account should be allowed to list Pods but not delete them.

**C. NetworkPolicy**

The example policy selects the `demo-web` Pods and permits ingress on TCP 8080 only from Pods labelled `role: allowed-client` in the same namespace.

**Important:** NetworkPolicy enforcement depends on the cluster's Container Network Interface (CNI). A Kubernetes API accepting a NetworkPolicy object does not prove that traffic is actually restricted. Validate it with connectivity tests using a CNI that supports NetworkPolicy.

### Cell 8 — Secrets Management and Security Audit

Participants create a demonstration Kubernetes Secret and inspect cluster resources, including nodes, Pods, Deployments, Services, RBAC objects, ServiceAccounts, Secrets, and the hardened Deployment configuration.

The cell also displays an auditor-oriented checklist and an example finding.

Topics to assess:

- Encryption at rest for Kubernetes Secret data.
- RBAC permissions to read and modify Secrets.
- Credential rotation and exposure through logs or manifests.
- Workload identity and privilege settings.
- Image scanning and vulnerability remediation.
- NetworkPolicy enforcement and cluster audit logging.

**Security reminder:** Kubernetes Secret values are base64-encoded in their API representation; base64 is not encryption. The notebook uses a placeholder credential only. Never use real credentials or production data in the workshop.

### Cell 9 — Cleanup and Knowledge Assessment

The final cell removes the demonstration Deployments, Service, RBAC resources, NetworkPolicy, Secret, local container, and KIND cluster where applicable. It then presents ten knowledge-check questions.

Participants should be able to explain the technology and identify evidence they would request during a security review.

---

## 3. Architecture and Technology Stack

| Layer | Technology | Role in the Workshop |
|---|---|---|
| Lab Environment | Google Colab / Linux | Hosted environment for executing notebook cells |
| Application | Python / Flask | Simple web application |
| Container Build and Runtime | Docker | Build image and run container |
| Image Vulnerability Scanning | Trivy | Identify known vulnerabilities in the image |
| Kubernetes Distribution for Lab | KIND | Create a disposable local cluster where supported |
| Kubernetes Management | kubectl | Inspect and manage cluster resources |
| Workload Orchestration | Kubernetes Deployment | Maintain application replicas |
| Workload Networking | Kubernetes Service / NetworkPolicy | Stable service access and traffic restrictions |
| Access Control | Kubernetes RBAC | Grant minimum required API permissions |

### What Is the Relationship Between Docker and Kubernetes?

Docker is used in this workshop to build and run the application container. Kubernetes is the orchestration platform that manages Pods and workloads across a cluster.

Kubernetes does not simply mean "Docker running on multiple servers"; it adds a control plane, scheduling, desired-state reconciliation, service discovery, and workload management.

Kubernetes commonly uses container runtimes such as containerd or CRI-O through the Container Runtime Interface. Docker is not required as the runtime on every Kubernetes Node.

---

## 4. Open-Source Workshop Tools vs. Enterprise Platforms

The notebook uses small, accessible tools to teach foundational concepts. In production, organizations often use an enterprise Kubernetes platform or managed Kubernetes service to integrate cluster lifecycle management, security policy, monitoring, identity, networking, support, and governance.

The products below are examples, not exact one-to-one replacements for every open-source tool.

| Capability | Open-Source Examples | Enterprise / Commercial Examples |
|---|---|---|
| Container image building and runtime | Docker, Buildah, containerd | Red Hat OpenShift platform runtime and integrated build workflows |
| Kubernetes distribution / orchestration | Kubernetes, KIND | Red Hat OpenShift Container Platform (OCP), VMware Tanzu Kubernetes Grid |
| Managed Kubernetes service | Upstream Kubernetes | Amazon EKS, Azure Kubernetes Service (AKS), Google Kubernetes Engine (GKE) |
| Image vulnerability scanning | Trivy, Grype | Red Hat Advanced Cluster Security (ACS), Prisma Cloud, Aqua Security, Wiz |
| Image signing and supply-chain verification | Cosign, Sigstore | Enterprise container registry and supply-chain security offerings |
| Kubernetes configuration and policy assessment | Kubescape, kube-bench, Checkov | Red Hat Advanced Cluster Security, Prisma Cloud, Wiz |
| Runtime threat detection | Falco | Sysdig Secure, Prisma Cloud, Aqua Security |
| Cluster monitoring and logging | Prometheus, Grafana, Loki | Red Hat OpenShift monitoring, Dynatrace, Datadog, Splunk |
| Network policy and segmentation | Kubernetes NetworkPolicy, Calico, Cilium | OpenShift networking and supported enterprise network/security integrations |
| Secrets management | Kubernetes Secrets, External Secrets Operator, HashiCorp Vault | Enterprise secrets-management platforms and cloud key-management services |

*Product capabilities and packaging vary by edition, subscription, cloud, and deployment model. This is a capability-level comparison, not a feature entitlement or price comparison.*

### 4.1 Understanding Red Hat OpenShift Container Platform (OCP)

[Red Hat OpenShift Container Platform](https://www.redhat.com/en/technologies/cloud-computing/openshift/container-platform) is an enterprise Kubernetes platform built on Kubernetes. It adds an integrated platform experience for deploying, operating, securing, and managing containerized applications.

Think of the relationship this way:

| Workshop | Enterprise OpenShift Environment |
|---|---|
| KIND cluster | OpenShift cluster |
| kubectl | oc CLI (and kubectl-compatible Kubernetes API operations) |
| Kubernetes Deployment | Deployment / OpenShift workload resources |
| Kubernetes Service | Service |
| Kubernetes NetworkPolicy | NetworkPolicy plus supported platform networking controls |
| Kubernetes RBAC | Kubernetes RBAC integrated with OpenShift authentication and identity |
| Manual image scan with Trivy | Integrated or connected image security and vulnerability-management workflows |
| Manual YAML inspection | Web console, CLI, policy tools, and platform audit evidence |

OpenShift provides additional platform capabilities such as an integrated web console, authentication and authorization integration, platform lifecycle management, monitoring, logging, networking, and security controls. The exact capabilities depend on the OpenShift product and subscription.

**Important distinction:** OpenShift is not a different container concept. It is an enterprise platform built around Kubernetes. Learning Pods, Deployments, Services, RBAC, and NetworkPolicy in this workshop provides a foundation for understanding an OpenShift environment.

### 4.2 OpenShift vs. Managed Kubernetes Services

| Platform | Provider | Operating Model |
|---|---|---|
| OpenShift Container Platform | Red Hat | Enterprise Kubernetes platform; can be self-managed in supported environments |
| Amazon EKS | AWS | Managed Kubernetes control plane integrated with AWS services |
| Azure Kubernetes Service | Microsoft | Managed Kubernetes integrated with Azure |
| Google Kubernetes Engine | Google Cloud | Managed Kubernetes integrated with Google Cloud |
| VMware Tanzu Kubernetes Grid | VMware by Broadcom | Enterprise Kubernetes distribution and multi-cluster operating capabilities |

A key operational difference is **who manages the platform components**. For example, EKS, AKS, and GKE provide managed control-plane capabilities, while self-managed Kubernetes and OpenShift deployments can require the customer or platform team to take on more cluster lifecycle responsibilities. Exact responsibility boundaries vary by service mode and configuration.

---

## 5. Security Framework Mapping — NIST CSF 2.0

The workshop can be used to introduce the NIST Cybersecurity Framework (CSF) 2.0 functions.

| NIST CSF 2.0 Function | Workshop Activity | Example Security Outcome |
|---|---|---|
| Govern | Define platform ownership, standards, and security responsibilities | Clear Kubernetes governance and accountability |
| Identify | Inspect nodes, Pods, images, dependencies, and cluster resources | Asset inventory and vulnerability awareness |
| Protect | Apply non-root execution, RBAC, NetworkPolicy, and Secrets controls | Reduce privilege and exposure |
| Detect | Scan images and review monitoring and audit evidence | Identify suspicious or insecure conditions |
| Respond | Discuss escalation and response to compromised workloads | Defined incident response for container workloads |
| Recover | Observe replica replacement and discuss workload recovery | Understand workload resilience and restoration |

The NIST mapping is a learning aid. It does not mean that completing the notebook establishes compliance with NIST CSF or any regulatory requirement.

---

## 6. IT Auditor's Perspective

The purpose is not to turn every participant into a Kubernetes administrator. It is to enable an auditor to understand the technical environment and ask meaningful control questions.

| Audit Area | Questions to Ask | Example Evidence |
|---|---|---|
| Governance | Who owns the Kubernetes platform and workload security? | Policies, roles, responsibilities |
| Cluster Security | Who can administer the cluster and access its API? | Identity configuration, RBAC, audit logs |
| Node Security | Are worker nodes patched and hardened? | Node inventory, patch reports, baseline configuration |
| Container Images | Are images scanned, trusted, and approved? | Image inventory, scan reports, registry controls |
| Runtime Security | Are workloads non-root and restricted? | Pod specifications, runtime policy |
| Network Security | Is unnecessary Pod-to-Pod traffic restricted? | NetworkPolicy and connectivity tests |
| Secrets | Are credentials protected and rotated? | Encryption configuration, RBAC, rotation records |
| Monitoring | Are platform and workload events monitored? | Audit logs, SIEM integration, alerts |
| Resilience | Are backups and recovery procedures tested? | Backup reports, recovery test results |

### Example Audit Finding

**Finding:** Application workload does not enforce non-root execution.

**Condition:** The application Deployment does not explicitly enforce a non-root identity.

**Risk:** If the application is compromised, excessive runtime privileges may increase the impact of the compromise.

**Recommendation:** Use a dedicated non-root UID, disable privilege escalation, drop unnecessary Linux capabilities, apply an appropriate seccomp profile, and validate the workload under the hardened configuration.

An auditor should validate the effective running configuration, runtime behavior, cluster-wide policies, compensating controls, and applicable requirements before raising a formal finding.

---

## 7. Google Colab Environment Limitations

Google Colab provides a hosted Linux runtime. It is convenient for running Python and shell commands, but it is not a dedicated Kubernetes host.

This workshop attempts to install Docker and start its daemon. **Docker daemon startup is not guaranteed in Colab.** The notebook output in this repository demonstrates a run where the Docker client was installed but could not connect to the daemon.

If Docker cannot start:

1. Continue reviewing the application, Dockerfile, and Kubernetes YAML.
2. Use a disposable remote Kubernetes lab or a cluster provided for training.
3. Configure `kubectl` to use that lab's kubeconfig securely.
4. Push the application image to a registry accessible to the remote cluster.
5. Update the Deployment image reference to use that registry.

For a remote cluster, the notebook's KIND-specific image-loading step is not applicable. The image must be available to the remote Nodes.

Other limitations:

- The sample hardened workload may need an image rebuilt for UID 10001 and a read-only filesystem.
- NetworkPolicy enforcement requires a compatible CNI and should be verified with connectivity tests.
- The demonstration Secret is not a substitute for production-grade secrets management.
- The notebook is an educational lab, not a production deployment blueprint.

**Never connect this workshop to a production cluster or use production credentials, customer information, or business data.**

---

## 8. Suggested Workshop Duration

| Session | Topic | Suggested Duration |
|---|---|---:|
| 1 | Linux, Docker, and container fundamentals | 30 minutes |
| 2 | Container build and vulnerability scanning | 35 minutes |
| 3 | Kubernetes architecture and cluster | 35 minutes |
| 4 | Deployment, Pods, Services, and self-healing | 40 minutes |
| 5 | Kubernetes security controls | 60 minutes |
| 6 | Security assessment and discussion | 30 minutes |
| | **Total** | **3 hours 50 minutes** |

---

## 9. Knowledge Assessment

Participants should be able to answer these questions after completing the workshop:

1. What is the difference between a container image and a container?
2. What is the difference between a container and a Kubernetes Pod?
3. What is the difference between a Pod and a Node?
4. What is a Kubernetes cluster?
5. What does a Deployment controller do?
6. Why do we need a Kubernetes Service?
7. Why is running a container as root a security concern?
8. What is the difference between a Role and a ClusterRole?
9. Why might a NetworkPolicy not be enforced even when Kubernetes accepts it?
10. Why is base64 encoding not encryption?
11. What evidence would you request to verify that container images are scanned?
12. How would you verify that a workload's ServiceAccount has only the permissions it needs?

---

## 10. References

### Kubernetes and Container Technology

- [Kubernetes Documentation](https://kubernetes.io/docs/)
- [Kubernetes Concepts](https://kubernetes.io/docs/concepts/)
- [Docker Documentation](https://docs.docker.com/)
- [KIND Documentation](https://kind.sigs.k8s.io/)
- [Trivy Documentation](https://trivy.dev/latest/)

### Enterprise Platforms

- [Red Hat OpenShift Container Platform](https://www.redhat.com/en/technologies/cloud-computing/openshift/container-platform)
- [OpenShift Documentation](https://docs.redhat.com/en/documentation/openshift_container_platform/)
- [VMware Tanzu Kubernetes Grid](https://www.vmware.com/products/app-platform/tanzu-kubernetes-grid)
- [Amazon EKS](https://docs.aws.amazon.com/eks/)
- [Azure Kubernetes Service](https://learn.microsoft.com/en-us/azure/aks/)
- [Google Kubernetes Engine](https://cloud.google.com/kubernetes-engine/docs)

### Security Frameworks

- [NIST Cybersecurity Framework 2.0](https://www.nist.gov/cyberframework)

---

## License and Use

This repository is intended for educational and workshop purposes. The exercises use a simple demonstration application and disposable lab resources. Review the documentation and security settings before adapting any example for a real environment.
