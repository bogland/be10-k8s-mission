# 10강 NodePort Service

실행 환경: Windows 11, Docker Desktop Kubernetes v1.36.1, 2026-12-30

사용 파일: [nginx-deployment.yaml](nginx-deployment.yaml), [nginx-service-nodeport.yaml](nginx-service-nodeport.yaml)

## 작업 1: NodePort Service 정의

`nginx-service-nodeport.yaml`:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: nginx-nodeport
spec:
  type: NodePort           # 외부 접근 허용
  selector:
    app: nginx
  ports:
  - port: 80               # 클러스터 내부 포트
    targetPort: 80         # Pod 포트
    nodePort: 30080        # 외부에서 접근할 포트 (30000-32767)
```

## 작업 2: NodePort로 외부 접근

### 사전 준비

9강에서 남겨 둔 `nginx-deployment`가 그대로 떠 있었다.

```
$ kubectl apply -f nginx-deployment.yaml
deployment.apps/nginx-deployment unchanged

$ kubectl get pods -l app=nginx
NAME                                READY   STATUS    RESTARTS   AGE
nginx-deployment-66465c6c5d-9t9vf   1/1     Running   0          71m
nginx-deployment-66465c6c5d-cnwcw   1/1     Running   0          71m
nginx-deployment-66465c6c5d-qwgvt   1/1     Running   0          71m
```

### Service 생성과 확인

`PORT(S)`가 `80:30080`이다. 앞이 Service 포트, 뒤가 노드에 열린 포트다. `EXTERNAL-IP`는 NodePort에서도 `<none>`이다.

```
$ kubectl apply -f nginx-service-nodeport.yaml
service/nginx-nodeport created

$ kubectl get service nginx-nodeport
NAME             TYPE       CLUSTER-IP     EXTERNAL-IP   PORT(S)        AGE
nginx-nodeport   NodePort   10.107.14.26   <none>        80:30080/TCP   0s
```

강의에는 없지만 describe도 확인했다. 9강의 ClusterIP와 비교하면 `NodePort: 30080/TCP` 줄과 `External Traffic Policy` 줄이 더 있고, ClusterIP(`10.107.14.26`)와 `Endpoints`는 똑같이 있다. NodePort가 ClusterIP 기능을 포함한다는 뜻이다.

```
$ kubectl describe service nginx-nodeport
Name:                     nginx-nodeport
Namespace:                default
Labels:                   <none>
Annotations:              <none>
Selector:                 app=nginx
Type:                     NodePort
IP Family Policy:         SingleStack
IP Families:              IPv4
IP:                       10.107.14.26
IPs:                      10.107.14.26
Port:                     <unset>  80/TCP
TargetPort:               80/TCP
NodePort:                 <unset>  30080/TCP
Endpoints:                10.1.0.60:80,10.1.0.61:80,10.1.0.59:80
Session Affinity:         None
External Traffic Policy:  Cluster
Internal Traffic Policy:  Cluster
Events:                   <none>
```

### 클러스터 밖(내 PC)에서 접속

9강과 달리 임시 Pod를 띄우지 않고, Windows 터미널에서 바로 curl을 실행했다. 브라우저 대신 터미널로만 확인했다.

```
$ curl -s http://localhost:30080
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

경로 정리:

```
내 PC  ──▶  localhost:30080  ──▶  Service 10.107.14.26:80  ──▶  Pod 10.1.0.x:80
           (nodePort)             (port)                        (targetPort)
```

### 클러스터 안에서도 접속되는지 확인

강의에는 없는 확인이다. NodePort Service도 클러스터 안에서는 이름과 80번 포트로 접속된다. 응답 코드만 출력하게 했다.

```
$ kubectl run curl-test --image=curlimages/curl -i --rm --restart=Never --quiet -- curl -s -o /dev/null -w '%{http_code}\n' nginx-nodeport
200
```

(9강과 같은 이유로 실제 출력에는 `200`이 두 번 찍혔고, 한 번만 적었다.)

## 실습 정리

Service만 지웠다. 지운 뒤에는 `localhost:30080`이 응답하지 않는다(`000`은 curl이 연결하지 못했다는 뜻이다).

```
$ kubectl delete -f nginx-service-nodeport.yaml
service "nginx-nodeport" deleted from default namespace

$ curl -s -m 5 -o /dev/null -w '%{http_code}\n' http://localhost:30080
000

$ kubectl get svc,deploy
NAME                 TYPE        CLUSTER-IP   EXTERNAL-IP   PORT(S)   AGE
service/kubernetes   ClusterIP   10.96.0.1    <none>        443/TCP   22h

NAME                               READY   UP-TO-DATE   AVAILABLE   AGE
deployment.apps/nginx-deployment   3/3     3            3           71m
```

`nginx-deployment`는 11강에서 쓰므로 남겨 두었다.
