# 설치 파일 모음

여러 프로그램의 설치 파일과 버전 정보를 프로그램별 폴더로 나눠 올리는 곳입니다.
설치 파일은 [Releases](https://github.com/nanumhn/release/releases)에 프로그램 이름이 붙은 태그로 올라갑니다.

| 프로그램 | 폴더 | 최신 버전 |
|---|---|---|
| Muse 자동 승인 도우미 | [muse-auto-approver-releases](muse-auto-approver-releases/) | 3.12.2 |
| 앤블 발행 에이전트 | [nblog-agent-releases](nblog-agent-releases/) | 0.1.55 |
| 앤블 AI 워커 (관리자용) | [nblog-ai-worker-releases](nblog-ai-worker-releases/) | 0.1.80 |

## 폴더 규칙
- `<프로그램>-releases/README.md`: 설치 방법과 버전 이력
- `<프로그램>-releases/latest.json`: 프로그램별 최신 버전 정보. 자동 업데이트 사용 여부는 프로그램마다 다릅니다.
- Releases 태그: `<프로그램>-v<버전>` (예: `muse-auto-approver-v2.5.0`)
