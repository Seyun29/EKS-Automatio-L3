---
inclusion: auto
---
# MCP 우선 활용 규칙
사용자가 EKS 또는 GitHub 관련 작업을 요청할 때, CLI 명령어나 직접 API 호출보다 MCP 도구를 우선적으로 사용한다.
## EKS 관련 작업
EKS 클러스터, Kubernetes 리소스, Pod, 배포, 서비스 등에 대한 요청 시:
- `kubectl` 명령어 대신 EKS MCP 도구를 사용한다
  - 리소스 조회: `list_k8s_resources`, `manage_k8s_resource` (read)
  - 리소스 생성/수정/삭제: `manage_k8s_resource`, `apply_yaml`
  - Pod 로그: `get_pod_logs`
  - 이벤트 조회: `get_k8s_events`
  - 메트릭: `get_cloudwatch_metrics`
  - CloudWatch 로그: `get_cloudwatch_logs`
  - 클러스터 생성: `manage_eks_stacks`
  - 매니페스트 생성: `generate_app_manifest`
- `aws eks` CLI 명령어 대신 EKS MCP 도구를 사용한다
- EKS 관련 문서가 필요하면 `aws-docs` MCP를 활용한다
- 트러블슈팅 시 `search_eks_troubleshoot_guide`를 먼저 참고한다
## GitHub 관련 작업
GitHub 리포지토리, 이슈, PR, 브랜치 등에 대한 요청 시:
- `gh` CLI나 `git` 명령어보다 GitHub MCP 도구가 있으면 우선 사용한다
- GitHub MCP가 설정되어 있지 않은 경우, 사용자에게 GitHub MCP 서버 추가를 제안한다:
  ```json
  {
    "github": {
      "command": "docker",
      "args": ["run", "-i", "--rm", "-e", "GITHUB_PERSONAL_ACCESS_TOKEN", "ghcr.io/github/github-mcp-server"],
      "env": {
        "GITHUB_PERSONAL_ACCESS_TOKEN": "<your-token>"
      }
    }
  }
  ```
## 일반 원칙
- MCP 도구가 존재하는 작업은 항상 MCP를 먼저 시도한다
- MCP로 해결이 안 되는 경우에만 CLI fallback을 사용한다
- 작업 전 사용 가능한 MCP 도구를 확인하고 가장 적합한 도구를 선택한다