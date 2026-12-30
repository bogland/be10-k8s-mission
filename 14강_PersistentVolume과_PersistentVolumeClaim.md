# 14강 PersistentVolume과 PersistentVolumeClaim

실행 환경: Windows 11, Docker Desktop Kubernetes v1.36.1, 2026-12-30

사용 파일: [pv-local.yaml](pv-local.yaml), [pvc-local.yaml](pvc-local.yaml), [pod-with-pvc.yaml](pod-with-pvc.yaml)

## 작업 1~3: 파일 작성

`pv-local.yaml` (창고):

```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: local-pv
spec:
  capacity:
    storage: 1Gi                    # 스토리지 크기
  accessModes:
  - ReadWriteOnce                   # 접근 모드
  persistentVolumeReclaimPolicy: Retain  # 반환 정책
  storageClassName: manual          # 스토리지 클래스
  hostPath:                         # 로컬 경로 (테스트용)
    path: /data/pv-local
```

`pvc-local.yaml` (창고 요청서):

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: local-pvc
spec:
  accessModes:
  - ReadWriteOnce              # PV와 같은 모드
  resources:
    requests:
      storage: 500Mi           # 요청하는 용량 (PV보다 작거나 같아야 함)
  storageClassName: manual     # PV와 같은 클래스
```

`pod-with-pvc.yaml` (요청서를 들고 창고를 쓰는 Pod):

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: pvc-pod
spec:
  containers:
  - name: app
    image: nginx:1.25
    volumeMounts:
    - name: data-volume
      mountPath: /usr/share/nginx/html  # 컨테이너 내 마운트 경로
  volumes:
  - name: data-volume
    persistentVolumeClaim:
      claimName: local-pvc               # PVC 이름
```

## 작업 4: 스토리지 확인 및 테스트

### 순서대로 생성

강의에는 없지만 PV만 만든 시점의 상태를 먼저 확인했다. 아직 요청한 PVC가 없어서 `Available`이고 `CLAIM`이 비어 있다.

```
$ kubectl apply -f pv-local.yaml
persistentvolume/local-pv created

$ kubectl get pv
NAME       CAPACITY   ACCESS MODES   RECLAIM POLICY   STATUS      CLAIM   STORAGECLASS   VOLUMEATTRIBUTESCLASS   REASON   AGE
local-pv   1Gi        RWO            Retain           Available           manual         <unset>                          0s
```

```
$ kubectl apply -f pvc-local.yaml
persistentvolumeclaim/local-pvc created

$ kubectl apply -f pod-with-pvc.yaml
pod/pvc-pod created
```

### PV, PVC 상태 확인

PVC를 만들자 PV가 `Bound`로 바뀌고 `CLAIM`에 `default/local-pvc`가 들어갔다.

```
$ kubectl get pv
NAME       CAPACITY   ACCESS MODES   RECLAIM POLICY   STATUS   CLAIM               STORAGECLASS   VOLUMEATTRIBUTESCLASS   REASON   AGE
local-pv   1Gi        RWO            Retain           Bound    default/local-pvc   manual         <unset>                          2s

$ kubectl get pvc
NAME        STATUS   VOLUME     CAPACITY   ACCESS MODES   STORAGECLASS   VOLUMEATTRIBUTESCLASS   AGE
local-pvc   Bound    local-pv   1Gi        RWO            manual         <unset>                 2s
```

PVC는 500Mi를 요청했는데 `CAPACITY`는 `1Gi`로 나온다. PV를 쪼개 주는 것이 아니라 조건에 맞는 PV 하나를 통째로 연결하기 때문이다.

```
$ kubectl get pods -o wide
NAME      READY   STATUS    RESTARTS   AGE   IP          NODE             NOMINATED NODE   READINESS GATES
pvc-pod   1/1     Running   0          2s    10.1.0.71   docker-desktop   <none>           <none>
```

### 데이터 영속성 테스트

쓰기 전에 마운트 경로를 봤다(강의에 없는 확인). nginx 이미지에 원래 들어 있던 `index.html`이 보이지 않고 비어 있다. 볼륨을 마운트하면 그 경로의 원래 내용이 가려진다.

