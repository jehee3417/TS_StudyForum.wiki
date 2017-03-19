# 코드 커버리지 분석기(Code Coverage Analysis)

이 페이지는 소프트웨어 테스팅 기술인 코드 커버리지 분석기 (테스트 커버리지 분석기)에 대한 완벽한 설명을 제공합니다.

### 목차
* [소개](https://github.com/jehee3417/TS_StudyForum/wiki/%EC%BD%94%EB%93%9C-%EC%BB%A4%EB%B2%84%EB%A6%AC%EC%A7%80-%EB%B6%84%EC%84%9D%EA%B8%B0(Code-Coverage-Analysis)#%EC%86%8C%EA%B0%9C)
* [구조 테스트 및 기능 테스트](https://github.com/jehee3417/TS_StudyForum/wiki/%EC%BD%94%EB%93%9C-%EC%BB%A4%EB%B2%84%EB%A6%AC%EC%A7%80-%EB%B6%84%EC%84%9D%EA%B8%B0(Code-Coverage-Analysis)#%EA%B5%AC%EC%A1%B0-%ED%85%8C%EC%8A%A4%ED%8A%B8-%EB%B0%8F-%EA%B8%B0%EB%8A%A5-%ED%85%8C%EC%8A%A4%ED%8A%B8)
* [전제](https://github.com/jehee3417/TS_StudyForum/wiki/%EC%BD%94%EB%93%9C-%EC%BB%A4%EB%B2%84%EB%A6%AC%EC%A7%80-%EB%B6%84%EC%84%9D%EA%B8%B0(Code-Coverage-Analysis)#%EC%A0%84%EC%A0%9C)
* [기본 측정 기준](https://github.com/jehee3417/TS_StudyForum/wiki/%EC%BD%94%EB%93%9C-%EC%BB%A4%EB%B2%84%EB%A6%AC%EC%A7%80-%EB%B6%84%EC%84%9D%EA%B8%B0(Code-Coverage-Analysis)#%EA%B8%B0%EB%B3%B8-%EC%B8%A1%EC%A0%95-%EA%B8%B0%EC%A4%80)
  * [Statement Coverage](https://github.com/jehee3417/TS_StudyForum/wiki/%EC%BD%94%EB%93%9C-%EC%BB%A4%EB%B2%84%EB%A6%AC%EC%A7%80-%EB%B6%84%EC%84%9D%EA%B8%B0(Code-Coverage-Analysis)#statement-coverage)
  * [Decision Coverage](https://github.com/jehee3417/TS_StudyForum/wiki/%EC%BD%94%EB%93%9C-%EC%BB%A4%EB%B2%84%EB%A6%AC%EC%A7%80-%EB%B6%84%EC%84%9D%EA%B8%B0(Code-Coverage-Analysis)#decision-coverage)
  * [Condition Coverage](https://github.com/jehee3417/TS_StudyForum/wiki/%EC%BD%94%EB%93%9C-%EC%BB%A4%EB%B2%84%EB%A6%AC%EC%A7%80-%EB%B6%84%EC%84%9D%EA%B8%B0(Code-Coverage-Analysis)#condition-coverage)
  * [Multiple Condition Coverage](https://github.com/jehee3417/TS_StudyForum/wiki/%EC%BD%94%EB%93%9C-%EC%BB%A4%EB%B2%84%EB%A6%AC%EC%A7%80-%EB%B6%84%EC%84%9D%EA%B8%B0(Code-Coverage-Analysis)#multiple-condition-coverage)
  * [Condition/Decision Coverage](https://github.com/jehee3417/TS_StudyForum/wiki/%EC%BD%94%EB%93%9C-%EC%BB%A4%EB%B2%84%EB%A6%AC%EC%A7%80-%EB%B6%84%EC%84%9D%EA%B8%B0(Code-Coverage-Analysis)#conditiondecision-coverage)
  * [Modified Condition/Decision Coverage](https://github.com/jehee3417/TS_StudyForum/wiki/%EC%BD%94%EB%93%9C-%EC%BB%A4%EB%B2%84%EB%A6%AC%EC%A7%80-%EB%B6%84%EC%84%9D%EA%B8%B0(Code-Coverage-Analysis)#modified-conditiondecision-coverage)
  * [Path Coverage](https://github.com/jehee3417/TS_StudyForum/wiki/%EC%BD%94%EB%93%9C-%EC%BB%A4%EB%B2%84%EB%A6%AC%EC%A7%80-%EB%B6%84%EC%84%9D%EA%B8%B0(Code-Coverage-Analysis)#path-coverage)
* [기타 측정 기준](https://github.com/jehee3417/TS_StudyForum/wiki/%EC%BD%94%EB%93%9C-%EC%BB%A4%EB%B2%84%EB%A6%AC%EC%A7%80-%EB%B6%84%EC%84%9D%EA%B8%B0(Code-Coverage-Analysis)#%EA%B8%B0%ED%83%80-%EC%B8%A1%EC%A0%95-%EA%B8%B0%EC%A4%80)
  *  [Function Coverage](https://github.com/jehee3417/TS_StudyForum/wiki/%EC%BD%94%EB%93%9C-%EC%BB%A4%EB%B2%84%EB%A6%AC%EC%A7%80-%EB%B6%84%EC%84%9D%EA%B8%B0(Code-Coverage-Analysis)#function-coverage)
  *  [Call Coverage](https://github.com/jehee3417/TS_StudyForum/wiki/%EC%BD%94%EB%93%9C-%EC%BB%A4%EB%B2%84%EB%A6%AC%EC%A7%80-%EB%B6%84%EC%84%9D%EA%B8%B0(Code-Coverage-Analysis)#call-coverage)
  *  [Linear Code Sequence and Jump (LCSAJ) Coverage](https://github.com/jehee3417/TS_StudyForum/wiki/%EC%BD%94%EB%93%9C-%EC%BB%A4%EB%B2%84%EB%A6%AC%EC%A7%80-%EB%B6%84%EC%84%9D%EA%B8%B0(Code-Coverage-Analysis)#linear-code-sequence-and-jump-lcsaj-coverage)
  * [Data Flow Coverage](https://github.com/jehee3417/TS_StudyForum/wiki/%EC%BD%94%EB%93%9C-%EC%BB%A4%EB%B2%84%EB%A6%AC%EC%A7%80-%EB%B6%84%EC%84%9D%EA%B8%B0(Code-Coverage-Analysis)#data-flow-coverage)
  *  [Object Code Branch Coverage](https://github.com/jehee3417/TS_StudyForum/wiki/%EC%BD%94%EB%93%9C-%EC%BB%A4%EB%B2%84%EB%A6%AC%EC%A7%80-%EB%B6%84%EC%84%9D%EA%B8%B0(Code-Coverage-Analysis)#object-code-branch-coverage)
  *  [Loop Coverage](https://github.com/jehee3417/TS_StudyForum/wiki/%EC%BD%94%EB%93%9C-%EC%BB%A4%EB%B2%84%EB%A6%AC%EC%A7%80-%EB%B6%84%EC%84%9D%EA%B8%B0(Code-Coverage-Analysis)#loop-coverage)
  *  [Race Coverage](https://github.com/jehee3417/TS_StudyForum/wiki/%EC%BD%94%EB%93%9C-%EC%BB%A4%EB%B2%84%EB%A6%AC%EC%A7%80-%EB%B6%84%EC%84%9D%EA%B8%B0(Code-Coverage-Analysis)#race-coverage)
  *  [Relational Operator Coverage](https://github.com/jehee3417/TS_StudyForum/wiki/%EC%BD%94%EB%93%9C-%EC%BB%A4%EB%B2%84%EB%A6%AC%EC%A7%80-%EB%B6%84%EC%84%9D%EA%B8%B0(Code-Coverage-Analysis)#relational-operator-coverage)
  *  [Weak Mutation Coverage](https://github.com/jehee3417/TS_StudyForum/wiki/%EC%BD%94%EB%93%9C-%EC%BB%A4%EB%B2%84%EB%A6%AC%EC%A7%80-%EB%B6%84%EC%84%9D%EA%B8%B0(Code-Coverage-Analysis)#weak-mutation-coverage)
  *  [Table Coverage](https://github.com/jehee3417/TS_StudyForum/wiki/%EC%BD%94%EB%93%9C-%EC%BB%A4%EB%B2%84%EB%A6%AC%EC%A7%80-%EB%B6%84%EC%84%9D%EA%B8%B0(Code-Coverage-Analysis)#table-coverage)
* [측정 기준 비교](https://github.com/jehee3417/TS_StudyForum/wiki/%EC%BD%94%EB%93%9C-%EC%BB%A4%EB%B2%84%EB%A6%AC%EC%A7%80-%EB%B6%84%EC%84%9D%EA%B8%B0(Code-Coverage-Analysis)#%EC%B8%A1%EC%A0%95-%EA%B8%B0%EC%A4%80-%EB%B9%84%EA%B5%90)
* [출시 목표 범위](https://github.com/jehee3417/TS_StudyForum/wiki/%EC%BD%94%EB%93%9C-%EC%BB%A4%EB%B2%84%EB%A6%AC%EC%A7%80-%EB%B6%84%EC%84%9D%EA%B8%B0(Code-Coverage-Analysis)#%EC%B6%9C%EC%8B%9C-%EB%AA%A9%ED%91%9C-%EB%B2%94%EC%9C%84)
* [중급 보장 목표](https://github.com/jehee3417/TS_StudyForum/wiki/%EC%BD%94%EB%93%9C-%EC%BB%A4%EB%B2%84%EB%A6%AC%EC%A7%80-%EB%B6%84%EC%84%9D%EA%B8%B0(Code-Coverage-Analysis)#%EC%A4%91%EA%B8%89-%EB%B3%B4%EC%9E%A5-%EB%AA%A9%ED%91%9C)
* [요약](https://github.com/jehee3417/TS_StudyForum/wiki/%EC%BD%94%EB%93%9C-%EC%BB%A4%EB%B2%84%EB%A6%AC%EC%A7%80-%EB%B6%84%EC%84%9D%EA%B8%B0(Code-Coverage-Analysis)#%EC%9A%94%EC%95%BD)
* [참고 문헌](https://github.com/jehee3417/TS_StudyForum/wiki/%EC%BD%94%EB%93%9C-%EC%BB%A4%EB%B2%84%EB%A6%AC%EC%A7%80-%EB%B6%84%EC%84%9D%EA%B8%B0(Code-Coverage-Analysis)#%EC%B0%B8%EA%B3%A0-%EB%AC%B8%ED%97%8C)



## 소개

코드 커버리지 분석기는 다음과 같은 프로세스입니다.

  *  일련의 테스트 케이스에 의해 수행되지 않는 프로그램의 영역을 찾습니다.
  *  적용 범위를 늘리기위한 추가 테스트 사례를 작성 합니다.
  *  간접적인 품질 척도인 코드 적용 범위의 정량적 측정을 결정합니다.

코드 커버리지 범위 분석의 선택적 측면은 다음과 같습니다.

  *  커버리지 범위를 증가시키지 않는 중복 테스트 케이스를 식별합니다.

코드 커버리지 분석기는 이 프로세스를 자동화합니다.

실제 제품의 품질이 아니라 테스트의 품질을 보장하기 위해 커버리지 분석을 사용합니다. 릴리스 후보를 통해 테스트 세트를 실행할 때 일반적으로 커버리지 분석기를 사용하지 않습니다. 커버리지 분석은 테스트 프로그램 소스 코드에 대한 액세스를 필요로하며, 종종 특별한 명령으로 다시 컴파일해야합니다.

이 페이지에서는 테스트 계획에 커버리지 분석을 추가 할 때 고려해야 할 세부 사항에 대해 설명합니다. 커버리지 분석에는 일정한 강점과 약점이 있습니다. 다양한 측정 방법 중에서 선택해야합니다. 커버리지 분석을 중단 할시기를 결정하려면 최소 보장 비율을 설정해야합니다. 커버리지 분석은 많은 테스트 기술 중 하나입니다. 이것 하나에만 의존해서는 안됩니다.

코드 커버리지 분석은 테스트 커버리지 분석 이라고도 합니다. 두 용어는 동의어입니다. 실무자는 "_코드 커버리지(code coverage)_"를 더 자주 사용하는 반면, 학계에서는 "_테스트 커버리지(test coverage)_"라는 용어를 자주 사용합니다. 마찬가지로, _커버리지 분석기(coverage analyzer)_는 _커버리지 모니터(coverage monitor)_ 라고도 합니다 .



## 구조 테스트 및 기능 테스트

코드 커버리지 분석은 구조 테스트 기술 (AKA 유리 상자 테스트 및 화이트 박스 테스트)입니다. 구조 테스트는 테스트 프로그램의 동작을 소스 코드의 명백한 의도와 비교합니다. 이는 테스트 프로그램 동작을 요구 사항 사양과 비교하는 기능 테스트(일명 블랙 박스 테스트)와는 대조적입니다. 구조 테스트는 구조와 로직에서 발생할 수 있는 함정을 고려하여 프로그램 작동 방식을 검사합니다. 기능 테스트는 프로그램이 내부적으로 어떻게 작동하는지에 관계없이 프로그램이 수행하는 작업을 검사합니다.

구조 테스트는 경로 테스트라고도하며 프로그램 구조를 통해 경로를 가져 오는 테스트 케이스를 선택합니다. 경로 테스트를 경로 커버리지 측정 항목과 혼동하지 마십시오. 이건 추후에 설명하겠습니다.

언뜻보기에 구조 테스트는 안전하지 않은 것처럼 보입니다. 구조 테스트는 누락 오류를 찾을 수 없습니다. 그러나 요구 사항 사양이 없는 경우가 있으며 드물게 ​완성됩니다. 이는 요구 사항 사양이 자주 업데이트되지 않고 제품 자체가 사양의 역할을 대신하기 시작하는 제품 개발 시간대가 끝날 무렵에 특히 그렇습니다. 기능 테스트와 구조 테스트의 차이는 릴리스 시간에 있습니다.



## 전제

적용 범위 분석의 기본 가정은이 테스트 기술의 강점과 한계에 대해 알려줍니다. 몇 가지 기본적인 가정은 다음과 같습니다.

  *  버그는 제어 흐름과 관련이 있으며 제어 흐름을 변경하여 버그를 노출시킬 수 있습니다 [ Beizer1990 p.60]. 예를 들어, 프로그래머는 if(c) 보다 if(!c)를 썼습니다.
  *  성공적인 테스트가 프로그램의 정확성을 의미한다는 점에서 어떤 오류가 발생할지 모르고 모든 테스트가 안정적이라는 것을 모른 채 실패를 찾을 수 있습니다 [ Morell1990 ]. 테스터는 올바른 버전의 프로그램이 하는 일을 이해하고 올바른 동작과의 차이점을 식별 할 수 있습니다.
  *  달성 가능한 사양, 누락 오류 및 도달 할 수없는 코드가 포함됩니다.

분명히 이러한 가정이 항상 성립되는 것은 아닙니다. 커버리지 분석은 그럴듯한 버그를 드러내지만, 모든 종류의 버그를 드러내지는 못 합니다. 커버리지 분석은 데이터베이스 응용 프로그램과 같이 데이터 중심 응용 프로그램보다 많은 결정을 내리는 응용 프로그램에 적용 할 때 더 많은 이점을 제공합니다.



## 기본 측정 기준

다양한 범위의 측정 기준이 존재합니다. 이 절에서는 몇 가지 기본 측정 기준과 그에 따른 장점, 단점 및 문제점에 대한 요약을 제공합니다.

미국 연방 항공국(Federal Aviation Administration)(FAA)은 안전에 중대한 항공기 시스템 인증에 대한 구조적 적용 범위에 대한 공식 요구 사항을 가지고 있습니다 [ DO-178C ]. 하지만 이런 요구 사항을 가진 조직은 거의 없으므로 FAA는 이런 측정 기준의 정의에 영향을 미칩니다.



### Statement Coverage

이 측정 기준은 각 실행 문이 실행했는지 여부를 보고합니다. 실행 코드를 생성하는 선언문은 실행 문으로 간주됩니다. 제어 흐름표는 _if_, _for_, _switch_의 흐름을 제어식이 포함된 문장뿐만 아니라, 모든 경우에 적용됩니다. 생략 된 것과 같은 내재적 명령문 _return_은 _Statement Coverage_의 대상이 아닙니다.

Statement Coverage는 line coverage, segment coverage [ Ntafos1988 ], C1 [ Beizer1990 p.75], Basic block coverage라고도 알려져있습니다. Basic block coverage는 측정 된 코드 단위가 비 분기 구문의 각 시퀀스라는 점을 제외하면 "Statement Coverage"와 같습니다.

이 측정 기준의 가장 큰 장점은 객체 코드에 직접 적용 할 수 있고 소스 코드를 처리 할 필요가 없다는 것입니다. 성능 프로파일러는 일반적으로 이 측정 기준을 구현합니다.

Statement coverage의 주요 단점은 일부 제어 구조에 영향을 받지 않는다는 점 입니다. 예를 들어 다음 C / C ++ 코드를 생각해보십시오.

    int* p = NULL;
    if (condition)
        p = &variable;
    *p = 123;

조건의 false를 검증하는 테스트 케이스가 없다면, 해당 코드는 Statement coverage에서 완전히 검증됩니다. 만약 조건이 false가 된다면 이 코드는 실패합니다. 이것은 Statement coverage의 가장 심각한 결점입니다. If문은 매우 일반적입니다.

Statement coverage는 루프가 종료 조건에 도달했는지 여부를 루프 상태가 실행되었는지 여부만을 보고합니다. C, C ++ 및 Java에서 이 제한은 break문을 포함하는 루프에 영향을 미칩니다.

그리고 do- while루프는 항상 최소 한 번만 실행되며 Statement coverage는 비 분기 문과 동일한 순위로 간주합니다.

Statement coverage는 논리 연산자(  ||  및 &&) 에 영향을 받지 않으며, 연속적인 switch 레이블을 구별 할 수 없습니다.

테스트 케이스는 일반적으로 decisions보다 statements와 관련이 있습니다. 당신은 아마도 10개의 비 분기문을 위해 10개의 개별 테스트 클래스를 만드는게 아니라 단 하나의 테스트 케이스만 만들 것 입니다. 예를 들어, then절에 하나의 명령문을 포함하고 else 절에 99 개의 명령문을 포함하는 if-else문을 생각해보십시오. 

이런 if-else문을 실행 하게 되면, Statement coverage는 1 % 또는 99 %의 커버리지 수치를 보여줍니다. Basic block coverage는 이러한 문제를 해결할 수 있습니다.

다른 측정 기준에 비하여 Statement coverage가 가지는 이점은 버그가 코드를 통해 고르게 분산된다는 것 입니다. 그러므로 커버 된 실행 가능한 명령문의 백분율은 발견 된 결함의 백분율을 반영합니다. 그러나 우리의 기본적인 가정 중 하나는 오류가 계산이 아닌 제어 흐름과 관련되어 있다는 것입니다. 또한 우리는 프로그래머가 상대적으로 일정한 비율의 분기문에 대한 노력을 합리적으로 기대할 수 있습니다.

요약하면,이 측정 기준은 decisions보다는 statements에 의해 더 많이 영향을 받습니다.



### Decision Coverage

이 측정 기준은 제어 구조에서 테스트 된 참/거짓 표현식 ( if문 또는 while문)이 true와 false로 평가되는지 여부를 보고합니다 . 전체 참/거짓 식은 논리 연산자(|| 및 &&)가 포함되어 있는지 여부에 관계없이 하나의 참 또는 거짓 조건으로 간주됩니다. 또한 이 측정 기준에는 switch구문의 사례, 예외 처리 및 모든 진입과 종료 지점이 포함됩니다. 흐름을 제어하는 ​​상수 표현식은 무시됩니다.

Decision Coverage는 branch coverage, all-edges coverage [Roper1994 p.58], C2 [Beizer1990 p.75], decision-decision-path testing [Roper1994 p.39]라고도 알려져있습니다. C2는 C1이라는 용어와 혼동하기 때문에 사용하지 않는 것이 좋습니다.


FAA는 decision coverage와 branch coverage사이의 차이를 구별하기 위해 decision coverage와 branch coverage를 구분합니다 [SVTAS2007]. FAA 정의의 결정은 부분적으로 "조건과 하나이상의 Boolean 연산자로 구성된 Boolean 표현식"입니다. 따라서 FAA의 의사 결정 범위 정의에서는 제어 흐름에 영향을 미치지 않는 모든 Boolean 표현식을 true와 false로 평가해야합니다. "Boolean 표현"에 대한 정확한 정의는 없습니다. 일부 언어, 특히 C는 정수와 Boolean식을 혼합 할 수 있으며 Boolean 변수는 Boolean로 선언 할 필요가 없습니다. FAA는 표현식이 Boolean 연산자의 피연산자로 사용되는지 또는 흐름을 제어하기 위해 테스트되는지 여부를 포함하여 Boolean 표현식을 식별하기 위해 컨텍스트를 사용하는 것을 권장합니다. "Boolean 연산자"의 제안된 정의는 피연산자가 피연산자와 Boolean 형식의 피연산자가 포함된(사용자 정의되지 않음)연산자입니다. logical-not 연산자는 단순성으로 인해 면제됩니다. C조건 연산자(?:)는 세개의 연산 수가 모두 Boolean 논리 연산으로 간주되면 Boolean 연산자로 간주됩니다.

이 측정 기준은 statement coverage의 문제가 없는 단순한 이점을 가지고 있습니다.

단점은 이 측정 기준이 단락 연산자로 인해 발생하는 Boolean 표현식 내의 분기를 무시한다는 것입니다. 예를 들어 다음 C / C ++ / Java 코드를 생각해보십시오.

    if (condition1 && (condition2 || function1()))
        statement1;
    else
        statement2;

이 측정 기준은 function1을 호출하지않고 제어구조를 완전히 수행할 수 있습니다. 이 테스트문은 condition1과 condition2가 true일 때, true이고 condition1이 false일때 false가 됩니다. 이 경우에, 단락 연산자는 function1에 대한 호출을 배제합니다.

FAA는 decision coverage를 측정하는 목적으로, 단락 연산자(C조건 연산자 포함)의 피연산자가 결정으로 해석된다고 제안합니다
[SVTAS2007].



### Condition Coverage

Condition Coverage는 각 조건의 true와 false 결과를 보고합니다. 조건은 논리 연산자를 포함하지 않는 논리 연산자의 피연산자입니다. Condition coverage는 각 조건을 서로 독립적으로 측정합니다.

이 측정 기준은 decision coverage와 유사하지만 제어 흐름에 더 민감합니다.

그러나 완전한 Condition Coverage는 완전한 Decision Coverage를 보장하지는 않습니다. 예를 들어, 다음 C ++/Java 코드를 생각해보십시오.

    bool f(bool e) { return false; }
    bool a[2] = { false, false };
    if (f(a && b)) ...
    if (a[int(a && b)]) ...
    if ((a && b) ? false : false) ...


위의 세 if 문은 모두 a와 b의 값에 관계없이 false로 분기됩니다. 그러나 값의 모든 가능한 조합을 가진 a 와 b를 사용하여 이 코드를 실행하면 Condition Coverage가 완전한 Coverage를 보고합니다.




### Multiple Condition Coverage

Multiple Condition Coverage는 가능한 모든 조건 조합의 발생 여부를보고합니다. 결정의 완전한 Multiple Condition Coverage를 위해 필요한 테스트 케이스들은 logical operator truth table에 의해 제공됩니다.


C, C ++ 및 Java와 같은 단락 회로 연산자가있는 언어의 경우 multiple condition coverage의 장점은 매우 철저한 테스트가 필요하다는 것입니다. 이러한 언어의 경우 multiple condition coverage가 condition coverage와 매우 유사합니다.

이 측정 기준의 단점은 필요한 테스트 케이스의 최소 설정을 하는 것이 지루할 수 있다는 것 입니다. 특히 매우 복잡한 Boolean 표현식의 경우가 그렇습니다. 이 측정 기준의 또 다른 단점은 요구되는 테스트 사례의 수가 비슷한 복잡성을 가진 상황에서 크게 다를 수 있다는 것입니다. 예를 들어, 다음 두 가지 C / C ++ / Java 코드를 생각해보십시오.

    a && b && (c || (d && e))
    ((a || b) && (c || d)) && e

완전한 multiple condition coverage를 달성하기 위해 첫 번째 조건에는 6개의 테스트 사례가 필요하고 두 번째 조건에는 11개가 필요합니다. 두 조건 모두 피연산자와 연산자의 개수가 같습니다. 테스트 케이스는 아래에 나열되어 있습니다.

       a && b && (c || (d && e))
    1. F    -     -     -    -
    2. T    F     -     -    -
    3. T    T     F     F    -
    4. T    T     F     T    F
    5. T    T     F     T    T
    6. T    T     T     -    -

        ((a || b) && (c || d)) && e
     1.   F    F      -    -      -
     2.   F    T      F    F      -
     3.   F    T      F    T      F
     4.   F    T      F    T      T
     5.   F    T      T    -      F
     6.   F    T      T    -      T
     7.   T    -      F    F      -
     8.   T    -      F    T      F
     9.   T    -      F    T      T
    10.   T    -      T    -      F
    11.   T    -      T    -      T


condition coverage와 마찬가지로 여러 multiple condition coverage에는 decision coverage가 포함되지 않습니다.


Visual Basic 및 Pascal과 같은 단락 회로 연산자가없는 언어의 경우 multiple condition coverage는 논리적 표현에 대한 Path Coverage(아래에서 설명 함)와 동일한 장점과 단점을 가지고 있습니다. 다음 Visual Basic 코드를 생각해보십시오.

    If a And b Then
    ...

multiple condition coverage는 a와 b의 각각의 조합에 대해 4 개의 테스트 케이스를 요구합니다. Path Coverage와 마찬가지로 추가 논리 연산자는 필요한 테스트 케이스의 수를 두 배로 늘립니다.



### Condition/Decision Coverage

Condition/Decision Coverage는 condition coverage와 decision coverage의 조합으로 구성된 혼합 측정 항목입니다.

단순함의 장점을 가지고 있지만 component 측정 기준의 단점은 없습니다.

BullseyeCoverage는 Condition/Decision Coverage를 측정합니다.



### Modified Condition/Decision Coverage

Modified Condition/Decision Coverage의 공식 정의는 다음과 같습니다.

   각 프로그램의 시작점과 끝점은 최소 한번 이상 호출되며, decision의 모든 조건은 최소 한개 이상의 성공적인 결과를 가지며, 프로그램
   의 모든 decision은 최소 한개 이상의 성공적인 결과를 가지고, decision의 모든 조건은 그 decision의 결과에 독립적으로 영향을 미치
   는 것을 볼 수 있습니다. 조건은 (1)가능한 모든 다른 조건을 고정하고 그 조건을 변경하거나 (2)결과에 영향을 줄 수있는 다른 모든 조
   건을 고정한 채로 해당 조건 만 변경함으로써 의사 결정 결과에 독립적으로 영향을 주는 조건이 표시됩니다.

Modified Condition/Decision Coverage는 MC / DC 또는 MCDC라고도합니다. 이 측정 기준은 Condition/Decision Coverage보다 강하므로 완전한 Coverage에 대해 더 많은 테스트 사례가 필요합니다.

이 측정 기준은 RCTA / DO-178C에 의한 안전에 중대한 항공 소프트웨어 용으로 지정되었으며 수년 동안 많은 연구, 토론 및 설명의 대상이되어 왔습니다. MCDC의 두 가지 어려운 문제는 다음과 같습니다.

  *  단락 연산자
  *  조건의 다중 발생

단락 연산자를 다루는 방법에는 두 가지 경쟁 아이디어가 있습니다. 한 가지 아이디어는 단락 연산자로 인해 조건이 평가되지 않으면 조건을 일정하게 유지해야한다는 요구 사항을 완화하는 것 입니다. 다른 하나는 단락 연산자의 조건 피연산자를 별도의 결정 [ DO-248C ] 으로 간주하는 것 입니다.

조건은 결정에서 두 번 이상 발생할 수 있습니다. "A or (not A and B)"에서 조건 "A" 와 "not A"가 결합됩니다. 이 조건은 MCDC의 정의 (1)절에 따라 독립적으로 변경할 수 없습니다. 조항(1)은 unique-cause MC/DC로 알려져 있습니다. 조항(2)는 독립 요구 사항을 완화합니다. 그리고 마스킹 트랩으로 알려져 있습니다. 이 두가지 버전의 다른 버전은 아래에 자세히 설명되어 있습니다.

  *  unique-cause MC/DC의 경우, 다른 모든 조건을 고정한 채로 상태를 변경하여 결정 결과에 독립적으로 영향을 주는 조건이 표시됩니다.

  *  masking MC/DC의 경우, 조건은 Boolean 논리 연산의 원칙에 따라 결정 결과에 영향을 주지 않고 다른 조건이 결과에 영향을 미치지 않도록 함으로써(비록 그 결정의 하나 이상의 조건이 값을 바꿀 수 있을지라도) 결정적으로 영향을 미치게 합니다.



### Path Coverage

이 측청 기준은 각 함수의 가능한 각 경로가 추적되었는지 여부를 보고합니다. 경로는 함수 항목에서 종료까지 고유한 분기 순서입니다.

Path Coverage는 predicate coverage라고도합니다. predicate coverage는 논리적 조건의 조합으로 가능한 조합을 제공합니다.

루프는 무한한 수의 경로를 도입하므로 이 측정 기준은 제한된 수의 루프 가능성만을 고려합니다. 이 측정 기준을 다루기 위해 많은 변종들이 존재합니다. Boundary-interior path 테스트는 루프가 반복하지 않거나, 반복하는 가능성을 고려합니다. do-while문의 경우 한번 실행하거나 반복 실행하는 것을 고려합니다.

Path Coverage에는 매우 철저한 테스트가 필요하다는 이점이 있습니다. Path Coverage에는 두 가지 심각한 단점이 있습니다. 첫 번째는 경로 수가 분기 수에 지수 적이라는 것입니다. 예를 들어, 10 개 if구문을 포함 하는 함수 는 테스트 할 수있는 1024 개의 경로를 가지고 있습니다. 단 하나의 if문장 만 추가 하면 2048로 두 배가됩니다. 두 번째 단점은 많은 경로가 데이터의 관계로 인해 활동이 불가능하다는 것입니다. 예를 들어 다음 C / C ++ 코드를 생각해보십시오.

    if (success)
        statement1;
    statement2;
    if (success)
        statement3;

Path Coverage는 이 코드를 4개의 경로를 포함하는 것으로 간주합니다. 하지만, 실제로는 success=false와 success=true 두가지만 가능합니다.

분석가들은 많은 수의 경로를 처리하기 위해 Path Coverage의 다양한 변형을 만들었습니다. 예를 들어, n-length 인 sub-Path Coverage는 n 개의 분기 경로를 사용했는지 여부를 보고합니다. Basis path 테스트는 각 경로가 다른 경로와 다른 하나 이상의 결정 결과를 포함하는 decision coverage를 달성하는 경로를 선택합니다. 다른 변형에는  linear code sequence and jump (LCSAJ) coverage와 data flow coverage가 포함 됩니다.



## 기타 측정 기준

근본적인 측정 기준 및 일반적으로 사용되지않는 측정 기준의 몇 가지 변형에 대한 설명입니다.



### Function Coverage

이 측정 기준은 사용자가 각 함수 또는 프로시저를 호출했는지 여부를 보고합니다. 소프트웨어의 모든 영역에서 적어도 일부 적용 범위를 보장하기 위한 예비 테스트에서 유용합니다. 광범위하고 얕은 테스트는 테스트 스위트의 전반적인 결함을 신속하게 발견합니다.

BullseyeCoverage는 function coverage를 측정합니다.



### Call Coverage

이 측정 기준은 각 함수 호출을 실행했는지 여부를 보고합니다. 가설은 일반적으로 모듈 간의 인터페이스에서 버그가 발생한다는 것입니다.

call pair coverage라고도 합니다.


### Linear Code Sequence and Jump (LCSAJ) Coverage

이 path coverage의 변형은 flow graph[ Woodward1980 ] 없이도 프로그램 소스 코드에서 쉽게 표현할 수있는 하위 경로만을 고려 합니다.
LCSAJ는 순차적으로 실행되는 일련의 소스 코드 라인입니다. 이 "선형"시퀀스에는 컨트롤 흐름이 런타임에 한 줄에서 다음 줄로 실제로 계속되는 한 결정을 포함 할 수 있습니다. 하위 경로는 LCSAJ를 연결하여 구성됩니다. 분석가들은 길이의 비율(LCSAJs)을 시험 효과성 비율에 대한 시험적 비율로 말합니다 (TER) n+2.

이 측정 기준의 장점은 decision coverage 보다 철저하지만 path coverage의 기하 급수적인 어려움을 피할 수 있다는 것입니다. 단점은 실행 불가능한 경로를 피할 수 없다는 점입니다.




### Data Flow Coverage

이 path coverage의 변형은 변수 할당에서 변수의 후속 참조까지의 하위 경로만 고려합니다.

이 측정 기준의 장점은 보고 된 경로가 프로그램에서 데이터를 처리하는 방식과 직접적인 관련이 있다는 것입니다. 한 가지 단점은 이 측정 기준에는 decision coverage가 포함되지 않는다는 것 입니다. 또 다른 단점은 복잡성입니다. 분석가들은 다양한 변형을 제안했으며, 이 모두가 측정 기준의 복잡성을 증가시킵니다. 예를 들어, 변수는 계산에서 변수 사용을 의사 결정에서 사용하는 것과 로컬 변수와 전역 변수 사이에서 구별합니다. 코드 최적화에 대한 데이터 흐름 분석과 마찬가지로 포인터에도 문제가 있습니다.



### Object Code Branch Coverage

이 측정 기준은 각 기계 언어의 조건이 가지는 것을 조건부로 하여 분기점을 통과했는지 여부를 보고합니다.

이 측정 기준은 컴파일러 코드 생성 및 최적화 기술이 원본 소스 코드 구조와 거의 유사하지 않은 개체 코드를 만들 수 있기 때문에 프로그램 구조보다는 컴파일러에 의존하는 결과를 제공합니다.

분기가 명령어 파이프 라인을 방해하기 때문에 컴파일러는 분기 생성을 피하면서 대신에 비분할 명령어의 동일한 시퀀스를 생성합니다. 컴파일러는 종종 함수 호출의 비용을 줄이기 위해 함수 본문을 확장합니다. 이러한 함수가 분기를 포함하면 기계어 분기의 수가 원래 소스 코드와 비교하여 극적으로 증가합니다.

원래의 소스 코드는 객체 코드보다 프로그램 요구 사항과 관련이 있기 때문에 테스트하는 것이 좋습니다.



### Loop Coverage

이 측정 기준은 각 루프 본문을 0번, 1번, 2번 이상(연속적으로) 실행했는지 여부를 보고합니다. do-while 루프의 경우 루프 적용 범위는 본문을 정확히 한 번 실행했는지, 두 번 이상 실행했는지 여부를 보고합니다.

이 측정 기준의 중요한 점은 while-loops와 for-loops가 두 번 이상 실행 되는지 , 다른 측정 기준에 의해 보고되지 않는 정보를 결정하는
 것 입니다.

제가 아는 한, 오직 [GCT](http://www.exampler.com/testing-com/tools.html)만이 이 측정 기준을 사용합니다.



### Race Coverage

이 측정 기준은 여러 스레드가 동시에 동일한 코드를 실행하는지 여부를 보고합니다. 자원에 대한 액세스를 동기화하지 못하는 것을 감지하는 데 도움이됩니다. 이는 운영 체제와 같은 다중 스레드 프로그램을 테스트 할 때 유용합니다.

제가 아는 한, 오직 [GCT](http://www.exampler.com/testing-com/tools.html)만이 이 측정 기준을 사용합니다.



### Relational Operator Coverage

이 측정 기준은 경계 연산자가 관계 연산자 (<, <=,>,> =)로 발생하는지 여부를 보고합니다. 가설은 경계 테스트 케이스가 <= 대신에 <>와 같은 잘못된 관계 연산자의 사용과 벗어난 실수를 발견한다는 것입니다. 예를 들어 다음 C / C ++ 코드를 생각해보십시오.

    if (a < b)
        statement;

Relational Operator Coverage는 a == b 상황이 발생했는지 여부를 보고합니다. a == b가 발생하고 프로그램이 올바르게 작동하면 관계 연산자가 <=이 아닌 것으로 가정 할 수 있습니다.

제가 아는 한, 오직 [GCT](http://www.exampler.com/testing-com/tools.html)만이 이 측정 기준을 사용합니다.



### Weak Mutation Coverage

이 측정 기준은 relational operator coverage 와 유사하지만 훨씬 더 일반적입니다[ Howden1982 ]. 잘못된 연산자와 잘못된 피연산자를 사용하는 테스트 케이스가 발생하는지 여부를 보고합니다. "-"를 "+"대체 변수로 대체 한 것과 같이 프로그램의 표현식을 대체 연산자로 대체하여 파생 된 조건의 범위를 보고함으로써 작동합니다.

이 측정 기준은 주로 학계에서 주목 받습니다. 주의 사항은 많습니다. 프로그램은 측정을 위해 특별한 요구 사항을 충족시켜야합니다.

제가 아는 한, 오직 [GCT](http://www.exampler.com/testing-com/tools.html)만이 이 측정 기준을 사용합니다.



### Table Coverage

이 측정 기준은 특정 배열의 각 항목이 참조되었는지 여부를 나타냅니다. 이것은 한정된 상태의 기계에 의해 제어되는 프로그램들에 유용합니다.



## 측정 기준 비교

강력한 측정 기준이 약한 측정 기준을 포함하게 되면 상대적인 강점을 비교할 수 있습니다.

  *  모든 분기를 활용하면 모든 문장을 활용해야하기 때문에 Decision coverage에는 statement coverage가 포함됩니다. 이 관계는 제어 흐름이 모든 기본 블록의 끝으로 방해받지 않고 중단 될 때만 유지됩니다. 예를 들어 C / C ++ 함수는 throw, abort, exec family, exit 또는 longjmp를 사용하기 때문에 호출 기본 블록을 끝내지 못할 수 있습니다.
  *  Condition/decision coverage에는 decision coverage와 Condition coverage가 포함됩니다.
  *  Path coverage에는 decision coverage가 포함됩니다 .
  *  Predicate coverage는 대부분의 다른 측정 기준 뿐만 아니라 path coverage와 multiple condition coverage도 포함 합니다.

학회에서는 더 강력한 측정 기준이 약한 측정 기준을 포함 한다고 말합니다 .

커버리지의 측정 기준은 정량적으로 비교할 수 없습니다.



## 출시 목표 범위

각 프로젝트는 사용 가능한 테스트 자원과 출시 후 실패 방지의 중요성에 근거하여 릴리스 기준에 대한 최소 비율 적용 범위를 선택해야합니다. 분명히 안전성이 중요한 소프트웨어는 높은 목표를 가져야합니다. 낮은 수준의 코드에 오류가 발생하면 여러 상위 수준의 호출자에게 영향을 줄 수 있으므로 시스템 테스트보다 단위 테스트에서 더 높은 적용 범위 목표를 설정할 수 있습니다.

Statement coverage, decision coverage또는 condition/decision coverage를 사용하여 일반적으로 릴리스 전에 80 % - 90 % 범위 또는 그 이상을 달성하고자 합니다. 어떤 사람들은 100% coverage미만의 목표는 품질이 보장되지 않는다고 생각합니다. 하지만, 당신은 100%에 가까운 coverage를 달성하기 위해 많은 노력을 해야합니다. 동일한 노력으로 공식적인 기술 검토와 같은 다른 테스트 활동에서 더 많은 버그를 발견 할 수 있습니다. 목표를 80% 미만으로 설정하지 마십시오.



## 중급 보장 목표

좋은 중간 도달 범위 목표를 선택하면 테스트 생산성이 크게 향상 될 수 있습니다.

테스트 생산성의 최고 수준은 최소한의 노력으로 대부분의 실패를 발견 할 때 발생합니다. 노력은 테스트 케이스를 작성하고 테스트 스위트에 추가하고 실행하는데 필요한 시간으로 측정됩니다. 따라서 가능한 빨리 coverage를 늘리는 coverage분석 전략을 사용해야합니다. 이것은 오히려 실패를 빨리 발견 할 수 있는 가장 큰 가능성을 제공합니다. 그림 1은 높고 낮은 생산성에 대한 적용 비율을 보여줍니다. 그림 2는 해당 장애 발견률을 보여줍니다.


![그림](http://bullseye.com/coverage-f1f2.png)

대개 신속하게 coverage 수치를 높이는 전략 중 하나는 특정 영역에서 높은 coverage를 위해 노력하기 전에 전체 테스트 프로그램에서 일부 coverage적용을 받는 것입니다. 각 테스트 프로그램 기능을 간단히 순회하면 명백한 오류 또는 심각한 오류를 일찍 발견 할 수 있습니다. 예를 들어, 응용 프로그램이 여러 유형의 문서를 인쇄하고 문서 유형 중 하나만 인쇄하는 것을 완전히 막는 버그가 있다고 가정합니다. 처음에 각 유형의 문서를 인쇄하려고하면 다음 유형으로 이동하기 전에 해당 유형의 여러 문서를 인쇄하여 한 번에 한 가지 문서 유형을 철저히 테스트하는 것이 보다 버그를 더 빨리 발견 할 수 있습니다. 처음에는 최소한의 테스트만으로 쉽게 발견 할 수있는 오류를 찾아내는 것입니다.

아래에 나열된 coverage목표 리스트는 이 전략을 가능하게 만들어줍니다.

1. 소스 파일(또는 클래스)의 90%에서 적어도 하나의 함수를 호출하십시오.
2. 함수의 90%를 호출하십시오.
3. 각 기능에서 90%의 condition/decision coverage를 달성 하십시오.
4. 100%의 condition/decision coverage를 달성 하십시오.

초기 목표에서 100%의 coverage가 필요하지 않다는 것을 명심하십시오. 이를 통해 가장 어려운 부분에 대한 테스트를 연기 할 수 있습니다. 이것은 높은 테스트 생산성을 유지하는 데 중요합니다. 최소한의 노력으로 최대한의 결과를 얻을 수 있습니다.

중간 목표에는 약한 측정 기준을 사용하고 출시 목표에는 더 강력한 측정 기준을 사용하지 않습니다. 이를 통해 효과적으로 약한 측정 기준의 약점이 어떤 테스트 케이스를 연기할지 결정할 수 있습니다. 대신 모든 목표에 대해 더 강력한 측정 기준을 사용하고 개별 테스트 사례의 어려움이 지연 여부를 결정하는 데 도움이 되도록 허용하십시오.



## 요약
커버리지 분석은 테스트 스위트에서 갭을 제거하는 데 도움이 되는 구조 테스트 기술입니다. 대부분의 경우, 특히 최신 요구 사항이 없는 경우에 더 큰 도움이 될 수 있습니다. condition/decision coverage는 C, C ++ 및 Java에 대한 최상의 범용 측정 기준입니다. 모든 유형의 100%의 coverage에 대한 중간 목표를 설정하면 테스트 생산성이 저하 될 수 있습니다. 릴리즈 전에 문장, 분기 또는 조건의 커버리지 수치를 80% - 90% 이상 적용하도록 노력하십시오.



## 참고 문헌

**Beizer1990** "Software Testing Techniques", 2nd edition, Boris Beizer, New York: Van Nostrand Reinhold, 1990

**CAST-6** "Rationale for Accepting MC/DC in Certification Projects", Certification Authorities Software Team, August 2001

**Chilenski1994** "Applicability of Modified Condition/Decision Coverage to Software Testing", John Joseph Chilenski and Steven P. Miller, Software Engineering Journal, September 1994, Vol. 9, No. 5, pp.193-200.

**DO-178C**, "Software Considerations in Airborne Systems and Equipment Certification", RCTA, December 2011.

**DO-278C**, "Supporting Information for DO-178C and DO-278A", RCTA, December 2011.

**SVTAS2007** Software Verification Tools Assessment Study, FAA, June 2007

**Howden1982** "Weak Mutation Testing and Completeness of Test Sets", IEEE Trans. Software Eng., Vol.SE-8, No.4, July 1982, pp.371-379.

**McCabe1976** Tom McCabe, "A Software Complexity Measure", IEEE Trans. Software Eng., Vol.2, No.6, December 1976, pp.308-320.

**Morell1990** "A Theory of Fault-Based Testing", Larry Morell, IEEE Trans. Software Eng., Vol.16, No.8, August 1990, pp.844-857.

**Ntafos1988** "A Comparison of Some Structural Testing Strategies", Simeon Ntafos, IEEE Trans. Software Eng., Vol.14, No.6, June 1988, pp.868-874.

**Roper1994** Marc Roper, "Software Testing", London, McGraw-Hill Book Company, 1994

**Woodward1980** "Experience with Path Analysis and Testing of Programs", M.R Woodward, D. Hedley, and M.A. Hennell, IEEE Transactions on Software Engineering, Vol. SE-6, No. 3, pp. 278-286, May 1980.


[출처 : http://bullseye.com/coverage.html](http://bullseye.com/coverage.html)
