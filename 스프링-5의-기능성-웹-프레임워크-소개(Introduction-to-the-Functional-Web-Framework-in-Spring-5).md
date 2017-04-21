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

### 3.3. 간단한 예시
다음은 루트 경로 "/"에 대한 요청을 처리하고 상태 200의 응답을 반환하는 간단한 예제입니다.
    RouterFunction<ServerResponse> routingFunction() {
        return route(path("/"), req -> ok().build());
    }

위 예제에서의 경로("/")는 RequestPredicate입니다. 경로 일치와 더불어 HTTP 메소드, 내용 유형 일치 등 RequestPredicates에서 사용할 수있는 여러 가지 공통적으로 사용되는 술어가 있습니다.

### 3.4. 서버에서 실행하기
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

WebTestClient에서 제공되는 bindToRouterFunction()의 도움으로 우리는 실제 서버의 구동없이 함수들을 테스트 할 수 있습니다.

    WebTestClient client = WebTestClient
      .bindToRouterFunction(routingFunction())
      .build();
    client.get().uri("/").exchange().expectStatus().isOk();

만약 우리가 서버를 실행할 준비가 되었다면, bindToServer()을 사용하여 소켓을 통해 테스트 할 수 있습니다.

    WebTestClient client = WebTestClient
      .bindToServer()
      .baseUrl("http://localhost:8080") 
      .build();
    client.get().uri("/").exchange().expectStatus().isOk();

## 5. 일반적인 웹 요청 패턴(Conventional Web Request Patterns)
이제 우리는 프레임 워크의 주요 구성 요소에 대한 기본적인 이해를 통해 기존 웹 요청 패턴에 어떻게 적용되는지 살펴 보겠습니다.

### 5.1. 간단한 GET API
다음은 “hello world”를 리턴하는 간단한 HTTP GET API입니다.

    RouterFunction router = route(GET("/test"), 
      request -> ok().body(fromObject("hello world")));
     
    @Test
    public void givenRouter_whenGetTest_thenGotHelloWorld() throws Exception {
        client.get().uri("/test").exchange()
          .expectStatus().isOk()
          .expectBody(String.class).value().isEqualTo("hello world");
    }

