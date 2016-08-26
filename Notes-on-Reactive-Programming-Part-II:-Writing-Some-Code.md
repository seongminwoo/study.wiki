https://spring.io/blog/2016/06/13/notes-on-reactive-programming-part-ii-writing-some-code

## Spring Reactor
### Setting Up a Project
gradle
```
compile 'io.projectreactor:reactor-core:3.0.0.RC2'
```

### What Makes it Functional?
Reactive Stream과 java.util.Stream은 다르다.
(java.util.Stream이 Java8에 추가되면서 데이터 필터링, 추출, 그룹화, 병렬처리등 콜렉션 처리의 효율화 가능해짐)

#### Generators
Reactive Stream에서 Flux가 Publisher 구현체 => RxJava에서 Observable와 유사.

ex) Flux<String> flux = Flux.just("red", "white", "blue");

Flux 객체에 할 수 있는 건 딱 2가지.
operate to it, subscribe to it

Single Valued Sequences
Mono, Mono\<Void\> => RxJava에서는 Single, Completable와 유사.

#### Operators
The logic implemented in the operators is only executed when data starts to flow, and that doesn’t happen until someone subscribes to the Flux (or equivalently to the Publisher).
```
Flux<String> flux = Flux.just("red", "white", "blue");

Flux<String> upper = flux
  .log()
  .map(String::toUpperCase);
```

- Java8 Streams
```
Stream<String> stream = Streams.of("red", "white", "blue");
Stream<String> upper = stream.map(value -> {
    System.out.println(value);
    return value.toUpperCase();
});
```
#### Subscribers
To make the data flow you have to subscribe to the Flux using one of the subscribe()methods. 
```
Flux.just("red", "white", "blue")
    .log()
    .map(String::toUpperCase)
.subscribe(System.out::println);
```

- requet limit
Flux.just("red", "white", "blue")
  .log()
  .map(String::toUpperCase)
.subscribe(null, 2);


#### Threads, Schedulers and Background Processing

Flux provides a few configurer methods that control the thread boundaries. For example, you can configure the subscriptions to be handled in a background thread usingFlux.subscribeOn():
````
Flux.just("red", "white", "blue")
  .log()
  .map(String::toUpperCase)
  .subscribeOn(Schedulers.parallel())
.subscribe(null, 2);
```

Note here the use of flatMap() to push the items down into a "child" publisher, where we can control the subscription per item instead of for the whole sequence. 
```
Flux.just("red", "white", "blue")
  .log()
  .flatMap(value ->
     Mono.just(value.toUpperCase())
       .subscribeOn(Schedulers.parallel()),
     2)
.subscribe(value -> {
  log.info("Consumed: " + value);
})
```

```
Flux.just("red", "white", "blue")
  .log()
  .map(String::toUpperCase)
  .subscribeOn(Schedulers.newParallel("sub"))
  .publishOn(Schedulers.newParallel("pub"), 2)
.subscribe(value -> {
    log.info("Consumed: " + value);
});
```