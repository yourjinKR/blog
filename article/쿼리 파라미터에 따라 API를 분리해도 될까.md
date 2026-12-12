---
date: 2026-12-11
tags:
  - Spring
  - Swagger
  - 노크인
---
## 파라미터 분리하기

동일 URL에서 클라이언트로부터 받은 파라미터의 값에 따라 보여지는 데이터가 다르다면 유지보수에 어려움이 있다.  

이를 개선하기 위해 Spring에서는 Mapping 어노테이션에 `params` 속성을 추가하여 파라미터 값에 따라 API를 분리하여 라우팅할 수 있다.  

```java
@GetMapping(value = "/me/calendar", params = "!day")  // day는 받지 않음을 명시
@Operation(summary = "내 룸메이트 캘린더 월별 목록 조회")  
public CommonResponse<MyRoommateMonthlyCalendarListDto.Response> findMyRoomMateCalendarList(  
        @AuthenticationPrincipal PrincipalDetails details,  
        @RequestParam(required = false) Integer year,  
        @RequestParam(required = false) Integer month  
) {  
    MyRoommateMonthlyCalendarListDto.Response response = myRoomMateService.findMyMonthlyCalendarList(details.getMemberId(), year, month);  
    return CommonResponse.status(HttpStatus.OK).body(response);  
}  
  
@GetMapping(value = "/me/calendar", params = "day")  // day를 요구함을 명시
@Operation(summary = "내 룸메이트 캘린더 일별 목록 조회")  
public CommonResponse<MyRoommateDailyCalendarListDto.Response> findDailyCalendarList(  
        @AuthenticationPrincipal PrincipalDetails details,  
        @RequestParam Integer year,  
        @RequestParam Integer month,  
        @RequestParam Integer day  
) {  
    MyRoommateDailyCalendarListDto.Response response = myRoomMateService.findDailyCalendarList(details.getMemberId(), year, month, day);  
    return CommonResponse.status(HttpStatus.OK).body(response);  
}
```

그러나 해당 방식엔 아래와 같은 문제가 있다.

## 문제 상황

Swagger UI(Springdoc)에서는 `/me/calendar`가 하나로 덮어씌워진다.  

![[IMG-20261211220749123.png]]

이를 회피하기 위한 방법으로는 URL를 분리하는 것이다.  
그러나 이 문제를 한번 근본적으로 해결하고 싶었으나 다음과 같은 제약 사항이 있었다.  

### 제약 사항 – OpenAPI의 스펙

OpenAPI 문서(`v3/api-docs`)는 JSON 객체 구조로 되어 있으며, `paths` 아래에 **URL 경로**와 **HTTP 메서드**를 Key로 사용한다.  

```json
"paths": {
  "/roommates/me/calendar": {
    "get": { ... } // Key가 중복될 수 없으므로 무조건 1개만 존재 가능, 잘못된 예시
  }
}
```

OpenAPI 명세에서는 동일 경로의 HTTP 메서드별로 하나의 Operation Object만 정의할 수 있다. 따라서 Springdoc에서 쿼리 파라미터에 따라 분리된 핸들러 메서드를 인식하더라도, 동일한 Path와 HTTP Method를 갖는 API를 하나의 OpenAPI 문서 내에서 독립적인 Operation으로 표현할 수 없다.

### 대안 고민

여러 대안도 AI가 제안해줬지만, 결국 각각 구조적인 단점이 존재할 것으로 예상했다.  

| **우회 방식**                            | **구현 방법**                                                    | **치명적 단점**                                                            |
| ------------------------------------ | ------------------------------------------------------------ | --------------------------------------------------------------------- |
| **1. `OpenApiCustomizer`로 가짜 경로 생성** | 문서 생성 시 경로 Key에 `/me/calendar#daily`나 쿼리를 억지로 붙여 분리          | OpenAPI 스펙 위반. Swagger UI에서 **Try it out 실행 시 URL이 깨져 404/400 에러** 발생 |
| **2. `oneOf`로 응답 DTO 통합**            | `@ApiResponse`에 4개 응답 DTO를 `oneOf`로 묶고, 파라미터를 전부 optional 처리 | 프론트엔드 입장에서 **어떤 파라미터 조합일 때 어떤 DTO가 내려오는지** 한눈에 파악 불가                  |
| **3. `GroupedOpenApi`로 그룹 분리**       | Swagger 우측 상단 드롭다운 메뉴를 `월별`, `일별`, `프리뷰` 그룹으로 쪼갬             | API 몇 개 때문에 전체 문서를 쪼개는 과도한 설계. 프론트엔드가 매번 드롭다운을 바꿔야 함                  |

