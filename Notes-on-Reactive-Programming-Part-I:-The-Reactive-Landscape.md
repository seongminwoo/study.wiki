https://spring.io/blog/2016/06/07/notes-on-reactive-programming-part-i-the-reactive-landscape

## Reactive Programming 요약

### Use Cases
* External Service Calls
* Highly Concurrent Message Consumers
* Spreadsheets
* Abstraction Over (A)synchronous Processing

### Reactive Programming와 유사한 기존 콘셉들
* Ruby Event-Machine
* Actor Model
* Deferred results (Futures)
* Map-reduce and fork-join
* Coroutines

### Java 진영
자바는 reactive language는 아니다. 즉 언어 자체에 코루틴 같은 reactive model 지원이 없다. Java9이 되어서야 Reactive Stream 구현체(java.util.concurrent.Flow)가 포함되어 reactive model이 지원된다. JVM 다른 언어들(Scala, Clojure)에는 Akka같은 reactive model을 언어 자체에서 지원한다. Java9을 사용하지 않더라도 Java 생태계에는 reactive 지원을 위한 별도의 Reactive layers(프레임워크)가 아래와 같이 다수 존재한다.

#### Reactive libraries or frameworks(거의 춘추 전국시대 급ㅋ vertx, netty는 왜 빠져잇지)
* Reactive Streams
* RxJava
* Reactor
* Spring Framework 5.0
* Ratpack
* Akka

