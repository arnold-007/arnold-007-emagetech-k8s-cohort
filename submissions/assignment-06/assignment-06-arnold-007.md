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

- Part 2.2 — the etcd key for your `etcd-canary` pod
Command:  `kubectl exec -n kube-system etcd-k8s-lab-control-plane --   etcdctl --endpoints=https://127.0.0.1:2379   --cacert=/etc/kubernetes/pki/etcd/ca.crt   --cert=/etc/kubernetes/pki/etcd/server.crt   --key=/etc/kubernetes/pki/etcd/server.key   get /registry/pods/default/etcd-canary --prefix --keys-only`

Output: `/registry/pods/default/etcd-canary`

- Part 3.2 — `kubectl get pods` under the `k8s-lab-system` context (no -n flag)


[root@localhost ~]# kubectl config use-context k8s-lab-system
`Switched to context "k8s-lab-system".`


[root@localhost ~]# kubectl get pods
```
NAME                                            READY   STATUS    RESTARTS   AGE
coredns-589f44dc88-l5dvc                        1/1     Running   0          28s
coredns-589f44dc88-l5znz                        1/1     Running   0          28s
etcd-k8s-lab-control-plane                      1/1     Running   0          36s
kindnet-bgdcx                                   1/1     Running   0          24s
kindnet-ltrlz                                   1/1     Running   0          24s
kindnet-zkrgd                                   1/1     Running   0          28s
kube-apiserver-k8s-lab-control-plane            1/1     Running   0          36s
kube-controller-manager-k8s-lab-control-plane   1/1     Running   0          36s
kube-proxy-4vtzs                                1/1     Running   0          24s
kube-proxy-dbrjr                                1/1     Running   0          24s
kube-proxy-ppdgc                                1/1     Running   0          28s
kube-scheduler-k8s-lab-control-plane            1/1     Running   0          36s
```
- Part 4.2 — the request line(s) from `kubectl apply -v=8`

  
- Part 5.1 — the `-w` output showing the deleted pod replaced

```
NAME                     READY   STATUS         RESTARTS       AGE
flow-demo-84745775cb-2t7xz   1/1     Running         0             7m52s
flow-demo-84745775cb-cgfs6   0/1     Pending         0             0s
flow-demo-84745775cb-cgfs6   0/1     Pending         0             0s
flow-demo-84745775cb-xd8s5   0/1     Pending         0             0s
flow-demo-84745775cb-xd8s5   0/1     Pending         0             0s
flow-demo-84745775cb-cgfs6   0/1     ContainerCreating   0          0s
flow-demo-84745775cb-xd8s5   0/1     ContainerCreating   0          0s
flow-demo-84745775cb-2t7xz   1/1     Terminating         0          11m
flow-demo-84745775cb-d7svk   0/1     Pending             0          0s
flow-demo-84745775cb-2t7xz   1/1     Terminating         0          11m
flow-demo-84745775cb-d7svk   0/1     Pending             0          0s
flow-demo-84745775cb-2t7xz   0/1     Completed           0          11m
flow-demo-84745775cb-2t7xz   0/1     Completed           0          11m
flow-demo-84745775cb-2t7xz   0/1     Completed           0          11m
flow-demo-84745775cb-xd8s5   0/1     ContainerCreating   0          1s
flow-demo-84745775cb-cgfs6   0/1     ContainerCreating   0          1s
flow-demo-84745775cb-d7svk   0/1     ContainerCreating   0          1s
flow-demo-84745775cb-xd8s5   1/1     Running             0          1s
flow-demo-84745775cb-d7svk   0/1     ContainerCreating   0          1s
flow-demo-84745775cb-cgfs6   1/1     Running             0          4s
flow-demo-84745775cb-d7svk   1/1     Running             0          4s
```
- Part 5.2 — the stuck pod: `Pending` phase + empty `spec.nodeName`
  
```
NAME                         READY   STATUS    RESTARTS   AGE   IP           NODE              NOMINATED NODE   READINESS GATES
flow-demo-84745775cb-cgfs6   1/1     Running   0          53m   10.244.1.2   k8s-lab-worker2   <none>           <none>
flow-demo-84745775cb-d7svk   1/1     Running   0          53m   10.244.1.3   k8s-lab-worker2   <none>           <none>
flow-demo-84745775cb-qscqv   0/1     Pending   0          0s    <none>       <none>            <none>           <none>
flow-demo-84745775cb-xd8s5   1/1     Running   0          53m   10.244.2.3   k8s-lab-worker    <none>           <none>
flow-demo-84745775cb-xl86w   0/1     Pending   0          0s    <none>       <none>            <none>           <none>
```
- Part 5.3 — the same pods `Running` after the scheduler returned

