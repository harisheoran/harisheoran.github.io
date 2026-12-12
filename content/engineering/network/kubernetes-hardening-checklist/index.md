---
title: "Kubernetes Hardening: Production Checklists"
date: 2026-12-12
draft: false
description: "Step-by-step checklists for rolling each Kubernetes security control into production: authentication, workload identity, RBAC, pod security, network policy, secrets, control plane, supply chain, audit and detection"
categories: ["k8s"]
tags: ["security", "hardening", "checklist", "rbac", "network-policy"]
---
This is the hands-on companion to [Kubernetes Hardening, from First Principles](../kubernetes-hardening/). That note explains *why* each control exists. This one is what you open when you're about to **turn a control on in a production cluster** and want to be sure you haven't missed a step, locked yourself out, or broken traffic.

Every section has the same shape:

1. **Before**: what to inventory and decide first.
2. **Implement**: the settings themselves.
3. **Verify**: commands with the result you should see. A control you haven't tested is a control you don't have.
4. **Rollback / break-glass**: how to undo it in minutes.
5. **Operate**: what to keep doing after it's live.

Section 2 (authentication) is the most detailed, as a worked example of the method. The others follow the same pattern.

Where it says **Managed**, the cloud provider (EKS, GKE, AKS) handles or changes that item; read the provider's equivalent setting instead.

---

## 1. The lifecycle every security control follows