```
$ kubectl exec pvc-pod -- ls -la /usr/share/nginx/html
total 4
drwxr-xr-x 2 root root   40 Dec 30 08:07 .
drwxr-xr-x 3 root root 4096 May 14  2024 ..
```

1, 2. 데이터 쓰고 확인.

```
$ kubectl exec pvc-pod -- sh -c "echo 'Hello K8s' > /usr/share/nginx/html/index.html"

$ kubectl exec pvc-pod -- cat /usr/share/nginx/html/index.html
Hello K8s
```

nginx가 이 파일을 실제로 응답하는 것도 확인했다(강의에 없는 확인).

```
$ kubectl exec pvc-pod -- curl -s localhost
Hello K8s
```

3. Pod 삭제. PV와 PVC는 `Bound` 그대로 남아 있다.

```
$ kubectl delete pod pvc-pod
pod "pvc-pod" deleted from default namespace

$ kubectl get pv,pvc
NAME                        CAPACITY   ACCESS MODES   RECLAIM POLICY   STATUS   CLAIM               STORAGECLASS   VOLUMEATTRIBUTESCLASS   REASON   AGE
persistentvolume/local-pv   1Gi        RWO            Retain           Bound    default/local-pvc   manual         <unset>                          4s

NAME                              STATUS   VOLUME     CAPACITY   ACCESS MODES   STORAGECLASS   VOLUMEATTRIBUTESCLASS   AGE
persistentvolumeclaim/local-pvc   Bound    local-pv   1Gi        RWO            manual         <unset>                 4s
```

4, 5. Pod를 다시 만들고 확인. Pod IP가 `10.1.0.71`에서 `10.1.0.72`로 바뀐 새 Pod인데 데이터는 그대로다.

```
$ kubectl apply -f pod-with-pvc.yaml
pod/pvc-pod created

$ kubectl get pods -o wide
NAME      READY   STATUS    RESTARTS   AGE   IP          NODE             NOMINATED NODE   READINESS GATES
pvc-pod   1/1     Running   0          1s    10.1.0.72   docker-desktop   <none>           <none>

$ kubectl exec pvc-pod -- cat /usr/share/nginx/html/index.html
Hello K8s
```

5강의 `emptyDir`은 Pod가 지워지면 데이터도 같이 지워졌다. PV는 Pod와 수명이 따로라서 남는다.

## 실습 정리

Pod → PVC → PV 순서로 지웠다.

```
$ kubectl delete -f pod-with-pvc.yaml
pod "pvc-pod" deleted from default namespace

$ kubectl delete -f pvc-local.yaml
persistentvolumeclaim "local-pvc" deleted from default namespace
```

PVC를 지운 뒤의 PV. `Retain` 정책이라 PV는 지워지지 않고 `Released` 상태로 남았다. `CLAIM`에는 지워진 PVC의 이름이 그대로 적혀 있다.

```
$ kubectl get pv
NAME       CAPACITY   ACCESS MODES   RECLAIM POLICY   STATUS     CLAIM               STORAGECLASS   VOLUMEATTRIBUTESCLASS   REASON   AGE
local-pv   1Gi        RWO            Retain           Released   default/local-pvc   manual         <unset>                          8s
```

```
$ kubectl delete -f pv-local.yaml
persistentvolume "local-pv" deleted

$ kubectl get pv,pvc,pods
No resources found
```

## PV 상태 변화 정리

| 시점 | PV `STATUS` | `CLAIM` |
|---|---|---|
| PV만 생성 | `Available` | (비어 있음) |
| PVC 생성 | `Bound` | `default/local-pvc` |
| Pod 삭제 | `Bound` | `default/local-pvc` |
| PVC 삭제 | `Released` | `default/local-pvc` |

## 남은 것

PV 객체를 지워도 `hostPath`가 가리키던 노드의 `/data/pv-local` 폴더와 그 안의 `index.html`은 지워지지 않는다(PV는 그 폴더를 가리키는 정보일 뿐이다). Docker Desktop에서는 이 경로가 Windows가 아니라 Docker Desktop의 내부 리눅스 VM 안에 있다. 파일이 실제로 남아 있는지는 확인하지 않았고 지우지도 않았다. 같은 실습을 다시 하면 처음부터 `Hello K8s`가 보일 수 있다.
