# 9강 ClusterIP Service

실행 환경: Windows 11, Docker Desktop Kubernetes v1.36.1, 2026-12-30

사용 파일: [nginx-deployment.yaml](nginx-deployment.yaml), [nginx-service-clusterip.yaml](nginx-service-clusterip.yaml)

## 작업 1: ClusterIP Service 정의

`nginx-service-clusterip.yaml`:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: nginx-service       # Service 이름 (DNS 이름이 됨)
spec:
  type: ClusterIP           # 기본값, 생략 가능
  selector:                 # 어떤 Pod에게 트래픽을 보낼지
    app: nginx              # app=nginx 라벨이 있는 Pod들
  ports:
  - port: 80                # Service가 받는 포트
    targetPort: 80          # Pod로 전달할 포트
```

## 작업 2: Service 테스트

### 사전 준비

8강 정리에서 `nginx-deployment`를 지웠으므로 다시 만들었다.

```
$ kubectl apply -f nginx-deployment.yaml
deployment.apps/nginx-deployment created

$ kubectl rollout status deployment/nginx-deployment
Waiting for deployment "nginx-deployment" rollout to finish: 0 of 3 updated replicas are available...
Waiting for deployment "nginx-deployment" rollout to finish: 1 of 3 updated replicas are available...
Waiting for deployment "nginx-deployment" rollout to finish: 2 of 3 updated replicas are available...
deployment "nginx-deployment" successfully rolled out
```

Pod IP는 `10.1.0.59`, `.60`, `.61`이다. (`NOMINATED NODE`, `READINESS GATES` 열은 모두 `<none>`이라 줄였다.)

```
$ kubectl get pods -l app=nginx -o wide
NAME                                READY   STATUS    RESTARTS   AGE   IP          NODE
nginx-deployment-66465c6c5d-9t9vf   1/1     Running   0          2s    10.1.0.60   docker-desktop
nginx-deployment-66465c6c5d-cnwcw   1/1     Running   0          2s    10.1.0.59   docker-desktop
nginx-deployment-66465c6c5d-qwgvt   1/1     Running   0          2s    10.1.0.61   docker-desktop
```

### Service 생성과 확인

```
$ kubectl apply -f nginx-service-clusterip.yaml
service/nginx-service created

$ kubectl get services
NAME            TYPE        CLUSTER-IP       EXTERNAL-IP   PORT(S)   AGE
kubernetes      ClusterIP   10.96.0.1        <none>        443/TCP   21h
nginx-service   ClusterIP   10.110.212.149   <none>        80/TCP    1s

$ kubectl get svc
NAME            TYPE        CLUSTER-IP       EXTERNAL-IP   PORT(S)   AGE
kubernetes      ClusterIP   10.96.0.1        <none>        443/TCP   21h
nginx-service   ClusterIP   10.110.212.149   <none>        80/TCP    1s
```

`Endpoints`에 위에서 본 Pod IP 3개가 그대로 등록돼 있다.

```
$ kubectl describe service nginx-service
Name:                     nginx-service
Namespace:                default
Labels:                   <none>
Annotations:              <none>
Selector:                 app=nginx
Type:                     ClusterIP
IP Family Policy:         SingleStack
IP Families:              IPv4
IP:                       10.110.212.149
IPs:                      10.110.212.149
Port:                     <unset>  80/TCP
TargetPort:               80/TCP
Endpoints:                10.1.0.61:80,10.1.0.59:80,10.1.0.60:80
Session Affinity:         None
Internal Traffic Policy:  Cluster
Events:                   <none>
```

### 클러스터 내부에서 접속 테스트

강의의 `-it` 대신 `-i`로 실행했다(터미널 없이 실행해서 TTY를 붙일 수 없었다). curl 진행 표시를 끄려고 `-s`도 붙였다.

```
$ kubectl run curl-test --image=curlimages/curl -i --rm --restart=Never -- curl -s nginx-service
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
pod "curl-test" deleted from default namespace
```

Service 이름 `nginx-service`만으로 nginx 응답을 받았다.

실제 출력에는 HTML이 두 번 찍혔다. curl이 너무 빨리 끝나서 kubectl이 컨테이너에 붙지 못하고(`warning: couldn't attach to pod/curl-test, falling back to streaming logs`) 로그를 다시 읽어 왔기 때문이다. 요청이 두 번 간 것은 아니다. 위에는 한 번만 적었다.