Security controls fail in one of two ways: too loose (they don't stop anything) or too tight (they stop production). Both are avoided with the same rollout shape: **observe first, enforce later, in stages, with a way back.**

```mermaid
flowchart LR
    I["1 Inventory<br/>what exists today?"] --> D["2 Design<br/>target state, exceptions"]
    D --> O["3 Observe-only mode<br/>log what WOULD break"]
    O --> F["4 Fix violations<br/>or document exceptions"]
    F --> S["5 Enforce in stages<br/>non-prod, then low-risk prod, then all"]
    S --> V["6 Verify<br/>allowed works, forbidden fails"]
    V --> M["7 Monitor and alert<br/>drops, denials, breakage"]
    M --> R["8 Review periodically"]
    S -.->|"breakage"| RB["Rollback<br/>one documented command"]
    RB -.-> F
```

Most controls have an observe-only mode. Use it:

| Control | Observe-only mode |
|---|---|
| Pod Security Admission | `audit` and `warn` labels, or `kubectl label --dry-run=server` |
| Policy engine / `ValidatingAdmissionPolicy` | Audit/warn actions (`validationActions: [Warn, Audit]`) |
| Network policy | Flow logs first; CNI audit or staged policies where supported (Cilium policy audit mode, Calico staged policies) |
| New authenticator | Run it **alongside** the old one; move users over; remove the old one last |
| RBAC tightening | `kubectl auth can-i --as=...` against the new roles; audit log shows who uses what today |
| Secret encryption | New provider first, old provider (or `identity`) second, so reads keep working |
| Audit policy | Turn it on at `Metadata` everywhere, then refine |

### 1.1 Universal pre-flight (do this before ANY of the sections below)

- [ ] The change is tested in a non-production cluster that runs the same versions, CNI and add-ons as production.
- [ ] You know the **blast radius**: which namespaces, workloads, users and pipelines it touches.
- [ ] A **break-glass** admin path exists that does **not** depend on the thing you're changing, and you've tested it this quarter.
- [ ] A **rollback** is written down as exact commands, and you've run it in non-prod.
- [ ] Dashboards and alerts that would show breakage (5xx rates, pod restarts, API errors, policy drops) are open before you start.
- [ ] The change goes through your normal review: a PR, a second reviewer, a change window that isn't Friday evening.
- [ ] Owners of affected workloads know when it happens and how to report problems.
- [ ] You've recorded the "before" state (config dumps, `kubectl get ... -o yaml`) so you can diff later.

---

## 2. Authentication: humans and CI to the API server

Goal: every request to the API comes from a **known identity**, proven with a **short-lived credential**, issued by a system that enforces **MFA** and handles **offboarding**. Nothing anonymous, nothing static, nothing shared.

```mermaid
flowchart LR
    H["Humans"] -->|"SSO + MFA, short-lived JWT"| API["kube-apiserver"]
    CI["CI pipelines"] -->|"CI's own OIDC token or cloud IAM,<br/>no stored kubeconfig"| API
    W["Workloads"] -->|"bound service account token<br/>(section 3)"| API
    BG["Break-glass admin"] -->|"sealed credential,<br/>dual control, alert on use"| API
    X["Anonymous / static tokens /<br/>shared admin certs"] -.->|"rejected"| API
```

### 2.1 Before: inventory

- [ ] List **every way** the API server currently accepts credentials: client certificates (which CA?), static token file, OIDC flags or `AuthenticationConfiguration`, webhook, cloud IAM mapping, service account tokens.
  - Self-managed: inspect the `kube-apiserver` flags (`--client-ca-file`, `--token-auth-file`, `--oidc-*`, `--authentication-config`, `--anonymous-auth`, `--authentication-token-webhook-config-file`).
  - Managed: the provider's access configuration (for example cloud IAM to Kubernetes user mappings, local accounts on or off).
- [ ] List **who** uses each path today. Use the audit log (`user.username`, `user.groups`, `userAgent`, `sourceIPs`) over at least two weeks, so weekly jobs show up.
- [ ] Find **long-lived credentials**: kubeconfigs with embedded client certs or static tokens on laptops, in CI secrets, in Git repos, in images. Check the expiry of every client cert you find.
- [ ] Find certificates issued for **`system:masters`** (subject `O=system:masters`). They bypass RBAC and can't be revoked except by rotating the CA.
  ```bash
  # Decode the client cert inside a kubeconfig and show who it says you are
  kubectl config view --raw -o jsonpath='{.users[0].user.client-certificate-data}' \
    | base64 -d | openssl x509 -noout -subject -enddate
  ```
- [ ] List **non-human** callers: CI/CD, GitOps controllers running outside the cluster, monitoring, backup tools, scripts on bastion hosts.
- [ ] Check if anonymous access is on, and whether anything **relies** on it (load balancer health checks often do).
- [ ] Find RBAC bindings to `system:anonymous`, `system:unauthenticated`, and anything non-default bound to `system:authenticated`.

### 2.2 Design decisions (write them down)

- [ ] **Identity provider**: which IdP issues tokens for humans. MFA must be enforced **at the IdP** for this app.
- [ ] **Username claim**: a stable, unique claim. `email` is readable but can change (marriage, rename) and break bindings; `sub` is stable but opaque. Pick one deliberately.
- [ ] **Groups claim**: RBAC will bind to IdP groups, not people. Confirm the IdP actually puts groups in the token, and check the **group count limit** (some IdPs stop including groups above a threshold and send a reference instead, so the API server sees no groups at all).
- [ ] **Prefixes** for usernames and groups (`oidc:`) so an IdP value can never collide with built-in names like `system:masters`.
- [ ] **Token lifetime**: short (minutes to an hour), with refresh. This is your offboarding latency.
- [ ] **Audience**: a dedicated client ID / audience for Kubernetes, so tokens minted for other apps are rejected.
- [ ] **Claim validation rules** (if supported): e.g. `email_verified == true`, or a required group or tenant claim.
- [ ] **CI identity**: CI authenticates with its **own federated identity** (the CI platform's OIDC token, or a cloud role) and never with a stored admin kubeconfig. With structured authentication you can trust the CI provider as an extra JWT issuer, with claim rules that pin the repository and branch.
- [ ] **Anonymous**: off, or limited to `/livez`, `/readyz`, `/healthz`.
- [ ] **Break-glass**: exactly what it is (a sealed client cert or cloud role), who can unseal it (two people), where it's stored, and that **every use alerts**.
- [ ] **Network path**: the API server must reach the IdP's discovery and key (JWKS) endpoints. If it can't, logins fail. Decide what happens during an IdP outage (answer: break-glass).

### 2.3 Implement

- [ ] Configure the authenticator.
  - Self-managed: `AuthenticationConfiguration` (`--authentication-config`), example in the [hardening note §6.2](../kubernetes-hardening/#62-how-authentication-works). Older versions: `--oidc-issuer-url`, `--oidc-client-id`, `--oidc-username-claim`, `--oidc-groups-claim`, `--oidc-username-prefix`, `--oidc-groups-prefix`.
  - Managed: the provider's IdP or IAM integration. Prefer API-based access entries over ConfigMap-based user mapping where the provider offers both.
- [ ] Create RBAC bindings for the **IdP groups** (section 4) **before** you move anyone over, so people don't land with no access.
- [ ] Distribute a kubeconfig that holds **no secret**: it uses an `exec` credential plugin (an OIDC login plugin or the cloud CLI) that fetches a token at run time.
- [ ] Move users group by group; keep the old path working until each group confirms.
- [ ] Move CI to federated identity; delete the old CI kubeconfig secrets from the CI system.
- [ ] Turn off anonymous auth on the **API server** (`--anonymous-auth=false`, or path conditions) **and every kubelet** (`authentication.anonymous.enabled: false`, `authorization.mode: Webhook`).
- [ ] Remove static token files (`--token-auth-file`) and any remaining password-style auth.
- [ ] Remove RBAC bindings to `system:anonymous` / `system:unauthenticated`.
- [ ] Revoke the old paths: delete leftover user client certs where possible, and plan a **CA rotation** if `system:masters` certs leaked or can't be accounted for.
- [ ] Managed: remove the implicit "cluster creator is admin" grant if the provider has one, and disable local/static admin accounts if the provider lets you.

### 2.4 Verify

Run these from a machine **outside** the trusted path too, not just your laptop:

| Check | Command | Expected |
|---|---|---|
| Anonymous is refused | `curl -sk -o /dev/null -w '%{http_code}\n' https://API:6443/api/v1/namespaces` | `401` |
| Health checks still work (if allowed) | `curl -sk https://API:6443/readyz` | `ok` |
| SSO identity is what you expect | `kubectl auth whoami` | `oidc:you@example.com`, with your `oidc:` groups |
| Groups map to the right access | `kubectl auth can-i --list -n shop` | Only your role's permissions |
| A non-member has no access | `kubectl auth can-i get pods -n shop --as=oidc:someone@example.com --as-group=oidc:other-team` | `no` |
| Expired token is refused | Wait past the token lifetime without refreshing, or use an old token with `curl -H "Authorization: Bearer ..."` | `401`, then the plugin prompts a login |
| Offboarding works | Remove a test user from the IdP group | Access is gone within one token lifetime |
| Wrong audience is refused | Use a token from the same IdP issued for another app | `401` |
| Kubelet refuses anonymous | `curl -sk https://NODE_IP:10250/pods` | `401` |
| Kubelet read-only port is closed | `curl -s --max-time 3 http://NODE_IP:10255/pods` | Connection refused / timeout |
| Static token file is gone | Inspect API server flags (self-managed) | No `--token-auth-file` |
| CI uses federation | Look at a CI run's audit events | The CI identity, not a human or an admin cert |
| Break-glass works | Use it in non-prod (and quarterly in prod, as a drill) | Access works **and** the alert fires |
| Failures are visible | Search the audit log for `responseStatus.code` 401 | Your test failures above are there |

### 2.5 Rollback and break-glass

- [ ] Rollback for the authenticator: revert the API server config / provider setting to the previous version (keep the old config file next to the new one). On self-managed clusters, an API server that can't load its auth config won't start: test the file on one control plane node first.
- [ ] If SSO is down or misconfigured: use the break-glass credential, fix the config, then **rotate** the break-glass credential afterwards.
- [ ] Never "roll back" by turning anonymous auth back on or creating a static token.

### 2.6 Operate

- [ ] Alert on: any request as `system:anonymous`; any use of the break-glass identity; bursts of 401s from one source; admin access at unusual times or from unusual networks.
- [ ] Review IdP group membership for cluster-admin-level groups monthly.
- [ ] Re-run the inventory (2.1) quarterly: new kubeconfigs, new static credentials, new certs.
- [ ] Track client cert and CA expiry dates (an expired CA is an outage).
- [ ] Watch the IdP's signing key rotation; the API server picks up new keys automatically from the discovery endpoint, as long as it can reach it.

### 2.7 Failure modes seen in practice

| Symptom | Likely cause |
|---|---|
| Everyone gets `401` after the change | API server can't reach the IdP's discovery/JWKS URL; wrong issuer URL (trailing slash matters); wrong audience/client ID |
| Login works but everyone gets `403` | Groups claim missing or named differently; prefix not applied in RoleBindings; IdP group-count limit dropped the groups |
| Some users lose access after a rename | Username claim is `email` and the email changed |
| Random `401`s around token expiry | Clock skew on clients or the control plane |
| An IdP group grants unexpected power | No prefix, and the group name matched a Kubernetes built-in |
| CI breaks at night | It was using a human's kubeconfig or a token that expired |

---

## 3. Workload identity and service account tokens

Goal: each workload has **its own** identity with exactly the access it needs; workloads that don't call the API have **no token at all**; cloud access uses **workload identity**, never node credentials or static keys.

### Before

- [ ] List pods that mount a service account token (`automountServiceAccountToken` not `false`) and whether their service account has any RBAC bindings. A mounted token with no bindings is pure risk with no use.
- [ ] List pods running as the namespace's `default` service account.
- [ ] Find legacy token Secrets (`type: kubernetes.io/service-account-token`) and who uses them (usually external systems).
- [ ] List workloads that use cloud APIs and **how** they get credentials (node role, static keys in Secrets, workload identity).

### Implement

- [ ] Set `automountServiceAccountToken: false` on the `default` service account in every namespace, and on any pod that doesn't call the API.
- [ ] One service account per workload that needs the API, with a dedicated minimal Role (section 4).
- [ ] Replace legacy token Secrets. External systems should use their own federated identity, or a short-lived token from the TokenRequest API (`kubectl create token SA --duration=...`) rotated automatically.
- [ ] Move cloud access to workload identity (per service account cloud role). Remove static cloud keys from Secrets.
- [ ] Block pods from the cloud metadata service (network policy egress `except 169.254.0.0/16`, IMDSv2 hop limit 1 on AWS, the equivalent elsewhere).
- [ ] Keep the node's own cloud role minimal, because a node compromise gets it.

### Verify

- [ ] From inside a pod that shouldn't have one: `ls /var/run/secrets/kubernetes.io/serviceaccount/` → no such directory.
- [ ] `kubectl auth can-i --list --as=system:serviceaccount:NS:SA -n NS` → only the intended verbs.
- [ ] From inside a pod: `curl -s --max-time 3 http://169.254.169.254/` → timeout.
- [ ] Cloud calls from the workload show its **own** role in the cloud audit log, not the node role.
- [ ] Delete a pod and retry with its old token → `401` (bound tokens die with the pod).

### Rollback

- [ ] Remove `automountServiceAccountToken: false` from the specific workload that broke (not cluster-wide), then give it a proper service account.

### Operate

- [ ] Alert on API calls from a service account it has never made before, and on 403 bursts from service accounts.
- [ ] Monthly: service accounts with no pods (delete), tokens in Secrets (should be zero).

---

## 4. Authorization (RBAC)

Goal: every identity has the **least privilege** for its job, granted through **groups**, scoped to **namespaces**, with no hidden admin permissions.

### Before

- [ ] Export all bindings: `kubectl get clusterrolebindings,rolebindings -A -o yaml > rbac-before.yaml`.
- [ ] List everything bound to `cluster-admin` and to any role with `*` in verbs or resources.
- [ ] Define **personas** and what each needs, per namespace: platform admin, SRE on-call, developer (own namespaces), read-only auditor, CI deployer per namespace, each controller.
- [ ] From the audit log, collect what each identity actually **uses** (verbs and resources). Real usage beats guesses.

### Implement

- [ ] Write one ClusterRole per persona (reusable) and bind it with **RoleBindings per namespace**. Use ClusterRoleBindings only for truly cluster-wide jobs.
- [ ] Bind **groups**, not individual users.
- [ ] No wildcards (`*`) in production roles except for a tiny, audited admin group.
- [ ] Check every role against the dangerous-permissions list in the [hardening note §6.5](../kubernetes-hardening/#65-rbac): `secrets` read, `pods/exec`, `pods` create, `nodes/proxy`, `escalate`, `bind`, `impersonate`, `serviceaccounts/token`, CSR approval, webhook configurations, `persistentvolumes` create.
- [ ] Remember that **creating workloads implies reading every Secret in the namespace** (by mounting it). Don't give developers create rights in namespaces that hold secrets they shouldn't see.
- [ ] Watch for **aggregated ClusterRoles**: a CRD's install can label its role to aggregate into the built-in `admin`/`edit`/`view` roles, silently extending them.
- [ ] Keep `--authorization-mode` free of `AlwaysAllow`; include `Node` and enable `NodeRestriction` admission (self-managed).
- [ ] Remove bindings to `system:anonymous` / `system:unauthenticated`; minimize anything bound to `system:authenticated`.

### Verify

- [ ] For each persona: `kubectl auth can-i --list -n NS --as=... --as-group=...` matches the design.
- [ ] Negative tests per persona: `kubectl auth can-i get secrets -n NS --as=...` → `no` where intended; `create pods/exec` → `no` for read-only personas.
- [ ] Reverse lookups with an RBAC tool: "who can read secrets in `payments`?", "who can exec into pods cluster-wide?". The answer is a short, known list.
- [ ] Diff `rbac-before.yaml` against the new state; every removed permission has a reason.

### Rollback

- [ ] Re-apply the specific removed binding from `rbac-before.yaml` for the identity that broke. Never re-grant `cluster-admin` as a quick fix.

### Operate

- [ ] Alert on any create/update/delete of `clusterroles`, `clusterrolebindings`, and bindings that reference `cluster-admin`.
- [ ] Review bindings monthly and whenever someone changes team or leaves.
- [ ] RBAC lives in Git and is applied by pipeline; manual changes show up as drift.

---

## 5. Pod security

Goal: every namespace enforces at least **baseline**, application namespaces enforce **restricted**, and the few exceptions are named, justified and isolated.

### Before

- [ ] Dry-run every namespace against `restricted` and `baseline`. The API server evaluates existing pods and prints warnings without changing anything:
  ```bash
  for ns in $(kubectl get ns -o jsonpath='{.items[*].metadata.name}'); do
    echo "== $ns"
    kubectl label --dry-run=server --overwrite ns "$ns" pod-security.kubernetes.io/enforce=restricted
  done
  ```
- [ ] List workloads that genuinely need privileges (CNI, CSI drivers, log/metrics agents, node-level security tools) and the namespaces they live in. These usually need `privileged` and should be **alone** in their namespaces.
- [ ] Decide which extra rules you need beyond PSA (read-only root FS, allowed registries, no `:latest`, required resource limits) and which engine enforces them.

### Implement

- [ ] Label every namespace with `audit` and `warn` at the target level first. Leave it a week; read the audit annotations and the warnings in CI logs.
- [ ] Fix workloads: non-root image with numeric `USER`, `runAsNonRoot`, `allowPrivilegeEscalation: false`, `capabilities.drop: ["ALL"]`, `seccompProfile: RuntimeDefault`, `readOnlyRootFilesystem: true` plus `emptyDir` for scratch.
- [ ] Switch `enforce` on namespace by namespace, starting with the least critical.
- [ ] **Pin** `enforce-version` (e.g. `v1.37`) so a cluster upgrade can't change what's allowed without you noticing; bump it deliberately.
- [ ] Set a **cluster default** for new namespaces (self-managed: the `PodSecurity` admission configuration, default `baseline`; managed or GitOps: a namespace template), so new namespaces aren't created wide open.
- [ ] Turn on kubelet `seccompDefault: true` so even pods that forget get `RuntimeDefault`.
- [ ] Add policy-engine rules for what PSA can't express; start them in audit mode too.
- [ ] Consider `hostUsers: false` (user namespaces) for workloads that support it, and a sandbox `RuntimeClass` for untrusted code.

### Verify

- [ ] A privileged pod is rejected in an app namespace:
  ```bash
  kubectl run psa-test -n shop --image=busybox --restart=Never \
    --overrides='{"spec":{"containers":[{"name":"t","image":"busybox","securityContext":{"privileged":true}}]}}'
  # expect: Error ... violates PodSecurity "restricted:v1.37": privileged ...
  ```
- [ ] A `hostPath` pod and a `hostNetwork` pod are rejected the same way.
- [ ] Every namespace has an `enforce` label: `kubectl get ns -L pod-security.kubernetes.io/enforce` shows no empty values except deliberate ones.
- [ ] A Deployment that violates policy produces a **warning at apply time** in CI, not a silent ReplicaSet failure later.

### Rollback

- [ ] Change the namespace's `enforce` label back to the previous level (`kubectl label --overwrite ns NS pod-security.kubernetes.io/enforce=baseline`). Running pods are never evicted by this; only new pods are checked.

### Operate

- [ ] Alert on namespace label changes that lower or remove `enforce`, and on changes to admission configuration.
- [ ] Alert on new privileged pods anywhere.
- [ ] Review the exception list quarterly.

---

## 6. Network policies

Goal: every application namespace is **default-deny in both directions**, with explicit allows for each real dependency, and pods can't reach the cloud metadata service or the control plane except where needed.

```mermaid
flowchart LR
    A["Flow logs:<br/>who talks to whom today"] --> B["Write allow policies<br/>per real dependency"]
    B --> C["Audit or staged mode<br/>(if the CNI supports it)"]
    C --> D["Default-deny one namespace,<br/>low-risk first"]
    D --> E["Test: allowed works,<br/>blocked fails"]
    E --> F["Watch drops,<br/>then the next namespace"]
```

### Before

- [ ] Confirm the CNI **enforces** NetworkPolicy and that enforcement is switched on (some CNIs need a flag or add-on). A policy on a non-enforcing CNI silently does nothing.
- [ ] Turn on **flow visibility** (CNI flow logs, Hubble, VPC flow logs) and collect at least a week of real traffic per namespace, including weekly and monthly jobs.
- [ ] Map every dependency, especially the ones people forget:
  - [ ] DNS (cluster DNS pods, UDP **and** TCP 53)
  - [ ] Ingress controller / load balancer → backends
  - [ ] **API server → admission webhook pods** (if webhook pods are blocked, every write that triggers the webhook fails, cluster-wide)
  - [ ] API server → metrics servers, aggregated APIs
  - [ ] Pods that call the **API server** (operators, controllers). Managed control plane IPs can change: allow the CIDR they live in, never a single `/32`
  - [ ] Monitoring scraping (metrics ports from the monitoring namespace)
  - [ ] Log shipping, tracing collectors
  - [ ] Databases, caches, queues, and anything outside the cluster
  - [ ] Cloud services (object storage, registries) and the internet, if needed
- [ ] Label hygiene: workloads have stable, meaningful labels (`app`, `component`); namespaces can be selected by `kubernetes.io/metadata.name` (set automatically) or your own labels.
- [ ] Decide how cluster-wide rules are handled (e.g. "nobody reaches the metadata IP"): a cluster-scoped policy CRD from your CNI or platform, or a copy in every namespace.

### Implement

- [ ] Write allow policies **first**, then the default-deny. Apply them together per namespace.
- [ ] Per namespace: default-deny (`podSelector: {}`, `policyTypes: ["Ingress","Egress"]`), allow DNS, then one policy per real dependency. Templates are in the [hardening note §5.3](../kubernetes-hardening/#53-network-policies-from-first-principles).
- [ ] Remember both sides: an egress allow in the caller's namespace **and** an ingress allow in the callee's.
- [ ] Use correct field names (`policyTypes`, plural) and validate with `kubectl apply --dry-run=server`.
- [ ] Watch the AND/OR selector trap: one peer with `namespaceSelector` **and** `podSelector` is AND; two list items are OR.
- [ ] Block `169.254.0.0/16` (metadata) and private ranges in internet egress rules.
- [ ] Leave `kube-system` for last, and be careful: it holds DNS, the CNI and other components that talk to the control plane and nodes.
- [ ] Roll out one namespace at a time, lowest risk first, during working hours.
- [ ] Right after switching a namespace to enforced, **restart long-lived consumers** (message queue workers, connection-pooled clients). Depending on the CNI, connections opened before the change can hang silently instead of failing cleanly.

### Verify

Test from a throwaway pod with the **same labels** as the workload, so the same policies apply:

```bash
kubectl run np-test -n shop --rm -it --image=nicolaka/netshoot --labels=app=web -- bash
# inside:
nc -zv -w 3 orders 8080                 # allowed: should connect
nc -zv -w 3 postgres.data 5432          # not allowed: should time out
nslookup kubernetes.default             # DNS: should resolve
curl -s --max-time 3 http://169.254.169.254/   # metadata: should time out
curl -s --max-time 5 https://example.com       # internet: per your policy
```

- [ ] Every allowed path works; every path that should be blocked times out.
- [ ] Admission webhooks still respond (create a test object that triggers each webhook).
- [ ] Monitoring still scrapes the namespace (no gaps in dashboards).
- [ ] CNI drop counters / flow logs show drops only where you expect them.

### Rollback

- [ ] Delete the namespace's default-deny policy: one object, instant effect, everything goes back to allow-all for that namespace while you fix the missing allow. Keep the exact command in the runbook:
  ```bash
  kubectl delete networkpolicy default-deny-all -n shop
  ```

### Operate

- [ ] Alert on spikes in policy drops per namespace (a new dependency nobody declared, or an attack).
- [ ] Policies live next to the app's manifests, so a new dependency ships with its policy in the same PR.
- [ ] Alert on deletion of any default-deny policy.
- [ ] Quarterly: diff observed flows against policies; remove allows nobody uses.

Deep dives on how enforcement works and how CNIs differ: [Network Policies, eBPF and Cilium](../kubernetes-network-policies/), [Network Policies on EKS](../eks-network-policies/).

---

## 7. Secrets and encryption at rest

Goal: Secrets are encrypted in etcd with a key held in a **KMS**; only the workloads and people that need a Secret can read it; nothing secret lives in images, Git or environment dumps.

### Before

- [ ] Check whether encryption at rest is on today, and with which provider.
- [ ] List who can `get`/`list`/`watch` Secrets per namespace (`kubectl auth can-i` reverse lookups), and who can create pods there (which implies Secret access).
- [ ] Scan Git repos, Helm values, images and CI variables for secrets.
- [ ] Decide on the KMS key: dedicated to this cluster, rotation enabled, key policy allowing **only** the control plane to use it, and **deletion protection**. Deleting this key makes every Secret (and every etcd backup) unreadable forever.

### Implement

- [ ] Self-managed: `EncryptionConfiguration` with the `kms` v2 provider first and `identity` second; set `--encryption-provider-config`; restart API servers one by one.
- [ ] Managed: enable "encrypt Secrets with a customer-managed KMS key" on the cluster.
- [ ] Re-encrypt existing Secrets: `kubectl get secrets -A -o json | kubectl replace -f -`.
- [ ] Remove `identity` from the provider list after the rewrite (self-managed).
- [ ] Tighten RBAC on `secrets` (section 4).
- [ ] Prefer mounting Secrets as files over environment variables.
- [ ] Consider an external secrets manager as the source of truth, synced into the cluster, so rotation and access logs live in one place.
- [ ] Encrypt etcd backups and restrict who can read them.

### Verify

- [ ] Self-managed: read a Secret straight from etcd; the value starts with `k8s:enc:kms:v2:`, not readable text.
  ```bash
  ETCDCTL_API=3 etcdctl --cacert=... --cert=... --key=... \
    get /registry/secrets/shop/my-secret | hexdump -C | head
  ```
- [ ] Managed: the cluster's encryption setting shows your key; the KMS audit log shows decrypt calls from the control plane.
- [ ] A persona without Secret access gets `403` on `kubectl get secret -n NS NAME`.
- [ ] Secret scanning of repos and images comes back clean (or with tracked, rotated findings).

### Rollback

- [ ] Self-managed: put the previous provider back **first** in the list, keep the KMS provider second so already-encrypted data can still be read, restart, and rewrite Secrets again. Never remove a provider that existing data is encrypted with.

### Operate

- [ ] Alert on KMS key disable/delete attempts and on KMS errors from the API server (if the KMS is unreachable, Secrets can't be read).
- [ ] Rotate application secrets on a schedule and after any exposure.
- [ ] Alert on bulk `list secrets` calls from unusual identities.

---

## 8. Control plane, etcd, kubelets and nodes

Goal: the control plane is reachable only from where it must be, every component talks TLS with authentication, and nodes give an attacker as little as possible.

### Before

- [ ] Map who needs the API endpoint: admins (via VPN/bastion/SSO proxy), CI, nodes, external controllers.
- [ ] Run a CIS benchmark scan (`kube-bench`) to get a baseline of findings.

### Implement

API server and control plane (**Managed**: most of this is the provider's; you own the endpoint access settings and logging):

- [ ] API endpoint private, or public with a strict CIDR allowlist; never `0.0.0.0/0`.
- [ ] `--tls-min-version=VersionTLS12` (or 1.3) on all components.
- [ ] `--authorization-mode` includes `Node,RBAC`; `NodeRestriction` admission on; `--profiling=false`.
- [ ] Scheduler and controller manager bound to `127.0.0.1` (`--bind-address`).
- [ ] etcd: client and peer mTLS, **its own CA**, firewall allowing only API servers (2379) and peers (2380), dedicated nodes, encrypted and access-controlled backups, tested restores.

Kubelets:

- [ ] `authentication.anonymous.enabled: false`, `authentication.webhook.enabled: true`, `authorization.mode: Webhook`.
- [ ] `readOnlyPort: 0`.
- [ ] `rotateCertificates: true`, `serverTLSBootstrap: true` (serving certs signed by the cluster, not self-signed).
- [ ] `seccompDefault: true`, `podPidsLimit` set, `systemReserved`/`kubeReserved` set.
- [ ] Port 10250 reachable only from the control plane (and monitoring that needs it).

Nodes:

- [ ] Minimal, hardened OS image; patched on a schedule; replaced rather than patched in place where possible.
- [ ] No SSH from the internet; prefer a session manager with logging.
- [ ] Cloud metadata: IMDSv2 required, hop limit 1 (AWS) or the provider's equivalent.
- [ ] Node cloud role minimal.
- [ ] kubeconfig and credential files readable by root only (`600`).
- [ ] Nodes in their own subnets; security groups/firewalls allow only required ports (6443 out to the API, 10250 in from the control plane, NodePorts only if used).

### Verify

- [ ] From the internet: `curl -sk --max-time 5 https://API:6443/version` → timeout (private) or `401`/`403` from a non-allowlisted IP.
- [ ] From a pod: `curl -sk --max-time 3 https://NODE_IP:10250/pods` → `401`; port `10255` closed.
- [ ] `kube-bench` run: no FAIL on control plane / node sections you own, or each one documented.
- [ ] etcd: a client without the etcd CA's cert can't connect.

### Rollback

- [ ] Endpoint allowlists: keep the previous CIDR list in the change so it can be restored; test that the break-glass path is inside the allowlist **before** tightening it.

### Operate

- [ ] Re-run `kube-bench` after every upgrade and monthly.
- [ ] Alert on changes to endpoint access settings and node security groups.
- [ ] Test an etcd restore at least quarterly (self-managed).

---

## 9. Supply chain and admission policy

Goal: only images you built (or explicitly approved), scanned and signed can run, referenced by digest.

### Before

- [ ] List every registry images are pulled from today (`kubectl get pods -A -o jsonpath='{..image}' | tr ' ' '\n' | sort -u`).
- [ ] Decide the allowed registries, the scanner, the severity gate (e.g. block critical with a fix available), and the signing tool and key management.

### Implement

- [ ] Mirror third-party images into your own registry; pin base images by digest.
- [ ] CI: build → scan → sign → generate SBOM/provenance → push; fail the build on the gate.
- [ ] Registry: continuous rescanning, immutable tags, restricted push rights (CI only).
- [ ] Admission policy (policy engine or `ValidatingAdmissionPolicy`): allowed registries only, no `:latest`, signature verified against your key, digest required. Audit mode first, then enforce.
- [ ] Exempt system namespaces deliberately and narrowly, not by default.

### Verify

- [ ] An unsigned image from an allowed registry is rejected.
- [ ] An image from a non-allowed registry is rejected.
- [ ] A signed, compliant image deploys.
- [ ] `kubectl get pods -A -o jsonpath='{..image}'` shows only allowed registries.

### Rollback

- [ ] Switch the policy back to audit mode (one field), not delete it, so you keep visibility.

### Operate

- [ ] Alert on admission denials in production namespaces (someone is trying to deploy something non-compliant) and on policy changes.
- [ ] Rebuild images when base images get security fixes; track time-to-patch.

---

## 10. Audit logging and detection

Goal: every security-relevant API action is recorded, shipped off-cluster to append-only storage, kept for as long as compliance requires, and **watched**.

### Before

- [ ] Retention requirement (compliance often sets this), storage cost estimate (audit logs are large: start at `Metadata` and measure).
- [ ] Where logs go (SIEM / log platform) and who triages alerts (an on-call rotation, not "the security channel").

### Implement

- [ ] Self-managed: audit policy file + `--audit-policy-file`, `--audit-log-path`, rotation flags, or the webhook backend. Managed: enable control plane audit (and authenticator) logs.
- [ ] Policy: Secrets/ConfigMaps/token requests at `Metadata` **first**, noise at `None`, security-critical writes at `RequestResponse`, catch-all `Metadata` **last**, `omitStages: ["RequestReceived"]`. Example in the [hardening note §7.2](../kubernetes-hardening/#72-kubernetes-audit-logs).
- [ ] Node and container logs: agent DaemonSet; also forward journald (kubelet, runtime).
- [ ] Transport TLS 1.2+; forwarder credentials **append-only**; local buffering; storage immutable/WORM where required.
- [ ] Logs carry pod, namespace, node and service account, not just IPs.
- [ ] Detections, each with a runbook:
  - [ ] anonymous requests
  - [ ] break-glass identity used
  - [ ] RBAC changes (cluster roles, bindings, anything referencing `cluster-admin`)
  - [ ] `pods/exec` / `attach` in production namespaces
  - [ ] privileged / `hostPath` / host-namespace pods created
  - [ ] pod created with a pod or node IP as source
  - [ ] 403 bursts from one identity
  - [ ] CronJob created or changed outside the deploy pipeline
  - [ ] admission webhook or PSA label changes
  - [ ] resource spikes against baseline (cryptomining)
  - [ ] the log pipeline itself going quiet, and log volumes filling up

### Verify

- [ ] Make a test change (create and delete a RoleBinding) and find its event in the external store, with the right user, verb and source IP.
- [ ] Read a Secret and confirm the audit event has **no** value in it.
- [ ] Trigger each detection in non-prod and confirm the alert reaches on-call.
- [ ] Stop the log forwarder on one node: the pipeline-health alert fires, and logs catch up after restart.

### Rollback

- [ ] If volume or API server latency becomes a problem, lower levels for the noisiest rules (never remove the catch-all or the Secrets rule).

### Operate

- [ ] Weekly: review alert quality (false positives get tuned, not muted).
- [ ] Quarterly: re-check the policy covers new CRDs and new resource types.

---

## 11. Upgrades and periodic review

| Cadence | Check |
|---|---|
| Daily | Triage security alerts; review admission denials in production |
| Weekly | New critical CVEs in running images and in cluster components; patch plan |
| Monthly | RBAC diff and cluster-admin membership; unused service accounts and namespaces; `kube-bench`; IdP group membership for admin groups |
| Quarterly | Break-glass drill; etcd restore test; network flows vs policies; PSA exception list; audit policy coverage; full inventory from section 2.1 |
| Each Kubernetes release | Stay inside the supported window (each minor gets ~14 months); re-run every **Verify** section above after upgrading; bump the pinned PSA version deliberately |
| Yearly | External penetration test; review this checklist against the current Kubernetes security docs and CIS benchmark |

Remove what you don't use: old add-ons, abandoned namespaces, stale service accounts and bindings, unused images. Unused things don't get patched.

---

## 12. Verification cheatsheet

```bash
# --- Identity and access ---
kubectl auth whoami
kubectl auth can-i --list -n NS
kubectl auth can-i VERB RESOURCE -n NS --as=USER --as-group=GROUP
kubectl auth can-i --list -n NS --as=system:serviceaccount:NS:SA
kubectl get clusterrolebindings -o wide | grep -E 'cluster-admin|system:(anonymous|unauthenticated|authenticated)'

# --- Anonymous / exposure (run from outside too) ---
curl -sk -o /dev/null -w '%{http_code}\n' https://API:6443/api/v1/namespaces   # 401
curl -sk https://NODE_IP:10250/pods                                              # 401
curl -s --max-time 3 http://NODE_IP:10255/pods                                   # refused

# --- Pod security ---
kubectl get ns -L pod-security.kubernetes.io/enforce
kubectl label --dry-run=server --overwrite ns NS pod-security.kubernetes.io/enforce=restricted
kubectl get pods -A -o jsonpath='{range .items[?(@.spec.hostNetwork==true)]}{.metadata.namespace}/{.metadata.name}{"\n"}{end}'

# --- Tokens ---
kubectl get secrets -A --field-selector type=kubernetes.io/service-account-token
kubectl get sa -A -o custom-columns=NS:.metadata.namespace,NAME:.metadata.name,AUTOMOUNT:.automountServiceAccountToken   # <none> = token mounted

# --- Network policy ---
kubectl get networkpolicy -A
kubectl run np-test -n NS --rm -it --image=nicolaka/netshoot --labels=app=APP -- bash

# --- Images ---
kubectl get pods -A -o jsonpath='{..image}' | tr ' ' '\n' | sort -u

# --- Benchmark ---
kube-bench run --targets node,policies     # plus master,etcd on self-managed control planes
```
