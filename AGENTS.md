# AGENTS.md

AI 코딩 도구(Claude Code, Antigravity, Codex 등)가 이 저장소에서 작업할 때 읽는 규칙이다. `CLAUDE.md`는 이 파일로 가는 심볼릭 링크이니 여기만 고친다. 스킬도 원본은 `.agents/skills`이고 `.claude/skills`가 링크다.

> **이 파일에는 명령, 규칙, 어디를 볼지만 적는다.** 예제가 쓰는 라이브러리와 패턴 설명, 바뀐 이력은 적지 않는다. 코드와 각 예제의 README 가 원본이다.

## Repository Overview

Go 학습 예제 모음이자 IT 블로그(`blog-v2.advenoh.pe.kr`) 글의 샘플 코드 저장소다. 디렉터리마다 독립된 예제이고 서버나 배포는 없다. 기본 브랜치는 `master` 다.

## 어디에 무엇이 있나

| 찾는 것 | 위치 |
|---|---|
| 언어 기능, 동시성, 디자인 패턴 | `golang/` |
| 테스트 기법 (mockery, testcontainers, httpmock) | `go-unit-test/` |
| 프로젝트 구조 예제 (클린 아키텍처) | `project-layout/` |
| DB, 메시지 큐, 스케줄러 | `database/`, `message-queue/`, `scheduler/` |
| 인증 | `jwt/`, `keycloak/`, `web/sns-login-*/`, `wiki-permissions/` |
| 코드 스타일·테스트·API 핸들러 규칙 | `.claude/rules/` |
| 실행 방법과 필요한 준비 | 각 예제의 `README.md` |

## Common Commands

```bash
go test ./...                                    # 루트 모듈 전체
go test -run TestFunctionName ./path/to/package  # 단일 테스트

find . -name go.mod -not -path '*/node_modules/*'   # 자체 모듈인 예제 찾기
cd <예제> && go test ./...                          # 자체 go.mod 가 있는 예제는 그 폴더에서

# 인터페이스를 바꾼 뒤 mock 다시 만들기
cd go-unit-test/mockery && mockery --name=Doer --dir=do_user/doer --output=do_user/mocks/doer
```

## 규칙

- **예제 폴더를 옮기거나 지우기 전에 블로그 글의 링크를 확인한다.** 글이 `github.com/kenshin579/tutorials-go/tree/master/...` 로 폴더를 직접 가리킨다. blog-v2 저장소의 `contents/` 에서 찾아 한/영 글을 함께 고친다.
- 블로그 글에 쓸 코드는 여기에 먼저 만들고 테스트한다.
- **자체 `go.mod` 가 있는 예제는 루트의 `go test ./...` 에 들어가지 않는다.** 고쳤으면 그 폴더에서 따로 돌린다.
- testcontainers 를 쓰는 테스트는 Docker 가 필요하다. DB 나 Redis 를 미리 띄워야 하는 테스트도 있으니 예제의 README 를 먼저 본다.
- 예제는 한 가지 주제만 다루고 다른 예제에 기대지 않게 만든다. 설명은 한국어 README 로 적는다.
- **공개 저장소다.** 시크릿과 내부 정보를 넣지 않는다.
- `master` 에 직접 커밋하지 않는다. 브랜치 → PR. 커밋과 PR 은 한국어로 `type: 설명`.
