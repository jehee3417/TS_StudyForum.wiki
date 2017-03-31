안녕하세요 스프링 팬 여러분! 이번 글에서는 다가오는 스프링 프레임워크5에 포함된 Spring MVC와 Spring WepFlux로 구현된 SSE(Server Sent Event)를 살펴보겠습니다.


    Sever Sent Event란?
    HTML5가 등장하기 전까지는 HTML에 서버 푸시를 위한 표준화된 기술이 없었기 때문에 웹에서 실시간 정보를 받아와야 할 때 외부 플러그인
    을 이용하거나 서버 푸시를 흉내 낸 Ajax 폴링(polling) 기법 등을 사용했습니다. 

    하지만 플러그인 종속적인 웹은 해당 플러그인을 설치해야 한다는 불편함이 있으며 폴링처럼 주기적인 요청을 통한 구현은 쓸모없는 요청의 
    발생으로 인한 대역폭의 낭비가 불가피하였습니다. 

    Server-Sent Events(SSE)는 이러한 문제 없이 서버가 필요할 때마다 클라이언트에게 데이터를 줄 수 있게 해주는 서버 푸시 기술입니다.

SSE는 단방향 통신으로 별도의 프로토콜 없이 HTTP를 통해 통신합니다. 표준 기술답게 대부분의 브라우저가 지원하며, 구현이 간편하다고 할수있습니다.

WebSocket과 비슷한 면이 있지만, 서로 장단점이 있음으로 어느 쪽이 더 좋다 라고는 말할 수 없습니다.

먼저 [https://start.spring.io/](https://start.spring.io/)에서 기본적인 틀을 만들어 가도록 하겠습니다. 이번 글에서는 [IntelliJ IDEA](https://www.jetbrains.com/idea/)를 사용합니다.(30일 무료버전)


![](https://github.com/jehee3417/TS_StudyForum/blob/master/img/sse/sse1.PNG)



