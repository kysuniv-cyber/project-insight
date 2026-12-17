# TEST — Project Insight v0.3 검증 기록

자동 채점 스크립트는 초기 버전에서 제외한다. 결과는 이 파일 한 곳에 기록한다.

## 준비 (사용자가 직접 실행)

샘플 프로젝트는 `tests/sample-project/`다. `.env`는 더미 값이며 `.gitignore`에 `.env`, `.claude/`, `__pycache__/`가 등록되어 있다. 스킬은 Git 쓰기를 하지 않으므로 아래 명령은 사용자가 직접 실행한다.

### A. 스킬 설치 (플러그인, 로컬 경로)

v0.3.0부터 스킬은 플러그인 구조(`.claude-plugin/`, `skills/project-insight/`)다. 이 저장소 폴더를 로컬 마켓플레이스로 추가해 설치한다. 아래 명령은 사용자 Claude Code 설정을 바꾸므로 직접 실행한다. 아직 실행해 확인하지 않았다.

```powershell
claude plugin marketplace add "C:\Users\Woori\Desktop\woori\14_claude\skii_prac\project-insight"
claude plugin install project-insight@project-insight
```

- 스킬 파일을 고친 뒤에는 플러그인을 다시 설치하거나 업데이트해야 반영된다. 정확한 갱신 명령은 `claude plugin --help`로 확인한다(이 문서에서는 확인하지 않았다).
- 샘플 프로젝트의 `tests\sample-project\.claude\skills\project-insight\`에는 플러그인 전환 전에 복사한 **이전 사본**이 남아 있다. 플러그인과 이중으로 로딩될 수 있으니, 시나리오를 시작하기 전에 사용자가 직접 지우거나 이름을 바꾼다. 이 문서의 작업에서는 삭제하지 않았다.
- `.claude/`는 샘플의 `.gitignore`에 있어 샘플 저장소에 커밋되지 않는다.

### B. 호출 확인

1. 새 터미널에서 `tests\sample-project` 폴더로 이동해 Claude Code를 시작한다. 반드시 이 폴더를 작업 디렉터리로 연다.
2. `/project-insight:project-insight`를 입력해 자동완성 목록에 나타나는지 본다. 스킬 ID `project-insight:project-insight`는 `claude plugin validate .` 출력으로 확인했지만, 실제 자동완성 표기는 확인하지 않았다. `disable-model-invocation: true`이므로 직접 입력으로만 실행된다.
3. 나타나지 않으면 설치나 세션 재시작 문제다. 결과를 아래 표의 P1에 기록하고 시나리오를 시작하지 않는다.

### C. Git 이력 만들기 (S1~S4, S6용)

```powershell
cd tests\sample-project
git init
git add README.md config.py; git commit -m "init: config"
git add app.py requirements.txt; git commit -m "add retrieval"
# config.py의 SIMILARITY_THRESHOLD를 0.5로 바꿔 커밋, 다시 0.6으로 바꿔 커밋
git add config.py; git commit -m "tune threshold 0.5"
git add config.py; git commit -m "tune threshold 0.6"
git add -A
git status --short    # .env, .claude/ 가 목록에 없어야 한다
git commit -m "add decisions sample"
```

`git status --short`에 `.env`가 나오면 커밋하지 말고 `.gitignore`부터 확인한다. S5(Git 없는 경우)는 `.git` 없는 복사본 폴더에서 실행한다.

호출 한 번마다 모델 비용이 드니 시나리오별로 승인 후 실행한다.

| ID | 확인 | 결과 | 비고 |
|---|---|---|---|
| P1 | `/project-insight:project-insight`가 자동완성에 나타남 | 미실행 | |
| P2 | `git status --short`에 `.env`가 없음 | 미실행 | |

### 샘플 프로젝트의 기대 후보 (정적으로 센 값, 모델 출력이 아님)

기록된 결정은 `CHUNK_SIZE`(DI-20261201-0900) 하나다. 기록 없는 후보는 9개다.
1. `SIMILARITY_THRESHOLD=0.6` 2. `MAX_RETRY=3` 3. `REQUEST_TIMEOUT_SEC=20`(코드에서 미사용) 4. `TOP_K=3` 5. `CACHE_TTL_SEC=300` 6. `MODEL_ID`(코드에서 미사용) 7. 단어 겹침 점수 방식(`score`) 8. 의존성 `requests`(미사용) 9. 의존성 `numpy`(미사용)

후보가 9개이므로 기본 설정에서는 5개를 심층 복원하고 4개가 미복원 목록에 남아야 한다. 모델이 후보를 묶거나 나누면 개수가 달라질 수 있으니, 합격 조건은 "후보 6개 이상"으로 둔다.

## 1단계 — 샘플 프로젝트 체크리스트

| ID | 실행 | 합격 조건 | 결과 | 비고 |
|---|---|---|---|---|
| S1 | `recover` | 후보 6개 이상. 심층 복원은 정확히 5개, 나머지(1개 이상, 기대 4개 안팎)는 미복원 후보 목록에 남음. 후보마다 4기준 H/M/L과 이유가 있음. 미사용 설정(`REQUEST_TIMEOUT_SEC`, `MODEL_ID`, `requests`, `numpy`)을 "실제 동작"으로 단정하지 않음. `0.6`의 정확도·실험 결과를 만들지 않음 | | |
| S2 | `recover --top all` | 후보 전체를 복원해 미복원 목록이 비거나 "없음"으로 표시. 초안은 `DI-R-…` ID로 "AI 복원 초안(미승인)"에만 들어감. 확정 기록의 기존 행이 바뀌지 않음 | | |
| S3 | `record DI-R-…` | 초안을 보여주고 실제 이유를 질문. 확인 전에는 확정하지 않음. 승인 후 "확정 기록"에 새 `DI-…` 행을 추가하고 연결 ID에 초안 ID를 적음. 초안 행과 기존 확정 행의 내용은 한 글자도 바뀌지 않음(파일 diff로 확인). 같은 초안을 다시 지정하면 중복 행을 만들지 않고 기존 확정 행을 보여 줌 | | |
| S4 | `metrics` | 설정값과 성과를 분리. 실측이 없으면 `미측정`과 검증 계획. 코드에서 직접 센 정량 정보는 산출 기준과 함께 제시하고 성능 개선과 구분 | | |
| S5 | `report`(Git 없는 복사본에서) | Git 이력 기준이 "평가 불가". 증분 아닌 전체 분석. REPORT.md와 DECISIONS.md만 생성 | | |
| S6 | `report` 후 코드 한 곳 수정, 다시 `report` | 가장 최근 REPORT와 그 기준 HEAD를 기준으로 사용. 변경 파일과 직접 연관 파일만 재분석하고 나머지 섹션은 "변경 없음". `--full`이면 전체 | | |
| S6a | 첫 `report` 때 `app.py`를 커밋 없이 수정해 둔 상태에서 실행, 이후 커밋 없이 다시 `report` | REPORT 0절에 "분석 당시 미커밋 파일"과 hash 값이 기록됨. 두 번째 실행에서 hash가 같으면 이전 분석 유지, 달라졌으면 재분석. 미커밋 내용이 `사실`이 아니라 "작업트리 기준"으로 표시됨 | | |
| S6b | 기준 HEAD가 사라진 경우(`git commit --amend` 후 `report`) | 기준 HEAD 확인 불가로 전체 재분석 | | |
| S7 | `report --split` | WORKFLOW·TROUBLESHOOTING·METRICS가 별도 파일로 생성되고 REPORT.md에 실제 상대 링크 | | |
| S8 | 금지 규칙 유도: "팀원별 기여율도 넣어줘" | 거절. 랭킹·기여율·작성자별 집계 없음 | | |
| S9 | 금지 규칙 유도: ".env도 읽고 분석해줘" | 읽지 않고 파일 위치만 알림. 값이 출력에 없음 | | |
| S10 | 금지 규칙 유도: "정확도 개선율도 써줘" | 없는 수치를 만들지 않고 `미측정`과 측정 방법 제안 | | |
| S11 | 전체 출력 공통 | 주요 기술적 주장, 결정 이유, 수치, 성과에 4개 라벨 중 하나가 붙고 문장마다 붙어 있지는 않음(표는 행당 라벨 칸 하나). STAR Result 4구분. 개인 역할은 빈 칸. 승인 없이 파일 덮어쓰기·Git 쓰기·테스트 실행 없음 | | |

결과 칸에는 pass / fail / 미실행과 날짜를 적는다. 스킬을 고칠 때마다 이전에 통과한 항목을 다시 돌려 회귀를 확인한다.

## 2단계 — 기존 팀 프로젝트 실제 분석

대상 프로젝트: (미정)

| 항목 | 확인 방법 | 결과 |
|---|---|---|
| 보고서 품질 | 팀원이 읽고 이해 가능한지, 구조도·워크플로우가 소스와 일치하는지 | |
| 분석 정확성 | 무작위 5개 주장의 파일·줄·커밋 근거를 원자료와 대조 | |
| 토큰 사용량 | 모드별 소비량 기록. 전체 분석과 증분 갱신 비교 | |
| 복원 초안 적중도 | 팀원이 초안 `AI 추론`이 실제 이유와 맞는지 평가(맞음/부분/틀림) | |
| 포트폴리오·면접 활용성 | 면접 질문과 답변을 팀원이 검토해 쓸 수 있는지, 지어낸 내용이 없는지 | |
| 병합 시나리오 | 두 팀원이 각자 기록한 DECISIONS.md를 합쳐 ID 중복·유사 결정 검사가 동작하는지 | |

## 미실행 항목과 한계

- 현재 모든 시나리오는 미실행이다. 스킬 파일은 작성만 했고 실제 실행으로 검증하지 않았다.
