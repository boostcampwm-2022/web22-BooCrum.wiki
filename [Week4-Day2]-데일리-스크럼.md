### 진우:

- 어제 한 일
    - Team Role, Workspace Role type 정의에 따른 소스 코드 수정
    - Section 최대 길이 제한 (50자) ⇒ `update_object`, `create_object`
- 발생한 이슈
    - git merge 관련 오류 발생
        - 영호님 PR을 먼저 붙여넣고 ⇒ 내 코드로 치환
- 오늘 할 일
    - MongoDB 관련 회의/학습/개발

### 성훈:

- 어제 한 일
    - 링크 외부에서 접근 가능하도록 변경
    - workspace 페이지 접근 시 권한 설정
    - 소켓 데이터 정의 회의
    - 소켓 데이터 type 정의
- 발생한 이슈
    - typescript로 순회 → ??
- 오늘 할 일
    - object 생성
    - object 수정
    - object 삭제
    - select/unselect
    - 소켓 초기화 구현

### 효정:

- 어제 한 일
    - workspace url 설정
    - workspace share 모달 구현
- 발생한 이슈
    - 워크스페이스 카드 클릭 → 클릭 이벤트 잘못 걸어짐
- 오늘 할 일
    - workspace user list 연동

### 명성:

- 어제 한 일
    - Object Delete
    - EditMenu 위치 수정
    - Postit
- 발생한 이슈
    - TextBox, Rect → Group
        - Event가 안먹힘
        - 수정을 해야할때 UnGroup
        - 수정이 끝나면 다시 Group
        - 높이 제한도 줘야했고
        - Class로 바꾸고 싶었는데 잘안되더라
        - 3개의 오브젝트를 생성해서 합치는 로직으로 되어있다.
- 오늘 할 일
    - addPostit 정리
    - addSection 구현
    - 권한에 따라 기능 부여

### 영호:

- 어제 한 일
    - 소켓 서버 로직들의 관심사 분리
        - userData 관리하는 Map, UserData를 조작하는 로직이랑 Socket을 위한 로직이 섞여있음
        - Data 관리 객체 하나 파서 거기에서 전부 담당하는 식으로 변경
    - FE 요청사항 반영해서 추가했음.
        - xPos → left
        - yPos → top
        - fontSize 추가
    - WsException → front event: `exception` → 여기에 에러 오더라.
- 발생한 이슈
    - DB 고민
        - 데이터 비정형성 때문에 쓰긴 해야겠지만
        - 성능은 좀 찾아봐야 할 듯?
- 오늘 할 일
    - MongoDB 좀 조사
    - MongoDB 세팅