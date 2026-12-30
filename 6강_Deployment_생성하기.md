# 6강 — Deployment 생성하기

Deployment로 nginx Pod 3개를 띄우고 자동 복구를 확인한 뒤, 문제 하(장터)와 문제 중(정산)을 푼 결과입니다.

- 확인 날짜: 2026-12-30
- 환경: Windows 11, Docker Desktop, Kubernetes v1.36.1
- 사용한 파일: [nginx-deployment.yaml](nginx-deployment.yaml), [market.yaml](market.yaml), [payout.yaml](payout.yaml)

## 작업 1: Deployment YAML 작성

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
  labels:
    app: nginx
spec:
  replicas: 3
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
      - name: nginx
        image: nginx:1.25
        ports:
        - containerPort: 80
        resources:
          requests:
            memory: "64Mi"
            cpu: "100m"
          limits:
            memory: "128Mi"
            cpu: "200m"
```

## 작업 2: Deployment 생성 및 확인

```
$ kubectl apply -f nginx-deployment.yaml
deployment.apps/nginx-deployment created
```

```
$ kubectl get deployments
NAME               READY   UP-TO-DATE   AVAILABLE   AGE
nginx-deployment   3/3     3            3           2s
```

ReplicaSet은 만들지 않았는데 자동으로 생겼습니다.

```
$ kubectl get rs
NAME                          DESIRED   CURRENT   READY   AGE
nginx-deployment-66465c6c5d   3         3         3       2s
```

Pod 이름은 `Deployment 이름-ReplicaSet 해시-Pod 해시` 형태이고 3개가 모두 다릅니다.

```
$ kubectl get pods -l app=nginx
NAME                                READY   STATUS    RESTARTS   AGE
nginx-deployment-66465c6c5d-gz4zr   1/1     Running   0          2s
nginx-deployment-66465c6c5d-spb7b   1/1     Running   0          2s
nginx-deployment-66465c6c5d-t4hpt   1/1     Running   0          2s
```

### 자동 복구 테스트

Pod 하나(`gz4zr`)를 지웠더니 새 Pod(`4zrl8`)가 바로 생겨 3개가 유지됐습니다.

```
$ kubectl delete pod nginx-deployment-66465c6c5d-gz4zr
pod "nginx-deployment-66465c6c5d-gz4zr" deleted from default namespace
```

```
$ kubectl get pods -l app=nginx
NAME                                READY   STATUS    RESTARTS   AGE
nginx-deployment-66465c6c5d-4zrl8   1/1     Running   0          2s
nginx-deployment-66465c6c5d-spb7b   1/1     Running   0          5s
nginx-deployment-66465c6c5d-t4hpt   1/1     Running   0          5s
```

7강에서 그대로 쓰기 위해 `nginx-deployment`는 지우지 않고 남겨 두었습니다.

## 문제 하: 장터 앱을 띄우고 지워 보기

### Pod 개수 정하기

조건은 "Pod 하나가 없어져도 두 개는 남아야 한다"입니다. 하나가 빠진 순간에 2개가 남으려면 평소에 3개가 있어야 하므로 `replicas: 3`으로 정했습니다.

`nginx-deployment.yaml`을 복사해 이름과 `app` 라벨, 컨테이너 이름을 `market`으로 바꿨습니다.

```
$ kubectl apply -f market.yaml
deployment.apps/market created
```

```
$ kubectl get deploy,rs,pods -l app=market
NAME                     READY   UP-TO-DATE   AVAILABLE   AGE
deployment.apps/market   3/3     3            3           1s

NAME                                DESIRED   CURRENT   READY   AGE
replicaset.apps/market-55bd899448   3         3         3       1s

NAME                          READY   STATUS    RESTARTS   AGE
pod/market-55bd899448-l4dsj   1/1     Running   0          1s
pod/market-55bd899448-snsxc   1/1     Running   0          1s
pod/market-55bd899448-tmbdt   1/1     Running   0          1s
```

### 1) Pod 하나 지우기

```
$ kubectl delete pod market-55bd899448-l4dsj
pod "market-55bd899448-l4dsj" deleted from default namespace
```

```
$ kubectl get deploy,rs,pods -l app=market
NAME                     READY   UP-TO-DATE   AVAILABLE   AGE
deployment.apps/market   3/3     3            3           9s

