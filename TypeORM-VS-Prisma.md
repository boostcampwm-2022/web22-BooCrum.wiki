- 작성자: J159_이진우

---

원글: https://candy-yam-479.notion.site/TypeORM-VS-Prisma-d7d14a77c1a844f3bcd2b21c7479ebc2

## 1. ORM (Object Relation Mapping: 객체 관계 매핑)

### 1.1. ORM이란

- 객체와 관계형 데이터베이스의 데이터를 자동으로 매핑(연결)해주는 것을 의미
    - 객체 지향 프로그래밍은 클래스를 사용하고 관계형 데이터베이스는 테이블을 사용하는데, 객체 모델과 관계형 모델 간에 불일치가 존재하게 됨
    - ORM을 통해 객체 간의 관계를 바탕으로 SQL을 자동으로 생성하여 불일치를 해결함
- 객체를 통해 간접적으로 데이터베이스의 객체를 다룸
    - DB <= **ORM**(Mapping) => Object 필드

### 1.2. ORM을 사용하는 이유

- 객체 지향적인 코드로 인해 더 직관적이고 비즈니스 로직에 집중할 수 있게 해줌
- 재사용 및 유지보수의 편리성 증가
- DBMS에 대한 종속성이 줄어듦

<aside>
💡 **단, 완벽하게 ORM으로만 서비스를 구현하기는 어려움**

</aside>

> [ORM 정리](https://www.notion.so/ORM-2c95dc7f8e984d899f822a10c868b0f3)
> 

---

## 2. TypeORM

### 2.1. TypeORM이란

- Node.js 등과 같은 플랫폼에서 JavaScript, TypeScript와 함께 사용할 수 있는 ORM

### 2.2. TypeORM의 장점

- 타 ORM과 달리 액티브 레코드 패턴과 데이터 매퍼 패턴을 모두 지원
- 다양한 데이터 베이스를 지원 (MariaDB,NOSQL 등)

---

## 3. Prisma

### 3.1. Prisma란

- [기존 ORM과 근본적으로 다른 ORM, 기존 ORM이 겪는 많은 문제들을 겪지 않음](https://www.prisma.io/docs/concepts/overview/prisma-in-your-stack/is-prisma-an-orm)
- GraphQL 스키마를 기반으로 DB를 자동생성함
- 구성 요소
    - schema : model을 정의함
    - introspect : `npx prisma introspect`를 통해 기존의 DB 구조를 자동으로 schema로 불러오는 기능
    - migrate : DB를 변경하는 기능
    - client : 데이터에 맞춰 자동 생성되는 쿼리생성기, schema를 기반으로 DB에 요청
    - studio : GUI로 지원하는 DB 편집기

### 3.2. Prisma의 장점

- Prisma Studio라는 DB 접근 GUI를 제공함
- GraphQL의 장점
    - HTTP 요청 횟수를 줄일 수 있음
    - HTTP 응답 사이즈를 줄일 수 있음
    - API의 request/response에 비교적 덜 의존할 수 있음

> [참고1](https://ts2ree.tistory.com/155), [참고2](https://hahahoho5915.tistory.com/63)
> 

---

<aside>
💡 **배경 : 백엔드 프레임워크는 NestJS + express를 사용하기로 결정된 상태에서 ORM 사용에 대해 의논하였음**

</aside>

## 4. 고려사항

### 4.1. 속도

- Fluent API를 통해 Join을 할 경우 여러 쿼리로 분리되서 호출된다고 함
    - ex) member 테이블과 Team 테이블을 Join할 경우 총 2번의 질의가 실행됨
- 아래 출처에서 10000개의 데이터로 테스트를 진행한 것을 참고하였음
    - Prisma의 경우 180-240ms, TypeORM의 경우 90-120ms가 걸렸음
    - [출처](https://wwlee94.github.io/category/blog/performance-comparison-prisma-typeorm/)

### 4.2. 과도한 러닝커브 우려

- 제공하는 기능이 너무 많음
    - Prisma의 경우 확실하게 Prisma Studio와 같이 편리한 기능을 제공해주지만 그만큼 러닝커브가 증가한다고 생각하였음
    - ex) 별도의 Schema 정의어 존재 ⇒ Schema 정의어 학습
- 추가적으로 GraphQL 학습이 필요함
    - Prisma를 사용하기 위해선 GraphQL 역시 학습해야 한다는 부담감이 있었음
- **우리 팀원 중 Prisma와 GraphQL을 사용해본 팀원이 없었음**
    - TypeORM은 내가 지난 프로젝트에서 사용해본 경험이 있었음

### 4.3. 부가적인 이유

- 화이트보드의 객체(드로잉, 포스트잇, 도형 등)를 어떻게 저장할 것인지 확정되지 않았음
    - GraphQL을 사용하게 되면, File 전송과 같이 Text로는 처리하기 힘들 경우 직접 구현해야함
- GraphQL을 사용하면 고정된 요청과 응답만 필요할 때에는 query로 인해 요청의 크기가 Restful보다 커질 수 있음
- Prisma의 경우 DateTime의 TimeZone 옵션이 존재하지 않음 (별도 구현해야함)
    - [출처](https://blog.ewq.kr/39)
- TypeORM의 경우, NestJS의 Default ORM이기 때문에 보다 많은 Reference들이 존재함

### 4.4. 결론 : TypeORM을 선택

1. ‘부끄럼’이라는 프로젝트는 실시간 공유 편집 기능이 매우 중요하다. 그렇기 때문에 ‘반응 속도’가 중요한 고려사항 중 하나이다.
    - ERD 설계 상 Join이 빈번하게 일어날 것이고, 이를 고려한다면 Join을 테이블 하나 당 속도가 배로 늘어나는 Prisma 보다는 TypeORM이 우리 프로젝트에 적합할 것이라고 판단하였다.
2. 6주 간 진행하는 프로젝트에서 Prisma와 GraphQL을 학습하며 구현하는 것은 부담이 될 수 있다.
    - NestJS와 ORM 두 가지 모두 학습해야 하는 팀원들도 있었는데, TypeORM에 비해 러닝커브가 높다고 판단되는 Prisma와 GraphQL을 추가로 학습하며 프로젝트를 진행하는 것은 부담이 된다고 판단하였다.
3. **기타 부가적인 이유를 포함해서 고민한 결과 우리는 TypeORM을 사용하기로 결정하였다.**