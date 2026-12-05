---
date: 2026-12-01
tags:
  - JPA
aliases:
  - 지연 로딩
  - Lazy Loading
---
엔티티를 조회할 때 연관된 엔티티 데이터를 언제 DB에서 가져올지 결정하는 방식을 말한다.  

- `LAZY`: 지연 로딩
- `EAGER`: 즉시 로딩

## 지연 로딩

- 실제로 필요할 때까지 엔티티를 로딩하지 않는 방식이다.  
- 엔티티를 조회할 때, 연관 관계를 가지는 엔티티는 [[JPA Proxy|JPA 프록시]] 객체로 대체된다.  
- 연관된 엔티티가 실제로 접근될 때 DB에서 조회하게 된다. 
- 관 관계에서 ~ToMany의 경우 디폴트가 Lazy이다.  

```java
@ManyToOne(fetch = FetchType.LAZY)
private Team team;
```

## 즉시 로딩

- 연관된 엔티티를 모두 한번에 가져오는 방식이다.   
- 두 엔티티가 항상 동시에 사용되는 경우이다.  
- ManyToOne, OneToOne는 디폴트가 EAGER이다.  
- 즉시로딩은 JPQL에서 [[JPA N+1 문제|N+1 문제]]를 일으킨다.    

```java
@ManyToOne(fetch = FetchType.EAGER)
private Team team;
```


## 출처 및 참고자료

```cardlink
url: https://www.inflearn.com/course/ORM-JPA-Basic/dashboard?cid=324109
title: "자바 ORM 표준 JPA 프로그래밍 - 기본편| 김영한 - 인프런 강의"
description: "현재 평점 5.0점 수강생 25,724명인 강의를 만나보세요.JPA를 처음 접하거나, 실무에서 JPA를 사용하지만 기본 이론이 부족하신 분들이 JPA의 기본 이론을 탄탄하게 학습해서 초보자도 실무에서 자신있게 JPA를 사용할 수 있습니다.JPA의 기본기를 탄탄하게 다질"
host: www.inflearn.com
image: https://cdn.inflearn.com/public/courses/324109/course_cover/161476f8-f0b7-4b04-b293-ce648c2ea445/kyh_jsp.png
```

```cardlink
url: https://github.com/2024-woowacourse-study/level-interview/discussions/159
title: "즉시 로딩과 지연 로딩이 각각 무엇이고, 유리한 경우에는 어떤 것이 있을까요? · 2024-woowacourse-study/level-interview · Discussion #159"
description: "."
host: github.com
favicon: https://github.githubassets.com/favicons/favicon.svg
image: https://opengraph.githubassets.com/516084ed04aa7a93750a2a02407f3f1135dafd105fb9d0c31565a9982530be16/2024-woowacourse-study/level-interview/discussions/159
```
