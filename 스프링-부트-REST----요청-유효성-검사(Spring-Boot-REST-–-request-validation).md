![](https://lmonkiewicz.com/wp-content/uploads/2017/04/3425223559_b8c6be27d6-e1492176363192.jpg)

이제는 REST 엔드포인트를 만드는게 유명해졌습니다. 마이크로서비스, APi, 프론트 자바스크립트 앱을 위한 간단한 백엔드 어플케이션 등 이러한 모든 것들은 흔히 통신에 REST를 사용합니다. 그러나 종종 이러한 요청에 오류가 있을 수 도 있습니다. 잘못된 형식, 필수 매개 변수 누락, 속성 누락 등 이러한 문제를 어떻게 처리할까요? 같이 봅시다!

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

우리는 이제 InRange 어노테이션을 필드에 넣기만 하면 됩니다. 간단하고 보기도 좋습니다.

## 복잡한 조건부 유효성 검사(Complex, conditional validation)
때때로 필드검증에 의한 간단한 필드로는 충분하지 않은 경우가 있습니다. 때로는 다른 필드 값에 따라 필드 값을 확인해야합니다. 이것 또한 가능합니다.

주소를 확인하려고한다고 가정 해 봅시다. 이름을 비워 둘 수 없으며, 회사 주소인 경우 회사 세금이 제공되어야한다고 가정 해보겠습니다.

어노테이션은 아래처럼 간단합니다.

	@Target({ElementType.TYPE, ElementType.METHOD, ElementType.FIELD, ElementType.PARAMETER})
	@Retention(RetentionPolicy.RUNTIME)
	@Documented
	@Constraint(validatedBy = { IsCorrectAddressValidator.class })
	public @interface IsCorrectAddress {
	    String message() default "Address is incorrect";
	 
	    Class<?>[] groups() default {};
	 
	    Class<? extends Payload>[] payload() default {};
	}


그러나 우리의 검증기는 내부에 더 많은 로직을 가지고 있기 때문에 조금 더 복잡합니다.

	public class IsCorrectAddressValidator implements ConstraintValidator<IsCorrectAddress, Address> {
	    @Override
	    public void initialize(IsCorrectAddress constraintAnnotation) {
	 
	    }
	 
	    @Override
	    public boolean isValid(Address value, ConstraintValidatorContext context) {
	        if (value == null) return true;
	 
	        if (value.getName() == null || value.getName().isEmpty()) {
	            context.disableDefaultConstraintViolation();
	            context.buildConstraintViolationWithTemplate("Name is required")
	                    .addPropertyNode("name").addConstraintViolation();
	            return false;
	        }
	 
	        if (value.isCompany()){
	            if (value.getTaxId() == null || value.getTaxId().isEmpty()) {
	                context.disableDefaultConstraintViolation();
	                context.buildConstraintViolationWithTemplate("TaxId is required for company address")
	                    .addPropertyNode("taxId").addConstraintViolation();
	                return false;
	            }
	        }
	        return true;
	    }
	}


위 대부분의 복잡성은 각 오류에 대한 사용자 정의 오류 메시지의 정의에서 비롯됩니다. 복잡한 다중 필드 유효성 검사에 하나의 오류 메시지 만 사용하는 것은 좋지 않습니다. 유효성 검사기에 사용자 지정 오류 메시지를 추가하려면 먼저 disableDefaultConstraintViolation() 메서드를 사용하여 기본 오류 메시지를 사용하지 않도록 설정해야합니다. 그런 다음 메시지를 추가하고 오류가 발생한 필드를 설명 할 수도 있습니다.

## 다른 목적을 위한 유효성 검사(Different validation for different endpoint)
검증의 또 다른 경우는 동일한 컨텍스트에서 동일한 개체를 사용할 수 있다는 것입니다. 예를 들어 생성과 업데이트 등에서 업데이트를 위해서는 객체의 null이 아닌 ID가 필요합니다. id를 만들려면 null이어야합니다. JSR303 어노테이션의 groups 매개 변수를 사용하여 이 작업을 수행 할 수 있습니다. 아이디어는 메서드가 없는 인터페이스로 소수의 그룹을 정의한다는 것입니다. 그런 다음 각 어노테이션에 대해 이 어노테이션이 활성화되어야하는 그룹을 설정합니다.

다음의 간단한 예제를 보십시오.

	public class User {
	 
	    @NotNull(groups = Existing.class)
	    @Null(groups = New.class)
	    private Long id;
	 
	    @NotNull(
	        message = "First name is required",
	        groups = {Existing.class, New.class}
	    )
	    private String firstName;
	 
	    @NotNull(groups = {Existing.class, New.class})
	    private String lastName;
	 
	    @NotNull(groups = {Existing.class, New.class})
	    @InRange(
	        min=18,
	        message = "User must be at least 18 years old",
	        groups = {Existing.class, New.class}
	    )
	    private Integer age;
	 
	 
	 
	 
	    public interface Existing {
	    }
	 
	    public interface New {
	    }
	}

이제 우리는 스프링을 사용할 그룹을 지정해야합니다. Valid 어노테티션 대신 유효성검사 어노테이션으로 이를 수행합니다.

    @PostMapping
    public ResponseEntity<?> createUser(@Validated(User.New.class) @RequestBody User user) {
        // ...
    }

## 사용자 지정 에러 응답(Custom error response)
이제 우리는 모든 종류의 에러를 감지할 수 있습니다. 하지만 다른 사람에게 무엇이 잘못되었거나 간단한 상태 코드인지 알려주는 것이 좋을 것입니다. 한 줄의 메시지만으로는 충분하지 않을 수도 있고 우리의 형식에서는 JSON 형식으로 반환 할 수도 있습니다. 이를 위해 컨트롤러에 에러 처리를 추가 할 수 있습니다.

    @ExceptionHandler
    @ResponseStatus(HttpStatus.BAD_REQUEST)
    public ErrorResponse handleException(MethodArgumentNotValidException exception) {
 
        String errorMsg = exception.getBindingResult().getFieldErrors().stream()
                .map(DefaultMessageSourceResolvable::getDefaultMessage)
                .findFirst()
                .orElse(exception.getMessage());
 
        return ErrorResponse.builder().message(errorMsg).build();
    }


위 예제에서 JSR303 유효성 검사에서 던져진 예외를 "catch"하고, 모든 필드 오류를 추출하고, 첫 번째 오류를 추출하고 나중에 JSON으로 직렬화하여 응답으로 반환 할 자체 응답 객체를 빌드 할 수 있습니다.

## 정리
스프링 컨트롤러에 유효성 검사를 추가하는 것은 쉽습니다. 이 작업에서 자체 프레임 워크를 만들 필요가 없이 모든 것이 내장되어 있고, 사용할 준비가 되어 있으며, 중요한 것은 프로젝트의 필요에 맞게 확장하고 사용자 정의하기가 쉽기 때문입니다.


위의 예제 코드는 GitHub 저장소 [(https://github.com/lmonkiewicz/spring-rest-validation)](https://github.com/lmonkiewicz/spring-rest-validation)에서 찾을 수 있습니다.

[출처: https://lmonkiewicz.com/programming/get-noticed-2017/spring-boot-rest-request-validation/](https://lmonkiewicz.com/programming/get-noticed-2017/spring-boot-rest-request-validation/)