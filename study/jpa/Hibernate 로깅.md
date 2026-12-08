---
date: 2026-12-08
tags:
  - JPA
---
### properties

```properties
# 실행되는 SQL 출력 (로그 프레임워크 기반)
logging.level.org.hibernate.SQL=DEBUG

# SQL 바인딩 파라미터 출력 (Spring Boot 3.x / Hibernate 6.x 기준)
logging.level.org.hibernate.orm.jdbc.bind=TRACE

# 쿼리 줄바꿈(포맷팅) 및 주석/색상 강조
spring.jpa.properties.hibernate.format_sql=true
spring.jpa.properties.hibernate.use_sql_comments=true
spring.jpa.properties.hibernate.highlight_sql=true
```

### yaml

```yaml
spring:
  jpa:
    properties:
      hibernate:
        format_sql: true        # 쿼리 줄바꿈 및 들여쓰기
        use_sql_comments: true  # 실행 이유 주석 표시
        highlight_sql: true     # 콘솔 색상 강조 (Spring Boot 3+)

logging:
  level:
    org.hibernate.SQL: debug               # 실행 SQL 출력
    org.hibernate.orm.jdbc.bind: trace     # 파라미터 바인딩 값 출력 (Spring Boot 3 / Hibernate 6+)

```