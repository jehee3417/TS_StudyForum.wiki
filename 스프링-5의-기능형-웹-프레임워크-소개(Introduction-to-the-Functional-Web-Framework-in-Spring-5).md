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