# Agent Workspace Boilerplate

AI 에이전트와 일하는 작업 환경의 뼈대다. 모델은 누구나 같은 것을 쓴다. 차이는 모델을 둘러싼 셋업에서 나온다: 브리핑하는 방식, 읽을 수 있는 메모리, 반복하는 일의 지침, 그게 작동하는지 테스트하는 방법.

전부 일반 텍스트 파일이다. 도구나 모델이 바뀌어도 그대로 옮겨 갈 수 있다. 로컬 폴더에서 도는 도구(Claude Code, Codex 등)를 기준으로 만들었다.

## 시작

```bash
git init
```

그다음 에이전트 세션에서 `/setup`을 실행한다. 딱 하나만 한다면 `brain/`부터 채운다.

## 구조

| 경로 | 무엇 | 가이드 파트 |
|---|---|---|
| `briefs/` | 브리프 템플릿, 저장된 브리프, `today/`, `backlog/` | 1. 브리핑 |
| `brain/` | 메모리. `AGENTS.md`가 규칙, 나머지가 내용 | 2. 메모리 |
| `skills/` | 한 가지 일을 위한 한 페이지 지침서 | 3. 스킬 |
| `evals/` | 스킬별 사례, 채점기, 결과 | 4. 평가 |
| `brain/taste.md`, `brain/inspiration/`, `brain/annoyances.md` | 안목과 주도성 | 5. 안목 |
| `skills/manager/`, `logs/` | 병렬 에이전트와 진행 로그 | 6. 병렬 |
| `brain/tools.md`, `brain/routines.md`, `brain/proposed/` | 도구 연결, 예약 루틴, 야간 제안 | 7. 일정 |
| `docs/GUIDE.md` | 원문 가이드의 모든 항목과 구현 위치 대조표 | 전체 |

`CLAUDE.md`는 `brain/AGENTS.md`를 불러오고, 루트 `AGENTS.md`와 `.claude/skills`는 각각 `brain/AGENTS.md`와 `skills/`로 가는 링크다. 원본은 한 곳에만 있다.

## 스킬

| 언제 | 스킬 |
|---|---|
| 작업 시작 | `/brief` |
| 작업 끝 | `/wrap-up`, 세션을 넘길 때 `/handoff` |
| 매일 | `/inbox-sort`, `/morning-briefing`, `/nightly-review` |
| 매주 | `/brain-cleanup`, `/annoyance-fix` |
| 스킬 만들기와 평가 | `/make-skill`, `/eval-build`, `/eval-run`, `/eval-improve` |
| 안목 | `/taste-review`, `/taste-discover`, `/taste-five` |
| 병렬 | `/manager` |
| 처음 한 번 | `/setup`, `/interview` |

## 습관

- 작업 하나에 세션 하나. 답이 흐려지면 `/handoff` 후 새 세션.
- 결과가 빗나가면 결과물이 아니라 브리프를 고치고 다시 돌린다.
- 거절할 때마다 이유 한 문장을 `brain/taste.md`에.
- 불편한 것을 볼 때마다 한 줄을 `brain/annoyances.md`에.
- 스킬은 한 번에 한 가지만 바꾸고, 평가 점수가 오를 때만 유지한다.
- 병렬 결과는 하루 두 번 몰아서 검토한다.
- 한도에 걸리면 먼저 묻는다. 에이전트가 한도를 기다리나, 나를 기다리나. 나를 기다린다면 답은 더 나은 브리프다.

## 출처

이 저장소는 Greg Isenberg의 글 "How to get dangerously good with AI agents"를 따라 만들었다.

- 영어 원문: https://x.com/gregisenberg/status/2128546860163879229
- 한국어 번역(Humbleman, "AI 에이전트를 무섭도록 잘 쓰는 법"): https://x.com/Cryptowombat125/status/2129576866520698981

글의 일곱 파트와 셋업 지름길을 파일로 옮겼다. 항목별 대응은 [docs/GUIDE.md](docs/GUIDE.md)에 있다. 원문과 다른 점은 다음과 같다.

- Grok Bot(클라우드 봇) 관련 내용은 뺐다.
- 예시는 개발 작업으로 바꿨다.
- 원문의 복사용 프롬프트는 `skills/`의 스킬로 만들었다.
- 원문에 파일 이름이 없던 항목에는 파일을 새로 만들었다: `brain/annoyances.md`, `brain/routines.md`, `brain/tools.md`, `brain/inspiration/`, `logs/`.