```
NAME                         READY   STATUS    RESTARTS   AGE     IP           NODE              NOMINATED NODE   READINESS GATES
flow-demo-84745775cb-cgfs6   1/1     Running   0          3h49m   10.244.1.2   k8s-lab-worker2   <none>           <none>
flow-demo-84745775cb-d7svk   1/1     Running   0          3h49m   10.244.1.3   k8s-lab-worker2   <none>           <none>
flow-demo-84745775cb-qscqv   1/1     Running   0          175m    10.244.2.5   k8s-lab-worker    <none>           <none>
flow-demo-84745775cb-xd8s5   1/1     Running   0          3h49m   10.244.2.3   k8s-lab-worker    <none>           <none>
flow-demo-84745775cb-xl86w   1/1     Running   0          175m    10.244.2.4   k8s-lab-worker    <none>           <none>
```
- Part 7.3 — outputs of drills (a)–(d)
  
(a)
[root@2001-4dd4-4c98-0-be24-11ff-fedb-8ed0 ~]# kubectl get pods -A -o jsonpath='{range .items[*]}{.metadata.namespace}{"\t"}{.metadata.name}{"\t"}{.spec.nodeName}{"\n"}{end}'


```
default drill-84799678b7-6vmc6  k8s-lab-worker
default drill-84799678b7-h2ncn  k8s-lab-worker2
default flow-demo-84745775cb-cgfs6      k8s-lab-worker2
default flow-demo-84745775cb-d7svk      k8s-lab-worker2
default flow-demo-84745775cb-qscqv      k8s-lab-worker
default flow-demo-84745775cb-xd8s5      k8s-lab-worker
default flow-demo-84745775cb-xl86w      k8s-lab-worker
kube-system     coredns-589f44dc88-l5dvc        k8s-lab-control-plane
kube-system     coredns-589f44dc88-l5znz        k8s-lab-control-plane
kube-system     etcd-k8s-lab-control-plane      k8s-lab-control-plane
kube-system     kindnet-bgdcx   k8s-lab-worker2
kube-system     kindnet-ltrlz   k8s-lab-worker
kube-system     kindnet-zkrgd   k8s-lab-control-plane
kube-system     kube-apiserver-k8s-lab-control-plane    k8s-lab-control-plane
kube-system     kube-controller-manager-k8s-lab-control-plane   k8s-lab-control-plane
kube-system     kube-proxy-4vtzs        k8s-lab-worker2
kube-system     kube-proxy-dbrjr        k8s-lab-worker
kube-system     kube-proxy-ppdgc        k8s-lab-control-plane
kube-system     kube-scheduler-k8s-lab-control-plane    k8s-lab-control-plane
local-path-storage      local-path-provisioner-855c7b7774-dwljz k8s-lab-control-plane
```


(b)
[root@2001-4dd4-4c98-0-be24-11ff-fedb-8ed0 ~]# kubectl get pods -n kube-system -o jsonpath='{.items[*].spec.containers[*].image}' | tr ' ' '\n' | sort -u
```
docker.io/kindest/kindnetd:v20260528-9350166c
registry.k8s.io/coredns/coredns:v1.14.2
registry.k8s.io/etcd:3.6.8-0
registry.k8s.io/kube-apiserver:v1.36.1
registry.k8s.io/kube-controller-manager:v1.36.1
registry.k8s.io/kube-proxy:v1.36.1
registry.k8s.io/kube-scheduler:v1.36.1
```



(c) 
[root@2001-4dd4-4c98-0-be24-11ff-fedb-8ed0 ~]# kubectl get pods -A --field-selector status.phase!=Running

`No resources found`



  (d)
[root@2001-4dd4-4c98-0-be24-11ff-fedb-8ed0 ~]# kubectl get nodes -o jsonpath='{range .items[*]}{.metadata.name}{"\t"}{.status.allocatable.memory}{"\n"}{end}'

```
k8s-lab-control-plane   2777328Ki
k8s-lab-worker  2777328Ki
k8s-lab-worker2 2777328Ki
```
  
- Part 7.4 — `kubectl top nodes` working after the metrics-server fix

  

[root@2001-4dd4-4c98-0-be24-11ff-fedb-8ed0 ~]# kubectl top nodes

```
NAME                    CPU(cores)   CPU%   MEMORY(bytes)   MEMORY%
k8s-lab-control-plane   61m          3%     832Mi           30%
k8s-lab-worker          20m          1%     363Mi           13%
k8s-lab-worker2         18m          0%     326Mi           12%
```

## 4. One trade-off I had to make

(2–4 sentences. Pick one: exec vs httpGet readiness probe, startup probe vs initialDelay,
init container vs in-app retry, tight vs loose CRD schema, etc.)



## 5. One thing I'm still unsure about


