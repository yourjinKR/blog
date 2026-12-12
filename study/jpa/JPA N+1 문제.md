---
date: 2026-12-07
tags:
  - JPA
aliases:
  - N+1 문제
---
## N+1 문제

N+1 문제는 연관관계가 있는 엔티티를 조회할 때, 부모 목록을 조회하는 쿼리 1번과 각 부모의 연관 데이터를 조회하는 쿼리 N번이 추가로 실행되는 문제이다.  

지연 로딩으로 호출된 엔티티의 연관 데이터에 접근하는 순간 SQL 쿼리가 발생한다.  
예기치 못한 시점과 추가적인 네트워크 트래픽이 발생하기에 성능에 악영향을 준다.  

```java
team.getMember().getFirst(); // Member에 대한 SQL 발생
```

## 해결 방법

| 조회 방식                       | N+1 발생 가능성       | 연관 엔티티 초기화 |
| --------------------------- | ---------------- | ---------- |
| Spring Data JPA `findAll()` | 있음               | 보장하지 않음    |
| JPQL 일반 조회                  | 있음               | 보장하지 않음    |
| QueryDSL 일반 조회              | 있음               | 보장하지 않음    |
| QueryDSL 일반 Join            | 있음               | 보장하지 않음    |
| QueryDSL Fetch Join         | 해당 연관관계에서 방지     | O          |
| QueryDSL DTO Projection     | 스칼라 값 직접 조회 시 없음 | 해당 없음      |
| Batch Fetch Size            | 추가 쿼리 횟수 완화      | 접근 시 초기화   |

### 즉시 로딩

- 로딩 전략을 즉시 로딩(`FetchType.EAGER`)으로 설정한 경우에도 N+1 문제가 발생할 수 있다.
- JPQL이나 Criteria API를 통해 엔티티를 조회할 때, 즉시 로딩 대상인 연관 엔티티가 함께 조회되지 않았다면 추가 SELECT 쿼리가 실행될 수 있다.
- 이 과정에서 각 엔티티의 연관 데이터를 개별적으로 조회하면 N+1 문제가 발생한다.

```java
// User.java
@OneToMany(mappedBy = "user", fetch = FetchType.EAGER)
private Set<Article> articles = emptySet();

// Article.java
@ManyToOne(fetch = FetchType.EAGER)
private User user;
```

### 지연 로딩

로딩 전략을 지연 로딩(`FetchType.LAZY`)으로 설정하면 일반적으로 연관 엔티티의 조회를 실제 데이터가 필요한 시점까지 지연시킨다.

그러나 조회된 엔티티 목록을 순회하며 각각의 초기화되지 않은 연관 데이터에 접근하는 경우, 추가 SELECT 쿼리가 반복적으로 실행되어 N+1 문제가 발생할 수 있다.

이를 방지하기 위한 대표적인 방법으로 Fetch Join과 EntityGraph가 있다.

#### Fetch Join

Fetch Join은 연관관계에 있는 엔티티를 하나의 쿼리로 함께 조회하고 초기화하는 JPQL 구문이다.

- `INNER JOIN FETCH`: 연관 데이터가 존재하는 엔티티만 조회한다.
- `LEFT JOIN FETCH`: 연관 데이터가 존재하지 않더라도 루트 엔티티를 조회한다.

```java
@Query("select distinct u from User u left join fetch u.articles")
List<User> findAllJPQLFetch();
```

#### @EntityGraph

JPQL에서 Fetch Join을 사용하면 조회 쿼리에 연관 엔티티의 로딩 방식까지 직접 명시해야 한다.  

`@EntityGraph`를 사용하면 조회 쿼리와 연관 엔티티의 로딩 전략을 분리할 수 있다.  

함께 로딩할 속성과 연관관계를 선언하는 방식이며, 실제 SQL의 조인 유형은 JPA 구현체, 엔티티 매핑 및 조회 쿼리 등에 따라 달라질 수 있다.

```java
@EntityGraph(attributePaths = {"articles"}, type = EntityGraphType.FETCH)
@Query("select u from User u")
List<User> findAllEntityGraph();
```

### QueryDSL

일반 Join을 명시적으로 사용하더라도 N+1 문제가 발생할 수 있다.  

```java
List<Order> orders = queryFactory
    .selectFrom(order)
    .leftJoin(order.member, member)
    .fetch();

for (Order o : orders) {
    System.out.println(o.getMember().getName());
}
```

그 이유는 실행되는 SQL문은 다음과 같으며 SELECT 절에는 `Order` 컬럼만 있기 때문이다.  

즉, 일반 Join은 연관 엔티티의 초기화까지 보장하지 않기에 다음과 같은 방법을 사용하자.  

#### Fetch Join 사용

```java
List<Order> orders = queryFactory
    .selectFrom(order)
    .leftJoin(order.member, member).fetchJoin()
    .fetch();
```

```java
SELECT o.*, m.*
FROM orders o
LEFT JOIN member m ON o.member_id = m.id;
```

연관 엔티티까지 함께 조회하고 초기화하므로, 해당 연관관계에 접근해도 추가 쿼리가 발생하지 않는다.
단, 컬렉션 Fetch Join을 사용할 경우에는 데이터 중복, [[Cartesian Product|카테시안 곱]], 페이징 문제를 주의하자.  

#### DTO Projection 사용

```java
List<OrderResponse> orders = queryFactory
    .select(Projections.constructor(
        OrderResponse.class,
        order.id,
        member.name
    ))
    .from(order)
    .leftJoin(order.member, member)
    .fetch();
```

```java
SELECT o.id, m.name
FROM orders o
LEFT JOIN member m ON o.member_id = m.id;
```

필요한 데이터를 직접 조회하여 DTO에 매핑하는 방식이다.  
엔티티가 아닌 필요한 컬럼 값만 조회하므로 연관 엔티티의 지연 로딩에 의한 N+1 문제가 발생하지 않는다.  
단순 조회 API라면 굳이 Fetch Join을 사용하지 않고 DTO Projection을 사용하는 것도 좋은 방법이다.  

#### Batch Fetch Size 설정

```yaml
spring:
  jpa:
    properties:
      hibernate:
        default_batch_fetch_size: 100
```

연관 엔티티를 개별적으로 조회하는 대신 `IN` 조건으로 묶어서 조회한다.  

```
SELECT * FROM orders;

SELECT * FROM member
WHERE id IN (1, 2, 3, ..., 100);
```

N+1 문제를 유발하는 추가 쿼리의 횟수를 줄이는 방식이다.  
특히 컬렉션 조회와 페이징을 함께 처리할 때 고려할 수 있다.  


## 출처 및 참고자료

```cardlink
url: https://github.com/2024-woowacourse-study/level-interview/discussions/150
title: "N + 1 문제란? 발생 이유와 이를 해결하는 방법을 설명해주세요. · 2024-woowacourse-study/level-interview · Discussion #150"
description: "."
host: github.com
favicon: https://github.githubassets.com/favicons/favicon.svg
image: https://opengraph.githubassets.com/1a868ec0aa51661815a50ad03304055840b32a9de144a5a43c2940a47d970df7/2024-woowacourse-study/level-interview/discussions/150
```
