---
title: Kubernetes Hardening, from First Principles
date: 2026-12-12
draft: false
description: "The NSA/CISA Kubernetes Hardening Guide rebuilt from first principles: the threat model, the API request path, pod isolation, network separation and network policies, authentication and RBAC, secrets, audit logging and detection, updated for today's Kubernetes"
categories: ["k8s"]
tags: ["security", "hardening", "rbac", "network-policy", "audit"]
---
In August 2022 the NSA and CISA published the **Kubernetes Hardening Guide** (v1.2, 66 pages). It's one of the best single documents on securing a cluster, but it reads like a list of rules. This note rebuilds every section from first principles: what each component is, what an attacker gets by owning it, and why each rule follows from that. Where Kubernetes has moved on since 2022 (and it has, a lot), the note says so.

The companion note, [Kubernetes Hardening: Production Checklists](../kubernetes-hardening-checklist/), turns all of this into step-by-step checklists you can follow when you roll a control out in production.

Network policies get a full section here (§5.3). For how they're enforced in the kernel, read the networking series: [Kubernetes Networking](../kubernetes-networking/), [Network Policies, eBPF and Cilium](../kubernetes-network-policies/), and [Network Policies on EKS](../eks-network-policies/).

> **The original guide:** [download the PDF (v1.2, 4.6 MB)](nsa-cisa-kubernetes-hardening-guide-v1.2.pdf), an unmodified copy, or read it at the [official source](https://media.defense.gov/2022/Aug/29/2003066362/-1/-1/0/CTR_KUBERNETES_HARDENING_GUIDANCE_1.2_20220829.PDF). It's a US government work by the NSA and CISA; its figures and examples are based on the [Kubernetes documentation](https://kubernetes.io/docs/), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Hosting it here is not an endorsement by either agency.
>
> Figures marked *Figure N* are reproduced from that guide. The mermaid diagrams are mine.

---

## 0. The guide on one page

The guide's executive summary boils down to seven mitigations:

| # | Mitigation | Section here |
|---|---|---|
| 1 | Scan containers and pods for vulnerabilities and misconfigurations | §4.4 |
| 2 | Run containers and pods with the least privilege possible | §4 |
| 3 | Use network separation to limit the damage a compromise can do | §5 |
| 4 | Use firewalls to limit connectivity, and encryption for confidentiality | §5 |
| 5 | Use strong authentication and authorization for users and admins | §6 |
| 6 | Capture and monitor audit logs, and alert on malicious activity | §7 |
| 7 | Review settings periodically, scan for vulnerabilities, apply patches | §8 |

### What changed since the guide was written

The guide targets Kubernetes ~1.23. Read it with this table next to it:

| The guide says (2022) | Today |
|---|---|
| Use Pod Security Policies (Appendix C, D) | **PSP was removed in v1.25.** Use Pod Security Admission (GA in v1.25), plus a policy engine or `ValidatingAdmissionPolicy` (GA in v1.30) for anything finer |
| Pod Security Admission is beta | GA, enabled by default |
| A service account token is a long-lived Secret | Since v1.24 no token Secret is auto-created. Pods get a **projected, bound, expiring** token. Unused legacy token Secrets are cleaned up automatically (v1.30+) |
| Rootless engines are experimental | **User namespaces for pods** (`hostUsers: false`) are beta and on by default since v1.33. Root in the container maps to an unprivileged UID on the host |
| Seccomp and AppArmor via annotations | Real `securityContext` fields (seccomp since v1.19, AppArmor since v1.30). The kubelet can make `RuntimeDefault` seccomp the default for every pod (`seccompDefault`, GA v1.27) |
| `aescbc` and KMS v1 for Secret encryption | **KMS v2** (GA v1.29). `aescbc` is no longer recommended |
| `--anonymous-auth=false` | Still valid. You can now also allow anonymous **only** on health endpoints with `AuthenticationConfiguration` (stable since v1.34) |
| OIDC via a handful of API server flags | Structured `AuthenticationConfiguration`: several issuers, CEL claim rules, reloads without restart (stable since v1.34) |
| NetworkPolicy is namespaced only | Cluster-wide admin policies exist (upstream `ClusterNetworkPolicy`, alpha; vendor CRDs from Cilium, Calico, cloud providers) |

---

## 1. What you are protecting

### 1.1 Kubernetes is a database with control loops around it

Strip Kubernetes down and there are only three ideas:

1. **etcd** is a key-value database that stores the desired state of everything: every Deployment, Secret, RoleBinding.
2. **kube-apiserver** is the only door into that database. It checks who you are, whether you may do what you ask, and whether the object is acceptable. Then it writes it.
3. **Controllers** (the controller manager, the scheduler, the kubelet on each node) watch the database and make reality match it. If the database says "run this pod", a kubelet starts it.

![Figure 2: Kubernetes architecture](fig2-architecture.png)
*Figure 2 from the guide: control plane on the left, worker nodes on the right.*

That model explains the whole guide in one line:

> **Whoever can write to the API controls the cluster. Whoever can write to etcd directly owns it without any checks. And whatever runs in a pod can attack the node, the network and the API from the inside.**

So hardening has four jobs:

```mermaid
flowchart LR
    A["1 Who can talk to the API?<br/>authentication"] --> B["2 What may they do?<br/>authorization, RBAC"]
    B --> C["3 What may they create?<br/>admission, pod security"]
    C --> D["4 What can the created things do at runtime?<br/>container isolation, network policy, resource limits"]
    D --> E["5 Is it all recorded?<br/>audit logs, detection"]
```

### 1.2 Every component, from the attacker's side

| Component | What it does | If an attacker owns it |
|---|---|---|
| **etcd** | Stores all cluster state, including Secrets | Everything. Read every Secret, write any object, no audit log, no RBAC. The guide calls it "the most important piece to secure" |
| **kube-apiserver** | The front door. AuthN, authZ, admission, writes to etcd | Everything, through the front door |
| **kube-controller-manager** | Runs controllers. Holds powerful credentials (e.g. it can mint service account tokens) | Close to everything |
| **kube-scheduler** | Picks a node for each pod | Places pods on nodes of its choosing |
| **cloud-controller-manager** | Creates cloud load balancers, routes, volumes | Cloud API credentials |
| **kubelet** (each node) | Starts pods, runs `exec`/`logs`/`port-forward` for the API server | Every pod on that node, their Secrets, and the node's credentials |
| **kube-proxy** (each node) | Programs Service routing (iptables, IPVS, or eBPF) | Can redirect Service traffic on that node |
| **Container runtime** | Pulls images, creates containers | Root on the node |
| **A pod** | Your app | The starting point for everything in §2 |

### 1.3 Who secures what in a managed cluster

On EKS, GKE or AKS the provider runs etcd and the control plane. You **don't** set API server flags or protect etcd. You **still own**: how humans and workloads authenticate, RBAC, pod security, network policy, Secret encryption with your own key, turning on control plane audit logs, the nodes, and everything you deploy. The guide makes the same point: "default CSP configurations are typically not secure."

---

## 2. The threat model

### 2.1 Why anyone attacks a cluster

- **Data theft**: databases, Secrets, customer data reachable from pods.
- **Compute theft**: cryptomining on your nodes (cryptojacking). Clusters are attractive because they have a lot of CPU/GPU and autoscale.
- **Denial of service**: knock the platform over.

### 2.2 Three sources of compromise

```mermaid
flowchart TD
    subgraph SC["Supply chain"]
        S1["Container / app level:<br/>a malicious or vulnerable image or dependency"]
        S2["Container runtime:<br/>a runtime bug weakens isolation"]
        S3["Infrastructure:<br/>compromised node OS, hypervisor, hardware"]
    end
    subgraph MA["Malicious actor (remote)"]
        M1["Control plane:<br/>exposed API, etcd, kubelet ports"]
        M2["Worker nodes:<br/>kubelet, kube-proxy, outside the locked-down control plane"]
        M3["Containerized apps:<br/>internet-facing, then pivot inward"]
    end
    subgraph IT["Insider"]
        I1["Administrator:<br/>no two-person rule in Kubernetes"]
        I2["User with app credentials"]
        I3["Cloud / infra provider staff"]
    end
    SC --> CL["Your cluster"]
    MA --> CL
    IT --> CL
```

**Supply chain** is the hardest to defend because you're trusting code you didn't write. A single bad layer anywhere in an image's history ends up running in your cluster:

![Figure 3: container supply chain](fig3-supply-chain.png)
*Figure 3 from the guide: each image builds on the last. One malicious layer (red) and every image built on top of it carries it into the cluster.*

**Insiders** matter because Kubernetes has **no two-person integrity**: at least one account must be able to do everything. RBAC can narrow who that is, and audit logs can record it, but nothing in Kubernetes stops a cluster admin.

### 2.3 How a real attack moves, and what stops each hop

Most real compromises start in an application pod and move outward. Every section of the guide is a wall somewhere on this path:

```mermaid
flowchart TD
    I["Internet"] -->|"1 exploit an app bug"| P["Shell inside a pod"]
    P -->|"2 read the mounted service account token"| API["kube-apiserver"]
    P -->|"3 scan the flat pod network"| DB["Other pods, databases, admin UIs"]
    P -->|"4 escape the container"| N["Root on the worker node"]
    P -->|"5 call the cloud metadata IP"| MD["Node's cloud credentials"]
    N -->|"kubelet credentials, other pods' Secrets"| API
    API -->|"create a privileged pod, read Secrets"| ALL["Whole cluster"]
    MD --> CLOUD["Cloud account"]
```

| Hop | What stops it | Section |
|---|---|---|
| 1 Exploit | Patching, image scanning, minimal images | §4.4, §8 |
| 2 Steal token | `automountServiceAccountToken: false`, least-privilege RBAC | §4.6, §6.5 |
| 3 Lateral movement | Default-deny network policy | §5.3 |
| 4 Container escape | Non-root, read-only FS, dropped capabilities, seccomp, no host namespaces, user namespaces, sandboxes | §4 |
| 5 Metadata credentials | Block `169.254.169.254` from pods, IMDSv2 hop limit, workload identity | §5.11 |
| Node → API | `Node` authorizer + `NodeRestriction` admission | §6.4 |
| API → everything | RBAC, admission policy, audit + alerting | §6, §7 |

---

## 3. The API request path: the spine of the guide

The guide covers authentication, RBAC, pod security and audit in separate chapters. They're all steps in **one pipeline** that every API request walks through. Learn this diagram and the rest of the guide slots into it:

```mermaid
flowchart LR
    C["Client<br/>kubectl, controller, pod, CI"] -->|"TLS to :6443"| AN["1 Authentication<br/>who are you?"]
    AN -->|"username + groups"| AZ["2 Authorization<br/>may you do this verb<br/>on this resource?"]
    AZ -->|"allowed"| MA["3 Mutating admission<br/>add defaults, inject sidecars"]
    MA --> SV["4 Schema validation"]
    SV --> VA["5 Validating admission<br/>Pod Security, policies,<br/>image signature checks"]
    VA --> E[("etcd")]
    E --> W["Controllers and kubelets<br/>watch and act"]
    AN -.->|"fails"| R1["401"]
    AZ -.->|"denied"| R2["403"]
    VA -.->|"rejected"| R3["error with the reason"]
    AU["Audit log records every stage"] -.- AN
    AU -.- AZ
    AU -.- VA
```

Three consequences worth remembering:

- **Authorization sees the request, not the object.** RBAC can say "Alice may create pods in `shop`". It can't say "...but only non-privileged ones". That's admission's job. So you need **both** RBAC and pod security.
- **Admission only runs on writes.** A pod that was admitted yesterday isn't re-checked when you tighten a policy today. You have to find and fix existing workloads yourself.
- **Anything that writes to etcd directly skips all of it.** Hence etcd's special protection (§5.6).

---

## 4. Pod security

The guide: "Pods are often a cyber actor's initial execution environment upon exploiting a container." So harden the pod so that, once an attacker is inside, they can do as little as possible.

### 4.1 What a container actually is

A container isn't a VM. It's an **ordinary Linux process** on a shared kernel, with walls built from kernel features. Every syscall it makes passes these checks:

```mermaid
flowchart LR
    APP["App process<br/>inside the container"] -->|"syscall"| SC{"seccomp<br/>is this syscall allowed?"}
    SC -->|"yes"| CAP{"capabilities<br/>is this privileged op allowed?"}
    CAP -->|"yes"| LSM{"AppArmor / SELinux<br/>this file, this operation?"}
    LSM -->|"yes"| DAC{"UID/GID file permissions"}
    DAC -->|"yes"| K["Kernel does it,<br/>inside the container's namespaces<br/>and cgroup limits"]
    SC -->|"no"| X["EPERM or killed"]
    CAP -->|"no"| X
    LSM -->|"no"| X
    DAC -->|"no"| X
```

| Wall | What it limits | The pod setting that weakens it |
|---|---|---|
| **Namespaces** | What the process can *see*: processes (pid), network (net), mounts (mnt), hostname (uts), IPC, users | `hostPID`, `hostIPC`, `hostNetwork`, `hostUsers: true` |
| **cgroups** | How much it can *use*: CPU, memory, PIDs | No `resources.limits`, no PID limit |
| **Capabilities** | Which slices of root's power it keeps (`CAP_NET_ADMIN`, `CAP_SYS_ADMIN`, ...) | `capabilities.add`, not dropping defaults |
| **seccomp** | Which syscalls it can make at all | `seccompProfile: Unconfined` |
| **AppArmor / SELinux** | Which files and operations, by policy | `Unconfined` profiles |
| **Filesystem** | What it can write | Writable root FS, `hostPath` mounts |

**`privileged: true` removes almost all of these walls at once**: all capabilities, all devices, no seccomp, no LSM confinement. A privileged container is root on the node with extra steps. A **container escape** means getting through these walls to the host, usually via a kernel bug, a dangerous capability, or a host mount.

### 4.2 Non-root containers and user namespaces

**Why root inside a container matters.** Without user namespaces, UID 0 inside the container *is* UID 0 on the host kernel. The walls above still apply, but if one of them is missing (a `hostPath` mount, an extra capability, a kernel bug), the attacker is already root on the other side. A non-root process that escapes is an unprivileged user on the host.

**Build non-root into the image.** The guide prefers this over only setting `runAsUser`, because an app built and tested as non-root is known to work as non-root. Its Appendix A uses `useradd user1`. Two improvements: use a **numeric** UID, and a minimal base image:

```dockerfile
# Build stage: has compilers, never shipped
FROM golang:1.25 AS build
WORKDIR /src
COPY . .
RUN CGO_ENABLED=0 go build -o /out/app ./cmd/app

# Runtime stage: no shell, no package manager, nothing to live off
FROM gcr.io/distroless/static-debian12
COPY --from=build /out/app /app
USER 10001:10001          # numeric, so the kubelet can verify it is not 0
ENTRYPOINT ["/app"]
```

Why numeric? `runAsNonRoot: true` makes the kubelet refuse to start a container that would run as UID 0. If the image says `USER appuser` (a name), the kubelet can't tell what UID that is and refuses to start the container unless you also set `runAsUser`.

**Rootless engines → user namespaces.** The guide says rootless engines are experimental. The Kubernetes-native version is now **user namespaces for pods**: set `hostUsers: false` and UID 0 inside the pod maps to a high, unprivileged UID on the host. Root in the container gets nothing on the node. It needs a recent kernel and runtime (containerd 2.x or CRI-O), and some workloads (those that need host namespaces) can't use it.

### 4.3 Immutable container filesystems

After an exploit, attackers download tools, drop scripts, and change the app. A **read-only root filesystem** stops all of that. Apps that need scratch space get an explicit writable `emptyDir` (Appendix B):

```yaml
securityContext:
  readOnlyRootFilesystem: true
volumeMounts:
  - name: tmp
    mountPath: /tmp          # the ONLY writable place
volumes:
  - name: tmp
    emptyDir:
      sizeLimit: 256Mi       # so it can't fill the node's disk
```

### 4.4 Building secure images

Three rules:

1. **Only trusted sources.** Build from approved base images in your own registry; restrict pulls at the registry and the network.
2. **Scan at every stage.** In CI before push, in the registry continuously (new CVEs appear for old images), and at admission. Allow documented exceptions for false positives.
3. **Only signed images run.** Sign in CI, verify at admission. Deploy by **digest** (`image@sha256:...`), not by tag, so what was scanned is what runs.

The guide's picture of this is an admission webhook that consults a signature verifier, a scanner and a config validator before the API server accepts the pod:

![Figure 5: a hardened container build workflow](fig5-hardened-build.png)
*Figure 5 from the guide.*

The same flow end to end, from commit to running pod:

```mermaid
sequenceDiagram
    participant Dev as Developer
    participant CI as CI pipeline
    participant Reg as Registry
    participant API as kube-apiserver
    participant Adm as Admission policy
    Dev->>CI: push code
    CI->>CI: build from approved base, run as non-root
    CI->>CI: scan image (CVEs, secrets, misconfig)
    CI->>CI: sign image + attach SBOM and provenance
    CI->>Reg: push, deploy by digest
    Dev->>API: apply Deployment (image@sha256)
    API->>Adm: validate pod
    Adm->>Reg: fetch signature, verify against trusted key
    alt signed, scanned, compliant
        Adm-->>API: allow
    else unsigned, critical CVE, or bad config
        Adm-->>API: deny, with the reason
        API-->>Dev: error
    end
```

### 4.5 Pod security enforcement: from PSP to Pod Security Admission

The guide's Table V lists the pod fields that matter. PSP is gone, but the **fields are the same**, and they're exactly what Pod Security Admission checks:

| Field | Why it's dangerous | Recommended | Blocked at level |
|---|---|---|---|
| `privileged` | Removes almost every wall (§4.1) | `false` | baseline |
| `hostPID`, `hostIPC` | See and signal host processes, read their memory | `false` | baseline |
| `hostNetwork` | Bypasses network policy, sniffs node traffic, reaches node-local services | `false` | baseline |
| `hostPath` volumes | Mount the node's filesystem (`/`, the runtime socket, kubelet credentials) | none | baseline |
| `capabilities.add` | e.g. `SYS_ADMIN` is nearly root | add nothing | baseline (beyond a safe default set) |
| `runAsNonRoot` / `runAsUser` | Root in the container (§4.2) | non-root, UID ≠ 0 | restricted |
| `allowPrivilegeEscalation` | Lets setuid binaries gain more privilege than the parent | `false` | restricted |
| `capabilities.drop` | Default capabilities still allow some abuse | `["ALL"]` | restricted |
| `seccompProfile` | No syscall filter = whole kernel attack surface | `RuntimeDefault` or `Localhost` | restricted |
| `readOnlyRootFilesystem` | §4.3 | `true` | not enforced by PSA; use a policy engine |
| AppArmor / SELinux | Extra mandatory access control | runtime default or custom | baseline blocks *disabling* them |

**Pod Security Admission** is built into the API server. It defines three levels, each a superset of restrictions of the last:

```mermaid
flowchart LR
    PRIV["privileged<br/>no restrictions<br/>(for system components)"] --> BASE["baseline<br/>blocks known escalations:<br/>privileged, host namespaces,<br/>hostPath, hostPort, extra caps"]
    BASE --> REST["restricted<br/>baseline, plus:<br/>non-root, no privilege escalation,<br/>drop ALL caps, seccomp required"]
```

You turn it on per namespace with labels, in three modes:

| Mode | What it does | Use it for |
|---|---|---|
| `enforce` | Rejects violating pods | Production, once clean |
| `audit` | Allows, but records a violation in the audit log | Discovering what would break |
| `warn` | Allows, but returns a warning to the user (`kubectl` prints it) | Teaching developers before you enforce |

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: shop
  labels:
    pod-security.kubernetes.io/enforce: restricted
    pod-security.kubernetes.io/enforce-version: v1.37   # pin: a new release can't break you silently
    pod-security.kubernetes.io/audit: restricted
    pod-security.kubernetes.io/warn: restricted
```

Two gaps PSA leaves:

- **It checks pods, and controllers create pods.** A bad Deployment is accepted, then its ReplicaSet fails to create pods. (`warn` and `audit` modes do check the pod templates in Deployments and friends, which is why they're useful.)
- **It's fixed.** No custom rules, no exceptions per pod, no "images must come from my registry". For that you add a policy engine (Kyverno, OPA Gatekeeper) or write `ValidatingAdmissionPolicy` rules in CEL.

A pod that passes `restricted`:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
  namespace: shop
spec:
  replicas: 2
  selector:
    matchLabels: {app: web}
  template:
    metadata:
      labels: {app: web}
    spec:
      automountServiceAccountToken: false      # §4.6
      securityContext:
        runAsNonRoot: true
        runAsUser: 10001
        runAsGroup: 10001
        fsGroup: 10001
        seccompProfile:
          type: RuntimeDefault
      containers:
        - name: web
          image: registry.example.com/web@sha256:<digest>
          securityContext:
            allowPrivilegeEscalation: false
            readOnlyRootFilesystem: true
            capabilities:
              drop: ["ALL"]
          resources:
            requests: {cpu: 100m, memory: 128Mi}
            limits: {memory: 256Mi}
          volumeMounts:
            - {name: tmp, mountPath: /tmp}
      volumes:
        - name: tmp
          emptyDir: {sizeLimit: 256Mi}
```

### 4.6 Protecting service account tokens

**First principles.** Every pod runs as a **service account** (if you don't name one, it's `default` in its namespace). By default the kubelet mounts a token for it at `/var/run/secrets/kubernetes.io/serviceaccount/token`. That token is a credential for the API server. Whoever reads the file *is* the service account.

```mermaid
sequenceDiagram
    participant A as Attacker with RCE in a pod
    participant FS as Pod filesystem
    participant API as kube-apiserver
    A->>FS: read the mounted token file
    FS-->>A: JWT naming the pod's service account
    A->>API: list secrets in the namespace, Bearer JWT
    alt the service account has broad RBAC
        API-->>A: 200 with every Secret in the namespace
    else token not mounted, or no RBAC
        API-->>A: 401 or 403
    end
```

Most apps never talk to the API server, so the guide's rule is: **if the app doesn't need the API, don't mount the token.**

```yaml
# On the pod (wins), or on the ServiceAccount (default for all its pods)
automountServiceAccountToken: false
```

If the app does need it, give it **its own** service account with the smallest RBAC role that works (§6.5), never `default`.

**What changed since 2022.** The token used to be a never-expiring Secret. Today it's a **projected, bound token**:

- **time-bound**: it expires, and the kubelet refreshes it,
- **audience-bound**: it's only valid for the audience it was issued to,
- **object-bound**: it's tied to the pod. Delete the pod and the token stops working.

A stolen token is still dangerous while the pod lives, but it no longer works forever from anywhere. Check that nothing in your cluster still uses legacy `kubernetes.io/service-account-token` Secrets.

**Cloud credentials for pods.** Apps that need cloud APIs should use workload identity (IRSA or Pod Identity on EKS, Workload Identity on GKE and AKS): a short-lived, per-service-account cloud role. Never node credentials, and never static keys in Secrets.

### 4.7 Hardening the container environment

Three extra layers, strongest isolation last:

| Option | How it isolates | Cost |
|---|---|---|
| **seccomp** `RuntimeDefault` | Blocks dangerous or rare syscalls (~40+ of ~300+) such as `keyctl`, `unshare` and `mount`, so a lot of the kernel attack surface goes away | Almost none. Turn it on everywhere (kubelet `seccompDefault: true`) |
| **AppArmor / SELinux** | Mandatory access control on files, mounts, capabilities | Profiles to maintain if you go beyond the runtime default |
| **Application sandboxes** (gVisor) | A user-space kernel intercepts syscalls; the app never talks to the host kernel directly | CPU and I/O overhead, some syscalls unsupported |
| **Hypervisor-backed containers** (Kata Containers, Firecracker) | Each pod gets a lightweight VM with its own kernel: a hardware boundary | Memory per pod, slower start |

Sandboxes are selected per pod with a `RuntimeClass`. Use them for untrusted code: user-submitted jobs, multi-tenant builds, third-party plugins.

---

## 5. Network separation and hardening

The guide's key points: use network policies and firewalls to isolate resources, secure the control plane, and encrypt traffic and sensitive data at rest.

### 5.1 The default: one flat network

The Kubernetes network model requires that **every pod can reach every other pod without NAT**, across nodes and namespaces. That's great for simplicity and terrible for containment:

```mermaid
flowchart LR
    subgraph shop["namespace: shop"]
        FE["frontend"]
        OR["orders"]
    end
    subgraph data["namespace: data"]
        PG[("postgres")]
    end
    subgraph tools["namespace: tools"]
        ADM["admin-api"]
    end
    FE --> OR --> PG
    FE -.->|"nothing stops this"| PG
    FE -.->|"or this"| ADM
    FE -.->|"or the metadata IP"| MD["169.254.169.254"]
```

If `frontend` is compromised, the attacker can open a connection to anything. Network separation is about making that dashed-line traffic impossible.

### 5.2 Namespaces are labels, not walls

A namespace scopes **names** and is the unit that RBAC, quotas, Pod Security and network policy hang off. By itself it isolates **nothing** on the network. Pods in different namespaces talk freely until a network policy says otherwise.

- Three namespaces always exist: `kube-system` (cluster components), `kube-public`, `default`. **Never run your workloads in `kube-system` or `kube-public`**, and avoid `default`.
- Don't create namespaces starting with `kube-`.
- Resources can't move between namespaces; you delete and recreate.
- One namespace per team or application is the usual split, so that RBAC, quotas and policies can be applied per tenant.

### 5.3 Network policies, from first principles

A **NetworkPolicy** is a firewall rule for pods, written in terms of **labels** instead of IP addresses (pod IPs change every time a pod is recreated, so IP-based rules are useless).

**Rule 0: the API server only stores policies. The CNI plugin enforces them.** If your CNI doesn't support NetworkPolicy, `kubectl apply` succeeds and **nothing is enforced**. No error, no warning. Check this first. (The guide's checklist starts with "use a CNI plugin that supports the NetworkPolicy API".)

