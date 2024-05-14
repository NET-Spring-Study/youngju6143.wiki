## Section 7 : 의존관계 자동 주입

### 의존관계 자동 주입

- 스프링 컨테이너가 관리하는 스프링 빈이어야만 의존관계 자동 주입 가능
- 의존관계 주입 종류
    - 생성자 주입
    - 수정자 주입 (setter 주입)
    - 필드 주입
    - 일반 메서드 주입

**<생성자 주입>**

- 특징
    - 생성자 호출시점에 딱 1번만 호출되는 것이다
    - **불변, 필수** 의존관계에 사용

```java
//final : 값이 무조건 있어야 함, null XXX -
private final MemberRepository memberRepository;
private final DiscountPolicy discountPolicy;

@Autowired // 생성자가 딱 하나만 있다면 생략해도 DI 가능
public OrderServiceImpl(MemberRepository memberRepository, DiscountPolicy discountPolicy) {
    this.memberRepository = memberRepository;
    this.discountPolicy = discountPolicy;
}
```

**<수정자 주입>**

: setter라 불리는 필드의 값을 변경하는 수정자 메서드를 통해 의존관계를 주입

- 특징
    - 선택, 변경 가능성이 있는 의존관계에 사용
    - 생성자 주입이 먼저 발생 → setter 주입 발생

```java
// setter 주입 사용할 때는 final 빼야 함!
private MemberRepository memberRepository;

@Autowired
public void setMemberRepository(MemberRepository memberRepository) {
    this.memberRepository = memberRepository;
}
```

**<필드 주입>**

: 필드에 바로 주입하는 방법

- 특징
    - 코드가 간결하지만 외부에서 변경 불가능 → 테스트 힘듦
    - DI 프레임워크가 없으면 아무것도 할 수 없음
- 웬만해선 사용하지 않는 것이 좋음 (권장하지 않음)
- 사용해도 되는 곳
    - 애플리케이션의 실제 코드와 관계 없는 테스트 코드
    - 스프링 설정을 목적으로 하는 @Configuration 같은 곳

```java
@Autowired
private MemberRepository memberRepository;

@Autowired
private DiscountPolicy discountPolicy;
```

**<일반 메서드 주입>**

: 일반 메서드를 통해서 주입

- 특징
    - 한 번에 여러 필드를 주입받을 수 있음
    - 일반적으로 잘 사용하지는 않음

---

### **옵션 처리**

주입할 스프링 빈이 없어도 동작해야 할 때가 있음

@Autowired만 사용하면 required 옵션의 기본값이 true로 되어 있어서 자동 주입 대상이 없으면 오류 발생

옵션 처리 방법

- `@Autowired(required=false)` : 자동 주입할 대상이 없으면 수정자 메서드 자체가 호출 안됨
- `org.springframework.lang.@Nullable` : 자동 주입할 대상이 없으면 null 입력됨
- `Optional<>`: 자동 주입할 대상이 없으면 `Optional.empty` 입력됨

```java
@Autowired(required = false)
public void setNoBean1(Member noBean1) {
    System.out.println("noBean1 = " + noBean1);
} // 호출 자체가 안됨
@Autowired
public void setNoBean2(@Nullable Member noBean2) {
    System.out.println("noBean2 = " + noBean2);
} // noBean2 = null
@Autowired
public void setNoBean3(Optional<Member> noBean3) {
    System.out.println("noBean3 = " + noBean3);
} // noBean3 = Optional.empty
```

---

### 생성자 주입을 선택해야 하는 이유

- **불변**
    - 대부분의 의존관계 주입은 변경할 일이 없음
    - 수정자 주입은 변경 가능 - 누군가 실수로 변경할 수도 있음
    - 생성자 주입은 객체 생성 시 딱 1번만 호출되므로 불변하게 설계 가능
- **누락**
    - 주입 데이터를 누락했을 때 컴파일 오류 발생
    - IDE에서 바로 어떤 값을 필수로 주입해야 하는지 알 수 있음
