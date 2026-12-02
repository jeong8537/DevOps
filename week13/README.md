# 13주차: Argo CD 기반 GitOps 및 리소스 모니터링

클러스터 외부에 권한을 주지 않는 풀(Pull) 방식의 지속적 배포(CD)를 위해 Argo CD를 도입했습니다. Git 리포지토리를 단일 진실 공급원(SSOT)으로 삼아 클러스터 상태를 자동 동기화(Sync)하며, selfHeal과 prune 옵션으로 자가 치유 인프라를 구성했습니다. 또한, 시스템 모니터링을 위해 리소스 사용량을 시각화했습니다.

## 주요 실행 명령어
```bash
# Argo CD 네임스페이스 생성 및 설치
kubectl create namespace argocd
kubectl apply -n argocd --server-side -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml

# Argo CD 웹 UI 접속을 위한 포트 포워딩 및 초기 비밀번호 확인
kubectl port-forward svc/argocd-server -n argocd 8443:443
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d

# GitOps 기반 애플리케이션(guestbook) 등록
kubectl apply -f argocd-application.yaml

# Metrics Server 활성화 및 파드별 CPU/메모리(리소스) 사용량 확인
minikube addons enable metrics-server
kubectl top pods
```
