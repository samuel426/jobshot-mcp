# JobShot

**채용공고 캡처 한 장으로 내 경험과 채용 요건을 비교하고, 마감일과 지원서류를 관리하세요.**

JobShot은 Windows에서 Codex와 함께 쓰는 로컬 MCP 서버입니다. Codex는 내가 고른 자료로 자소서와 이력서를 작성하고, JobShot은 공고 원본과 분석 근거, 서류 버전을 내 PC에 저장합니다.

[빠른 시작](#빠른-시작) · [Codex 연결](#codex-연결) · [첫 공고 분석](#첫-공고-분석) · [설치 없이 웹 데모 보기](https://jobshot-web-prototype.vercel.app)

![가상 공고로 만든 JobShot 로컬 달력. 이번 달과 7일 이내 마감 건수, 오늘 마감하는 공고와 원문 링크가 보입니다.](docs/images/calendar-preview.png)

*위 화면은 가상 공고로 만든 로컬 달력입니다. [웹 데모](https://jobshot-web-prototype.vercel.app)는 화면 체험용이며 저장·AI 분석·Google 연동은 지원하지 않습니다.*

## 빠른 시작

**Windows · [Git](https://git-scm.com/downloads/win) · [Node.js 24](https://nodejs.org/en/download/archive/v24) (npm 포함)**

PowerShell에서 설치할 위치로 이동한 뒤 아래 명령을 실행하세요. **샘플 실행에는 개인 자료, Codex, Google 계정이 필요 없습니다.**

```powershell
git clone https://github.com/samuel426/jobshot-mcp.git
Set-Location jobshot-mcp
npm ci
npm run check:release
```

마지막 명령이 빌드와 샘플 생성을 함께 수행합니다. `PASS`가 나오면 `Sample workspace`에 표시된 폴더를 열어 보세요.

- **샘플 달력** — `dashboard/index.html`을 브라우저로 열면 **날짜 미정 · 상시 채용**에 가상기업의 백엔드 개발 공고가 1건 보입니다.
- **샘플 이력서** — `공고/` 아래 `지원서류/`에서 평가가 담긴 `초안.md` 두 버전을 확인할 수 있습니다.

샘플은 실행할 때마다 새 `tmp/release-smoke-*` 폴더에 생깁니다. [가상 자료로 대화까지 연습하기](docs/first-use-preview.md)

<details>
<summary>설치나 샘플 실행이 멈췄다면</summary>

- `git --version`과 `node -v`로 Git과 Node.js 24가 설치됐는지 확인하세요. 방금 설치했다면 PowerShell을 다시 여세요.
- `dashboard_build`에서 `IO_ERROR`가 나오면 설치 폴더의 쓰기 권한과 파일 사용 여부를 확인한 뒤 `npm run check:release`를 다시 실행하세요.

[설치 및 오류 해결 안내](docs/getting-started.md)

</details>

## Codex 연결

Codex에서 직접 분석하려면 설치한 `jobshot-mcp` 폴더를 연결하세요. 아래 설정에서 `dist/cli.js`는 실행 파일이고 `--workspace` 뒤의 폴더는 공고와 서류를 보관할 위치입니다.

1. 설치 폴더에서 `Get-Location`으로 절대 경로를 확인합니다.
2. 설치 폴더에 `.codex/config.toml`을 만들거나 기존 파일에 아래 항목만 추가합니다. **두 곳의 `C:/work/jobshot-mcp`를 모두 실제 설치 경로로 바꾸세요.** 경로 구분자는 `/`를 사용합니다.

   ```toml
   [mcp_servers.jobshot]
   command = "node"
   args = ["C:/work/jobshot-mcp/dist/cli.js", "--workspace", "C:/work/jobshot-mcp"]
   ```

3. Codex에서 설치 폴더를 프로젝트로 엽니다. 설정을 검토하고 프로젝트를 신뢰한 뒤 새 대화에서 아래 요청을 보내세요. Codex가 서버를 직접 실행합니다.

```text
AGENTS.md와 skills/jobshot-coach/SKILL.md를 읽고,
JobShot의 profile_list로 개인 자료 목록만 보여줘.
```

파일 목록이나 빈 목록이 돌아오면 연결된 것입니다. 도구가 보이지 않으면 [연결 문제 해결](docs/getting-started.md#설정했는데-jobshot-도구가-보이지-않을-때)을 확인하세요.

## 첫 공고 분석

설치 폴더에 공고 캡처를 `inbox/공고.png`로, 비교할 경험을 `개인 자료/경험.md`로 저장하세요. AI에 전달한 내용은 사용하는 AI 서비스에서 처리합니다. [개인 자료 관리 안내](docs/privacy.md)

같은 대화에서 다음과 같이 요청하세요.

```text
inbox의 공고.png를 보관하고 개인 자료 중 경험.md만 읽어줘.
필수 요건별로 내 경험이 맞는 부분과 근거가 부족한 부분을 알려줘.
확인할 수 없는 마감일은 미정으로 남겨줘.
```

분석만 요청하면 일정은 등록되지 않습니다. 이어서 필요한 작업을 선택하세요.

| Codex에 보낼 요청 | 확인할 결과 |
| --- | --- |
| 이 공고를 로컬 달력에 등록해줘. | 설치 폴더의 `dashboard/index.html`에서 마감일 확인 |
| 경험.md로 직무 관련 경험을 공백 포함 500자 이내 자소서로 작성해줘. | 문항별 참고 점수, 근거, 감점 또는 평가 유보 이유와 개선안 |
| 경험.md를 바탕으로 이 직무에 맞는 이력서를 작성해줘. | 항목별 강점, 부족한 근거와 개선안 |

[지원서류](docs/applications.md)를 수정하면 `공고/` 아래 해당 공고의 `지원서류/`에 초안과 평가를 새 버전으로 저장합니다. [평가 기준](docs/evaluation.md)에 따른 점수는 합격 확률을 나타내지 않습니다.

## 사용 전 알아두기

- **입력 형식** — 공고는 PNG·JPEG·WebP 한 장, 개인 자료는 UTF-8 TXT·MD·JSON을 지원합니다. 긴 공고는 원본을 보존하고 읽기 쉽게 나눕니다.
- **개인 자료** — 원본은 읽기 전용입니다. 실제 자료·공고·인증 정보는 공개 이슈나 PR에 올리지 마세요.
- **Google 캘린더** — [개인 OAuth 연결](docs/google-calendar.md) 후 별도로 요청한 공고만 전송합니다. 연결·전송 실패나 충돌 시 해당 공고를 로컬 달력에 자동 등록하고 두 결과를 구분해 안내합니다.
- **지원 범위** — Windows·Codex용 소스 설치 미리보기(`0.5.0-dev.1`)입니다. 다른 사용자 PC에서의 설치와 휴대전화에서의 로컬 달력 사용은 아직 검증하지 않았습니다. [배포 준비 현황](docs/release-readiness.md)

<details>
<summary>개발 및 기여</summary>

`npm run check`로 빌드, 자동 테스트, 문서 링크, 평가 배점과 개인 파일 Git 제외 규칙을 검사합니다.

[제품 요구사항](docs/requirements.md) · [구조와 데이터](docs/architecture.md) · [로드맵](docs/roadmap.md) · [기여 방법](CONTRIBUTING.md) · [AI 작업 지침](AGENTS.md) · [사용 스킬](skills/jobshot-coach/SKILL.md)

</details>

[MIT 라이선스](LICENSE) · [제3자 의존성 고지](docs/third-party-notices.md)
