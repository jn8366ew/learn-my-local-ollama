# Study Companion

> PDF / Markdown 학습 자료를 로컬 LLM (LM Studio + Qwen3.5) 으로 빠르게 요약·정리하는 개인용 CLI 도구. 본 버전은 개인 프로젝트로만 사용한다.

**버전**: 0.1.3 (Reasoning model 인지)
**작성일**: 2026-05-12
**최근 수정일**: 2026-05-12
**상태**: 🟢 개발 시작 (Phase 0 진입 직전)

---

## 1. 문제 정의

### Why

PDF / Markdown 학습 자료(강의 슬라이드, 기술 문서, Claude Skills용 노트)를 읽고 정리하는 데 자료당 30분~2시간이 소요된다. ChatGPT / Claude를 쓰면:

- 긴 자료는 토큰 비용 부담
- 개인 학습 자료의 외부 전송 부담
- 매번 같은 프롬프트 입력 반복

### Solution

로컬 LLM (LM Studio + Qwen3.5-9B) 으로 PDF / Markdown을 자동 요약·구조화하여 정리한다.

### North Star

**"매주 PDF/MD 5개를 Obsidian 노트로 자동 정리"**
(시간 제약 없음 — 학습 우선)

---

## 2. 우선순위 (모든 의사결정의 기준)

1. 🔬 **로컬 LLM 학습/실험** — 이 프로젝트의 존재 이유. 직접 만들어보며 모델·프롬프트·아키텍처를 체득
2. 🔒 **프라이버시** — 학습 자료 외부 전송 회피 (외부 SaaS와의 진짜 차별점)
3. ⏱️ **시간 절약** — 학습 후 자연히 따라오는 효용
4. 🧠 **이해도 향상 / 📚 지식 아카이브** — 덤으로 확보

**의사결정 룰**: 충돌 시 항상 상위 우선순위가 이긴다.

- "더 정확한 14B vs 30초 빠른 7B" → **14B** (학습 우선)
- "외부 API로 품질 보강 vs 로컬 완결" → **로컬 완결** (1>3)
- "잘 만들어진 SaaS 사용 vs 내가 짜기" → **내가 짜기** (목적 자체가 학습)

---

## 3. 사용자 & 시나리오

### Primary User

- 본인 (단독 사용자)
- 환경: Windows 11 + RTX 5080 (16GB VRAM) + LM Studio + PowerShell
- 목적: Local LLM 사이드 프로젝트로 학습 + 일상 PDF/MD 정리 자동화

### Core Scenarios

**S1. 빠른 요약 (가장 빈번)**

```powershell
stdc summarize lecture.pdf
stdc summarize README.md
# → 콘솔에 마크다운 요약 출력 (--copy 옵션으로 클립보드 복사)
```

**S2. Obsidian 노트화 (학습 정리)**

```powershell
stdc notes lecture.pdf -o ~/vault/inbox/
stdc notes blog-post.md -o ~/vault/inbox/
# → frontmatter 포함 .md 파일 생성. 입력이 MD고 frontmatter가 있으면 merge.
```

**S3. 복습용 플래시카드**

```powershell
stdc flashcards lecture.pdf --count 15
stdc flashcards concepts.md --format anki
# → Q&A 마크다운 또는 Anki CSV
```

**S4. Skills 변환 (v0.2)**

```powershell
stdc to-skill ~/notes/best-practice.md --name pdf-summary
# → SKILL.md 후보 생성 (로컬 LLM이 변환. Claude API 호출 아님)
```

---

## 4. 성공 기준

### 정량 (MVP 합격선)

- v0.1.1 = **1차 기능 3개(summarize / notes / flashcards) 모두 정상 작동**
- PDF / MD 두 입력 형식 모두 처리 가능
- 본인 학습 자료 5개(PDF 3 + MD 2)로 골든 셋 만들고 전부 처리 성공
- 시간 정량 목표 없음 (학습 > 속도)

