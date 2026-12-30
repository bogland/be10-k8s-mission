# 12강 ConfigMap 사용하기

실행 환경: Windows 11, Docker Desktop Kubernetes v1.36.1, 2026-12-30

사용 파일:

- [app-configmap.yaml](app-configmap.yaml): ConfigMap
- [pod-with-configmap.yaml](pod-with-configmap.yaml): 방법 1, 전체를 환경변수로 (`app-pod`)
- [pod-with-configmap-key.yaml](pod-with-configmap-key.yaml): 방법 2, 특정 키만 환경변수로 (`app-pod-key`)
- [pod-with-configmap-volume.yaml](pod-with-configmap-volume.yaml): 방법 3, 파일로 마운트 (`app-pod-volume`)

강의에서는 세 방법 모두 Pod 이름이 `app-pod`다. 세 개를 동시에 띄워 비교하려고 방법 2, 3은 파일과 Pod 이름을 따로 붙였다.

## 작업 1: ConfigMap 생성

`app-configmap.yaml`:

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
data:                      # 키-값 쌍으로 설정 저장
  APP_ENV: "development"
  APP_DEBUG: "true"
  DATABASE_HOST: "db-service"
  DATABASE_PORT: "5432"
```

```
$ kubectl apply -f app-configmap.yaml
configmap/app-config created

$ kubectl get configmap
NAME               DATA   AGE
app-config         4      0s
kube-root-ca.crt   1      22h
```

`DATA 4`는 키가 4개라는 뜻이다. `kube-root-ca.crt`는 클러스터가 네임스페이스마다 기본으로 만들어 두는 ConfigMap이다.

```
$ kubectl describe configmap app-config
Name:         app-config
Namespace:    default
Labels:       <none>
Annotations:  <none>

Data
====
APP_DEBUG:
----
true

APP_ENV:
----
development

DATABASE_HOST:
----
db-service

DATABASE_PORT:
----
5432


BinaryData
====

Events:  <none>
```

명령어로 만드는 방법(`kubectl create configmap ...`)은 참고용이라 실행하지 않았다.

## 작업 2: ConfigMap을 Pod에서 사용

```
$ kubectl apply -f pod-with-configmap.yaml
pod/app-pod created

$ kubectl apply -f pod-with-configmap-key.yaml
pod/app-pod-key created

$ kubectl apply -f pod-with-configmap-volume.yaml
pod/app-pod-volume created

$ kubectl get pods
NAME             READY   STATUS    RESTARTS   AGE
app-pod          1/1     Running   0          2s
app-pod-key      1/1     Running   0          2s
app-pod-volume   1/1     Running   0          2s
```

강의의 `kubectl exec -it app-pod -- bash`로 들어가 `echo` 하는 대신, 밖에서 `printenv`를 한 줄씩 실행했다.

### 방법 1: 모든 설정을 환경변수로 (`envFrom`)

ConfigMap의 키 4개가 모두 같은 이름의 환경변수로 들어갔다.

```
$ kubectl exec app-pod -- printenv APP_ENV
development

$ kubectl exec app-pod -- printenv DATABASE_HOST
db-service

$ kubectl exec app-pod -- env | grep -E "APP|DATABASE"
APP_DEBUG=true
APP_ENV=development
DATABASE_HOST=db-service
DATABASE_PORT=5432
```

### 방법 2: 특정 키만 환경변수로 (`env` + `configMapKeyRef`)

`APP_ENV` 키의 값이 `CUSTOM_ENV`라는 다른 이름으로 들어갔다. 고르지 않은 키는 들어가지 않으므로 `APP_ENV`라는 변수는 없다.

```
$ kubectl exec app-pod-key -- printenv CUSTOM_ENV
development

