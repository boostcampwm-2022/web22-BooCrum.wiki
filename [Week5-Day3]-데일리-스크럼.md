### 성훈:

- 어제 한 일
    - object type 전송
    - draw 실시간 공유 구현
- 발생한 이슈
    - 없음
- 오늘 할 일
    - export 기능 구현
    - 썸네일 설계 및 기능 구현
    - 개선사항 검토 및 리스트업

### 진우:

- 어제 한 일
    - 썸네일 API 명세서 작성
    - 캐시 Read/Write 전략 학습
- 발생한 이슈
    - 썸네일 API 예외처리 부분 수정
- 오늘 할 일
    - Redis 학습 및 구현

### 효정:

- 어제 한 일
    - 색상 수정, 폰트 크기 수정 PR
    - 권한 수정 구현 & 소켓 이벤트 연동
- 발생한 이슈
    - 폰트 크기 수정할 때 backspace 누르면 object 삭제 → edit mode 설정
    - 권한 수정 생각보다 까다로움
        - 지금까지 socket 이벤트는 fabric 이벤트 발생 → socket 발생
        - 권한 수정은 fabric 이벤트가 아니라 socket 접근 안됨 → custom event만들어서 해결
- 오늘 할 일
    - 회고 템플릿 구상
    - 템플릿 기능 구현

### 명성:

- 어제 한 일
    - drawing 기능 구현
    - eraser 기능 구현
- 발생한 이슈
    - Path? Line? 직접 선택 안하고 그 오브젝트만 선택되도 지워지는 문제
        - Canvas API (Context) ⇒ X
        - 한 줄
- 오늘 할 일
    - 개선 사항 정리
    - 작업 취소 관련해서 공부

### 영호:

- 어제 한 일
    - 워크스페이스 Role 수정 Event Handler
    - 템플릿 활용해서 워크스페이스 Create하는 API 구현
        - → Workspace Create API에다가 기능 추가해서 구현해뒀음.
    - Socket Event 명세 재구성 완료
- 발생한 이슈
    - draw → path : 1초 10kb … 어라…?
        - path 사이즈 줄일 방법이… 없나…?
- 오늘 할 일
    - 캐싱 전략 찾아보기
    - 코드 점검 한번 해볼 예정.