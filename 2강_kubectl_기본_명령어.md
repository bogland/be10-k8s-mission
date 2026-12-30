# 2강 — kubectl 기본 명령어

Docker Desktop Kubernetes 클러스터에서 2강의 명령어를 실행한 결과입니다.

- 확인 날짜: 2026-12-30
- 환경: Windows 11, Docker Desktop, Kubernetes v1.36.1

## 작업 1: 클러스터 상태 확인

### 노드 목록

```
$ kubectl get nodes
NAME             STATUS   ROLES           AGE   VERSION
docker-desktop   Ready    control-plane   16h   v1.36.1
```

### 노드 상세 정보

`System Info`의 Machine ID, System UUID, Boot ID 세 줄은 뺐습니다.

```
$ kubectl describe node docker-desktop
Name:               docker-desktop
Roles:              control-plane
Labels:             beta.kubernetes.io/arch=amd64
                    beta.kubernetes.io/os=linux
                    kubernetes.io/arch=amd64
                    kubernetes.io/hostname=docker-desktop
                    kubernetes.io/os=linux
                    node-role.kubernetes.io/control-plane=
                    node.kubernetes.io/exclude-from-external-load-balancers=
Annotations:        node.alpha.kubernetes.io/ttl: 0
                    volumes.kubernetes.io/controller-managed-attach-detach: true
CreationTimestamp:  Tue, 29 Dec 2026 17:36:45 +0900
Taints:             <none>
Unschedulable:      false
Lease:
  HolderIdentity:  docker-desktop
  AcquireTime:     <unset>
  RenewTime:       Wed, 30 Dec 2026 09:40:27 +0900
Conditions:
  Type             Status  LastHeartbeatTime                 LastTransitionTime                Reason                       Message
  ----             ------  -----------------                 ------------------                ------                       -------
  MemoryPressure   False   Wed, 30 Dec 2026 09:40:23 +0900   Tue, 29 Dec 2026 17:36:45 +0900   KubeletHasSufficientMemory   kubelet has sufficient memory available
  DiskPressure     False   Wed, 30 Dec 2026 09:40:23 +0900   Tue, 29 Dec 2026 17:36:45 +0900   KubeletHasNoDiskPressure     kubelet has no disk pressure
  PIDPressure      False   Wed, 30 Dec 2026 09:40:23 +0900   Tue, 29 Dec 2026 17:36:45 +0900   KubeletHasSufficientPID      kubelet has sufficient PID available
  Ready            True    Wed, 30 Dec 2026 09:40:23 +0900   Tue, 29 Dec 2026 17:36:46 +0900   KubeletReady                 kubelet is posting ready status
Addresses:
  InternalIP:  192.168.65.3
  Hostname:    docker-desktop
Capacity:
  cpu:                22
  ephemeral-storage:  1055762868Ki
  hugepages-1Gi:      0
  hugepages-2Mi:      0
  memory:             7846064Ki
  pods:               110
Allocatable:
  cpu:                22
  ephemeral-storage:  972991057538
  hugepages-1Gi:      0
  hugepages-2Mi:      0
  memory:             7743664Ki
  pods:               110
System Info:
  Kernel Version:             6.18.33.2-microsoft-standard-WSL2
  OS Image:                   Docker Desktop
  Operating System:           linux
  Architecture:               amd64
  Container Runtime Version:  docker://29.8.0
  Kubelet Version:            v1.36.1
Non-terminated Pods:          (9 in total)
  Namespace                   Name                                      CPU Requests  CPU Limits  Memory Requests  Memory Limits  Age
  ---------                   ----                                      ------------  ----------  ---------------  -------------  ---
  kube-system                 coredns-589f44dc88-tjwsn                  100m (0%)     0 (0%)      70Mi (0%)        170Mi (2%)     16h
  kube-system                 coredns-589f44dc88-vwk75                  100m (0%)     0 (0%)      70Mi (0%)        170Mi (2%)     16h
  kube-system                 etcd-docker-desktop                       100m (0%)     0 (0%)      100Mi (1%)       0 (0%)         16h
  kube-system                 kube-apiserver-docker-desktop             250m (1%)     0 (0%)      0 (0%)           0 (0%)         16h
  kube-system                 kube-controller-manager-docker-desktop    200m (0%)     0 (0%)      0 (0%)           0 (0%)         16h
  kube-system                 kube-proxy-kflzs                          0 (0%)        0 (0%)      0 (0%)           0 (0%)         16h
  kube-system                 kube-scheduler-docker-desktop             100m (0%)     0 (0%)      0 (0%)           0 (0%)         16h
  kube-system                 storage-provisioner                       0 (0%)        0 (0%)      0 (0%)           0 (0%)         16h
  kube-system                 vpnkit-controller                         0 (0%)        0 (0%)      0 (0%)           0 (0%)         16h
Allocated resources:
  (Total limits may be over 100 percent, i.e., overcommitted.)
  Resource           Requests    Limits
  --------           --------    ------
  cpu                850m (3%)   0 (0%)
  memory             240Mi (3%)  340Mi (4%)
  ephemeral-storage  0 (0%)      0 (0%)
  hugepages-1Gi      0 (0%)      0 (0%)
  hugepages-2Mi      0 (0%)      0 (0%)
Events:              <none>
```

