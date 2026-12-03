---
date: 2026-12-03
tags:
  - JPA
aliases:
  - "@MappedSuperclass"
---
JPA에서 여러 엔티티가 공통으로 사용하는 매핑 정보(필드와 매핑 규칙)를 부모 클래스에 모아두고,  
자식 엔티티가 상속받아 재사용할 수 있게 해주는 어노테이션이다.  

- 상속 관계 매핑 불가
- 엔티티가 아니며 테이블과 매핑되지 않는다.
- 부모 클래스를 상속 받는 자식 클래스에 매핑 정보만 제공한다.  
- 조회, 검색 불가
- 직접 생성해서 사용할 일이 없기에 추상 클래스로 정의하는 것을 권장한다.  

## 활용 예시 – BaseEntity

모든 엔티티에 데이터 생성일, 수정일 기억할 필요가 있다면 다음과 같이 구성하여 중복 로직을 최소화할 수 있다.  

```java
@Getter  
@MappedSuperclass  
@EntityListeners(AuditingEntityListener.class)  
public abstract class BaseEntity {  
  
    @CreatedDate  
    @Column(name = "created_at", updatable = false, comment = "생성 일시")  
    private LocalDateTime createdAt;  
  
    @LastModifiedDate  
    @Column(name = "updated_at", comment = "수정 일시")  
    private LocalDateTime updatedAt;  
  
}
```

또한 JPA Auditing을 활용하여 특정 컬럼에 대해 이벤트를 지정하여 별도로 필드값을 지정하지 않고도 데이터를 편리하게 관리할 수 있다.  

```java
@Table  
@Entity  
@Builder  
public class Member extends BaseEntity { // CreatedAtEntity를 확장
	@Id  
	@GeneratedValue(strategy = GenerationType.IDENTITY)  
	@Column(name = "id")  
	private Long id;
}
```

## 출처 및 참고자료

```cardlink
url: https://www.inflearn.com/course/ORM-JPA-Basic/dashboard?cid=324109
title: "자바 ORM 표준 JPA 프로그래밍 - 기본편| 김영한 - 인프런 강의"
description: "현재 평점 5.0점 수강생 25,727명인 강의를 만나보세요.JPA를 처음 접하거나, 실무에서 JPA를 사용하지만 기본 이론이 부족하신 분들이 JPA의 기본 이론을 탄탄하게 학습해서 초보자도 실무에서 자신있게 JPA를 사용할 수 있습니다.JPA의 기본기를 탄탄하게 다질"
host: www.inflearn.com
image: https://cdn.inflearn.com/public/courses/324109/course_cover/161476f8-f0b7-4b04-b293-ce648c2ea445/kyh_jsp.png
```
