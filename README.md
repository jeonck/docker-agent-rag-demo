# Docker Agent RAG 데모 — 벡터DB 서버 없이 문서 검색 에이전트

Docker Agent의 `rag` 도구로 한국어 FAQ 문서 3개를 검색해 답하는 에이전트다.
청킹·인덱싱·재인덱싱 파이프라인을 코드가 아니라 YAML 선언으로 돌리고,
인덱스는 외부 벡터DB 서버가 아니라 로컬 SQLite 파일(`bm25.db`)에 저장된다.

## 검증한 것 (2027-01-01, docker-agent v1.175.0)

- **인덱싱**: 실행 시 `bm25.db`가 생기고 문서 3개가 청크 6개로 저장됐다.
- **검색**: "주차 쿠폰은 어떻게 받나요?" 질문에 rag 도구가 주차 문서의
  정답 청크를 찾아 반환했다.
- **재인덱싱**: 메뉴 문서에 새 항목을 추가하고 재실행하면 그 파일만
  다시 인덱싱되고, 새 내용으로 검색이 됐다.
- **BM25의 한국어 한계**: "자몽에이드"(조사 없음)로 검색하면 0건이었다.
  BM25가 공백으로 토큰을 나누어 문서의 "자몽에이드는"과 다른 단어로
  취급하기 때문이다. 한국어에서는 BM25 단독이 조사 변형에 취약하므로,
  실서비스에서는 임베딩 병행(하이브리드)이 필요하다.
  `agent.yaml`에 임베딩 전략 대안을 주석으로 남겨뒀다.
- LLM 답변 생성 단계는 로컬 검증 환경에 API 키가 없어 미검증이었다.
  이 레포의 Actions 실행으로 그 단계를 확인할 수 있다.

## 두 가지 실행 경로

| | rag 모드 | claude-code 모드 |
|---|---|---|
| 설정 파일 | `agent.yaml` | `agent-harness.yaml` |
| 방식 | 진짜 RAG 검색 (BM25 인덱스에서 청크 검색) | Claude Code가 `docs/` 문서를 직접 읽음 |
| 필요한 시크릿 | `ANTHROPIC_API_KEY` (API 키, 종량제) | `CLAUDE_CODE_OAUTH_TOKEN` (Claude 구독 사용) |
| 주의 | 임베딩 없이 BM25만이라 조사 변형에 약함 | harness에서는 Docker Agent toolsets(rag 포함)가 무시됨. 문서가 많아지면 느리고 비싸짐 |

## 레포 시크릿 등록

GitHub 레포의 **Settings > Secrets and variables > Actions** 에서
**New repository secret** 으로 등록한다.

- `ANTHROPIC_API_KEY` — Anthropic Console에서 발급한 API 키 (rag 모드용)
- `CLAUDE_CODE_OAUTH_TOKEN` — 로컬에서 `claude setup-token` 명령으로
  발급한 OAuth 토큰 (claude-code 모드용)

토큰과 키는 채팅이나 코드에 붙여넣지 말 것. 시크릿 등록 화면에만 넣는다.

## Actions에서 실행하기

1. 레포의 **Actions** 탭 > **Docker Agent RAG 데모** 워크플로 선택
2. **Run workflow** 클릭
3. 질문 입력 (기본값: "주차 쿠폰은 어떻게 받나요?"), 모드 선택
   (`rag` 또는 `claude-code`)
4. 실행 로그에서 검색과 답변을 확인한다

시크릿이 비어 있으면 사전 체크 스텝이 명확한 오류 메시지로 실패한다.

## 로컬 실행

```bash
# docker-agent 바이너리 받기 (linux-amd64 예시)
curl -fsSL -o docker-agent \
  https://github.com/docker/docker-agent/releases/download/v1.175.0/docker-agent-linux-amd64
chmod +x docker-agent

# rag 모드
ANTHROPIC_API_KEY=... ./docker-agent run ./agent.yaml --exec "주차 쿠폰은 어떻게 받나요?"

# claude-code 모드 (Claude Code CLI 설치 필요: npm install -g @anthropic-ai/claude-code)
CLAUDE_CODE_OAUTH_TOKEN=... ./docker-agent run ./agent-harness.yaml --exec "주차 쿠폰은 어떻게 받나요?"
```

## 주의

- OAuth 토큰(`CLAUDE_CODE_OAUTH_TOKEN`)은 Claude Code용이다.
  Anthropic API를 직접 호출하는 용도가 아니며, rag 모드의
  `ANTHROPIC_API_KEY` 자리에 넣어도 동작하지 않는다.
- 공개 레포에서도 `workflow_dispatch`는 쓰기 권한이 있는 사람만
  실행할 수 있고, 시크릿 값은 실행 로그에 마스킹되어 표시된다.
  그래도 토큰이 유출되면 즉시 폐기하고 재발급할 것.
- `bm25.db`와 `docker-agent` 바이너리는 `.gitignore`로 제외했다.
  인덱스는 실행할 때마다 문서에서 다시 만들어진다.

## 파일 구성

- `agent.yaml` — RAG 에이전트 (anthropic/claude-sonnet-4-5, BM25 전략)
- `agent-harness.yaml` — Claude Code harness 버전 (문서 직접 읽기)
- `docs/` — 한국어 FAQ 문서 3개 (영업시간, 메뉴, 주차와 예약)
- `.github/workflows/rag.yml` — 수동 실행 워크플로 (질문·모드 입력)
