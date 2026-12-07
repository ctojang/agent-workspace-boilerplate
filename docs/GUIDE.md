# 가이드 항목 대조표

원문: Greg Isenberg, "How to get dangerously good with AI agents" (https://x.com/gregisenberg/status/2128546860163879229)
한국어 번역: Humbleman, "AI 에이전트를 무섭도록 잘 쓰는 법" (https://x.com/Cryptowombat125/status/2129576866520698981)

이 표는 한국어 번역으로 만들고 2026-12-07에 영어 원문과 문단 단위로 대조했다. 번역에서 빠지거나 뜻이 달라진 항목은 없었다.

원문의 모든 항목을 요약하고 이 저장소의 어디에 구현했는지 적는다. Grok Bot 관련 내용은 쓰지 않으므로 제외했다. "습관"은 파일이 아니라 사람이 지킬 일이다.

## 핵심
모두 같은 모델을 쓴다. 차이는 셋업이다. 모든 파트가 같은 동작이다: 머릿속에만 있던 것(원하는 것, 아는 것, 일하는 방식, 좋은 것의 기준)을 꺼내 에이전트가 읽을 수 있는 곳에 적는다. 파일은 도구보다 오래 남는다. 하나만 한다면 오늘 메모리 폴더를 만든다.

## 0. 에이전트가 어디에 살지
| # | 항목 | 구현 |
|---|---|---|
| 0.1 | 로컬 폴더형 도구(Claude Code, Codex, Hermes Agent, OpenClaw): 파일이 다 보이고, git으로 관리하고, 같은 폴더에 여러 모델을 연결한다 | 저장소 전체. `CLAUDE.md`와 `AGENTS.md`가 같은 규칙을 가리킴 |
| 0.2 | 클라우드형(Grok Bot)과 그 대응 관계 | 제외 |
| 0.3 | 오래 고민하지 말고 매일 열 도구를 고른다. 기술에 익숙하지 않으면 클라우드 봇이 시작하기 쉽다 | 습관. 이 저장소는 로컬 폴더형을 전제로 함 |
| 0.4 | 메모리, 스킬, 평가는 일반 텍스트 사본으로 보관해 옮겨 갈 수 있게 한다 | `brain/`, `skills/`, `evals/` 전부 Markdown |

## 1. 신입 직원에게 하듯 브리핑하라
| # | 항목 | 구현 |
|---|---|---|
| 1.1 | 좋은 프롬프트는 좋은 브리프다. 한 줄을 주면 한 줄짜리 답이 온다 | `briefs/README.md` |
| 1.2 | 목표, 맥락, 완료 기준, 피할 것, 검수를 매번 같은 형식으로 | `briefs/_template.md` |
| 1.3 | 마지막 줄이 가장 중요하다: 시작 전 최대 다섯 가지 질문 | `briefs/_template.md`, `brain/AGENTS.md` 일하는 방식 |
| 1.4 | 실제 작업으로 채운 예시 | `briefs/_example.md` (개발 작업으로 바꿈) |
| 1.5 | 큰 작업은 계획을 받아 승인한 뒤 시작 | `briefs/_template.md` 계획 승인, `brain/AGENTS.md` |
| 1.6 | 스타일이 중요하면 좋아하는 예시 하나, 질색하는 예시 하나 | `briefs/_template.md` 예시 |
| 1.7 | 인턴 테스트: 맥락 없는 인턴이 그 한 장으로 해낼 수 있는가 | `briefs/README.md`, `skills/brief` |
| 1.8 | 타이핑 말고 말로 불러 주고, 에이전트가 템플릿에 맞춰 정리 | `skills/brief` |
| 1.9 | "피할 것"에는 이미 시도했다 안 된 것 | `briefs/_template.md`, `skills/brief` 4단계 |
| 1.10 | 일부러 반대 의견을 요청한다 | `brain/AGENTS.md` 일하는 방식, `briefs/README.md` |
| 1.11 | 결과가 빗나가면 결과물이 아니라 브리프를 고치고 다시 돌린다 | `briefs/README.md`, `README.md` 습관 |
| 1.12 | 모든 브리프를 저장한다. 반복해서 쓰는 브리프가 스킬 후보다 | `briefs/`, `skills/brief` 마치기 전에, `skills/wrap-up` 5단계 |

## 2. 메모리를 줘라
| # | 항목 | 구현 |
|---|---|---|
| 2.1 | 메모리는 작업 전에 읽는 일반 텍스트 폴더다 | `brain/` |
| 2.2 | AGENTS.md, me.md, voice.md, facts.md, decisions.md, people/, projects/ | `brain/`의 같은 이름 파일과 `_template.md` |
| 2.3 | 규칙 파일 이름은 도구마다 다르다(Claude Code는 CLAUDE.md) | `CLAUDE.md`가 `brain/AGENTS.md`를 불러옴, 루트 `AGENTS.md` 링크 |
| 2.4 | 규칙: 먼저 읽기, 관련 사람·프로젝트 페이지 읽기, 삭제 금지와 날짜 붙이기, 충돌 시 묻기, 불확실하면 묻기 | `brain/AGENTS.md` 먼저 읽을 것, 메모리 규칙 |
| 2.5 | git으로 변경 이력을 남긴다. Obsidian으로 열어도 된다 | `git init`, `brain/`을 Obsidian 볼트로 열면 됨 |
| 2.6 | 말로 채우는 게 가장 빠르다(20분) | `skills/interview` |
| 2.7 | 인터뷰: 한 번에 한 질문, 사업 → 결정 방식 → 하지 말아야 할 말, 25개 후 작성 | `skills/interview` |
| 2.8 | 이미 쌓인 자료(보낸 메일, 녹취록, 제안서, 게시물)의 실제 문장으로 voice.md 작성 | `skills/interview` 5단계, `brain/voice.md` |
| 2.9 | 모든 작업을 brain 업데이트로 마무리 | `skills/wrap-up`, `brain/AGENTS.md` |
| 2.10 | 같은 말을 두 번 해야 하면 폴더에 뭔가 빠진 것 | `skills/wrap-up`, `skills/nightly-review` |
| 2.11 | 파일 하나는 한 페이지. 넘으면 나눈다 | `brain/AGENTS.md` 메모리 규칙, `skills/brain-cleanup` |
| 2.12 | 매주 정리: 낡은 것, 어긋난 것, 중복을 목록으로 만들고 바꾸기 전에 묻기 | `skills/brain-cleanup` |
| 2.13 | inbox.md에 생각을 던지고 하루 끝에 분류 | `brain/inbox.md`, `skills/inbox-sort` |
| 2.14 | 컨텍스트 부패. 새 세션을 자주 열고 handoff.md로 이어받는다 | `skills/handoff` |
| 2.15 | 작업 하나에 세션 하나. 반복하거나 잊기 시작하면 새 세션 | `brain/AGENTS.md` 일하는 방식 |
| 2.16 | 리서치는 서브에이전트에게, 요약만 돌려받는다 | `brain/AGENTS.md` 일하는 방식 |

## 3. 나만의 스킬을 써라
| # | 항목 | 구현 |
|---|---|---|
| 3.1 | 스킬은 한 가지 일을 위한 한 페이지 지침서, 평범한 말로 | `skills/*/SKILL.md` |
| 3.2 | 빈 페이지에서 시작하지 않는다. 한 번 같이 하고 배운 것을 적는다 | `skills/make-skill` |
| 3.3 | 포함할 것: 언제 쓰는지, 단계, 완료 전 확인, 고쳐 준 실수 전부. `skills/[이름]/SKILL.md`로 저장 | `skills/make-skill` 1, 7단계 |
| 3.4 | 예시 스킬의 형태(이름, 설명, 단계, 마치기 전에, 날짜 붙은 피할 실수) | `skills/make-skill` 형식 |
| 3.5 | 설명 한 줄에 가장 공을 들인다. 실제로 입에서 나오는 표현으로 | `skills/make-skill` 3단계, 모든 스킬의 `description` |
| 3.6 | 첫 버전은 틀린다. 틀릴 때마다 한 줄 추가. 대여섯 번이면 내 방식대로 한다 | `skills/make-skill` 마치기 전에, `skills/wrap-up` 4단계 |
| 3.7 | 첫 스킬은 가장 하기 싫은 주간 업무, 다음은 매일 하는 일, 그다음 나만 할 줄 아는 일 | `skills/setup` 4단계 |
| 3.8 | 스킬 하나에 한 가지 일 | `skills/make-skill` 4단계 |
| 3.9 | 모든 스킬에 "완료된 모습" | `skills/make-skill` 5단계, 모든 스킬의 마지막 줄 |
| 3.10 | 스킬은 폴더가 될 수 있다: 결과물 예시 세 개, 템플릿, 스크립트 | `skills/make-skill` 6단계 |
| 3.11 | 단계마다 이유를 적는다 | `skills/make-skill` 2단계 |
| 3.12 | 새 세션에서 스킬만으로 되는지 확인 | `skills/make-skill` 마치기 전에 |
| 3.13 | 남이 공개한 스킬은 내용이 아니라 구성을 배운다 | 습관 |

## 4. 평가로 테스트하라
| # | 항목 | 구현 |
|---|---|---|
| 4.1 | 평가는 시험이다. 한 가지를 바꾸고 점수가 오를 때만 유지한다. 감으로 판단하지 않는다 | `evals/README.md` |
| 4.2 | 첫 평가는 스킬 하나를 중심으로, 오후 한나절 | `skills/eval-build` |
| 4.3 | 먼저 최근 세션 30개를 전체 읽고 통과/실패와 한 줄 메모. 반복 실패 네다섯 가지를 찾는다 | `skills/eval-build` 2단계 |
| 4.4 | 실제 사례 20개쯤. 입력과 훌륭한 결과물을 저장 | `skills/eval-build` 3단계 |
| 4.5 | 사례 폴더: input.md, great.md, notes.md | `evals/_template/cases/_example/` |
| 4.6 | 3분의 1은 어려운 사례, 과거에 틀린 사례 포함 | `skills/eval-build` 4단계 |
| 4.7 | 단순한 것은 스크립트로, 나머지는 두 번째 모델을 심판으로 | `evals/_template/grader.md` |
| 4.8 | 심판 프롬프트: PASS/FAIL과 이유 한 문장, 엄격하게, 확신 없으면 FAIL | `evals/_template/grader.md` |
| 4.9 | 점수 척도 대신 통과/실패 질문 3~6개. 점수는 통과 비율 | `evals/README.md` 채점 규칙 |
| 4.10 | 심판은 작업 모델과 다른 모델 | `evals/README.md`, `skills/eval-run` 3단계 |
| 4.11 | 결과 10개를 직접 채점해 심판과 맞춘다 | `skills/eval-build` 7단계, `grader.md` 보정 기록 |
| 4.12 | 블라인드 양자 비교(글, 디자인) | `skills/eval-run` compare 옵션 |
| 4.13 | 전체 실행: 모든 사례 실행, 채점, 점수표, 최악 세 개, 변경 제안 하나 | `skills/eval-run` |
| 4.14 | 루틴: 한 가지 바꾸고 다시 돌린다. 실제 실패를 사례에 추가. 안정되면 매일 밤 예약 | `evals/README.md` 돌리는 규칙, `brain/routines.md` |
| 4.15 | 사례마다 세 번 돌려 편차를 본다 | `skills/eval-run` 1단계 |
| 4.16 | 점수 옆에 비용과 시간 | `skills/eval-run` 4단계, `evals/_template/log.md` |
| 4.17 | 들여다보지 않는 사례 5개를 빼 두고 몇 주에 한 번 돌린다 | `evals/_template/holdout/`, `skills/eval-run` holdout 옵션 |
| 4.18 | 단계를 켜고 끈 채로 돌려 군더더기를 지운다 | `skills/eval-run` ablation 옵션 |
| 4.19 | 새 모델이 나오면 다시 돌린다 | `evals/README.md` 돌리는 규칙 |
| 4.20 | 루프를 에이전트에게 넘긴다(카파시의 패턴). 수정 파일 하나, 숫자 하나, 한 번에 하나 | `skills/eval-improve` |
| 4.21 | 루프: 최대 20번, 오르면 커밋 아니면 되돌림, log.md 한 줄, 95%에서 멈추고 holdout 실행 | `skills/eval-improve` |
| 4.22 | 퇴근 전에 돌리고 아침에 로그를 읽는다 | 습관, `evals/[이름]/log.md` |
| 4.23 | 정직 규칙 둘: 사례와 채점기는 잠근다. 마지막에 별도 사례로 확인한다 | `skills/eval-improve` |

## 5. 안목과 주도성을 길러라
| # | 항목 | 구현 |
|---|---|---|
| 5.1 | taste.md: 좋아하는 작업 다섯, 싫어하는 작업 다섯, 항상, 절대, 기준 | `brain/taste.md` |
| 5.2 | 거절할 때마다 이유 한 문장을 추가. 에이전트는 작업 전에 읽는다 | `brain/taste.md` 거절 기록, `brain/AGENTS.md` 먼저 읽을 것 |
| 5.3 | 다섯 버전을 만들어 하나를 고르고 나머지의 탈락 이유를 적는다 | `skills/taste-five` |
| 5.4 | 내가 만들었으면 좋았을 것을 모으는 폴더(스크린샷과 한 줄) | `brain/inspiration/` |
| 5.5 | 이력에서 내가 적지 않은 규칙을 근거와 함께 찾아낸다 | `skills/taste-discover` |
| 5.6 | 검토 에이전트에게 taste.md를 준다: 출고/수정/처음부터 다시, 인용과 어긴 규칙, 다시 쓰지 않기 | `skills/taste-review` |
| 5.7 | 짜증 나는 것을 전부 적고 주 1회 하나를 골라 해결 | `brain/annoyances.md`, `skills/annoyance-fix` |
| 5.8 | 첫 번째 "안 돼요"를 받아들이지 않고 다른 방법 세 가지를 묻는다 | `brain/AGENTS.md` 일하는 방식 |
| 5.9 | 묻지 않고 해도 되는 일과 반드시 물어야 하는 일의 목록 | `brain/AGENTS.md`의 두 목록 |

## 6. 에이전트를 여러 개 돌려라
| # | 항목 | 구현 |
|---|---|---|
| 6.1 | 서로 의존하지 않는 작업 세 개의 브리프로 시작 | `briefs/today/`, `skills/manager` 1단계 |
| 6.2 | 에이전트마다 작업 공간: 코드는 git worktree, 그 밖은 별도 폴더 | `skills/manager` 2단계 |
| 6.3 | 다른 연구소 모델의 검토 에이전트가 taste와 평가 기준으로 먼저 확인 | `skills/manager` 5단계 |
| 6.4 | 내 역할은 요약을 읽고 승인, 되돌려 보내기, 취소를 정하는 것 | `skills/manager` 8단계, 마치기 전에 |
| 6.5 | 병렬에는 끝이 명확하고 평가가 있는 작업. 모호한 작업은 직접 | `skills/manager` 첫 문단 |
| 6.6 | 매니저 에이전트: 브리프를 읽고, 시작시키고, 평가와 검토를 돌리고, 요약 하나, 끝나거나 막히기 전에는 묻지 않기 | `skills/manager` |
| 6.7 | 두세 개로 시작해 하나씩 늘린다. 부족해지는 건 내 검토 시간이다 | `skills/manager` 1단계, 습관 |
| 6.8 | 각 에이전트가 로그 파일에 쓰고 하루 두 번 몰아서 검토 | `logs/`, `skills/manager` 4단계 |
| 6.9 | 백로그 폴더. 하루 끝에 말로 채운다 | `briefs/backlog/`, `skills/manager` 6단계 |
| 6.10 | 계획과 검토에 가장 강한 모델, 나머지는 빠르고 저렴한 모델 | `brain/AGENTS.md` 모델, `skills/manager` 3단계 |
| 6.11 | 한도에 걸리면: 에이전트가 한도를 기다리나, 나를 기다리나. 나라면 더 나은 브리프가 답 | `README.md` 습관 |
| 6.12 | 정말 한도라면 다른 연구소 요금제를 먼저 추가(검토 모델이 달라짐), 그다음 가장 많이 쓰는 쪽 좌석. 정리된 일이 준비됐을 때만 본전 | 습관 |
| 6.13 | 무엇에 돈을 내든 메모리, 스킬, 평가는 일반 파일로 | 저장소 전체 |

## 7. 도구를 연결하고 일정에 올려라
| # | 항목 | 구현 |
|---|---|---|
| 7.1 | 도구는 하나씩. 이메일과 캘린더 읽기 전용부터. MCP 커넥터를 쓰고, 연결마다 작은 테스트 | `brain/tools.md` |
| 7.2 | 아침 브리핑: 평일 07:30, 답장 필요한 메일 셋과 초안, 회의와 준비 한 줄, 미처리 건. 초안만 | `skills/morning-briefing` |
| 7.3 | 패턴: 손으로 한 번 → 스킬로 저장 → 일정에 올린다 | `brain/routines.md` |
| 7.4 | 야간 리뷰("꿈꾸기"): 23:00, 고쳐 준 것·두 번 요청한 것·반복한 일을 찾아 정확한 변경을 `brain/proposed/[날짜].md`에 제안. 실제 파일은 바꾸지 않고 아침에 승인 | `skills/nightly-review`, `brain/proposed/` |
| 7.5 | 비밀번호와 카드 번호는 금고에. 채팅에 넣지 않는다 | `brain/AGENTS.md` 비밀, `.gitignore` |
| 7.6 | 보내기, 결제, 삭제처럼 되돌릴 수 없는 일은 먼저 묻는다 | `brain/AGENTS.md` 반드시 먼저 물어볼 일 |
| 7.7 | 새 루틴은 두어 주 초안 모드. 열 번 연속 동의하면 자동으로 | `brain/routines.md` |

## 지름길: 셋업을 에이전트에게
| # | 항목 | 구현 |
|---|---|---|
| S.1 | 여덟 단계 셋업 프롬프트(폴더, 규칙, 인터뷰, 첫 스킬, 평가, 실행, taste, 예약) | `skills/setup`. 원문 1단계 문장은 `skills/`, `evals/`, `briefs/`가 `brain/` 안인지 옆인지 모호하다. 원문의 다른 경로 예시(`skills/[name]/SKILL.md`, `evals/[name]/cases`, `briefs/today/`)를 따라 루트에 뒀다 |
| S.2 | 단계마다 만든 것과 위치를 말하고, 못 하는 단계는 수동 방법을 안내 | `skills/setup` 첫 문단 |
| S.3 | 가이드 전체를 함께 주면 각 단계의 이유를 설명할 수 있다 | `skills/setup`이 이 문서를 참조 |

## 실제 예약은 아직 없다
`/morning-briefing`과 `/nightly-review`는 스킬만 있다. 일정 등록과 이메일·캘린더 연결은 `/setup` 8단계에서 직접 한다.
