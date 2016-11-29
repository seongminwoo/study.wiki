### 메모이제이션?
* 메모이제이션은 프로그래밍 언어에 내장되어 반복되는 함수의 리턴 값을 자동으로 캐싱해주는 기능이다.
* 언어 자체에서 제공하는 캐시 기능이기 때문에 최적화된 성능으로 코드를 거의 바꾸지 않고 캐시 혜택을 누릴 수 있다.
* 함수형 언어에서는 보편적으로 메모이제이션을 내장해서 제공한다.
* 단 사용시 함수에 부수효과가 없어야 한다. 그렇지 않으면 캐시된 값이 리턴되어도 그 코드를 믿을 수 없기 때문이다.

### 그루비 예제
그루비는 Closure 클래스에 메모이제이션을 내장했다.
```
def double = { x -> x * 2}
def doubleMemoization = double.memoize()
```

### 스칼라에서의 구현예제
스칼라는 메모이제이션을 직접 구현하지는 않지만 컬렉션의 getOrElseUpdate()메서드를 쓰면 간단하게 구현 가능하다.
```
def memoize[A, B](f: A => B) = new (A => B) {
  val cache = scala.collection.mutable.Map[A, B]()
  def apply(x: A): B = cache.getOrElseUpdate(x, f(x))
}
def nameHash = memoize(hash)
```

### java8에서의 구현예제
java8 또한 내장된 메모이제이션이 없지만 Function<T, U> 인터페이스와 컬렉션의 computeIfAbsent()메소드를 쓰면 비교적 쉽게 구현 가능하다.
https://dzone.com/articles/java-8-automatic-memoization
```
public class Memoizer<T, U> {

  private final Map<T, U> cache = new ConcurrentHashMap<>();

  private Memoizer() {}

  private Function<T, U> doMemoize(final Function<T, U> function) {
    return input -> cache.computeIfAbsent(input, function::apply);
  }

  public static <T, U> Function<T, U> memoize(final Function<T, U> function) {
    return new Memoizer<T, U>().doMemoize(function);
  }
}

Function<Integer, Integer> f = x -> x * 2;
Function<Integer, Integer> g = Memoizer.memoize(f);
```