## OpenAPI의 제약

쿼리 파라미터(`?`)는 경로(Path)와 함께 리소스를 식별하는 데 사용되며, 일반적으로 페이징, 필터링, 정렬 등의 조회 조건을 전달하는 데 활용된다.

대표적으로 페이징 처리가 있을 것이며 [마이크로소프트 공식 문서](https://learn.microsoft.com/en-us/azure/architecture/best-practices/api-design#implement-data-pagination-and-filtering)에서도 이를 안내한다.

물론 **[[REST API]] 설계 원칙에서 쿼리 파라미터에 따라 응답 DTO 구조(스키마)가 달라지는 것을 금지하지는 않는다.**

그러나 현재 프로젝트의 경우 월별 조회와 일별 조회는 단순히 조회 조건만 다른 것이 아니라, 응답 데이터의 구조와 필수 파라미터까지 다르다.

Swagger 공식 문서에도 다음과 같이 안내한다.  

> [!quote]
> _OpenAPI는 경로(Path)와 HTTP 메서드의 조합을 고유한 작업(Operation)으로 정의하며, 쿼리 파라미터가 다르더라도 같은 경로에 두 개의 GET 메서드를 허용하지 않는다._

![[IMG-20261211223544508.png]]

https://swagger.io/docs/specification/v3_0/paths-and-operations/

따라서 단순히 Swagger UI의 문제를 회피하기 위한 목적이 아닌, **API의 요청과 응답 명세를 명확하게 구분하고 클라이언트가 이를 쉽게 이해할 수 있도록 URL을 분리하는 것이 적절하다고 판단했다.**  

```cardlink
url: https://github.com/Team-Unearned-Income/11th-1team-BE/pull/408
title: "[Fix] 룸메이트 캘린더 월별/일별 목록 조회 API URL 분리 by yourjinKR · Pull Request #408 · Team-Unearned-Income/11th-1team-BE"
description: "PR 타입(하나 이상의 PR 타입을 선택해주세요) Feat : 새로운 백엔드 기능 추가 Bug : 서버/로직 버그 발견 및 수정 Refactor : 백엔드 코드 구조 개선 Chore : 의존성/설정/인프라 유지보수 API : API 엔드포인트 및 스펙 변경 DB : DB 스키마/쿼리/마이그레이션 변경 Performance : 성능 개선 ..."
host: github.com
favicon: https://github.githubassets.com/favicons/favicon.svg
image: https://opengraph.githubassets.com/0bb2a9bfed6159b987b19fdb19d09e0df63c82693845f376805a2d069fdad38e/Team-Unearned-Income/11th-1team-BE/pull/408
```

## 출처 및 참고자료

```cardlink
url: https://velog.io/@yesoryeseul/OpenAPI%EC%99%80-%EC%8B%A4%EC%A0%84-API-%EC%84%A4%EA%B3%84feat.-swagger
title: "OpenAPI와 실전 API 설계(feat. swagger)"
description: "🪄 OPENAPI가 무엇이며, 왜 사용하는지, 사용 방법, 어떤 상황에서 유용한지와 장단점에 대해.API와 OPENAPIAPI란?> Application Programming Interface의 약자로 두 소프트웨어 구성 요소가 서로 통신할 수 있게하는 메커"
host: velog.io
favicon: https://static.velog.io/favicons/favicon-32x32.png
image: https://images.velog.io/velog.png
```

```cardlink
url: https://swagger.io/docs/specification/v3_0/paths-and-operations/
title: "Paths and Operations"
host: swagger.io
```

```cardlink
url: https://learn.microsoft.com/en-us/azure/architecture/best-practices/api-design#implement-data-pagination-and-filtering
title: "Web API Design Best Practices - Azure Architecture Center"
description: "Learn how to apply best practices for designing RESTful web APIs that support platform independence and loose coupling for service evolution."
host: learn.microsoft.com
image: https://learn.microsoft.com/en-us/media/open-graph-image.png
```
