---
date: 2026-11-19
tags:
  - Java
aliases:
  - Java Virtual Thread
  - 자바 가상 스레드
  - 가상 스레드
---
Java Virtual Thread는 JDK 21부터 도입된 경량 스레드 모델이다.  
OS 스레드가 아닌 JVM이 직접 스케줄링하여 소수의 플랫폼 스레드 위해서 다중화되어 실행된다.  
블로킹 I/O 환경에서 복잡한 비동기 코드없이도 높은 처리량을 보장할 수 있다.  

## 요약

- 높은 처리량을 높이기 위해서 기존에는 [[Reactive Programming]]과 같은 방식을 사용했지만,
- `가상 스레드` 를 사용하면 Reactive Programming 이 추구하는 Non-blocking을 통한 효율적인 자원 사용이 가능해진다.
- `가상 스레드` 가 [[JVM]] 내부에서 알아서 스케줄링 해주기 때문에 **가상 [[Thread Pool|스레드 풀]]** 을 사용하지 않는다.
- Reactive Programming 보다 가독성 좋은 코드를 유지할 수 있고, 기존 스레드와 동일하게 동작하므로 디버깅이 용이하다.

## 도입 배경

아래 설명은 JDK 21 이후 출시된 Virtual Thread가 아닌 전통적인 Java의 Thread이다.  

