---
date: 2026-12-08
tags:
  - JPA
---
영속성 전이란 특정 엔티티에 수행한 영속성 연산을 연관된 엔티티에도 전파하는 기능이다.

연관관계에 설정된 `CascadeType`에 따라 영속화, 삭제, 병합 등의 연산을 전파할 수 있다.

예를 들어, 영속성 전이를 설정하지 않은 상태에서 신규 부모 엔티티와 자식 엔티티를 함께 저장하려면 다음과 같이 각각의 엔티티를 영속화해야 한다.

```java
Parent parent = Parent.builder().name("parent 1").build();  
em.persist(parent);  
  
Child child1 = Child.builder().name("child 1").parent(parent).build();  
parent.addChild(child1);  
em.persist(child1);  // persist 
  
Child child2 = Child.builder().name("child 2").parent(parent).build();  
parent.addChild(child2);  
em.persist(child2); // persist
```

- `CascadeType.PERSIST`: 엔티티를 영속화할 때 연관 엔티티에도 `persist()` 연산을 전파한다.
- `CascadeType.MERGE`: 엔티티의 상태를 병합할 때 연관 엔티티에도 `merge()` 연산을 전파한다.
- `CascadeType.REMOVE`: 엔티티를 삭제할 때 연관 엔티티에도 `remove()` 연산을 전파한다.
- `CascadeType.REFRESH`: 엔티티의 상태를 DB의 데이터로 갱신할 때 연관 엔티티에도 `refresh()` 연산을 전파한다.
- `CascadeType.DETACH`: 엔티티를 영속성 컨텍스트에서 분리할 때 연관 엔티티에도 `detach()` 연산을 전파한다.
- `CascadeType.ALL`: 위의 다섯 가지 영속성 연산에 대한 전이를 모두 적용한다.


## CascadeType.ALL

`CascadeType.ALL`을 사용하면 해당 연관관계에 모든 영속성 연산이 전파되므로 연관 엔티티의 생명주기를 함께 관리하기 편리하다.

그러나 삭제 연산까지 전파되므로 여러 엔티티에서 공통으로 참조하는 엔티티에 적용할 경우 의도하지 않은 데이터 삭제 또는 무결성 제약 조건 위반이 발생할 수 있다.

따라서 `CascadeType.ALL`은 부모 엔티티가 자식 엔티티의 생명주기를 관리하는 관계에서 사용하는 것이 좋다.

모든 영속성 연산을 전파할 필요가 없다면 필요한 `CascadeType`만 선택적으로 적용하자.

```java
@Table  
@Entity  
@Builder  
@NoArgsConstructor  
@AllArgsConstructor  
public class Parent {  
  
    @Id  
    @GeneratedValue    
    private Long id;  
  
    private String name;  
  
    @Builder.Default  
    @OneToMany(mappedBy =  "parent", cascade = CascadeType.ALL)  // cascade 추가
    private List<Child> children = new ArrayList<Child>();  
  
    public void addChild(Child child) {  
        children.add(child);  
    }  
}
```

## 고아 객체 제거

부모 엔티티와 연관관계가 끊어진 자식 엔티티를 고아 엔티티라고 하는데 이를 자동으로 삭제하는 기능이다.  
`@OneToOne`, `@OneToMany` 연관관계에서 사용할 수 있으며, 아래와 같이 `orphanRemoval = true`를 설정한다.

```java
@Builder.Default  
@OneToMany(mappedBy =  "parent", cascade = CascadeType.ALL, orphanRemoval = true)  
private List<Child> children = new ArrayList<Child>();
```

활성 트랜잭션 내에서 영속 상태인 부모 엔티티의 컬렉션으로부터 기존 영속 상태의 자식 엔티티를 제거하면, flush 시점에 해당 자식 엔티티에 대한 삭제 연산이 수행된다.

양방향 연관관계에서는 객체 그래프의 정합성을 유지하기 위해 연관관계 편의 메서드를 사용하자.

```java
// Parent.java
public void removeChild(Child child) {
    if (children.remove(child)) {
        child.setParent(null);
    }
}
```

```java
Parent findParent = em.find(Parent.class, parent.getId());
Child child = findParent.getChildren().getFirst();

findParent.removeChild(child);

em.flush(); // 고아 객체에 대한 DELETE 쿼리 실행
```

> [!WARNING] 사용 시 주의사항
> 
> - 비영속, 준영속, 삭제 상태의 엔티티에는 고아 객체 제거의 의미가 적용되지 않는다.
> - 부모 엔티티가 자식 엔티티의 생명주기를 독점적으로 관리하는 관계에서 사용하자.
> - 컬렉션에서 객체를 제거하는 순간이 아닌 flush 시점에 삭제 연산이 적용된다.
%%%%

%%%%
### CascadeType.REMOVE와의 차이

`CascadeType.REMOVE`는 부모 엔티티의 삭제 연산을 자식 엔티티에게 전파하는 기능인 반면,  
`orphanRemoval`은 연관관계가 제거된 자식 엔티티의 삭제까지 처리하는 기능이다.

## 출처 및 참고자료

```cardlink
url: https://velog.io/@rara_kim/JPA-CascadeType-%EC%A2%85%EB%A5%98
title: "[JPA] CascadeType 종류"
description: "부모 엔티티가 영속화될 때 자식 엔티티도 같이 영속화되고, 부모 엔티티가 삭제될 때 자식 엔티티도 삭제되는 등 특정 엔티티를 영속 상태로 만들 때 연관된 엔티티도 함께 영속 상태로 전이되는 것을 의미한다.JPA에서는 이러한 연관된 엔티티간의 의존성(dependency)"
host: velog.io
favicon: https://static.velog.io/favicons/favicon-32x32.png
image: https://images.velog.io/velog.png
```