The six rules that explain every policy's behaviour:

| # | Rule | What it means for you |
|---|---|---|
| 1 | A policy is namespaced and selects pods with `podSelector` | `podSelector: {}` = every pod in the namespace |
| 2 | A pod that **no** policy selects is **non-isolated**: everything is allowed | The default for every new cluster and namespace |
| 3 | Once **any** policy selects a pod for a direction (Ingress or Egress), only what some policy explicitly allows is allowed in that direction | Selecting a pod is what isolates it |
| 4 | Policies only **allow**; they never deny. Several policies on one pod add up (union) | Order doesn't matter. You can't override an allow with a deny (in v1 NetworkPolicy) |
| 5 | A connection needs **both** sides: egress allowed from the source **and** ingress allowed to the destination | Default-deny egress in one namespace breaks calls *out*, even if the other side allows them in |
| 6 | Policies are stateful: replies to an allowed connection are allowed automatically | You never write rules for return traffic |

```mermaid
flowchart TD
    PKT["New connection<br/>pod A to pod B, port 5432"] --> E1{"Is A selected by any<br/>policy with Egress?"}
    E1 -->|"no"| I1
    E1 -->|"yes"| E2{"Does some policy allow<br/>egress A to B:5432?"}
    E2 -->|"no"| DROP["Dropped"]
    E2 -->|"yes"| I1{"Is B selected by any<br/>policy with Ingress?"}
    I1 -->|"no"| OK["Allowed"]
    I1 -->|"yes"| I2{"Does some policy allow<br/>ingress from A to B:5432?"}
    I2 -->|"no"| DROP
    I2 -->|"yes"| OK
```

