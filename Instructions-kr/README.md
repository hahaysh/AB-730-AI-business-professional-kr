# AB-730 한국어 실습 번역 및 유지관리 지침

## 목적

이 디렉터리는 `Instructions`에 있는 영문 콘텐츠의 디렉터리 구조를 그대로 반영한 한국어 번역본을 관리합니다.

- 영문 원본은 수정하지 않습니다.
- 한국어 파일은 영문 원본과 동일한 파일명과 문서 구조를 유지합니다.
- 자연스러운 한국어를 사용하고 필요한 UI 이름은 영문과 함께 표기합니다.
- 영문 원본이 변경되면 이 문서의 동기화 절차에 따라 번역본을 갱신합니다.
- 이 문서는 유지관리용이며 실습 페이지로 노출되지 않도록 YAML front matter를 추가하지 않습니다.

## 번역 경로

| 구분 | 경로 |
|---|---|
| 영문 원본 | `Instructions` |
| 한국어 번역 | `Instructions-kr` |
| 영문 실습 | `Instructions/Labs` |
| 한국어 실습 | `Instructions-kr/Labs` |
| 영문 미디어 | `Instructions/Labs/Media` |
| 한국어 미디어 | `Instructions-kr/Labs/Media` |
| 공용 다운로드 자산 | `Allfiles/quarterly-sales-data.csv` |

이 저장소는 기본 예시의 `instructions/media`와 달리 `Instructions/Labs/Media`를 사용합니다. 경로의 대소문자와 상대 구조를 유지합니다. PNG 두 파일은 내용을 변경하지 않고 복사합니다. 실습 3의 CSV 다운로드 URL은 upstream 주소를 그대로 유지하며, 데이터의 열 이름과 값은 번역하지 않습니다.

## 번역 원칙

- 수행 단계는 `~합니다` 형식으로 작성합니다.
- Microsoft 제품명은 원문을 유지합니다.
- 영어 UI를 사용하는 경우 주요 항목을 처음 사용할 때 `한국어(English)` 형식으로 표기합니다. 같은 짧은 절에서 반복되는 항목은 한국어만 표기할 수 있습니다.
- front matter의 `title`, `description`은 번역하고 키와 `duration`, `level`, `islab`, `status`, `targetDate` 값은 유지합니다.
- 제목 수준, 작업 번호, 순서 있는 단계, 목록, 강조, 링크 및 원문 코드 블록의 순서를 유지합니다.
- 원문에 없는 절차를 추측하여 추가하지 않습니다.
- 원문의 오류나 절차상 모호함은 임의로 수정하지 않고 알려진 원문 문제에 기록합니다.
- `-kr`로 끝나는 디렉터리는 영문 원본으로 취급하지 않습니다.

## 프롬프트

영문과 한국어 프롬프트를 각각 복사 가능한 `prompt` 코드 블록으로 제공합니다. 학습자는 두 언어 중 하나만 입력합니다.

````markdown
```prompt
You are an agent that analyzes tasks.
```

```prompt
작업을 분석하는 에이전트입니다.
```
````

- 영문 프롬프트는 철자, 구두점, 자리표시자를 포함하여 그대로 보존합니다.
- 언어를 설명하는 별도 레이블을 프롬프트 안에 넣지 않습니다.
- 한국어 프롬프트 안에 불필요한 Markdown 강조나 인라인 코드 장식을 넣지 않습니다.
- URL, `[your industry]`, `[trend]`, `[role]`, `[time]` 같은 자리표시자와 슬래시 참조 이름을 보존합니다.
- `/Northwind Case Study`, `/LaunchPad Project Check-In`은 두 언어에서 동일하게 유지합니다.
- 후속 작업에서 참조하는 문서·모임 이름과 섹션 이름은 한국어 프롬프트에서도 영문으로 유지합니다.
- 실습 2의 짧은 진행 응답 `go ahead`와 실습 3의 팁에 있는 예시 프롬프트도 영문·한국어 블록으로 제공합니다.
- 실습 4에서 소리 내어 말하는 진행 상황 예시도 두 언어를 별도 블록으로 제공합니다. 실제 발화 언어에 맞게 전사 언어를 선택합니다.