### 5.2. POST a Form
로그인 포스팅 양식:

    RouterFunction router = route(POST("/login"), request -> 
    request.body(toFormData()).map(MultiValueMap::toSingleValueMap)
      .map(formData -> {
          if ("baeldung".equals(formData.get("user")) 
             "you_know_what_to_do".equals(formData.get("token"))) {
    
              return ok()
                .body(Mono.just("welcome back!"), String.class)
                .block();
          }
    
          return badRequest().build().block();
      }));
    
    @Test
    public void givenLoginForm_whenPostValidToken_thenSuccess() throws Exception {
      MultiValueMap<String, String> formData = new LinkedMultiValueMap<>(2);
      formData.add("user", "baeldung");
      formData.add("token", "you_know_what_to_do");
    
      client.post().uri("/login")
        .contentType(MediaType.APPLICATION_FORM_URLENCODED)
        .exchange(BodyInserters.fromFormData(formData))
        .expectStatus().isOk()
        .expectBody(String.class)
        .value().isEqualTo("welcome back!");

multupart 데이터가 있는 양식:

    RouterFunction router = route(POST("/upload"), request -> 
    request.body(toDataBuffers()).collectList()
      .map(dataBuffers -> {
    
          AtomicLong atomicLong = new AtomicLong(0);
          dataBuffers.forEach(d -> 
            atomicLong.addAndGet(d.asByteBuffer().array().length));
    
          return ok().body(fromObject(atomicLong.toString())).block();
    
      }));
    
    @Test
    public void givenUploadForm_whenRequestWithMultipartData_thenSuccess()
    throws Exception {
    
      Resource resource = new ClassPathResource("/baeldung-weekly.png");
      client.post().uri("/upload").contentType(MediaType.MULTIPART_FORM_DATA)
        .exchange(fromResource(resource))
        .expectStatus().isOk()
        .expectBody(String.class)
        .value().isEqualTo(String.valueOf(resource.contentLength()));
    }

하나 주의해야 할 것은 지금은 multipart처리가 차단된다는 것 입니다. 현재 차단되지 않는 multipart처리의 구현을 스프링 팀에서 조사중이며, [여기서](https://jira.spring.io/browse/SPR-14546) 이 문제의 진행 상황을 알아 볼 수 있습니다.

### 5.3. RESTful API
RESTful API에서 Resource들을 조작 할 수 있습니다.

    List<Actor> actors = new CopyOnWriteArrayList<>(
            Arrays.asList(BRAD_PITT, TOM_HANKS));
           
          RouterFunction router = nest(path("/actor"),
            route(GET("/"), request -> 
              ok().body(Flux.fromIterable(actors), Actor.class))
           
            .andRoute(POST("/"), request -> 
              request.bodyToMono(Actor.class).doOnNext(actors::add)
           
            .then(ok().build())));
           
          @Test
          public void givenActors_whenAddActor_thenAdded() throws Exception {
              client.get().uri("/actor")
                .exchange()
                .expectStatus().isOk()
                .expectBody(Actor.class).list().hasSize(2);
           
              client.post().uri("/actor")
                .exchange(fromObject(new Actor("Clint", "Eastwood")))
                .expectStatus().isOk();
           
              client.get().uri("/actor")
                .exchange()
                .expectStatus().isOk()
                .expectBody(Actor.class).list().hasSize(3);
          }

앞서 언급했듯이, RouterFunctions과 RouterFunction은 연결 및 중첩 경로 기능에 대한 옵션을 제공합니다.

이 예제에서는 두 개의 라우터 함수를 중첩하여 "/actor"경로 아래에서 GET과 POST 요청을 개별적으로 처리합니다.

### 5.4. 정적 리소스 제공(Serve Static Resources)

또한 RouterFunctions는 정적 파일들을 제공하기위한 바로 가기를 지원합니다.

    RouterFunction router = resources(
      "/files/**", new ClassPathResource("files/"));
     
    @Test
    public void givenResources_whenAccess_thenGotContentHello() throws Exception {
        this.client.get().uri("/files/hello.txt")
          .exchange()
          .expectStatus().isOk()
          .expectBody(String.class).value().isEqualTo("hello");
    }

### 5.5. 필터(Filters)
RouterFunction은 handler functions를 필터링 할 수 있습니다.

    router.filter((request, next) -> {
        System.out.println("handling: " + request.path());
        return next.handle(request);
    });


그러나 위의 필터는 라우터가 라우팅한 모든 handler functions에만 적용됩니다. URL이 명시적으로 처리되지 않으면 해당 URL에 대한 요청은 필터를 통과하지 않습니다. 이 경우 URL 재작성 기능을 추가하기를 원한다고 가정하면, 위의 라우터의 필터는 도움이 되지 않습니다.

현재, 필터에서 URL을 다시 작성하려면 라우터의 필터 대신 WebFilter에서 해야합니다.

    WebHandler webHandler = toHttpHandler(routingFunction());
    HttpHandler httpHandler = WebHttpHandlerBuilder.webHandler(webHandler)
      .prependFilter(((serverWebExchange, webFilterChain) -> {
     
          ServerHttpRequest request = serverWebExchange.getRequest();
          if (request.getURI().getPath().equals("/")) {
     
              return webFilterChain.filter(
                serverWebExchange.mutate().request(builder -> 
                    builder
                      .method(request.getMethod())
                      .contextPath(request.getContextPath())
                      .path("/test"))
                      .build());
     
          } else {
              return webFilterChain.filter(serverWebExchange);
          }
      }));
     
    @Test
    public void givenIndexFilter_whenRequestRoot_thenRewrittenToTest()
      throws Exception {
        this.client.get().uri("/").exchange()
          .expectStatus().isOk()
          .expectBody(String.class).value().isEqualTo("hello world");
    }

## 6. 요약
이 글에서, 일반적인 상황에서 프레임워크가 어떻게 동작하는지 등을 간단하지만 자세한 예제를 통해 스프링5의 새로운 기능성 웹 프레임워크를 소개했습니다. 

**스프링 5.0.0.M5에서 @RequestMapping과 RouterFunction를 하나의 어플리케이션에서 같이 사용하지 마십시오.**

Reactor에 대한 기반을 다지기 때문에 반응형 프레임워크는 데이터베이스에 반응형 엑세스를 할 때 빛을 발할 것입니다. 하지만 불행히도 MongoDB같은 몇몆 NoSQL데이터베이스를 제외한 대부분의 데이터베이스는 아직 이러한 반응형 액세스를 제공하지 않습니다.

언제나 그렇듯이 전체 소스 코드는 [Github](https://github.com/eugenp/tutorials/tree/master/spring-5)에서 찾을 수 있습니다.

[출처: http://www.baeldung.com/spring-5-functional-web](http://www.baeldung.com/spring-5-functional-web)