![[java-thread#자바의 스레드|자바의 스레드]]

해당 방식은 처리량에 제약이 생기기에 높은 트패픽을 감당하기에 한계가 있다.  

> [!NOTE] 처리량 제약이 있는 이유
> - 기본적인 웹 Request 처리 방식은 Thread Per Request (하나의 요청/하나의 스레드)
> - 처리량을 높이려면 스레드가 더 많이 필요하지만, 그렇다고 해서 스레드를 무한정 늘릴 수 없다.  

Thread에서 I/O 작업을 처리할 때 Blocking이 발생한다. 
이 때 작업을 처리하는 시간보다 대기하는 시간이 길기에 스레드를 효율적으로 활용하지 못한다.  
이러한 문제점을 해결하기 위해 [[Reactive Programming]]을 주로 사용한다.  

- 해당 방식은 코드를 작성하고 이해하는 비용이 높다.
- Reactive 하게 동작하는 라이브러리 지원을 필요로 한다.

> [!NOTE] Reactive Programming이 어려운 이유
> - 자바는 스레드 중심으로 구성
> - Exception Strack Trace, Debugger, Profiling 모두 스레드 기반
> - Reactive할 때 작업이 여러 스레드를 거쳐 처리되는데, 컨텍스트 확인이 어려워 디버깅이 복잡

## VirtualThread가 해결한 문제

- 애플리케이션의 높은 처리량 확보
- ==Blocking 발생시 내부 스케줄링을 통해 다른 작업을 처리==
- 기존 스레드 구조를 그대로 사용 가능

## Virtual Thread 구조

Virtual Thread는 OS 스레드를 감싼 구조가 아니기에 애플리케이션 코드는 가상 스레드 풀 없이 사용한다.  
또한 JVM 자체적으로 가상 스레드와 OS 스레드 사이를 연결하는 스케줄링을 수행한다. (mount/amount)

기존에 플랫폼 스레드라고 하던 부분을 Carrier 스레드라고 한다. (가상 스레드를 실제 OS 스레드로 연결)

```mermaid
flowchart LR
    subgraph JVM["JVM"]
        direction LR

        APP["Application"]

        subgraph VT["Virtual Threads"]
            direction TB
            VT1["Virtual Thread"]
            VT2["Virtual Thread"]
            VT3["Virtual Thread"]
            VT4["Virtual Thread"]
            MORE["⋮"]

            VT1 ~~~ VT2 ~~~ VT3 ~~~ VT4 ~~~ MORE
        end

        subgraph FJP["Fork/Join Pool"]
            direction TB
            CT1["Carrier Thread"]
            CT2["Carrier Thread"]
            CT3["Carrier Thread"]
        end

        APP --- VT
        VT --- FJP
    end

    subgraph OS["OS"]
        direction TB
        OT1["OS Thread"]
        OT2["OS Thread"]
        OT3["OS Thread"]
    end

    CT1 --- OT1
    CT2 --- OT2
    CT3 --- OT3

    classDef virtual fill:#F5C542,stroke:#D4A017,color:#181818
    class VT1,VT2,VT3,VT4 virtual
```

- blocking 발생시 virtual thread는 carrier thread로부터 unmount된다
- 이 때 놀게되는 carrier thread는 다른 virtual thread와 연결

![](https://findstar.pe.kr/images/posts/java/virtual-thread/virtual-thread-mount-and-unmount.png)

### 자원 사용량 비교

|             | 플랫폼 스레드                 | 가상 스레드         |
| ----------- | ----------------------- | -------------- |
| 메타 데이터 사이즈  | 약 2kb(OS별로 차이있음)        | 200~300 B      |
| 메모리         | 미리 할당된 Stack 사용         | 필요시 마다 Heap 사용 |
| 컨텍스트 스위칭 비용 | 1~10us (커널영역에서 발생하는 작업) | ns (or 1us 미만) |

## Java에서의 사용법

```java
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;

public class Main {
    public static void main(String[] args) throws Exception {
        run();
    }

    public static void run() throws Exception {
         
         // Virtual Thread 방법 1
         Thread.startVirtualThread(() -> {
	        System.out.println("Hello Virtual Thread");
         });
         
         // Virtual Thread 방법 2
         Runnable runnable = () -> System.out.println("Hi Virtual Thread");
         Thread virtualThread1 = Thread.ofVirtual().start(runnable);
         
         // Virtual Thread 이름 지정
         Thread.Builder builder = Thread.ofVirtual().name("JVM-Thread");
         Thread virtualThread2 = builder.start(runnable);
         
         // 스레드가 Virtual Thread인지 확인하여 출력
         System.out.println("Thread is Virtual? " + virtualThread2.isVirtual()); 
         
         // ExecutorService 사용
         try (ExecutorService executorService = Executors.newVirtualThreadPerTaskExecutor()) {
            for (int i = 0; i <3; i++) {
                executorService.submit(runnable);
            }
         }
    }
}
```

## Spring에서의 사용법

Spring Boot (MVC) 3.2 버전부터 아래 설정값을 `true`로 변경만 하면 가상 스레드를 사용할 수 있다.  

```yaml
spring:
  threads:
    virtual:
      enabled: true
```

만약 3.2 버전보다 낮은 환경이라면 직접 Executor Bean을 등록시켜주자.  

```java
// Web Request 를 처리하는 Tomcat 이 Virtual Thread를 사용하여 유입된 요청을 처리하도록 한다.
@Bean
public TomcatProtocolHandlerCustomizer<?> protocolHandlerVirtualThreadExecutorCustomizer() 
{
  return protocolHandler -> {
    protocolHandler.setExecutor(Executors.newVirtualThreadPerTaskExecutor());
  };
}

// Async Task에 Virtual Thread 사용
@Bean(TaskExecutionAutoConfiguration.APPLICATION_TASK_EXECUTOR_BEAN_NAME)
public AsyncTaskExecutor asyncTaskExecutor() {
  return new TaskExecutorAdapter(Executors.newVirtualThreadPerTaskExecutor());
}
```

## Virtual Thread 사용시 주의 사항

### 개별 작업에 가상 스레드를 할당

Virtual Thread는 기존 Platform Thread Pool처럼 제한된 수의 스레드를 여러 작업에서 재사용하는 것이 아니라, 각각의 동시성 작업에 독립적으로 할당하는 방식으로 사용해야 한다.

```java
// 잘못된 예시 (가상 스레드를 100개 생성하고 사용)
ExecutorService executor = Executors.newFixedThreadPool(
    100,
    Thread.ofVirtual().factory()
);

// 적절한 예시 (Task별로 가상 스레드를 생성하고 할당)
ExecutorService executor =
    Executors.newVirtualThreadPerTaskExecutor();
```

### ThreadLocal에 값비싼 객체를 캐싱하지 않는다  

- Virtual Thread도 [[ThreadLocal]]을 지원한다. 
- 하지만 작업별로 스레드를 생성하고 종료한다.
- 그렇기에 ThreadLocal에 고비용 객체를 캐싱하더라도 작업 간 재사용이 불가능하다.
- 이는 객체 생성 비용, 힙 메모리 사용량 및 GC 부담을 증가시킬 수 있다.
- 따라서 컨텍스트 관리 용도로는 사용할 수 있지만, 고비용 객체의 작업 간 재사용을 목적으로 사용해서는 안 된다.

```java
// 기존 방식: 비싼 객체를 내부에 init
private static final ThreadLocal<SimpleDateFormat> FORMATTER =
    ThreadLocal.withInitial(
        () -> new SimpleDateFormat("yyyy-MM-dd")
    );
```

Thread-Safe한 객체라면 여러 스레드에서 공유하는 방식이 적합하다.  

```java
private static final DateTimeFormatter FORMATTER =
    DateTimeFormatter.ofPattern("yyyy-MM-dd");
```


### `synchronized` 키워드 사용 

- synchronized 키워드를 사용한 코드 블럭 안에서 blocking IO작업을 수행하는 경우에는 가상 스레드 를 unmount 할 수 없음 (가상 스레드의 이점을 누릴 수가 없는 구조)
- **synchronized**가 필요한 경우 자바의 동시성 유틸리티에 있는 **lock** 을 사용하자. 이렇게 되면 pinning의 영향에서 벗어날 수 있다.
- Pinning 발생 여부는 JFR의 `jdk.VirtualThreadPinned` 이벤트를 통해 탐지할 수 있다.
- JDK 21에서는 `-Djdk.tracePinnedThreads` JVM 옵션을 통해서도 탐지할 수 있다.
    - [해당 JVM 옵션은 JDK 24부터 제거되었다.](https://www.infoq.com/articles/virtual-threads-after-jdk24/)

> [!INFO] JDK 24부터 해결된 Pinning 문제
> JDK 24에서 JEP 491이 도입되면서 `synchronized`로 인한 Pinning 문제가 해결되었다.
>
> - 기존에는 [[Java Monitor|Monitor]]의 소유권을 Carrier Thread와 연관 지어 관리했기 때문에 가상 스레드를 Unmount할 수 없었다.
> - 개선 이후에는 가상 스레드가 Carrier Thread와 독립적으로 Monitor의 소유권을 유지할 수 있다.
> - 따라서 `synchronized` 블록 내부에서 Blocking I/O가 발생하더라도 가상 스레드를 Unmount할 수 있다.
> - JDK 25에서는 Pinning을 방지하기 위해 `synchronized`를 `ReentrantLock`으로 변경할 필요가 없다.
>
> 단, Monitor에 대한 Lock 경합은 여전히 발생하며, Native Method 호출 등으로 인한 Pinning도 발생할 수 있다.
>
> 참고: [JEP 491: Synchronize Virtual Threads without Pinning](https://openjdk.org/jeps/491)

## 성능 차이

- 가상 스레드는 빠른게 아니다, 오히려 기존 플랫폼 스레드보다 느릴 수 있다.
	- 대표적으로 Blocking이 발생하지 않는 단순 작업은 기존 플랫폼 스레드가 처리량이 높을 수 있다.  
	- Blocking이 발생하는 경우에는 가상스레드가 처리량이 
	- Virtual Thread Scheduling을 위한 오버헤드가 발생하기 때문이다.  
- 다만, 높은 트래픽 환경에서는 높은 처리량을 수행할 수 있다.  

성능 차이 비교글은 [해당 글](https://findstar.pe.kr/2023/07/02/java-virtual-threads-2/) 참고


%%%%
## 출처 및 참고자료

```cardlink
url: https://www.youtube.com/watch?v=vQP6Rs-ywlQ
title: "JDK 21의 신기능 Virtual Thread 알아보기 (안정수 James)"
description: "[2023.12.12. 제4회 Kakao Tech Meet 발표]JDK 21(LTS)에서 소개된 새로운 기능 중 주목받고 있는 Virtual Thread에 대해서 소개합니다. Virtual Thread가 탄생한 배경과 목적, 구조, 사용법, 주의사항에 대해서도 알아봅니다.#kaka..."
host: www.youtube.com
favicon: https://www.youtube.com/s/desktop/444d69ff/img/favicon_32x32.png
image: https://i.ytimg.com/vi/vQP6Rs-ywlQ/hqdefault.jpg
```

```cardlink
url: https://findstar.pe.kr/2023/04/17/java-virtual-threads-1/
title: "Virtual Thread란 무엇일까? (1)"
description: "Software Developer, I love code."
host: findstar.pe.kr
favicon: https://findstar.pe.kr/images/favicon/favicon-196x196.png
image: https://findstar.pe.kr/images/posts/java/virtual-thread/project-loom-logo.png
```

```cardlink
url: https://techblog.lycorp.co.jp/ko/about-java-virtual-thread-1
title: "Java 가상 스레드, 깊이 있는 소스 코드 분석과 작동 원리 1편 - 생성과 시작"
description: "들어가며Java의 가상 스레드(virtual thread)는 효율적인 동시성 애플리케이션을 개발하기 위해 설계된 경량 스레드입니다. 기존의 Java 스레드 모델과 비교해 더 적은 ..."
host: techblog.lycorp.co.jp
image: https://techblog.lycorp.co.jp/static/c07a73837d2235807f0e54d16f9371e4/7d66e/9c34ecf3f93f4c4d8f52c70d07862bf1.png
```

```cardlink
url: https://chatgpt.com/share/6b0eb8b6-f914-83ee-9710-02a9ba93f848
title: "가상 스레드 검증 비교"
description: "전체적으로 JDK 21 기준으로는 올바르게 정리했지만, 일부 표현을 보완할 필요가 있다. 특히 synchronized와 관련된 주의 사항은 JDK 24에서 JEP 491이 도입되면서 크게 달라졌기 때문에 JDK 25에서는 그대로 적용되지 않는다. Oracle의 Virtual Threads Adoption Guide와 OpenJDK의 JEP를 기준으로..."
host: chatgpt.com
image: https://ogimg.chatgpt.com/conversation/6b0eb8b6-f914-83ee-9710-02a9ba93f848/conversation_native_copy_v1.png?renderer=lightweight&backend=resvg
```
