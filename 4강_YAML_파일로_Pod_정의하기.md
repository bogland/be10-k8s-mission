# 4강 — YAML 파일로 Pod 정의하기

선언형 방식(`kubectl apply -f`)으로 nginx Pod를 만들고, 확인하고, 삭제한 결과입니다.

- 확인 날짜: 2026-12-30
- 환경: Windows 11, Docker Desktop, Kubernetes v1.36.1
- 사용한 파일: [nginx-pod.yaml](nginx-pod.yaml)

## 작업 1: Pod YAML 파일 작성

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx-pod
  labels:
    app: nginx
    environment: dev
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

## 작업 2: 선언형 방식으로 Pod 관리

### Pod 생성

```
$ kubectl apply -f nginx-pod.yaml
pod/nginx-pod created
```

### Pod 상태 확인 (-o wide)

```
$ kubectl get pods -o wide
NAME        READY   STATUS    RESTARTS   AGE   IP         NODE             NOMINATED NODE   READINESS GATES
nginx-pod   1/1     Running   0          13s   10.1.0.9   docker-desktop   <none>           <none>
```

Pod IP는 `10.1.0.9`, 실행 노드는 `docker-desktop`입니다.

### Pod YAML 확인

내가 쓴 20줄에 Kubernetes가 추가한 필드가 붙어 140줄 넘게 나옵니다.

```
$ kubectl get pod nginx-pod -o yaml
apiVersion: v1
kind: Pod
metadata:
  annotations:
    kubectl.kubernetes.io/last-applied-configuration: |
      {"apiVersion":"v1","kind":"Pod","metadata":{"annotations":{},"labels":{"app":"nginx","environment":"dev"},"name":"nginx-pod","namespace":"default"},"spec":{"containers":[{"image":"nginx:1.25","name":"nginx","ports":[{"containerPort":80}],"resources":{"limits":{"cpu":"200m","memory":"128Mi"},"requests":{"cpu":"100m","memory":"64Mi"}}}]}}
  creationTimestamp: "2026-12-30T00:49:42Z"
  generation: 1
  labels:
    app: nginx
    environment: dev
  name: nginx-pod
  namespace: default
  resourceVersion: "40750"
  uid: 1a0f9e2b-f319-4690-91f3-5e429f6d53ef
spec:
  containers:
  - image: nginx:1.25
    imagePullPolicy: IfNotPresent
    name: nginx
    ports:
    - containerPort: 80
      protocol: TCP
    resources:
      limits:
        cpu: 200m
        memory: 128Mi
      requests:
        cpu: 100m
        memory: 64Mi
    terminationMessagePath: /dev/termination-log
    terminationMessagePolicy: File
    volumeMounts:
    - mountPath: /var/run/secrets/kubernetes.io/serviceaccount
      name: kube-api-access-xcw57
      readOnly: true
  dnsPolicy: ClusterFirst
  enableServiceLinks: true
  nodeName: docker-desktop
  preemptionPolicy: PreemptLowerPriority
  priority: 0
  restartPolicy: Always
  schedulerName: default-scheduler
  securityContext: {}
  serviceAccount: default
  serviceAccountName: default
  terminationGracePeriodSeconds: 30
  tolerations:
  - effect: NoExecute
    key: node.kubernetes.io/not-ready
    operator: Exists
    tolerationSeconds: 300
  - effect: NoExecute
    key: node.kubernetes.io/unreachable
    operator: Exists
    tolerationSeconds: 300
  volumes:
  - name: kube-api-access-xcw57
    projected:
      defaultMode: 420
      sources:
      - serviceAccountToken:
          expirationSeconds: 3607
          path: token
      - configMap:
          items:
          - key: ca.crt
            path: ca.crt
          name: kube-root-ca.crt
      - downwardAPI:
          items:
          - fieldRef:
              apiVersion: v1
              fieldPath: metadata.namespace
            path: namespace
status:
  allocatedResources:
    cpu: 100m
    memory: 64Mi
  conditions:
  - lastProbeTime: null
    lastTransitionTime: "2026-12-30T00:49:43Z"
    observedGeneration: 1
    status: "True"
    type: PodReadyToStartContainers
  - lastProbeTime: null
    lastTransitionTime: "2026-12-30T00:49:42Z"
    observedGeneration: 1
    status: "True"
    type: Initialized
  - lastProbeTime: null
    lastTransitionTime: "2026-12-30T00:49:54Z"
    observedGeneration: 1
    status: "True"
    type: Ready
  - lastProbeTime: null
    lastTransitionTime: "2026-12-30T00:49:54Z"
    observedGeneration: 1
    status: "True"
    type: ContainersReady
  - lastProbeTime: null
    lastTransitionTime: "2026-12-30T00:49:42Z"
    observedGeneration: 1
    status: "True"
    type: PodScheduled
  containerStatuses:
  - allocatedResources:
      cpu: 100m
      memory: 64Mi
    containerID: docker://040d78cf48bd38d5382cabd7f88293093f7ab8b8c2975a57ea1da2b20466b29d
    image: nginx:1.25
    imageID: docker-pullable://nginx@sha256:a484819eb60211f5299034ac80f6a681b06f89e65866ce91f356ed7c72af059c
    lastState: {}
    name: nginx
    ready: true
    resources:
      limits:
        cpu: 200m
        memory: 128Mi
      requests:
        cpu: 100m
        memory: 64Mi
    restartCount: 0
    started: true
    state:
      running:
        startedAt: "2026-12-30T00:49:54Z"
    volumeMounts:
    - mountPath: /var/run/secrets/kubernetes.io/serviceaccount
      name: kube-api-access-xcw57
      readOnly: true
      recursiveReadOnly: Disabled
  hostIP: 192.168.65.3
  hostIPs:
  - ip: 192.168.65.3
  observedGeneration: 1
  phase: Running
  podIP: 10.1.0.9
  podIPs:
  - ip: 10.1.0.9
  qosClass: Burstable
  resources:
    limits:
      cpu: 200m
      memory: 128Mi
    requests:
      cpu: 100m
      memory: 64Mi
  startTime: "2026-12-30T00:49:42Z"
```

눈에 띄는 것:

- `requests`와 `limits`를 다르게 줘서 `qosClass`가 `Burstable`입니다. 3강의 Pod는 리소스 설정이 없어 `BestEffort`였습니다.
- `imagePullPolicy: IfNotPresent`, `restartPolicy: Always`는 쓰지 않았는데 기본값으로 채워졌습니다.

### 라벨로 Pod 필터링

```
$ kubectl get pods -l app=nginx
NAME        READY   STATUS    RESTARTS   AGE
nginx-pod   1/1     Running   0          13s
```

```
$ kubectl get pods -l environment=dev
NAME        READY   STATUS    RESTARTS   AGE
nginx-pod   1/1     Running   0          13s
```

없는 라벨 값으로 찾으면 아무것도 나오지 않습니다.

```
$ kubectl get pods -l environment=prod
No resources found in default namespace.
```

### Pod 삭제 (파일 기반)

```
$ kubectl delete -f nginx-pod.yaml
pod "nginx-pod" deleted from default namespace
```

```
$ kubectl get pods
No resources found in default namespace.
```

## 결과

- YAML 파일로 Pod를 만들고 같은 파일로 삭제했습니다.
- 라벨 `app=nginx`, `environment=dev`로 Pod가 조회되는 것을 확인했습니다.
- 삭제 후 `default` 네임스페이스에 Pod가 남아 있지 않습니다.
