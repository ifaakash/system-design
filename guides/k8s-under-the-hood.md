# Secondary track — K8s under the hood

You're already exploring Kubernetes. This track points that curiosity at **mechanisms**, tied to whatever the primary phase is teaching. It's not a second project: it's 1–2 small experiments per phase, using a throwaway single-node cluster (`k3d`/`kind` on the Mac, or K3s on the Pi).

Same method: **draw how you think it works → predict → observe → red-pen.**

---

## Phase 1 — How a Service becomes packets

*Pairs with:* DNS, NAT, firewalls in Project 01.

- **Draw first:** a client pod calls `http://my-svc:80`. Draw every step from the DNS lookup to a packet arriving at a backend pod IP. Where does the ClusterIP "live"?
- **Experiments:**
  1. `kubectl exec` into a pod and `cat /etc/resolv.conf`. What are `search` and `ndots:5` doing? Run `dig my-svc` vs `dig my-svc.default.svc.cluster.local.` and count the queries in CoreDNS logs.
  2. On the node: `iptables-save | grep <svc>` (or `nft list ruleset`). Find the DNAT rule that turns the ClusterIP into a pod IP. How does it load-balance across 3 replicas?
  3. Scale to 0 replicas and curl the Service. Compare the symptom with Project 01's "drop vs reject".
- **Red-pen question:** Does any process listen on the ClusterIP? (Check with `ss -tlnp`.)
- **Note:** `concepts/k8s-service-routing.md`

## Phase 2 — A pod is namespaces + cgroups

*Pairs with:* the hand-built container in Phase 2.

- **Draw first:** two containers in one pod. Which namespaces do they share? What's the `pause` container for?
- **Experiments:**
  1. Find a pod's processes on the node. `ls -l /proc/<pid>/ns/` for both containers: which namespace IDs match?
  2. `nsenter -t <pid> -n ip addr`. That's the pod's network namespace. Compare with your hand-built container.
  3. Set `resources.limits.memory: 64Mi`, then find it in `/sys/fs/cgroup/...`. Exceed it. Compare `kubectl describe` (OOMKilled) with `dmesg`.
  4. Liveness probe vs readiness probe on a slow-starting app: predict which pods get traffic and which get restarted.
- **Red-pen question:** What's the difference between what Kubernetes calls a "restart" and what systemd calls a restart?
- **Note:** `concepts/what-a-pod-is.md`

## Phase 3 — Controllers, reconcile loops, etcd

*Pairs with:* state, consistency and failure in Phase 3.

- **Draw first:** you `kubectl apply` a Deployment with 3 replicas. Draw every component that acts, in order, until 3 containers run.
- **Experiments:**
  1. `kubectl get events -w` + `kubectl apply`: map events to your drawing (Deployment → ReplicaSet → Pods → scheduler → kubelet).
  2. Delete a pod and watch who notices and how fast. Then, on a `kind` cluster, move the kube-controller-manager static pod manifest out of `/etc/kubernetes/manifests` on the control-plane node (K3s bundles it into one process, so use kind here). Delete a pod again. What changes, and what *doesn't*?
  3. Write a 30-line "controller" yourself: a script that watches a ConfigMap and reconciles a file on disk. Feel the reconcile loop.
  4. Read the K3s datastore docs. Why is SQLite fine for one server, and what does etcd's Raft add for HA? Tie it to Phase 3's replication experiments.
- **Red-pen question:** Is Kubernetes event-driven or level-triggered? Why does that distinction matter for failure recovery?
- **Note:** `concepts/reconcile-loops.md`

## Phase 4 — Primary track

From Phase 4, K8s is the primary project ([ROADMAP Phase 4](../ROADMAP.md#phase-4--platform-weeks-1619)). The internals you learned here are why it shouldn't feel like magic. The secondary slot switches to AI fundamentals.
