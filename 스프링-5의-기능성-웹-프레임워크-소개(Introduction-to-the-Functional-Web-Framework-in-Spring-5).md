## 1. 소개
스프링 5의 새로운 주요 기능 중 하나는 반응 원리를 사용하여 구축 된 새로운 Functional Web Framework입니다.
이 글에서는 이것이 실제로 어떻게 쓰이는지 살펴보겠습니다.

## 2. Maven Dependency
먼저 우리가 필요한 Maven Dependency가 무엇인지 정의하면서 시작하겠습니다.

	<parent>
	    <groupId>org.springframework.boot</groupId>
	    <artifactId>spring-boot-starter-parent</artifactId>
	    <version>2.0.0.BUILD-SNAPSHOT</version>
	    <relativePath/> 
	</parent>
	 
	<dependency>
	    <groupId>org.springframework.boot</groupId>
	    <artifactId>spring-boot-starter-web</artifactId>
	</dependency>
	 
	<dependency>
	    <groupId>org.springframework.boot</groupId>
	    <artifactId>spring-boot-starter-webflux</artifactId>
	</dependency>

그리고 우리는 Spring Boot의 스냅샷(베타)버전 또한 사용할 것 입니다. Spring snapshot repository를 추가하는 것을 잊지마세요. 

	<repositories>
	    <repository> 
	        <id>repository.spring.snapshot</id> 
	        <name>Spring Snapshot Repository</name> 
	        <url>http://repo.spring.io/snapshot</url> 
	    </repository>
	</repositories>

## 3. 기능성 웹 프레임워크(Functional Web Framework)
시작하기에 앞서, 우리는 새로운 프레임워크가 제공하는 것을 알아보겠습니다. 변화하는 패러다임의 기초를 다지기위해 이 글을 읽어보는 것도 좋은 생각입니다.

이 프레임워크의 [HandlerFunction](http://docs.spring.io/spring/docs/5.0.0.M5/javadoc-api/org/springframework/web/reactive/function/server/HandlerFunction.html)와 [RouterFunction](http://docs.spring.io/spring/docs/5.0.0.M5/javadoc-api/org/springframework/web/reactive/function/server/RouterFunction.html)이라는 두 기본 구성 요소를 소개합니다. 둘다
 [org.springframework.web.reactive.function.server](http://docs.spring.io/spring/docs/5.0.0.M5/javadoc-api/org/springframework/web/reactive/function/server/package-frame.html) 패키지에 위치해있습니다.

### 3.1. HandlerFunction
HandlerFunction은 들어오는 요청을 처리하고 응답을 생성하는 함수를 말합니다.

    @FunctionalInterface
    public interface HandlerFunction<T extends ServerResponse> {
        Mono<T> handle(ServerRequest request);
    }

이 인터페이스는 