**The selector trap (AND vs OR).** This is the most common policy bug:

```yaml
ingress:
  - from:
      - namespaceSelector: {matchLabels: {team: payments}}   # ONE peer with two selectors:
        podSelector: {matchLabels: {role: client}}           # role=client pods IN team=payments namespaces (AND)

ingress:
  - from:
      - namespaceSelector: {matchLabels: {team: payments}}   # TWO peers (note the second dash):
      - podSelector: {matchLabels: {role: client}}           # ANY pod in team=payments, OR role=client pods in THIS namespace
```

One dash changes "these specific pods" into "a whole namespace, plus some more".

**The production pattern: default-deny, then allow what you need.** The guide says to start with a policy that selects every pod and denies all ingress and egress, then relax it. In practice:

```yaml
# 1. Default deny, both directions, for every pod in the namespace
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-all
  namespace: shop
spec:
  podSelector: {}
  policyTypes: ["Ingress", "Egress"]
---
# 2. Default-deny egress breaks DNS, and almost everything needs DNS.
#    Allow it, to the cluster DNS pods only (check the labels on yours).
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-dns
  namespace: shop
spec:
  podSelector: {}
  policyTypes: ["Egress"]
  egress:
    - to:
        - namespaceSelector:
            matchLabels: {kubernetes.io/metadata.name: kube-system}
          podSelector:
            matchLabels: {k8s-app: kube-dns}
      ports:
        - {protocol: UDP, port: 53}
        - {protocol: TCP, port: 53}
---
# 3. web accepts traffic only from the ingress controller, only on 8080
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: web-from-ingress
  namespace: shop
spec:
  podSelector:
    matchLabels: {app: web}
  policyTypes: ["Ingress"]
  ingress:
    - from:
        - namespaceSelector:
            matchLabels: {kubernetes.io/metadata.name: ingress-nginx}
      ports:
        - {protocol: TCP, port: 8080}
---
# 4. web may call orders on 8080 (orders needs a matching ingress rule, rule 5)
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: web-to-orders
  namespace: shop
spec:
  podSelector:
    matchLabels: {app: web}
  policyTypes: ["Egress"]
  egress:
    - to:
        - podSelector: {matchLabels: {app: orders}}
      ports:
        - {protocol: TCP, port: 8080}
---
# 5. Internet egress, but never private ranges or the cloud metadata service
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: web-egress-internet
  namespace: shop
spec:
  podSelector:
    matchLabels: {app: web}
  policyTypes: ["Egress"]
  egress:
    - to:
        - ipBlock:
            cidr: 0.0.0.0/0
            except: ["10.0.0.0/8", "172.16.0.0/12", "192.168.0.0/16", "169.254.0.0/16"]
```

