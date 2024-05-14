## Section 8 : 빈 생명주기 콜백

### **빈 생명주기 콜백 시작**

스프링 빈은 간단하게 다음과 같은 라이프 사이클을 가짐

**객체 생성 → 의존관계 주입**

- 스프링 빈 : 객체 생성, 의존관계 주입이 다 끝난 다음에야 필요한 데이터를 사용할 수 있는 준비가 완료됨
→ 초기화 작업 : 의존관계 주입 완료된 후 호출
- 의존관계 주입 완료됐는지 아는 방법
    
    : 스프링 빈에게 콜백 메서드를 통해서 초기화 시점을 알려주는 다양한 기능 제공
    **→ 스프링 컨테이너가 종료되기 직전에 소멸 콜백 줌**
    
- **스프링 빈의 이벤트 라이프사이클**
**스프링 컨테이너 생성 → 스프링 빈 생성 → 의존관계 주입 → 초기화 콜백 → 사용 → 소멸 전 콜백**
    - **초기화 콜백** : 빈이 생성되고, 빈의 의존관계 주입이 완료된 후 호출
    **소멸전 콜백** : 빈이 소멸되기 직전에 호출
- 생명주기 콜백 지원 방법 3가지
    - 인터페이스(InitializingBean, DisposableBean)
    - 설정 정보에 초기화 메서드, 종료 메서드 지정
    - @PostConstruct, @PreDestroy 애노테이션 지원

---

### **인터페이스** InitializingBean, DisposableBean

- `InitializingBean` : afterPropertiesSet()로 초기화 지원
- `DisposableBean` : destroy()로 소멸 지원

```java
public class NetworkClient implements InitializingBean, DisposableBean {

    private String url;

    public NetworkClient() {
        System.out.println("생성자 호출, url = " + url);
    }

    public void setUrl(String url) {
        this.url = url;
    }

    //서비스 시작 시 호출
    public void connect() {
        System.out.println("connect : " + url);
    }

    public void call(String message) {
        System.out.println("call : " + url + " message = " + message);
    }

    public void disconnect() {
        System.out.println("close : " + url);
    }

    @Override
    public void afterPropertiesSet() throws Exception {
        connect();
        call("초기화 연결 메시지");
    }
//    connect : http://hello-spring.dev
//    call : http://hello-spring.dev message = 초기화 연결 메시지

    @Override
    public void destroy() throws Exception {
        disconnect();
    }
    // close : http://hello-spring.dev
}
```

- **단점**
    - 해당 코드가 스프링 전용 인터페이스에 의존
    - 초기화, 소멸 메서드의 이름 변경 불가능
    - 내가 코드를 고칠 수 없는 외부 라이브러리에 적용 불가능

근데 옛날에 나온 거고, 지금 더 나은 방법이 있어서 이거 잘 안 씀

---

### **빈 등록 초기화**, **소멸 메서드 지정**

```java
@Configuration
static class LifeCycleConfig {
    @Bean(initMethod = "init", destroyMethod = "close")
    public NetworkClient networkClient() {
        NetworkClient networkClient = new NetworkClient();
        networkClient.setUrl("http://hello-spring.dev");
        return networkClient;
    }
}
```

- **특징**
    - 메서드 이름 자유롭게 부여 가능
    - 스프링 빈이 스프링 코드에 의존 X
    - 코드가 아니라 설정 정보를 사용하기 때문에 코드를 고칠 수 없는 외부 라이브러리에도 초기화, 종료 메서드 적용 가능 ← 완전 큰 장점

---

### **애노테이션** @PostConstruct, @PreDestroy

이 방법을 사용하면 됨

```java
@PostConstruct
public void init() throws Exception {
    connect();
    call("초기화 연결 메시지");
}

@PreDestroy
public void close() throws Exception {
    disconnect();
}
```

- **`@PostConstruct`, `@PreDestroy` 애노테이션 특징**
    - 최신 스프링에서 가장 권장하는 방법
    - 애노테이션 하나만 붙이면 되므로 매우 편리함
    - 패키지 : `javax.annotation.PostConstruct,` 스프링에 종속적인 기술이 아니라 JSR-250라는 자바 표준임
    ⇒ 스프링이 아닌 다른 컨테이너에서도 동작 가능
    - 컴포넌트 스캔과 잘 어울림
    - 유일한 단점 : 외부 라이브러리에는 적용 X, 외부 라이브러리를 초기화, 종료 해야 하면 @Bean의 기능을 사용해야 함