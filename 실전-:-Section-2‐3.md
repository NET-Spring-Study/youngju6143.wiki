## Section 2

> 기능
> 
- 회원 기능
    - 회원 등록
    - 회원 조회
- 상품 기능
    - 상품 등록
    - 상품 수정
    - 상품 조회
- 주문 기능
    - 상품 주문
    - 주문 내역 조회
    - 주문 취소
- 기타 요구사항
    - 상품은 재고 관리가 필요하다.
    - 상품의 종류는 도서, 음반, 영화가 있다.
    - 상품을 카테고리로 구분할 수 있다.
    - 상품 주문시 배송 정보를 입력할 수 있다.

> 회원 엔티티 분석
> 

![스크린샷 2024-05-19 오후 10.51.04.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/9b1af274-6edf-4f5c-b4c9-d8db23308ba6/88f90593-3d83-4001-b92f-93880f42a1fa/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2024-05-19_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_10.51.04.png)

- **회원(Member) :** 이름, 임베디드 타입인 주소(Address), 주문(orders) 리스트를 가진다.
- **주문(Order) :** 한 번 주문시 여러 상품을 주문할 수 있으므로 주문과 주문상품(OrderItem)은 일대다 관계다. 주문은 **상품을 주문한 회원과 배송 정보, 주문 날짜, 주문 상태(**status)를 가지고 있다. 주문 상태는 열거형을 사용했는데 주문(ORDER), 취소(CANCEL)을 표현할 수 있다.
- **주문상품(OrderItem) :** 주문한 상품 정보와 주문 금액(orderPrice), 주문 수량(count) 정보를 가지고 있다. (보통 OrderLine , LineItem으로 많이 표현한다.)
- **상품(Item)** : 이름, 가격, 재고수량(stockQuantity)을 가지고 있다. 상품을 주문하면 재고수량이 줄어든다. 상품의 종류로는 도서, 음반, 영화가 있는데 각각은 사용하는 속성이 조금씩 다르다.
- **배송(Delivery)** : 주문시 하나의 배송 정보를 생성한다. 주문과 배송은 일대일 관계다.
- **카테고리(Category) :** 상품과 다대다 관계를 맺는다. parent, child로 부모, 자식 카테고리를 연결한다.
- **주소(Address)** : 값 타입(임베디드 타입)이다. 회원과 배송(Delivery)에서 사용한다.

> 회원 테이블 분석
> 

![스크린샷 2024-05-19 오후 11.00.11.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/9b1af274-6edf-4f5c-b4c9-d8db23308ba6/b68e4131-f962-4a71-b9f2-be1a467efd8a/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2024-05-19_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_11.00.11.png)

- **MEMBER** : 회원 엔티티의 `Address` 임베디드 타입 정보가 회원 테이블에 그대로 들어갔다. 이것은 DELIVERY 테이블도 마찬가지다.
- **ITEM** : 앨범, 도서, 영화 타입을 통합해서 하나의 테이블로 만들었다. DTYPE 컬럼으로 타입을 구분한다.
- **연관관계 매핑 분석**
    - **회원과 주문 :** 일대다 , 다대일의 양방향 관계다. 따라서 연관관계의 주인을 정해야 하는데, 외래 키가 있는 주문을 연관 관계의 주인으로 정하는 것이 좋다. 그러므로 `Order.member` 를 `ORDERS.MEMBER_ID` 외래 키와 매핑한다.
    - **주문상품과 주문 :** 다대일 양방향 관계다. 외래 키가 주문상품에 있으므로 주문상품이 연관관계의 주인이다. 그러므로 `OrderItem.order`를 `ORDER_ITEM.ORDER_ID`외래 키와 매핑한다.
    - **주문상품과 상품 :** 다대일 단방향 관계다. `OrderItem.item` 을 `ORDER_ITEM.ITEM_ID` 외래 키와 매핑한다.
    **주문과 배송 :** 일대일 양방향 관계다. `Order.delivery` 를 `ORDERS.DELIVERY_ID` 외래 키와 매핑한다.
    - **카테고리와 상품 :**  `@ManyToMany` 를 사용해서 매핑한다.

---

### 엔티티 클래스 개발

> 테이블 애노테이션
> 
- `@Column(name = "category_id")` 
: 컬럼을 매핑함
    - name : 매핑할 테이블의 컬럼 이름을 지정
- `@JoinTable(name = "parent_id", joinColumns = @JoinColumn(name = "category_id"), inverseJoinColumns = @JoinColumn(name = "item_id"))`
: 별도의 테이블을 만들어 각 테이블의 외래 키를 통해 연관 관계를 설정
    - name : 사용할 조인 테이블의 테이블명 설정
    - joinColumns : 현재 엔티티에서 참조할 외래키 설정
    - inverseJoinColumns : 반대 방향 엔티티를 참조할 외래키 설정
