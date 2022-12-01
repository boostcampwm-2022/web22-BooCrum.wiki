### 진우:

- 어제 한 일
    - MongoDB 학습 - 데이터 모델링 패턴
    - `move_object`, `scale_object` 이벤트 구현
- 발생한 이슈
    - `move_object`, `scale_object` 이벤트 구현 후 시간이 조금 부족해서 MongoDB 학습을 덜 했음
    - `move_object`, `scale_object` 이벤트 구현 중 두 속성(dleft, dtop)의 초기값이 필요한 지 여쭤봐야 함 ⇒ 저장을 왜 해야함?
- 오늘 할 일
    - `move_object`, `scale_object` 이벤트 수정
    - MongoDB 관련 BE 회의
    - 스프린트 리뷰

### 성훈:

- 어제 한 일
    - object delete 수정
    - patch-package to npm
    - 명성님과 text edit 관련 회의
    - BE와 object update 관련 회의
- 발생한 이슈
    - move, scaling에 fabric 이슈가 발생 → 회의 후 해결
    - patch-package to npm
        - 새벽 3시까지 하다가 차선 선택
- 오늘 할 일
    - object scaing
    - object move
    - 버그 fix

### 효정:

- 어제 한 일
    - 권한에 따른 워크스페이스 인터페이스
    - 멘토링
- 발생한 이슈
    - 없음
- 오늘 할 일
    - grid가 오브젝트로 인식 → 이미지로 변환, 백그라운드
    - 스프린트리뷰

### 명성:

- 어제 한 일
    - 성훈님과의 아이디어 회의
        - 그룹핑 ↔ 언그룹핑
            - added, removed
        - editable text새로 만들어서 기존 객체의 text랑 연결해서 수정하는 방식
- 발생한 이슈
    - 갑자기 객체 삭제 됨
    - editable text ↔ original text 사이즈 위치 동기화
    - editable text (dblclick → add remove)
        - visible true false
            - canvas_objects 배열에 계속 남음
- 오늘 할 일
    - 버그 fix
    - 스프린트 리뷰
    - edit라는 모드를 부여
    - 생성할 때 객체 위에도 생성할 수 있도록 변경
    - 기타 기능

### 영호:

- 어제 한 일
    - Github Action → PR 시 Build 가능 여부 판단 (CI)
    - Mongoose / MongoDB 사용 방법 찾아보았음.
        - Mongoose → MongoDB 자료만 계속 본 것 같다.
    - BE → MongoDB 도입했을 때 구조 어떻게 잡을 것인지 회의
- 발생한 이슈
    - 없었음.
- 오늘 할 일
    - Mongoose 한번 넣어 볼 생각.
    - Redis 붙여볼까?