### 정성

- "어차피 다시 안 볼 PDF/MD"가 줄어든다
- 학습 자료 미루는 부담 감소
- Claude Skills용 MD 정리 시간 단축 (v0.2 이후)
- Local LLM 작동 원리에 대한 본인의 이해도가 올라간다

---

## 5. 범위 (Scope)

### ✅ In Scope — v0.1.1 MVP (오늘부터, 시간 제약 없음)

- **PDF 텍스트 추출** (pypdf, 실패 시 pdfplumber fallback)
- **Markdown 입력** (.md 파일, 기존 frontmatter 보존)
- 단일 파일 → 마크다운 요약/노트/플래시카드
- 청크 분할 (긴 자료 대응) — 단, 컨텍스트 들어가면 청킹 안 함
- **기본 모델 `qwen/qwen3.5-9b` (LM Studio LOADED) + `--model` 옵션으로 다른 모델 선택**
- Obsidian 호환 출력
  - YAML frontmatter (제목/날짜/태그/출처/모델)
  - H2부터 시작하는 본문
  - 자동 태그 추출 (3~5개, vocabulary 파일이 있으면 거기서만 선택)
- CLI 명령 3개: `summarize`, `notes`, `flashcards`
- 작업 이력 SQLite 저장
- Rich 기반 진행률 + 스트리밍 출력
- `--copy` 플래그로 클립보드 복사 (기본 off)

### 🔜 v0.2 (이후, 시점 미정)

- Skill 변환 모드 (`to-skill` 명령) — 로컬 LLM이 MD → SKILL.md 변환
- FastAPI 서버 (`POST /api/summarize` 등)
- 다중 파일 일괄 처리 (`stdc summarize *.pdf *.md`)

### 🔮 v0.3+ (검토)

- 시맨틱 검색 (임베딩 기반)
- 자동 wikilink 생성
- 모델 비교 모드 (`compare` 명령)
- 주간 학습 리포트
- **Claude 연동** — Anthropic SDK `base_url` 토글 패턴 (LM Studio Anthropic-compat 또는 LiteLLM 프록시 경유)

### ❌ Out of Scope (의식적 배제)

- 웹 UI / 대시보드
- 스캔 PDF OCR (텍스트 PDF만)
- 이미지/도표 분석 (멀티모달)
- 영어 외 다국어 (한국어 + 영어 자료 위주)
- 클라우드 배포 / 인증
- LangChain / LlamaIndex (오버엔지니어링)
- 평가 자동화 (LLM-as-judge, ROUGE 등) — v0.3+에 검토

---

## 6. 핵심 기능 (v0.1.1)

### F1. `summarize` — 빠른 요약

**입력**: PDF 또는 MD 파일
**출력**: 콘솔 마크다운 (옵션으로 클립보드 / 파일 저장)
**처리**:

1. 확장자 감지 → PDF면 텍스트 추출 / MD면 그대로 로드 (frontmatter 분리)
2. 토큰 길이 측정 → 컨텍스트 들어가면 청킹 생략, 초과 시 의미 단위 청크
3. 청크별 요약 (기본 temperature 0.3)
4. 청크가 여러 개면 최종 통합 패스

**옵션**:

- `--model NAME` (기본: `qwen/qwen3.5-9b`)
- `--length {short|medium|long}` (기본: short. 300/800/2000자 가이드)
- `--temperature FLOAT` (기본: 0.3)
- `--output PATH` (지정 시 파일 저장)
- `--copy` (클립보드 복사 — 기본 off)

### F2. `notes` — Obsidian 학습 노트

**입력**: PDF 또는 MD 파일
**출력**: `.md` 파일 (지정 폴더에 저장)

