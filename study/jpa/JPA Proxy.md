---
date: 2026-09-24
tags:
  - JPA
aliases: JPA 프록시
---
하나의 엔티티를 가져올 때 연관된 모든 데이터를 동시에 가져오면 어떻게 될까?  
해당 연관 데이터가 전부 비지니스 로직에 사용되지 않는다면 데이터를 비효율적으로 가져오는 것이다.  

이를 고려하여 JPA는 일부 엔티티를 프록시 객체 형태로 가져온다.  

## 프록시 객체란?

프록시 객체는 실제 엔티티 클래스를 상속 받아서 만들어진다.  
그리고 해당 객체는 `target`에 실제 엔티티를 참조한다.  

프록시 객체에서 식별자가 아닌 다른 필드(데이터)에 접근을 하는 순간 다음과 같은 초기화 과정을 거친다.  

![[jpa-proxy-object-init-white.20261203_214855_305.svg|562]]

1. `getData()` 호출
2. 초기화 요청
3. DB 조회
4. 실제 엔티티 생성
5. `target.getData()` 호출

## JPA Proxy의 주요 특징

- 프록시 객체는 처음 사용할 때 한 번만 초기화
- 프록시 객체를 초기화 할 때, 프록시 객체가 실제 엔티티로 바꾸는 것이 아니다.  
- 초기화가 되면 프록시 객체를 통해서 실제 엔티티에 접근하는 개념이다. (내부에 `target`에만 값이 채워짐 )
- 타입 체크시 `==`이 아닌 `instance of`로 (프록시 객체는 원본 엔티티를 상속 받는 구조이기에) 
- 영속성 컨텍스트에 이미 엔티티가 있을 때 `getReference()`를 호출하면 실제 엔티티로 반환한다.  
- 영속성 컨텍스트의 도움을 받을 수 없는 준영속 상태일 때, 프록시 초기화를 시도하면 예외가 발생한다.  
	- Hibernate에서는 [LazyInitializationException](https://docs.hibernate.org/orm/6.6/javadocs/org/hibernate/LazyInitializationException.html)가 발생한다.  

## EntityManager에서

EntityManager에는 데이터를 가져오는 방식이 `find`와 `getReferenece`가 있다.  

![[IMG-20261203212712313.png|507]]

- `find()`: 데이터베이스를 통해서 실제 엔티티 객체 조회
- `getReferenece()`: 데이터베이스 조회를 미루는 가짜 엔티티 객체 조회

> 여기서 말하는 가짜 객체가 프록시 객체를 말한다.  


## JPA Proxy 유틸리티 메서드

### JPA 표준 (`jakarta.persistence`)

- `Persistence.getPersistenceUtil().isLoaded(entity)` : 엔티티의 로딩 여부 확인
- `Persistence.getPersistenceUtil().isLoaded(entity, attributeName)` : 특정 속성의 로딩 여부 확인
- `emf.getPersistenceUnitUtil().getIdentifier(entity)` : 엔티티의 식별자 반환

### Hibernate 전용 (`org.hibernate.Hibernate`)

| 메서드                                                     | 설명                           | 초기화 발생 |
| ------------------------------------------------------- | ---------------------------- | ------ |
| `Hibernate.isInitialized(proxy)`                        | 프록시 초기화 여부 확인                | X      |
| `Hibernate.isPropertyInitialized(entity, propertyName)` | 특정 속성의 초기화 여부 확인             | X      |
| `Hibernate.initialize(proxy)`                           | 프록시 강제 초기화                   | O      |
| `Hibernate.unproxy(proxy)`                              | 프록시가 참조하는 실제 엔티티 반환          | O      |
| `Hibernate.getClass(proxy)`                             | 실제 엔티티의 클래스 반환               | O      |
| `Hibernate.getClassLazy(proxy)`                         | 초기화를 최대한 피하면서 실제 엔티티의 클래스 반환 | 필요한 경우 |

## 출처 및 참고자료

```cardlink
url: https://www.inflearn.com/course/ORM-JPA-Basic/dashboard?cid=324109
title: "자바 ORM 표준 JPA 프로그래밍 - 기본편| 김영한 - 인프런 강의"
description: "현재 평점 5.0점 수강생 25,727명인 강의를 만나보세요.JPA를 처음 접하거나, 실무에서 JPA를 사용하지만 기본 이론이 부족하신 분들이 JPA의 기본 이론을 탄탄하게 학습해서 초보자도 실무에서 자신있게 JPA를 사용할 수 있습니다.JPA의 기본기를 탄탄하게 다질"
host: www.inflearn.com
image: https://cdn.inflearn.com/public/courses/324109/course_cover/161476f8-f0b7-4b04-b293-ce648c2ea445/kyh_jsp.png
```

```cardlink
url: https://chatgpt.com/share/6b116c74-3ee8-83ec-be17-e1657e2628f3
title: "JPA 프록시 유틸리티 정리"
description: "유틸리티 메서드 JPA 표준 (jakarta.persistence) - Persistence.getPersistenceUtil().isLoaded(entity) : 엔티티의 로딩 여부 확인 - Persistence.getPersistenceUtil().isLoaded(entity, attributeName) : 특정 속성의 로딩 여부 확인 - emf...."
host: chatgpt.com
image: https://ogimg.chatgpt.com/conversation/6b116c74-3ee8-83ec-be17-e1657e2628f3/conversation_native_copy_v1.png?renderer=lightweight&backend=resvg
```

```cardlink
url: https://docs.hibernate.org/orm/6.6/javadocs/org/hibernate/LazyInitializationException.html
title: "LazyInitializationException (Hibernate Javadocs)"
host: docs.hibernate.org
```

```cardlink
url: https://jakarta.ee/specifications/persistence/3.2/apidocs/jakarta.persistence/jakarta/persistence/PersistenceUnitUtil.html?utm_source=chatgpt.com
title: "PersistenceUnitUtil (Jakarta Persistence API documentation)"
description: "declaration: module: jakarta.persistence, package: jakarta.persistence, interface: PersistenceUnitUtil"
host: jakarta.ee
```

```cardlink
url: https://jakarta.ee/specifications/persistence/3.2/apidocs/jakarta.persistence/jakarta/persistence/PersistenceUnitUtil.html?utm_source=chatgpt.com
title: "PersistenceUnitUtil (Jakarta Persistence API documentation)"
description: "declaration: module: jakarta.persistence, package: jakarta.persistence, interface: PersistenceUnitUtil"
host: jakarta.ee
```
