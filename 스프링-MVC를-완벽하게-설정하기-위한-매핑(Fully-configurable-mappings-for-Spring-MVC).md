몇 주 전에 필자는 스프링 부트를 포함하지않는 스프링 MVC 애플리케이션에 스프링 부트 Actuator의 기능을 구현하려고 했습니다. 엔드 포인트 자체를 개발하는 것은 매우 간단합니다. 그러나 어려운 점은 Actuator처럼 속성 파일에서 매핑을 구성 하는 것입니다. 지금부터 이것을 코드에서 어떻게 행해지는지 자세히 알아보겠습니다.


### Standard MVC

#### 사용법
스프링 MVC에서 @Controller 어노테이션이 있는 클래스의 메소드는 @RequestMapping 어노테이션을 사용할 수 있습니다. 이 어노테이션은 value 속성으로 어느 경로에서 호출 할 수 있는지 정의합니다.

이 경로는 고정할 수 도 있지만, 값을 정의하는 것 또한 가능합니다. "/user/{id}" 이것은 런타임 시에 값이 채워집니다. 이러한 경우, 파라미터는 다음과 같이 @PathVariable를 통하여 매핑되어야만 합니다.

    @RequestMapping(path = "/user/{id}", method = arrayOf(RequestMethod.GET))
    fun getUser(@PathVariable("id") id:String) = repository.findUserById(id)


REST API에 적응하는 동안 구성에 관한 몆가지 제한 사항이 있습니다.
 * 이러한 패턴은 개발 중에 설정되며 나중에 변경되지 않습니다.
 * 매개변수의 값의 정의는 런타임중에 발생해야합니다.

#### 이행
위와 같이 @Controller 클래스의 매핑은 DefaultAnnotationHandlerMapping 클래스를 통해 컨텍스트를 시작할 때 등록됩니다. 컨텍스트에 등록 된 기본 bean이 있습니다. 이 내용은 다음 다이어그램에서 요약됩니다.

![그림1](https://blog.frankel.ch/assets/resources/fully-configurable-mappings-spring-mvc/defaultannotationhandlermapping.png)

기본적으로 이러한 매핑은 @Controller 클레스에서만 적용됩니다. 좀더 구체적으로(엄격하게) 설명하자면, 다음 Javadoc을 인용하겠습니다.

    어노테이션이 달린 컨트롤러는 일반적으로 타입 레벨에서 컨트롤러 스테레오 타입으로 표시됩니다. RequestMapping은 타입 레벨에서 적
    용될 때 그렇게 필요하지는 않습니다. 그러나 Controller는 RequestMapping이 타입 레벨에 없는 경우, 메소드 레벨에서 
    RequestMapping 어노테이션을 감지하는 데 필요합니다.

### Actuator

#### 사용법
스프링 부트 Actuator는 application.properties 파일의 각 엔드 포인트와 연관된 경로를 구성하거나 부트 구성을 위한 대체 방법을 사용할 수 있도록합니다.

예를 들어 메트릭스 엔드포인트는 기본적으로 메트릭스 경로를 통해 사용할 수 있습니다. 그러나 이것을 완전히 다른 경로로 구성 할 수 있습니다.

    endpoints.metrics.id=mymetrics

또한 Actuator 엔드포인트는 기본적으로 루트 경로 아래에서 직접 액세스 할 수 있습니다. 그러나 이것은 전용 하위 컨텍스트에서 그룹화 할 수 있습니다.

    management.context-path=/manage

위의 구성으로 메트릭스 엔드 포인트를 이제 /manage/mymetrics 아래에서 사용할 수 있습니다.

#### 이행
추가적인 Actuator 엔드포인트는 반드시 MvcEndpoint 인터페이스를 구현해야합니다. @RequestMapping 된 메소드는 아래의 표준 컨트롤러와 똑같은 방식으로 작동합니다. Spring 컨텍스트에서 dedicated handler mapping과 EndpointHandlerMapping을 통해 이 작업을 수행 할 수 있습니다.

    Endpoint.getId()를 통해 Endpoint를 URL에 매핑하는 HandlerMapping입니다. @RequestMapping의 의미는 일반 @Controller와 동일해
    야하지만 엔드포인트에 @Controller 어노테이션을 추가하면 안됩니다. 
클래스 계층 구조는 다음과 같습니다.

![그림2](https://blog.frankel.ch/assets/resources/fully-configurable-mappings-spring-mvc/mvcendpoint.png)

이 다이어그램은 스프링 부트와 스프링 부트가 아닌게 무엇인지 보여줍니다.

### 결론

Actuator 엔드 포인트는 @RequestMapping을 처리하기 위해 기존의 스프링 MVC 코드에서 일부를 재사용합니다.

전용 MVC 컨트롤러와 스프링 부트 Actuator 엔드포인트의 클래스 계층을 분리하기 위해 전용 매핑 클래스에서 수행됩니다. Spring MVC에서 완벽하게 설정 가능한 매핑을 달성하기 위해, 이것은 코드 스터디의 일부이며, 완전히 구성 가능한 매핑을 원할 경우 적용하는 것을 반복해야합니다.

[출처: https://blog.frankel.ch/fully-configurable-mappings-spring-mvc/#gsc.tab=0](https://blog.frankel.ch/fully-configurable-mappings-spring-mvc/#gsc.tab=0)