![](https://lmonkiewicz.com/wp-content/uploads/2017/04/3425223559_b8c6be27d6-e1492176363192.jpg)

REST 엔드포인트를 작성하는 것은 꽤나 유명해졌습니다. 마이크로서비스, APi, 프론트 자바스크립트 앱을 위한 간단한 백엔드 어플케이션 등 이러한 모든 것들은 흔히 통신에 REST를 사용합니다. 그러나 종종 이러한 요청에 오류가 있을 수 도 있습니다. 잘못된 형식, 필수 매개 변수 누락, 속성 누락 등 이러한 문제를 어떻게 처리할까요? 같이 봅시다!

위에 예기했던 에러들은 대부분 간단합니다. 하지만, 그래도 역시 비지니스 로직에서 문제를 야기할 수 있고, 그것들로부터 우리의 서비스를 보호해야합니다. 가장 좋은 해결책은 빠른 속도로 실패하는 것입니다. 가능한 한 빨리 요청을 확인하고, 요청 형식에 모든 사항을 확인하고, 잘못된 경우에는 요청과 함께 비즈니스 로직을 시작하기 전에 오류를 반환하십시오. 우리는 들어오는 모든 요청이 유효한지 확인해야합니다. 이러한 접근법은 우리에게 두가지를 제공합니다. 첫째로 우리는 어쨌든간에 성공할 수 없는 요청으로 서비스를 방해하지 않습니다. 두 번째로는 비즈니스 로직에서 유효성 검사를 줄일 수 있으며, 모든 데이터가 정확하다고 가정 할 수 있습니다. 필요한 모든 것은 거기에 있을 것입니다. 이렇게하면 코드가 훨씬 단순해집니다.

## 간단한 검증
스프링은 가장 간단한 형태의 검증을 제공합니다. REST 엔드 포인트를 정의하고 PathVariable 또는 RequestParameter를 정의 할 때 특정 매개 변수가 필요한지 여부를 지정할 수 있습니다. 둘다 기본적으로 필요하지만 쉽게 변경 할 수 있습니다.

    @GetMapping("/hello/{name}")
    private String hello(@PathVariable(value = "name", required = true) String name){
        //...
    }

    @GetMapping("/name")
    private ResponseEntity<?> queryPerson(@RequestParam(value = "query", required = false) String query) {
        // ...
    }


이 간단한 어노테이션을 사용하면 Spring은 모든 요청을 검증하고, 필수 매개 변수가 없거나 잘못된 유형 일 때 400 Bad Request로 응답합니다. 예를 들어, 만약 우리가 매개 변수를 Integer로 선언하고 String형식의 값을 요청으로 보낸다면, 우리는 에러를 응답받을 것 입니다.

## Request body validation
JSON을 나태내는 복잡한 객체가 있는 요청의 경우, 요청 유효성검사가 좀 더 필요합니다.

첫째로 객체에 모든 제약 조건과 요구 사항을 주석으로 추가해야합니다. 스프링에는 [JSR 303 Bean Validation](http://beanvalidation.org/1.0/spec/)이 기본적으로 지원되므로 정말 쉽습니다. NotNull, Max, Min, Pattern 주석을 원하는 매개 변수와 함께 필드에 주석을 달기 만하면됩니다. 거기에 중첩 된 객체가있는 경우 유효한 객체 주석을이 객체가있는 필드에 추가하여 유효성을 검사해야합니다.

다음은 필드에 null체크를 추가하는 간단한 예시입니다.

    public class Message {
        @NotNull
        private String title;
        @NotNull
        private String message;
     
        // getters/setters/etc
    }

그리고 컨트롤러 끝점에 Valid annotation을 추가합니다.

@PostMapping
    public ResponseEntity<?> createMessage(@Valid @RequestBody Message message) {
        // ...
    }

## 사용자 정의 유효성 검사(Custom validators)

JSR 303 Validation은 매우 광범위하게 유효성 검사를 지원합니다. 문자열의 길이, 숫자의 최대값과 최소값, 정규식 등을 체크할 수 있습니다. 그러나 때때로, 우리는 특별한 종류의 검증이 필요합니다. 그때는 우리의 검증기와 어노테이션을 만들어야합니다.

유효성 검사기의 경우 ConstraintValidator 인터페이스를 구현해야하며 주석에서 매개 변수를 읽는 데 사용되는 initialize 메서드와 유효성 검사를 수행하는 isValid 메서드를 정의합니다. 보시다시피, 아래의 유효성 검사는 지정된 정수 값이 지정된 범위에 있는지 확인합니다.

    public class InRangeValidator implements ConstraintValidator<InRange, Integer> {
     
        private int min;
        private int max;
     
        @Override
        public void initialize(InRange constraintAnnotation) {
            this.min = constraintAnnotation.min();
            this.max = constraintAnnotation.max();
        }
     
        @Override
        public boolean isValid(Integer value, ConstraintValidatorContext context) {
            return value == null || (value >= min && value <= max);
        }
    }

어노테이션도 정말 간단합니다. Constraint annotation을 사용하여 Validator 클래스를 지정하고 사용 가능한 매개 변수, 기본값 및 기본 오류 메시지를 정의합니다.

    @Target({ElementType.METHOD, ElementType.FIELD, ElementType.PARAMETER})
    @Retention(RetentionPolicy.RUNTIME)
    @Documented
    @Constraint(validatedBy = { InRangeValidator.class })
    public @interface InRange {
        String message() default "Value is out of range";
     
        Class<?>[] groups() default {};
     
        Class<? extends Payload>[] payload() default {};
     
        int min() default Integer.MIN_VALUE;
     
        int max() default Integer.MAX_VALUE;
    }

우리는 이제 InRange어노테이션을 필드에 넣기만 하면 됩니다. 간단하고 가독성있습니다.

## 복잡한 조건부 유효성 검사(Complex, conditional validation)
