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

이 인터페이스는 기본적으로 서블릿과 상당히 비슷한 Function<Request, Response<T>>입니다. 표준 서블릿인
 Servlet.service(ServletRequest req, ServletResponse res)과 비교하자면, HandlerFunction이 사이드 이펙트로부터 자유롭고, 테스트 하기 쉬우며, 재사용도 편리합니다.

### 3.2. RouterFunction
RouterFunction은 @RequestMapping 어노테이션을 대체할 수 있습니다. 이것은 들어오는 요청을 handler functions으로 경로를 지정하는대 사용합니다.

    @FunctionalInterface
    public interface RouterFunction<T extends ServerResponse> {
     
        Mono<HandlerFunction<T>> route(ServerRequest request);
     
        // ...
     
    }

일반적으로, 라우터 함수를 사용하는 대신에 라우팅 헬퍼 함수인 RouterFunctions.route()를 임포트하고 RequestPredicate를 적용하여 요청을 라우팅 할 수 있습니다. 속성이 일치하면 두 번째 인수인 handler function이 리턴됩니다.

    public static <T extends ServerResponse> RouterFunction<T> route(
      RequestPredicate predicate,
      HandlerFunction<T> handlerFunction)

RouterFunction을 반환하면 route()를 연결하고 중첩하여 강력하고 복잡한 라우팅 체계를 구축 할 수 있습니다.

### 3.3. 빠른 예시
다음은 루트 경로 "/"에 대한 요청을 처리하고 상태 200의 응답을 반환하는 간단한 예제입니다.
    RouterFunction<ServerResponse> routingFunction() {
        return route(path("/"), req -> ok().build());
    }

위 예제에서의 경로("/")는 RequestPredicate입니다. 경로 일치와 더불어 HTTP 메소드, 내용 유형 일치 등 RequestPredicates에서 사용할 수있는 여러 가지 공통적으로 사용되는 술어가 있습니다.

### 3.4. Running on a Server
서버에서 이 함수들을 실행할 때, 우리는 요청을 처리하기 위해 HttpHandler에 RouterFunction을 래핑 할 수 있습니다. HttpHandler는 Spring 5.0 M1에서 소개된 반응적인 추상화입니다. 이 추상화를 통해 Reactor Netty와 Servlet 3.1 버전 이상과 같은 반응성 런타임에서 코드를 실행할 수 있습니다.

다음 코드를 사용하여 임베디드 Tomcat에서 함수를 실행할 수 있습니다.

    HttpHandler httpHandler = RouterFunctions.toHttpHandler(routingFunction());
   
    Tomcat tomcat = new Tomcat();
    Context rootContext = tomcat.addContext("", System.getProperty("java.io.tmpdir"));
    ServletHttpHandlerAdapter servlet = new ServletHttpHandlerAdapter(httpHandler);
    HttpServlet servlet = new ServletHttpHandlerAdapter(httpHandler);
    Tomcat.addServlet(rootContext, "httpHandlerServlet", servlet);
    rootContext.addServletMappingDecoded("/", "httpHandlerServlet");
    TomcatWebServer server = new TomcatWebServer(tomcat);
    server.start();

또한 Tomcat 9와 같은 Servlet 3.1버전 이상을 지원하는 독립형 서블릿 컨테이너에 이 기능을 배포 할 수 있습니다.

다음 코드와 마찬가지로 ServletHttpHandlerAdapter를 확장 한 서블릿에 RouterFunction을 래핑 할 수 있습니다. 

    public class RootServlet extends ServletHttpHandlerAdapter {
     
        public RootServlet() {
            this(WebHttpHandlerBuilder
              .webHandler(toHttpHandler(routingFunction()))
              .prependFilter(new IndexRewriteFilter())
              .build());
        }
     
        RootServlet(HttpHandler httpHandler) {
            super(httpHandler);
        }
      
        //...
     
    }

그런 다음 Servlet을 Bean으로 등록하십시오.

    @Bean
    public ServletRegistrationBean servletRegistrationBean() throws Exception {
        HttpHandler httpHandler = WebHttpHandlerBuilder
          .webHandler(toHttpHandler(routingFunction()))
          .prependFilter(new IndexRewriteFilter())
          .build();
       ServletRegistrationBean registrationBean
          = new ServletRegistrationBean<>(new RootServlet(httpHandler), "/");
        registrationBean.setLoadOnStartup(1);
        registrationBean.setAsyncSupported(true);
        return registrationBean;
    }

아니면 Web.xml에 등록 할 수도 있습니다.

    <servlet>
        <servlet-name>functional</servlet-name>
        <servlet-class>com.baeldung.functional.RootServlet</servlet-class>
        <load-on-startup>1</load-on-startup>
        <async-supported>true</async-supported>
    </servlet>
    <servlet-mapping>
        <servlet-name>functional</servlet-name>
        <url-pattern>/</url-pattern>
    </servlet-mapping>


우리가 spring-boot-starter를 사용하고 있을 때, (spring-boot-starter-web에 포함 된 embedded-tomcat : spring-boot-starter-tomcat을 제외하고)제공된 종속성 javax.servlet.javax.servlet-api를 추가하면 더 좋은 결과를 얻을 수 있습니다.

## 4. Testing
기능적 웹 프레임 워크에 대한 새로운 테스트 방법은 Spring 5에서도 소개되었습니다. WebTestClient는 spring-webflux 통합테스트 지원의 기초로 사용됩니다.

