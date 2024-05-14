## Section 9 : 빈 스코프

### 빈 스코프란?

**스코프** ? 빈이 존재할 수 있는 범위

- 스프링이 지원하는 스코프
    - **싱글톤** : 기본 스코프, 스프링 컨테이너의 시작과 종료까지 유지
    - **프로토타입** : 프로토타입 빈의 생성과 의존관계 주입까지만 관여
    - **웹 관련 스코프**
        - request ****: 웹 요청이 들어오고 나갈때 까지 유지되는 스코프
        session ****: 웹 세션이 생성되고 종료될 때 까지 유지되는 스코프
        application ****: 웹의 서블릿 컨텍스트와 같은 범위로 유지되는 스코프

> 컴포넌트 스캔 자동 등록
> 

```java
@Scope("prototype")
@Component
public class HelloBean {}
```

> 수동 등록
> 

```java
@Scope("prototype")
@Bean
PrototypeBean HelloBean() {
 return new HelloBean();
}
```

---

### 프로토타입 스코프

프로토타입 스코프를 스프링 컨테이너에 조회하면 스프링 컨테이너는 항상 새로운 인스턴스 생성해서 반환

↔ 싱글톤 스코프 : 항상 같은 인스턴스의 스프링 빈 반환

![스크린샷 2024-05-14 오전 2.40.09.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/9b1af274-6edf-4f5c-b4c9-d8db23308ba6/a0260d8a-92a9-4415-b894-6f491ab7f7d8/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2024-05-14_%E1%84%8B%E1%85%A9%E1%84%8C%E1%85%A5%E1%86%AB_2.40.09.png)

![스크린샷 2024-05-14 오전 2.40.20.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/9b1af274-6edf-4f5c-b4c9-d8db23308ba6/80358fe9-9867-4907-b2a3-7a01803cc0b7/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2024-05-14_%E1%84%8B%E1%85%A9%E1%84%8C%E1%85%A5%E1%86%AB_2.40.20.png)

- **스프링 컨테이너는 프로토타입 빈을 생성하고, 의존관계 주입, 초기화까지만 처리**
→ 프로토타입 빈을 관리할 책임은 프로토타입 빈을 받은 클라이언트에 있음

> singleton
> 

```java
public class SingletonTest {

  @Test
  void singletonBeanFind() {
    AnnotationConfigApplicationContext ac = new AnnotationConfigApplicationContext(SingletonBean.class);

    SingletonBean singletonBean1 = ac.getBean(SingletonBean.class);
    SingletonBean singletonBean2= ac.getBean(SingletonBean.class);
    System.out.println("singletonBean1 = " + singletonBean1);
    System.out.println("singletonBean2 = " + singletonBean2);
    assertThat(singletonBean1).isSameAs(singletonBean2);

    ac.close();
  }
// SingletonBean.init
// singletonBean1 = hello.core.scope.SingletonTest$SingletonBean@7e094740
// singletonBean2 = hello.core.scope.SingletonTest$SingletonBean@7e094740
// SingletonBean.destroy

  @Scope("singleton")
  static class SingletonBean {
    @PostConstruct
    public void init() {
        System.out.println("SingletonBean.init");
    }
    @PreDestroy
    public void destroy() {
        System.out.println("SingletonBean.destroy");
    }
  }
}
```

- 초기화 메서드 호출 → 같은 인스턴스 빈 조회 → 종료 메서드 호출

> prototype
> 

```java
@Test
void prototypeBeanFind() {
    AnnotationConfigApplicationContext ac = new AnnotationConfigApplicationContext(PrototypeBean.class);

    System.out.println("find prototypeBean1");
    PrototypeTest.PrototypeBean prototypeBean1 = ac.getBean(PrototypeBean.class);
    System.out.println("find prototypeBean2");
    PrototypeTest.PrototypeBean prototypeBean2= ac.getBean(PrototypeBean.class);

    System.out.println("prototypeBean1 = " + prototypeBean1);
    System.out.println("prototypeBean2 = " + prototypeBean2);
    assertThat(prototypeBean1).isNotSameAs(prototypeBean2);

    ac.close();
}
//    find prototypeBean1
//    PrototypeBean.init
//    find prototypeBean2
//    PrototypeBean.init
//    prototypeBean1 = hello.core.scope.PrototypeTest$PrototypeBean@7e094740
//    prototypeBean2 = hello.core.scope.PrototypeTest$PrototypeBean@7a11c4c7
```

- 스프링 컨테이너에서 빈을 조회할 때 빈 생성됨 & 초기화 메서드도 실행됨
↔ 싱글톤 빈 : 생성 시점에 초기화 메서드가 실행
- 초기화 메서드 2번 나타남 (호출될 때마다 객체 생성)
- 종료 메서드 실행 X

---

### **프로토타입 스코프** - **싱글톤 빈과 함께 사용시 문제점**

![스크린샷 2024-05-14 오전 3.47.48.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/9b1af274-6edf-4f5c-b4c9-d8db23308ba6/c7b99325-1806-4972-8755-c2cbd53bf1c4/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2024-05-14_%E1%84%8B%E1%85%A9%E1%84%8C%E1%85%A5%E1%86%AB_3.47.48.png)

![스크린샷 2024-05-14 오전 3.47.55.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/9b1af274-6edf-4f5c-b4c9-d8db23308ba6/003a3732-2590-4815-b669-6b8c618240f6/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2024-05-14_%E1%84%8B%E1%85%A9%E1%84%8C%E1%85%A5%E1%86%AB_3.47.55.png)

![스크린샷 2024-05-14 오전 3.50.59.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/9b1af274-6edf-4f5c-b4c9-d8db23308ba6/a9aeef99-038c-4811-b182-767974c45c5c/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2024-05-14_%E1%84%8B%E1%85%A9%E1%84%8C%E1%85%A5%E1%86%AB_3.50.59.png)

1. ClientBean : 의존관계 자동 주입 사용, 주입 시점에 스프링 컨테이너에 프로토타입 빈 요청
2. 스프링 컨테이너 : 프로토타입 빈 생성해서 ClientBean에 반환, 프로토타입 빈의 count 필드 값 = 0
- 클라이언트 A : ClientBean을 스프링 컨테이너에 요청해서 받음
싱글톤이므로 항상 같은 ClientBean이 반환됨
1. 클라이언트 A : ClientBean.logic() 호출
2. clientBean : 프로토타입 빈의 addCount 호출하여 count 증가시킴
프로토타입 빈의 count 필드값 = 1
3. 클라이언트 B : ClientBean.logic() 호출 
4. clientBean : 프로토타입 빈의 addCount 호출하여 count 증가시킴
프로토타입 빈의 count 필드값 = 2 
    
    **ClientBean이 내부에 가지고 있는 프로토타입 빈은 이미 과거에 주입이 끝난 빈, 주입 받는 시점에 새로운 프로토타입 빈이 생성되는 거지, 사용할 때마다 새로 생성되는 것이 아님!**