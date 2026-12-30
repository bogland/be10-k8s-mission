# 5강 — Multi-Container Pod

nginx(메인 앱)와 busybox(로그 수집 사이드카)를 한 Pod에 넣고, 사이드카가 nginx의 접속 로그를 읽어 오는지 확인한 결과입니다.

- 확인 날짜: 2026-12-30
- 환경: Windows 11, Docker Desktop, Kubernetes v1.36.1
- 사용한 파일: [multi-container-pod.yaml](multi-container-pod.yaml)

## 작업 1: 사이드카 패턴 Pod 작성

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: multi-container-pod
spec:
  containers:
  # 메인 애플리케이션 컨테이너
  - name: main-app
    image: nginx:1.25
    ports:
    - containerPort: 80
    volumeMounts:
    - name: shared-logs
      mountPath: /var/log/nginx

  # 사이드카 컨테이너 (로그 수집)
  - name: log-sidecar
    image: busybox:1.36
    command: ['sh', '-c', 'tail -F /var/log/nginx/access.log']
    volumeMounts:
    - name: shared-logs
      mountPath: /var/log/nginx

  # 공유 볼륨 정의
  volumes:
  - name: shared-logs
    emptyDir: {}
```

## 작업 2: Multi-Container Pod 실행

### Pod 생성

```
$ kubectl apply -f multi-container-pod.yaml
pod/multi-container-pod created
```

### Pod 상태 확인

컨테이너가 2개라서 `READY`가 `2/2`입니다.

```
$ kubectl get pods
NAME                  READY   STATUS    RESTARTS   AGE
multi-container-pod   2/2     Running   0          4s
```

### 요청 전 로그

아직 접속이 없어서 사이드카 로그는 비어 있습니다.

```
$ kubectl logs multi-container-pod -c log-sidecar
```

```
$ kubectl logs multi-container-pod -c main-app
/docker-entrypoint.sh: /docker-entrypoint.d/ is not empty, will attempt to perform configuration
/docker-entrypoint.sh: Looking for shell scripts in /docker-entrypoint.d/
/docker-entrypoint.sh: Launching /docker-entrypoint.d/10-listen-on-ipv6-by-default.sh
10-listen-on-ipv6-by-default.sh: info: Getting the checksum of /etc/nginx/conf.d/default.conf
10-listen-on-ipv6-by-default.sh: info: Enabled listen on IPv6 in /etc/nginx/conf.d/default.conf
/docker-entrypoint.sh: Sourcing /docker-entrypoint.d/15-local-resolvers.envsh
/docker-entrypoint.sh: Launching /docker-entrypoint.d/20-envsubst-on-templates.sh
/docker-entrypoint.sh: Launching /docker-entrypoint.d/30-tune-worker-processes.sh
/docker-entrypoint.sh: Configuration complete; ready for start up
```

### nginx에 요청 보내기 (로그 발생)

```
$ kubectl exec multi-container-pod -c main-app -- curl -s localhost
<!DOCTYPE html>
<html>
<head>
<title>Welcome to nginx!</title>
<style>
html { color-scheme: light dark; }
body { width: 35em; margin: 0 auto;
font-family: Tahoma, Verdana, Arial, sans-serif; }
</style>
</head>
<body>
<h1>Welcome to nginx!</h1>
<p>If you see this page, the nginx web server is successfully installed and
working. Further configuration is required.</p>

<p>For online documentation and support please refer to
<a href="http://nginx.org/">nginx.org</a>.<br/>
Commercial support is available at
<a href="http://nginx.com/">nginx.com</a>.</p>

<p><em>Thank you for using nginx.</em></p>
</body>
</html>
```

없는 경로도 한 번 요청해 404 로그를 만들었습니다.

```
$ kubectl exec multi-container-pod -c main-app -- curl -s -o /dev/null -w "%{http_code}\n" localhost/hello
404
```

### 요청 후 사이드카 로그

방금 보낸 요청 2건이 사이드카 컨테이너에서 보입니다.

```
$ kubectl logs multi-container-pod -c log-sidecar
127.0.0.1 - - [30/Dec/2026:01:21:10 +0000] "GET / HTTP/1.1" 200 615 "-" "curl/7.88.1" "-"
127.0.0.1 - - [30/Dec/2026:01:21:10 +0000] "GET /hello HTTP/1.1" 404 153 "-" "curl/7.88.1" "-"
```

### 요청 후 메인 앱 로그

메인 앱 쪽에는 접속 로그가 나오지 않고, 시작 메시지에서 그대로입니다.

```
$ kubectl logs multi-container-pod -c main-app --tail=3
/docker-entrypoint.sh: Launching /docker-entrypoint.d/20-envsubst-on-templates.sh
/docker-entrypoint.sh: Launching /docker-entrypoint.d/30-tune-worker-processes.sh
/docker-entrypoint.sh: Configuration complete; ready for start up
```

`/var/log/nginx`에 볼륨을 마운트해서 nginx가 접속 로그를 화면 출력이 아닌 볼륨 안의 파일에 쓰기 때문입니다.

### 두 컨테이너가 같은 볼륨을 보는지 확인

양쪽에서 같은 크기·같은 시각의 파일이 보입니다.

```
$ kubectl exec multi-container-pod -c main-app -- ls -l /var/log/nginx
total 8
-rw-r--r-- 1 root root  185 Dec 30 01:21 access.log
-rw-r--r-- 1 root root 3899 Dec 30 01:21 error.log
```

```
$ kubectl exec multi-container-pod -c log-sidecar -- ls -l /var/log/nginx
total 8
-rw-r--r--    1 root     root           185 Dec 30 01:21 access.log
-rw-r--r--    1 root     root          3899 Dec 30 01:21 error.log
```

### -c 를 생략하면

강의에는 오류가 난다고 되어 있는데, 이 버전(v1.36.1)에서는 첫 번째 컨테이너를 고르고 안내 문구를 보여 줍니다.

```
$ kubectl logs multi-container-pod
Defaulted container "main-app" out of: main-app, log-sidecar
/docker-entrypoint.sh: /docker-entrypoint.d/ is not empty, will attempt to perform configuration
/docker-entrypoint.sh: Looking for shell scripts in /docker-entrypoint.d/
(이하 main-app 로그와 같음)
```

### Pod 삭제

```
$ kubectl delete -f multi-container-pod.yaml
pod "multi-container-pod" deleted from default namespace
```

```
$ kubectl get pods
No resources found in default namespace.
```

## 결과

- 한 Pod에 컨테이너 2개가 `2/2 Running`으로 떴습니다.
- nginx가 쓴 접속 로그를 사이드카가 `emptyDir` 볼륨을 통해 읽어 출력했습니다.
- 삭제 후 `default` 네임스페이스에 Pod가 남아 있지 않습니다.
