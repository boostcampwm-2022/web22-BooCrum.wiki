작성일자 : 2022년 12월 13일 오전 10:00
---
### 성훈:

- 어제 한 일
    - performance 측정 및 프레임 튀는 현상 원인 분석
    - backgroundImage → canvas 만들어서 offscreencanvas로 webworker에서 background관리하도록
- 발생한 이슈
    - 없음
- 오늘 할 일
    - 기술 특장점 초안 작성
    - background offscreen으로 전환 완료

### 진우:

- 어제 한 일
    - 기술 스택 초안 작성
    - AuthController 테스트 작성(진행 중)
- 발생한 이슈
    - jest import error
- 오늘 할 일
    - 테스트 코드 작성
    - 기술 스택 선정 이유 작성

### 효정:

- 어제 한 일
    - UX 개선 및 무한스크롤 PR
    - 기술 블로그
    - 시나리오 작성 및 시연 영상 촬영
    - 포스트잇 공동 편집 구현
- 발생한 이슈
    - 없음
- 오늘 할 일
    - 공동 편집 구현 완료
    - 2개인의 도전 과제 정리

### 명성:

- 어제 한 일
    - drawing이 안되는 버그 수정
    - 퍼포먼스 적인 부분 최적화
    - 렌더링 최적화
        - 1 add ⇒ 1 render
- 발생한 이슈
    - drawing object.path ≠= mongoDB 저장형식이랑 안맞아서 path가 깨져서 안그려졌었다.
        - UTF8 인코딩해서 보내주는 과정을 추가를 했습니다.
    - PostIt 작성자 표시
        - API 요청 ( 워크스페이스 참여자 목록)
        - 이게 부하가 컸다.
        - 소켓으로 받아오는 데이터를 추가를 하든 수정이 필요할것같다.
- 오늘 할 일
    - PostIt 개선
    - 렌더링 최적화

### 영호:

- 어제 한 일
    - NCP sourceCommit/Build/Deploy 적용 검토
    - BE 기술 특장점 초안 작성
    - [Socket.IO](http://socket.io/) 서버 일부 수정
        - object 관련 Cache 제거
- 발생한 이슈
    - Object Cache를 제거를 안했더니 서버 간 상태가 서로 달라서 서버가 다르면 화면이 다르더라…
        - Object Cache 제거
    - sourceCommit / Build → 도입 불가능
        - Commit → Naver에서 제공하는 git Repository ⇒ 처음부터 도입을 했었어야 했음.
        - Build → Github를 링크할 수는 있는데, 본인 소유 Repo만 링크
            - 작업 Repo → Boostcamp 소유 → 링크 불가능.
        - Deploy → 요건 좀 찾아봐야 할 것 같음.
- 오늘 할 일
    - 어제 작업 사항 이어서 진행