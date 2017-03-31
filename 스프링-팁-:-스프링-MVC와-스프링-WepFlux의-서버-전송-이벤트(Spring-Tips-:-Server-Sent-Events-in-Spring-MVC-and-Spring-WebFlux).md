안녕하세요 스프링 팬 여러분! 이번 글에서는 다가오는 스프링 프레임워크5에 포함된 Spring MVC와 Spring WepFlux로 구현된 SSE(Server Sent Event)를 살펴보겠습니다.


    Sever Sent Event란?
    HTML5가 등장하기 전까지는 HTML에 서버 푸시를 위한 표준화된 기술이 없었기 때문에 웹에서 실시간 정보를 받아와야 할 때 외부 플러그인
    을 이용하거나 서버 푸시를 흉내 낸 Ajax 폴링(polling) 기법 등을 사용했습니다. 

    하지만 플러그인 종속적인 웹은 해당 플러그인을 설치해야 한다는 불편함이 있으며 폴링처럼 주기적인 요청을 통한 구현은 쓸모없는 요청의 
    발생으로 인한 대역폭의 낭비가 불가피하였습니다. 

    Server-Sent Events(SSE)는 이러한 문제 없이 서버가 필요할 때마다 클라이언트에게 데이터를 줄 수 있게 해주는 서버 푸시 기술입니다.

SSE는 단방향 통신으로 별도의 프로토콜 없이 HTTP를 통해 통신합니다. 표준 기술답게 대부분의 브라우저가 지원하며, 구현이 간편하다고 할수있습니다.

WebSocket과 비슷한 면이 있지만, 서로 장단점이 있음으로 어느 쪽이 더 좋다 라고는 말할 수 없습니다.

[https://start.spring.io/](https://start.spring.io/)에서 기본적인 틀을 만들어 가도록 하겠습니다. 
이번 글에서는 [IntelliJ IDEA](https://www.jetbrains.com/idea/)(30일 무료버전)와 [JDK 1.8버전](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html)을 사용합니다.


![](https://github.com/jehee3417/TS_StudyForum/blob/master/img/sse/sse1.PNG)

먼저 일반적인 방식으로 SSE를 작성해보겠습니다. Artifact는 네이밍이므로 원하는 이름을 넣어주시면 됩니다.
저는 regular-sse로 작성하였습니다. 그리고 Dependencies에서 [Web]과 [Integration]을 선택하겠습니다. 

Spring Integration은 스프링 프레임워크의 기능에 Enterprise Integration Pattern을 지원하는 확장 기능을 제공합니다. 스프링기반 어플리케이션 내에 가벼운 메시징 기반 서비스를 제공하고, 선언적 어뎁터를 사용해 외부 시스템과의 통합을 쉽게 해줍니다. 이러한 어뎁터들은 리모팅, 메시징, 스케쥴링과 같이 스프링이 제공하는 기능들을 추상화합니다.

그리고 Generate Project를 누르면 우리가 작성한 요건대로 프로젝트가 압축파일로 다운로드됩니다.
![](https://github.com/jehee3417/TS_StudyForum/blob/master/img/sse/sse2.PNG)
![](https://github.com/jehee3417/TS_StudyForum/blob/master/img/sse/sse3.PNG)
압축파일을 푼 후, pom.xml파일을 IntelliJ로 실행하면 개발 환경이 갖춰집니다.

![](https://github.com/jehee3417/TS_StudyForum/blob/master/img/sse/sse4.PNG)
InteliJ에서 src/main/java/com.example/ 경로 밑에 있는 클래스 파일에서 코딩을 시작하겠습니다.

먼저 



