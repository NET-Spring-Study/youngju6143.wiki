## Section 7

- **include-style layouts**
: 계속 include를 해줘야 하므로, 중복이 엄청 많음
    
    `<head th:replace="fragments/header :: header">`
    
- **hierarchical-style layouts**
    
    : 중복 제거 가능
    
- `@Slf4j` : log 찍을 수 있게 하는 애노테이션

---

- `@NotEmpty(message = "회원 이름은 필수입니다.")` : 엔티티가 비어있으면 안됨

```html
<form role="form" action="/members/new" th:object="${memberForm}"
      method="post">
    <div class="form-group">
        <label th:for="name">이름</label>
        <input type="text" th:field="*{name}" class="form-control" placeholder="이름을 입력하세요"
               th:class="${#fields.hasErrors('name')}? 'form-control fieldError' : 'form-control'">
        <p th:if="${#fields.hasErrors('name')}" th:errors="*{name}">Incorrect date</p>
    </div>
    <div class="form-group">
        <label th:for="city">도시</label>
        <input type="text" th:field="*{city}" class="form-control"
               placeholder="도시를 입력하세요"> </div>
    <div class="form-group">
        <label th:for="street">거리</label>
        <input type="text" th:field="*{street}" class="form-control"
               placeholder="거리를 입력하세요"> </div>
    <div class="form-group">
        <label th:for="zipcode">우편번호</label>
        <input type="text" th:field="*{zipcode}" class="form-control"
               placeholder="우편번호를 입력하세요"> </div>
    <button type="submit" class="btn btn-primary">Submit</button>
</form>
```

`th:object` : ${} 안에 있는 객체를 계속 쓰겠다는 뜻

`th:field="*{name}` == input의 id, name property를 named이라고 한 번에 처리해줌

---

- 폼 **객체** vs **엔티티** 직접 사용
    **엔티티를 순수하게 유지하는 것이 중요**
    → API나 화면 구현은 폼 객체( `MemberForm` )를 사용하는 것이 좋음
    

---

### 변경 감지와 병합 (merge)⭐️⭐️⭐️

진짜 완전 중요하니 꼭 이해하기

**준영속 엔티티?** 영속성 컨텍스트가 더는 관리하지 않는 엔티티
ex) ItemController의 `itemService.saveItem(book)`에서 수정을 시도하는 `Book` 객체

`Book` 객체는 이미 DB에 한번 저장되어서 식별자가 존재함 
⇒ 식별자 가지고 있으면 준영속 엔티티

**<준영속 엔티티 수정 방법>**

- 변경 감지 기능 사용
  **Dirty Checking (변경 감지)** ? 트랜잭션 커밋 → JPA : 쿼리 생성해서 DB 반영
    
    ```java
    @Transactional
    public void updateItem(Long itemId, Book param) {
        Item findItem = itemRepository.findOne(itemId);
        findItem.setPrice(param.getPrice());
        findItem.setName(param.getName());
        findItem.setStockQuantity(param.getStockQuantity());
    //  itemRepository.save(findItem); 할 필요 X
    // 트랜잭션 커밋되고 JPA 변경 감지하고 flush & update
    }
    
    ```
    
- 병합 (merge) 사용
    
    ```java
    @Transactional
    void update(Item itemParam) { //itemParam: 파라미터로 넘어온 준영속 상태의 엔티티
         Item mergeItem = em.merge(itemParam);
     }
    ```
    
    - `em.merge(item)` : 파라미터 안에 있는 것으로 싹 다 바꿔버림 → 트랜잭션 커밋
    - **주의 사항** : 병합을 사용하면 모든 속성이 변경됨 → 병합 시 값이 없으면 null로 업데이트될 수도 있음

---

**<새로운 엔티티 저장과 준영속 엔티티 병합을 편리하게 한 번에 처리>**

```java
public void save(Item item) {
   if (item.getId() == null) {
       em.persist(item);
   } else {
       em.merge(item);
   }
}
```

- `save()` : 저장과 수정(병합)을 한 번에 처리하는 메서드
    - 식별자 값 없으면 새로운 엔티티로 판단해서 `persist()`로 영속화
    식별자 값 있으면 이미 한 번 영속화되었던 엔티티로 판단해서 `merge()`로 수정(병합)
    - 주의 : 식별자를 자동 생성해야 정상 동작함
    
    ⇒ save의 의미 : 신규 데이터를 저장 + **변경된 데이터의 저장**
    
- 수정(병합) : 준영속 상태의 엔티티를 수정할 때 사용

### ⇒ 웬만하면 엔티티를 변경할 때, 변경 감지 사용

- 트랜잭션이 있는 서비스 계층에 식별자( `id` )와 변경할 데이터를 명확하게 전달하기
- 트랜잭션이 있는 서비스 계층에서 영속 상태의 엔티티를 조회하고, 엔티티의 데이터를 직접 변경하기