**MD 입력 처리 정책**:
- 기존 frontmatter는 **merge**. 사용자 키(`title`, `tags` 등) 보존.
- sc 메타 키 추가/덮어쓰기: `processed_at`, `model`, `source`, `source_type`.
- 본문은 LLM이 재구조화 (## 핵심 개념 / ## 정의 / ## 예시 / ## 복습 포인트).

**형식**:

```markdown
---
title: "강의 제목"
date: 2026-05-12
processed_at: 2026-05-12T14:30:00
source: "lecture-01.pdf"
source_type: pdf
tags: [python, async, learning]
model: qwen/qwen3.5-9b
---

## 핵심 개념
...

## 정의
...

## 예시
...

## 복습 포인트
- ...
```

**옵션**:

- `--output DIR` (필수)
- `--vault PATH` (Obsidian vault 자동 감지)
- `--filename "{date}-{title}"` (네이밍 규칙)
- `--tag-vocab PATH` (태그 후보 파일, 없으면 자유 추출)

### F3. `flashcards` — 복습 카드

**입력**: PDF 또는 MD 파일
**출력**: Q&A 마크다운 (또는 `--format anki` 시 CSV `Front,Back,Tags`)
**처리**: OpenAI-compat `response_format={"type":"json_object"}` 강제 (LM Studio) → 포맷 변환. **주의**: 기본 모델이 reasoning model이라 `message.reasoning_content`가 별도 필드로 분리됨 — Phase 5(T5.1) 진입 시 JSON 출력에 reasoning이 새지 않는지 실측 필요. 실패 시 PRD §7 폴백 트리(재시도 → 정규식 fallback).

**옵션**:

- `--count N` (기본: 10)
- `--format {markdown|anki|json}` (기본: markdown)
- `--difficulty {easy|medium|hard|mixed}` (기본: mixed)

---

## 7. 비기능 요구사항

### Performance

- 처리 가능 자료: PDF는 텍스트 추출 가능한 것, MD는 임의 크기
- VRAM 16GB 내 동작 (`qwen/qwen3.5-9b` Q4_K_M = 6.55GB 확인됨, 컨텍스트 여유 충분)
- 동시 요청 1개 (개인용)
- 시간 정량 SLO 없음

### Privacy

- 모든 처리 로컬 (외부 API 호출 없음, Telemetry 없음)
- 원본 자료 복사·전송 없음
- 로그·이력에 본문 일부만 저장 (해시 + 메타 위주)

### Reliability — 실패 모드별 폴백 트리

LLM 호출 실패 시 단순 재시도 대신 실패 원인별 대응:

| 실패 모드 | 대응 |
|----------|------|
| 컨텍스트 초과 | 청크 분할 모드로 자동 전환 |
| VRAM OOM | quantization 강등 또는 더 작은 모델로 폴백 |
| JSON 파싱 실패 | `response_format={"type":"json_object"}` 재호출(LM Studio가 OpenAI-compat로 지원) → 그래도 실패 시 정규식 fallback |
| 모델 미존재 | 한국어 안내 + LM Studio에서 모델 다운로드 가이드 (또는 `lms get <model>`) |
| LM Studio 서버 미실행 | 한국어 안내 + `lms server start` 또는 LM Studio GUI Developer 탭 Start Server 안내 |
| 모델 unload 상태 | `/v1/models` 응답으로 LOADED 여부 확인 → 미로드 시 한국어 안내 + LM Studio에서 모델 로드 가이드 (LM Studio 고유 실패 모드 — Ollama와 달리 GUI에서 unload 가능) |

### Usability

- 단일 명령으로 실행
- 한국어 오류 메시지
- Rich CLI (진행률, 컬러, 스트리밍 토큰 출력)
- Windows + 한국어 인코딩 안전 (UTF-8 명시, cp949 우회)

---

## 8. 기술 스택

| 영역        | 선택                       | 이유            |
| ----------- | -------------------------- | --------------- |
| LLM 메인    | `qwen/qwen3.5-9b` (LM Studio LOADED, **reasoning model**) | Q4_K_M 6.55GB. 16GB VRAM 충분, 폴리글랏. 응답에 `message.reasoning_content` 별도 필드 + `completion_tokens_details.reasoning_tokens` 노출 (T0.2 실측: 701토큰 중 669가 thinking) |
| LLM 한국어 fallback | `exaone4` 또는 `qwen3.5:14b` | 한국어 품질 벤치는 **백로그로 분리** (사용자 결정 #1, 2026-05-12). MVP는 단일 모델 운영 |
| LLM 런타임  | **LM Studio** (OpenAI-compat at `http://localhost:1234/v1`) | 로컬 모델 서빙. 사전 조건: LM Studio 서버 ON + 모델 LOADED. 모델 ID는 `/v1/models` 응답의 `id` 그대로 사용 |
| LLM 통신    | `openai` SDK + `base_url` 토글 | 표준 인터페이스. base_url 한 줄 변경으로 LM Studio / Ollama / Anthropic-compat 모두 swap. v0.3 Claude 연동도 동일 패턴 |
| PDF 처리    | `pypdf` + `pdfplumber` fallback | 가볍게 시작, 추출 실패 자동 감지 |
| MD 처리     | `python-frontmatter`       | YAML 처리 + 본문 분리 |
| CLI         | `typer` + `rich`           | 모던 Python CLI, 스트리밍 출력 |
| 저장        | `sqlite3` (표준)           | 추가 의존성 0   |
| 클립보드    | `pyperclip` (opt-in)       | 크로스 플랫폼   |
| 패키지 관리 | `uv`                       | 빠름, lock 재현성 |
| 프롬프트 변수 주입 | `str.format`         | 의존성 0        |

### 의식적으로 배제한 것

- LangChain / LlamaIndex (단순 호출엔 과함)
- FastAPI (v0.2부터)
- 벡터 DB (v0.3까지 불필요)
- Docker (개인용)
- Jinja2 (str.format으로 충분)

---

## 9. 마일스톤 (Step 단위, 시간 무관)

| Step | 작업                                      | 산출물 / 완료 기준                |
| ---- | ----------------------------------------- | --------------------------------- |
| 1    | 환경 셋업 (uv + Python 3.12 pin, LM Studio 서버 ON + `qwen/qwen3.5-9b` LOADED 확인) | `/v1/chat/completions`로 한국어 응답 정상 확인 |
| 2    | 30~50줄 PoC: PDF/MD → 콘솔 요약           | 단일 파일 → 콘솔 마크다운 출력 동작 |
| 3    | 청크 분할 + 컨텍스트 자동 판단 로직       | 100페이지 PDF 처리 가능           |
| 4    | 패키지 구조화 + `stdc summarize` 정식 CLI | `stdc summarize file.pdf` 동작     |
| 5    | `stdc notes` + frontmatter merge          | Obsidian 호환 .md 생성, MD 입력도 동작 |
| 6    | `stdc flashcards` + JSON 모드             | Q&A 안정 추출, Anki CSV 출력      |
| 7    | SQLite 이력 + 폴백 트리 + 골든 셋 검증    | 자료 5개로 회귀 없이 처리, 회고 작성 |

---

## 10. 리스크 & 가정

### Assumptions

- ✅ 학습 자료는 텍스트 추출 가능한 PDF / 일반 MD
- ✅ 평균 20~100페이지 (PDF), 임의 크기 (MD)
- ✅ LM Studio 안정 동작 (Windows 11) — 서버 ON + `qwen/qwen3.5-9b` LOADED 상태 유지
- ⚠️ Qwen 3.5-9B의 한국어 요약 품질 — 정량 벤치는 **백로그로 분리** (사용자 결정 #1, 2026-05-12). MVP는 정성 판단으로 운영
- ⚠️ **Reasoning model 특성** (T0.2 2026-05-12 발견): 응답의 95%(701토큰 중 669)가 thinking 토큰. `message.reasoning_content` 필드 분리. Phase 5(JSON 모드 — reasoning 누설 여부) / Phase 6(`reasoning_tokens` 별도 추적 여부)에 영향. Phase 1·2 summarize는 `message.content`만 사용하므로 영향 없음

### Risks

| 리스크                             | 확률 | 영향 | 완화                                       |
| ---------------------------------- | ---- | ---- | ------------------------------------------ |
| Qwen 3.5-9B 한국어 품질 미흡       | 중   | 큼   | EXAONE 4.0 또는 qwen3.5:14b로 fallback     |
| 긴 자료 컨텍스트 손실              | 중   | 중   | 청크 처리 + 최종 통합 단계                 |
| JSON 파싱 실패                     | 낮   | 작   | schema 강제 + 정규식 fallback              |
| 흥미 유지 실패                     | 중   | 큼   | Step 2에 본인 워크플로우 통합 (실제 학습자료 즉시 투입) |
| Windows에서 pypdf / 인코딩 이슈    | 낮   | 작   | pdfplumber fallback + UTF-8 명시           |
| MD 입력 다양성 (코드/표/임베드)    | 중   | 중   | 프롬프트에 "코드 블록 보존" 가이드 명시   |

---

## 11. 폴더 구조 (확정)

```
LEARN-MY-LOCAL-OLLAMA/
├── PRD.md
├── CLAUDE.md
├── README.md
├── pyproject.toml
├── uv.lock
├── .python-version
├── .env.example
├── stdc/                           # 패키지
│   ├── __init__.py
│   ├── __main__.py                 # python -m stdc 진입점
│   ├── cli.py                      # typer 앱
│   ├── config.py                   # 설정 관리
│   ├── core/
│   │   ├── __init__.py
│   │   ├── llm.py                  # LM Studio (OpenAI-compat) 클라이언트 — openai SDK + base_url
│   │   ├── loaders/
│   │   │   ├── __init__.py
│   │   │   ├── pdf.py              # pypdf + pdfplumber fallback
│   │   │   └── markdown.py         # frontmatter 분리/병합
│   │   ├── chunking.py             # 토큰 기준 분할
│   │   └── formatter.py            # frontmatter 직렬화 + 출력 포맷
│   ├── commands/
│   │   ├── __init__.py
│   │   ├── summarize.py
│   │   ├── notes.py
│   │   └── flashcards.py
│   ├── prompts/                    # 프롬프트 템플릿 (.md, str.format 변수)
│   │   ├── summarize.md
│   │   ├── notes.md
│   │   └── flashcards.md
│   └── storage/
│       ├── __init__.py
│       └── history.py              # SQLite
├── tests/
│   └── samples/                    # 골든 셋 (PDF 3 + MD 2)
└── docs/
    └── decisions/                  # ADR (의사결정 기록)
        ├── 001-model-choice.md
        ├── 002-chunk-strategy.md
        └── 003-cli-name-stdc.md
```

### SQLite 스키마 (`storage/history.py`)

```sql
CREATE TABLE jobs (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  source_hash TEXT NOT NULL,        -- 파일 SHA256
  source_path TEXT NOT NULL,
  source_type TEXT NOT NULL,        -- 'pdf' | 'md'
  command    TEXT NOT NULL,         -- 'summarize' | 'notes' | 'flashcards'
  model      TEXT NOT NULL,
  params_json TEXT,
  started_at  TEXT NOT NULL,        -- ISO 8601
  finished_at TEXT,
  status     TEXT NOT NULL,         -- 'pending' | 'success' | 'failed'
  error_text TEXT,
  output_path TEXT,
  tokens_in  INTEGER,
  tokens_out INTEGER
);
CREATE INDEX idx_jobs_source  ON jobs(source_hash);
CREATE INDEX idx_jobs_started ON jobs(started_at DESC);
```

### `.env.example`

```
# LM Studio (OpenAI-compatible endpoint at /v1)
LMSTUDIO_BASE_URL=http://localhost:1234/v1
LMSTUDIO_API_KEY=lm-studio  # LM Studio는 키 검증을 안 하지만 openai SDK가 빈 값 거부 가능 → 더미값

# 기본 모델 — LM Studio /v1/models 응답의 id 그대로
STDC_DEFAULT_MODEL=qwen/qwen3.5-9b

# 컨텍스트 임계값 — LM Studio GUI의 Context Length와 동일 값을 적을 것
# (PRD §6 "컨텍스트 들어가면 청킹 생략" 분기 임계값)
STDC_MAX_CONTEXT=4096

# Obsidian Vault 경로 (선택)
STDC_VAULT_PATH=

# 클립보드 자동복사 (기본 false, --copy 플래그가 우선)
STDC_AUTO_COPY=false
```

---

## 12. 변경 이력

### v0.1.3 (2026-05-12)

- **Reasoning model 인지** (T0.2 Phase 0 sanity check에서 발견): `qwen/qwen3.5-9b`가 chat/completions 응답에 `message.reasoning_content` 별도 필드 + `completion_tokens_details.reasoning_tokens`를 노출. 실측 669/701토큰(95%)이 thinking. §6 F3·§8 메인 행·§10 Assumptions에 반영
- `usage.prompt_tokens` / `usage.completion_tokens`가 LM Studio에서 정상 채워짐 확인 (T0.2). ROADMAP·task.md에 반영, T6.3 의존성 일부 해제

### v0.1.2 (2026-05-12)

- **런타임 확정**: Ollama 가정 → **LM Studio**. 사용자 환경에서 `qwen/qwen3.5-9b` Q4_K_M (6.55GB)이 이미 LOADED, 서버 `http://localhost:1234/v1` 200 OK 확인됨
- §7 폴백 트리: "Ollama 미실행" 행 제거, "**LM Studio 서버 미실행**" + "**모델 unload 상태**" 두 분기 추가. JSON 모드는 `response_format={"type":"json_object"}` OpenAI-compat로 명시
- §8 기술 스택: `openai` SDK 유지(`base_url` 토글 패턴). "LLM 런타임" 행 신설(LM Studio 명시). 모델 ID는 슬러그 형식 `qwen/qwen3.5-9b`
- §11 `.env.example`: `OLLAMA_BASE_URL` 제거 → `LMSTUDIO_BASE_URL` + `LMSTUDIO_API_KEY`(더미). `STDC_MAX_CONTEXT=4096` 신설 (LM Studio GUI Context Length와 동기화 명시)
- §10 Assumptions: "Ollama 안정 동작" → "LM Studio 안정 동작 (서버 ON + 모델 LOADED)". 한국어 품질 검증은 백로그 분리로 변경
- Python 3.12 + `openai` SDK 결정 반영(Open Questions Q1/Q2 해소). Q3(모델명) 해소

### v0.1.1 (2026-05-12)

- 우선순위 재정렬: 로컬 LLM 학습이 1순위로 (시간 절약은 3순위)
- **MD 파일 입력 v0.1로 승격** (Claude Skills 등 MD 워크플로우 대응)
- CLI/패키지명 `sc` → `stdc` (Windows PowerShell `sc` alias 충돌 회피)
- 기본 모델 `qwen2.5:7b` → `qwen3.5:9b` + 한국어 fallback `exaone4`
- 클립보드 자동복사 → `--copy` opt-in
- 재시도 로직 → 실패 모드별 폴백 트리
- 청크 분할 → "컨텍스트 들어가면 청킹 생략" 추가
- 폴더 구조: `core/loaders/{pdf,markdown}.py` 분리, `__init__.py` 표기 수정
- SQLite 스키마 명시
- `.env.example` 키 명시
- 시간 정량 SLO 제거 (학습 우선)
- v0.3+에 Claude 연동 (Anthropic SDK base_url 토글 패턴) 추가