- `@JoinColumn(name = "parent_id")`
: 외래 키를 가지고 직접적으로 테이블 사이의 연관 관계를 설정
    - name : 매핑할 외래 키의 이름을 지정

> 상속 애노테이션
> 
- `@Inheritance(strategy = InheritanceType.*SINGLE_TABLE*)`
    - InheritanceType : **SINGLE_TABLE**(하나의 테이블에 모아둠), **TABLE_PER_CLASS**(아이템 하나씩 테이블 나눔), **JOINED**(가장 정교화)
- `@OneToOne(mappedBy = "delivery", fetch = *LAZY*)`
- `@OneToMany(mappedBy = "parent")`
- `@ManyToOne(fetch = *LAZY*)`
- `@DiscriminatorColumn(name = "dtype")`
: 부모 클래스에 선언. 자식 클래스를 구분하는 용도의 컬럼
- `@DiscriminatorValue("XXX")`
: 자식 클래스에 선언. 엔티티를 저장할 때 슈퍼 타입의 구분 컬럼에 저장할 값 지정

> 기타 애노테이션
> 
- `@Enumerated(EnumType.*STRING*)`
: enum 타입을 엔티티 클래스의 속성으로 사용할 수 있게 함
    - ORDINAL : 숫자(인덱스처럼)
    - STRING : 문자
    - ORDINAL을 사용하면 status enum 데이터의 순서가 바뀔 때, 바뀐 순서에 따라 숫자가 매핑되므로 큰일남 → STRING 사용하면 문제 해결

![스크린샷 2024-05-20 오후 10.57.42.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/9b1af274-6edf-4f5c-b4c9-d8db23308ba6/827c5781-433b-4406-bd65-26cbc21ccebb/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2024-05-20_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_10.57.42.png)

### 엔티티 설계 시 주의점

- **엔티티에는 가급적 Setter 사용 금지**
    - Setter가 모두 열려 있음 → 변경 포인트가 너무 많아 유지보수 힘듦
- **모든 연관관계는 지연로딩으로 설정 ★★★★**
    - 즉시로딩은 예측 어려움 & 어떤 SQL이 실행될지 추적 어려움
    *즉시로딩(`EAGER`) ? 데이터를 조회할 때, 연관된 모든 객체의 데이터까지 한꺼번에 불러옴*
        
        JPQL 실행할 때, N+1 문제 자주 발생
        
    - 실무에서 모든 연관관계는 지연로딩(`LAZY`)으로 설정하기
    - 연관된 엔티티를 함께 DB에서 조회해야 하면, fetch join 또는 엔티티 그래프 기능 사용하기
    - @XToOne(OneToOne, ManyToOne) 관계는 기본이 즉시로딩이므로 직접 지연로딩으로 설정해야 한다 ★★★
- **컬렉션은 필드에서 초기화 하자**
    - 컬렉션은 필드에서 바로 초기화 하는 것이 안전함
    - `null` 문제에서 안전하다.
    - 하이버네이트는 엔티티를 영속화 할 때, 컬랙션을 감싸서 하이버네이트가 제공하는 내장 컬렉션으로 변경한다. 만약 `getOrders()` 처럼 임의의 메서드에서 컬력션을 잘못 생성하면 하이버네이트 내부 메커니즘에 문제가 발생할 수 있다. 따라서 필드레벨에서 생성하는 것이 가장 안전하고, 코드도 간결하다.
    - 컬렉션 자체를 바꾸지 말고 그냥 있는 그대로 쓰는 것이 좋음
- **테이블**, **컬럼명 생성 전략**
    - 스프링 부트 신규 설정 (엔티티(필드) 테이블(컬럼))
        1. 카멜 케이스 언더스코어(memberPoint member_point) ★
        2. .(점) _(언더스코어)
        3. 대문자 소문자

## Section 3

> 기능
> 
- 회원 기능
    - 회원 등록
    - 회원 조회
- 상품 기능
    - 상품 등록
    - 상품 수정
    - 상품 조회
- 주문 기능
    - 상품 주문
    - 주문 내역 조회
    - 주문 취소

> 애플리케이션 아키텍처
> 

![스크린샷 2024-05-21 오후 3.49.17.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/9b1af274-6edf-4f5c-b4c9-d8db23308ba6/5308336e-3721-4956-a630-a2552073a13b/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2024-05-21_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_3.49.17.png)

- 계층형 구조 사용
    - controller, web: 웹 계층
    - service: 비즈니스 로직, 트랜잭션 처리
    - repository: JPA를 직접 사용하는 계층, 엔티티 매니저 사용
    - domain: 엔티티가 모여 있는 계층, 모든 계층에서 사용