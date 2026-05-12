# ROADMAP — Study Companion (`stdc`)

> PRD.md v0.1.3 (2026-05-12) 기반 개발 로드맵. **PRD가 단일 진실원천**이므로 본 문서는 PRD §번호로 가리키며, 내용을 복사하지 않는다. CLAUDE.md Working Principles 5개를 모든 단계에서 준수한다.
>
> **로드맵 버전**: 0.2.1 / **작성일**: 2026-05-12 / **상태**: 🟢 Phase 0 완료, Phase 1 진입 가능

---

## 0. 사용 안내

- 각 Phase는 **시간 추정 없음** — PRD §7 ("시간 정량 SLO 없음, 학습 우선") 원칙. Step 단위 완료 기준만 둔다.
- 셸 명령은 **PowerShell 구문**. (`$env:VAR`, 경로 백슬래시, `;` 체이닝)
- 추측이 들어간 항목은 `근거:` 라벨로 명시. CLAUDE.md Principle #2.
- 확인되지 않은 항목은 **"확인 필요"**로 표시하고 추정으로 메우지 않음. CLAUDE.md Principle #5.

---

## Phase 0 — 개발 환경 설정 (가장 자세히)

> 목표: `stdc` 패키지 골격을 만들기 전, **로컬 LLM이 한국어로 살아 움직이는 것**을 손으로 확인한다. PRD §9 Step 1에 해당.

### 0.1. LLM 런타임/SDK — **확정 (2026-05-12)**

> **결정**: **LM Studio** (런타임) + **`openai` SDK** (`base_url` 토글, OpenAI-compat 엔드포인트 `http://localhost:1234/v1`).
>
> **이유**: 사용자 환경에서 `qwen/qwen3.5-9b` Q4_K_M (6.55GB) 이 이미 LOADED, `curl /v1/models` 200 OK 확인됨 (2026-05-12). 추가 다운로드 0. PRD v0.1.2 §8 갱신과 일치.

#### 비교 메모 (학습 참고용)

이 결정에 도달한 비교 분석. 향후 v0.3 Claude 연동 또는 런타임 교체 시 참조.

| 옵션 | LLM 학습 가치 | VRAM 효율 | 스트리밍/JSON | v0.3 Claude 확장 | 종합 |
|------|--------------|-----------|---------------|------------------|------|
| (A) Ollama + `openai` SDK | 중 | 좋음 | 둘 다 가능 | 우수 (`base_url` 토글) | ★★★ |
| (B) Ollama + 공식 `ollama-python` | 중상 (Ollama-native — `num_ctx`, `format='json'`) | 좋음 | 둘 다 직접 | 보통 (SDK 교체 필요) | ★★★ |
| **(C) LM Studio + `openai` SDK** ← **채택** | 중 (LM Studio GUI에서 컨텍스트/온도/시스템 프롬프트/로드·언로드 직접 만짐) | 좋음 (양자화/오프로딩 관리) | 지원 (`response_format`, `stream=True`) | 우수 (LM Studio Anthropic-compat 토글 + `base_url`) | ★★★ |
| (D) HF Transformers 직접 | 상 (모델 로딩·토크나이저·KV 캐시·dtype 직접) | 보통 (16GB 빠듯, bf16 ≈ 18GB → 4bit 양자화 별도) | 별도 라이브러리 | 낮음 | ★★ |

채택 근거:
1. **이미 환경 준비됨**: LM Studio + Q4_K_M 모델이 사용자 PC에 LOADED 상태. (A)/(B)는 Ollama 데몬 + `ollama pull qwen3.5:9b` (6.6GB) 필요.
2. **PRD §8과의 정합성**: `openai` SDK는 `base_url`만 바꾸면 LM Studio / Ollama / Anthropic-compat 어느 쪽도 가리킬 수 있어, v0.3 Claude 연동도 동일 패턴(코드 1줄 수정).
3. **PRD §2 1순위(LLM 학습)와의 정합성**: LM Studio GUI는 컨텍스트 길이/온도/시스템 프롬프트/Top-P/모델 로드·언로드를 슬라이더로 만지게 해, 추론 파라미터의 효과를 즉시 관찰 가능 (학습 가치 충분).
4. **포기한 것**: ollama-native 파라미터(`num_ctx`, `format='json'` 같은 ollama 고유 필드) 직접 제어 → OpenAI-compat 표준(`max_tokens`, `response_format={"type":"json_object"}`)으로 갈음. ollama-native 동작 학습은 백로그(Phase 8+) 항목으로 분리.

> 옵션 (D) Transformers 직접 호출은 백로그(Phase 8+)에 별도 학습 활동으로 분리. MVP 산출물엔 영향 없음.

### 0.2. Python 버전 — **확정: 3.12** (2026-05-12)

근거: 의존성(`typer`, `rich`, `pypdf`, `pdfplumber`, `python-frontmatter`, `pyperclip`, `openai`)이 전부 3.12 지원이 안정. 3.13은 일부 패키지 wheel이 갓 호환되는 단계라 학습용 프로젝트에서 모험 회피.

