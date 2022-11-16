### 성훈:

- 어제 한 일
    - Github 이슈 작성
    - 프로젝트 생성
        - Ready: 오늘 할 일
        - In progress: 진행 중인 일
        - In Review: 리뷰까지 받는 걸 대기 중임
        - Done: 모든 과정 종료
- 발생한 이슈
    - 너무 많이 잤음
- 오늘 할 일
    - 로그인 페이지 화면 구현
    - github 로그인 버튼 컴포넌트 구현
    - 권한에 따른 라우팅 구현
    - 로그인 실패 모딜 컴포넌트 구현
    - 사용자 프로필 컴포넌트 구현

### 진우:

- 어제 한 일
    - BE 공통
        - user/team/workspace module, service, controller 생성
        - user/team/team_member/workspace/workspace_member Entity 생성
    - 개인
        - 개인 팀 생성
        - 일반 팀 생성
        - 팀 멤버 추가
        - 팀 삭제
        - 팀 멤버 삭제
        - 개인 팀 존재 여부 체크
- 발생한 이슈
    - 자신이 속해 있는 팀 조회할 때, join이 어려움 ⇒ 해결 못함
- 오늘 할 일
    - 이슈 해결
    - Team Service 구현
    - Workspace Service 구현
    - 야근

### 효정:

- 어제 한 일
    - 메인페이지 레이아웃
        - create workspace 컴포넌트
    - recent, workspace 화면 구현
    - dropdown 컴포넌트 생성
- 발생한 이슈
    - PR이 닫히지 않은 채로 PR날리니까 쌓임,,
    - pages 하위 폴더 안에 너무 많은 파일이 들어가는 문제
- 오늘 할 일
    - dropdown 컴포넌트, recent/workspace PR날리기
    - workspace 컴포넌트 정렬

### 명성:

- 어제 한 일
    - workspace 목록 컴포넌트
    - card 컴포넌트
    - ContextMenu 컴포넌트 (Open, Rename, Delete)
    - Delete, Rename Modal 컴포넌트
- 발생한 이슈
    - PR을 너무 많이 보내야
    - 컨벤션
    - 기능을 어디까지 생각해서 구현해야 하는가
- 오늘 할 일
    - 리뷰 받았던 부분들을 수정
    - (워크스페이스)관리자 권한 관련 이슈들 처리
        - Rename, Delete 관련 권한

### 영호:

- 어제 한 일
    - BE 공통
        - user/team/workspace module, service, controller 생성
        - user/team/team_member/workspace/workspace_member Entity 생성
    - 개인
        - 로그인 / 로그아웃 API 작성
        - 유저에 대한 CRUD 작성
            - 부분 완료: 삭제 + 유저 생성 (팀 관련 기능이 합쳐져야 해서 완료 X)
- 발생한 이슈
    - 유저 정보를 조회하려고 할때, 통짜로 보내주는게 좋을까요? 통짜 + 각각을 분리해서 받을 수 있는 API가 좋을까요?
    - 브랜치 작업하다보니까 다른 완료된 이슈에서 오류가 터졌는데 → 수정을 하다보니까 작업하던 브랜치에서 커밋을 계속 해버림. (feat#7/be/userCrud → #5 + #7) → 주의하도록 하겠습니다…
- 오늘 할 일
    - 유저 정보 조회 → 종류에 따라서 분리.
        - /user/info → 전체를 받는 것
        - /user/info/profile → 유저 정보만 받는다거나
        - /user/info/team → 팀만 받는다거나
        - /user/info/workspace → 워크스페이스만 받는다거나.
    - 진우님 작업물이랑 합칠 예정