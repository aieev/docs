# AirCloud Docs 프로젝트 규칙

## 프로젝트 구조

```
docs/
├── CLAUDE.md                           # 이 파일
├── references/
│   └── api-reference.md                # API 스펙 참고 자료 (마크다운 원본)
└── aircloud-sp/                        # Mintlify 문서 사이트 루트
    ├── docs.json                       # 네비게이션, 테마, 로고 등 전체 설정
    ├── api-reference/
    │   ├── openapi.json                # OpenAPI 3.1.0 스펙 (영어)
    │   ├── openapi-ko.json             # OpenAPI 3.1.0 스펙 (한국어)
    │   ├── introduction.mdx            # API 개요 페이지 (영어)
    │   ├── endpoint/                   # 영어 엔드포인트 MDX 페이지
    │   │   ├── list-endpoints.mdx
    │   │   ├── get-endpoint.mdx
    │   │   └── ...
    │   └── ko/
    │       ├── introduction.mdx        # API 개요 페이지 (한국어)
    │       └── endpoint/              # 한국어 엔드포인트 MDX 페이지
    │           └── ...
    ├── docs/                           # 일반 문서 (영어)
    │   ├── index.mdx
    │   ├── quickstart.mdx
    │   ├── support/
    │   │   └── release-notes.mdx       # 문서 릴리즈 노트 (영어)
    │   ├── images/                     # 문서에 사용되는 이미지
    │   │   ├── quickstart/             # Quickstart 관련 스크린샷
    │   │   └── air-container/          # Air Container 배포 플로우 스크린샷
    │   └── ko/                         # 일반 문서 (한국어)
    │       └── support/
    │           └── release-notes.mdx   # 문서 릴리즈 노트 (한국어)
    ├── models/
    │   ├── index.mdx                   # 모델 목록 페이지 (영어)
    │   ├── qwen3-tts.mdx               # 모델 상세 페이지
    │   ├── qwen3-5-9b.mdx
    │   ├── qwen3-5-35b-a3b.mdx
    │   └── ko/
    │       ├── index.mdx               # 모델 목록 페이지 (한국어)
    │       ├── qwen3-tts.mdx
    │       ├── qwen3-5-9b.mdx
    │       └── qwen3-5-35b-a3b.mdx
    ├── release-notes/
    │   ├── index.mdx                   # 제품 릴리즈 노트 (영어) — 상단 탭
    │   └── ko/
    │       └── index.mdx               # 제품 릴리즈 노트 (한국어) — 상단 탭
    ├── logo/
    └── images/
```

## 버전: 새 AirCloud와 기존 AirCloud(ap-1) (2026-12~)

- `docs.json`의 `navigation.languages[].versions[]`에 버전이 두 개 있다. 첫 번째 「New AirCloud / 새 AirCloud」가 기본이고, 두 번째 「Current AirCloud (ap-1) / 기존 AirCloud (ap-1)」는 옛 문서를 얼려 둔 것이다. 버전 메뉴는 사이드바 아래에 있다.
- 새 문서는 기본 주소(`docs/…`, `docs/ko/…`, `api-reference/…`)를 쓴다. 기준 환경은 console.ap3.aieev.cloud(prod 세트 3)이고, 관리 API 주소는 `https://api.ap3.aieev.cloud/external/api/v1`이다.
- 옛 문서는 `legacy/` 아래에 통째로 있다(`legacy/docs/…`, `legacy/api-reference/…`). **고치지 않는다.** 마이그레이션이 끝나면 `legacy/`와 두 번째 버전을 지운다.
- legacy 페이지는 모두 frontmatter에 `noindex: true`가 있다. 검색엔진, 사이트맵, llms.txt에서 빠지고 버전 메뉴로만 보인다. 옛 기능 설명을 AI가 새 문서와 섞어 읽지 않게 하려는 것이니, legacy에 페이지를 더하면 이 줄도 넣는다.
- 옛 주소는 `docs.json`의 `redirects`가 새 페이지로 보낸다. 페이지를 옮기거나 지우면 리다이렉트도 맞춘다.
- 위의 「프로젝트 구조」와 아래 모델 페이지의 ap-1 링크 규칙은 옛 구조 기준이다. 새 문서의 그룹은 시작하기, Air Container, Air API, 스토리지, 프로젝트, 조직과 계정, CLI, 레퍼런스, 지원이다.

## 스크린샷

- 콘솔 화면은 ap3 콘솔에서 브라우저 틀 없이 UI 영역만 찍는다. 파일은 `images/console/{ko,en}/<id>.webp`이고, ko 페이지에는 ko 이미지, en 페이지에는 en 이미지를 넣는다.
- 페이지에는 찍을 조건을 적은 주석과 이미지를 함께 둔다. 다시 찍을 때 주석을 보고 같은 상태를 만든다.

