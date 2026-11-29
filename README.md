# JobShot

채용공고 캡처를 지원 일정과 나만의 취업 준비 계획으로 바꾸는 개인용 MCP 프로젝트.

> 현재 개발 버전: **0.5.0-dev.1** — 일정 중심으로 정리한 로컬 달력 UI.
> Windows·Codex 입력·서류 흐름, Google 전송·연결 해제·재연결과 로컬 대체 등록을 가상 자료로 확인했습니다. 새 복제본 설치·MCP 검사를 진행했으며 다른 사용자 PC와 공개 배포 검증은 남아 있습니다. [변경 내역과 적용 방법](docs/releases/0.5.0-dev.1.md)을 확인하세요.

## 목표하는 경험

별도 [웹 프로토타입](https://jobshot-web-prototype.vercel.app)에서 PC·모바일 화면을 둘러볼 수 있습니다. 가상 관리자와 예시 자료만 제공하며 실제 저장·AI 평가·Google 연동은 포함하지 않습니다. [소스와 배포 안내](web-prototype/README.md)를 확인하세요.

1. 사용자가 `개인 자료/`에 이력서·경험·프로젝트 자료를 등록합니다.
2. AI 대화에 채용공고 캡처를 주면 공고 정보와 개인 자료를 비교합니다.
3. 분석만 원하면 적합도와 근거를 보여주고 끝냅니다.
4. 사용자가 원할 때만 월간 달력에 등록하고 Google 캘린더로 보냅니다.
5. 요청한 공고에 맞춰 서류 초안과 문항별 평가를 별도 파일로 만듭니다.

개발자 서버는 운영하지 않습니다. 개인 자료 원본은 읽기 전용으로 다루고,
실제 공고·서류·인증 정보는 Git에 포함하지 않습니다.
AI에 전달되는 자료는 사용자가 선택한 AI 서비스에서 처리됩니다.
로컬 MCP가 실행된다고 AI 처리까지 오프라인이 되는 것은 아닙니다.

## 지금 시작할 수 있는 것

첫 Windows·Codex 미리보기는 **Google 계정 연결 없이 로컬 달력으로 시작**합니다. 공고 보관·분석·서류 작성에 Google Cloud 설정은 필요 없습니다. 로컬 일정도 사용자가 등록을 요청한 공고만 표시합니다. Google 전송이 필요할 때만 본인 프로젝트의 [Desktop OAuth 설정](docs/google-calendar.md)을 선택 연결합니다. 공용 JobShot OAuth 앱은 제공하지 않습니다.

```sh
git clone https://github.com/samuel426/jobshot-mcp.git
cd jobshot-mcp
```

Node.js 24에서 설치하고 빌드합니다.

```sh
npm ci
npm run build
node dist/cli.js --help
```

[설치·MCP 연결·공고 입력 안내](docs/getting-started.md)를 따라 연결하세요. 배포 준비 상태는 [검증 범위와 남은 조건](docs/release-readiness.md), 실제 자료 없는 체험은 [가상 자료 첫 사용](docs/first-use-preview.md)을 참고하세요.
현재 도구는 `profile_list`, `profile_read`, `posting_import`, `posting_list`, `posting_track`, `dashboard_build`, `posting_get`, `posting_save_analysis`, `application_save`, `calendar_preview`, `calendar_sync` 열한 가지입니다.
개인 자료는 UTF-8 TXT·MD·JSON, 공고 원본은 PNG·JPEG·WebP 한 장을 지원합니다.
프로젝트 폴더의 `inbox/`에 이미지를 저장하면 공고별 폴더에 원본 그대로 보관하고 긴 이미지는 별도로 분할합니다.
Windows에서는 캡처 후 `node dist/capture-cli.js --workspace "작업 폴더 절대 경로"`로 현재 클립보드 이미지를 한 번 저장할 수 있습니다.
보관한 공고 중 원하는 것만 로컬 달력에 등록하면 `dashboard/index.html`이 생성됩니다. 파일을 브라우저로 열면 현재 월·오늘·원문 링크를 확인할 수 있습니다. 외부 서버는 필요하지 않습니다.
[직무 적합도 저장 안내](docs/job-fit.md)에 따라 공고와 선택 자료를 비교한 근거를 저장할 수 있습니다.
[지원서류 저장 안내](docs/applications.md)에 따라 초안과 평가를 항상 함께 새 버전으로 보존합니다. 자소서는 항목별 점수·점수 근거·감점 이유, 이력서는 숫자 점수 없이 강점·부족한 근거·개선안을 보여줍니다.
[Google 연결 안내](docs/google-calendar.md)에 따라 Windows에서 본인 OAuth 설정으로 JobShot 전용 캘린더를 연결할 수 있습니다. 전송 미리보기는 계정 연결 없이 가능하며 실제 Google 전송은 별도 요청이 필요합니다. 연결·전송 실패나 충돌 시 해당 공고를 로컬 웹 달력에 자동 등록하고 Google 결과와 구분해 안내합니다. 로컬 달력은 서버 없이 HTML 파일로 열 수 있습니다.
실사용 지원 범위는 시작 안내를 확인하세요.
실제 자료를 공개 이슈나 PR에는 첨부하지 마세요.
AI에 프로젝트를 설명할 때는 [AGENTS.md](AGENTS.md)를 읽도록 요청하세요.

| 문서 | 내용 |
| --- | --- |
| [시작하기](docs/getting-started.md) | 현재 구현 설치·도구 호출·문제 해결 |
| [제품 요구사항](docs/requirements.md) | 첫 버전 범위와 사용자 흐름 |
| [단계별 로드맵](docs/roadmap.md) | 0~5단계 완료 조건 |
| [구조와 데이터](docs/architecture.md) | 로컬 파일, 공고 상태, 날짜 처리 |
| [평가 기준](docs/evaluation.md) | 직무 적합도·자소서 문항별 점수 |
| [개인 자료 관리](docs/privacy.md) | 원본 보존과 전송 범위 |
| [협업 안내](CONTRIBUTING.md) | 브랜치·커밋·PR 규칙 |
| [AI 사용 흐름 스킬](skills/jobshot-coach/SKILL.md) | 첫 사용, 공고 분석, 등록 안내 |

## 개발 확인

`npm run check`는 빌드, 가상 자료 기반 기능·stdio 통합 테스트,
문서 링크·평가 배점·개인 파일 Git 제외 규칙 검사를 실행합니다.
GitHub Actions에서도 Windows와 Linux에 같은 검사를 실행합니다.
테스트는 `tmp/`의 격리 폴더를 사용하며 실제 개인 자료를 읽지 않습니다.

## 공개 및 라이선스 상태

JobShot 소스는 [MIT 라이선스](LICENSE)로 제공합니다. 의존성은 각자의 라이선스를 따릅니다.
[제3자 의존성 안내](docs/third-party-notices.md)에 소스 설치 방식의 고지 위치와 Windows 이미지 처리 라이브러리 출처를 정리했습니다.
Windows·Codex용 소스 설치형 미리보기 배포를 준비 중이며, 현재 저장소를 정식 배포판으로 안내하지 않습니다.
[배포 준비와 지원 한계](docs/release-readiness.md), [미리보기 릴리스 초안](docs/releases/0.5-preview-draft.md)을 확인하세요. 초안은 공개 릴리스가 아닙니다.
