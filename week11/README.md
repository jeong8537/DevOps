# 11주차: 쿠버네티스 설정 분리 및 상태 점검 (Health Check)
환경 설정(DB 정보, 색상 등)을 컨테이너 이미지에서 분리하여 ConfigMap과 Secret으로 관리합니다. 또한, 쿠버네티스의 헬스 체크 기능(readinessProbe, livenessProbe)을 도입하여 파드(Pod)의 상태를 실시간으로 점검하고 무중단 배포의 안정성을 확보했습니다.
## 주요 실행 명령어
```bash
# ConfigMap 및 Secret 생성 후 클러스터에 적용
kubectl apply -f k8s/configmap.yaml
kubectl apply -f k8s/secret.yaml

# 설정 변경 후 기존 Deployment 재시작 (새 설정 적용)
kubectl rollout restart deployment guestbook

# 트러블슈팅 3단계 (상태 인지 -> 이벤트 분석 -> 로그 확인)
kubectl get pods
kubectl describe pod <pod-name>
kubectl logs <pod-name> --previous # 죽었던 컨테이너의 이전 로그 확인
```
