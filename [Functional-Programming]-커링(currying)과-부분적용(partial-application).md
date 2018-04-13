## 커링(currying)과 부분적용(partial application)
20세기 수학자인 Haskell Curry 등의 작업으로 수학에서 유래한 언어 기술.
주로 함수나 메서드의 인수 일부에 기본값을 주는 방법(인수고정)으로 인수 개수를 조작 가능하게 해줌.

### 정의
* 커링 : 다인수 함수를 일인수 함수들의 체인으로 바꿔주는 방법.
* 부분적용 : 다인수 함수를 생략될 인수의 값을 미리 정해서 더 적은수의 인수를 받는 하나의 함수로 변형하는 방법.

### 차이점
커링은 체인의 다음 함수를 리턴하는 반면에, 부분 적용은 인수가 더 적은 하나의 함수를 만들어 준다. 인수가 둘일 경우 사실상 결과가 동일한데, 인수가 셋일 경우를 살펴보면 차이점이 명확해진다.
`예) process(x, y, z)의 완전한 커링된 버전은 process(x)(y)(z)의 체인 구조이다. 여기에서 process(x)와 process(x)(y)는 인수가 하나인 함수이다. 첫 인수만 커링을 하면 process(x)의 리턴 값은 인수가 하나인(여기서는 y) 또 하나의 함수이다. 이 함수의 리턴 값은 또 하나의 일인수 함수이다. 반면에 부분 적용을 사용하여 변환하면 인수 숫자가 적은 함수가 남는다. process(x, y, z)의 인수 하나를 부분적용하면 인수 두 개짜리의 process(y, z)가 된다.`

### 사용 케이스
* 함수 팩토리(ex) 덧셈함수에서 증가 함수 이끌어 내기)
* 템플릿 메서드 패턴
* 묵시적 값(ex) this를 모든 함수에 기본 제공한다거나)
* 자신만의 제어 구문 생성 가능
```scala
// allow you to create your own “control structures”:

def unless(exp: Boolean)(code: => Unit): Unit = if (!exp) code

unless(x < 5) {
  println("x was not less than five")
}
```

### 참조
책 Functional Thinking(함수형사고) by 닐 포드

### 좋은 글들
* http://hamait.tistory.com/693