What the namespace looks like after these five:

```mermaid
flowchart LR
    ING["ingress-nginx"] -->|"8080 allowed"| WEB["web"]
    WEB -->|"8080 allowed"| ORD["orders"]
    WEB -->|"53 allowed"| DNS["kube-dns"]
    WEB -->|"public IPs allowed"| NET["Internet"]
    WEB -.->|"denied"| PG[("postgres")]
    WEB -.->|"denied"| MD["169.254.169.254"]
    OTHER["any other pod"] -.->|"denied"| WEB
```

**A bug in the guide's own example.** Appendix F writes `policyType:` (singular). The field is `policyTypes`. With today's `kubectl` (strict field validation) that's rejected with an "unknown field" error. With validation turned off, the field is silently dropped, and `policyTypes` defaults to `["Ingress"]`, so the "deny-all-egress" policy becomes a **deny-all-ingress** policy and egress stays wide open. Lesson: always test a policy by trying the connection it should block.

**Things network policy can't see or do** (and what to use instead):

| Limitation | Why | Use instead |
|---|---|---|
| Selects **pods**, not Services | Policies match pod labels; Services are just virtual IPs in front of pods | Select the same labels the Service selects |
| No deny rules, no priorities, no cluster-wide guardrails | v1 API is allow-only and namespaced | Cluster-scoped admin policies (upstream `ClusterNetworkPolicy`, Cilium/Calico/cloud CRDs) |
| No DNS names (`api.stripe.com`) | Matches IPs and labels only | CNI-specific FQDN policies, or an egress proxy |
| No L7 (HTTP path, method) | Works on IPs and ports | CNI L7 policies or a service mesh |
| `ipBlock` sees post-NAT addresses | Traffic through a load balancer or SNAT may arrive with a different source IP | Know where NAT happens in your network; prefer label selectors inside the cluster |
| `hostNetwork` pods | They share the node's network namespace, so the per-pod hook doesn't apply | Avoid `hostNetwork` (baseline PSA blocks it) |
| Node-to-pod traffic (kubelet probes) | Implementation-specific; most CNIs always allow the local node | Nothing to do, but don't rely on blocking it |
| No encryption | It's a filter | mTLS (service mesh) or CNI encryption (WireGuard, IPsec) |

**Network policy vs firewalls.** They complement each other. Cloud firewalls and security groups work on node and subnet IPs; they can't tell two pods on the same node apart. Network policy works per pod. Use both: firewalls around the cluster and between subnets (§5.8), policy inside it.

For how a CNI turns these YAML files into iptables rules or eBPF programs, and the trade-offs between plugins, see [Network Policies, eBPF and Cilium](../kubernetes-network-policies/) and [Network Policies on EKS](../eks-network-policies/).

### 5.4 Resource policies: availability is security too

A compromised pod running a cryptominer, or a fork bomb, can starve every other pod on the node, including `kubelet` and `kube-proxy`. Three controls:

| Control | Scope | What it limits |
|---|---|---|
| **LimitRange** | Each pod/container in a namespace | Default requests/limits for containers that set none, plus min and max per container |
| **ResourceQuota** | The namespace as a whole | Total CPU, memory, pods, Services, LoadBalancers, NodePorts... |
| **PID limits** | Per pod and per node (kubelet) | Number of processes, so a fork bomb can't exhaust the node's PIDs |

```yaml
apiVersion: v1
kind: LimitRange
metadata: {name: defaults, namespace: shop}
spec:
  limits:
    - type: Container
      defaultRequest: {cpu: 100m, memory: 128Mi}
      default: {cpu: 500m, memory: 512Mi}
      max: {cpu: "2", memory: 2Gi}
---
apiVersion: v1
kind: ResourceQuota
metadata: {name: shop-quota, namespace: shop}
spec:
  hard:
    requests.cpu: "8"
    requests.memory: 16Gi
    limits.memory: 32Gi
    pods: "50"
    services.loadbalancers: "0"   # nobody in this namespace can expose a public LB
    services.nodeports: "0"       # or open a port on every node
```

Two small corrections to the guide: you *can* create several LimitRanges in a namespace, but which default wins is then undefined, so keep one. And a quota on `requests.cpu` means every pod **must** set a CPU request or it's rejected, which is why you pair a quota with a LimitRange that supplies defaults.

PID limits live on the kubelet: `podPidsLimit` caps each pod, and `systemReserved` / `kubeReserved` keep PIDs (and CPU, memory) back for the node's own daemons. Eviction thresholds help too, but they're checked periodically, so they don't enforce a hard limit.

### 5.5 Control plane hardening

The guide's six steps: TLS everywhere, strong authentication, no access from the internet or untrusted networks, RBAC, protect etcd, protect kubeconfig files.

Who talks to which port:

