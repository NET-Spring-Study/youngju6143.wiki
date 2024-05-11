## Section 5

### 웹 애플리케이션과 싱글톤

- 대부분의 스프링 애플리케이션 : 웹
- 웹은 계속 요청 → 계속 객체를 생성해야함 : 문제점
- 스프링 없는 순수한 DI 컨테이너(AppConfig) : 요청할 때마다 객체가 생성됨 <br>
    → 해결 : 객체가 딱 1개만 생성, 공유하도록 설계하면 됨 → **싱글톤 패턴**
    
---

### 싱글톤 패턴

- 클래스의 인스턴스가 딱 1개만 생성되는 것을 보장하는 디자인 패턴 <br>
→ 그 이상의 인스턴스가 생성되면 안됨 <br>
→ private 생성자 사용

```java
public class SingletonService {
		// 객체 한 개만 생성
    private static final SingletonService instance = new SingletonService();

    // 객체 생성 -> 인스턴스 참조 영역에 넣음
    public static SingletonService getInstance() {
        return instance;
    }

    // 외부에서 new로 객체 생성하는 거 막음
    private SingletonService() {

    }
    public void logic() {
        System.out.println("싱클톤 객체 로직 호출");
    }
}
```

**<문제점>**

- 싱글톤 패턴을 구현하는 코드 자체가 많이 들어간다
- 클라이언트가 구체 클래스에 의존한다 → DIP 위반 <br>
    → OCP 또한 위반할 가능성 O
- 테스트하기 어렵다
- 내부 속성을 변경하거나 초기화 하기 어렵다
- private 생성자로 자식 클래스를 만들기 어렵다
- 유연성이 떨어진다

⇒ 이를 해결하기 위해 싱글톤 컨테이너 등장

---

### 싱글톤 컨테이너

- 스프링 컨테이너는 싱글톤 패턴을 적용하지 않아도, 객체 인스턴스를 싱글톤으로 관리
- 스프링 컨테이너가 싱글톤 컨테이너 역할을 함
- 싱글톤 객체를 생성하고 관리하는 기능 - **싱글톤 레지스트리** <br>
    ⇒ 싱글톤 패턴의 모든 단점 해결 & 객체를 싱글톤으로 유지할 수 있음
    
<img width="400" alt="스크린샷 2024-05-11 오후 5 27 31" src="https://github.com/NET-Spring-Study/youngju6143/assets/111039206/82b9f39b-3e69-4482-9794-ae49dcf5407e">

- 이미 만들어진 객체를 공유해서 효율적으로 재사용 가능

---

### 싱글톤 방식의 주의점 ★★★

- 클라이언트가 하나의 같은 객체 인스턴스를 공유 → 상태를 stateful하게 설계하면 안됨
- → stateless로 설계
    - 클라이언트에 의존적인 필드 없어야 함
    - 클라이언트가 값을 변경할 수 있는 필드가 있으면 안도미
- 가급적 읽기만 가능
- 필드 대신에 자바에서 공유되지 않는, 지역변수, 파라미터, ThreadLocal 등을 사용해야 함

> StatefulServiceTest
> 

```java
StatefulService statefulService1 = ac.getBean(StatefulService.class);
StatefulService statefulService2 = ac.getBean(StatefulService.class);

statefulService1.order("userA", 10000); // ThreadA : A사용자 : 10000원 주문
statefulService2.order("userB", 20000); // ThreadB : B사용자 : 20000원 주문

int price = statefulService1.getPrice(); // 기댓값 : 10000원
System.out.println(price); // 20000원이 출력됨

Assertions.assertThat(statefulService1.getPrice()).isEqualTo(20000);
```

- StatefulService의 price 필드는 공유되는 필드( ∵ 싱글톤), 특정 클라이언트가 값 변경
    
    → 10000원에서 20000원으로 바뀌게 됨
    

**⇒ 반드시 stateless로 설계해야 함  : 정말 중요!! 꼭 한 번씩은 실수 발생함!**

---

### @Configuration**과 싱글톤**

- AppConfig에서
    - memberService → new MemoryMemberRepository
    - orderService → new MemoryMemberRepository

```java
MemberServiceImpl memberService = ac.getBean("memberService", MemberServiceImpl.class);
OrderServiceImpl orderService = ac.getBean("orderService", OrderServiceImpl.class); // impl로 꺼내야 테스트로 만들어놓은 get 사용 가능
MemberRepository memberRepository = ac.getBean("memberRepository", MemberRepository.class);

MemberRepository memberRepository1 = memberService.getMemberRepository();
MemberRepository memberRepository2 = memberService.getMemberRepository();

System.out.println("memberService -> memberRepository = " + memberRepository1);
System.out.println("orderService -> memberRepository = " + memberRepository2);
System.out.println("memberRepository = " + memberRepository);
// => 3개 다 똑같은 인스턴스를 가짐

```

```java
@Test
    void configurationDeep() {
        ApplicationContext ac = new AnnotationConfigApplicationContext(AppConfig.class);
        AppConfig bean = ac.getBean(AppConfig.class);

        System.out.println("bean = " + bean.getClass());
        // bean = class hello.core.AppConfig$$SpringCGLIB$$0
    }
```

순수한 클래스면`class hello.core.AppConfig` 라고만 출력되어야 함

실제로는 `class hello.core.AppConfig$$SpringCGLIB$$0` 로 출력됨

<img width="400" alt="스크린샷 2024-05-11 오후 5 29 22" src="https://github.com/NET-Spring-Study/youngju6143/assets/111039206/436334f3-169d-497c-8ef2-d38ec48e6696">



- CGLIB이라는 바이트코드 조작 라이브러리를 상속받아 다른 클래스를 만듦
- 이 클래스를 스프링 빈으로 등록함 → `AppConfig$$SpringCGLIB$$0`

⇒ 이것이 싱글톤을 보장하게 함

> AppConfig@CGLIB 예상 코드
> 

```java
@Bean
 public MemberRepository memberRepository() {
	if (memoryMemberRepository가 이미 스프링 컨테이너에 등록되어 있으면?) { 
		return 스프링 컨테이너에서 찾아서 반환;
	} else { //스프링 컨테이너에 없으면
		기존 로직을 호출해서 MemoryMemberRepository를 생성하고 스프링 컨테이너에 등록 
		return 반환
	}
}
```

**<`@Configuration` 을 적용하지 않고, `@Bean`만 적용하면 어떻게 될까?>** <br>
⇒ 순수한 AppConfig로 스프링 빈에 등록됨

→ 하지만 다른 싱글톤이 깨짐

`call AppConfig.memberService`

`call AppConfig.memberRepository` // @Bean에 의해 스프링 컨테이너에 등록

`call AppConfig.orderService`

`call AppConfig.memberRepository` // memberRepository를 호출

`call AppConfig.memberRepository` // memberRepository를 호출