$ kubectl exec app-pod-key -- printenv APP_ENV
command terminated with exit code 1
```

### 방법 3: 파일로 마운트 (`volumes`)

키 하나가 파일 하나가 된다. 파일 이름이 키, 파일 내용이 값이다. 환경변수로는 들어가지 않는다.

```
$ kubectl exec app-pod-volume -- ls /etc/config/
APP_DEBUG
APP_ENV
DATABASE_HOST
DATABASE_PORT

$ kubectl exec app-pod-volume -- cat /etc/config/APP_ENV
development

$ kubectl exec app-pod-volume -- printenv APP_ENV
command terminated with exit code 1
```

## 작업 3: ConfigMap 관리

`kubectl get configmap app-config -o yaml`의 출력:

```
apiVersion: v1
data:
  APP_DEBUG: "true"
  APP_ENV: development
  DATABASE_HOST: db-service
  DATABASE_PORT: "5432"
kind: ConfigMap
metadata:
  annotations:
    kubectl.kubernetes.io/last-applied-configuration: |
      {"apiVersion":"v1","data":{"APP_DEBUG":"true","APP_ENV":"development","DATABASE_HOST":"db-service","DATABASE_PORT":"5432"},"kind":"ConfigMap","metadata":{"annotations":{},"name":"app-config","namespace":"default"}}
  creationTimestamp: "2026-12-30T07:20:06Z"
  name: app-config
  namespace: default
  resourceVersion: "87036"
  uid: 3d5fce30-46db-45d8-8488-ca3df8441ef2
```

### ConfigMap 수정이 실행 중인 Pod에 반영되는지 확인

강의의 `kubectl edit configmap app-config`는 편집기가 열리는 명령이라, 같은 일을 하는 `kubectl patch`로 `APP_ENV`를 `production`으로 바꿨다.

```
$ kubectl patch configmap app-config --type merge -p '{"data":{"APP_ENV":"production"}}'
configmap/app-config patched

$ kubectl get configmap app-config -o jsonpath={.data.APP_ENV}
production
```

수정 직후. 두 Pod 모두 옛 값이다.

```
$ kubectl exec app-pod -- printenv APP_ENV
development

$ kubectl exec app-pod-volume -- cat /etc/config/APP_ENV
development
```

5초마다 다시 확인했더니 약 1분 뒤 파일 쪽만 바뀌었다. 환경변수 쪽은 그대로다.

```
$ kubectl exec app-pod-volume -- cat /etc/config/APP_ENV
production

$ kubectl exec app-pod -- printenv APP_ENV
development
```

환경변수 방식의 Pod는 지우고 다시 만들어야 새 값이 들어간다.

```
$ kubectl delete pod app-pod
pod "app-pod" deleted from default namespace

$ kubectl apply -f pod-with-configmap.yaml
pod/app-pod created

$ kubectl exec app-pod -- printenv APP_ENV
production
```

| 방식 | ConfigMap 수정 후 실행 중인 Pod | 새 값을 받으려면 |
|---|---|---|
| 환경변수 (`envFrom`, `env`) | 바뀌지 않음 | Pod를 다시 만들어야 함 |
| 볼륨 마운트 | 약 1분 뒤 파일 내용이 바뀜 | 기다리면 됨 (앱이 파일을 다시 읽어야 함) |

환경변수는 컨테이너가 시작될 때 한 번 정해지고, 마운트된 파일은 kubelet이 주기적으로 맞춰 주기 때문이다.

`patch`는 클러스터만 바꿨으므로 `app-configmap.yaml` 파일은 `development` 그대로다.

## 실습 정리

```
$ kubectl delete -f pod-with-configmap.yaml -f pod-with-configmap-key.yaml -f pod-with-configmap-volume.yaml
pod "app-pod" deleted from default namespace
pod "app-pod-key" deleted from default namespace
pod "app-pod-volume" deleted from default namespace

$ kubectl delete -f app-configmap.yaml
configmap "app-config" deleted from default namespace

$ kubectl get pods,configmap
NAME                         DATA   AGE
configmap/kube-root-ca.crt   1      22h
```