### 클러스터 정보

```
$ kubectl cluster-info
Kubernetes control plane is running at https://127.0.0.1:6443
CoreDNS is running at https://127.0.0.1:6443/api/v1/namespaces/kube-system/services/kube-dns:dns/proxy

To further debug and diagnose cluster problems, use 'kubectl cluster-info dump'.
```

### 현재 컨텍스트

```
$ kubectl config current-context
docker-desktop
```

## 작업 2: 네임스페이스 확인

### 네임스페이스 목록

```
$ kubectl get namespaces
NAME              STATUS   AGE
default           Active   16h
kube-node-lease   Active   16h
kube-public       Active   16h
kube-system       Active   16h
test              Active   8m48s
```

`kubectl get ns`도 같은 결과가 나옵니다. `test`는 강의의 `kubectl create namespace test` 예시를 따라 만든 네임스페이스입니다.

### kube-system의 모든 리소스

```
$ kubectl get all -n kube-system
NAME                                         READY   STATUS    RESTARTS   AGE
pod/coredns-589f44dc88-tjwsn                 1/1     Running   0          16h
pod/coredns-589f44dc88-vwk75                 1/1     Running   0          16h
pod/etcd-docker-desktop                      1/1     Running   0          16h
pod/kube-apiserver-docker-desktop            1/1     Running   0          16h
pod/kube-controller-manager-docker-desktop   1/1     Running   0          16h
pod/kube-proxy-kflzs                         1/1     Running   0          16h
pod/kube-scheduler-docker-desktop            1/1     Running   0          16h
pod/storage-provisioner                      1/1     Running   0          16h
pod/vpnkit-controller                        1/1     Running   0          16h

NAME               TYPE        CLUSTER-IP   EXTERNAL-IP   PORT(S)                  AGE
service/kube-dns   ClusterIP   10.96.0.10   <none>        53/UDP,53/TCP,9153/TCP   16h

NAME                        DESIRED   CURRENT   READY   UP-TO-DATE   AVAILABLE   NODE SELECTOR            AGE
daemonset.apps/kube-proxy   1         1         1       1            1           kubernetes.io/os=linux   16h

NAME                      READY   UP-TO-DATE   AVAILABLE   AGE
deployment.apps/coredns   2/2     2            2           16h

NAME                                 DESIRED   CURRENT   READY   AGE
replicaset.apps/coredns-589f44dc88   2         2         2       16h
```

## 결과

- 노드 `docker-desktop`이 `Ready`이고, 압박 상태(Memory/Disk/PID)는 모두 `False`입니다.
- `kube-system`의 Pod 9개가 모두 `Running`이며 재시작은 0회입니다.
