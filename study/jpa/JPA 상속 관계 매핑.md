---
date: 2026-12-02
tags:
  - JPA
---
## 상속 관계

RDB는 상속 관계를 지원하지 않지만 슈퍼타입 서브타입 관계라는 모델링 기법을 통해 유사하게 구현 가능하다.  

## 어노테이션

### @Inheritance

객체지향의 상속 구조를 관계형 데이터베이스 테이블에 매핑하는 방식을 지정하기 위한 어노테이션이다.  
부모 엔티티 클래스에 사용한다.  

```java
@Entity  
@Table(name = "alarm")  
@Inheritance(strategy = InheritanceType.JOINED)  // 추가!
public class Alarm extends CreatedAtEntity {
}
```

`strategy` 속성을 통해 전략을 설정할 수 있다.  

![[IMG-20261202223727701.png|267]]

- `SINGLE_TABLE`: 단일 테이블 전략 (기본 전략)
- `TABLE_PER_CLASS`: 구현 클래스마다 테이블 전략
- `JOINED`: 조인 전략

#### JOINED

조인 전략을 사용할 경우 자식 엔티티를 가져올 때 JPA 측에서 자동적으로 JOIN문을 수행해준다.  

```java
// join 발생
Optional<RoommateCalendarAlarm> alarm = roommateCalendarAlarm.findById(1L); 
```

### @DiscriminatorColumn

엔티티 상속 관계 매핑에서 **해당 레코드가 어떤 하위(자식) 클래스인지 구분하기 위해 DB 테이블에 추가하는 구분 컬럼**을 지정하는 어노테이션이다.  

```java
@Entity  
@Table(name = "alarm")  
@Inheritance(strategy = InheritanceType.JOINED)  
@DiscriminatorColumn(name = "type", discriminatorType = DiscriminatorType.STRING) // 추가!!
public class Alarm extends CreatedAtEntity {
}
```

- `name`: 컬럼명
- `discriminatorType`: 컬럼 타입 지정

### @DiscriminatorValue

JPA에서 상속 관계 매핑을 사용할 때, 부모 테이블의 구분 컬럼(`DTYPE` 등)에 저장될 자식 엔티티의 고유 식별 값을 지정하는 어노테이션이다.  

기본 전략은 테이블명이지만 커스텀이 필요할 경우 다음과 같이 설정한다.  

```java
@Getter  
@Entity  
@SuperBuilder  
@NoArgsConstructor(access = AccessLevel.PROTECTED)  
@Table(name = "chatting_required_alarm")  
@DiscriminatorValue(AlarmType.Values.CHATTING_REQUIRED) // CHATTING_REQUIRED로 명시!
@OnDelete(action = OnDeleteAction.CASCADE)  
public class ChattingRequiredAlarm extends Alarm{  
    @Column(name = "chatting_required_id", nullable = false)  
    private Long chattingRequiredId;  
}
```

## 예시 코드 – 조인 전략을 활용한 알람 엔티티 정규화

요구사항에 알림이 존재하고 다양한 도메인에 대한 알림이 있다고 가정한다.

```java
private void actionAlarm(Alarm alarm) {  
    switch (alarm.getType()) {  
        case DEFAULT -> doSomething1();  
        case ROOM_MATCHING -> doSomething2();  
        case ROOMMATE_CALENDAR -> doSomething3();  
        case CHATTING_REQUIRED -> doSomething4();  
        // 계속 추가..?  
    }  
}
```

만약 새로운 도메인이 나오고 해당 도메인에 관련된 알림 또한 필요하다는 요구사항이 추가된다면 알람을 담당하는 기존의 DB 혹은 애플리케이션 레벨에서 수정 작업이 필요할 수 있다. 

이를 대비하여 아래와 같이 상속 관계 매핑을 활용한다면 기존 코드 수정 없이 확장성 있는 구조로 변경할 수 있다.  

`ChattingRequiredAlarm` – 알람 부모 엔티티