`.python-version` 파일은 0.3 uv 셋업 시 `uv python pin 3.12`로 생성.

### 0.3. uv 셋업

설치 확인 (PowerShell):

```powershell
uv --version
# 미설치 시:  winget install --id=astral-sh.uv -e
```

프로젝트 초기화:

```powershell
cd C:\Users\FAMILY\projs\learn-my-local-ollama
uv init --package --name stdc
uv python pin 3.12
# → pyproject.toml + stdc/__init__.py + .python-version 생성
```

#### 0.3.1. `pyproject.toml` 초기 의존성 (PRD §8 기반)

PRD §8 표에서 그대로 도출. **0.1.1 시점 최신 안정 버전을 `uv add` 시점에 자동 해결**시키고, 본 로드맵에는 라이브러리 이름만 적는다. 근거: 버전을 미리 못 박으면 작성 시점과 실제 셋업 시점 사이의 출시 버전을 놓침. uv lock으로 재현성은 확보됨.

런타임 의존성 (MVP):

```powershell
uv add typer rich pypdf pdfplumber python-frontmatter pyperclip python-dotenv openai
# LLM SDK는 openai 확정 (0.1) — base_url을 LM Studio로 토글하여 사용
```

개발 의존성:

```powershell
uv add --dev pytest pytest-cov ruff
# black은 ruff format으로 갈음 — 의존성 1개 감소. 근거: ruff 공식 docs (PRD에 박힌 도구는 아니므로 사용자 확인 가능)
```

> **확인 필요**: linter/formatter는 PRD에 명시 없음. ruff(린트) + ruff format(포매팅) 단일 도구를 제안. 반대 의견 있으면 알려달라.

비포함 (PRD §8 의식적 배제와 §5 Out of Scope): LangChain, LlamaIndex, FastAPI, 벡터 DB, Jinja2, Docker.

#### 0.3.2. 검증 명령

```powershell
uv sync
uv run python -c "import sys; print(sys.version)"  # 3.12.x 기대
uv run python -c "import typer, rich, pypdf, pdfplumber, frontmatter, pyperclip, openai; print('imports ok')"

# LM Studio 엔드포인트로 openai SDK가 실제 통신되는지 스모크 테스트
uv run python -c "from openai import OpenAI; c=OpenAI(base_url='http://localhost:1234/v1', api_key='lm-studio'); print([m.id for m in c.models.list().data])"
# 기대 출력: ['qwen/qwen3.5-9b', 'text-embedding-nomic-embed-text-v1.5']
```

### 0.4. LM Studio 서버 + 모델 LOADED 확인 + 한국어 sanity check

> 사용자 환경에서 이미 LM Studio가 설치되어 있고, `qwen/qwen3.5-9b` Q4_K_M (6.55GB) 이 LOADED 상태임이 2026-05-12에 확인됐다. 본 절차는 그 상태를 (재)확인하고 한국어 동작을 검증하는 단계다. **모델 다운로드는 불필요**.

#### 0.4.1. LM Studio 서버 가동 확인

```powershell
lms server status
# 응답에 "Running on port 1234" 또는 유사 표시 기대.
# 미구동 시:
lms server start
# 또는 GUI: LM Studio → Developer 탭 → Start Server (기본 포트 1234)
```

#### 0.4.2. 모델 LOADED 확인

```powershell
lms ls
# 기대 출력 (요약):
# LLM                              PARAMS    ARCH      SIZE       DEVICE
# qwen/qwen3.5-9b (1 variant)      9B        qwen35    6.55 GB    Local     ✓ LOADED
# EMBEDDING                                        SIZE
# text-embedding-nomic-embed-text-v1.5             84.11 MB
```

미로드 상태면 LM Studio GUI → My Models → 우클릭 → Load.

#### 0.4.3. API 엔드포인트 검증

```powershell
curl http://localhost:1234/v1/models
# 기대 응답 (JSON):
# { "data": [
#     { "id": "qwen/qwen3.5-9b", "object": "model", "owned_by": "organization_owner" },
#     { "id": "text-embedding-nomic-embed-text-v1.5", "object": "model", ... }
# ], ... }
# → "id" 값이 .env의 STDC_DEFAULT_MODEL 과 정확히 일치해야 한다.
```

#### 0.4.4. 한국어 sanity check (PRD §9 Step 1 완료 기준)

PowerShell `curl`(Invoke-WebRequest 별칭) 사용 — 이스케이프 단순화를 위해 본문은 here-string으로:

```powershell
$body = @{
  model = "qwen/qwen3.5-9b"
  messages = @(@{ role = "user"; content = "한국어로 자기소개를 두 문장으로 해주세요." })
  stream = $false
} | ConvertTo-Json -Depth 4

curl http://localhost:1234/v1/chat/completions `
  -Method POST `
  -ContentType "application/json" `
  -Body $body