## 사람 친화적인 입력값

실제 영문 입력값은 그대로 유지하고 한국어 설명을 코드 범위 밖에 표기합니다.

```markdown
**`Northwind Case Study`(Northwind 사례 연구)**
```

학습자는 코드 범위 안의 영문만 입력합니다. 이후 참조에서도 같은 영문 이름을 유지합니다.

스키마 이름, 변수 이름, 식, 필터, URL, 파일 경로, API·커넥터 식별자, Excel 열 이름 및 종속 선택값에는 이 방식을 적용하지 않습니다. 특히 `Region`, `Product`, `Quarter`, `UnitsSold`, `Revenue`, `CustomerFeedback`, `Q1`, `Q2`, `SummitPeak Backpack` 등 분석에 쓰이는 데이터 식별자와 값은 변경하지 않습니다.

## 동기화 절차

1. 작업 트리 상태를 확인하고 관련 없는 변경을 보존합니다.
2. upstream 최신 원본을 가져옵니다. fetch만으로 작업 트리의 영문 파일이 바뀌지는 않습니다.
3. 아래 상태표의 마지막 동기화 커밋과 가져온 원본을 비교합니다.
4. 추가, 삭제, 이름 변경 및 내용 변경을 분류합니다. 원본 갱신이 필요하면 번역과 구분하여 승인된 범위에서 반영하고 실제 원본 커밋을 기준으로 삼습니다.
5. `Instructions` 아래의 상대 경로를 `Instructions-kr` 아래 같은 경로에 대응시킵니다.
6. 영문 diff를 의미 단위로 한국어 문서에 반영하고 앞뒤 맥락을 검토합니다. 기존 한국어 파일을 영문 파일로 덮어쓰지 않습니다.
7. 변경된 이미지와 필수 자산을 동일한 상대 경로로 복사하고 바이너리 내용이 같은지 확인합니다.
8. 전체 상대 경로 구조와 링크를 검증합니다. 가상 환경을 만들지 않고 아래 검증기를 실행합니다.
9. 모든 변경을 반영하고 검증을 통과한 후에만 기준 커밋, 파일별 상태와 마지막 검토일을 갱신합니다.

```powershell
git status --short
git fetch --no-tags https://github.com/MicrosoftLearning/AB-730-AI-business-professional.git main
git diff 8561f635b16f28cfe7d27022bfb9d9ade50008c3..FETCH_HEAD -- Instructions Allfiles
python .github\skills\mslearn-korean-localization\scripts\validate_translation.py --repo .
git diff --check
git status --short
```

차이 비교 명령의 커밋은 동기화할 때마다 아래 상태표의 기준 커밋으로 바꿉니다. `Allfiles`는 공용 다운로드 데이터의 변경을 파악하기 위해 함께 비교합니다. 검증 스킬이 없는 환경에서는 이 저장소의 `.github/skills/mslearn-korean-localization` 디렉터리를 먼저 준비합니다.

## 동기화 상태

| 항목 | 값 |
|---|---|
| 과정 | AB-730: AI Business Professional |
| 저장소 | `hahaysh/AB-730-AI-business-professional-kr` |
| 영문 upstream | `MicrosoftLearning/AB-730-AI-business-professional` |
| 기준 커밋 | `8561f635b16f28cfe7d27022bfb9d9ade50008c3` |
| 최초 번역 대상 커밋 | `8561f635b16f28cfe7d27022bfb9d9ade50008c3` |
| 마지막 검토일 | 2026-12-17 |

2026-12-17에 upstream `main`을 fetch하여 확인한 최신 커밋은 최초 번역 대상 커밋과 같습니다. 번역 시작 시점의 로컬 `HEAD`, `origin`의 기본 브랜치와도 일치하므로 영문 원본을 갱신할 필요가 없었습니다.

