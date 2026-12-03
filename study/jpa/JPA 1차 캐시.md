---
date: 2026-12-01
tags:
  - JPA
aliases:
  - 1차 캐시
---
[[JPA 영속성 컨텍스트|영속성 컨텍스트]]는 Entity를 식별자 기준으로 관리한다.  

첫 번째 조회에서 DB를 조회해 Managed Entity가 등록됐다면 두 번째 조회는 같은 Persistence Context 안에서 이미 존재하는 Entity를 이용할 수 있다. 

DB로부터 데이터를 가져오는 것이기에 쿼리가 한번만 발생한다.  
즉, 애플리케이션 레벨에서 [[Isolation Level#Repeatable Read|Repeatable Read]]를 보장하는 것이다.  

```java
Member findMember1 = em.find(Member.class, 101L); // 쿼리 발생, 영속성 컨텍스트에 캐싱
Member findMember2 = em.find(Member.class, 101L); // 쿼리가 발생 X
```

## Persistable

[[JPA Entity ID|엔티티 식별자]]를 UUID와 같이 ID가 자동 생성이거나 애초에 식별자가 없다면 JPA는 엔티티가 Cacheable한지 모른다.  
그렇기 때문에 1차 캐싱을 제대로 활용하지 못하여 중복 쿼리가 발생할 수 있다.  

이 때 `Persistable`를 구현하여 `isNew()`, `getId()` 메서드를 오버라이딩한다.  

```java
@Data
@Entity
@EntityListeners(AuditingEntityListener.class)
public class Users implements Persistable<String> {

    @Id
    private String id;

    private String name;

    private int age;

    @CreatedDate
    private LocalDateTime createDate;


    @Override
    public String getId() {
        return id;
    }

    @Override
    public boolean isNew() {
        return createDate == null;
    }

}
```

위 예시는 JPA Auditing 기능을 활용한 것이다.  


## 출처 및 참고자료

```cardlink
url: https://www.inflearn.com/course/ORM-JPA-Basic/dashboard?cid=324109
title: "자바 ORM 표준 JPA 프로그래밍 - 기본편| 김영한 - 인프런 강의"
description: "현재 평점 5.0점 수강생 25,724명인 강의를 만나보세요.JPA를 처음 접하거나, 실무에서 JPA를 사용하지만 기본 이론이 부족하신 분들이 JPA의 기본 이론을 탄탄하게 학습해서 초보자도 실무에서 자신있게 JPA를 사용할 수 있습니다.JPA의 기본기를 탄탄하게 다질"
host: www.inflearn.com
image: https://cdn.inflearn.com/public/courses/324109/course_cover/161476f8-f0b7-4b04-b293-ce648c2ea445/kyh_jsp.png
```

```cardlink
url: https://github.com/2024-woowacourse-study/level-interview/discussions/127
title: "새로운 Entity인지 판단하는 방법 · 2024-woowacourse-study/level-interview · Discussion #127"
description: "."
host: github.com
favicon: https://github.githubassets.com/favicons/favicon.svg
image: https://opengraph.githubassets.com/71e3789fcee892248f3f9e6b54a86b50abc83fc6f74351a545225f4b3b973553/2024-woowacourse-study/level-interview/discussions/127
```