```mermaid
flowchart LR
    ADM["Admins, CI"] -->|"6443 TLS"| API["kube-apiserver :6443"]
    NODES["kubelets, pods"] -->|"6443 TLS"| API
    API -->|"2379 mTLS"| ETCD[("etcd :2379")]
    ETCD <-->|"2380 peer mTLS"| ETCD2[("etcd peers :2380")]
    API -->|"10250 TLS"| KL["kubelet :10250<br/>exec, logs, port-forward"]
    SCH["kube-scheduler :10259"] -->|"6443"| API
    CM["kube-controller-manager :10257"] -->|"6443"| API
    USERS["Clients"] -->|"30000-32767"| NP["NodePort Services<br/>on every node"]
```

| Port | Component | Who should be able to reach it |
|---|---|---|
| 6443 | kube-apiserver | Nodes, admins via VPN/bastion/private network, CI. **Never the open internet** |
| 2379-2380 | etcd client / peer | **Only** the API servers / other etcd members |
| 10250 | kubelet API | Only the API server (and monitoring that really needs it) |
| 10259 | kube-scheduler | Localhost / control plane only |
| 10257 | kube-controller-manager | Localhost / control plane only |
| 30000-32767 | NodePort Services | Only what you deliberately expose |

Not in the guide but just as important: the kubelet's old **read-only port 10255** (unauthenticated) must be off (`readOnlyPort: 0`), and the kubelet itself must not accept anonymous requests (§6.3).

**On a managed cluster** the provider handles the scheduler, controller manager and etcd ports. Your job is the API endpoint: make it private, or restrict it to known CIDRs, and route human access through SSO.

### 5.6 etcd: the crown jewels

Write access to etcd is **root on the cluster with no RBAC, no admission and no audit log**. Read access (or a backup file) is every Secret. So:

- etcd accepts connections **only from the API servers**: firewall, plus mTLS with client certificates.
- Use a **separate CA** for etcd. If etcd trusted the cluster's main CA, *any* certificate that CA ever issued (a kubelet's, an admin's) could talk to etcd.
- Run etcd on dedicated control plane nodes or its own nodes.
- Encrypt Secrets before they reach etcd (§5.10), and encrypt and lock down **etcd backups**: a snapshot is a full copy of the cluster's secrets.

### 5.7 kubeconfig files

A kubeconfig holds the API address, the CA, and **credentials**: a client certificate and key, a static token, or a command that fetches a token. Stealing one is stealing that identity.

- File permissions `600`, owned by the user. Admin kubeconfigs on control plane nodes (`/etc/kubernetes/admin.conf`) readable by root only.
- Prefer kubeconfigs that hold **no secret at all**: an `exec` plugin that gets a short-lived token from your SSO or cloud IAM each time.
- Never commit them, never bake them into images, never share them in chat.

### 5.8 Worker node segmentation

Nodes run the internet-facing apps, so they're the most likely place for a compromise to start. Put them in their own network segment and allow only what they need: to the API server, to their dependencies, from the load balancers. Confidential databases and internal services that don't need to be reachable from the nodes should sit in a separate segment behind a firewall.

### 5.9 Encryption in transit

Everything in the cluster should use **TLS 1.2 or 1.3**: client to API server, API server to etcd and kubelets, kubelet to API server, and app traffic. The cluster components get certificates at install time or via **TLS bootstrapping** (a node joins with a short-lived bootstrap token, requests its certificate through a CSR, and rotates it afterwards).

For pod-to-pod traffic: a **service mesh** gives each workload an identity and mutual TLS without app changes, or the CNI can encrypt node-to-node traffic (WireGuard or IPsec). TLS-terminate external traffic at the load balancer or ingress.

### 5.10 Secrets

**Base64 is encoding, not encryption.** By default a Secret is stored in etcd as plain base64, so anyone who can read etcd, an etcd backup, or the Secret through the API has the value.

Two separate protections, against two separate attackers:

| Attacker | Protection |
|---|---|
| Someone with **API access** | RBAC on `secrets` (see the traps below) |
| Someone with **etcd or backup access** | Encryption at rest |

**Encryption at rest, from first principles.** The API server reads an `EncryptionConfiguration`. For each resource type it has an ordered list of providers:

- the **first** provider encrypts every new write,
- **all** providers are tried on read.

That's how migrations work: put the new provider first and the old one (or `identity`, meaning "plaintext") after it, so old data can still be read. Then rewrite every Secret so it's re-encrypted with the new provider:

```yaml
apiVersion: apiserver.config.k8s.io/v1
kind: EncryptionConfiguration
resources:
  - resources: ["secrets"]
    providers:
      - kms:
          apiVersion: v2
          name: cloud-kms
          endpoint: unix:///var/run/kms-plugin/socket.sock
          timeout: 3s
      - identity: {}          # read old plaintext data during the migration; remove it afterwards
```

```bash
# Rewrite every Secret so it's stored with the first provider
kubectl get secrets --all-namespaces -o json | kubectl replace -f -
```

Why KMS? The guide's Appendix I puts an `aescbc` key **in the config file on the control plane node**. Anyone who gets the disk gets both the ciphertext and the key, which "only slightly improves security" (the guide's own words). With KMS, the key that matters never leaves the KMS:

```mermaid
sequenceDiagram
    participant U as Client
    participant API as kube-apiserver
    participant KMS as KMS plugin and cloud KMS
    participant E as etcd
    U->>API: create Secret
    Note over API: encrypt the Secret with a data key (DEK), AES-GCM
    API->>KMS: encrypt the DEK with the key-encryption key (KEK)
    KMS-->>API: encrypted DEK
    API->>E: store ciphertext + encrypted DEK
    Note over E: etcd and its backups hold only ciphertext.<br/>The KEK never leaves the KMS, and every use is logged there.
```

This is **envelope encryption**. KMS v2 reuses a DEK for many writes and caches it, so it doesn't call the KMS on every request. If you can't use a KMS, `secretbox` is the recommended local provider; `aescbc` is no longer recommended. On managed clusters, this is a single setting: "encrypt Secrets with my KMS key".

**RBAC traps around Secrets:**

- `list` or `watch` on `secrets` returns the **values** of every Secret, not just their names.
- Permission to **create pods** in a namespace lets you mount any Secret in that namespace into a pod and read it, and run as any service account there. So "can create pods" implies "can read all Secrets and act as any service account in the namespace".
- Secrets in **environment variables** leak into crash dumps, `/proc`, and child processes. Prefer mounted files.

Also consider keeping the source of truth outside the cluster (a cloud secrets manager or Vault) and syncing it in, so rotation and access logs live in one place.

### 5.11 Cloud metadata services

Every cloud VM can call a metadata service on a link-local address (`169.254.169.254` on AWS, GCP and Azure). It hands out information about the VM and, critically, **short-lived credentials for the node's cloud role**. A pod on the node can reach that address too, unless you stop it. This is one of the most common paths from "a pod" to "the cloud account" (MITRE ATT&CK T1552.005).

```mermaid
flowchart LR
    POD["Compromised pod"] -->|"GET 169.254.169.254/..."| IMDS["Metadata service"]
    IMDS -->|"node role credentials"| POD
    POD -->|"use node role"| CLOUD["Cloud APIs:<br/>registries, storage, EC2..."]
```

Defenses, use several:

1. **Block it with network policy** (the `except: 169.254.0.0/16` above) or a cluster-wide policy.
2. **Cloud-side settings**: on AWS require IMDSv2 and set the hop limit to 1, so packets from inside a pod's network namespace (one extra hop) never get a reply. GKE and AKS have equivalent metadata protection.
3. **Give pods their own identity** (§4.6) so they never need the node's.
4. Keep the node role itself minimal.

---

## 6. Authentication and authorization

### 6.1 Two kinds of identity

```mermaid
flowchart TD
    ID["Identities the API server knows"] --> HU["Normal users<br/>humans, CI systems"]
    ID --> SA["Service accounts<br/>workloads in pods"]
    HU --> HU2["There is NO User object in Kubernetes.<br/>A user is whatever name and groups<br/>an authenticator says the credential belongs to"]
    SA --> SA2["Real API objects in a namespace.<br/>Username: system:serviceaccount:NAMESPACE:NAME"]
```

The guide: "Kubernetes assumes that a cluster-independent service manages user authentication." Kubernetes has **no** user database and **no** password login. You must plug in at least one authentication method for humans. That's both a gap (nothing by default) and a strength (you can reuse your company's SSO and MFA).

### 6.2 How authentication works

Each request either carries credentials or it doesn't. The API server tries every configured authenticator; **the first one that succeeds wins**:

