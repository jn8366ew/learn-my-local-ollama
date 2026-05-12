# CLAUDE.md

이 파일은 본 레포에서 Claude Code(claude.ai/code)가 작업할 때 따를 가이드라인이다. **PRD.md가 단일 진실원천**이며, 본 문서가 PRD와 충돌하면 PRD를 먼저 갱신한 뒤 본 문서를 맞춘다.

---

## Project

**Study Companion** — PDF/Markdown 학습 자료를 로컬 LLM (LM Studio + Qwen3.5-9B) 으로 요약·구조화하는 단독 사용자용 CLI 도구. 명령어는 `stdc`.

- 환경: Windows 11 + RTX 5080 (16GB VRAM) + PowerShell
- 언어: 한국어 주, 영어 자료 일부
- 사용자: 본인 1인

## Current State

- PRD v0.1.2 (2026-05-12) 확정, 코드 0줄 (greenfield)
- **LLM 런타임**: LM Studio (OpenAI-compat at `http://localhost:1234/v1`)
- **기본 모델**: `qwen/qwen3.5-9b` (Q4_K_M, 6.55GB, LM Studio LOADED 확인됨) — 한국어 품질 벤치는 백로그
- **LLM SDK**: `openai` SDK + `base_url` 토글 (LM Studio → 향후 Anthropic-compat / Ollama 모두 동일 패턴)
- **Python**: 3.12 (uv 관리)
- v0.1.1 MVP 범위: `summarize`, `notes`, `flashcards` 3개 명령

---

## Working Principles ★

이 다섯 룰은 본 프로젝트의 1순위(로컬 LLM 학습/실험)와 직결된다. 그럴듯한 답으로 학습 기회를 짧게 만들지 않는다.

### 1. 직접 확인 후 답한다
- 파일 존재, 함수 시그니처, 명령 동작 같은 사실은 Read/Grep/실행으로 검증한 뒤 답한다.
- "아마 있을 것"으로 코드를 짜지 않는다.

### 2. 추측에는 근거를 붙인다
- 모든 코드를 읽지 못해 추측이 필요하면 `"X일 것 같다. 이유: PRD §N / 파일 Y의 패턴 / 일반적인 관례"` 형식으로 근거를 명시한다.
- 단정형 표현은 검증된 사실에만 쓴다.

### 3. 원인을 규명한다 (증상 회피 금지)
- 에러/실패가 나오면 표면 패치(예: `try/except: pass`, 단순 재시도) 전에 왜 그렇게 됐는지 추적한다.
- 우회가 불가피하면 우회임을 명시하고 근본 원인을 함께 보고한다.

### 4. 결과는 가공 없이 보고한다
- "완료" 보고 전에 실제로 실행/테스트해서 동작을 확인한다.
- 동작하지 않은 부분, 확신이 부족한 부분, 건너뛴 검증을 그대로 적는다. 윤색·축약 금지.

### 5. 모르면 모른다고 말한다
- 사용자 의도, 외부 환경, 도구 동작이 확인되지 않으면 추측으로 메우지 말고 질문하거나 "확인 필요"로 표시한다.
- 모르는 게 차단점이면 진행을 멈추고 알린다.

---

## Priority Order (의사결정 충돌 시)

PRD §2 기준. 충돌 시 항상 상위가 이긴다.

1. 🔬 **로컬 LLM 학습/실험** — 프로젝트 존재 이유
2. 🔒 **프라이버시** — 외부 SaaS와의 진짜 차별점
3. ⏱️ **시간 절약** — 학습 후 따라오는 효용
4. 🧠 **이해도 / 📚 아카이브** — 덤

예: "더 정확한 14B vs 30초 빠른 7B" → 14B (학습 우선). "외부 API로 품질 보강 vs 로컬 완결" → 로컬 완결.

---

## Architecture (planned)

```
stdc/
  cli.py             # typer 진입점
  core/llm.py        # LM Studio (OpenAI-compat) via openai SDK + base_url 토글
  core/loaders/      # pdf.py (pypdf + pdfplumber fallback), markdown.py (frontmatter)
  core/chunking.py   # 컨텍스트 들어가면 청킹 생략
  commands/          # summarize / notes / flashcards
  prompts/           # .md + str.format 변수
  storage/history.py # SQLite
```

전체 트리, SQLite 스키마, `.env` 키는 **PRD §11** 참조. 본 문서에 복사하지 않는다.