NAME                                DESIRED   CURRENT   READY   AGE
replicaset.apps/market-55bd899448   3         3         3       9s

NAME                          READY   STATUS    RESTARTS   AGE
pod/market-55bd899448-dq2hh   1/1     Running   0          7s
pod/market-55bd899448-snsxc   1/1     Running   0          9s
pod/market-55bd899448-tmbdt   1/1     Running   0          9s
```

### 2) ReplicaSet 지우기

```
$ kubectl delete rs market-55bd899448
replicaset.apps "market-55bd899448" deleted from default namespace
```

```
$ kubectl get deploy,rs,pods -l app=market
NAME                     READY   UP-TO-DATE   AVAILABLE   AGE
deployment.apps/market   3/3     3            3           17s

NAME                                DESIRED   CURRENT   READY   AGE
replicaset.apps/market-55bd899448   3         3         3       8s

NAME                          READY   STATUS    RESTARTS   AGE
pod/market-55bd899448-5xqpf   1/1     Running   0          8s
pod/market-55bd899448-gmr9t   1/1     Running   0          8s
pod/market-55bd899448-kv7f2   1/1     Running   0          8s
```

### 3) Deployment 지우기

```
$ kubectl delete deployment market
deployment.apps "market" deleted from default namespace
```

```
$ kubectl get deploy,rs,pods -l app=market
No resources found in default namespace.
```

### 예상과 실제 비교

| 지운 것 | 예상 | 실제로 남은 것 |
|---|---|---|
| Pod 하나 | (직접 적기) | Deployment, ReplicaSet 그대로. 지운 Pod 대신 새 Pod `dq2hh`가 생겨 Pod 3개 |
| ReplicaSet | (직접 적기) | Deployment 그대로. ReplicaSet이 같은 이름으로 다시 생김(AGE 8s). Pod 3개는 전부 새것으로 바뀜 |
| Deployment | (직접 적기) | 아무것도 남지 않음. ReplicaSet과 Pod가 함께 삭제됨 |

정리하면 위에서 관리하는 쪽이 살아 있으면 아래쪽은 지워도 다시 만들어집니다. ReplicaSet이 Pod 수를 맞추고, Deployment가 ReplicaSet을 맞춥니다. ReplicaSet 이름이 다시 `55bd899448`인 것은 Pod 틀이 같아서 해시가 같기 때문입니다.

## 문제 중: 동료가 만든 정산 파일 검토하기

### 받은 파일 그대로 띄우기

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: payout
spec:
  replicas: 3
  selector:
    matchLabels:
      app: market
  template:
    metadata:
      labels:
        app: market
    spec:
      containers:
      - name: payout
        image: nginx:1.25 # 우리 앱 대신 쓰는 이미지
        ports:
        - containerPort: 80
```

장터(`market`)가 떠 있는 상태에서 적용했습니다. 오류 없이 뜹니다.

```
$ kubectl apply -f payout.yaml
deployment.apps/payout created
```

```
$ kubectl get deploy market payout
NAME     READY   UP-TO-DATE   AVAILABLE   AGE
market   3/3     3            3           3s
payout   3/3     3            3           1s
```

`app=market`으로 찾으면 장터 3개와 정산 3개가 섞여 나옵니다.

```
$ kubectl get pods -l app=market
NAME                      READY   STATUS    RESTARTS   AGE
market-55bd899448-jvmpv   1/1     Running   0          3s
market-55bd899448-rksqn   1/1     Running   0          3s
market-55bd899448-xs77v   1/1     Running   0          3s
payout-6cd897d869-49x2m   1/1     Running   0          1s
payout-6cd897d869-5dzgj   1/1     Running   0          1s
payout-6cd897d869-8t7kn   1/1     Running   0          1s
```

```
$ kubectl get pods -l app=payout
No resources found in default namespace.
```

