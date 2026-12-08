---
date: 2026-12-08
tags:
  - JPA
---
특정 엔티티를 영속 상태로 만들 때 연관된 엔티티도 함께 영속 상태로 만들고 싶을 때 사용한다.  
연관관계의 모든 데이터들은 영속 상태여야 하기 때문에 다음과 같이 모든 엔티티들을 영속 상태로 관리해야 한다.  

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

- `CascadeType.ALL`: 모든 Cascade를 적용한다.
- `CascadeType.PERSIST`: 엔티티를 영속화할 때, 연관된 하위 엔티티도 함께 유지한다.
- `CascadeType.MERGE`: 엔티티 상태를 병합(Merge)할 때, 연관된 하위 엔티티도 모두 병합한다.
- `CascadeType.DETACH`: 영속성 컨텍스트에서 엔티티 제거, 부모 엔티티를 `detach()` 수행하면, 연관 하위 엔티티도 `detach()`상태가 되어 변경 사항을 반영하지 않는다.
- `CascadeType.REFRESH`: 상위 엔티티를 새로고침(Refresh)할 때, 연관된 하위 엔티티도 모두 새로고침한다.

## CascadeType.ALL

`@OneToMany` 어노테이션의 `cascade` 속성에 `CascadeType.ALL`를 추가하면 부모 엔티티만 영속 상태로 변경 시 연관된 모든 엔티티들이 자동으로 영속화 된다.  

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

하나의 엔티티의 영속 상태만 관리한다면 이와 관련된 모든 엔티티들의 영속 상태가 관리된다는 장점이 있다.  
그러나, 특정 엔티티가 여러 곳에서 참조(N:M)되거나 다른 엔티티와 연관 관계가 있을 경우는 문제가 생길 수 있다.  
즉, 단일 엔티티에 완전히 종속적일때만 사용하자. (부모 엔티티와 자식 엔티티의 생명 주기가 온전히 동일할 때)

## 고아 객체 제거

부모 엔티티와 연관관계가 끊어진 자식 엔티티를 고아 엔티티라고 하는데 이를 자동으로 삭제하는 기능이다.  
아래와 같이 `orphanRemoval = true`를 추가한다.  

```java
@Builder.Default  
@OneToMany(mappedBy =  "parent", cascade = CascadeType.ALL, orphanRemoval = true)  
private List<Child> children = new ArrayList<Child>();
```

컬렉션에 있는 child를 삭제하는 것만으로도 엔티티가 삭제된다.  

```java
Parent findParent = em.find(Parent.class, parent.getId());  
findParent.getChildren().remove(0); // DELETE 쿼리 발생
```

## 출처 및 참고자료

```cardlink
url: https://velog.io/@rara_kim/JPA-CascadeType-%EC%A2%85%EB%A5%98
title: "[JPA] CascadeType 종류"
description: "부모 엔티티가 영속화될 때 자식 엔티티도 같이 영속화되고, 부모 엔티티가 삭제될 때 자식 엔티티도 삭제되는 등 특정 엔티티를 영속 상태로 만들 때 연관된 엔티티도 함께 영속 상태로 전이되는 것을 의미한다.JPA에서는 이러한 연관된 엔티티간의 의존성(dependency)"
host: velog.io
favicon: https://static.velog.io/favicons/favicon-32x32.png
image: https://images.velog.io/velog.png
```