| 영문 원본 | 한국어 번역 | 상태 |
|---|---|---|
| `Instructions/Labs/01-plan-a-client-summit-with-copilot-chat.md` | [고객 서밋 계획](Labs/01-plan-a-client-summit-with-copilot-chat.md) | 번역 및 검증 완료 |
| `Instructions/Labs/02-draft-and-refine-business-content.md` | [비즈니스 콘텐츠 작성](Labs/02-draft-and-refine-business-content.md) | 번역 및 검증 완료 |
| `Instructions/Labs/03-analyze-and-visualize-data.md` | [데이터 분석 및 시각화](Labs/03-analyze-and-visualize-data.md) | 번역 및 검증 완료 |
| `Instructions/Labs/04-manage-meetings-and-collaboration.md` | [모임 및 협업 관리](Labs/04-manage-meetings-and-collaboration.md) | 번역 및 검증 완료 |
| `Instructions/Labs/Media/edge-copilot.png` | `Instructions-kr/Labs/Media/edge-copilot.png` | 복사 완료, SHA-256 일치 |
| `Instructions/Labs/Media/launch-exercise.png` | `Instructions-kr/Labs/Media/launch-exercise.png` | 복사 완료, SHA-256 일치 |

## 검증 체크리스트

- [x] 영문과 한국어 파일명이 대응하는가?
- [x] 영문과 한국어 파일의 상대 경로가 대응하는가?
- [x] YAML과 제목 구조가 유지되었는가?
- [x] 단계 번호가 유지되었는가?
- [x] 이미지와 링크 경로가 유지되었는가?
- [x] 참조되는 이미지와 필수 자산이 한국어 디렉터리에 존재하는가?
- [x] 원문의 코드 블록이 보존되었는가?
- [x] 영문과 한국어 프롬프트를 각각 복사할 수 있는가?
- [x] 기술 식별자와 식이 변경되지 않았는가?
- [x] 기존 영문 원본과 관련 없는 파일이 변경되지 않았는가?

### 검증 결과

2026-12-17에 가상 환경 생성 없이 검증했습니다.

| 검증 명령 또는 항목 | 결과 |
|---|---|
| `python .github\skills\mslearn-korean-localization\scripts\validate_translation.py --repo .` | 통과: Markdown 실습 4개 |
| 추가 입력·메타데이터 검사 | 통과: 영문·한국어 프롬프트 42쌍, 원문 입력 보존, 참조·자리표시자·데이터 식별자 보존, 구조적 YAML 값 동일 |
| 이미지 SHA-256 및 바이트 비교 | 통과: PNG 2개 원본과 동일 |
| 로컬 링크·템플릿 자리표시자·새 문서의 줄 끝 공백 검사 | 통과 |
| `git diff --exit-code HEAD -- Instructions Allfiles` | 통과: 영문 원본 및 공용 데이터 변경 없음 |
| `git diff --check` | 통과 |
| `git status --short` | 최초 번역 검증 시 번역 디렉터리만 새로 추가했으며, 기존 미추적 `.github` 파일은 보존 |

브라우저에서 실제 Microsoft 365 실습을 실행한 결과는 아닙니다. 계정·라이선스·테넌트 정책에 따른 동작은 별도로 확인해야 합니다.

## GitHub Pages

사용자의 게시 요청에 따라 루트 `index.md`의 실습 조회 범위를 `/Instructions-kr/Labs/`로 제한하고 사이트 제목과 목록 안내를 한국어로 표시했습니다. 번역본과 사이트 설정을 `main`에 커밋·푸시했으며, 기존 미추적 `.github` 파일은 커밋하지 않았습니다.

2026-12-17에 GitHub CLI로 Pages를 생성하고 게시했습니다. Pages 소스는 기본 브랜치 `main`의 저장소 루트(`/`)이며 빌드 유형은 `legacy`, HTTPS는 활성화되어 있습니다.

- 사이트: <https://hahaysh.github.io/AB-730-AI-business-professional-kr/>
- 실습 URL 형식:

```text
https://hahaysh.github.io/AB-730-AI-business-professional-kr/Instructions-kr/Labs/<lab>.html
```

