---
name: kp-api-request-role
description: "KP 프로젝트의 API·Worker·GitHub App 권한 요청을 기존 Notion 양식으로 작성하거나 정정할 때 사용합니다."
metadata:
  version: "1.0.0"
---

# KP API 역할 요청 작성

작업 시작 시 프로젝트 루트 `AGENTS.md`와 연결된 `.agents/references/credential-and-local-config.md`를 읽습니다. 로컬 reference가 없으면 설치된 `kp-skill-manager`의 `kp-skill-install/references/credential-and-local-config.md`를 사용해 프로젝트 로컬 사본과 `AGENTS.md` 라우트를 준비합니다.

## 책임

Notion의 역할 요청 데이터베이스에 API, Worker, GitHub App, GCP 리소스 접근 권한 요청을 사용자가 기존에 검토해 온 형식으로 작성하거나 정정합니다. 권한을 실제로 부여하거나 API·CLI를 실행해 외부 상태를 바꾸는 작업은 이 Skill의 책임이 아닙니다.

## 기본 Notion 데이터베이스

기본 대상은 사용자가 지정한 [역할 요청 데이터베이스](https://app.notion.com/p/42a72aa850cf80748a86e80619d711c9)와 데이터 소스 `collection://42a72aa8-50cf-801e-98a5-000b752a9d82`입니다. 별도 대상을 지정하지 않으면 이 데이터베이스의 기존 페이지를 찾아 갱신하며, 중복 데이터베이스나 요청 페이지를 새로 만들지 않습니다.

## 작성 순서

1. 사용자가 지정한 Notion 데이터베이스와 보기에서 현재 스키마, 기존 페이지, 상태와 링크를 확인합니다. 같은 권한 요청이 있는지 먼저 찾아 중복 페이지를 만들지 않습니다.
2. 요청을 수행할 API·Worker·GitHub App 작업, 환경, project·organization, 저장소, 리소스, 바인딩 주체를 코드·설정·배포 정보 또는 사용자 제공 근거로 확인합니다. 확인하지 못한 값은 추측하지 않습니다.
3. 최소 권한과 리소스 범위를 공식 문서와 대조합니다. 실제 403이나 `PermissionDenied`가 관측되지 않았으면 실패한 작업과 권한 거부를 사실처럼 기록하지 않습니다. 권한이 이미 확인된 항목은 새 권한 요청 대신 보유 상태와 확인 명령을 기록합니다.
4. 데이터베이스의 제목 속성 `API`에는 실제 endpoint, API operation, Worker 또는 GitHub App 작업 이름을 기록합니다. `맥락` 속성에는 그 권한이 필요한 사용 시나리오를 기록합니다. 예: `workerAppDeployHosting` / `앱 구매 시 고객 Hosting 배포`.
5. CLI는 별도 컬럼에 넣지 않습니다. 각 권한 요청 본문에 해당 플랫폼의 CLI 명령을 코드블록으로 기록합니다. `gcloud` 명령에는 승인된 project, principal, 최소 role과 대상 리소스를 명시합니다. GitHub App 권한 변경과 설치 승인은 관리자 UI 절차로 구분하고, `gh` 명령은 이미 승인된 권한 안에서 저장소 범위 토큰과 권한을 확인하는 데 사용합니다.
6. 사용자가 지정한 Notion 데이터베이스에 페이지와 속성을 작성·갱신합니다. 기존 레코드의 상태를 실제 설정과 대조하고, `API`, `맥락`, 본문 양식, 코드블록, 근거 링크와 상태를 다시 읽어 결과가 저장됐는지 확인합니다.
7. 사용자가 지정한 Notion 데이터베이스에는 `요청 필요`, `후속 요청 필요`, `요청`, `보유 확인` 네 상태만 사용합니다. `확인 필요` 상태를 만들지 않습니다. 권한·선행 조건을 먼저 끝까지 조사한 뒤 증거에 따라 네 상태 중 하나로 갱신합니다. 한 경로가 막히면 다른 승인된 읽기 전용 경로를 찾고, 사용자가 확인하도록 넘기지 않습니다. 실제 권한의 부재를 단정할 수 없지만 관리자 확인이나 접근이 필요한 경우에는 그 근거와 필요한 관리자 조치를 본문에 적고 `요청 필요`로 분류합니다. 접근 권한을 새로 부여하거나 비밀 자격 증명을 가져와 우회하지 않습니다.

## 상태 의미와 확인 책임

- `요청 필요`(회색): 조사를 끝냈으며 권한이 없거나, 관리자 권한으로 확인·설정해야 다음 단계로 갈 수 있습니다. 실제 부재를 확인하지 못한 경우에는 이를 부재 사실처럼 쓰지 말고 확인이 막힌 이유와 필요한 관리자 조치를 적습니다. 아직 외부 요청을 보내기 전입니다.
- `후속 요청 필요`(노란색): 대상 Worker·Secret·프로젝트 설정 같은 선행 조건이 없어 지금은 권한 요청을 완료할 수 없습니다. 빠진 조건을 본문에 적습니다.
- `요청`(파란색): 관리자나 리소스 소유자에게 요청을 실제 전달했고 응답 또는 처리를 기다립니다. 요청 채널과 날짜를 본문에 남깁니다.
- `보유 확인`(초록색): 해당 환경의 실제 IAM 정책 또는 GitHub App 설치 권한에서 필요한 범위가 확인됐습니다.

Notion의 `상태` 속성에는 위 네 옵션만 둡니다. 에이전트의 조사 상태를 나타내는 별도 상태는 만들지 않습니다. 조사 후 분류가 달라지면 데이터베이스 속성과 해당 페이지 본문을 함께 갱신하고 다시 읽어 저장 결과를 확인합니다.

## 본문 양식

GCP 권한 요청에는 아래 구조를 그대로 사용합니다. 문장형 설명은 필요한 값으로 바꾸고 항목 순서는 유지합니다.

```text
용도: [이 권한이 필요한 실제 기능 또는 호출 흐름]
- 프로젝트: [DEV·PRD를 포함한 정확한 Google Cloud project ID]
- 바인딩 주체: [관측한 사용자·서비스 계정·WIF principal]
- 역할 [표시 이름]: [정확한 IAM role ID]
- 대상 [리소스 종류]: [서비스·Secret·데이터베이스 등] ([region이 있으면 region])
- gcloud CLI:
```

위 구조의 `gcloud CLI` 줄 다음에는 적용 및 확인 명령을 Bash 코드블록으로 둡니다. 조건부 또는 순서가 있는 변경은 같은 코드블록 안에 안전 조건을 주석으로 남깁니다. 아직 만들어지지 않은 Worker나 Secret에 바인딩할 명령은 선행 조건을 주석으로 명시합니다.

GitHub App 요청은 같은 구조를 유지하되 `- 역할 GitHub App 권한: [예: Contents: write]`, `- 대상 GitHub 저장소: [organization/repository]`, `- gh CLI:`를 사용합니다. 코드블록에는 App 소유자의 `Permissions & events` 설정 및 설치 소유자의 승인이 선행되어야 한다고 적고, 승인된 권한·저장소만 요청하는 설치 토큰 확인 명령을 넣습니다. 설치 토큰이나 JWT 값을 출력하지 않습니다.

요청 근거 링크가 있으면 본문 아래 `## 근거`에 저장소 코드·설정과 공식 문서 링크를 보존합니다. 이 양식에 없는 권한 분석 필드를 요청 본문에 임의로 덧붙이지 않습니다.

## 데이터와 권한 안전

- API 제목과 맥락의 의미를 서로 바꾸지 않습니다. API 제목은 실제 기술 구성요소·operation이고, 맥락은 사용자 관점의 목적입니다.
- 데이터베이스에 `CLI` 텍스트 속성이 있더라도 CLI 명령은 본문 코드블록에 두고 해당 속성을 새로 만들지 않습니다.
- 명령을 작성할 때 확인한 환경과 principal을 그대로 사용합니다. 이메일, project ID, repository, region, role을 추측하거나 넓은 `Owner`·`Editor` 권한으로 대체하지 않습니다.
- 실제 로그나 설정 근거가 없으면 403, 거부된 IAM permission, 권한 미보유를 주장하지 않습니다. 읽기 전용 확인을 끝낸 뒤에도 판정할 수 없는 항목은 정확한 차단 근거와 관리자 조치를 적고 `요청 필요`로 분류합니다. 이 상태만 보고 권한 자체가 없다고 단정하지 않습니다.
- IAM 변경 명령을 실행하지 않습니다. 권한을 부여하라는 별도 요청이 있으면 그 요청의 범위·환경·principal·대상·되돌리기 방법을 확인한 뒤 진행합니다.
- GitHub App의 등록 권한 변경과 새 설치 권한 승인은 `gh` CLI가 대신할 수 없습니다. App 소유자와 설치 조직 관리자의 UI 조치를 명확히 구분합니다.
- 이전 양식이나 속성 의미가 잘못 반영된 페이지는 삭제하지 말고 기존 식별자·상태·근거 링크를 보존하면서 요청된 필드와 본문을 수정합니다. 사용자가 명시적으로 철회·삭제를 요청한 경우에만 그 레코드 상태를 변경하거나 보관합니다.

## 사용하는 API·CLI·도구

| 구분 | API·CLI·도구 | 실제 사용 방식과 명령 | 공식 문서 |
| --- | --- | --- | --- |
| API | Notion MCP `notion_fetch`, `notion_query_data_sources`, `notion_notion_update_page`, `notion_notion_update_data_source` | 연결된 Notion 도구로 데이터베이스·페이지를 읽고, 사용자가 지정한 요청 양식 및 속성을 갱신합니다. 외부 HTTP endpoint를 직접 호출하지 않습니다. | [Notion API reference](https://developers.notion.com/reference) |
| CLI | Google Cloud CLI `gcloud` | 대상 리소스에 맞는 `gcloud projects add-iam-policy-binding`, `gcloud run services add-iam-policy-binding`, `gcloud secrets add-iam-policy-binding` 등으로 요청 명령을 작성하고, 대응하는 `get-iam-policy` 명령을 확인용으로 기록합니다. 요청 작성 단계에서는 실행하지 않습니다. | [gcloud IAM](https://cloud.google.com/sdk/gcloud/reference/iam) |
| CLI | GitHub CLI `gh api` | 이미 권한 승인을 마친 GitHub App JWT와 설치 ID가 제공된 실행 환경에서 `/app/installations/{installation_id}/access_tokens`를 호출해 저장소 한정 설치 토큰의 권한을 확인하는 명령을 기록합니다. 토큰 값을 출력하지 않습니다. | [gh api](https://cli.github.com/manual/gh_api), [Create an installation access token](https://docs.github.com/en/rest/apps/apps#create-an-installation-access-token-for-an-app) |
| CLI | `jq` | GitHub 설치 토큰 응답의 `permissions`, `repositories`, `expires_at`만 검사하도록 사용합니다. 토큰 필드는 출력하지 않습니다. | [jq manual](https://jqlang.org/manual/) |
| 기타 | 공식 IAM 문서·저장소 코드·설정 | 역할 ID, permission, project, service, principal과 resource scope를 교차 확인합니다. 근거가 없으면 요청 값을 확정하지 않습니다. | 해당 서비스의 IAM 문서 |
