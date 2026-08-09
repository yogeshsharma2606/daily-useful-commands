# Kubernetes Commands for Production Troubleshooting

## 1) Verify current cluster context and namespace
**Scenario:** Before any production action, you must confirm you are targeting the correct cluster/namespace.

```bash
kubectl config current-context
kubectl config view --minify | rg namespace
```

**Notes:** Run this first during every incident.

## 2) List all workloads health in namespace
**Scenario:** You need a quick snapshot of deployments, statefulsets, daemonsets, and pods.

```bash
kubectl get deploy,sts,ds,pods -n <namespace>
```

**Notes:** Helps spot mismatch between desired and ready replicas.

## 3) Watch pods live during incident
**Scenario:** Pods keep restarting or changing states and you need real-time updates.

```bash
kubectl get pods -n <namespace> -w
```

**Notes:** Keep this running in a dedicated terminal.

## 4) Describe pod for scheduling and crash clues
**Scenario:** Pod is Pending, CrashLoopBackOff, or ImagePullBackOff.

```bash
kubectl describe pod <pod_name> -n <namespace>
```

**Notes:** Read `Events` at the bottom first.

## 5) View current and previous container logs
**Scenario:** Container restarts hide old logs and you need both current and prior crash output.

```bash
kubectl logs <pod_name> -n <namespace>
kubectl logs <pod_name> -n <namespace> --previous
```

**Notes:** Add `-c <container_name>` for multi-container pods.

## 6) Stream logs from all pods of a deployment
**Scenario:** Issue is spread across replicas and one pod log is not enough.

```bash
kubectl logs deploy/<deployment_name> -n <namespace> --all-containers=true -f
```

**Notes:** Useful for rollout-time debugging.

## 7) Check recent namespace events in order
**Scenario:** You suspect image pull failures, probe failures, or scheduling issues.

```bash
kubectl get events -n <namespace> --sort-by=.metadata.creationTimestamp
```

**Notes:** Correlate event timestamps with alert times.

## 8) Restart deployment safely
**Scenario:** Config/secret changed or app needs a controlled recycle.

```bash
kubectl rollout restart deployment/<deployment_name> -n <namespace>
```

**Notes:** Prefer this over deleting pods manually.

## 9) Track rollout status and detect stalls
**Scenario:** New rollout may be stuck due to failing readiness or crash loops.

```bash
kubectl rollout status deployment/<deployment_name> -n <namespace>
```

**Notes:** If timed out, inspect new ReplicaSet and pods.

## 10) Check rollout history and revisions
**Scenario:** You need to identify when a bad release entered production.

```bash
kubectl rollout history deployment/<deployment_name> -n <namespace>
```

**Notes:** Pair with `kubectl describe deployment` for image/tag details.

## 11) Roll back a bad deployment
**Scenario:** New release is breaking production and rollback is the fastest recovery.

```bash
kubectl rollout undo deployment/<deployment_name> -n <namespace>
```

**Notes:** Add `--to-revision=<n>` to target a specific revision.

## 12) Confirm deployment image/probes/resources
**Scenario:** Behavior differs from expected manifest; validate actual runtime spec.

```bash
kubectl get deployment <deployment_name> -n <namespace> -o yaml
```

**Notes:** Check `image`, `env`, `resources`, `readinessProbe`, `livenessProbe`.

## 13) Find pods by node to isolate node-specific issues
**Scenario:** Errors appear only on one node (network/CNI/disk problems).

```bash
kubectl get pods -n <namespace> -o wide
```

**Notes:** Compare failing pod node vs healthy pod nodes.

## 14) Inspect node pressure and taints
**Scenario:** Pods are unschedulable or frequently evicted.

```bash
kubectl describe node <node_name>
```

**Notes:** Look for `MemoryPressure`, `DiskPressure`, and taints.

## 15) Check cluster node status quickly
**Scenario:** Broad outage suspected at infrastructure layer.

```bash
kubectl get nodes
```

**Notes:** Any `NotReady` nodes are immediate red flags.

## 16) Check resource usage (pods/nodes)
**Scenario:** Latency spikes or OOMs suggest CPU/memory starvation.

```bash
kubectl top pods -n <namespace>
kubectl top nodes
```

**Notes:** Requires metrics-server.

## 17) Investigate OOMKilled and restart counts
**Scenario:** Service is unstable and likely memory constrained.

```bash
kubectl get pod <pod_name> -n <namespace> -o jsonpath="{.status.containerStatuses[*].lastState.terminated.reason}{'\n'}{.status.containerStatuses[*].restartCount}{'\n'}"
```

**Notes:** Look for `OOMKilled` and rapidly increasing restart counts.

## 18) Verify service endpoints
**Scenario:** Service exists but traffic fails due to no backing endpoints.

```bash
kubectl get svc,endpoints -n <namespace>
```

**Notes:** Empty endpoints usually mean label selector mismatch or no ready pods.

## 19) Test service DNS/connectivity from inside cluster
**Scenario:** App cannot reach another internal service.

```bash
kubectl run debug-shell -it --rm --image=busybox --restart=Never -- sh
```

**Notes:** Inside shell, test with `nslookup` or `wget`.

## 20) Port-forward service for local debugging
**Scenario:** You need direct access to internal service from local machine.

```bash
kubectl port-forward svc/<service_name> 8080:80 -n <namespace>
```

**Notes:** Great for API/manual verification during incidents.

## 21) Inspect ingress for routing or TLS issues
**Scenario:** External traffic fails but pods/services look healthy.

```bash
kubectl get ingress -n <namespace>
kubectl describe ingress <ingress_name> -n <namespace>
```

**Notes:** Check host/path rules, backend service names, and TLS secret references.

## 22) Validate configmaps and secrets mounted values
**Scenario:** App behavior changed after config update.

```bash
kubectl get configmap <configmap_name> -n <namespace> -o yaml
kubectl get secret <secret_name> -n <namespace> -o yaml
```

**Notes:** Secret values are base64-encoded.

## 23) Execute commands inside running pod
**Scenario:** You need to inspect local files, env, or app state in production pod.

```bash
kubectl exec -it <pod_name> -n <namespace> -- sh
```

**Notes:** Use `-- bash` if bash exists.

## 24) Force delete stuck terminating pod (last resort)
**Scenario:** Pod stays in `Terminating` and blocks recovery actions.

```bash
kubectl delete pod <pod_name> -n <namespace> --grace-period=0 --force
```

**Notes:** Use cautiously; understand side effects first.

## 25) Remove stuck finalizers on resource (last resort)
**Scenario:** Resource is stuck in `Terminating` due to orphaned finalizer.

```bash
kubectl patch <resource_type> <resource_name> -n <namespace> -p '{"metadata":{"finalizers":[]}}' --type=merge
```

**Notes:** Use only when you understand cleanup implications.