```mermaid
flowchart TD
    R["Request arrives"] --> Q{"Any credentials presented?<br/>client cert or Bearer token"}
    Q -->|"no"| AN{"Anonymous auth enabled<br/>for this path?"}
    AN -->|"yes"| ANON["user system:anonymous<br/>group system:unauthenticated"]
    AN -->|"no"| F["401 Unauthorized"]
    Q -->|"yes"| T["Try authenticators in turn:<br/>x509 client cert, service account token,<br/>OIDC JWT, webhook, bootstrap token"]
    T -->|"one succeeds"| OK["username + groups"]
    T -->|"none succeed"| F
    OK --> AZ["Authorization, §6.4"]
    ANON --> AZ
```

The methods, compared:

| Method | Good for | Problem |
|---|---|---|
| **OIDC (SSO)** | Humans | Needs an identity provider; it's the right answer for people |
| **Webhook / cloud IAM** (e.g. EKS access entries) | Humans and CI on managed clusters | Provider-specific |
| **x509 client certificates** | Control plane components, kubelets | **Can't be revoked**: there's no CRL check. A leaked cert is valid until it expires, unless you rotate the whole CA. Groups are baked into the cert. Bad for humans |
| **Service account tokens** | Workloads in the cluster | Don't hand them to humans or external systems as long-lived credentials |
| **Static token file** | Nothing | Plain-text tokens on disk, restart to change. The guide calls this a weak method; don't use it |
| **Bootstrap tokens** | Node joining only | Short-lived by design; delete after use |

**OIDC from first principles.** The human logs in to the identity provider (with MFA). The IdP signs a short-lived JWT that says who they are and which groups they're in. The API server never sees a password: it only checks the signature with the IdP's public keys, and the issuer, audience and expiry.

```mermaid
sequenceDiagram
    participant H as Human
    participant K as kubectl with OIDC plugin
    participant IDP as Identity provider, SSO with MFA
    participant API as kube-apiserver
    H->>K: kubectl get pods
    K->>IDP: browser login, SSO and MFA
    IDP-->>K: short-lived ID token JWT with email and groups
    K->>API: request with Bearer ID token
    Note over API: verify signature with the IdP's public keys,<br/>check issuer, audience, expiry, claim rules
    API-->>K: authenticated as the email, groups from the token, then RBAC
```

Why this beats certificates: offboarding someone means removing them from the IdP, and their access is gone at the next token expiry (minutes). Groups are managed in one place. MFA comes for free.

Modern API servers configure this with an `AuthenticationConfiguration` file instead of flags:

```yaml
apiVersion: apiserver.config.k8s.io/v1      # v1beta1 on versions before v1.34
kind: AuthenticationConfiguration
jwt:
  - issuer:
      url: https://sso.example.com
      audiences: ["kubernetes"]
    claimMappings:
      username: {claim: email, prefix: "oidc:"}
      groups:   {claim: groups, prefix: "oidc:"}
    claimValidationRules:
      - expression: "claims.email_verified == true"
        message: "email must be verified"
anonymous:
  enabled: true
  conditions:                 # anonymous ONLY for health checks
    - path: /livez
    - path: /readyz
    - path: /healthz
```

The `oidc:` prefix matters: without it, an IdP group named `system:masters` would become the real `system:masters` group.

### 6.3 Anonymous requests

If anonymous auth is on, a request with **no credentials** isn't rejected. It becomes `system:anonymous` in group `system:unauthenticated`, and authorization decides. With RBAC that's usually "nothing", but one careless binding to `system:unauthenticated` (or to `system:anonymous`) exposes the cluster to the whole network. Attackers scan the internet for exactly that.

