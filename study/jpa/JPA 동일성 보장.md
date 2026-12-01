---
date: 2026-12-01
tags:
  - JPA
aliases:
  - 동일성 보장
---
JPA에서는 [[JPA 1차 캐시|1차 캐시]]로 인해 **같은 영속성 컨텍스트** 내에서 **같은 식별자의 엔티티**를 하나의 객체로 관리할 수 있다.   

```java
Member a = entityManager.find(Member.class, 1L);
Member b = entityManager.find(Member.class, 1L);

System.out.println(a == b);
```

> 1차 캐시로 반복 가능한 읽기 등급의 트랜잭션 격리 수준을 데이터베이스가 아닌 애플리케이션 레벨에서 제공하는 것

## 변경감지와 동일성 보장

동일성 보장은 [[JPA 변경 감지|변경 감지]]와도 연결된다.  
JPA는 영속성 컨텍스트 안에서 엔티티를 하나의 객체로 관리하고, 그 객체의 변경 사항을 추적한다.  

```java
Member member1 = entityManager.find(Member.class, 1L);
Member member2 = entityManager.find(Member.class, 1L);

member1.changeName("유어진");

System.out.println(member2.getName()); // 유어진
```


## 출처 및 참고자료

```cardlink
url: https://devel0923.tistory.com/429
title: "[JPA] 17. 동일성 보장"
description: "[JPA] 17. 동일성 보장지난 글에서는 영속성 컨텍스트의 핵심 기능인 1차 캐시를 정리했습니다. 1차 캐시는 영속성 컨텍스트 안에서 엔티티를 기본키 기준으로 보관하는 공간입니다.이번 글에서는 1차 캐시와 밀접하게 연결되는 개념인 동일성 보장을 알아보겠습니다. JPA에서는 같은 영속성 컨텍스트 안에서 같은 식별자를 가진 엔티티를 조회하면, 같은 자바 객체가 반환될 수 있습니다.동일성 보장이란 같은 영속성 컨텍스트 안에서 같은 식별자의 엔티티를 같은 객체로 관리하는 것을 말한다.1. 동일성이란?자바에서 객체를 비교할 때는 크게 두 가지 관점이 있습니다.구분비교 방식의미동일성==두 변수가 같은 객체를 가리키는지 비교동등성equals()두 객체의 값이 같은지 비교동일성은 두 객체가 메모리상 같은 객체인지 확.."
host: devel0923.tistory.com
favicon: https://tistory1.daumcdn.net/tistory/8303220/skin/images/favicon-32.png
image: https://img1.daumcdn.net/thumb/R800x0/?scode=mtistory2&fname=https%3A%2F%2Ft1.daumcdn.net%2Ftistory_admin%2Fstatic%2Fimages%2FopenGraph%2Fopengraph.png
```

```cardlink
url: https://www.inflearn.com/course/ORM-JPA-Basic/dashboard?cid=324109
title: "자바 ORM 표준 JPA 프로그래밍 - 기본편| 김영한 - 인프런 강의"
description: "현재 평점 5.0점 수강생 25,724명인 강의를 만나보세요.JPA를 처음 접하거나, 실무에서 JPA를 사용하지만 기본 이론이 부족하신 분들이 JPA의 기본 이론을 탄탄하게 학습해서 초보자도 실무에서 자신있게 JPA를 사용할 수 있습니다.JPA의 기본기를 탄탄하게 다질"
host: www.inflearn.com
image: https://cdn.inflearn.com/public/courses/324109/course_cover/161476f8-f0b7-4b04-b293-ce648c2ea445/kyh_jsp.png
```