```mdx
{/* SCREENSHOT: <id> | <콘솔 경로> | <무엇이 보이게 찍을지> */}
<Frame>
  <img src="/images/console/ko/<id>.webp" alt="화면 설명" />
</Frame>
```

- 실명, 개인 메일, 계정 이름은 예시 값으로 바꿔 찍는다. API 키, 토큰, S3 시크릿 원문은 가리고, 찍은 뒤 시험용 키와 토큰은 지운다.

## API 문서 핵심 규칙

### openapi 스펙 파일은 영어/한국어 분리 (파일명으로 구분)

- **영어**: `api-reference/openapi.json`
- **한국어**: `api-reference/openapi-ko.json`
- 두 파일은 **같은 폴더**(`api-reference/`)에 위치하되 **파일명이 다름**
- 두 파일의 `paths`, `components/schemas` 구조(필드명, 타입, example 등)는 **반드시 동일**하게 유지
- 차이나는 것은 `description`, `summary`, `tags.description` 등 **텍스트 설명만**
- API 추가/변경 시 **양쪽 파일 모두 수정** 필수

> **주의: `openapi.json`이라는 이름의 파일이 하위 폴더에 여러 개 있으면 Mintlify가 충돌을 일으킴.**
> 같은 이름(`openapi.json`)을 `api-reference/`와 `api-reference/ko/`에 각각 두면
> Mintlify가 둘 다 스캔하여 한국어 스펙이 영어 페이지에도 적용되는 버그가 발생함.
> 반드시 **파일명을 다르게** (`openapi.json` vs `openapi-ko.json`) 해야 함.

### MDX 파일은 영어/한국어 각각 생성 — 양쪽 모두 openapi 파일 경로 명시 필수

영어 MDX → `openapi.json` 명시:

```mdx
---
title: "List Endpoints"
openapi: "openapi.json GET /endpoints"
---
```

한국어 MDX → `openapi-ko.json` 명시:

```mdx
---
title: "엔드포인트 목록 조회"
openapi: "openapi-ko.json GET /endpoints"
---
```

> **중요**: 영어/한국어 **양쪽 모두** `openapi:` 값에 파일명을 반드시 명시해야 함.
> 파일명을 생략하면 Mintlify가 임의로 openapi 파일을 선택하여 잘못된 언어가 표시될 수 있음.

## 신규 API 추가 절차

### 1. 영어 openapi.json에 엔드포인트 추가

`api-reference/openapi.json`의 `paths`에 새 경로 추가:
- `tags`: 사이드바 그룹명 (Endpoints, Replicas, Logs, Authentication)
- `summary`: 영어 제목
- `description`: 영어 설명
- `operationId`: 고유 ID
- `parameters`: path/query 파라미터 (description 영어, example 포함)
- `requestBody`: POST/PATCH의 경우 요청 바디 스키마
- `responses`: 응답 스키마 (`$ref`로 `components/schemas` 참조)

스키마는 `components/schemas`에 정의하고 `$ref`로 참조.

### 2. 한국어 openapi-ko.json에 동일 엔드포인트 추가

`api-reference/openapi-ko.json`에 **동일한 구조**로 추가하되, description/summary만 한국어로 작성.

### 3. 영어 MDX 파일 생성

```
파일: api-reference/endpoint/{name}.mdx
```
```mdx
---
title: "English Title"
openapi: "openapi.json METHOD /path"
---
```

### 4. 한국어 MDX 파일 생성

```
파일: api-reference/ko/endpoint/{name}.mdx
```
```mdx
---
title: "한국어 제목"
openapi: "openapi-ko.json METHOD /path"
---
```

### 5. docs.json 네비게이션에 페이지 등록

영어 탭과 한국어 탭 **양쪽 모두**에 추가:

```json
// 영어 (language: "en")
{
  "tab": "API Reference",
  "groups": [
    {
      "group": "Endpoints",
      "pages": [
        "api-reference/endpoint/list-endpoints",
        "api-reference/endpoint/new-endpoint"        // 추가
      ]
    }
  ]
}

// 한국어 (language: "ko")
{
  "tab": "API 레퍼런스",
  "groups": [
    {
      "group": "엔드포인트",
      "pages": [
        "api-reference/ko/endpoint/list-endpoints",
        "api-reference/ko/endpoint/new-endpoint"     // 추가
      ]
    }
  ]
}
```

### 6. 새 그룹 추가 시

`openapi.json`과 `openapi-ko.json` 양쪽의 `tags`에 새 태그를 추가하고, docs.json의 영어/한국어 양쪽에 새 group 추가.

## docs.json 네비게이션 구조