## 고장 내 보기: 라벨 한 글자 틀리기

`nginx-service-clusterip.yaml`의 selector를 `app: ngnix`로 바꾸고 적용했다.

```
$ kubectl apply -f nginx-service-clusterip.yaml
service/nginx-service configured
```

세 결과 비교. `get pods`와 `get svc`는 아무 이상이 없어 보인다.

```
$ kubectl get pods
NAME                                READY   STATUS    RESTARTS   AGE
nginx-deployment-66465c6c5d-9t9vf   1/1     Running   0          11s
nginx-deployment-66465c6c5d-cnwcw   1/1     Running   0          11s
nginx-deployment-66465c6c5d-qwgvt   1/1     Running   0          11s

$ kubectl get svc
NAME            TYPE        CLUSTER-IP       EXTERNAL-IP   PORT(S)   AGE
kubernetes      ClusterIP   10.96.0.1        <none>        443/TCP   21h
nginx-service   ClusterIP   10.110.212.149   <none>        80/TCP    9s
```

이상은 `describe`에서만 보인다. `Selector`가 `app=ngnix`이고 **`Endpoints`가 비어 있다.**

```
$ kubectl describe svc nginx-service
Name:                     nginx-service
Namespace:                default
Labels:                   <none>
Annotations:              <none>
Selector:                 app=ngnix
Type:                     ClusterIP
IP Family Policy:         SingleStack
IP Families:              IPv4
IP:                       10.110.212.149
IPs:                      10.110.212.149
Port:                     <unset>  80/TCP
TargetPort:               80/TCP
Endpoints:                
Session Affinity:         None
Internal Traffic Policy:  Cluster
Events:                   <none>
```

강의에는 없지만 이 상태에서 접속도 해 봤다(5초 제한). 응답 없이 실패했다. curl에 `-s`를 붙여서 오류 문구는 출력되지 않았다.

```
$ kubectl run curl-test --image=curlimages/curl -i --rm --restart=Never -- curl -s -m 5 nginx-service
pod "curl-test" deleted from default namespace
pod default/curl-test terminated (Error)
```

| 확인 명령 | 결과 | 이상이 보이는가 |
|---|---|---|
| `kubectl get pods` | 3개 모두 `Running` | 아니오 |
| `kubectl get svc` | Service 정상, IP 그대로 | 아니오 |
| `kubectl describe svc` | `Endpoints`가 빈칸 | **예** |

Pod도 Service도 각각은 멀쩡하고, 오류나 경고도 없다. 둘을 잇는 라벨이 안 맞아 Service 뒤에 Pod가 하나도 없을 뿐이다. 쿠버네티스 입장에서는 "`app=ngnix`인 Pod가 아직 없는 Service"라는 정상 상태라서 `Events`도 `<none>`이다.

### 되돌리기

파일을 `app: nginx`로 되돌려 다시 적용했다. `Endpoints`에 Pod IP 3개가 돌아왔고, Pod는 재시작되지 않았다.

```
$ kubectl apply -f nginx-service-clusterip.yaml
service/nginx-service configured
```

```
$ kubectl describe svc nginx-service
Name:                     nginx-service
Namespace:                default
Labels:                   <none>
Annotations:              <none>
Selector:                 app=nginx
Type:                     ClusterIP
IP Family Policy:         SingleStack
IP Families:              IPv4
IP:                       10.110.212.149
IPs:                      10.110.212.149
Port:                     <unset>  80/TCP
TargetPort:               80/TCP
Endpoints:                10.1.0.61:80,10.1.0.59:80,10.1.0.60:80
Session Affinity:         None
Internal Traffic Policy:  Cluster
Events:                   <none>
```

## 실습 정리

Service만 지웠다. `nginx-deployment`는 10강에서 쓰므로 남겨 두었다.

```
$ kubectl delete -f nginx-service-clusterip.yaml
service "nginx-service" deleted from default namespace

$ kubectl get svc,deploy
NAME                 TYPE        CLUSTER-IP   EXTERNAL-IP   PORT(S)   AGE
service/kubernetes   ClusterIP   10.96.0.1    <none>        443/TCP   21h

NAME                               READY   UP-TO-DATE   AVAILABLE   AGE
deployment.apps/nginx-deployment   3/3     3            3           15s
```