### 최초 게시 검증 결과

| 항목 | 결과 |
|---|---|
| 최초 게시 커밋 | `80081459abc3e913a3bcc64fdfd381344ec86277` |
| Pages 빌드 | `built`, 오류 없음 |
| 빌드 및 배포 실행 | [pages build and deployment](https://github.com/hahaysh/AB-730-AI-business-professional-kr/actions/runs/49997394498), 성공 |
| 루트 페이지 | HTTP 200, 한국어 제목과 한국어 실습 링크 4개 확인, 영문 실습 링크 없음 |
| 한국어 실습 1~4 | 각 페이지 HTTP 200, 한국어 제목과 본문 확인 |
| 프롬프트 렌더링 | 영문·한국어 42쌍, `prompt` 블록 84개 확인 |
| `Instructions-kr/Labs/Media/edge-copilot.png` | HTTP 200, 로컬 이미지와 바이트 동일 |
| `Instructions-kr/Labs/Media/launch-exercise.png` | HTTP 200, 로컬 이미지와 바이트 동일 |
| `Allfiles/quarterly-sales-data.csv` | 게시 사이트에서 HTTP 200, 줄바꿈 정규화 후 원본 데이터와 동일 |
| 실습 3의 upstream CSV 링크 | HTTP 200, 줄바꿈 정규화 후 원본 데이터와 동일 |

CSV는 Windows 작업 트리의 CRLF와 웹에서 제공하는 LF 차이만 정규화하여 비교했습니다. 다운로드 URL이나 데이터 값은 변경하지 않았습니다. 이 기록은 웹 게시 및 정적 콘텐츠 검증 결과이며, Microsoft 365 계정으로 실습을 직접 수행한 결과는 아닙니다.

## 알려진 원문 문제

- 모든 실습의 원본 메타데이터는 `status: 'in-development'`, `targetDate: '2027-03-01'`입니다. 개발 중인 콘텐츠이므로 테넌트의 UI·라이선스·조직 정책에 따라 실제 화면이나 사용 가능한 기능이 다를 수 있습니다. 구조적 값은 변경하지 않았습니다.
- 실습 1의 로그인 단계에는 문장 끝 마침표 중복이 있고, 실습 2·3에는 Microsoft Copilot 링크 주변의 제품명이 중복됩니다. 한국어 표현에서는 중복 문장부호와 중복 명칭만 정리했으며 링크 대상과 수행 동작은 유지했습니다.
- 실습 1의 동향 조사 프롬프트는 2026년을 대상으로 합니다. 원문 프롬프트와 메타데이터의 연도가 다르더라도 임의로 갱신하지 않습니다.
- 실습 4는 작업 2에서 모임을 나간 뒤 작업 4에서 다시 모임 도구 모음의 Copilot을 선택하도록 안내합니다. 모임 종료 후의 정확한 진입 경로는 명확하지 않아 원문 순서를 유지했습니다.
- 실습 4는 전사가 허용되지 않아도 예시 텍스트로 계속 진행할 수 있다고 안내하지만, 작업 3은 모임 요약 및 AI 요약 화면에 의존합니다. 별도의 대체 절차가 없어 번역에서 새 단계를 추가하지 않았습니다.
- 실습 4의 초기 프롬프트는 생성되는 모임 제목을 정확히 고정하지 않지만 이후 `/LaunchPad Project Check-In` 참조를 사용합니다. 생성 결과에 따른 이름 차이가 있을 수 있으므로 영어 운영 이름을 보존했습니다.
- 실습 3의 CSV 다운로드 URL은 upstream `main`을 가리키는 변경 가능한 주소입니다. 2026-12-17 HTTP 200을 확인했으며, 고정 커밋 URL이나 이 저장소 주소로 바꾸지 않았습니다.

## 라이선스

원문과 복사한 자산에는 저장소 루트의 [MIT 라이선스](../LICENSE)가 적용됩니다. Microsoft의 저작권 고지와 라이선스를 유지합니다.