```

검증 포인트 (CLAUDE.md Principle #4 — 가공 없이 보고):
- [ ] HTTP 200 + `choices[0].message.content`에 한국어 응답
- [ ] 두 문장 안정적으로 나오는가 (잘리지 않음)
- [ ] VRAM 사용량 16GB 이내 (작업 관리자 GPU 탭 / `nvidia-smi`)
- [ ] 첫 토큰 지연이 학습/실험에 거슬리는 수준은 아닌가 (정량 SLO 없음 — 정성 판단)

만족스럽지 않으면: PRD §10 Risks의 fallback (EXAONE 4.0 / `qwen3.5:14b`)을 LM Studio에서 추가 다운로드 후 시도. 본격 한국어 품질 벤치는 **백로그(Phase 8+)** — 사용자 결정 #1.

#### 0.4.5. Context Length 메모 (LM Studio GUI ↔ `.env` 동기화)

- LM Studio 현재 설정: **4096** (2026-05-12 사용자 확인)
- `.env`의 `STDC_MAX_CONTEXT` 값과 **항상 동일하게 유지**할 것. PRD §6 "컨텍스트 들어가면 청킹 생략" 분기 임계값이다.
- 4K는 작은 편 → 거의 모든 PDF가 청크 분할 경로로 진입(Phase 2 청킹 로직이 메인 경로). 추후 GUI에서 32K로 올리면 `.env`도 즉시 갱신.
- 추측 (근거 명시 — CLAUDE.md Principle #2): 32K 까지는 Q4_K_M 9B + 16GB VRAM에서 안전할 가능성이 높음 (Q4 기준 KV 캐시는 토큰당 대략 수십 KB → 32K × 헤드 수 × 레이어 수 = 1~2GB 추가 추정). **실측 필요** — 백로그 항목으로 분리.

#### 0.4.6. T0.2에서 발견된 모델 특성 — **Reasoning model**

`qwen/qwen3.5-9b`는 reasoning model (T0.2 2026-05-12 실측). `chat/completions` 응답 구조에 다음이 추가됨:

- `choices[0].message.reasoning_content` — thinking 본문 (별도 필드)
- `choices[0].message.content` — 최종 사용자 응답 (prefix `\n\n` 붙음)
- `usage.completion_tokens_details.reasoning_tokens` — T0.2 실측 669/701 (95%)
- `usage.prompt_tokens` / `usage.completion_tokens` 둘 다 정상 채워짐 ← T6.3 의존성 일부 해제

Phase별 영향:

| Phase | 영향 | 대응 |
|---|---|---|
| Phase 1·2 (summarize) | `message.content`만 쓰면 안전 — 자동 분리됨 | 그대로 진행 |
| Phase 5 (flashcards JSON) | `response_format=json_object` 시 reasoning이 JSON 안에 새는지 vs `reasoning_content`로 분리되는지 미확인 | **T5.1에서 정밀 실측** — 새면 추가 처리, 안 새면 그대로 |
| Phase 6 (토큰 측정) | `completion_tokens`에 reasoning이 포함됨 (포함된 총합) | **Q11**: SQLite에 `reasoning_tokens` 별도 컬럼 vs 합산 |

PRD §6 F3, §8 메인 행, §10 Assumptions에 반영 (PRD v0.1.3).

### 0.5. `.env.example` 생성

PRD v0.1.2 §11에 맞춰 6개 키:

```dotenv
LMSTUDIO_BASE_URL=http://localhost:1234/v1
LMSTUDIO_API_KEY=lm-studio
STDC_DEFAULT_MODEL=qwen/qwen3.5-9b
STDC_MAX_CONTEXT=4096
STDC_VAULT_PATH=
STDC_AUTO_COPY=false
```

- `LMSTUDIO_BASE_URL`: `openai` SDK `OpenAI(base_url=...)` 인자. v0.3 Claude 연동 시 이 줄만 교체.
- `LMSTUDIO_API_KEY`: 더미값. LM Studio는 키 검증을 하지 않으나 `openai` SDK가 빈 값 거부 가능성이 있어 채워둠.
- `STDC_DEFAULT_MODEL`: LM Studio `/v1/models` 응답의 `id`와 정확히 일치해야 함 (0.4.3 참조).
- `STDC_MAX_CONTEXT`: LM Studio GUI Context Length 슬라이더 값과 **항상 동기화** (0.4.5).
- `STDC_VAULT_PATH`: 사용자 환경값 (**Open Q4 — 확인 필요**). `.env`(gitignore)에만 채움.
- `.env.example`은 커밋, `.env`는 gitignore.

### 0.6. `.gitignore` 초기 항목

```
.env
.venv/
__pycache__/
*.pyc
.pytest_cache/
.ruff_cache/
.coverage
dist/
build/
*.egg-info/
tests/samples/*.pdf
tests/samples/*.md
# 골든셋 원본은 사적 자료 가능성 — PRD §7 프라이버시 우선. 필요시 .gitkeep만 트래킹.
```

> 근거: PRD §2 우선순위 2 (프라이버시), §7 ("로그·이력에 본문 일부만 저장"). 골든셋 PDF/MD는 본인 학습자료라 외부 공개 의도 미확인 → 기본 무시.

### 0.7. Phase 0 완료 기준 (DoD)

- [x] LLM 런타임/SDK 확정 — LM Studio + `openai` SDK (0.1)
- [x] Python 버전 확정 — 3.12 (0.2)
- [x] PRD §7/§8/§10/§11 갱신 (PRD v0.1.2) — 본 결정 반영
- [ ] `.python-version` (3.12) + `pyproject.toml` + `uv.lock` 생성 — 0.3
- [ ] import 스모크 + LM Studio `/v1/models` 통신 검증 — 0.3.2
- [ ] LM Studio 서버 ON + `qwen/qwen3.5-9b` LOADED 재확인 — 0.4.1, 0.4.2
- [ ] 한국어 `chat/completions` sanity check 통과 + VRAM 16GB 내 동작 — 0.4.4
- [ ] `.env.example` + `.gitignore` 커밋 — 0.5, 0.6

---

## Phase 1 — PoC: PDF/MD → 콘솔 요약 (PRD §9 Step 2)

**목표**: 패키지 구조 없이 30~50줄 단일 스크립트로 끝-에서-끝 워크플로우를 가장 짧게 통과시킨다.

- **산출물**: `scripts/poc_summarize.py` (또는 동등) — `python scripts/poc_summarize.py <file>`로 PDF/MD를 받아 콘솔에 마크다운 요약 출력.
- **완료 기준** (PRD §9 Step 2 인용): "단일 파일 → 콘솔 마크다운 출력 동작"
- **주요 작업**:
  - PDF: `pypdf.PdfReader` 기본 추출 (fallback은 Phase 3에서)
  - MD: `python-frontmatter`로 frontmatter 분리, 본문만 LLM에 투입
  - LLM 호출: 0.1에서 선택한 SDK 사용, 스트리밍 ON
  - 프롬프트는 인라인 (Phase 4에서 `stdc/prompts/summarize.md`로 분리)
- **핵심 결정 포인트**: 청크 분할/통합 패스 **하지 않는다**. 짧은 자료로만 검증해 진입 장벽을 낮춤. PRD §5 "컨텍스트 들어가면 청킹 안 함"의 가장 단순한 케이스.
- **PRD 리스크 연결**:
  - §10 "흥미 유지 실패" — PoC 단계에서 본인 학습자료를 즉시 투입해 체감 효용 확인.
  - §10 "Windows pypdf 인코딩" — UTF-8 명시 (`encoding="utf-8"`), 콘솔 출력 시 `PYTHONIOENCODING=utf-8` 필요 여부 확인.

---

## Phase 2 — 청크 분할 + 컨텍스트 자동 판단 (PRD §9 Step 3)

**목표**: 컨텍스트 초과 자료(예: 100페이지 PDF)도 처리 가능하게 한다. 단, **컨텍스트에 들어가면 청킹 생략** (PRD §5).

- **산출물**: 청크 분할 모듈 + 청크별 요약 + 최종 통합 패스 로직.
- **완료 기준** (PRD §9 Step 3): "100페이지 PDF 처리 가능"
- **주요 파일/모듈** (PRD §11 폴더 구조):
  - `stdc/core/chunking.py` — 토큰 기준 분할. **확인 필요**: 토큰 추정 방식 — 정확한 토크나이저(`tiktoken`/`tokenizers`) 도입 vs 문자수 어림(예: 1토큰 ≈ 한글 1.5자) 중 어느 쪽? 학습 가치는 전자, 의존성 최소화는 후자. → Phase 2 진입 시 사용자 확인.
- **핵심 결정 포인트**:
  - 청크 경계 기준: PDF는 페이지 경계, MD는 H2/H3 헤딩 경계 우선 → 의미 단위 보존. 둘 다 컨텍스트 한도 초과면 단락 → 문장 순으로 분할.
  - "컨텍스트 들어가는가" 판단: LM Studio Context Length는 OpenAI-compat `/v1/models` 응답에 노출되지 않음 → `.env`의 `STDC_MAX_CONTEXT`로 고정 (0.5). LM Studio GUI 슬라이더와의 동기화는 사용자 운영 책임 (0.4.5).
- **PRD 리스크 연결**: §10 "긴 자료 컨텍스트 손실 (중/중)" → 통합 패스에서 청크 요약을 모은 뒤 한 번 더 압축.

---

## Phase 3 — 패키지 구조화 + `stdc summarize` 정식 CLI (PRD §9 Step 4)

**목표**: PoC 스크립트를 PRD §11 폴더 구조에 맞춰 정리하고 `stdc` 명령어로 노출한다.

- **산출물**: `stdc/` 패키지 + `pyproject.toml`의 `[project.scripts]`에 `stdc = "stdc.cli:app"` 등록.
- **완료 기준** (PRD §9 Step 4): "`stdc summarize file.pdf` 동작"
- **주요 파일/모듈** (PRD §11 인용):
  - `stdc/__main__.py` — `python -m stdc` 진입점
  - `stdc/cli.py` — typer 앱
  - `stdc/config.py` — `.env` 로딩 (`python-dotenv`), `STDC_*` 키 검증, 기본값
  - `stdc/core/llm.py` — LM Studio (OpenAI-compat) 클라이언트 — `openai` SDK + `base_url` 토글 (0.1 확정)
  - `stdc/core/loaders/pdf.py` — `pypdf` 1차, **`pdfplumber` fallback** (PRD §5, §10)
  - `stdc/core/loaders/markdown.py` — `python-frontmatter` 분리
  - `stdc/core/chunking.py` — Phase 2 산출물 이전
  - `stdc/core/formatter.py` — 콘솔/파일 출력 (Rich 사용)
  - `stdc/commands/summarize.py` — F1 (PRD §6) 구현
  - `stdc/prompts/summarize.md` — `str.format` 변수 (PRD §11, CLAUDE.md Conventions: Jinja2 금지)
- **핵심 결정 포인트**:
  - CLI 명령어 진입: `uv run stdc summarize ...` vs 전역 설치 (`uv tool install .`). MVP는 `uv run` 권장 (격리/재현성).
  - PRD §6 F1 옵션 5개(`--model`, `--length`, `--temperature`, `--output`, `--copy`) 모두 구현.
- **PRD 리스크 연결**:
  - §10 "Windows pypdf / 인코딩" → pypdf 실패 자동 감지 후 pdfplumber 호출하는 fallback이 여기서 정착.
  - §7 Reliability "LM Studio 서버 미실행" / "모델 unload 상태" → 한국어 안내 + `lms server start` / GUI Load 가이드 출력 (`stdc/core/llm.py`).

---

## Phase 4 — `stdc notes` + frontmatter merge (PRD §9 Step 5)

**목표**: Obsidian 호환 `.md` 출력. MD 입력 시 사용자 frontmatter 보존 + sc 메타 추가.

- **산출물**: `stdc notes <file> -o <dir>` 동작.
- **완료 기준** (PRD §9 Step 5): "Obsidian 호환 .md 생성, MD 입력도 동작"
- **주요 파일/모듈**:
  - `stdc/commands/notes.py` — F2 (PRD §6) 구현
  - `stdc/prompts/notes.md` — H2 섹션 4개(핵심 개념 / 정의 / 예시 / 복습 포인트) 구조 강제. PRD §6 F2 본문 예시 그대로.
  - `stdc/core/formatter.py` 확장 — frontmatter 직렬화 (사용자 키 보존 + sc 메타 머지)
- **핵심 결정 포인트**:
  - PRD §6 F2 "MD 입력 처리 정책" — 사용자 키(`title`, `tags` 등) **보존**, sc 메타(`processed_at`, `model`, `source`, `source_type`) **추가/덮어쓰기**. 충돌 시 어느 쪽이 이기는지는 키별로 명시(PRD §6에 이미 적힘 — 그대로 구현).
  - 태그 추출: 기본은 자유 추출. `--tag-vocab PATH` 지정 시 vocabulary 파일 내 후보만 사용. 프롬프트 분기 또는 후처리 필터링 — **결정 필요**: 학습 가치는 프롬프트 분기(LLM에게 vocab을 보여줌)가 큼.
  - 파일명 규칙 `--filename "{date}-{title}"` — `str.format` 변수 치환. title이 한국어/특수문자 포함 시 Windows 파일명 안전화 (`<>:"/\|?*` 제거).
- **PRD 리스크 연결**: §10 "MD 입력 다양성 (코드/표/임베드)" → 프롬프트에 "코드 블록은 그대로 보존하라" 가이드 명시.

---

## Phase 5 — `stdc flashcards` + JSON 모드 (PRD §9 Step 6)

**목표**: Q&A 마크다운/Anki CSV 생성. JSON 강제 + 스키마 검증.

- **산출물**: `stdc flashcards <file> --count N --format {markdown|anki|json}` 동작.
- **완료 기준** (PRD §9 Step 6): "Q&A 안정 추출, Anki CSV 출력"
- **주요 파일/모듈**:
  - `stdc/commands/flashcards.py` — F3 (PRD §6) 구현
  - `stdc/prompts/flashcards.md`
  - `stdc/core/llm.py` 확장 — JSON 강제 모드 호출 헬퍼
- **핵심 결정 포인트**:
  - JSON 강제: PRD §7 Reliability 표대로 3단계 구현.
    - 1차: `response_format={"type":"json_object"}` (OpenAI-compat, LM Studio 지원)
    - 2차: 응답이 깨졌으면 동일 요청 1회 재시도 (LLM 비결정성)
    - 3차: 그래도 실패 시 정규식 fallback + 한국어 경고 메시지 (CLAUDE.md Principle #3 — 우회임을 명시)
    - `response_format={"type":"json_schema",...}` (구조화 JSON) 지원 여부는 모델/LM Studio 버전에 따라 다름 → 실측 필요. 미지원이면 프롬프트 가이드(스키마 예시 제시) + 위 3단계.
    - **Reasoning model 특이사항** (0.4.6 참조): 기본 모델이 reasoning model이라 `response_format=json_object` 강제 시 reasoning이 JSON 바깥(`message.reasoning_content`)으로 분리되는지, JSON 안으로 섞이는지 **별도 실측 필요**. 분리 시 `message.content`만 파싱하면 OK. 섞이면 추가 후처리.
  - Anki CSV 포맷: `Front,Back,Tags` 3컬럼 (PRD §6 F3 명시). 한국어/쉼표/줄바꿈 이스케이프 처리 필수.
- **PRD 리스크 연결**: §10 "JSON 파싱 실패 (낮/작)" → schema 강제 + 정규식 fallback. 정규식 fallback은 최후 수단, 발생 시 한국어 경고 메시지 출력 (CLAUDE.md Principle #3 — 우회임을 명시).

---

## Phase 6 — SQLite 이력 + 폴백 트리 + 골든셋 검증 (PRD §9 Step 7)

**목표**: 운영 안정성. 모든 명령에 이력 저장과 실패 모드별 폴백을 입힌다. 골든셋 5개로 회귀 확인.

- **산출물**:
  - `stdc/storage/history.py` — PRD §11 SQLite 스키마 그대로 구현
  - 폴백 트리 — PRD §7 Reliability 표의 5개 분기 전부 구현
  - 골든셋 — PRD §4 "본인 학습 자료 5개(PDF 3 + MD 2)"
- **완료 기준** (PRD §9 Step 7): "자료 5개로 회귀 없이 처리, 회고 작성"
- **주요 파일/모듈**:
  - `stdc/storage/history.py` — `jobs` 테이블 (PRD §11 스키마), `tokens_in/out` 측정 로직
  - `stdc/core/llm.py` 보강 — 5개 폴백 분기
  - `tests/samples/` — 골든셋 5개 (gitignore 처리, .gitkeep만 추적)
  - `tests/test_golden.py` — 5개 자료 × 3개 명령 = 15개 케이스 회귀
  - `docs/decisions/` — ADR 3개 (PRD §11 명시: `001-model-choice.md`, `002-chunk-strategy.md`, `003-cli-name-stdc.md`)
- **핵심 결정 포인트**:
  - 골든셋 회귀 판정 기준: 정확도 자동 측정은 v0.3+ (PRD §5 Out of Scope: "평가 자동화"). MVP에선 사람 눈으로 정성 확인 + "에러 없이 끝까지 통과"가 합격선.
  - 토큰 측정: `openai` SDK 응답의 `usage.prompt_tokens` / `usage.completion_tokens`를 그대로 SQLite `tokens_in` / `tokens_out`에 저장. **T0.2 실측 확인됨** — LM Studio가 두 필드를 정상 채움(`prompt_tokens=21, completion_tokens=701`). 단 reasoning model 특성상 `completion_tokens`에 `reasoning_tokens`가 포함됨 → **Q11**: 별도 컬럼(`reasoning_tokens_in/out`?) vs 합산만 추적 결정 필요.
  - DB 위치: Windows 표준은 `%LOCALAPPDATA%\stdc\history.db` 권장. 근거: 사용자 데이터 디렉터리 관례. **확인 필요**: 프로젝트 폴더 내(`.stdc/history.db`)가 학습 관찰에는 더 편할 수도. 사용자 선호 확인.
- **PRD 리스크 연결**: §10 전체 → 골든셋이 곧 회귀 검증 도구.
- **회고 작성**: `docs/retrospective-v0.1.1.md` — 학습한 것, 막힌 것, v0.2로 미루는 것. PRD §2 1순위(학습) 추적 산출물.

---

## Phase 7 — v0.1.1 출시 정리

**목표**: MVP를 "완료" 상태로 마감. 다음 진입 전 정리 단계.

- **산출물**:
  - `README.md` — 설치/사용 예시 3개(`summarize`, `notes`, `flashcards`) + Phase 0 셋업 요약
  - `pyproject.toml` 메타데이터 정비 (`version = "0.1.1"`, `description`, `authors`)
  - 골든셋 통과 결과 회고 (Phase 6 산출물 검토)
  - Git 태그 `v0.1.1`
- **완료 기준**: Phase 0~6 DoD 전부 만족 + 본인이 실제 학습자료를 일주일간 사용해 본 후 큰 막힘 없음 (PRD §4 정성 기준).

---

## Phase 8+ — 백로그 (v0.2 / v0.3+)

PRD §5의 v0.2/v0.3+ 항목 + 사용자 명시 백로그 항목을 한 곳에 모음. 우선순위는 v0.1.1 출시 후 회고로 재배치.

### v0.2 (PRD §5)
- [ ] `stdc to-skill` 명령 — 로컬 LLM이 MD → SKILL.md 변환 (PRD §3 S4)
- [ ] FastAPI 서버 — `POST /api/summarize` 등
- [ ] 다중 파일 일괄 처리 — `stdc summarize *.pdf *.md`

### v0.3+ (PRD §5)
- [ ] 시맨틱 검색 (임베딩 기반)
- [ ] 자동 wikilink 생성
- [ ] `stdc compare` — 모델 비교 모드
- [ ] 주간 학습 리포트
- [ ] **Claude 연동** — `anthropic` SDK `base_url` 토글 패턴. LM Studio Anthropic-compat 엔드포인트 또는 직접 Claude API. 0.1에서 `openai` SDK + base_url 토글 패턴을 채택했으므로 클라이언트 구조는 동일, base_url과 SDK swap만 필요.
- [ ] LLM-as-judge / ROUGE 등 평가 자동화

### 사용자 명시 백로그 (오늘 결정)

- [ ] **한국어 품질 벤치**: `qwen/qwen3.5-9b` vs `exaone4` vs `qwen3.5:14b` 비교. PRD §10 fallback 결정용. → MVP에서는 진행하지 않고 0.4.4의 sanity check 결과로 임시 결론. 본격 벤치는 골든셋이 확보된 Phase 6 이후가 효율적 (같은 자료로 모델만 LM Studio에서 swap).
- [ ] **HF Transformers 직접 호출 실험**: PRD §2 1순위(LLM 학습)에 부합. `Qwen/Qwen3.5-9B`을 `transformers`로 직접 로드, `torch_dtype="auto"`, KV 캐시·스트리밍을 손으로 만져보기. 코드는 `experiments/` 하위. 산출물은 ADR 또는 회고 노트.
- [ ] **Ollama 직접 호출 실험** (대체 런타임 학습): 메인 런타임은 LM Studio지만, Ollama의 `num_ctx`/`keep_alive`/`format='json'` 같은 ollama-native 파라미터를 `ollama-python` SDK로 직접 만져보기. 같은 모델을 Ollama로도 받아 동일 프롬프트 응답을 비교.
- [ ] **LM Studio `lmstudio` SDK 실험**: 메인 코드는 `openai` SDK 사용 중. `lmstudio` 전용 SDK가 제공하는 모델 load/unload, 채팅 세션 관리 같은 native 기능을 별도 스크립트로 체험.
- [ ] **LM Studio Anthropic-compat 토글 검증**: v0.3 Claude 연동 사전 작업. base_url을 Anthropic-compat 엔드포인트로 바꿔 동일 코드 경로가 동작하는지 확인.

---

## Open Questions

> CLAUDE.md Principle #5 ("모르면 모른다고 말한다") 에 따라 임의로 채우지 않는다. 결정되는 즉시 "해소" 표로 옮기고 본문에 반영.

### 해소됨 (2026-05-12)

| # | 질문 | 결정 | 반영 |
|---|------|------|------|
| Q1 | Python 버전 | **3.12** | 0.2, 0.3 |
| Q2 | LLM SDK | **`openai` SDK + base_url 토글** (LM Studio 직행) | 0.1, 0.3.1, 0.3.2, Phase 5 |
| Q3 | 모델명 / 런타임 | **LM Studio + `qwen/qwen3.5-9b` (Q4_K_M)** — HF/Ollama 양쪽 공개 레지스트리에서도 존재 확인됨, 사용자 환경에서 LOADED 상태 검증됨 | 0.1, 0.4, 0.5 / PRD §7·§8·§10·§11 갱신(v0.1.2) |

### 미해소 (영향 시점 도래 시 결정)

| # | 질문 | 영향 Phase | 영향 |
|---|------|-----------|------|
| Q4 | **Obsidian vault 경로** (`STDC_VAULT_PATH`)는 무엇인가? | Phase 4 | `stdc notes -o` 기본값, `--vault` 자동 감지 |
| Q5 | **린터/포매터**: ruff + ruff format으로 가도 되는가? (PRD §8에 명시 없음) | Phase 0 | 개발 도구 추가 |
| Q6 | **토큰 계산 방식**: 정확한 토크나이저(`tiktoken`/`tokenizers`) vs 문자수 어림 어느 쪽? | Phase 2 | `stdc/core/chunking.py` |
| Q7 | **SQLite DB 위치**: `%LOCALAPPDATA%\stdc\history.db` (Windows 표준) vs 프로젝트 폴더 내 `.stdc/history.db` (관찰 편의)? | Phase 6 | `stdc/storage/history.py` |
| Q8 | **골든셋 자료**: 본인 학습자료 5개(PDF 3 + MD 2)는 무엇으로 정할 것인가? 사적 자료라 외부 공개 의도 확인 필요 (현재 `.gitignore` 처리). | Phase 6 | `tests/samples/` |
| Q9 | **LM Studio Context Length 32K 안전성** 실측 — 현재 4096 고정. PDF 길이가 4K를 자주 초과하면 GUI에서 32K로 올리고 `.env` 동기화. VRAM 16GB 한계 안에 들어오는지 확인. | Phase 2 이후 | 청크 분할 빈도 |
| Q11 | **Reasoning model 토큰 추적**: `qwen/qwen3.5-9b`가 reasoning model이라 `completion_tokens`가 reasoning+answer 합산. SQLite에 `reasoning_tokens` 별도 컬럼을 둘지(완전 추적) vs 합산만(단순)? 또한 Phase 5 JSON 모드에서 reasoning이 JSON 출력에 누설되는지도 T5.1에서 실측. | Phase 5, 6 | T5.1, T6.3 |

---

## References

### 사용자 제공 문서 (Phase 0에서 직접 확인)

| 출처 | 본 로드맵에서의 활용 |
|------|---------------------|
| [LM Studio Python SDK](https://lmstudio.ai/docs/python) | 메인 코드는 `openai` SDK 사용. 본 SDK는 백로그 "LM Studio `lmstudio` SDK 실험"의 출발점 (모델 load/unload native 기능 학습). |
| [Ollama Python Library (GitHub)](https://github.com/ollama/ollama-python) | 백로그 "Ollama 직접 호출 실험"의 출발점. ollama-native 파라미터(`num_ctx`, `format='json'`, `keep_alive`) 학습용. |
| [Qwen Transformers 추론 가이드](https://qwen.readthedocs.io/en/latest/inference/transformers.html) | 백로그 "HF Transformers 직접 실험"의 출발점. `torch_dtype='auto'` → bfloat16, `torch>=2.6`. |
| [Qwen Quick Start (Qwen3 탭)](https://qwen.readthedocs.io/en/latest/getting_started/quickstart.html) | Qwen3 라인업 일반 참조. 작성 시점 quickstart에는 Qwen3.5 미언급이었으나, HF 모델 카드와 Ollama 레지스트리에서는 Qwen3.5-9B 정상 노출됨 (2026-05-12 확인). |
| [Qwen/Qwen3.5-9B (HF)](https://huggingface.co/Qwen/Qwen3.5-9B) | 0.4 모델 정체성. HF 페이지 200 OK 확인 + LM Studio LOADED 확인 (2026-05-12). Q4_K_M 6.55GB. |

### PRD 매핑

| 본 로드맵 Phase | PRD 참조 |
|-----------------|----------|
| Phase 0 | §9 Step 1, §11 (`.env.example`, 폴더 구조), §8 (기술 스택) |
| Phase 1 | §9 Step 2, §6 F1 |
| Phase 2 | §9 Step 3, §5 (청킹 생략 조건) |
| Phase 3 | §9 Step 4, §6 F1, §11 (폴더 구조), §10 (pypdf 리스크) |
| Phase 4 | §9 Step 5, §6 F2 |
| Phase 5 | §9 Step 6, §6 F3, §7 (JSON 폴백) |
| Phase 6 | §9 Step 7, §7 (폴백 트리 전체), §11 (SQLite 스키마, ADR), §4 (골든셋) |
| Phase 7 | §4 (정성 합격선) |
| Phase 8+ | §5 (v0.2/v0.3+), 사용자 결정 #1 (한국어 벤치 백로그) |

---

## Changelog (로드맵 자체 버전)

- **0.2.1 (2026-05-12)** — Phase 0 완료 후 T0.2 실측에서 **reasoning model 발견** 반영. 0.4.6 섹션 신설(reasoning_content/reasoning_tokens 응답 구조 + Phase별 영향 표). Phase 5 JSON 강제에 reasoning 누설 실측 분기 추가. Phase 6 토큰 측정에 `completion_tokens`가 reasoning 포함된다는 사실 + Q11 결정 메모. Open Question Q11 신규(reasoning_tokens 추적 방식). PRD v0.1.3과 동기화.
- **0.2.0 (2026-05-12)** — 사용자 환경 검증 결과 반영. LLM 런타임 **LM Studio** + **`openai` SDK** 확정 (Q1/Q2/Q3 해소). Phase 0.4를 Ollama pull/sanity check → LM Studio 서버/LOADED 확인 + `/v1/chat/completions` 검증으로 교체. `.env.example` 키 6종 (`LMSTUDIO_BASE_URL`, `LMSTUDIO_API_KEY`, `STDC_DEFAULT_MODEL`, `STDC_MAX_CONTEXT`, `STDC_VAULT_PATH`, `STDC_AUTO_COPY`). 모델 ID `qwen/qwen3.5-9b` 슬러그 통일. PRD v0.1.2와 동기화. Phase 8+ 백로그에 "Ollama 직접 호출 실험" / "LM Studio lmstudio SDK 실험" / "Anthropic-compat 토글 검증" 추가. Open Question Q9 (Context Length 32K 실측) 신규.
- **0.1.0 (2026-05-12)** — 최초 작성. PRD v0.1.1 기준. Phase 0~7 + 백로그 + Open Questions 8개. 모델명 검증 결과(`qwen3.5:9b`의 공개 문서 일관성 미확보)와 LLM SDK 선택 분기를 명시. CLAUDE.md Working Principles 5개를 모든 단계에서 따름.