```json
{
  "navigation": {
    "languages": [
      {
        "language": "en",
        "tabs": [
          { "tab": "Documentation", "groups": [...] },
          { "tab": "Models", "groups": [...] },
          { "tab": "API Reference", "groups": [...] },
          { "tab": "Release Notes", "groups": [...] }
        ]
      },
      {
        "language": "ko",
        "tabs": [
          { "tab": "문서", "groups": [...] },
          { "tab": "모델", "groups": [...] },
          { "tab": "API 레퍼런스", "groups": [...] },
          { "tab": "릴리즈 노트", "groups": [...] }
        ]
      }
    ]
  }
}
```

- `tabs`: 상단 탭 네비게이션 (Documentation | Models | API Reference | Release Notes)
- `groups`: 사이드바 그룹 (Overview, Endpoints, Replicas 등)
- `pages`: 그룹 내 페이지 경로 (확장자 없이)

> **주의: `dropdown` 타입을 사용하지 말 것.**
> `"dropdown"`은 하위에 `"tabs"`를 포함하는 구조인데, `"groups"`를 직접 넣으면
> Mintlify가 네비게이션 전체를 파싱하지 못해 탭이 모두 사라지는 버그가 발생함.
> 반드시 `"tab"`을 사용할 것.

## 모델 페이지 규칙

### 모델 상세 페이지 구조

각 모델 페이지는 아래 구조를 따름:
- **Info 블록**: 모델 ID, 파라미터 수, 출시일
- **개요**: 모델 설명
- **CardGroup**: 플랫폼 링크 (Playground, Container 배포, API 가이드)
- **가격**: 입력/출력 토큰 단가
- **주요 기능**: 불릿 리스트
- **활용 사례**: CodeGroup으로 입출력 예시
- **파라미터**: API 요청 파라미터 테이블
- **모델 세부정보**: 컨텍스트 길이, 양자화, 모달리티 등
- **시작하기**: Steps + CodeGroup (Python, cURL, Node.js)

### 플랫폼 링크 규칙

- **EN**: `https://ap-1.aieev.cloud:3000/models/qwen%2F{model-name}`
- **KO**: `https://ap-1.aieev.cloud:3000/ko/models/qwen%2F{model-name}`
- EN 페이지는 EN docs 경로(`/docs/air-api/...`), KO 페이지는 KO docs 경로(`/docs/ko/air-api/...`)로 링크

### 신규 모델 추가 시

1. `models/{name}.mdx` (영어) 생성
2. `models/ko/{name}.mdx` (한국어) 생성
3. `models/index.mdx` / `models/ko/index.mdx` 테이블에 추가
4. `docs.json` EN/KO Models 탭에 페이지 등록

## 릴리즈 노트 규칙

릴리즈 노트는 **제품 릴리즈 노트**와 **문서 릴리즈 노트** 두 종류가 있음.

### 제품 릴리즈 노트 (Product Updates)

- 위치: `release-notes/index.mdx` (EN), `release-notes/ko/index.mdx` (KO)
- 상단 탭 "Release Notes" / "릴리즈 노트"에 표시
- AirCloud 플랫폼의 새 기능, 개선, 수정 사항 기록
- `<Update label="날짜">` 컴포넌트를 사용하여 타임라인 형태로 작성

```mdx
<Update label="April 2026">

## 제목

설명 문단.

- **기능명**: 설명.

</Update>
```

### 문서 릴리즈 노트 (Documentation Updates)

- 위치: `docs/support/release-notes.mdx` (EN), `docs/ko/support/release-notes.mdx` (KO)
- Documentation 탭 → Support 그룹 내에 표시
- 문서 구조 변경, 새 문서 추가, 가이드 개선 등 **문서 자체의 변경 사항**을 기록
- `## YYYY-MM` 날짜 헤딩 아래 카테고리별로 불릿 리스트로 작성

### 릴리즈 노트에서 주의할 점

- 번역투를 피하고 자연스러운 한국어로 쓴다. 「~를 제공합니다」보다 「~할 수 있어요」.
- 「토글」은 「켜기·끄기」, 「포맷된 화면」은 「정리된 로그 화면」처럼 직역 대신 풀어 쓴다.
- 내부 테스트·PoC 내용은 릴리즈 노트에 넣지 않는다.

## 문체 (2026-12-20~)

토스 계열 문서(테크니컬 라이팅 가이드 technical-writing.dev, 토스페이먼츠 개발자센터)를 참고하고, 콘솔 화면 문구 규칙과 같은 목소리로 쓴다.

### 페이지

- 쓰기 전에 문서 유형을 정한다: **따라 하기**(목표 → 준비 → 단계 → 결과 확인), **문제 해결**(증상 → 원인 → 해결 → 확인), **참조**(개요 → 옵션 표 → 예시), **설명**(개념 → 왜 필요한가 → 어디에 쓰나). 한 페이지에는 한 주제만 다룬다.
- 첫 문단에는 이 페이지를 읽으면 무엇을 할 수 있는지 한두 문장으로 쓴다. 「이 문서에서는 ~를 설명합니다」로 시작하지 않는다.
- 코드보다 설명을 먼저 둔다. 예시는 그대로 복사해 실행할 수 있어야 한다.