### 잘못된 곳과 고친 까닭

| 잘못된 곳 | 고친 값 | 까닭 |
|---|---|---|
| `replicas: 3` | `replicas: 1` | 앱마다 시계가 있어 Pod 수만큼 정산이 돈다. 3개면 판매자에게 줄 돈을 세 번 계산한다 |
| `selector.matchLabels`의 `app: market` | `app: payout` | 장터와 같은 라벨이라 정산 Pod가 장터 Pod로 취급된다 |
| `template.metadata.labels`의 `app: market` | `app: payout` | selector와 맞춰야 하고, 장터용 Service가 생기면 손님 요청이 정산 Pod로도 간다 |
| `metadata.labels` 없음 | `app: payout` 추가 | Deployment 자체도 라벨로 찾을 수 있게 장터 파일과 같은 형식으로 맞췄다 |

### 고친 파일

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: payout
  labels:
    app: payout
spec:
  replicas: 1
  selector:
    matchLabels:
      app: payout
  template:
    metadata:
      labels:
        app: payout
    spec:
      containers:
      - name: payout
        image: nginx:1.25 # 우리 앱 대신 쓰는 이미지
        ports:
        - containerPort: 80
```

### 다시 띄우기

고친 파일을 그대로 적용하면 거부됩니다. Deployment의 `selector`는 만든 뒤에 바꿀 수 없습니다.

```
$ kubectl apply -f payout.yaml
The Deployment "payout" is invalid: spec.selector: Invalid value: {"matchLabels":{"app":"payout"}}: field is immutable
```

그래서 지우고 다시 만들었습니다.

```
$ kubectl delete deployment payout
deployment.apps "payout" deleted from default namespace
```

```
$ kubectl apply -f payout.yaml
deployment.apps/payout created
```

```
$ kubectl get deploy market payout
NAME     READY   UP-TO-DATE   AVAILABLE   AGE
market   3/3     3            3           5s
payout   1/1     1            1           1s
```

정산 Pod는 1개이고 `app=payout`으로만 잡힙니다.

```
$ kubectl get pods -l app=payout
NAME                      READY   STATUS    RESTARTS   AGE
payout-6bd9879867-glqkg   1/1     Running   0          2s
```

같은 시각에 `app=market`으로 조회한 결과입니다. 방금 지운 옛 정산 Pod 3개가 종료되는 중이라 `Completed`로 잠깐 보이고, 곧 사라집니다.

```
$ kubectl get pods -l app=market
NAME                      READY   STATUS      RESTARTS   AGE
market-55bd899448-jvmpv   1/1     Running     0          6s
market-55bd899448-rksqn   1/1     Running     0          6s
market-55bd899448-xs77v   1/1     Running     0          6s
payout-6cd897d869-49x2m   0/1     Completed   0          4s
payout-6cd897d869-5dzgj   0/1     Completed   0          4s
payout-6cd897d869-8t7kn   0/1     Completed   0          4s
```

### 문제 정리

```
$ kubectl delete -f payout.yaml
deployment.apps "payout" deleted from default namespace
```

```
$ kubectl delete -f market.yaml
deployment.apps "market" deleted from default namespace
```

## 결과

- Deployment가 ReplicaSet을, ReplicaSet이 Pod를 만들고 유지하는 것을 확인했습니다.
- 장터는 `replicas: 3`, 정산은 `replicas: 1`에 라벨 `app: payout`으로 정했습니다.
- `market`, `payout`은 삭제했고, `nginx-deployment`(Pod 3개)만 7강용으로 남아 있습니다.

```
$ kubectl get deploy,pods
NAME                               READY   UP-TO-DATE   AVAILABLE   AGE
deployment.apps/nginx-deployment   3/3     3            3           62s

NAME                                    READY   STATUS    RESTARTS   AGE
pod/nginx-deployment-66465c6c5d-4zrl8   1/1     Running   0          59s
pod/nginx-deployment-66465c6c5d-spb7b   1/1     Running   0          62s
pod/nginx-deployment-66465c6c5d-t4hpt   1/1     Running   0          62s
```
