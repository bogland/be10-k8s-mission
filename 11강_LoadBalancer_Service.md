# 11강 LoadBalancer Service

실행 환경: Windows 11, Docker Desktop Kubernetes v1.36.1, 2026-12-30

사용 파일: [nginx-deployment.yaml](nginx-deployment.yaml), [nginx-service-lb.yaml](nginx-service-lb.yaml)

## 작업 1: LoadBalancer Service 정의

`nginx-service-lb.yaml`:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: nginx-lb
spec:
  type: LoadBalancer     # 외부 로드밸런서 생성
  selector:
    app: nginx
  ports:
  - port: 80             # 외부 접근 포트 (80 사용 가능)
    targetPort: 80       # Pod 포트
```

## 작업 2: LoadBalancer 접근

10강에서 남겨 둔 `nginx-deployment`(Pod 3개)가 떠 있는 상태에서 시작했다. Service를 만들기 전에는 `http://localhost`(80번 포트)가 응답하지 않는 것을 먼저 확인했다.

### Service 생성과 확인

`EXTERNAL-IP`가 만들자마자 `localhost`로 나왔다. `<pending>` 단계는 보이지 않았다. 9강(ClusterIP)과 10강(NodePort)에서는 이 칸이 `<none>`이었다.

```
$ kubectl apply -f nginx-service-lb.yaml
service/nginx-lb created

$ kubectl get service nginx-lb
NAME       TYPE           CLUSTER-IP       EXTERNAL-IP   PORT(S)        AGE
nginx-lb   LoadBalancer   10.108.206.151   localhost     80:31429/TCP   0s
```

`PORT(S)`의 `31429`는 파일에 적지 않았는데 자동으로 배정된 nodePort다. LoadBalancer가 NodePort와 ClusterIP를 포함한다는 것이 여기서 보인다.

### 접속

포트 번호 없이 80번으로 접속된다.

```
$ curl -s http://localhost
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

### LoadBalancer 상태 확인

`LoadBalancer Ingress: localhost` 줄이 있다. 10강의 describe와 비교하면 이 한 줄이 더 생겼다.

```
$ kubectl describe service nginx-lb
Name:                     nginx-lb
Namespace:                default
Labels:                   <none>
Annotations:              <none>
Selector:                 app=nginx
Type:                     LoadBalancer
IP Family Policy:         SingleStack
IP Families:              IPv4
IP:                       10.108.206.151
IPs:                      10.108.206.151
LoadBalancer Ingress:     localhost
Port:                     <unset>  80/TCP
TargetPort:               80/TCP
NodePort:                 <unset>  31429/TCP
Endpoints:                10.1.0.59:80,10.1.0.61:80,10.1.0.60:80
Session Affinity:         None
External Traffic Policy:  Cluster
Internal Traffic Policy:  Cluster
Events:                   <none>
```

### 강의에 없는 확인: 자동 배정된 nodePort로 접속

`localhost:31429`로도 접속되는지 한 번 시도해 봤는데 연결되지 않았다(`000`은 curl이 연결하지 못했다는 뜻). 10강에서 `type: NodePort`의 30080은 접속됐으므로 결과가 다르다. 한 번만 시도했고 원인은 확인하지 않았다.

```
$ curl -s -m 10 -o /dev/null -w '%{http_code}\n' http://localhost:31429
000
```

## Service 타입별 실행 결과 비교 (9~11강)

| | ClusterIP (9강) | NodePort (10강) | LoadBalancer (11강) |
|---|---|---|---|
| `EXTERNAL-IP` | `<none>` | `<none>` | `localhost` |
| `PORT(S)` | `80/TCP` | `80:30080/TCP` | `80:31429/TCP` |
| 내 PC에서 접속한 주소 | 접속 불가 (임시 Pod로 확인) | `localhost:30080` | `localhost` |
| describe에 추가된 줄 | - | `NodePort` | `NodePort`, `LoadBalancer Ingress` |

## 실습 정리

```
$ kubectl delete -f nginx-service-lb.yaml
service "nginx-lb" deleted from default namespace
```

강의의 "모든 Service 한번에 삭제" 명령도 실행했다. 세 Service 모두 각 강의에서 이미 지웠기 때문에 `NotFound`가 나왔다.

```
$ kubectl delete service nginx-service nginx-nodeport nginx-lb
Error from server (NotFound): services "nginx-service" not found
Error from server (NotFound): services "nginx-nodeport" not found
Error from server (NotFound): services "nginx-lb" not found
```

```
$ kubectl delete deployment nginx-deployment
deployment.apps "nginx-deployment" deleted from default namespace

$ curl -s -m 5 -o /dev/null -w '%{http_code}\n' http://localhost
000

$ kubectl get svc,deploy,pods
NAME                 TYPE        CLUSTER-IP   EXTERNAL-IP   PORT(S)   AGE
service/kubernetes   ClusterIP   10.96.0.1    <none>        443/TCP   22h
```

Service를 지운 뒤에는 `http://localhost`가 다시 응답하지 않는다. 클러스터에는 기본 `kubernetes` Service만 남았다.
