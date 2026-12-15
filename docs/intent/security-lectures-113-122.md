# 의도: slog p-14181 113~122강 구현 (practiceSecurity6)

확정일: 2026-12-15

## 목표 (Why)
- slog p-14181(스프링부트, 인증, 인가)의 113~122강을 구현하면서 커밋 하나하나를 스스로 이해한다.
- 커밋마다 무엇을 했는지와 스크린샷을 README.md에 남겨 학습 기록을 만든다.
- README가 너무 길어지지 않도록 저장소를 나눈다. practiceSecurity1은 1~17강, practiceSecurity2는 18~34강, practiceSecurity3은 35~52강, practiceSecurity4는 53~75강, practiceSecurity5는 76~112강, practiceSecurity6은 113~122강을 맡는다.

## 진행 방식
- 폴더: `C:\Users\sgosp\orca\projects\practiceSecurity6`
- 원격: `smj0617/practiceSecurity6` (public). GitHub 저장소 생성과 push는 Claude가 한다.
- 시작점: practiceSecurity5 main의 015 커밋(`566b75c`) 상태 코드와 이 세팅(README 머리말, 이 문서)을 커밋 하나로 올렸다.
  - 메시지: `001: 기반 프로젝트(practiceSecurity5 015 상태)`
  - git 기록과 `docs/images`, practiceSecurity5의 README 본문과 의도 문서는 가져오지 않았다.
  - 이 커밋은 README에서 설명하지 않는다.
- 커밋: "커밋 하나 = 개념 하나"로 나눈다. 나눠도 의미가 없는 작업은 커밋 하나로 둔다. 메시지는 `002: … (N강)` 형식으로 번호를 이어서 붙인다. 코드가 없는 강의는 커밋하지 않고 README에 짧은 메모만 남긴다. 테스트만 바뀌거나 한 줄만 바뀌는 작은 커밋은 관련 커밋에 합친다.
- 커밋마다 하는 일:
  1. Claude가 코드를 쓴다.
  2. 기존 형식(바뀐 것 표, 줄 번호와 코드 설명, 확인 질문과 답)으로 설명한다. 바뀐 줄은 파일·줄 생략 없이 전부 설명한다.
  3. 바뀐 파일 경로를 알려 준다(파일은 사용자가 IntelliJ에서 연다. VS Code는 열지 않는다).
  4. 사용자가 이해했다고 하면 다음 커밋으로 넘어간다("커밋 003으로 넘어갈까요?"처럼 묻는다).
- README: 113~122강 내용만 커밋별 섹션(`## 커밋 NNN: … (N강)`)으로 적고 스크린샷을 붙인다. API가 바뀌면 Swagger UI 응답 화면을, 동작이 그대로면 diff 이미지를 넣는다. 이미지는 `docs/images/`에 둔다. 형식은 practiceSecurity5 README를 따른다.
- 강의 원문: https://www.slog.gg/p/14181 (JS로 렌더링되므로 raw HTML의 `self.__next_f` 데이터에서 추출한다)

## 하지 않을 것 (Out of scope)
- practiceSecurity1~5의 README와 1~112강 설명은 옮기거나 고치지 않는다.
- 123강 이후 내용
- Postman 캡처
- 사용자가 직접 코드를 쓰는 튜터 방식
