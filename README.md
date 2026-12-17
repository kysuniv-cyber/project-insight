# Project Insight v0.3

코드, 문서, Git 이력에서 **개발 배경, 설계 의사결정, 시행착오, 검증 결과**를 찾아 팀의 기술 지식으로 남기는 Claude Code 스킬이다. 프로젝트 복습, 포트폴리오, 면접 준비에 쓸 수 있는 기록을 만드는 것이 목적이다.

> **상태: 초기 버전(v0.3).** 스킬 파일은 작성되어 있고, 시나리오 검증은 일부만 수행했다. 자세한 내용은 [현재 테스트 결과](#현재-테스트-결과-및-한계)를 본다.

## 개발 목적

코드는 "무엇을, 어떻게" 했는지는 보여 주지만 "왜 그렇게 정했는지"와 "그 결과가 어땠는지"는 남기지 않는다. 시간이 지나면 `threshold=0.6` 같은 값이 왜 그렇게 정해졌는지 아무도 설명하지 못한다. 이 스킬은 그 빈자리를 두 가지 방식으로 메운다.

- 의사결정을 한 시점에 사용자와 확인해 기록한다(`record`).
- 이미 누락된 기록은 코드와 Git 이력으로 **복원 초안**을 만들고, 사실과 추론을 구분해 표시한다(`recover`).

## 주요 기능

- **근거 라벨**: 주요 기술적 주장, 결정 이유, 수치, 성과에 `사실` / `확인된 이유` / `AI 추론` / `미확인` 중 하나를 붙인다. 표는 행마다 라벨 칸 하나를 쓴다.
- **AI 복원 초안**: 기록이 없는 설정값과 설계를 찾아 4가지 기준(시스템 영향 범위, 동작·성능 민감도, Git 변경 이력, 설명 가치)을 H/M/L로 평가하고, 상위 N개(기본 5)를 `DI-R-…` 초안으로 복원한다. 나머지는 미복원 후보 목록에 남긴다.
- **추가 전용 기록**: 확정 기록(`DI-…`)은 삭제·수정하지 않는다. 승격과 변경은 새 행과 연결 ID로만 남긴다.
- **증분 보고서**: `report`는 직전 보고서의 기준 HEAD와 미커밋 파일 해시를 비교해 바뀐 부분만 다시 분석한다. 별도 캐시나 DB는 만들지 않는다.
- **안전 규칙**: 소스 수정, 패키지 설치, 테스트·서비스 실행, 외부 API 호출, Git 쓰기를 승인 없이 하지 않는다. `.env`, 토큰 같은 비밀값은 읽지 않고 파일 위치만 알린다.
- **금지 규칙**: 성과 수치와 개선율을 만들지 않는다. 커밋 작성자별 집계, 랭킹, 기여도 추정을 하지 않는다. 설정값을 성과로 쓰지 않는다.

## Understand Anything과의 차이 및 연계

| | Understand Anything (UA) | Project Insight |
|---|---|---|
| 다루는 질문 | What / How (구조, 동작) | Why / Result (선택 이유, 결과) |
| 산출물 | 코드 구조 그래프, 시각화 | 의사결정 기록, 기술 회고 보고서 |

- 이 스킬은 UA의 그래프 생성이나 시각화를 **다시 구현하지 않는다**. 필요한 구조도와 흐름도는 Mermaid로 직접 그린다.
- 연계는 선택 사항이다. `.ua/knowledge-graph.json`(없으면 `.understand-anything/`)이 있고 최신일 때만 파일 단위 탐색 힌트로 읽는다. 그래프가 HEAD보다 오래됐으면 쓰지 않는다. 그래프에서 읽은 내용은 `AI 추론`이며, 결정 이유나 성과의 증거로 쓰지 않는다.
- UA가 설치되어 있지 않아도 독립적으로 동작하도록 작성했다. 단, 이 연계 절차는 실제 UA 그래프로 **시험하지 않았다**.

## 전체 분석 워크플로우

모든 모드의 공통 흐름이다(`skills/project-insight/SKILL.md`의 실행 흐름).

```mermaid
flowchart TD
    A["/project-insight:project-insight 모드 인자 옵션"] --> B["1. 기준 위치 결정<br/>Git 루트, 없으면 현재 폴더<br/>브랜치, HEAD, 미커밋 여부 기록"]
    B --> C["2. 저장 위치 결정<br/>--path, 기존 project-insight/, 루트의 project-insight/"]
    C --> D["3. ANALYSIS.md에서 실행할 모드의 절만 읽기<br/>README, 진입점, 의존성, 핵심 모듈, 테스트 순서"]
    D --> E{"문서를 쓰는가"}
    E -->|"예 record recover report"| F["4. TEMPLATE.md 양식 읽기"]
    E -->|"아니오 why history metrics"| G["채팅 출력 또는 요청 시 기록"]
    F --> H["5. 완료 검증<br/>근거 대조, 라벨, 링크와 경로 확인"]
    G --> H
    H --> I["최종 응답<br/>모드, 생성한 문서, 핵심 발견, 확인 필요 사항, 테스트 여부"]
```

`report` 모드의 상세 흐름이다(`skills/project-insight/ANALYSIS.md`의 report 절).

```mermaid
flowchart TD
    R0["기준 보고서 찾기<br/>가장 최근 REPORT"] --> R1{"전체 재분석 조건"}
    R1 -->|"최초, Git 없음, 기준 HEAD 없음, --full"| R2["전체 분석"]
    R1 -->|"해당 없음"| R3["증분 분석<br/>git diff, 미커밋 파일, 해시 비교, 직접 연관 파일"]
    R2 --> R4["구조도와 워크플로우 작성"]
    R3 --> R4
    R4 --> R5["why, history, metrics 절차로 분석"]
    R5 --> R6["recover 자동 수행<br/>상위 N개 복원, 나머지는 미복원 목록"]
    R6 --> R7["STAR와 면접 질문 작성"]
    R7 --> R8["REPORT.md, DECISIONS.md 저장<br/>--split이면 WORKFLOW, TROUBLESHOOTING, METRICS도 저장"]
```

> Mermaid 문법은 렌더링하여 확인하지 않았다. GitHub에서 표시되는지 제출 후 확인이 필요하다.

## 설치 및 사용 방법

### 설치

Claude Code 마켓플레이스 플러그인(`project-insight@project-insight`, v0.3.0)으로 설치한다.

```bash
claude plugin marketplace add kysuniv-cyber/project-insight
claude plugin install project-insight@project-insight
```

Claude Code 안에서는 다음 한 줄로도 설치할 수 있다(`claude plugin validate`가 안내한 문법이며, 직접 설치해 확인하지는 않았다).

```text
/plugin install project-insight --marketplace kysuniv-cyber/project-insight
```

- 설치 후 Claude Code를 새로 시작한다.
- 이 스킬은 `disable-model-invocation: true`라서 직접 입력할 때만 실행된다.
- 스킬 ID는 `project-insight:project-insight`(`claude plugin validate` 출력으로 확인)이고, 호출은 `/project-insight:project-insight`다. 설치 후 자동완성에 실제로 이 이름으로 뜨는지는 확인하지 않았다.
- 로컬 개발용: 이 저장소 폴더를 마켓플레이스로 추가해 시험할 수 있다(`claude plugin marketplace add <이 저장소 경로>`). 절차는 [TEST.md](TEST.md)에 있다.

### 사용

```text
/project-insight:project-insight                      # 기본 모드: report
/project-insight:project-insight recover              # 누락된 기록 복원 초안
/project-insight:project-insight recover --top 3      # 심층 복원 3개
/project-insight:project-insight record DI-R-20261217-1737   # 초안을 확정 기록으로 승격
/project-insight:project-insight why threshold
/project-insight:project-insight report --split
```

## 명령어별 설명

인자 형식: `[record|recover|why|history|metrics|report] [대상 또는 초안ID] [--full] [--split] [--top N|all] [--path 경로]`

| 모드 | 용도 | 기록 위치 |
|---|---|---|
| `record [주제 \| 초안ID]` | 실제 의사결정을 사용자와 확인해 기록한다. 초안ID를 주면 복원 초안을 확정 기록으로 승격한다. 확인 전에는 확정하지 않는다. | `DECISIONS.md` 확정 기록에 새 행 추가 |
| `recover [대상 기능·기간]` | 기록이 없는 설정값·설계 후보를 찾아 4기준으로 평가하고 상위 N개를 복원한다. | `DECISIONS.md` 초안 표, `REPORT.md` 미복원 후보 목록 |
| `why [기술/수치/설계]` | 해결한 문제, 대안, 선택 근거, 트레이드오프를 분석한다. | 기본은 채팅 출력 |
| `history [기능]` | 설계 변경과 문제 해결을 Git 이력 순서로 추적한다. 커밋 순서가 곧 동기라고 보지 않는다. | `ANALYSIS.md`에 저장 위치 지정 없음 |
| `metrics [지표]` | 설정값과 실측 성과를 구분한다. 실측이 없으면 `미측정`과 검증 계획을 쓴다. | `ANALYSIS.md`에 저장 위치 지정 없음 |
| `report [범위]` | 종합 보고서와 의사결정 기록을 만든다. 기본 모드다. | `REPORT.md`, `DECISIONS.md` |

| 옵션 | 설명 |
|---|---|
| `--full` | 증분이 아닌 전체 재분석 |
| `--split` | `WORKFLOW.md`, `TROUBLESHOOTING.md`, `METRICS.md`를 별도 파일로 분리 |
| `--top N\|all` | `recover`가 심층 복원할 개수(기본 5) |
| `--path 경로` | 저장 위치 지정 |

## 생성되는 보고서 구조

저장 위치는 `--path`, 없으면 기존 `project-insight/`, 그것도 없으면 프로젝트 루트의 `project-insight/`다. `docs/`는 만들지 않는다. 양식은 `TEMPLATE.md`에 있다.

- **`REPORT.md`**: 0 분석 버전(기준 HEAD, 미커밋 파일 해시) / 1 문제와 목표 / 2 아키텍처와 기술 선택 / 3 대표 워크플로우 / 4 개발 과정과 문제 해결 / 5 설정값과 성과 / 6 한계와 개선 제안 / 7 미복원 후보 목록 / 8 STAR(팀 결과, 개인 역할은 빈 칸) / 9 기술 면접 질문 / 10 핵심 질문 / 11 참조
- **`DECISIONS.md`**: `확정 기록` 표(`DI-YYYYMMDD-HHMM`)와 `AI 복원 초안(미승인)` 표(`DI-R-YYYYMMDD-HHMM`). 추가 전용이다.
- `--split` 사용 시 `WORKFLOW.md`, `TROUBLESHOOTING.md`, `METRICS.md`가 추가되고 `REPORT.md`에는 요약과 링크가 남는다.

## 현재 테스트 결과 및 한계

### 테스트 결과

검증 계획과 기록은 [`TEST.md`](TEST.md)에 있다. 2026-12-17 기준 상태는 다음과 같다.

| 항목 | 상태 |
|---|---|
| S1 `recover` (샘플 프로젝트) | 1회 실행했고, 합격 기준과 수동으로 대조해 PASS로 판단했다. 같은 세션에서 실행·판정한 것이라 독립 검증이 아니며, 결과를 `TEST.md`에 아직 기록하지 않았다. |
| S1 세부 | 신규 후보 8개, 심층 복원 5개, 미복원 3개. 보완점: 기준별 판단 이유가 후보당 한 줄이고, 제외 항목이 후보 표에 섞여 있다. |
| S2–S11 (`--top all`, `record` 승격, `metrics`, Git 없는 `report`, 증분 갱신, `--split`, 금지 규칙 유도 등) | **미실행** |
| 2단계 (실제 팀 프로젝트 분석) | **미실행**. 대상 프로젝트 미정 |

`TEST.md` 자체에는 현재 모든 결과 칸이 비어 있고 "미실행"으로 적혀 있다.

### 한계

- 실제 팀 프로젝트로 시험하지 않았다. 보고서 품질, 분석 정확도, 토큰 사용량은 측정하지 않았다.
- `record`, `report`, 증분 갱신, `--split`, Understand Anything 연계는 작성만 했고 실행으로 검증하지 않았다.
- 복원 초안의 `AI 추론`은 실제 동기가 아니다. 사용자 답변으로 확인되기 전까지는 `미확인`으로 취급한다.
- `record`의 사용자 확인은 한 사람의 확인이며 팀 합의가 아니다.
- 코드와 Git 이력만 근거로 하므로 회의·구두 결정은 기록자가 알려 주지 않으면 알 수 없다.
- 결과는 모델에 따라 달라질 수 있고, 자동 채점 스크립트는 없다.
- 샘플 프로젝트(`tests/sample-project/`)는 저장소에 포함하지 않았다. `TEST.md`의 샘플 기반 시나리오를 그대로 재현하려면 직접 만들어야 한다.

## 향후 개선 방향

현재 구현된 기능이 아니라 계획이다.

- `TEST.md`의 S2–S11을 실행하고 결과를 기록한다. 스킬을 고칠 때마다 통과한 항목을 다시 돌려 회귀를 확인한다.
- 실제 팀 프로젝트에 적용해 보고서 품질, 분석 정확성, 토큰 사용량, 복원 초안 적중도를 평가한다.
- 두 팀원이 각자 기록한 `DECISIONS.md`를 합칠 때 ID 중복과 유사 결정을 찾는 시나리오를 검증한다.
- Understand Anything 그래프가 있는 프로젝트에서 연계 절차를 시험한다.
- 샘플 프로젝트를 재현 가능한 형태로 저장소에 포함하는 방법을 정한다.

## 저장소 구성

```text
.claude-plugin/
  plugin.json        플러그인 매니페스트(이름, 버전 0.3.0, 개발자)
  marketplace.json   마켓플레이스 매니페스트(source: ./)
skills/project-insight/
  SKILL.md           공통 규칙, 명령어, 실행 흐름
  ANALYSIS.md        모드별 분석 절차, UA 연계
  TEMPLATE.md        REPORT.md, DECISIONS.md 양식
TEST.md              검증 시나리오와 결과 기록
README.md            이 문서
LICENSE              MIT
```
