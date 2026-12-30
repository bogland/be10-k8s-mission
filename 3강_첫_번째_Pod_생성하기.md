# 3강 — 첫 번째 Pod 생성하기

명령형 방식(`kubectl run`)으로 nginx Pod를 만들고, 확인하고, 삭제한 결과입니다.

- 확인 날짜: 2026-12-30
- 환경: Windows 11, Docker Desktop, Kubernetes v1.36.1

## 작업 1: 명령형 방식으로 Pod 생성

### Pod 생성

```
$ kubectl run nginx-pod --image=nginx:latest
pod/nginx-pod created
```

### Pod 목록

만든 직후에는 이미지를 내려받는 중이라 `ContainerCreating`입니다.

```
$ kubectl get pods
NAME        READY   STATUS              RESTARTS   AGE
nginx-pod   0/1     ContainerCreating   0          0s
```

### 상태 변화 지켜보기

11초 만에 `Running`으로 바뀌었습니다. `Ctrl+C`로 끝냈습니다.

```
$ kubectl get pods -w
NAME        READY   STATUS              RESTARTS   AGE
nginx-pod   0/1     ContainerCreating   0          0s
nginx-pod   0/1     ContainerCreating   0          1s
nginx-pod   1/1     Running             0          11s
```

```
$ kubectl get pods
NAME        READY   STATUS    RESTARTS   AGE
nginx-pod   1/1     Running   0          40s
```

### Pod 상세 정보

```
$ kubectl describe pod nginx-pod
Name:             nginx-pod
Namespace:        default
Priority:         0
Service Account:  default
Node:             docker-desktop/192.168.65.3
Start Time:       Wed, 30 Dec 2026 09:44:52 +0900
Labels:           run=nginx-pod
Annotations:      <none>
Status:           Running
IP:               10.1.0.6
IPs:
  IP:  10.1.0.6
Containers:
  nginx-pod:
    Container ID:   docker://e4741e01e8793b8028c8da2e360ecdd5e9926803f9a836a220e4f9ecd41dd533
    Image:          nginx:latest
    Image ID:       docker-pullable://nginx@sha256:d7651a0bea498cc758e97b83fd83bfd43971169f4a5ef8009ccda1cec48813e7
    Port:           <none>
    Host Port:      <none>
    State:          Running
      Started:      Wed, 30 Dec 2026 09:45:03 +0900
    Ready:          True
    Restart Count:  0
    Environment:    <none>
    Mounts:
      /var/run/secrets/kubernetes.io/serviceaccount from kube-api-access-jx97d (ro)
Conditions:
  Type                        Status
  PodReadyToStartContainers   True
  Initialized                 True
  Ready                       True
  ContainersReady             True
  PodScheduled                True
Volumes:
  kube-api-access-jx97d:
    Type:                    Projected (a volume that contains injected data from multiple sources)
    TokenExpirationSeconds:  3607
    ConfigMapName:           kube-root-ca.crt
    Optional:                false
    DownwardAPI:             true
QoS Class:                   BestEffort
Node-Selectors:              <none>
Tolerations:                 node.kubernetes.io/not-ready:NoExecute op=Exists for 300s
                             node.kubernetes.io/unreachable:NoExecute op=Exists for 300s
Events:
  Type    Reason     Age   From               Message
  ----    ------     ----  ----               -------
  Normal  Scheduled  41s   default-scheduler  Successfully assigned default/nginx-pod to docker-desktop
  Normal  Pulling    40s   kubelet            spec.containers{nginx-pod}: Pulling image "nginx:latest"
  Normal  Pulled     31s   kubelet            spec.containers{nginx-pod}: Successfully pulled image "nginx:latest" in 9.624s (9.624s including waiting). Image size: 241018236 bytes.
  Normal  Created    30s   kubelet            spec.containers{nginx-pod}: Container created
  Normal  Started    30s   kubelet            spec.containers{nginx-pod}: Container started
```

확인한 것:

- 실행 노드: `docker-desktop`
- Pod IP: `10.1.0.6`
- Events: Scheduled → Pulling → Pulled(9.6초) → Created → Started

## 작업 2: Pod 내부 접속 및 삭제

### Pod 안에서 nginx 설정 파일 확인

