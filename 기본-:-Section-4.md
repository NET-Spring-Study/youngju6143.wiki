### 스프링 컨테이너

```java
//스프링 컨테이너 생성
ApplicationContext applicationContext =
  new AnnotationConfigApplicationContext(AppConfig.class);
```

- `ApplicationContext` : 스프링 컨테이너

**<스프링 생성 과정>**
> 
1. **스프링 컨테이너 생성**
<img width="300" alt="스크린샷 2024-05-11 오후 5 11 25" src="https://github.com/NET-Spring-Study/youngju6143/assets/111039206/23d3eabf-2b84-4577-bf1a-5ceede05e1de">

```java
new AnnotationConfigApplicationContext(AppConfig.class);
```
- 스프링 컨테이너를 생성할 때는 구성 정보 지정

2. **스프링 빈 등록**
    
<img width="300" alt="스크린샷 2024-05-11 오후 5 20 34" src="https://github.com/NET-Spring-Study/youngju6143/assets/111039206/979caa44-58ab-4d38-9900-00a9f86e7e72">

- 스프링 컨테이너 : 파라미터로 넘어온 설정 클래스 정보를 사용해서 스프링 빈을 등록함
- 빈 이름은 메서드 이름 사용 or 직접 부여
    - `@Bean(name="memberService2")`

3. **스프링 빈 의존 관계 설정**
    
<img width="400" alt="스크린샷 2024-05-11 오후 5 21 30" src="https://github.com/NET-Spring-Study/youngju6143/assets/111039206/40f48a42-ff73-442a-b0fc-925dcf7f7448">

- 스프링 컨테이너 : 설정 정보를 참고해서 DI 수행

---

### **컨테이너에 등록된 모든 빈 조회**

- 모든 빈 출력
    
    ```java
    @Test
        @DisplayName("모든 빈 출력하기")
        void findAllBean() {
            String[] beanDefinitionNames = ac.getBeanDefinitionNames();
            // getBeanDefinitionNames : 스프링에 등록된 모든 빈 이름 출력
            for (String beanDefinitionName : beanDefinitionNames) {
                Object bean = ac.getBean(beanDefinitionName);
                System.out.println("name = " + beanDefinitionName + " object = " + bean);
            }
            // iter 치고 탭키 누르면 자동으로 반복문 만들어줌
        }
    ```
    
- 애플리케이션 빈 출력
    
    ```java
    @Test
        @DisplayName("애플리케이션 빈 출력하기")
        void findApplicationBean() {
            String[] beanDefinitionNames = ac.getBeanDefinitionNames();
            for (String beanDefinitionName : beanDefinitionNames) {
                BeanDefinition beanDefinition = ac.getBeanDefinition(beanDefinitionName);
                //getBeanDefinition : 빈에 대한 정보들
    
                if (beanDefinition.getRole() == BeanDefinition.ROLE_APPLICATION) {
                    // ROLE_APPLICATION : 직접 등록한 애플리케이션 빈
                    // ROLE_INFRASTRUCTURE : 스프링이 내부에서 사용하는 빈
                    Object bean = ac.getBean(beanDefinitionName);
                    System.out.println("name = " + beanDefinitionName + " object = " + bean);
                }
            }
            // iter 치고 탭키 누르면 자동으로 반복문 만들어줌
        }
    ```
    
<img width="400" alt="스크린샷 2024-05-11 오후 5 22 13" src="https://github.com/NET-Spring-Study/youngju6143/assets/111039206/c1991c7c-d9ae-40bf-9e4c-0a23d94d7592">


### 스프링 빈 조회 - 기본

- ac.getBean(빈이름, 타입)
- ac.getBean(타입)
- 조회 대상 스프링 빈이 없을 시 예외 발생
    - `NoSuchBeanDefinitionException: No bean named 'xxxxx' available`
- 구체 타입으로 조회하면 변경 시 유연성 떨어짐

> 이름으로 조회
> 

`MemberService memberService = ac.getBean("memberService", MemberService.class);`

> 타입으로 조회
> 

`MemberService memberService = ac.getBean(MemberService.class);`

> 구체 타입으로 조회
> 

`MemberServiceImpl memberService = ac.getBean("memberService", MemberServiceImpl.class);`

> 빈 이름이 없으면 에러 발생 → assertThrow로 예외 처리
> 

