# 1강 — Docker Desktop에 Kubernetes 설치

Docker Desktop에서 Kubernetes(kubeadm, 단일 노드)를 켠 뒤, 터미널에서 설치 상태를 확인한 결과입니다.

- 확인 날짜: 2026-12-30
- 환경: Windows 11, Docker Desktop (Docker Engine 29.8.0)

## 1. 현재 컨텍스트

```
$ kubectl config current-context
docker-desktop
```

## 2. 노드 상태

```
$ kubectl get nodes
NAME             STATUS   ROLES           AGE   VERSION
docker-desktop   Ready    control-plane   16h   v1.36.1
```

노드 `docker-desktop`이 `Ready` 상태입니다.

## 3. 클러스터 정보

```
$ kubectl cluster-info
Kubernetes control plane is running at https://127.0.0.1:6443
CoreDNS is running at https://127.0.0.1:6443/api/v1/namespaces/kube-system/services/kube-dns:dns/proxy

To further debug and diagnose cluster problems, use 'kubectl cluster-info dump'.
```

## 4. 버전

```
$ kubectl version
Client Version: v1.36.1
Kustomize Version: v5.8.1
Server Version: v1.36.1
```

```
$ docker version --format '{{.Client.Version}} / {{.Server.Version}}'
29.8.0 / 29.8.0
```

## 결과

Kubernetes 클러스터가 정상 설치되어 실행 중입니다.
