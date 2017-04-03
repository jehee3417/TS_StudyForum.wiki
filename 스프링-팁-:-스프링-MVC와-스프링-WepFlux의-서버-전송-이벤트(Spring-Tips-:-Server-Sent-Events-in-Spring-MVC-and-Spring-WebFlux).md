안녕하세요 스프링 팬 여러분! 이번 글에서는 다가오는 스프링 프레임워크5에 포함된 Spring MVC와 Spring WepFlux로 구현된 SSE(Server Sent Event)를 살펴보겠습니다.


    Sever Sent Event란?
    HTML5가 등장하기 전까지는 HTML에 서버 푸시를 위한 표준화된 기술이 없었기 때문에 웹에서 실시간 정보를 받아와야 할 때 외부 플러그인
    을 이용하거나 서버 푸시를 흉내 낸 Ajax 폴링(polling) 기법 등을 사용했습니다. 

    하지만 플러그인 종속적인 웹은 해당 플러그인을 설치해야 한다는 불편함이 있으며 폴링처럼 주기적인 요청을 통한 구현은 쓸모없는 요청의 
    발생으로 인한 대역폭의 낭비가 불가피하였습니다. 

    Server-Sent Events(SSE)는 이러한 문제 없이 서버가 필요할 때마다 클라이언트에게 데이터를 줄 수 있게 해주는 서버 푸시 기술입니다.

SSE는 단방향 통신으로 별도의 프로토콜 없이 HTTP를 통해 통신합니다. 표준 기술답게 대부분의 브라우저가 지원하며, 구현이 간편하다고 할수있습니다.

WebSocket과 비슷하지만, 서로 장단점이 있음으로 어느 쪽이 더 좋다 라고는 말할 수 없습니다.

[https://start.spring.io/](https://start.spring.io/)에서 기본적인 틀을 만들어 가도록 하겠습니다. 
이번 글에서는 [IntelliJ IDEA](https://www.jetbrains.com/idea/)(30일 무료버전)와 [JDK 1.8버전](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html)을 사용합니다.


![그림1](https://github.com/jehee3417/TS_StudyForum/blob/master/img/sse/sse1.PNG)
_[그림1]_

먼저 일반적인 방식으로 SSE를 작성해보겠습니다. Artifact는 네이밍이므로 원하는 이름을 넣어주시면 됩니다.
저는 regular-sse로 작성하였습니다. 그리고 Dependencies에서 [Web]과 [Integration]을 선택하겠습니다. 

Spring Integration은 스프링 프레임워크의 기능에 Enterprise Integration Pattern을 지원하는 확장 기능을 제공합니다. 스프링기반 어플리케이션 내에 가벼운 메시징 기반 서비스를 제공하고, 선언적 어뎁터를 사용해 외부 시스템과의 통합을 쉽게 해줍니다. 이러한 어뎁터들은 리모팅, 메시징, 스케쥴링과 같이 스프링이 제공하는 기능들을 추상화합니다.

그리고 Generate Project를 누르면 우리가 작성한 요건대로 프로젝트가 압축파일로 다운로드됩니다.
![그림2](https://github.com/jehee3417/TS_StudyForum/blob/master/img/sse/sse2.PNG)
_[그림2]_
![그림3](https://github.com/jehee3417/TS_StudyForum/blob/master/img/sse/sse3.PNG)
_[그림3]_

압축파일을 푼 후, pom.xml파일을 IntelliJ로 실행하면 개발 환경이 갖춰집니다.

![그림4](https://github.com/jehee3417/TS_StudyForum/blob/master/img/sse/sse4.PNG)
_[그림4]_

InteliJ에서 src/main/java/com.example/ 경로 밑에 있는 클래스 파일에서 코딩을 시작하겠습니다.


![그림5](https://github.com/jehee3417/TS_StudyForum/blob/master/img/sse/sse5.PNG)
_[그림5]_

먼저 [그림5]와 같이 작성을 해줍니다. @GetMapping 어노테이션에 값이 서버의 주소값으로 적용되고, SseEmitter는 서버의 Sse통신의 지속시간을 의미합니다.

그다음 추가로 필요한 jar파일이 있기에 pom.xml파일에 [그림6]과 같이 dependency를 적용하여줍니다.

![그림6](https://github.com/jehee3417/TS_StudyForum/blob/master/img/sse/sse6.PNG)
_[그림6]_

이제 나머지 코딩을 할 차례입니다.

![그림7](https://github.com/jehee3417/TS_StudyForum/blob/master/img/sse/sse7.PNG)
_[그림7]_

inbounFlow메소드의 값은 실제 디렉토리의 경로가 되어야하며, ${HOME}은 개인의 경로를 넣어주시면 되겠습니다.

그다음 컴파일후 실행(IntelliJ기준 shift+F10)을 하여 서버를 기동합니다.

![그림8](https://github.com/jehee3417/TS_StudyForum/blob/master/img/sse/sse8.PNG)

_[그림8]_

![그림9](https://github.com/jehee3417/TS_StudyForum/blob/master/img/sse/sse9.PNG)
_[그림9]_

그림8과 같이 리눅스 환경에서 서버와 통신하게 되면, 그림9에서 보이는 것 처럼 해당 디렉토리의 파일 생성 내용 등을 서버에서 모니터링해줍니다. 

지금 작성한 것과 같은 방식이 전통적인 sse방식이며, 이번에는 다른 방식을 해보도록 하겠습니다.
다시 [https://start.spring.io/](https://start.spring.io/)에서 다음과 같이 설정을 바꿔줍시다.

![그림10](https://github.com/jehee3417/TS_StudyForum/blob/master/img/sse/sse10.PNG)
_[그림10]_

Spring Boot의 버전을 2.0.0(SNAPSHOT)으로 바꿔주고, 이번에는 Dependencies에서 [Reactive Web]과 [Integration]를 가져가겠습니다.
Artifact는 네이밍이기에 설정에 영향을 미치진 않습니다. 저는 reactive-sse라고 짓겠습니다.

이후 똑같은 방법으로 압축을 풀고 intelliJ로 pom.xml파일을 열어서 프로젝트 생성을 한 다음, 이번에도 pom.xml에 아까 적용하였던 
    <dependency>
        <groupId>org.springframework.integration</groupId>
        <artifactId>spring-integration-file</artifactId>
    </dependency>
위 dependency를 적용하여줍니다.

그리고  src/main/java/com.example/ 경로 밑에 있는 클래스 파일에 아래와 같이 코딩을 하였습니다.


![그림11](https://github.com/jehee3417/TS_StudyForum/blob/master/img/sse/sse11.PNG)
_[그림11]_

똑같이 컴파일하여 실행시켜서 서버를 구동한 후, 아까 했던 방법과 같이 리눅스 환경에서 접속을 해보겠습니다.

![그림12](https://github.com/jehee3417/TS_StudyForum/blob/master/img/sse/sse12.PNG)
_[그림12]_

처음 했던 일반적인 방법과 같이 해당 디렉토리의 파일 모니터링 기능을 하는 것을 볼 수 있습니다.

본 예제에 사용된 클래스 파일들은 Code탭의 src/sse 경로 밑에 공유해두었습니다.

본문의 출처인 [https://spring.io/blog/2017/03/08/spring-tips-server-sent-events-sse](https://spring.io/blog/2017/03/08/spring-tips-server-sent-events-sse)에 영상에서 더 자세한 설명을 제공하여 줍니다.

감사합니다.