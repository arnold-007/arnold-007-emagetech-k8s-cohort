# Assignment 06 — Nnanna Arnold Muoneke

**GitHub username:** arnold-007
**Date completed:** 2026-12-17

## 1. Answers to the 10 questions

**Q1 — spec vs status + defaulting + last-applied:** 

Ttbd

**Q2 — labels vs annotations design rule:** 

Tbd

**Q3 — relabel experiment + orphaned pod:** 

tbd


**Q4 — the missing controller / operator pattern:** 

Tbd

..
**Q5 — CRD deletion blast radius:** ...


**Q6 — phase/state table + explanations:** 
Tbd

...

**Q7 — scheduler-down blast radius:** 
tbd
...


**Q8 — kubelet as systemd + kube-proxy + pause container:** 
tbd

...

**Q9 — kubectl top + aggregation layer:** 
tbd
...

**Q10 — three ways to get an image + which for scripts:** ...
 tbd

...

## 2. Files

Paste inline as fenced code blocks: `backup-crd.yaml`, `probed.yaml`, `slow-start-fixed.yaml`
(just the pod — highlight the startupProbe block you added):

- `kubectl get nodes -o wide`
  
 ``` 
NAME                    STATUS   ROLES           AGE     VERSION   INTERNAL-IP   EXTERNAL-IP   OS-IMAGE                       KERNEL-VERSION                         CONTAINER-RUNTIME

k8s-lab-control-plane   Ready    control-plane   6d10h   v1.36.1   172.18.0.2    <none>        Debian GNU/Linux 13 (trixie)   5.14.0-687.29.1.el9_8.x86_64 (amd64)   containerd://2.3.1

k8s-lab-worker          Ready    <none>          6d10h   v1.36.1   172.18.0.3    <none>        Debian GNU/Linux 13 (trixie)   5.14.0-687.29.1.el9_8.x86_64 (amd64)   containerd://2.3.1

k8s-lab-worker2         Ready    <none>          6d10h   v1.36.1   172.18.0.4    <none>        Debian GNU/Linux 13 (trixie)   5.14.0-687.29.1.el9_8.x86_64 (amd64)   containerd://2.3.1
```


- `kubectl get pods -n kube-system -o wide` (with your three-bucket classification)
  

Pods running on control-plane:

```
NAME                                            READY   STATUS    RESTARTS   AGE   IP           NODE                    NOMINATED NODE   READINESS GATES
etcd-k8s-lab-control-plane                      1/1     Running   0          5h5m   172.18.0.2   k8s-lab-control-plane   <none>           <none>
kube-apiserver-k8s-lab-control-plane            1/1     Running   0          5h5m   172.18.0.2   k8s-lab-control-plane   <none>           <none>
kube-controller-manager-k8s-lab-control-plane   1/1     Running   0          5h5m   172.18.0.2   k8s-lab-control-plane   <none>           <none>
kube-scheduler-k8s-lab-control-plane            1/1     Running   0          5h5m   172.18.0.2   k8s-lab-control-plane   <none>           <none>
```

Pods running on every node:

```
NAME                                            READY   STATUS    RESTARTS   AGE   IP           NODE                    NOMINATED NODE   READINESS GATES
kindnet-2hl86                                   1/1     Running   0          5h5m   172.18.0.2   k8s-lab-control-plane   <none>           <none>
kindnet-9cn8g                                   1/1     Running   0          5h5m   172.18.0.3   k8s-lab-worker          <none>           <none>
kindnet-tr67s                                   1/1     Running   0          5h5m   172.18.0.4   k8s-lab-worker2         <none>           <none>
kube-proxy-c4v49                                1/1     Running   0          5h5m   172.18.0.2   k8s-lab-control-plane   <none>           <none>
kube-proxy-kqgps                                1/1     Running   0          5h5m   172.18.0.3   k8s-lab-worker          <none>           <none>
kube-proxy-xnskl                                1/1     Running   0          5h5m   172.18.0.4   k8s-lab-worker2         <none>           <none>
```

Anything else:

```
NAME                                            READY   STATUS    RESTARTS   AGE   IP           NODE                    NOMINATED NODE   READINESS GATES
coredns-589f44dc88-vzsnw                        1/1     Running   0          5h5m   10.244.0.3   k8s-lab-control-plane   <none>           <none>
coredns-589f44dc88-zv8jc                        1/1     Running   0          5h5m   10.244.0.2   k8s-lab-control-plane   <none>           <none>
```




- `docker exec k8s-lab-control-plane ls /etc/kubernetes/manifests`
etcd.yaml
kube-apiserver.yaml
kube-controller-manager.yaml
kube-scheduler.yaml


## 3. Evidence

Paste command + output (trim to the relevant lines):

- Part 2.2 — selector drills (a)–(c)
- Part 2.4 — pod list before/after the relabel (showing the replacement + orphan)
- Part 3.2 — `kubectl get backups` with your printer columns; the defaulted `retentionDays`
- Part 3.3 — the schema rejection error for `bad-backup`
- Part 3.4 — `kubectl get backups` after CRD deletion
- Part 4 — the four-pod phase/state table's raw outputs
- Part 5.2 — `kubectl get endpoints probed` before, during, and after the readiness flip
- Part 5.3 — `slow-start` restart loop evidence AND `slow-start-fixed` reaching Running with 0 restarts
- Part 6 — `ordered-app` stuck at `Init:0/1`, then Running after the service appeared
- Part 7.1 — the QoS custom-columns output
- Part 7.2 — the `OOMKilled` reason

## 4. One trade-off I had to make

(2–4 sentences. Pick one: exec vs httpGet readiness probe, startup probe vs initialDelay,
init container vs in-app retry, tight vs loose CRD schema, etc.)



## 5. One thing I'm still unsure about


