# 13강 Secret 사용하기

실행 환경: Windows 11, Docker Desktop Kubernetes v1.36.1, 2026-12-30

사용 파일:

- [db-secret.yaml](db-secret.yaml): Secret
- [pod-with-secret.yaml](pod-with-secret.yaml): 특정 키를 환경변수로 (`db-app-pod`)
- [pod-with-secret-volume.yaml](pod-with-secret-volume.yaml): 파일로 마운트 (`db-app-pod-volume`)

이 문서와 `db-secret.yaml`에 나오는 `admin`, `secretpassword123`, `secretpass123`은 강의에 적힌 예제 값이고, 실제로 쓰는 비밀번호가 아니다.

## 작업 1: 명령어로 Secret 생성

```
$ kubectl create secret generic db-secret --from-literal=username=admin --from-literal=password=secretpassword123
secret/db-secret created

$ kubectl get secret db-secret
NAME        TYPE     DATA   AGE
db-secret   Opaque   2      0s
```

평문으로 넣었는데 저장된 값은 base64로 바뀌어 있다.

```
$ kubectl get secret db-secret -o yaml
apiVersion: v1
data:
  password: c2VjcmV0cGFzc3dvcmQxMjM=
  username: YWRtaW4=
kind: Secret
metadata:
  creationTimestamp: "2026-12-30T07:36:26Z"
  name: db-secret
  namespace: default
  resourceVersion: "88974"
  uid: f952d095-8980-4364-bf80-44d3f5463669
type: Opaque
```

디코딩하면 원래 값이 그대로 나온다. 암호화가 아니라는 것이 여기서 확인된다.

```
$ kubectl get secret db-secret -o jsonpath='{.data.username}' | base64 -d
admin

$ kubectl get secret db-secret -o jsonpath='{.data.password}' | base64 -d
secretpassword123
```

강의에는 없지만 describe도 확인했다. ConfigMap과 달리 값은 보여 주지 않고 크기만 나온다.

```
$ kubectl describe secret db-secret
Name:         db-secret
Namespace:    default
Labels:       <none>
Annotations:  <none>

Type:  Opaque

Data
====
password:  17 bytes
username:  5 bytes
```

작업 2에서 같은 이름으로 YAML을 적용하기 위해 지웠다.

```
$ kubectl delete secret db-secret
secret "db-secret" deleted from default namespace
```

## 작업 2: YAML로 Secret 정의

### base64 인코딩

```
$ echo -n "admin" | base64
YWRtaW4=

$ echo -n "secretpass123" | base64
c2VjcmV0cGFzczEyMw==
```

`-n`을 빼면 줄바꿈이 포함돼 다른 값이 나온다.

```
$ echo "admin" | base64
YWRtaW4K
```

### 적용

`db-secret.yaml`:

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: db-secret
type: Opaque                 # 일반적인 Secret 타입
data:
  # base64 인코딩된 값 (강의 예제용 값)
  username: YWRtaW4=           # admin
  password: c2VjcmV0cGFzczEyMw==  # secretpass123
```

강의에서 작업 1의 비밀번호는 `secretpassword123`, 작업 2는 `secretpass123`으로 서로 다르다. 강의에 적힌 대로 따랐으므로 이 시점부터 비밀번호는 `secretpass123`이다.

```
$ kubectl apply -f db-secret.yaml
secret/db-secret created
```

`kubectl get secret db-secret -o yaml`의 출력:

```
apiVersion: v1
data:
  password: c2VjcmV0cGFzczEyMw==
  username: YWRtaW4=
kind: Secret
metadata:
  annotations:
    kubectl.kubernetes.io/last-applied-configuration: |
      {"apiVersion":"v1","data":{"password":"c2VjcmV0cGFzczEyMw==","username":"YWRtaW4="},"kind":"Secret","metadata":{"annotations":{},"name":"db-secret","namespace":"default"},"type":"Opaque"}
  creationTimestamp: "2026-12-30T07:36:28Z"
  name: db-secret
  namespace: default
  resourceVersion: "88978"
  uid: 52534239-463d-46e8-896b-183bf1591665