강의는 `kubectl exec -it nginx-pod -- bash`로 들어가서 `cat`을 실행합니다. 여기서는 같은 명령을 한 줄로 실행했습니다.

```
$ kubectl exec nginx-pod -- cat /etc/nginx/nginx.conf

user  nginx;
worker_processes  auto;

error_log  /var/log/nginx/error.log notice;
pid        /run/nginx.pid;


events {
    worker_connections  1024;
}


http {
    include       /etc/nginx/mime.types;
    default_type  application/octet-stream;

    log_format  main  '$remote_addr - $remote_user [$time_local] "$request" '
                      '$status $body_bytes_sent "$http_referer" '
                      '"$http_user_agent" "$http_x_forwarded_for"';

    access_log  /var/log/nginx/access.log  main;

    sendfile        on;
    #tcp_nopush     on;

    keepalive_timeout  65;

    #gzip  on;

    include /etc/nginx/conf.d/*.conf;
}
```

### Pod 로그

앞부분만 옮겼습니다. 뒤로는 worker process 시작 줄이 50번까지 같은 모양으로 이어집니다.

```
$ kubectl logs nginx-pod
/docker-entrypoint.sh: /docker-entrypoint.d/ is not empty, will attempt to perform configuration
/docker-entrypoint.sh: Looking for shell scripts in /docker-entrypoint.d/
/docker-entrypoint.sh: Launching /docker-entrypoint.d/10-listen-on-ipv6-by-default.sh
10-listen-on-ipv6-by-default.sh: info: Getting the checksum of /etc/nginx/conf.d/default.conf
10-listen-on-ipv6-by-default.sh: info: Enabled listen on IPv6 in /etc/nginx/conf.d/default.conf
/docker-entrypoint.sh: Sourcing /docker-entrypoint.d/15-local-resolvers.envsh
/docker-entrypoint.sh: Launching /docker-entrypoint.d/20-envsubst-on-templates.sh
/docker-entrypoint.sh: Launching /docker-entrypoint.d/30-tune-worker-processes.sh
/docker-entrypoint.sh: Configuration complete; ready for start up
2026/12/30 00:45:03 [notice] 1#1: using the "epoll" event method
2026/12/30 00:45:03 [notice] 1#1: nginx/1.31.11
2026/12/30 00:45:03 [notice] 1#1: built by gcc 14.2.0 (Debian 14.2.0-19)
2026/12/30 00:45:03 [notice] 1#1: OS: Linux 6.18.33.2-microsoft-standard-WSL2
2026/12/30 00:45:03 [notice] 1#1: getrlimit(RLIMIT_NOFILE): 1048576:1048576
2026/12/30 00:45:03 [notice] 1#1: start worker processes
2026/12/30 00:45:03 [notice] 1#1: start worker process 29
2026/12/30 00:45:03 [notice] 1#1: start worker process 30
2026/12/30 00:45:03 [emerg] 30#30: io_setup() failed (11: Resource temporarily unavailable)
2026/12/30 00:45:03 [emerg] 29#29: io_setup() failed (11: Resource temporarily unavailable)
```

```
$ kubectl logs nginx-pod --tail=5
2026/12/30 00:45:03 [emerg] 48#48: io_setup() failed (11: Resource temporarily unavailable)
2026/12/30 00:45:03 [notice] 1#1: start worker process 49
2026/12/30 00:45:03 [emerg] 49#49: io_setup() failed (11: Resource temporarily unavailable)
2026/12/30 00:45:03 [notice] 1#1: start worker process 50
2026/12/30 00:45:03 [emerg] 50#50: io_setup() failed (11: Resource temporarily unavailable)
```

로그에 `io_setup() failed` 줄이 worker마다 찍혔습니다. 그래도 Pod는 `Running`, 재시작 0회로 유지됐습니다.

### Pod 삭제

```
$ kubectl delete pod nginx-pod
pod "nginx-pod" deleted from default namespace
```

```
$ kubectl get pods
No resources found in default namespace.
```

## 결과

- `kubectl run`으로 만든 Pod가 `ContainerCreating` → `Running`으로 바뀌는 것을 확인했습니다.
- `describe`, `exec`, `logs`로 Pod 상태·내부 파일·로그를 확인했습니다.
- 삭제 후 `default` 네임스페이스에 Pod가 남아 있지 않습니다.
