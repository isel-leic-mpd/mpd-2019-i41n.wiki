## <a name="tpc-01">TPC 01 - Eliminar código repetido entre `pastWeather()` e `search()`</a> ##

* Faça uma cópia da directoria
  [aula02-request](https://github.com/isel-leic-mpd/mpd-2019-i41n/tree/master/aula02-request)
  para uma nova pasta pessoal de TPCs.
* Abra  no IntelliJ o projecto `aula02-request`.
* Observe o comportamento implementado na aula executando o programa `App`.
* **Note** que foi adicionado um novo método `search()` a `WeatherWebApi` para
  pesquisa localidades.
* Analise o código do novo método `search()` e verifique que este usa os mesmos
  mecanismos do método `pastWeather()` nomeadamente: `URL`, `InputStream`,
  `BufferedReader` e `List`.
* **Elimine o código repetido que existe entre os métodos `pastWeather()` e
  `search()` colcando-o num método e/ou classe auxiliar `Request`.**

## <a name="tpc-02">TPC 02 - Lazy queries</a> ##

1. Volte a analisar em
   [EagerQueries](./../tree/master/aula05-queries-generics/src/main/java/org/isel/mpd/util/queries/EagerQueries.java)
   a implementação dos métodos `filter()`,
   `skip()`, `map(), `, `count()` e das **novas** operações _terminais_
   `toArray()` e `first()`.
   Repare na implementação _lazy_ de 
   [LazyQueries](./../tree/master/aula05-queries-generics/src/main/java/org/isel/mpd/util/queries/LazyQueries.java) com uma API semelhante à de
   `EagerQueries` e o novo método `iterate()` que gera uma sequência infinita.
2. Complete a implemetação de `IteratorFilter` de modo a passar os
   respectivos testes unitários de `LazyQueriesTest`.
3. Implemente em `LazyQueries` a operação `limit(Iterable<T> src, int nr)` que
   retorna uma nova sequência com os primeiros `nr` elementos de `src`.
   Implemente o respectivo teste unitário.
   Garanta que a operação é implementada de forma Lazy.
4. Observe a diferença no resultado do _output_ do teste `testFirstFilterMap()` em
   `LazyQueriesTest` e `EagerQueriesTest`:
   1. Repare na intercalação das mensagens no caso de `LazyQueriesTest`
   2. Contabilize e justifique a diferença no número de mensagens apresenatadas
      entre os dois casos.
5. Resolva os _quizzes_ dos slides [Collections-versus-Sequemces](collections-versus-sequences.pdf)
6. Faça uma implementação de um `IteratorInputStream` que seja usado em
   `AbstractRequest` para que tenha uma implementação _lazy_ e evite a colecção
   intermédia `lstLines` de `ArrayList`.

## <a name="tpc-03">TPC 03 -- `IteratorInputStream`</a> ##

Corrija a implementação de `IteratorInputStream` de modo a garantir o fecho do
`InputStream` (`close()`) quando este tiver totalmente consumido.

## <a name="tpc-04">TPC 04</a> ##

Concluir o teste `testPastWeatherInOporto` para contabilizar o número de pedidos
feitos a `Request`.

## <a name="tpc-05">TPC 05</a> ##

1. Substituir o _loop_ do método
   [pastWeather()](../blob/master/aula09-restfull-and-gson/src/main/java/org/isel/mpd/weather/WeatherRestfullApi.java#L46)
   de `WeatherRestfullApi` por um encadeamento de operações lazy `map(from(array), ... -> ...)`.
2. Implementar o método `search()` de `WeatherRestfullApi` baseado nos dados
   Json fornecidos pela Restful API do World Weather Online.

## <a name="tpc-06">TPC 06</a> ##

Completar a implementação de
[Cmposable](https://github.com/isel-leic-mpd/mpd-2019-i41n/blob/master/aula12-compose-andThen/src/main/java/org/isel/mpd/util/queries/Cmposable.java)
de modo a passar o teste
[testDayWithMaxTemperatureInOporto](https://github.com/isel-leic-mpd/mpd-2019-i41n/blob/master/aula12-compose-andThen/src/test/java/org/isel/mpd/weather/WeatherServiceTest.java#L62).


## <a name="tpc-07">TPC 07</a> ##

Completar as implementações de `IteratorCollapse` e `SpliteratorCollapse` da aula 17.

## <a name="tpc-08">TPC 08</a> ##

Completar a implementação de `Cf4` da aula 26 usando o método `thenCombine()` e realizar o respectivo teste unitário.

## <a name="tpc-09">TPC 09</a> ##

Eliminar a utilização de `if` no método
[getCarInsuranceName](https://github.com/isel-leic-mpd/mpd-2019-i41n/blob/master/aula29-composing-monads/src/main/java/org/javasync/idioms/Person.java#L9)
usando as operações inermédias de `Optional<T>`.

## <a name="tpc-10">TPC 10</a> ##

1. Susbstitua a implementação de `TempInfo` da aula 31 por duas classes `TempInC` e
`TempInF` que representam respectivamente a temperatura en graus celcius e
fahrenheits.
Altere o método `getTemperatures()` para `getFahrenheitsTemps()` que retorna um 
`Publisher<TempInF>` e por sua vez `getCelsiusTemperatures()` passa a retornar
`Publisher<TempInC`.
Altere o `TempProcessor` em conformidade com os novos tipos.

2. Implemente em `Publishers` o método `filter()` e adicione um teste unitário
para esta operação, baseado no teste [testPublisherMap()](https://github.com/isel-leic-mpd/mpd-2019-i41n/blob/master/aula31-reactive-streams-processor/src/test/java/org/isel/mpd/util/test/PublishersTest.java#L38).

## <a name="tpc-11">TPC 11</a> ##

1. Completar o exercício da aula e a  implementação de
   `SubscriptionFromArray<T>`
   * Substituir a implementação da classe `SubscriptionFromArray<T>` pela do
     aluno e verificar que passa o teste unitário.
2. Implementar o método `Publisher<T> filter(Publisher<T> src, Predicate<T> p)`
   com base na estrutura do método `map()`:
   * Verificar que passa no teste unitário a verificação `assertPublisherInBulk`
   * Verificar que passa no teste unitário a verificação
     `assertPublisherIndividually`

## <a name="tpc-12">TPC 12</a> ##

Implementar em `WeatherService` num método `Observable<WeatherInfo>
pastWeather(...)`. Note que o intervalo de datas passado a `pastWeather(...)`
pode incluir diferentes meses. Tenha em atenção a limitação do
**worldweatheronline**: _the enddate parameter must have the same month and year
as the date parameter._

Abordagem:
  * dado um intervalo de datas que inclui vários meses, repartir em
    sub-intervalos distintos para cada um dos meses. E.g.
    [pastWeatherOnSeveralMonths()](https://github.com/isel-leic-mpd/mpd-2019-i41n/blob/master/aula34-reactive-model/src/test/java/org/isel/mpd/weather/WeatherWebApiTest.java#L44)
  * juntar num único `Observable<WeatherInfo>` o histório de informações
    climatéricas de todos os sub-intervalos anteriores.
  * verifique o correcto funcionamento de `pastWeather(...)` de `WeatherService`
    implementando o respectivo teste unitário.