- **final 키워드**
    - 필드에 final 키워드 사용 가능
        
        → 생성자에서 혹시라도 값이 설정되지 않는 오류를 컴파일 시점에 막아줌
        

**⇒ 항상 생성자 주입을 사용하고, 옵션이 필요할 때는 수정자 주입을 사용하자!**

---

### 롬복과 최신 트렌드

- 개발할 때, 대부분이 불변이고 final 키워드 사용
    
    → 생성자도 만들어야 하고, 주입받은 값을 대입하는 코드도 만들어야 함
    
- 필드 주입처럼 좀 편리하게 사용하는 방법 없을까 ?

롬복

- 롬복 라이브러리의 `@RequiredArgsConstructor` 기능 : final이 붙은 필드를 모아서 생성자를 자동으로 만들어줌
- `@Getter`, `@Setter` 지원해줌

```java
@RequiredArgsConstructor
public class OrderServiceImpl implements OrderService {

private final MemberRepository memberRepository;
private final DiscountPolicy discountPolicy;

```

생성자 따로 생성 필요 X

![이거 해야 롬복 사용 가능](https://prod-files-secure.s3.us-west-2.amazonaws.com/9b1af274-6edf-4f5c-b4c9-d8db23308ba6/7528aa71-e5c6-4b05-9406-0af0ab8079bf/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2024-05-12_%E1%84%8B%E1%85%A9%E1%84%8C%E1%85%A5%E1%86%AB_2.41.33.png)

이거 해야 롬복 사용 가능

---

### 조회 빈이 2개 이상 - 문제 발생

@Autowired는 타입을 조회함

`DiscountPolicy` 의 하위 타입인 `FixDiscountPolicy` , `RateDiscountPolicy` 둘다 스프링 빈으로 선언하고, 의존관계 자동주입을 실행하면 오류 발생

이름만 다르고, 완전히 똑같은 타입의 스프링 빈이 2개 있을 때 해결 불가능

→ 해결 방법은 아래에!

---

### @Autowired 필드 명, @Qualifier, @Primary

조회 대상 빈이 2개 이상일 때 해결 방법

- @Autowired 필드명 매칭
- @Qualifier → @Qualifier끼리 매칭 → 빈 이름 매칭
- @Primary 사용

**<@Autowired 필드명 매칭>**

`@Autowired` 는 타입 매칭을 시도하고, 이때 여러 빈이 있으면 필드 이름, 파라미터 이름으로 빈 이름을 추가 매칭
**기존 코드**

```java
 @Autowired
 private DiscountPolicy discountPolicy
```

- **필드 명을 빈 이름으로 변경**

```java
 @Autowired
 private DiscountPolicy rateDiscountPolicy
```

필드 명이 `rateDiscountPolicy`이므로 정상 주입된다.
**필드 명 매칭은 먼저 타입 매칭을 시도하고 그 결과에 여러 빈이 있을 때 추가로 동작하는 기능**

**<@Qualifier → @Qualifier끼리 매칭 → 빈 이름 매칭>**

@Qualifier` 는 추가 구분자를 붙여주는 방법, 주입시 추가적인 방법을 제공하는 것이지 빈 이름을 변경하는 것은 아님

> 빈 등록
> 

```java
@Component
@Qualifier("mainDiscountPolicy") // @Qualifier 붙여줌
public class RateDiscountPolicy implements DiscountPolicy {}
```

> 생성자 주입
> 

```java
@Autowired
public OrderServiceImpl(MemberRepository memberRepository, @Qualifier("mainDiscountPolicy") DiscountPolicy discountPolicy) {
	this.memberRepository = memberRepository;
  this.discountPolicy = discountPolicy;
}
```

- `@Qualifier` 로 주입할 때 `@Qualifier("mainDiscountPolicy")` 를 못찾으면, mainDiscountPolicy라는 이름의 스프링 빈을 추가로 찾음

 

**<@Primary 사용>**

`@Primary`는 우선순위를 정하는 방법, @Autowired 시에 여러 빈이 매칭되면 `@Primary` 가 우선권을 가진다.

```java
@Component
@Primary // RateDiscountPolicy가 우선순위를 가짐
public class RateDiscountPolicy implements DiscountPolicy {}

@Component
public class FixDiscountPolicy implements DiscountPolicy {}
```

**<@Primary, @Qualifier 활용 우선순위>**
`@Primary` 는 기본값 처럼 동작하는 것이고, `@Qualifier`는 매우 상세하게 동작한다. 스프링은 자동보다는 수동이, 넒은 범위의 선택권 보다는 좁은 범위의 선택권이 우선 순위가 높다. 따라서 `@Qualifier`가 우선권이 높다.

---

### 애노테이션 직접 만들기

```java
@Target({ElementType.FIELD, ElementType.METHOD, ElementType.PARAMETER,
ElementType.TYPE, ElementType.ANNOTATION_TYPE})
@Retention(RetentionPolicy.RUNTIME)
@Documented
@Qualifier("mainDiscountPolicy")
public @interface MainDiscountPolicy {}
```

```java
@Component
@MainDiscountPolicy
public class RateDiscountPolicy implements DiscountPolicy {}
```

```java
// 생성자 자동 주입
@Autowired
public OrderServiceImpl(MemberRepository memberRepository,@MainDiscountPolicy DiscountPolicy discountPolicy) {
	this.memberRepository = memberRepository;
  this.discountPolicy = discountPolicy;
}
```

---

### **조회한 빈이 모두 필요할 때**, List, Map

- 실습 코드 참고

---

### **자동**, **수동의 올바른 실무 운영 기준**

- **자동 기능을 기본으로 사용하는 것이 좋음!!**
    - 스프링은 @Component뿐만 아니라 @Controller, @Service, @Repository 처럼 계층에 맞추어 일반적인 애플리케이션 로직을 자동으로 스캔할 수 있도록 지원함
    - 자동 빈 등록을 사용해도 OCP, DIP 지킬 수 있음
    - 관리할 빈이 많아 설정 정보가 커지면 설정 정보 관리하는 것 자체가 부담됨
- **수동 빈 등록을 사용하는 경우**
    1. **기술 지원 로직**
    - 애플리케이션의 로직
        - 업무 로직 빈 : 웹을 지원하는 컨트롤러, 핵심 비즈니스 로직이 있는 서비스, 데이터 계층의 로직을 처리하는 리포지토리등이 모두 업무 로직이다.
        - 기술 로직 빈 : 기술적인 문제나 공통 관심사(AOP)를 처리할 때 주로 사용된다.
    - 기술 지원 로직은 수가 매우 적고, 애플리케이션 전반에 걸쳐서 광범위하게 영향을 미침. 또한 적용이 잘 되고 있는지 아닌지 조차 파악하기 어려운 경우가 많으므로, 기술 지원 로직들은 가급적 수동 빈 등록을 사용해서 명확하게 드러내는 것이 좋음
    1. **비즈니스 로직 중에서 다형성을 적극 활용할 때**
        
        의존관계 자동 주입 - 조회한 빈이 모두 필요할 때, List, Map을 다시 보자.
        
        `DiscountService` 가 의존관계 자동 주입으로 `Map<String, DiscountPolicy>` 에 주입을 받는 상황을 생각해보자. 여기에 어떤 빈들이 주입될 지, 각 빈들의 이름은 무엇일지 코드만 보고 한번에 쉽게 파악할 수 있을까? 내가 개발했으니 크게 관계가 없지만, **만약 이 코드를 다른 개발자가 개발해서 나에게 준 것이라면 어떨까?**
        자동 등록을 사용하고 있기 때문에 파악하려면 여러 코드를 찾아봐야 한다.
        
        이런 경우 수동 빈으로 등록 or 자동일 땐 특정 패키지에 묶어두는 것이 좋음!