---

## Tech Stack

**도입**: `uv` (패키지, Python 3.12 pin), `typer`+`rich` (CLI), `openai` SDK (LM Studio OpenAI-compat at `:1234/v1`, base_url 토글로 향후 Anthropic-compat / Ollama 교체 가능), `pypdf`+`pdfplumber` (PDF), `python-frontmatter` (MD), `sqlite3` (stdlib), `pyperclip` (opt-in).

**의식적 배제**: LangChain/LlamaIndex (단순 호출엔 과함), FastAPI (v0.2+), 벡터 DB (v0.3+), Docker (개인용), Jinja2 (str.format으로 충분).

상세 근거는 PRD §8.

---

## Conventions

- **사전 조건**: LM Studio Server ON (`http://localhost:1234/v1`) + `qwen/qwen3.5-9b` LOADED. 미충족 시 PRD §7 폴백 트리(한국어 안내 + `lms server start` / GUI Load 가이드).
- **컨텍스트 동기화**: LM Studio GUI의 Context Length 값과 `.env`의 `STDC_MAX_CONTEXT`를 항상 동일하게. 현재 4096.
- **인코딩**: UTF-8 명시, Windows cp949 우회 (`encoding="utf-8"`, 필요 시 `PYTHONIOENCODING`)
- **오류 메시지**: 한국어
- **프롬프트**: `stdc/prompts/*.md` + `str.format` 변수 — Jinja2 금지
- **셸**: PowerShell 기본. 명령 예시는 PowerShell 구문으로 쓴다.

---

## Git Workflow

- **단위**: 한 커밋은 한 가지 논리 변경만. 무관한 변경 섞지 말 것.
- **메시지 형식**: **기본 한 줄**. `<type>: <subject>` (한국어 OK). type: `docs`, `feat`, `fix`, `chore`, `refactor`, `test`.
- **본문**: 기본 생략. 추가 맥락이 꼭 필요할 때만 1~2줄 (diff가 What은 보여주므로 Why만).
- **task ID 링크**: 해당 task가 있으면 메시지 끝에 `(T0.1)` 형식.
- **승인**: 커밋 전 반드시 사용자 확인. 푸시는 명시 요청 시에만.
- **stage**: `git add -A` 대신 파일명 명시 (`.env` 등 민감 파일 보호).

### Task 진행 기록 동기화

- task를 완료시키는 커밋이면 **같은 커밋에** `task.md`의 해당 체크박스 `[ ]` → `[x]`를 포함.
- SHA 추적은 commit 메시지의 `(T0.X)` 태그 + `git log --all --grep='(T0\.X)'`로 한다. task 본문에 SHA를 직접 적지 않음 (chicken-and-egg 회피 — 같은 커밋에 자기 SHA를 넣을 수 없음).
- 부분 진행이면 체크박스는 그대로 두고 task 본문에 `- 진행: <한 줄 메모>` 추가 (SHA 없이).
- Phase 전체 끝나면 `ROADMAP.md`의 해당 Phase DoD에 `[x]` 표시.
- 버전 릴리스 시 `PRD.md` §1 "상태" 줄 갱신.

---

## Commands

코드가 들어오면 갱신한다. 현재는 TBD.

예정 (PRD §3):
- `stdc summarize <file>` — PDF/MD → 콘솔 마크다운 요약
- `stdc notes <file> -o <dir>` — Obsidian 호환 .md 생성
- `stdc flashcards <file> --count N` — Q&A 마크다운 또는 Anki CSV

---

## Open items (결정 필요)

해소된 항목은 위 Current State / Tech Stack에 반영. 남은 결정:

- Obsidian vault 경로 (`STDC_VAULT_PATH`) — 사용자 환경값 (ROADMAP Q4)
- 린터/포매터 — ruff 권장이지만 미확정 (ROADMAP Q5)
- 토크나이저 방식 / SQLite DB 위치 / 골든셋 파일 — ROADMAP Q6~Q8
- Context Length 32K 실측 — 현재 4096 고정, 필요 시 GUI에서 상향 후 `.env` 동기화 (ROADMAP Q9)

---

## References

- **PRD.md** — 단일 진실원천. 범위/우선순위/기술 스택/폴더 구조/리스크 모두 여기.
- 본 문서는 매 세션 로드되므로 짧게 유지한다. 상세는 PRD를 가리킨다.
