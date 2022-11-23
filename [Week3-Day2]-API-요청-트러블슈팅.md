# Issue

Local에서 개발 서버로 쿠키를 가지고 있지만 권한 확인 요청을 했을 때 권한이 없다고 나온다.

# Problem

- Local에서 서버의 /api/auth/status 로 요청을 보냈을 때 401 에러가 뜬다.

# Solution

- 개발자 도구 Network 탭에서 Disable cache를 해준다.

# What I Learnd

- 서버에 의해 http → https 로 리다이렉트 될 때 프록시에 의한 주소 전환이 안되는 것을 확인 했다.
- request가 cache 되면 같은 url로 요청했을 때 cahce된 내용(?)으로 요청이 간다