```java
@Getter  
@Entity  
@SuperBuilder  
@NoArgsConstructor(access = AccessLevel.PROTECTED)  
@Inheritance(strategy = InheritanceType.JOINED)  
@DiscriminatorColumn(name = "type", discriminatorType = DiscriminatorType.STRING)  
@DiscriminatorValue(AlarmType.Values.DEFAULT)  
@Table(name = "alarm")  
public class Alarm extends CreatedAtEntity {  
    @Id  
    @GeneratedValue(strategy = GenerationType.IDENTITY)  
    @Column(name = "id")  
    private Long id;  
  
    @Column(name = "member_id", nullable = false)  
    private Long memberId;  
  
    @Column(name = "title", nullable = false, length = 50)  
    private String title;  
  
    @Column(name = "contents", length = 500)  
    private String contents;  
  
    @Builder.Default  
    @ColumnDefault("false")  
    @Column(name = "is_read", nullable = false)  
    private Boolean isRead = false;  
  
    @Column(name = "expired_at", nullable = false)  
    private LocalDateTime expiredAt;  
  
    @Enumerated(EnumType.STRING)  
    @Column(name = "type", length = 20, insertable = false, updatable = false)  
    private AlarmType type;  
  
    public void readAlarm() {  
        this.isRead = true;  
    }  
}
```

`ChattingRequiredAlarm` – 채팅 요청 알람

```java
@Getter  
@Entity  
@SuperBuilder  
@NoArgsConstructor(access = AccessLevel.PROTECTED)  
@Table(name = "chatting_required_alarm")  
@DiscriminatorValue(AlarmType.Values.CHATTING_REQUIRED)  
@OnDelete(action = OnDeleteAction.CASCADE)  
public class ChattingRequiredAlarm extends Alarm{  
    @Column(name = "chatting_required_id", nullable = false)  
    private Long chattingRequiredId;  
}
```

`AlarmType` – 알람 타입

```java
@AllArgsConstructor  
public enum AlarmType {  
    DEFAULT(Values.DEFAULT),  
    ROOM_MATCHING(Values.ROOM_MATCHING),  
    CHATTING_REQUIRED(Values.CHATTING_REQUIRED),  
    ROOMMATE_CALENDAR(Values.ROOMMATE_CALENDAR),  
    ;  
  
    private final String value;  
  
    public static class Values {  
        public static final String DEFAULT = "DEFAULT";  
        public static final String ROOM_MATCHING = "ROOM_MATCHING";  
        public static final String CHATTING_REQUIRED = "CHATTING_REQUIRED";  
        public static final String ROOMMATE_CALENDAR = "ROOMMATE_CALENDAR";  
    }  
}
```

> [!NOTE] `AlarmType.Values`를 별도로 선언하는 이유  
> `@DiscriminatorValue`는 `String` 타입의 컴파일 타임 상수(Compile-time Constant)를 요구한다.  
> 따라서 Enum 상수를 직접 전달하거나 `name()`과 같은 메서드를 호출하여 값을 전달할 수 없다.
> 
> 문자열 리터럴을 직접 지정할 수도 있지만, 오타를 컴파일 시점에 검증할 수 없고 변경 시 관리가 어렵다.
> 
> 이를 방지하기 위해 Enum 내부에 `static final String` 상수를 관리하는 `Values` 클래스를 선언한다.  
> 문자열을 중앙에서 관리하고, 상수 참조를 통해 오타를 방지하며 IDE의 리팩터링 기능도 활용할 수 있다.
> 
> 단, Enum 상수의 이름과 `Values`의 문자열 값이 일치하는 것까지 컴파일러가 보장하지는 않는다.

%%%%
## 출처 및 참고자료

```cardlink
url: https://www.inflearn.com/course/ORM-JPA-Basic/dashboard?cid=324109
title: "자바 ORM 표준 JPA 프로그래밍 - 기본편| 김영한 - 인프런 강의"
description: "현재 평점 5.0점 수강생 25,724명인 강의를 만나보세요.JPA를 처음 접하거나, 실무에서 JPA를 사용하지만 기본 이론이 부족하신 분들이 JPA의 기본 이론을 탄탄하게 학습해서 초보자도 실무에서 자신있게 JPA를 사용할 수 있습니다.JPA의 기본기를 탄탄하게 다질"
host: www.inflearn.com
image: https://cdn.inflearn.com/public/courses/324109/course_cover/161476f8-f0b7-4b04-b293-ce648c2ea445/kyh_jsp.png
```
