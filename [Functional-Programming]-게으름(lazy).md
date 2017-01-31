### 게으름(lazy)
표현의 평가를 가능한 최대로 늦추는 기법으로 함수형 프로그래밍에서 많이 볼 수 있는 기능.
게으른 컬렉션은 그 요소들을 한꺼번에 미리 연산하는 것이 아니라, 필요에 따라 하나씩 전달해준다.

### 게으름의 이점
* 시간이 많이 걸리는 연산을 필요할 때까지 미룰 수 있다.
* 무한 컬렉션을 만들 수 있다.
* 맵이나 필터 같은 함수형 개념을 게으르게 사용하면 효율이 높은 코드를 만들 수 있다.

### 자바로 게으른 콜렉션 만들기
Iterator 인터페이스의 next() 메소드를 구현해서 흉내는 낼 수 있다.
혹은 totallylazy 같은 프레임워크를 사용하면 함수형 프로그래밍 구문과 유사하게 작성 가능하다.

### 자바8 Stream으로 lazy한 무한 자연수 수열 만들기 
```
IntStream.iterate(1, i -> i + 1);
```

### 그루비로 lazy한 무한 자연수 수열 만들기
```
def prepend(val, closure) { new LazyList(val, closure) }
def integers(n) { prepend(n, { integers(n+1) }) }

def lazyNaturalNumbers = integers(1)
```

게으른 콜렉션을 '첫요소'와 '나머지 요소들'로 이루어 졌다고 생각하면 이해하기 수월하다.

### 게으른 필드 초기화
스칼라에서는 val을 선언하는 곳 앞에 lazy를 사용하면 필드를 게으른 평가로 간단히 바꿀 수 있다.
```
lazy val x = timeConsumingAndOrSizableComputation()
```

그르비의 @Lazy
```
class Person {
  @Lazy pets = ['Cat', 'Dog']
}

def p = new Person()
```
p는 처음 사용되기 전까지는 Cat의 값이 할당되지 않는다.

### reference
http://softwareengineering.stackexchange.com/questions/163985/why-is-the-concept-of-lazy-evaluation-useful
https://dzone.com/articles/lazy-sequences-implementation
http://stackoverflow.com/questions/21219667/stream-and-lazy-evaluation
https://medium.com/@jooyunghan/%EC%99%9C-%ED%95%A8%EC%88%98%ED%98%95-%ED%94%84%EB%A1%9C%EA%B7%B8%EB%9E%98%EB%B0%8D%EC%9D%B4-%EC%A4%91%EC%9A%94%ED%95%9C%EA%B0%80-john-hughes-1989-f6a1074a055b#.ylatf5nzy