### 제목

- 페이지 제목은 30자 안의 평서문으로 쓰고, 핵심 키워드를 앞에 둔다(「워크스페이스 만들기」). 물음표와 느낌표는 쓰지 않는다.
- 같은 수준의 소제목은 형태를 맞춘다. 할 일은 「~하기」, 개념은 명사로 쓴다. 순서가 있는 절차는 `<Steps>`나 번호로 나눈다.

### 문장

- 해요체로 쓴다. 요청은 「~해 주세요」, 권유는 「~해 보세요」로 쓴다(콘솔과 같다). 약관·환불 정책 원문을 옮길 때만 하십시오체를 그대로 둔다.
- 주어는 읽는 사람이다. 「이 기능은 ~를 제공합니다」 대신 「~하면 ~할 수 있어요」로 쓴다. 제품의 동작을 설명할 때만 제품을 주어로 쓴다.
- 능동형으로 쓰고, 한 문장에는 한 가지만 담는다. 긴 문장은 나눈다.
- 「앞서 설명했듯이」「참고로」「사실」 같은 메타 표현을 뺀다. 「수행하다」「진행하다」「제공하다」「~를 통해」처럼 빼도 뜻이 통하는 말을 지운다.
- 사용자를 탓하지 않는다. 오류는 원인과 할 일로 쓴다.
- 링크는 문장 안의 해당 낱말에 건다(「남길 파일은 [볼륨](…)에 두세요」). 문장이나 목록 항목 끝에 `[제목](…)`만 덩그러니 붙이지 않는다. 목록에서 용어를 설명할 때는 굵은 용어 자체를 링크로 만든다.

### 용어와 표기

- 화면에 있는 말을 그대로 쓴다. 메뉴·버튼·탭 이름은 굵게 쓰고(**만들기**), 문구는 콘솔 메시지 파일(`frontend/packages/shared/src/messages/console/{ko,en}.json`)에서 확인한다.
- 대상 이름은 워크스페이스·작업·서브(영어 Workspace·Job·Serve)다. 서브의 호출 주소는 엔드포인트다. 「컨테이너」는 실행 중인 컨테이너 자체에만 쓰고, Air Container·Air API는 영어 그대로 둔다.
- 크레딧은 「1,000 C」, 용량은 「50 GB」처럼 숫자와 단위를 띄운다. 영문 뒤 조사는 붙인다(「GPU가」).
- 나열은 쉼표로 한다. 가운데점(·)은 짝을 이룬 말(「조회·편집」)과 표·제목처럼 짧은 자리에만 쓴다.
- 식별자는 한글 이름 뒤에 백틱으로 붙인다: 프로젝트 ID(`project_id`).

### 영어

- 같은 원칙을 따른다. 2인칭(you)과 능동형으로 쓰고, 문장을 짧게 한다.
- 제목은 sentence case로 쓴다. 할 일을 다루는 제목은 동사로 시작한다(「Create a workspace」).
- UI 이름은 콘솔 en 메시지와 같게 굵게 쓴다.

## 로컬 개발

```bash
cd docs/aircloud-sp
npx mintlify@latest dev --port 3000
```

- hot reload 지원되지만, openapi.json 변경 시 서버 재시작 필요할 수 있음
- openapi.json 변경 후 반영 안되면: 서버 재시작 + 브라우저 하드 리프레시 (Ctrl+Shift+R)

## 체크리스트

새 API 추가 시 확인:
- [ ] `api-reference/openapi.json`에 path, schema 추가 (영어)
- [ ] `api-reference/openapi-ko.json`에 동일 path, schema 추가 (한국어)
- [ ] 영어 MDX 파일 생성 (`api-reference/endpoint/`) — openapi 값에 `openapi.json` 명시
- [ ] 한국어 MDX 파일 생성 (`api-reference/ko/endpoint/`) — openapi 값에 `openapi-ko.json` 명시
- [ ] docs.json 영어 탭에 페이지 등록
- [ ] docs.json 한국어 탭에 페이지 등록
- [ ] 로컬에서 영어/한국어 양쪽 확인

## API 소스 코드 위치

API 스펙의 원본 소스 코드:
- 백엔드 repo: `nadongjun/aircloud-backend`
- External API 라우트: `app/domains/endpoints/presentation/api/external_route.py`
- Base URL: `https://external.aieev.cloud:5000/external/api/v1`
- 인증: API Key (Istio External Auth → x-org-id, x-project-id, x-key-id 헤더 주입)
