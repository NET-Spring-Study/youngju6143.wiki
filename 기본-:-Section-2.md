# Section 2

### 회원 도메인 설계
<img width="400" alt="스크린샷 2024-05-06 오후 5 46 33" src="https://github.com/NET-Spring-Study/youngju6143/assets/111039206/ed962d18-c3f7-4559-b0eb-0522ebee26fa">


기존 설계의 문제점
- 의존관계가 인터페이스뿐만 아니라 구현까지 모두 의존하는 문제점 존재
`private final MemberRepository memberRepository = new MemoryMemberRepository();`

### 주문 도메인 설계
<img width="400" alt="스크린샷 2024-05-06 오후 5 46 46" src="https://github.com/NET-Spring-Study/youngju6143/assets/111039206/3caf6c66-de0f-4ddc-9da2-56aa716f162c">

1. **주문 생성 :** 클라이언트는 주문 서비스에 주문 생성을 요청한다.
2. **회원 조회 :**  할인을 위해서는 회원 등급이 필요하다. 그래서 주문 서비스는 회원 저장소에서 회원을 조회한다.
3. **할인 적용 :** 주문 서비스는 회원 등급에 따른 할인 여부를 할인 정책에 위임한다.
4. **주문 결과 반환 :** 주문 서비스는 할인 결과를 포함한 주문 결과를 반환한다.