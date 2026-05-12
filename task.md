# Task — Study Companion (`stdc`)

> PRD v0.1.2 (2026-05-12) / ROADMAP v0.2.0 기반 실행 task 리스트. 체크박스 단위로 진행/완료 추적.
> CLAUDE.md Working Principles 5개를 모든 task 수행 시 준수한다.

---

## 진행 안내

- 각 task는 **ID**, **출처**(ROADMAP §X.Y / PRD §N F#), **DoD**, **의존성**을 명시
- 의존성 있는 task는 선행 task ID로 표기. 같은 Phase 내부 의존도 명시
- 추측한 부분은 task 본문에 **근거:** 라벨로 명시 (CLAUDE.md Principle #2)
- **확인 필요** 항목은 진행 중 막히면 사용자에게 묻기. Open Questions 섹션과 교차참조
- 시간 추정 없음 — PRD §7 ("시간 정량 SLO 없음, 학습 우선") 원칙
- 셸 명령은 PowerShell 구문. (`$env:VAR`, 백슬래시 경로, `;` 체이닝)

---

## Phase 0 — 개발 환경 설정

> 출처: ROADMAP Phase 0 / PRD §9 Step 1
> 목표: 패키지 골격 만들기 전, 로컬 LLM이 한국어로 살아 움직이는 것을 손으로 확인한다.

- [x] **T0.1** LM Studio 서버 ON + 모델 LOADED + `/v1/models` API 검증
  - 출처: ROADMAP 0.4.1, 0.4.2, 0.4.3
  - DoD: `lms server status`가 Running 응답. `lms ls`에서 `qwen/qwen3.5-9b` ✓ LOADED. `curl http://localhost:1234/v1/models`가 200 + `data[].id == "qwen/qwen3.5-9b"` 포함.
  - 의존성: (없음)
  - 실측 (2026-05-12): `lms server status` → "The server is running on port 1234." / `lms ls` → `qwen/qwen3.5-9b 9B qwen35 6.55GB Local ✓ LOADED` + embedding 1개 / `Invoke-WebRequest /v1/models` → HTTP 200 + `data[].id` 에 `qwen/qwen3.5-9b`, `text-embedding-nomic-embed-text-v1.5` 두 개 포함. `lms.exe` 경로: `C:\Users\FAMILY\.lmstudio\bin\lms.exe`.

- [x] **T0.2** 한국어 `chat/completions` sanity check + VRAM 16GB 내 동작 확인
  - 출처: ROADMAP 0.4.4 / PRD §9 Step 1
  - DoD: PowerShell here-string으로 `/v1/chat/completions` POST → HTTP 200 + 한국어 두 문장 응답 + VRAM 작업 관리자/`nvidia-smi`에서 16GB 이내. CLAUDE.md Principle #4 가공 없이 기록.
  - 의존성: T0.1
  - 실측 (2026-05-12): HTTP 200 + 한국어 두 문장 응답 정상. `choices[0].message.content` 원문 = `"저는 사용자의 질문에 답변하고 다양한 작업을 도와드리는 인공지능입니다. 궁금한 점이나 도움이 필요하시면 언제든지 편하게 말씀해 주세요."` (잘림 없음, `finish_reason: stop`). `usage` = `prompt_tokens: 21, completion_tokens: 701, total_tokens: 722`. VRAM `nvidia-smi` 16303 MiB total / 호출 전 9106 used / 호출 후 9100 used (≈ 16GB 한도의 56%). model id: `qwen/qwen3.5-9b`.
  - **추가 발견 (가공없이)**:
    1. qwen3.5-9b는 **reasoning model** — 응답에 `reasoning_content` 필드 별도 포함. `completion_tokens_details.reasoning_tokens = 669` (총 completion 701 중 669가 thinking trace). 사용자에게 보일 본문은 짧지만 실제 생성량은 ~10배. Phase 5 JSON 모드/Phase 6 토큰 카운트 시 reasoning 토큰 비용을 별도로 추적해야 할 가능성 — Open Question 신규 후보.
    2. **`usage.prompt_tokens` / `usage.completion_tokens` 둘 다 LM Studio가 채움이 확인됨** — task.md "추가 확인 필요" 섹션의 해당 항목 사전 해소 (T6.3 의존성 해제). `reasoning_tokens`까지 분리해서 줌.
    3. 응답 본문 앞에 빈 줄 2개(`\n\n`)가 prefix로 옴 — formatter 단계에서 trim 필요 가능성.

- [x] **T0.3** uv 프로젝트 초기화 + Python 3.12 pin + 의존성 추가
  - 출처: ROADMAP 0.3, 0.3.1
  - DoD: `uv init --package --name stdc` + `uv python pin 3.12` → `.python-version`(=3.12), `pyproject.toml`, `uv.lock` 생성. 런타임 의존성 8개(`typer rich pypdf pdfplumber python-frontmatter pyperclip python-dotenv openai`) + dev 3개(`pytest pytest-cov ruff`) 추가. dev 도구 선택은 Q5 미해소 — 일단 ruff 추가, 사용자 반대 시 교체.
  - 의존성: (없음)
  - 실측 (2026-05-12): Python 3.12.12. 런타임 — typer 0.25.1, rich 15.0.0, pypdf 6.11.0, pdfplumber 0.11.9, python-frontmatter 1.1.0, pyperclip 1.11.0, python-dotenv 1.2.2, openai 2.36.0. Dev — pytest 9.0.3, pytest-cov 7.1.0, ruff 0.15.12. PRD §11 폴더 구조에 맞춰 uv 기본 `src/stdc/` 레이아웃 → 루트 `stdc/`로 이동(`[tool.uv.build-backend] module-root = ""`).

- [x] **T0.4** 의존성 import 스모크 + openai SDK로 LM Studio `/v1/models` 통신 검증
  - 출처: ROADMAP 0.3.2
  - DoD: `uv run python -c "import typer, rich, pypdf, pdfplumber, frontmatter, pyperclip, openai; print('imports ok')"` 정상. `uv run python -c "from openai import OpenAI; c=OpenAI(base_url='http://localhost:1234/v1', api_key='lm-studio'); print([m.id for m in c.models.list().data])"` 가 `qwen/qwen3.5-9b` 포함한 리스트 반환.
  - 의존성: T0.1, T0.3
  - 실측 (2026-05-12): 7개 모듈 모두 `imports ok`. `/v1/models` 응답 = `['qwen/qwen3.5-9b', 'text-embedding-nomic-embed-text-v1.5']`. PowerShell에서 `-c "..."` 다중 따옴표 이슈로 임시 스크립트 파일로 실행 후 삭제.

- [x] **T0.5** `.env.example` 작성 (커밋) + `.env`는 gitignore
  - 출처: ROADMAP 0.5 / PRD §11
  - DoD: 6개 키(`LMSTUDIO_BASE_URL`, `LMSTUDIO_API_KEY`, `STDC_DEFAULT_MODEL`, `STDC_MAX_CONTEXT`, `STDC_VAULT_PATH`, `STDC_AUTO_COPY`) 포함. `STDC_MAX_CONTEXT=4096`(LM Studio GUI 현재 설정과 동기화). `STDC_VAULT_PATH`는 빈 값(Q4 확인 필요 — 본인 환경값은 `.env`에만 채움).
  - 의존성: (없음)
  - 실측 (2026-05-12): `.env.example` 생성. 6키 모두 PRD v0.1.2 §11 그대로. `.env` 자체는 미생성 (T0.6 `.gitignore`에 의해 무시되도록 설계). gitignore 자체는 T0.6에서 추가.

- [x] **T0.6** `.gitignore` 작성 (PRD §2 프라이버시 우선)
  - 출처: ROADMAP 0.6
  - DoD: `.env`, `.venv/`, `__pycache__/`, `*.pyc`, `.pytest_cache/`, `.ruff_cache/`, `.coverage`, `dist/`, `build/`, `*.egg-info/`, `tests/samples/*.pdf`, `tests/samples/*.md` 포함. 골든셋은 사적 자료 가능성 — 기본 무시.
  - 의존성: (없음)
  - 실측 (2026-05-12): `.gitignore` 생성. ROADMAP 0.6의 12개 항목 + 추가로 `.claude/` (Claude Code 에이전트/메모리 디렉터리 — 로컬 전용)를 무시 목록에 포함. `git status`로 `.claude/`가 untracked → ignored로 전환됨 확인.

---

## Phase 1 — PoC: PDF/MD → 콘솔 요약

> 출처: ROADMAP Phase 1 / PRD §9 Step 2, §6 F1
> 목표: 패키지 구조 없이 30~50줄 단일 스크립트로 끝-에서-끝 워크플로우를 가장 짧게 통과시킨다. **청크 분할/통합 패스 안 함** (PRD §5 "컨텍스트 들어가면 청킹 생략").

- [ ] **T1.1** PDF 텍스트 추출 (`pypdf` 단일 경로, fallback 없음)
  - 출처: ROADMAP Phase 1 / PRD §10 (Windows pypdf 인코딩 리스크)
  - DoD: `pypdf.PdfReader`로 페이지 텍스트 합쳐 반환하는 함수 작성. UTF-8 명시(`encoding="utf-8"`). pdfplumber fallback은 Phase 3로 미룬다.
  - 의존성: T0.4

- [ ] **T1.2** Markdown 로딩 + frontmatter 분리 (`python-frontmatter`)
  - 출처: ROADMAP Phase 1 / PRD §6 F2 MD 입력 처리 정책
  - DoD: `.md` 파일을 `frontmatter.load`로 읽어 (metadata, body) 분리. PoC에선 body만 LLM에 투입. metadata 머지는 Phase 4에서.
  - 의존성: T0.4

- [ ] **T1.3** openai SDK 클라이언트 + 스트리밍 호출 + Rich 콘솔 출력
  - 출처: ROADMAP Phase 1 / PRD §8
  - DoD: `OpenAI(base_url=.env, api_key=.env)`로 클라이언트 생성. `chat.completions.create(model=qwen/qwen3.5-9b, stream=True, temperature=0.3)` 호출 → Rich 콘솔에 토큰 단위 스트리밍 출력. 인라인 프롬프트(요약 1개)를 그대로 박아둠.
  - 의존성: T0.4

- [ ] **T1.4** `scripts/poc_summarize.py` 통합 + 본인 학습자료 1~2개로 end-to-end 검증
  - 출처: ROADMAP Phase 1 / PRD §9 Step 2 DoD / PRD §10 "흥미 유지 실패" 리스크
  - DoD: `uv run python scripts/poc_summarize.py <file>` 형태로 PDF/MD 모두 받음 (확장자 분기). 콘솔에 한국어 마크다운 요약 출력 성공. 본인 자료(짧은 PDF 1 + MD 1) 즉시 투입하여 체감 효용 정성 확인.
  - 의존성: T1.1, T1.2, T1.3

---

## Phase 2 — 청크 분할 + 컨텍스트 자동 판단

> 출처: ROADMAP Phase 2 / PRD §9 Step 3, §5 (청킹 생략 조건), §10 (긴 자료 컨텍스트 손실)
> 목표: 컨텍스트 초과 자료(예: 100페이지 PDF)도 처리 가능. **컨텍스트에 들어가면 청킹 생략**.

- [ ] **T2.1** 토큰 길이 측정 방식 결정 + 구현
  - 출처: ROADMAP Phase 2 핵심 결정 포인트 / Open Question Q6
  - DoD: **확인 필요 (Q6)** — 정확한 토크나이저(`tiktoken` / `tokenizers`) vs 문자수 어림(예: 1토큰 ≈ 한글 1.5자) 중 하나 선택. 학습 가치는 전자, 의존성 최소화는 후자. 결정 후 텍스트 → 토큰 수 함수 구현.
  - 의존성: T1.4

- [ ] **T2.2** 청크 분할 로직 (PDF 페이지 / MD H2·H3 헤딩 / fallback 단락·문장) + `STDC_MAX_CONTEXT` 컨텍스트 분기
  - 출처: ROADMAP Phase 2 / PRD §6 F1 처리 절차
  - DoD: 입력 토큰 수가 `STDC_MAX_CONTEXT` 이하면 단일 패스, 초과 시 의미 단위(PDF=페이지, MD=H2/H3) 우선 분할. 의미 단위로도 초과면 단락 → 문장 순으로 분할. 청크 크기는 `STDC_MAX_CONTEXT`에서 프롬프트·응답 마진을 뺀 값을 사용 (마진 값은 구현 시 명시, 근거 기록).
  - 의존성: T2.1

- [ ] **T2.3** 청크별 요약 + 최종 통합 패스
  - 출처: ROADMAP Phase 2 / PRD §6 F1 "청크가 여러 개면 최종 통합 패스"
  - DoD: 청크별로 요약 호출 → 결과를 모아 한 번 더 압축하는 통합 패스. PRD §10 "긴 자료 컨텍스트 손실" 리스크 완화.
  - 의존성: T2.2

- [ ] **T2.4** 100페이지급 PDF로 검증 (DoD)
  - 출처: ROADMAP Phase 2 / PRD §9 Step 3 DoD
  - DoD: 본인 자료 중 100페이지 가까운 PDF 1개를 받아 에러 없이 통합 요약까지 끝까지 완주. 결과 정성 확인 + VRAM 모니터링.
  - 의존성: T2.3

---

## Phase 3 — 패키지 구조화 + `stdc summarize` 정식 CLI

> 출처: ROADMAP Phase 3 / PRD §9 Step 4, §6 F1, §11 폴더 구조, §10 (pypdf 리스크)
> 목표: PoC 스크립트를 PRD §11 폴더 구조에 맞춰 정리하고 `stdc` 명령어로 노출한다.

- [ ] **T3.1** `stdc/` 패키지 골격 + `__main__.py` + `cli.py` (typer 앱) + `[project.scripts]` 등록
  - 출처: ROADMAP Phase 3 / PRD §11
  - DoD: `stdc/__init__.py`, `stdc/__main__.py`, `stdc/cli.py` 생성. typer 앱 정의. `pyproject.toml [project.scripts]`에 `stdc = "stdc.cli:app"` 등록. `uv run stdc --help` 동작.
  - 의존성: Phase 0 전체

- [ ] **T3.2** `stdc/config.py` — `.env` 로딩 + `STDC_*` 키 검증 + 기본값
  - 출처: ROADMAP Phase 3 / PRD §11
  - DoD: `python-dotenv`로 `.env` 로딩. 6개 키(`LMSTUDIO_BASE_URL`, `LMSTUDIO_API_KEY`, `STDC_DEFAULT_MODEL`, `STDC_MAX_CONTEXT`, `STDC_VAULT_PATH`, `STDC_AUTO_COPY`) 읽기 + 누락 시 한국어 안내. `STDC_MAX_CONTEXT`는 int 변환.
  - 의존성: T3.1

- [ ] **T3.3** `stdc/core/llm.py` — openai SDK 클라이언트 + 사전조건 체크 + 한국어 안내 (PRD §7 폴백 트리 2개 분기)
  - 출처: ROADMAP Phase 3 / PRD §7 (LM Studio 서버 미실행, 모델 unload)
  - DoD: openai SDK 클라이언트 팩토리. `/v1/models` 호출로 (1) 서버 OFF (2) 모델 unload 두 분기 감지 → 한국어 안내(`lms server start` 또는 GUI Developer 탭 Start Server / GUI My Models → Load)와 함께 종료. base_url은 `.env`에서 토글 가능하도록 인자화.
  - 의존성: T3.2

- [ ] **T3.4** `stdc/core/loaders/pdf.py` — pypdf 1차 + pdfplumber fallback
  - 출처: ROADMAP Phase 3 / PRD §5, §10 (Windows pypdf 리스크)
  - DoD: T1.1의 pypdf 로직 이전 + 추출 실패(빈 문자열/예외) 자동 감지 시 `pdfplumber`로 재시도. fallback 발생 시 한국어 로그 출력 (CLAUDE.md Principle #3 — 우회임을 명시).
  - 의존성: T3.1, T1.1

- [ ] **T3.5** `stdc/core/loaders/markdown.py` — `python-frontmatter` 분리
  - 출처: ROADMAP Phase 3 / PRD §11
  - DoD: T1.2의 frontmatter 로직 이전. (metadata, body) 반환. metadata 머지는 Phase 4에서.
  - 의존성: T3.1, T1.2

- [ ] **T3.6** Phase 2의 청크 로직을 `stdc/core/chunking.py`로 이전
  - 출처: ROADMAP Phase 3 / PRD §11
  - DoD: Phase 2의 T2.1~T2.3 함수를 모듈로 옮김. import 경로 정리. PoC 스크립트는 그대로 남겨두고 `stdc/core/`에서 동일 동작 검증.
  - 의존성: Phase 2 전체

- [ ] **T3.7** `stdc/core/formatter.py` — Rich 콘솔/파일 출력 + 스트리밍
  - 출처: ROADMAP Phase 3 / PRD §6 F1 옵션
  - DoD: Rich Console로 스트리밍 토큰 출력. `--output PATH`로 파일 저장 시 UTF-8. `--copy` 시 `pyperclip`으로 클립보드 복사 (opt-in, 기본 off).
  - 의존성: T3.1

- [ ] **T3.8** `stdc/commands/summarize.py` + `stdc/prompts/summarize.md` — F1 옵션 5개 구현
  - 출처: ROADMAP Phase 3 / PRD §6 F1
  - DoD: 옵션 5개(`--model`, `--length {short|medium|long}` 기본 short, `--temperature` 기본 0.3, `--output`, `--copy`) 전부 지원. `summarize.md` 프롬프트는 length 가이드(300/800/2000자) 분기를 `str.format` 변수로 받음. T3.3/T3.4/T3.5/T3.6/T3.7 조립.
  - 의존성: T3.3, T3.4, T3.5, T3.6, T3.7

- [ ] **T3.9** `stdc summarize file.pdf` / `file.md` 실행 검증 (PRD §9 Step 4 DoD)
  - 출처: ROADMAP Phase 3 / PRD §9 Step 4 DoD
  - DoD: `uv run stdc summarize <pdf>`와 `uv run stdc summarize <md>` 둘 다 동작. 5개 옵션 중 최소 3개(`--length`, `--temperature`, `--output`) 손으로 시험. LM Studio 서버 OFF/모델 unload 상태에서도 한국어 안내가 정상 출력되는지 확인.
  - 의존성: T3.8

---

## Phase 4 — `stdc notes` + frontmatter merge

> 출처: ROADMAP Phase 4 / PRD §9 Step 5, §6 F2, §10 (MD 다양성 리스크)
> 목표: Obsidian 호환 `.md` 출력. MD 입력 시 사용자 frontmatter 보존 + sc 메타 추가.

- [ ] **T4.1** `stdc/prompts/notes.md` — H2 4섹션 구조 강제 + 코드 블록 보존 가이드
  - 출처: ROADMAP Phase 4 / PRD §6 F2 / PRD §10 "MD 입력 다양성"
  - DoD: H2 4개(`## 핵심 개념` / `## 정의` / `## 예시` / `## 복습 포인트`) 출력 강제. "코드 블록은 그대로 보존" 가이드 명시. `str.format` 변수로 source 정보 주입.
  - 의존성: T3.8

- [ ] **T4.2** `stdc/core/formatter.py` 확장 — frontmatter 머지 (사용자 키 보존 + sc 메타 추가/덮어쓰기)
  - 출처: ROADMAP Phase 4 / PRD §6 F2 MD 입력 처리 정책
  - DoD: 사용자 키(`title`, `tags` 등) 보존. sc 메타 키(`processed_at`, `model`, `source`, `source_type`) 추가/덮어쓰기. PDF 입력 시 sc 메타만으로 frontmatter 생성. YAML 직렬화는 `python-frontmatter`로.
  - 의존성: T3.7

- [ ] **T4.3** 파일명 안전화 유틸 + `--filename` `str.format` 치환
  - 출처: ROADMAP Phase 4 핵심 결정 포인트
  - DoD: `{date}`, `{title}` 등 변수 치환. Windows 금지 문자(`<>:"/\|?*`) 제거 + 길이 제한. 한국어/특수문자 포함 시에도 안전한 파일명 생성.
  - 의존성: T3.1

- [ ] **T4.4** 태그 추출 — `--tag-vocab` 지정 시 프롬프트 분기 vs 자유 추출
  - 출처: ROADMAP Phase 4 핵심 결정 포인트 / PRD §5 (3~5개, vocabulary 있으면 거기서만 선택)
  - DoD: `--tag-vocab PATH`가 주어지면 프롬프트에 vocabulary 후보를 넘기고 그 안에서만 3~5개 선택하도록 강제. 미지정 시 LLM이 자유 추출. 학습 가치 측면에서 프롬프트 분기 우선(LLM에게 vocab을 보여줌).
  - 의존성: T4.1

- [ ] **T4.5** `stdc/commands/notes.py` — F2 4개 옵션 조립
  - 출처: ROADMAP Phase 4 / PRD §6 F2
  - DoD: 옵션 4개(`--output DIR` 필수, `--vault PATH`, `--filename "{date}-{title}"`, `--tag-vocab PATH`) 전부 지원. `--vault` 미지정이고 `STDC_VAULT_PATH` 있으면 그것 사용 (Q4 확인 필요). T4.1~T4.4 조립.
  - 의존성: T4.1, T4.2, T4.3, T4.4

- [ ] **T4.6** PDF 입력 + MD 입력 둘 다로 Obsidian 호환 `.md` 생성 검증 (PRD §9 Step 5 DoD)
  - 출처: ROADMAP Phase 4 / PRD §9 Step 5 DoD
  - DoD: `uv run stdc notes <pdf> -o <dir>` → sc 메타만 있는 frontmatter + 본문 4섹션. `uv run stdc notes <md_with_frontmatter> -o <dir>` → 사용자 키 보존 + sc 메타 머지. Obsidian에서 열어 정상 렌더 확인.
  - 의존성: T4.5

---

## Phase 5 — `stdc flashcards` + JSON 모드

> 출처: ROADMAP Phase 5 / PRD §9 Step 6, §6 F3, §7 (JSON 폴백)
> 목표: Q&A 마크다운/Anki CSV 생성. JSON 강제 + 정규식 fallback.

- [ ] **T5.1** `json_schema` 지원 여부 + **reasoning 누설 여부** 실측 (LM Studio + qwen3.5-9b)
  - 출처: ROADMAP Phase 5 핵심 결정 포인트 + 0.4.6 reasoning model 메모
  - DoD: 두 가지 실측 (CLAUDE.md Principle #4 — 결과 가공 없이 raw 요청/응답 1쌍 task body에 기록):
    1. 구조화 JSON 모드(`response_format={"type":"json_schema",...}`)가 동작? 미지원이면 `json_object` + 프롬프트 가이드(스키마 예시)로 폴백.
    2. **Reasoning 누설**: `json_object` 모드에서 `message.reasoning_content`로 분리되는지(예상, T0.2 0.4.6 참조) vs JSON 본문에 섞이는지. 분리면 `message.content`만 파싱. 섞이면 후처리 추가.
  - 의존성: T3.3

- [ ] **T5.2** `stdc/core/llm.py`에 JSON 호출 헬퍼 추가 (3단계 폴백)
  - 출처: ROADMAP Phase 5 / PRD §7 JSON 파싱 실패 행
  - DoD: (1) `response_format={"type":"json_object"}` (T5.1 결과에 따라 `json_schema`도) — (2) 응답 파싱 실패 시 동일 요청 1회 재시도 — (3) 그래도 실패 시 정규식 fallback + 한국어 경고(`[경고] JSON 모드 실패, 정규식으로 추출했습니다`). CLAUDE.md Principle #3 — 우회임 명시.
  - 의존성: T5.1

- [ ] **T5.3** `stdc/prompts/flashcards.md` — JSON 스키마 예시 + count/difficulty 가이드
  - 출처: ROADMAP Phase 5 / PRD §6 F3
  - DoD: JSON 출력 스키마 예시 명시(필드: `front`, `back`, `tags`, `difficulty`). `--count N`과 `--difficulty {easy|medium|hard|mixed}`를 `str.format` 변수로 받음.
  - 의존성: T3.8

- [ ] **T5.4** Q&A → Markdown / Anki CSV / JSON 3개 출력 포맷터
  - 출처: ROADMAP Phase 5 / PRD §6 F3
  - DoD:
    - Markdown: `## Q1` / `**A:** ...` 형식 (포맷은 구현 시 결정).
    - Anki CSV: 3컬럼 `Front,Back,Tags`. 한국어/쉼표/줄바꿈/따옴표 RFC 4180 이스케이프.
    - JSON: 모델 응답 그대로 passthrough.
  - 의존성: T3.7

- [ ] **T5.5** `stdc/commands/flashcards.py` — F3 3개 옵션 조립
  - 출처: ROADMAP Phase 5 / PRD §6 F3
  - DoD: 옵션 3개(`--count` 기본 10, `--format {markdown|anki|json}` 기본 markdown, `--difficulty {easy|medium|hard|mixed}` 기본 mixed) 전부 지원. T5.2/T5.3/T5.4 조립.
  - 의존성: T5.2, T5.3, T5.4

- [ ] **T5.6** 실제 자료로 검증 (PRD §9 Step 6 DoD)
  - 출처: ROADMAP Phase 5 / PRD §9 Step 6 DoD
  - DoD: 본인 학습자료 PDF/MD 각 1개로 `--format markdown`, `--format anki`, `--format json` 3개 포맷 모두 정상 생성. count 10/15에서 안정 추출(정규식 fallback 빈도 기록). Anki에서 CSV import 성공.
  - 의존성: T5.5

---

## Phase 6 — SQLite 이력 + 폴백 트리 + 골든셋 검증

> 출처: ROADMAP Phase 6 / PRD §9 Step 7, §7 (폴백 트리 전체), §11 (SQLite 스키마, ADR), §4 (골든셋)
> 목표: 운영 안정성. 모든 명령에 이력 저장과 실패 모드별 폴백을 입힌다. 골든셋 5개로 회귀 확인.

- [ ] **T6.1** `stdc/storage/history.py` — PRD §11 SQLite 스키마 그대로 구현 + DB 위치 결정 + 초기화
  - 출처: ROADMAP Phase 6 / PRD §11 / Open Question Q7
  - DoD: PRD §11 `jobs` 테이블 + 인덱스 2개(`idx_jobs_source`, `idx_jobs_started`) 생성. **확인 필요 (Q7)**: DB 위치를 `%LOCALAPPDATA%\stdc\history.db`(Windows 표준) vs 프로젝트 내 `.stdc/history.db`(관찰 편의) 중 결정. 최초 호출 시 자동 생성.
  - 의존성: T3.1

- [ ] **T6.2** 명령별 이력 저장 훅 연결 (`summarize` / `notes` / `flashcards`)
  - 출처: ROADMAP Phase 6
  - DoD: 각 명령 시작 시 `jobs` row 추가(`status='pending'`, `started_at`, `source_hash` SHA256, `params_json`). 종료 시 `finished_at`, `status='success'|'failed'`, `error_text`(실패 시), `output_path`(있을 시) 업데이트.
  - 의존성: T6.1, T3.9, T4.6, T5.6

- [ ] **T6.3** 토큰 측정 — `usage.prompt_tokens` / `usage.completion_tokens` 저장 + reasoning_tokens 처리 결정
  - 출처: ROADMAP Phase 6 핵심 결정 포인트 + 0.4.6 reasoning model 메모
  - 사전 확인 (2026-05-12 T0.2 실측): LM Studio가 `usage.prompt_tokens=21, completion_tokens=701`로 정상 채움 ✓. 추정 fallback 불필요.
  - DoD: 두 가지:
    1. `usage.prompt_tokens` / `usage.completion_tokens` → SQLite `tokens_in` / `tokens_out`에 저장.
    2. **확인 필요 (Q11)**: `completion_tokens`에 reasoning_tokens가 포함됨(T0.2: 669/701, 95%). `reasoning_tokens` 별도 컬럼(`reasoning_tokens_out`?) vs 합산만 추적 결정. 별도 컬럼이면 PRD §11 SQLite 스키마 추가 필요.
  - 의존성: T6.2

- [ ] **T6.4** PRD §7 폴백 트리 6개 분기 통합 점검 + 누락분 보강
  - 출처: ROADMAP Phase 6 / PRD §7 (6행)
  - DoD: PRD §7 표의 6개 분기 — (1) 컨텍스트 초과→청크 분할 (Phase 2/3) / (2) VRAM OOM→quantization·소형 모델 안내 / (3) JSON 파싱 실패→재시도+정규식 (Phase 5) / (4) 모델 미존재→`lms get` 안내 / (5) LM Studio 서버 미실행→`lms server start` 안내 (Phase 3) / (6) 모델 unload→GUI Load 안내 (Phase 3) — 전부 동작 확인. 누락된 (2)(4)를 보강.
  - 의존성: T3.3, T5.2

- [ ] **T6.5** 골든셋 5개 선정 + 배치 + gitignore (`.gitkeep`만 추적)
  - 출처: ROADMAP Phase 6 / PRD §4 / Open Question Q8
  - DoD: **확인 필요 (Q8)** — 본인 학습자료 5개(PDF 3 + MD 2) 선정. `tests/samples/`에 배치 + `.gitkeep`만 git에 추가. 사적 자료 외부 공개 의도 확인.
  - 의존성: Q8 (blocking)

- [ ] **T6.6** 골든셋 회귀 테스트 (15 케이스: 5자료 × 3명령)
  - 출처: ROADMAP Phase 6 / PRD §9 Step 7 DoD
  - DoD: `tests/test_golden.py` — pytest로 자료 5개 × 명령 3개 = 15 케이스 실행. 합격 기준은 "에러 없이 끝까지 통과" + 사람 눈 정성 확인 (PRD §5 자동 평가는 Out of Scope). 실행 시간은 SLO 없음.
  - 의존성: T6.2, T6.4, T6.5

- [ ] **T6.7** ADR 3개 작성 — `docs/decisions/`
  - 출처: ROADMAP Phase 6 / PRD §11
  - DoD: `001-model-choice.md` (qwen/qwen3.5-9b 선택 + LM Studio 채택 근거), `002-chunk-strategy.md` (T2.1/T2.2 결정), `003-cli-name-stdc.md` (PowerShell `sc` alias 충돌 회피). PRD/ROADMAP의 결정 근거를 모아 후술 참조용으로 정리.
  - 의존성: T6.6

- [ ] **T6.8** 회고 작성 — `docs/retrospective-v0.1.1.md`
  - 출처: ROADMAP Phase 6 / PRD §2 1순위(학습)
  - DoD: 학습한 것, 막힌 것, v0.2로 미루는 것 3섹션. PRD §2 1순위(로컬 LLM 학습) 추적 산출물. 윤색 없이 사실대로 (CLAUDE.md Principle #4).
  - 의존성: T6.6

---

## Phase 7 — v0.1.1 출시 정리

> 출처: ROADMAP Phase 7 / PRD §4 (정성 합격선)
> 목표: MVP를 "완료" 상태로 마감. 다음 진입 전 정리 단계.

- [ ] **T7.1** `README.md` 작성 — 설치/사용 예시 + Phase 0 셋업 요약
  - 출처: ROADMAP Phase 7
  - DoD: 설치(uv 셋업), Phase 0 사전조건(LM Studio 서버 ON + 모델 LOADED), 사용 예시 3개(`summarize` / `notes` / `flashcards`) 모두 PowerShell 구문으로. `.env.example` 복사 가이드 포함.
  - 의존성: T6.6

- [ ] **T7.2** `pyproject.toml` 메타데이터 정비
  - 출처: ROADMAP Phase 7
  - DoD: `version = "0.1.1"`, `description`, `authors`, `requires-python = ">=3.12,<3.13"`(또는 동등). 라이선스는 **Q10** 확인 필요(미지정도 가능).
  - 의존성: T6.6

- [ ] **T7.3** 본인 학습자료로 일주일간 실사용 + 막힘 기록 (PRD §4 정성 합격선)
  - 출처: ROADMAP Phase 7 / PRD §4 정성 기준
  - DoD: 일주일간 일상 자료를 `stdc`로 처리. "큰 막힘 없음" 정성 판단. 발견된 이슈는 T6.8 회고에 추가 또는 백로그로 분리.
  - 의존성: T7.1, T7.2

- [ ] **T7.4** Git 태그 `v0.1.1`
  - 출처: ROADMAP Phase 7
  - DoD: `git tag v0.1.1` + 태그 메시지에 골든셋 통과 결과 요약. 푸시 여부는 사용자 결정(개인 프로젝트).
  - 의존성: T7.3

---

## 백로그 (v0.2 / v0.3+ / 사용자 명시)

> 출처: ROADMAP Phase 8+ / PRD §5. 우선순위는 v0.1.1 출시 후 회고로 재배치.

### v0.2 (PRD §5)

- [ ] `stdc to-skill` 명령 — 로컬 LLM이 MD → SKILL.md 변환 (PRD §3 S4)
- [ ] FastAPI 서버 — `POST /api/summarize` 등
- [ ] 다중 파일 일괄 처리 — `stdc summarize *.pdf *.md`

### v0.3+ (PRD §5)

- [ ] 시맨틱 검색 (임베딩 기반)
- [ ] 자동 wikilink 생성
- [ ] `stdc compare` — 모델 비교 모드
- [ ] 주간 학습 리포트
- [ ] Claude 연동 — `anthropic` SDK `base_url` 토글 패턴 (LM Studio Anthropic-compat 또는 직접 Claude API)
- [ ] LLM-as-judge / ROUGE 등 평가 자동화

### 사용자 명시 백로그 (2026-05-12 결정)

- [ ] 한국어 품질 벤치 — `qwen/qwen3.5-9b` vs `exaone4` vs `qwen3.5:14b` 비교 (PRD §10 fallback 결정용). 본격 벤치는 골든셋 확보된 Phase 6 이후가 효율적.
- [ ] HF Transformers 직접 호출 실험 — PRD §2 1순위(LLM 학습) 부합. `Qwen/Qwen3.5-9B`를 `transformers`로 직접 로드, `torch_dtype="auto"`, KV 캐시·스트리밍 손으로. `experiments/` 하위.
- [ ] Ollama 직접 호출 실험 — `ollama-python` SDK의 ollama-native 파라미터(`num_ctx`, `keep_alive`, `format='json'`) 학습. 같은 모델을 Ollama로도 받아 LM Studio 응답과 비교.
- [ ] LM Studio `lmstudio` SDK 실험 — 모델 load/unload, 채팅 세션 관리 native 기능 체험.
- [ ] LM Studio Anthropic-compat 토글 검증 — v0.3 Claude 연동 사전 작업. base_url만 Anthropic-compat 엔드포인트로 바꿔 동일 코드 경로 동작 확인.

---

## Open Questions (결정 대기)

> CLAUDE.md Principle #5에 따라 임의로 채우지 않는다. 결정되는 즉시 task 본문에 반영하고 본 표에서 제거.

| # | 질문 | 영향 Phase | 영향 task |
|---|------|-----------|----------|
| Q4 | **Obsidian vault 경로**(`STDC_VAULT_PATH`)는 무엇인가? | Phase 4 | T0.5, T4.5 |
| Q5 | **린터/포매터**: ruff + ruff format으로 가도 되는가? (PRD §8에 명시 없음) | Phase 0 | T0.3 |
| Q6 | **토큰 계산 방식**: 정확한 토크나이저(`tiktoken`/`tokenizers`) vs 문자수 어림? | Phase 2 | T2.1 |
| Q7 | **SQLite DB 위치**: `%LOCALAPPDATA%\stdc\history.db` vs 프로젝트 내 `.stdc/history.db`? | Phase 6 | T6.1 |
| Q8 | **골든셋 자료**: 본인 학습자료 5개(PDF 3 + MD 2)는 무엇으로 정할 것인가? 사적 자료 외부 공개 의도 확인. | Phase 6 | T6.5 |
| Q9 | **LM Studio Context Length 32K 안전성** 실측 — 현재 4096 고정. VRAM 16GB 한계 안에 들어오는지. | Phase 2 이후 | (백로그) |
| Q10 | **라이선스** 선택 — 개인 프로젝트라 미지정도 가능, MIT/Apache-2.0 등 명시도 가능. | Phase 7 | T7.2 |
| Q11 | **Reasoning model 토큰 추적**: `qwen/qwen3.5-9b`가 reasoning model이라 `completion_tokens`가 reasoning+answer 합산 (T0.2: 669/701, 95%). SQLite에 `reasoning_tokens` 별도 컬럼(완전 추적) vs 합산만(단순)? Phase 5 JSON 모드에서 reasoning 누설 여부도 T5.1에서 실측. | Phase 5·6 | T5.1, T6.3 |

> 추가 확인 필요 (Open Question으로 승격 가능):
> - LM Studio `response_format={"type":"json_schema",...}` 지원 여부 — T5.1에서 실측
> - ~~openai SDK 응답의 `usage.prompt_tokens` / `usage.completion_tokens`가 LM Studio에서 채워지는지~~ → **해소** (T0.2 실측 ✓ `prompt_tokens=21, completion_tokens=701`)

---

## Changelog

- **0.1.1 (2026-05-12)** — Phase 0 완료(T0.1~T0.6 ✓). T0.2 실측에서 **reasoning model 발견** 반영 — T5.1 본문에 reasoning 누설 실측 추가, T6.3 본문에 reasoning_tokens 별도 컬럼 결정(Q11) 추가. Open Question Q11 신규. "추가 확인 필요"의 usage 항목 해소. PRD v0.1.3 / ROADMAP v0.2.1과 동기화.
- **0.1.0 (2026-05-12)** — 최초 작성. PRD v0.1.2 / ROADMAP v0.2.0 기반. Phase 0~7 총 47 task + 백로그 + Open Questions Q4~Q9. ROADMAP 0.7 DoD의 `[x]` 항목(LLM SDK / Python 버전 / PRD 갱신)은 task 제외.
