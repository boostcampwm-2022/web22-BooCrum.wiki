### 성훈:

- 어제 한 일
    - 인증 - 로그인 페이지 화면 구현
    - 인증 - github 로그인 버튼 컴포넌트 구현
    - 인증 - 권한에 따른 라우팅 구현
- 발생한 이슈
    - 멘토링 불참
    - 공용 컴포넌트가 머지가 안되어서 개발이 딜레이 되었다.
- 오늘 할 일
    - 인증 - 로그인 실패 모달
    - 인증 - 사용자 프로필 컴포넌트 구현
    - 화이트보드 - 설계 회의
    - 스프린트 리뷰

### 진우:

- 어제 한 일
    - Team CRUD API 8개
        - Team 생성, Team Member 추가, Team Member 조회, Team Workspace 조회, Team 정보 수정, Team Member 정보 수정, Team Member 삭제, Team 삭제
    - PostMan Team Workspace 생성
- 발생한 이슈
    - DTO로 했을 때 특정 칼럼(FK)에만 값이 insert 않는 경우 발생
        
        ![Untitled](![image](https://user-images.githubusercontent.com/52180188/202377477-194eb7f0-b019-472c-9ee5-695582de3e05.png))
        
    - createQueryBuilder로 해결
- 오늘 할 일
    - 현재 로그인된 회원의 Role에 따른 Guard 설정
    - Controller 반환 타입 통일
    - 코드 리뷰 사항 반영
    - 스프린트 리뷰

### 효정:

- 어제 한 일
    - recent, all workspace 구현 사항 merge
    - dropdown 구현 사항 merge
    - new workspace routing 구현 merge
- 발생한 이슈
    - issue가 자동으로 close가 안됨
- 오늘 할 일
    - 워크스페이스 목록 API 연동
    - 화이트보드 설계 회의
    - 스프린트 리뷰

### 명성:

- 어제 한 일
    - ContextMenu (우클릭 이벤트) PR
    - Modal PR
- 발생한 이슈
    - 너무 대충 만들었어서 싹 갈아엎었습니다.
    - setState(!isOpen) ⇒ 모달이 안꺼지더라구요, setState(false)
        - [isOpen, setState] = useState(true), `setState((prev)⇒!prev)`;
- 오늘 할 일
    - useDropdown이랑 useModal을 합치는 작업? 구조가 비슷해서
    - 권한 관련 작업
    - 화이트보드 관련 작업
    - 스프린트 리뷰

### 영호:

- 어제 한 일
    - 워크스페이스 API 필요한거 기능 구현 완료
    - 유저 API 조금 수정했었습니다. (C / D → Transaction 적용)
- 발생한 이슈
    - 피곤합니다.
- 오늘 할 일
    - 진우님이랑 이야기
    - 배포 환경에 대해서 고민을 해볼 때가 된 거 같다. (NGINX 구성은 해놔야 겠다.) → Dev 서버를 대충이라도 구성을 해놔야겠다?