```java
assertThrows(NoSuchBeanDefinitionException.class,
    () -> ac.getBean("xxxxx", MemberService.class));
```

---

### 스프링 빈 조회 - 동일한 타입이 둘 이상

- 타입으로 조회 시 같은 타입의 스프링 빈이 둘 이상이면 오류 발생
- `ac.getBeansOfType()` 사용하면 해당 타입의 모든 빈 조회 가능
- 깃허브 코드 참고

### 스프링 빈 조회 - 상속 관계

- 부모 타입으로 조회하면, 자식 타입도 함께 조회 가능
- Object 타입 조회 → 모든 스프링 빈 조회
   
<img width="400" alt="스크린샷 2024-05-11 오후 5 23 32" src="https://github.com/NET-Spring-Study/youngju6143/assets/111039206/6456dd8d-098f-4321-a257-1abeb39cb68a">

- 1 : 1,2,3,4,5,6,7 (Object)
- 2 : 2,4,5
- 3: 3,6,7
- 4:4, 5:5, 6:6, 7:7

---

### BeanFactory와 ApplicationContext

<img width="100" alt="스크린샷 2024-05-11 오후 5 24 25" src="https://github.com/NET-Spring-Study/youngju6143/assets/111039206/73c3efe0-2eae-4654-866e-bd290d55e04d">

- **BeanFactory**
    - 스프링 컨테이너의 최상위 인터페이스다.
    - 스프링 빈을 관리하고 조회하는 역할 담당
        - `getBean()` 을 제공한다.
- **ApplicationContext**
    - BeanFactory 기능을 모두 상속받아서 제공한다.
    - + 부가 기능까지 제공한다
        - 메시지소스를 활용한 국제화 기능
        - 환경변수
        - 애플리케이션 이벤트
        - 편리한 리소스 조회
    - 보통 ApplicationContext만 사용함

### 스프링 빈 설정 메타 정보 - BeanDefinition

- 역할과 구현을 개념적으로 나눈 것
    - XML or Java 코드를 읽어 BeanDefinition을 만들면 됨
    - 스프링 컨테이너는 자바 코드인지, XML인지 몰라도 됨, 오직 BeanDefinition만 알면 됨!
- `BeanDefinition` : 빈 설정 메타 정보
    - @Bean 당 각각 하나씩 메타 정보 생성
- 스프링 컨테이너 : 이 메타 정보를 기반으로 스프링 빈 생성

---

<img width="400" alt="스크린샷 2024-05-11 오후 5 25 17" src="https://github.com/NET-Spring-Study/youngju6143/assets/111039206/ed7214f3-878e-49f7-8e01-19c751e157b2">

- `AnnotationConfigApplicationContext`  : `AppConfig.class`를 읽고 `BeanDefinition` 생성
- `GenericXmlApplicationContext`: `appConfig.xml`설정 정보를 읽고 `BeanDefinition` 생성
- 새로운 형식의 설정 정보가 추가되면, `XxxBeanDefinitionReader`를 만들어서 `BeanDefinition`생성

```jsx
public class BeanDefinitionTest {
    AnnotationConfigApplicationContext ac = new AnnotationConfigApplicationContext(AppConfig.class);
//    GenericXmlApplicationContext ac = new GenericXmlApplicationContext("appConfig.xml");
    // ApplicationContext 사용하면 getBeanDefinition 사용 못 함
    @Test
    @DisplayName("빈 설정 메타정보 확인")
    void findApplicationBean() {
        String[] beanDefinitionNames = ac.getBeanDefinitionNames(); // 빈 이름들 꺼냄
        for (String beanDefinitionName : beanDefinitionNames) {
            BeanDefinition beanDefinition = ac.getBeanDefinition(beanDefinitionName); // 빈들의 정보 꺼냄

            if (beanDefinition.getRole() == BeanDefinition.ROLE_APPLICATION) {
                System.out.println("beanDefinitionName = " + beanDefinitionName + " beanDefinition = " + beanDefinition);
            }
        }
    }
}
```

**<BeanDefinition 정보>**

- factoryBeanName : 팩토리 역할의 빈을 사용할 경우의 이름 ex) appConfig
- factoryMethodName : 빈을 생성할 팩토리 메서드 지정 ex) memberService
- factoryBean이 factoryMethod를 통해서 생성됨