type: Opaque
```

`kubectl apply`로 만들면 `last-applied-configuration` annotation에 Secret 내용이 한 번 더 들어간다.

`stringData`(평문으로 적는 방식)는 실행하지 않았다.

## 작업 3: Secret을 Pod에서 사용

```
$ kubectl apply -f pod-with-secret.yaml
pod/db-app-pod created

$ kubectl apply -f pod-with-secret-volume.yaml
pod/db-app-pod-volume created

$ kubectl get pods
NAME                READY   STATUS    RESTARTS   AGE
db-app-pod          1/1     Running   0          1s
db-app-pod-volume   1/1     Running   0          1s
```

### 환경변수로 (`secretKeyRef`)

Pod 안에서는 base64가 풀린 원래 값으로 들어 있다.

```
$ kubectl exec db-app-pod -- printenv DB_USERNAME
admin

$ kubectl exec db-app-pod -- printenv DB_PASSWORD
secretpass123
```

강의의 출력 예시는 `development`, `db-service`로 적혀 있는데, 12강 ConfigMap의 값이 잘못 들어간 것으로 보인다. 실제 출력은 위와 같다.

`describe pod`에서는 값이 보이지 않고 어느 Secret의 어느 키인지만 나온다.

```
$ kubectl describe pod db-app-pod | grep -A3 Environment
    Environment:
      DB_USERNAME:  <set to the key 'username' in secret 'db-secret'>  Optional: false
      DB_PASSWORD:  <set to the key 'password' in secret 'db-secret'>  Optional: false
    Mounts:
```

`envFrom` + `secretRef`(전체를 환경변수로)는 실행하지 않았다.

### 파일로 마운트

키 하나가 파일 하나가 되고, 내용은 base64가 풀린 값이다.

```
$ kubectl exec db-app-pod-volume -- ls /etc/secrets
password
username

$ kubectl exec db-app-pod-volume -- cat /etc/secrets/username
admin

$ kubectl exec db-app-pod-volume -- cat /etc/secrets/password
secretpass123
```

강의에는 없는 확인 두 가지. 마운트된 곳은 디스크가 아니라 메모리(`tmpfs`)이고, `readOnly: true`라서 쓸 수 없다.

```
$ kubectl exec db-app-pod-volume -- df -h /etc/secrets
Filesystem      Size  Used Avail Use% Mounted on
tmpfs           7.4G  8.0K  7.4G   1% /etc/secrets

$ kubectl exec db-app-pod-volume -- touch /etc/secrets/x
touch: cannot touch '/etc/secrets/x': Read-only file system
command terminated with exit code 1
```

## 값이 보이는 곳과 안 보이는 곳

| 확인 방법 | 값이 보이는가 |
|---|---|
| `kubectl describe secret` | 아니오 (크기만) |
| `kubectl describe pod` | 아니오 (Secret 이름과 키만) |
| `kubectl get secret -o yaml` | base64로 보임 → 디코딩하면 원래 값 |
| Pod 안의 환경변수, 마운트된 파일 | 원래 값 그대로 |

`describe`가 가려 주는 것은 화면에 실수로 노출되는 것을 막는 정도다. `get secret` 권한이 있거나 Pod에 `exec`할 수 있으면 값을 읽을 수 있다.

## Secret 타입 (참고)

`kubernetes.io/dockerconfigjson`, `kubernetes.io/tls`, `kubernetes.io/service-account-token`은 강의에서 참고 예시로만 다뤄서 실행하지 않았다.

## 실습 정리

```
$ kubectl delete -f pod-with-secret.yaml -f pod-with-secret-volume.yaml
pod "db-app-pod" deleted from default namespace
pod "db-app-pod-volume" deleted from default namespace

$ kubectl delete -f db-secret.yaml
secret "db-secret" deleted from default namespace

$ kubectl get pods,secret
No resources found in default namespace.
```
