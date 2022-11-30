### 성훈:

- 어제 한 일
    - object 생성
    - object 수정
    - object 삭제
    - select/unselect
    - 소켓 초기화 구현
- 발생한 이슈
    - object resize → scale이 바뀌면서 동작해서 데이터 구조가 안맞아서 resize는 구현 못함
    - object delete → 심각한 결함이 발견되어 닫아놨음
- 오늘 할 일
    - object resize 수정
    - object delete 수정
    - 프로토타입 테스트 및 수정
    - 프로토타입 리팩토링

### 진우:

- 어제 한 일
    - MongoDB 학습 (CRUD)
    - 객체 다중 선택 이슈 해결
    - object resize 관련 컬럼 (scale_x, scale_y) 추가
    - object 테이블의 top, left, width, height, scaleX, scaleY ⇒ double 타입으로 변경
- 발생한 이슈
    - MongoDB 학습 중 자잘한 오류 ⇒ 해결
- 오늘 할 일
    - MongoDB 추가 학습
    - ~~MongoDB 세팅?~~

### 효정:

- 어제 한 일
    - member list 헤더에 표시
    - 권한에 따른 워크스페이스 인터페이스
- 발생한 이슈
    - share 모달에 참여자 목록에 사람이 너무 많음 → 워크스페이스 들어갈때마다 participant 추가
    - cursor가 move모드일 때 object가 선택되지 않게 하기 위해서는 매번 모든 object에 `selectable: false` 설정을 해줘야 함 → grid가 계속 selectable하게 되는 문제
    - 권한을 toolkit이나 모달에서 확인하기 위해서 `myInfoWorkspace` 상태를 전역으로 관리해야 하는데 해당 값이 첫 렌더링 시 값으로 기억되면서 업데이트되지 않는 문제
- 오늘 할 일
    - 권한에 따른 워크스페이스 인터페이스 PR
    - 멘토링

### 명성:

- 어제 한 일
    - Section 구현
    - 이슈를 위임했다. 감사합니다.
- 발생한 이슈
    - Resizing 할 때, width 처리가 좀 이상하다. → Sacle 때문에 계속 생각했던대로 작동하지 않는다. 수학도 어렵고
    - postit모드?커서? 에서 Section위를 눌렀을 때 Postit이 추가가 안된다.
        - Selection을 막아줄 필요가 있을 것 같다.
    - Index Leveling이 좀 비효율적 일수도 있겠다.
        - object:added때 마다 postit만 다 맨 위로 올리는데 이게 맞나..?
        - 가끔 맨위로 안올라옴
- 오늘 할 일
    - 편집 모드 정의
        - 그에 따른 동작들…
    - postit을 어디에든 추가할 수 있도록 설정
    - 멘토링

### 영호:

- 어제 한 일
    - 이슈 처리
    - MongoDB / Mongoose 학습
- 발생한 이슈
    - TypeORM → MongoDB 3.xx 부터 지원 안한다고 해서…. 아오…
    - Mongoose → 추상화가 너무 싫어짐… MongoDB 기능 쓰기가 애매해짐
        - 그래도 Mongoose 쓰긴 해야 할 것 같다.
    - 아… 구조 다시 짜야 되구나…
- 오늘 할 일
    - Object 테이블을 어떻게 Document로 전환할 지 계획을 짜야할 것 같다.
    - 멘토링