# 12주차: GitHub Actions 기반 CI (지속적 통합) 파이프라인 구축
코드가 푸시(Push)되거나 PR(Pull Request)이 생성될 때마다 Ruff를 통한 코드 검사(Lint)와 unittest 기반 앱 동작 테스트가 자동으로 실행되도록 CI 워크플로를 구축했습니다. 이를 통과한 코드만 커밋 해시를 태그로 삼아 GHCR에 빌드 및 푸시되며, 브랜치 보호 규칙을 통해 오류가 있는 코드가 main에 합쳐지는 것을 원천 차단합니다.
## 주요 실행 명령어
```bash
# 로컬 환경에서 테스트 코드 실행 및 검증
python -m unittest discover -s tests -v

# 코드를 수정한 후 PR(Pull Request) 생성
git switch -c feature/ci-setup
git commit -am "CI 파이프라인 추가" && git push -u origin feature/ci-setup
gh pr create --fill

# GitHub Actions CI 검사 통과 대기 및 스쿼시 머지(Squash Merge)
gh pr checks --watch
gh pr merge --squash --delete-branch

# 터미널에서 워크플로 실행 상태 및 로그 확인
gh run list --limit 5
gh run view --log-failed
```