- Turn it off: `--anonymous-auth=false`. Or, on newer versions, allow it only on `/livez`, `/readyz`, `/healthz` as above, since load balancers often need unauthenticated health checks.
- **Do the same on every kubelet**: `authentication.anonymous.enabled: false`, `authorization.mode: Webhook`. An anonymous kubelet on port 10250 lets anyone run commands in any pod on that node.
- Audit for bindings to `system:anonymous`, `system:unauthenticated`, and the over-broad `system:authenticated` (that's **every** logged-in identity, including every service account).

### 6.4 Authorization modes

After authentication, the API server asks its authorizers, in order. The first to say yes or no decides:

| Mode | What it does |
|---|---|
| `Node` | Lets each kubelet read only the Secrets, ConfigMaps and volumes of pods scheduled to **its** node. Pair with the `NodeRestriction` admission plugin so a kubelet can only modify its own Node and pods. This is what limits a compromised node |
| `RBAC` | Roles and bindings, below |
| `Webhook` | Asks an external service (used by managed clusters to map cloud IAM) |
| `AlwaysAllow` | Allows everything. **Never in production**: it switches authorization off |

Typical: `--authorization-mode=Node,RBAC`.

### 6.5 RBAC

RBAC has four objects. Two say *what* is allowed, two say *who* gets it:

| | Namespaced | Cluster-wide |
|---|---|---|
| **What** (rules: apiGroups + resources + verbs) | `Role` | `ClusterRole` |
| **Who gets it** (subjects: users, groups, service accounts) | `RoleBinding` | `ClusterRoleBinding` |

```mermaid
flowchart LR
    subgraph WHO["Subjects"]
        U["User"]
        G["Group"]
        SA["ServiceAccount"]
    end
    RB["RoleBinding<br/>grants inside ONE namespace"]
    CRB["ClusterRoleBinding<br/>grants in EVERY namespace<br/>and on cluster-scoped resources"]
    R["Role<br/>rules for one namespace"]
    CR["ClusterRole<br/>reusable set of rules"]
    U --> RB
    G --> RB
    SA --> RB
    U --> CRB
    G --> CRB
    SA --> CRB
    RB -->|"roleRef"| R
    RB -->|"roleRef"| CR
    CRB -->|"roleRef"| CR
```

The guide's Figure 6 shows the three valid combinations:

![Figure 6: Role, ClusterRole, RoleBinding and ClusterRoleBinding combinations](fig6-rbac-combinations.png)
*Figure 6 from the guide. Note the middle column: a ClusterRole bound with a RoleBinding grants its rules **only in that one namespace**. That's how you define a role once and reuse it per namespace.*

The rules that make RBAC reason-able:

- **Allow-only, no deny.** Permissions are the union of everything bound to you. So the only way to remove access is to remove a binding.
- **Default deny.** With anonymous auth off, anything not explicitly allowed is refused.
- **Escalation prevention.** You can only create a Role with permissions you already hold, or bind a role you already hold, unless you have the `escalate` or `bind` verb. So `escalate`, `bind` and `impersonate` are admin-level verbs.
- **A binding's `roleRef` is immutable.** (The guide words this as "the Role is immutable"; actually you can edit a Role's rules any time. What you can't change is *which* role a binding points to; you delete and recreate the binding.)

The guide's Appendix K/L example, a read-only pod viewer in one namespace:

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  namespace: shop
  name: pod-reader
rules:
  - apiGroups: [""]            # "" = the core API group
    resources: ["pods"]
    verbs: ["get", "watch", "list"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  namespace: shop
  name: read-pods
subjects:
  - kind: Group                # bind groups from your IdP, not individual users
    name: "oidc:shop-developers"
    apiGroup: rbac.authorization.k8s.io
roleRef:
  kind: Role
  name: pod-reader
  apiGroup: rbac.authorization.k8s.io
```

**Permissions that are secretly admin.** Least privilege means knowing which permissions are dangerous even when they look harmless:

| Permission | Why it's dangerous |
|---|---|
| `*` on anything (`verbs: ["*"]`, `resources: ["*"]`) | Includes every future resource and verb |
| `get`/`list`/`watch` on `secrets` | Reads every secret value (list returns the data) |
| `create` on `pods` (or Deployments, Jobs, CronJobs...) | Mounts any Secret and uses any service account in the namespace; without PSA, can create a privileged pod and own the node |
| `create` on `pods/exec`, `pods/attach`, `pods/ephemeralcontainers` | A shell in someone else's container, with its token and secrets |
| `get`/`create` on `nodes/proxy` | Talks to the kubelet API directly, which can run commands in pods and isn't fully covered by API audit |
| `escalate`, `bind` on roles | Grant yourself anything |
| `impersonate` on users, groups, service accounts | Become anyone, including admins |
| `create` on `serviceaccounts/token` | Mint tokens for any service account in the namespace |
| `update`/`approve` on `certificatesigningrequests` + signers | Issue yourself a client certificate (possibly for a powerful group) |
| `create`/`update` on `mutatingwebhookconfigurations`, `validatingwebhookconfigurations` | Intercept or rewrite every object written to the cluster |
| `create` on `persistentvolumes` | A `hostPath` PV mounts the node's filesystem |
| Membership of `system:masters` | Bypasses RBAC entirely. Can't be revoked by RBAC. Never issue credentials for it |

**Structure roles by job.** The guide asks for unique roles for users, administrators, developers, service accounts and the infrastructure team, each limited to its own namespaces. Bind **groups** from your IdP, not individual users, so joiners and leavers are handled in one place. Review bindings periodically and whenever someone changes role (§7.1).

Tools to inspect RBAC:

```bash
kubectl auth whoami                                        # who does the API think I am?
kubectl auth can-i --list -n shop                          # everything I can do in shop
kubectl auth can-i create pods -n shop --as=jane@example.com
kubectl auth can-i list secrets -n shop \
  --as=system:serviceaccount:shop:web                      # what can this workload do?
kubectl get clusterrolebindings -o wide | grep -E 'cluster-admin|system:(anonymous|unauthenticated|authenticated)'
```

Plugins such as `kubectl who-can` and `rbac-tool` answer the reverse question: "who can read Secrets in `shop`?"

---

## 7. Audit logging and threat detection

The guide's key points: baseline pods at creation, log at every level, plug Kubernetes into your existing security tooling, and make logging fault-tolerant.

### 7.1 Why logs, and what to log

A log answers "who did what, when, from where" after the fact, and, if you watch it, while it's happening. The guide's list of events to capture:

- API request history, deployments, pod scaling, cronjob creation and changes
- permission and privilege changes
- performance metrics and resource consumption
- OS system calls, network traffic, volume mounts
- image and container changes

**Baselines.** When you deploy something, record what normal looks like: its network peers, request rates, resource use, syscalls. Anomalies are deviations from a baseline. A sudden CPU jump on a web pod is either a traffic spike or a cryptominer, and the baseline tells you which is unusual.

**Review RBAC** periodically and whenever an administrator joins, leaves or changes role.

### 7.2 Kubernetes audit logs

The API server can write an **audit event** for every request, at each **stage** of it:

| Stage | When |
|---|---|
| `RequestReceived` | As soon as the request arrives, before it's processed |
| `ResponseStarted` | Headers sent, body not yet (only for long-running requests like `watch`) |
| `ResponseComplete` | Done |
| `Panic` | The handler crashed |

and at one of four **levels** per event:

| Level | What's recorded |
|---|---|
| `None` | Nothing |
| `Metadata` | Who, what verb, which resource, when, from which IP, the response code. **No bodies** |
| `Request` | Metadata + the request body |
| `RequestResponse` | Metadata + request body + response body |

**Audit logging is off until you give the API server a policy.** On self-managed clusters you pass `--audit-policy-file` and `--audit-log-path` (Appendix N); on managed clusters you switch on control plane audit logs in the provider.

The policy is a list of rules, and **the first matching rule wins**. That has two consequences the guide stresses:

1. The rule that keeps Secrets at `Metadata` must come **first**, or an earlier broad rule will log Secret values in the request/response bodies.
2. End with a **catch-all** so new resource types are never silently unlogged.

```mermaid
flowchart TD
    EV["Audit event"] --> R1{"Rule 1: secrets, configmaps,<br/>token requests, tokenreviews?"}
    R1 -->|"match"| L1["Metadata<br/>never log values"]
    R1 -->|"no"| R2{"Rule 2: health checks,<br/>noisy system watches?"}
    R2 -->|"match"| L2["None"]
    R2 -->|"no"| R3{"Rule 3: writes to RBAC, webhooks,<br/>pods, exec, service accounts, jobs?"}
    R3 -->|"match"| L3["RequestResponse"]
    R3 -->|"no"| L4["Rule 4, catch-all: Metadata"]
```

The guide's Appendix M logs Secrets at `Metadata` and **everything else** at `RequestResponse`. That's the most detail possible, and also a huge volume in production. A more practical version of the same idea:

```yaml
apiVersion: audit.k8s.io/v1
kind: Policy
omitStages: ["RequestReceived"]       # same event again at ResponseComplete; halves the volume
rules:
  # 1. Anything that carries secret material: metadata only, FIRST
  - level: Metadata
    resources:
      - group: ""
        resources: ["secrets", "configmaps", "serviceaccounts/token"]
      - group: "authentication.k8s.io"
        resources: ["tokenreviews"]
  # 2. High-volume, low-value noise
  - level: None
    nonResourceURLs: ["/healthz*", "/livez*", "/readyz*", "/version"]
  - level: None
    users: ["system:kube-proxy"]
    verbs: ["watch"]
  # 3. Security-critical changes: full detail
  - level: RequestResponse
    verbs: ["create", "update", "patch", "delete"]
    resources:
      - group: "rbac.authorization.k8s.io"
      - group: "admissionregistration.k8s.io"
      - group: ""
        resources: ["pods", "pods/exec", "pods/attach", "pods/portforward",
                    "pods/ephemeralcontainers", "serviceaccounts", "namespaces"]
      - group: "apps"
      - group: "batch"
  # 4. Catch-all
  - level: Metadata
```

The guide's "critical" list maps straight onto rule 3: pod deployments and changes, authentication requests, RBAC changes, scheduled job creation, and edits to pod security settings. Note that for `exec`, the command itself is in the request URI, so it's captured even at `Metadata`.

**Backends.** The *log* backend writes JSON lines to a file (`--audit-log-path`, with `--audit-log-maxage`, `--audit-log-maxbackup`, `--audit-log-maxsize` for rotation). The *webhook* backend POSTs batches to an external HTTP endpoint. Either way, ship them off the control plane.

### 7.3 Node and container logs

`kubectl logs` reads files the kubelet keeps on the node. When the pod, container or node dies, **those logs die with it**, which is exactly when an investigator needs them. So the guide recommends remote logging, with four options (its Table III):

```mermaid
flowchart TB
    subgraph Option1["1 Node agent (most common)"]
        A1["app writes stdout"] --> F1["node log files"] --> D1["agent DaemonSet<br/>one per node"] --> B1[("backend")]
    end
    subgraph Option2["2 Sidecar to stdout"]
        A2["app writes several log files"] --> S2["sidecar streams each to stdout"] --> D2["node agent"] --> B2[("backend")]
    end
    subgraph Option3["3 Agent sidecar per pod"]
        A3["app"] --> S3["logging agent sidecar"] --> B3[("backend")]
    end
    subgraph Option4["4 App ships its own logs"]
        A4["app with logging library"] --> B4[("backend")]
    end
```

The node agent as a DaemonSet is the default choice: one copy on every node, configured the same everywhere. Also collect host logs: the kubelet and container runtime write to **journald** by default; forward those (and syslog) as well.

### 7.4 Seccomp in audit mode

Seccomp (§4.7) can also **log** syscalls instead of blocking them. A custom profile whose default action is `SCMP_ACT_LOG` records every syscall a container makes. Run it under normal load and you get the exact list the app needs. Then switch to an allowlist profile that blocks everything else. The log is also a baseline: a web server suddenly calling `ptrace` or `mount` is a red flag.

Profiles live on the node in `/var/lib/kubelet/seccomp/`, and a pod uses one with:

```yaml
securityContext:
  seccompProfile:
    type: Localhost
    localhostProfile: profiles/web-audit.json
```

### 7.5 SIEM, service meshes and fault tolerance

**SIEM.** Send everything (audit, node, container, network, cloud) to one platform so you can correlate. Traditional SIEMs correlate by IP address, and in Kubernetes IPs are recycled constantly, so make sure your logs carry pod, namespace, node and service account names.

**Service mesh.** The sidecar or node proxy sees every service-to-service call, so it can log who called whom (with identities, not just IPs), and add mTLS. That's also how you build the "normal communication graph" baseline. Keep the mesh itself patched; it's now part of your attack surface.

![Figure 7: a cluster using a service mesh to send logs to the enterprise logging platform](fig7-service-mesh-logging.png)
*Figure 7 from the guide.*

**Fault tolerance.** Logs must survive failures and attackers:

```mermaid
flowchart LR
    subgraph Cluster
        API["API server audit log"]
        NODE["kubelet, runtime, journald"]
        CTR["container stdout/stderr"]
        SEC["seccomp and runtime security events"]
        AG["log agent DaemonSet<br/>buffers to local disk"]
    end
    API --> AG
    NODE --> AG
    CTR --> AG
    SEC --> AG
    AG -->|"TLS 1.2+, write-only credentials"| ST[("External log store<br/>append-only, retention set")]
    ST --> DET["Detection rules and alerts"]
```

- Encrypt logs in transit (TLS 1.2+).
- The forwarder's credentials should be **append-only**, so an attacker in the cluster can't delete or rewrite history.
- Buffer locally when the backend is unreachable, then catch up. If local storage fills, overwrite the oldest logs rather than stopping.
- Alert when logging itself breaks: a silent log pipeline looks exactly like a quiet cluster.

### 7.6 Threat detection

"The best logging solution in the world is useless if the data is never examined." The guide's Table IV, as signals you can actually alert on:

| What an attacker does | What it looks like | Where to look |
|---|---|---|
| Deploys their own pod or container, possibly copying names of legitimate ones | New image never seen before; image digest doesn't match the approved build; pod running as root | Audit log (pod create), admission logs, image digests |
| Pushes a malicious image to your registry | Push from an unusual identity or outside CI; workload behaviour changes after a redeploy | Registry audit logs, CI logs |
| Gets code execution in a pod, then calls the API | API requests from a pod's service account it never made before; a pod create whose source IP is a **pod or node IP** | Audit log (`sourceIPs`, `user`), seccomp logs |
| Explores what it can do | Bursts of **403 Forbidden** from one identity | Audit log (`responseStatus.code`) |
| Runs a cryptominer | Sudden CPU spike, connections to mining pools | Metrics, network flow logs, DNS logs |
| Hides behind anonymous access | Any request from `system:anonymous` | Audit log |
| Mounts a volume to reach the host | New pods with `hostPath`, privileged, or host namespaces | Audit log, admission (PSA audit annotations) |
| Persists with a CronJob | CronJob created or changed outside your deploy pipeline | Audit log |

The guide's alert list, plus the three additions from the Kubernetes project's 2021 blog post:

- Low disk on any machine, or on the logging volume
- The external logging service going offline
- A pod or app running as root
- Requests for resources the caller has no permission for
- Anonymous requests to the API server
- A pod or node IP as the source of a pod creation request
- Unusual syscalls or failed API calls
- Admin behaviour at unusual times or from unusual places
- Big deviations from the metrics baseline
- *(added)* Changes to a pod's `securityContext`
- *(added)* Changes to admission controller configuration
- *(added)* Access to sensitive files or URLs

**Automated response.** Where it's safe, act without waiting for a human. The guide's example: if a pod's IP shows up as the source of a pod creation request, **evict the pod**. Its controller replaces it with a clean copy from the original image, the attacker loses their foothold, and you investigate from the logs.

**Tools.** Kubernetes has no alerting of its own. Common building blocks: Prometheus and Grafana for metrics and alerts, an ELK/OpenSearch or similar stack for logs, a runtime security agent (Falco, Tetragon) for syscall-level detection, and RBAC scanners for risky permissions. Plug the cluster into your existing IDS and SIEM rather than building a parallel world.

---

## 8. Upgrading and application security practices

Hardening is a state that decays: new CVEs, new components, people changing settings. The guide's last section:

- **Patch everything**: Kubernetes (stay within the supported versions; each minor release gets about 14 months of patches), node OS and kernel, container runtime, CNI and other add-ons, the service mesh, hypervisors, your apps, and the CI/CD pipeline.
- **Use HA** so you can patch nodes one at a time without downtime.
- **Follow the CIS Kubernetes Benchmark** (and the DISA STIG if relevant). Tools such as `kube-bench` check a cluster against it automatically.
- **Scan and pentest periodically**, and fix findings before someone else finds them.
- **Remove what you don't use**: old add-ons, abandoned namespaces, stale service accounts and bindings, old images. Unused components don't get patched.
- **Tag and pin images properly** so nobody accidentally deploys an old one.

A managed Kubernetes service automates some of this (control plane upgrades, node images), but you still own your deployments and add-ons.

---

## 9. Everything on one map

```mermaid
flowchart TB
    subgraph Build["Build time"]
        B1["Minimal, non-root images"]
        B2["Scan, sign, deploy by digest"]
    end
    subgraph Access["Who can reach the API"]
        A1["Private API endpoint, firewall"]
        A2["SSO/OIDC + MFA, no anonymous"]
        A3["RBAC least privilege, Node authorizer"]
    end
    subgraph Admit["What gets admitted"]
        D1["Pod Security Admission: restricted"]
        D2["Policy engine: registries, signatures, extras"]
    end
    subgraph Run["Runtime"]
        R1["seccomp, no caps, read-only FS, user namespaces"]
        R2["Default-deny network policy, no metadata access"]
        R3["Quotas, limits, PID limits"]
        R4["No token unless needed, workload identity"]
    end
    subgraph Data["Data"]
        S1["Secrets encrypted with KMS"]
        S2["etcd isolated, mTLS, separate CA"]
        S3["TLS 1.2+ everywhere"]
    end
    subgraph Watch["Watch"]
        W1["Audit policy, logs shipped off-cluster, append-only"]
        W2["Baselines, detections, alerts, auto-response"]
        W3["Patch, benchmark, scan, remove unused"]
    end
    Build --> Admit
    Access --> Admit
    Admit --> Run
    Run --> Watch
    Data --> Watch
```

| Recommendation | Control | One-line check |
|---|---|---|
| Non-root containers | `runAsNonRoot`, image `USER 10001` | `kubectl get pods -A -o jsonpath` on `runAsNonRoot`, or PSA `restricted` |
| Immutable FS | `readOnlyRootFilesystem: true` | Policy engine report |
| Block privileged / host namespaces | PSA `baseline` or `restricted` | `kubectl label --dry-run=server ns X pod-security.kubernetes.io/enforce=restricted` |
| No unneeded tokens | `automountServiceAccountToken: false` | List pods that mount a token but whose SA has no bindings |
| Network isolation | Default-deny + allow policies | `kubectl exec` a test pod and try a blocked connection |
| Control plane not public | Private endpoint / CIDR allowlist | `curl` the API from outside: should time out |
| etcd locked down | mTLS, separate CA, firewall | `etcdctl` from a node without certs: should fail |
| Secrets encrypted | KMS v2 provider | Read a Secret's raw key in etcd: should start with `k8s:enc:kms:v2:` |
| No anonymous access | `--anonymous-auth=false` or path conditions | `curl -k https://API/api/v1/namespaces`: should be 401 |
| Strong user auth | OIDC/SSO with MFA | `kubectl auth whoami` shows an IdP identity |
| Least-privilege RBAC | Group-based Roles, no wildcards | `kubectl auth can-i --list --as=...` per persona |
| Audit logging | Policy + off-cluster store | Make a change, find its event in the store |
| Alerting | Detections from §7.6 | Trigger a test event (e.g. anonymous request), see the alert |
| Patching | Supported versions, CIS benchmark | `kube-bench` report, version vs end-of-life date |

The production checklists for each of these, with pre-checks, rollout order, verification and rollback, are in [Kubernetes Hardening: Production Checklists](../kubernetes-hardening-checklist/).

---

## 10. Glossary

| Term | Meaning |
|---|---|
| **Admission controller** | Code in the API server that inspects (validating) or changes (mutating) an object after authorization and before it's stored |
| **Audit policy** | The rules that decide which API events are logged and at which level |
| **Bound service account token** | A projected token that expires, is valid for one audience, and dies with its pod |
| **Capabilities** | Linux's split of root's powers into ~40 pieces that can be granted or dropped individually |
| **CNI** | Container Network Interface: the plugin that wires pod networking and enforces network policy |
| **Envelope encryption** | Encrypt data with a data key (DEK), encrypt the DEK with a key-encryption key (KEK) that stays in a KMS |
| **etcd** | The key-value store holding all cluster state |
| **IMDS** | Instance metadata service, the cloud VM's link-local API that can hand out credentials |
| **Least privilege** | Every identity gets only the permissions its job needs, nothing more |
| **NetworkPolicy** | Namespaced, label-based, allow-only firewall rules for pods |
| **OIDC** | OpenID Connect: SSO protocol where an identity provider signs short-lived JWTs |
| **PSA** | Pod Security Admission: built-in admission that enforces the privileged / baseline / restricted levels per namespace |
| **PSP** | Pod Security Policy: the predecessor of PSA, removed in v1.25 |
| **RBAC** | Role-based access control: Roles/ClusterRoles bound to users, groups and service accounts |
| **seccomp** | A kernel filter that limits which syscalls a process can make |
| **Service account** | A namespaced identity for workloads |
| **SIEM** | Security information and event management: central log collection, correlation and alerting |
| **User namespaces** | Kernel feature that maps UIDs inside a container to different UIDs on the host |

### Sources

- NSA & CISA, *Kubernetes Hardening Guide*, v1.2, August 2022 (U/OO/168286-21, PP-22-0324)
- Kubernetes docs: [Pod Security Standards](https://kubernetes.io/docs/concepts/security/pod-security-standards/), [Pod Security Admission](https://kubernetes.io/docs/concepts/security/pod-security-admission/), [Network Policies](https://kubernetes.io/docs/concepts/services-networking/network-policies/), [Authenticating](https://kubernetes.io/docs/reference/access-authn-authz/authentication/), [RBAC good practices](https://kubernetes.io/docs/concepts/security/rbac-good-practices/), [Encrypting data at rest](https://kubernetes.io/docs/tasks/administer-cluster/encrypt-data/), [Auditing](https://kubernetes.io/docs/tasks/debug/debug-cluster/audit/), [Service account tokens](https://kubernetes.io/docs/concepts/security/service-accounts/)
- Kubernetes blog, *A Closer Look at NSA/CISA Kubernetes Hardening Guidance*, October 2021
- CIS Kubernetes Benchmark; MITRE ATT&CK T1552.005 (cloud instance metadata API) and T1053.007 (container orchestration job)
