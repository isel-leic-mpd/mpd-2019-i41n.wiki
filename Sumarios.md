**Aulas**:
* _19-02-2019_ - [Aula 01 - Apresentação e Padrões de Desenho](#aula-01)
* _21-02-2019_ - [Aula 02 - PD Decorator, try-with-resources, AutoCloseable](#aula-02)
* _26-02-2019_ - [Aula 03 - PD Strategy e Injecção de Dependências](#aula-03)
* _26-02-2019_ - [Aula 04 - PD Template Method; Queries naif; _Behavior Parameterization_ (Cap 2 -- Modern Java in Action)](#aula-04)
* _28-02-2019_ - [Aula 05 - Lambdas; Genéricos; Queries Lazy (Cap 3 -- Modern Java in Action)](#aula-05)
* _07-03-2019_ - [Aula 06 - Sequências; Implementações Lazy de `Iterable<T>`](#aula-06)
* _12-03-2019_ - [Aula 07 - Method References (secção 3.6)](#aula-07)
* _12-03-2019_ - [Aula 08 - Modelo de Domínio versus DTOs](#aula-08)
* _12-03-2019_ - [Aula 08 - Modelo de Domínio versus DTOs](#aula-08)
* _14-03-2019_ - [Aula 09 - Composição de Funções (Cap 3.8 -- Java 8 in Action)](#aula-09)
* _19-03-2019_ - [Aula 10 - Trabalho 1 laboratório; `Optional<T>`](#aula-10)
* _19-03-2019_ - [Aula 11 - Trabalho 1 laboratório](#aula-11)
* _21-03-2019_ - [Aula 12 - Composição de Funções (Cap 3.8 -- Java 8 in Action)](#aula-12)
* _26-03-2019_ - Aula 13 - Trabalho 1 laboratório
* _26-03-2019_ - Aula 14 - Trabalho 1 laboratório
* _28-03-2019_ - [Aula 15 - Composição; Métodos default (Cap 13 -- Java 8 in Action)](#aula-15)
* _02-04-2019_ - [Aula 16 - java.util.stream - (Cap 4 e 5 -- Java 8 in Action)](#aula-16)
* _02-04-2019_ - [Aula 17 - Spliterator e AbstractSpliterator](#aula-17)
* _04-04-2019_ - Aula 18 - Trabalho 2 laboratório
* _09-04-2019_ - Aula 19 - Trabalho 2 laboratório
* _09-04-2019_ - Aula 20 - Trabalho 2 laboratório
* _11-04-2019_ - [Aula 21 - `Sequence<T>`](#aula-21)
* _16-04-2019_ - [Aula 22 - `reduce()` e `collect()`](#aula-22)
* _16-04-2019_ - Aula 23 - Trabalho 2 laboratório
* _30-04-2019_ - [Aula 24 - Sequencial vs Paralelo (Cap 15.2 -- Java 8 in Action)](#aula-24)
* _30-04-2019_ - [Aula 25 - API assíncrona (Cap 15.2 -- Java 8 in Action)](#aula-25)
* _02-05-2019_ - [Aula 26 - CompletableFuture (Cap 15.4 -- Java 8 in Action)](#aula-26)
* _07-05-2019_ - [Aula 27 - CompletableFuture (Cap 16)](#aula-27)
* _07-05-2019_ - [Aula 28 - CompletableFuture (Cap 16)](#aula-28)
* _09-05-2019_ - [Aula 29 - CompletableFuture and Optional (Cap 11)](#aula-29)
* _14-05-2019_ - [Aula 30 - Reactive Streams (Cap 17.1, 17.2.1 e 17.2.2)](#aula-30)
* _14-05-2019_ - [Aula 31 - Processor -- operação intermédia (Cap 17.2.3)](#aula-31)
* _16-05-2019_ - [Aula 32 - _Adding an Executor to the Subscription_ (Cap 17.2.2)](#aula-32)
* _21-05-2019_ - [Aula 33 - RxJava (Cap 17.3)](#aula-33)
* _21-05-2019_ - [Aula 34 - Modelo reactivo](#aula-34)
* _23-05-2019_ - [Aula 35 - Modelo reactivo](#aula-35)
* _29-05-2019_ - Aula 36 - Trabalho 3 laboratório
* _29-05-2019_ - Aula 37 - Trabalho 3 laboratório
* _30-05-2019_ - [Aula 38 - Aplicação Web; Async Handlers; VertX](#aula-38)
* _04-06-2019_ - Aula 39 - Trabalho 3 laboratório
* _04-06-2019_ - Aula 40 - Trabalho 3 laboratório


## <a name="aula-01">Aula 01 - Apresentação e Padrões de Desenho</a>
_19-02-2019_

* Página no Github
* Regras de Avaliação 
* Bibliografia recomendada
* Âmbito da disciplina de Modelação e Padrões de Desenho
* Vantagens do **Desenvolvimento de Sw por Componentes**:
    * Redução da complexidade;
    * Promover a **reutilização**.
* Atributos de qualidade de software: 
   * Facilidade de manutenção
   * Legibilidade do código
   * Flexibilidade e Extensibilidade
   * Reutilização
* Paradigma funcional, construções como: **Funções de 1ª classe**, **Funções de Ordem Superior**, outras.
* Paradigma _Object Oriented_.
* Evolução das linguagens OO que passam a incluir construções do paradigma funcional (e.g. lambdas)
* Breve introdução ao conceito de **Padrão de Desenho** -- **desenho** de uma solução para um **problema recorrente**:
   * Descreve as características do problema;
   * Desenho da solução (NÃO código).
* Breve referência a alguns padrões de desenho object-oriented: 
    * _Composite_ – e.g. composição de componentes em Android `View` e `ViewGroup`
    * _Observer_ – e.g. eventos e subscritores em Android `class Example implements OnClickListener { ... button.setOnClickListener(this); ... }`
    * _Decorator_ – e.g. encadeamento de _streams_ de IO.
    * etc
* Revisão de diagramas de classes.
* Existem 23 padrões de desenho OO catalogados no livro do **Eric Gamma** et al.
* Conceito de **aplicação empresarial** (referência a **Martin Fowler**)
* Padrões de Desenho para aplicações empresariais
* Relativizar a importância dos padrões de desenho OO em linguagens "híbridas" (linguagens OO com construções funcionais, tais como lambdas).
* Muitos padrões de desenho são simplificados pelo uso de funções de 1ª classe.
* Introdução à Programação Assíncrona.
* Atenção ao **Número crescente de bibliotecas com APIs assíncronas**.
* Promover a **concorrência** sem a programação explícita com _threads_ (aspectos internos tratados em Programação Concorrente)

## <a name="aula-02">Aula 02 - PD Decorator, try-with-resources, AutoCloseable</a>
_21-02-2019_

* Aplicações com fonte de dados, e.g. Base de Dados, ficheiros, Web API, ou outra.
* Distinção entre Web APP (`->` GUI) e Web API (`->` dados em Json, XML, CSV, ou outro).
* Exemplo de utilização da Web API https://www.worldweatheronline.com/developer/api/historical-weather-api.aspx
* Pedidos HTTP numa aplicação Java com classe `URL`.
* Ler o corpo da resposta HTTP com `InputStream`.
* Cuidados na libertação de recursos nativos -- `close()`
* _try-with-resources_ e interface `AutoCloseable` `<=>` `IDisposable` no .net
* Processamento do `InputStream` com: `new BufferedReader(new InputStreamReader(inputStream)))`
* Encadeamento baseado no padrão de desenho **Decorator**:
  * `BufferedReader` e `InputStreamReader` com o mesmo tipo base `Reader`
  * `BufferedReader` encapsula qualquer subtipo de `Reader`
  * `BufferedReader(Reader)` 
  * Semelhanças estruturais com o padrão de desenho **Composite**.

***

* Desenho da classe `WeatherWebApi`
* Desenho da classe `WeatherInfo`
* Implementação da versão 1 do método `pastWeather()`
* Implementação da versão 2 do método `pastWeather(lat, log, from, to)`
* Criação de teste unitário baseado em `Junit`


## <a name="aula-03">Aula 03 - PD Strategy e Injecção de Dependências</a>
_26-02-20019_

* Refactor da classe `WeatherWebApi` colocando em `HttpRequest` a concretização do pedido HTTP.
* Implementação de um `MockRequest` que simula o pedido HTTP lendo de um ficheiro.
* Interface `Request` como base de `MockRequest` e `HttpRequest`.
* Padrão de Desenho **Strategy** -- Cada estratégia concreta fornece uma implementação de `Request`.
* **Injecção de Dependência** via construtor.
* _Code Coverage_
* Divisão entre Domínio e código utilitário: `org.isel.mpd.weather` e `org.isel.mpd.util`.

## <a name="aula-04">Aula 04 - PD Template Method; Queries naif; _Behavior Parameterization_ (Cap 2 -- Modern Java in Action)</a>
_26-02-20019_

* Eliminação de código repetido entre os métodos `getLines()` de `HttpRequest` e `MockRequest`
* _Refactoring_ com aplicação do padrão de desenho **Template Method**:
  * Nova classe `AbstractRequest` com método `getLines()` -- **método template** com o esqueleto do algoritmo comum a todas as políticas de obtenção de `InputStream`;
  * Duas especializações que implementam o método abstracto `openStream()` com a parte variável do algoritmo -- **método gancho** -- obtendo o `InputStream` a partir de um `URL` ou de um ficheiro.

***

* Execução de queries sobre o histórico do tempo em Fevereiro de 2019:
   1.	Filtrar os dias em que esteve sol (`weatherDesc` igual a `”Sunny”` ): `List<WeatherInfo> filterSunnyDays (List <WeatherInfo> src)`
   2.	**Parametrizar o valor** da descrição a comparar com `weatherDesc`: ` List<WeatherInfo> filterByDesc(List<WeatherInfo> src, String desc)`
   3.	Abstracção sobre o critério de pesquisa através de uma interface -- `WeatherPredicate`: `List<WeatherInfo> filter(List<WeatherInfo> src, WeatherPredicate pred)`
* Distinção entre parametrização de **valor** vs **comportamento**
* Introdução à técnica de **Behavior Parameterization** (Cap 2 -- Modern Java in Action)
* **Comportamento** parametrizado através de uma função.
* Um **Tipo Função** = Interface com 1 método (_Interface Funcional_)
* Introdução às **Expressões Lambda** como representação de **métodos anónimos** (Cap 3 -- Modern Java in Action):
   * Tal como uma _inner classe anónima_ resulta na criação de uma nova classe com um nome atribuído pelo compilador.
   * Uma **expressão lambda** resulta na criação de um novo método com um nome atribuído pelo compilador (**método anónimo**)
* A utilização de **expressões lambda** evidencia a **parametrização de comportamento** onde é visível a passagem explícita de **código por parâmetro**.

## <a name="aula-05">Aula 05 - Lambdas; Genéricos; Queries Lazy (Cap 3 -- Modern Java in Action)</a>

* `EagerQueries` **versão 4** - eliminar a dependência do **Modelo de Domínio**
* Distinção entre **parâmetros formais** vs **parâmetros (argumentos) actuais**
* Noção de **parâmetro de tipo** e **tipo parametrizado** (genérico)
* **Métodos Genericos**: Métodos com parâmetros de tipo
* **Inferência** dos parâmetros de tipo da Expressão Lambda
* Implementação de métodos utilitários **parametrizados**: `filter`, `map`, `skip` e `count`.
* **Operações Terminais** – produzem resultados que NÃO são sequências. E.g. `count()`.
* **Operações Intermédias** - produzem novas sequências. E.g. `map()` e `filter()`.
* Introdução das operações de `EagerQueries` no parsing em `WeatherWebApi`

***

* `LazyQueries` **versão 5** - implementação _Lazy_.
* Noção de **Sequência**
* Exemplos de tipos sequência: `Iterable`, `IEnumerable` (em .Net), `Sequence` (em Kotlin).
* Implementação das operações _Lazy_ com `Iterable`.
* Actualização das assinaturas de `filter()`, `map()`, etc para trabalharem com `Iterable<T>` em vez de `List<T>`
* Implementação lazy de `map()`: `return () -> new IteratorMap();`
* Características de uma **Sequência**:
  1. _Lazy_ – elementos computados _on demand_
  2. [Deforestation](https://en.wikipedia.org/wiki/Deforestation_(computer_science))
     – eliminar estruturas auxiliares (e.g. listas) em operações intermédias
     (e.g. `filter()`, `map()`, `limit()`, etc).
  3. Podem ser infinitas (e.g. `iterate()`)
* “_You can see a sequence as a set of values spread out in time. In contrast, a collection is a set of values spread out in space (here, computer memory)._” (cited in _Modern Java in Action_)
* Comparação entre [Sequencias versus Colecções](collections-versus-sequences.pdf).


## <a name="aula-06">Aula 06 - Sequências; Implementações Lazy de `Iterable<T>`</a>

* Sequências infinitas – sequências baseadas no resultado de uma função -- e.g. aplicar ao `Math::random`.
* Sequências infinitas são obrigatoriamente _Lazy_ `=>` não é possível manter uma lista auxiliar com os elementos.
* Implementar `Iterable<T> generate(Supplier<T> s)`
   * Implementação _lazy_ com um iterador auxiliar.
* Operações de _short-circuit_ - computação finita sobre uma sequência infinita. E.g. `limit()`, `first()`.
   * E.g. `limit(generate(Math::random), 7);`
* Categorias de operações sobre sequências:
  * _intermédias_ -- e.g. `map()`, `filter()`, `limit()`: `Seq -> Seq`
  * _factory_ -- e.g. `generate()`, `iterate()`: `... -> Seq` 
  * _terminais_ -- e.g. `first()`, `max()`: `Seq -> R`
  * _short-circuiting_ -- e.g. `first()`, `limit()`
* Implementação de `IteratorInputStream` e sua utilização em `AbstractRequest`.
* Impossibilidade de usar _try-with-resources_ sobre o `InputStream` passado a `IteratorInputStream`


## <a name="aula-07">Aula 07 - Method References (secção 3.6)</a>

* Resolução do TPC;
* Adiar a abertura do `InputStream` `=>` passar a `IteratorInputStream` um `Supplier<InputStream>`

***

* Papel da Anotação `@FunctionalInterface`
* Análise de funções do `java.util.function` e respectivos **descritores de
  funções**: `Predicate<T>`, `Function<T,R>`,  `Supplier<T>` e `Consumer<T>`.

***

* Um **Tipo Função** = Interface com 1 método (_Interface Funcional_)
* **Descritor** de uma Função versus **Assinatura**
* **Descritor** de uma Função: `Tipos de Parâmetros` `=>` `Tipo de Retorno`
* Sintaxe de **Method References** e conceito de **target reference**
* As 3 formas de **target reference** em Java -- exemplos:
   * métodos estáticos e.g. `Math::random`;
   * métodos de instância para um objecto existente --e.g. `out::println`
   * método de instância para objecto, que corresponderá ao **primeiro argumento da lambda** -- e.g. `WeatherInfo::getTempC`
* Preferência pela utilização de **Method Reference** no lugar de lambda, sempre que a lamba apenas faça o reencaminhamento para um método => **Evita uma indirecção adicional**

## <a name="aula-08">Aula 08 - Modelo de Domínio versus DTOs</a>

* **DTOs** definidos por: `WeatherInfo` e `LocationInfo`
* **DTOs**: 
    * imutáveis e **sem** relações entre entidades.
    * Intanciados pelo _Data Source_, e.g. `WeatherWebApi`
    * Conceito de **DTO** ([Data transfer object](https://en.wikipedia.org/wiki/Data_transfer_object))
* **Model**: 
    * Associação entre **Entidades de Domínio**: e.g. `Location` `--->*` `Weather`
    * **Independente** do _Data Source_, e.g. `WeatherWebApi`
    * Instanciados por serviços, e.g. `WeatherService`
* `WeatherService` `------>` `WeatherWebApi` `------>` `Request`

## <a name="aula-09">Aula 09 - Composição de Funções (Cap 3.8 -- Java 8 in Action)</a>

* Resolução do TPC -- Opção 1 -- padrão de desenho _Decorator_:
  * `CountableRequest` extende `AbstractRequest` e tem um `AbstractRequest` (campo `req`).
  * `CountableRequest` pode encapsular qualquer subtipo de `AbstractRequest`.
  * e.g. `new CountableRequest(new HttpRequest())` ou `new CountableRequest(new MockRequest())` 
* Resolução do TPC -- Opção 2 -- Composição de Funções:

```java
Request r = new HttpRequest();
int[] count = {0};
Request req = path -> {
   count[0]++;
   return r.getLines(path);
};
```

***

* Introdução à notação [**JSON**](http://json.org/)
* Análise da estrutura da resposta JSON de `api.worldweatheronline.com` para `/search` e `/pastWeather`
* Implementação das classes DTO de suporte à API Rest de World Weather Online.
* Implementação de `WeatherRestApi` como implementação da interface `WeatherApi`

## <a name="aula-10">Aula 10 - Trabalho 1 laboratório; `Optional<T>`</a>

* `Optional<T>` - um contentor para representar a presença ou ausência de um valor:
   * `isPresent()` – retorna `true` se contiver um valor
   * `get()`: `T` – retorna o valor presente, caso contrário lança `NoSuchElementException`

## <a name="aula-11">Aula 11 - Trabalho 1 laboratório</a>

Esclarecimento de dúvidas do Trabalho 1.

## <a name="aula-12">Aula 12 - Composição de Funções (Cap 3.8 -- Java 8 in Action)</a>

* Correcção do TPC05
* Atrasar os pedidos HTTP resultantes da relação `Location` `------>` `WeatherInfo`;
* `Iterable<WeatherInfo> wis = () -> api.pastWeather(...).iterator();`

***

* Conceito de [_Higher-order function_](https://en.wikipedia.org/wiki/Higher-order_function)
* Métodos `default` e interfaces -- **Capítulo 13**
* Exemplos de métodos default na API de `Function`: `compose()` e `andThen()`
* Análise dos parâmetros genéricos de `Function.andThen()`
* Exemplo de utilização do `andThen()`: 

```java
Request r = new HttpRequest();
Function<String, String> counter = path -> { count[0]++; return path; };
Function<String, Iterable<String>> req = counter.andThen(r::getLines);
```

* Análise da utilização equivalente com `compose()`
* Implementação da função utilitária `max(Iterable<T> src, Comparator<T> cmp)`
* Análise da função de ordem superior `Comparator.Comparing(Function<T, Comparable<R>> prop)`
* Implementação de uma função utilitária `comparing`: `<T, R extends Comparable<R>> Comparator<T> comparing(Function<T, R> getter)`
* Análise da função de ordem superior `Comparator.andThen(Function<T, Comparable<U>> getter2)`
* Encadeamento de chamadas  sucessivas com `andThen()`
* Apresentação do [TPC06](https://github.com/isel-leic-mpd/mpd-2019-i41n/wiki/TPC#tpc-06)

## <a name="aula-15">Aula 15 - Composição; Métodos default (Cap 13 -- Java 8 in Action)</a>

* Resolução do [TPC06](https://github.com/isel-leic-mpd/mpd-2019-i41n/wiki/TPC#tpc-06)
* **Versão 2**: Implementação de `Comparator<T, U> andThen(Function<T, U> getter2)`
* Evidenciar a aplicação do padrão de desenho _Decorator_ na implementação do `andThen`
* Simplificação do padrão de desenho _Decorator_ com recurso a métodos `default`
* **Versão 3**: Implementação de `Cmposable<T, U> andThen(Function<T, U> getter2)`
* Evidenciar o efeito numa [API
  Fluente](https://en.wikipedia.org/wiki/Fluent_interface) como por exemplo:
```java
Cmposable<WeatherInfo> cmp = comparing(WeatherInfo::getDesc)
                                .andThen(WeatherInfo::getTempC)
                                .andThen(WeatherInfo::getPrecipMM)
                                .andThen(WeatherInfo::getDate);
```

## <a name="aula-16">Aula 16 - java.util.stream - (Cap 4 e 5 -- Java 8 in Action)</a>

* Substituição de `LazyQueries` e `Iterable` no package `weather` por `java.util.stream`.
* **Streams API do Java 8** NÃO é só a disponibilização de um conjunto de
  funções (e.g. `map`, `filter`, `limit`, etc) utilitárias mas também: 
   1. Linguagem fluente => Maior expressividade
   2. Processamento on demand/lazy (`<=>` `Queries` com `Iterable`)
   3. Internal vs. external iteration (`spliterator()` vs `iterator`)
   4. ~Capacidade de Processamento paralelo~ (**!!!! Cuidado !!!!**).
* Exemplo API fluente:

```java
Integer maxTemp = data
    .filter(s -> !s.startsWith("#")) // Filter comments
    .skip(1)                         // Skip line: Not Available
    .filter(isEvenLine)              // Filter even lines
    .map(WeatherInfoDto::valueOf)
    .map(WeatherInfoDto::getTempC)
    .max(Integer::compare)
    .get();
```

* Formas de iterar sobre `Stream`: 
    * **Iterador Externo** – Obtém (**ASK**) os elementos do iterador: `iter = data.iterator(); T item = iter.next(); item.…` 
    * **Iterador Interno** – Diz (**TELL**) ao iterador o que fazer: `iter = data.spliterator(); iter.tryAdvance(item -> … )` 
* **Operações Terminais** – produzem resultados que NÃO são Streams. E.g. void, `List`, Array, etc.
* **Operações Intermédias** - produzem novos Streams.
* !!!! **Streams NÃO podem ser iterados mais que 1 vez**!!!! => Excepção: `stream has already been operated upon or closed”`
* "_you can see a stream as a set of values spread out
in time. In contrast, a collection is a set of values spread out in space (here, computer memory)_"
* Opções para iterar um `Stream` mais que 1x:
   * `Supplier<Stream<...>>` -- mas pode implicações em IO.
   * Guardar o resultado do `Stream` em memória e.g. `arr = str.toArray(...)` e posteriormente usar `Stream.of(arr)`.

## <a name="aula-17">Aula 17 - Spliterator e AbstractSpliterator</a>

* Como implementar uma operação sobre `Stream` que retorna um novo `Stream`?
   1. Implementar um iterador `=>` preferencialmente `Spliterator`
   2. Criar um stream a partir do iterador anterior com
      `StreamSupport.stream(…)`;
* Vantagens de `Spliterator`: 
   1. “_lower per-element access costs_”, Bryan Goetz
   2. `Stream` trabalha intrinsecamente com `Spliterator`, logo se usar
      `Iterator` implica ser convertido.
* **Exercício**: implementação de uma operação `collapse()` que junta elementos adjacentes iguais:
  * `static <T> Stream<T> collapse(Stream<T> src)`
* **versão 1** - Implementação de um iterador auxiliar `IteratorCollapse`.
* **versão 2** - Implementação de um iterador auxiliar `SpliteratorCollapse`.
* Overheads da conversão de `Iterator` em `Stream` (**versão 1**): 

```java
Iterable<T> srcIter = () -> src.iterator();
Iterable<T> res = () -> new IteratorCollapse(srcIter); // Overhead 1: () -> ...
return StreamSupport.stream(res.spliterator(), false); // Overhead 2: res.spliterator()
```

* `AbstractSpliterator` -- base para iteradores sem capacidade de processamento paralelo.
* Implementação de um `SpliteratorCollapse` `<=>` `CollapseIterator`:
   * ++ conciso
   * um único método ` boolean tryAdvance(Consumer< T> action)`
   * **sem** _overhead_ de conversão de `Iterator` `--->` `Spliterator`: `stream(new CollapseSpliterator<>(src.spliterator()), false)`

## <a name="aula-21">Aula 21 - `Sequence<T>`</a>

* **Criação de Streams**:
    * método estático de `Stream`:  `<T> Stream<T> of(T... values)` -- stream de valores
    * método estático de `Stream`:  `<T> Stream<T> empty()`
    * método estático de `Arrays`:   `<T> Stream<T> stream(T[] array)`
    * método estático de `Arrays`:   sobrecarga para cada tipo primitivo e.g. ` IntStream stream(int[] array)`
* Streams infinitas – streams de funções: 
   * `Stream<T> generate(Supplier<T> s)` -- e.g. aplicar ao MathRandom.
   * Existem versões que **evitam boxing** como: `IntStream::generate(IntSupplier)` 
   * ` Stream<T> iterate(T seed, final UnaryOperator<T> f)`

***

* Implementação de uma nova interface `Sequence<T>` com métodos utilitários (`map`, `filter`, etc) sobre sequências de elementos:
   1. método de iteração abstracto: ` boolean tryAdvance(Consumer< T> action)`
   2. métodos estáticos: `of(T...values)`, `generate(Supplier<T>)` e `of(Stream<T> values)`, 
   3. métodos default: `map()` e `limit()`
* Conversão de `Stream` `---->` `Sequence` com `src.spliterator()::tryAdvance`

## <a name="aula-22">Aula 21 - `reduce()` e `collect()`</a>

* _Numeric Streams_ (Cap. 5.6 Java 8 in Action)
* **Cuidados na utilização de tipos primitivos e operações de boxing**
* Especializações de `java.util.function` para tipos primitivos, e.g. `IntFunction`, `IntConsumer`, `IntPredicate`, etc.
* Sobrecarga do método `map` para o tipo primitivo `int` -- `mapToInt()`
* Streams de tipos primitivos: `IntStream`, `DoubleStream`, `LongStream`,
* `mapToInt()` e `mapToObj()`

***

* Método `reduce()`
* Implementar em `Sequence` `reduce(T seed, BinaryOperator<T> acc)`
* Implementar em `Sequence` `reduce(U seed, BiFunction<U, T, U> acc)`
* Testar o `reduce()` para fazer `max` e um `sum`
* Análise de um caso de um `reduce()` com estado mutável patilhado.
* Realização de um `toList` através de um `reduce`:
  * através de `reduce(U, BiFunction<U, T, U>, BinaryOperator<U>)`
  * papel do `combiner`
  * `parallel().reduce(new LinkedList<Integer>(), (lst, curr) -> {...`
  * **resultados inconsistentes** !!!!
* `collect` -- _mutable reduction operation_
* Detalhe de `<R> R collect(Supplier<R>, BiConsumer<R,? super T>, BiConsumer<R,R>)`
* Evidenciar o facto de `collect` receber `Consumers` que retornam `void` e como tal pressupõem que actuam sobre os parâmetros recebidos.
* Utilização de `collect` com _method handles_ `.collect( ArrayList::new, List::add, List::addAll );`
* Método `<R,A> R collect(Collector<? super T,A,R> collector)`
* Interface `interface Collector<T, A, R>`
* Collectors de `java.util.stream.Collectors`:
   * `toList()`;
   * `counting()`
   * `maxBy()`
   * ` joining(CharSequence delimiter)`

## <a name="aula-24">Aula 24 - Sequencial vs Paralelo</a>

* Distinção entre Concorrência `!=` Paralelismo
* Programação assíncrona `=>` objectivo: **NÃO Bloquear**
* **Partilha de estado mutável** => sincronização (FORA do âmbito de MPD)
* Evitar **Partilha de estado mutável**

*** 

* Exercício: contar o número de total de linhas de uma sequência de ficheiros.
* `java.io`
* `java.nio.Files` -- **Atenção** tem API bloqueante
* `Files.lines(path).count()` -- bloqueante
* Modelo de chamada síncrono
* **Versão 0**: execução sequencial da contabilização do número de linhas de vários ficheiros.
* **Versão 1**: paralelização através da criação explícita de instâncias de `Thread`
* API de `Thread`: `Thread(Runnable)`, `start()` e `join()`.
* Esquematização num diagrama de sequência que evidencia a diferença entre o modelo de chamada **síncrono** versus **assíncrono**.

## <a name="aula-25">Aula 25 - API assíncrona</a>

* **Versão 1**: !!! _Overhead_ na manipulação explícita de _Threads_ !!!
* **Versão 2**: Utilização de um _Thread Pool_ (e.g. `ExecutorService`).
* Distinção entre _Thread_ `!=` _Task_ (processamento `!=` trabalho)
* API de `ExecutorService`: `Future<T> submit(Callable<T>)`; `T get()` de `Future<T>`
* **Versão 3**: Utilização de uma API de IO Assíncrona, e.g. `AsyncFiles` (https://github.com/javasync/AsyncFileRw)
* API de `AsyncFiles`: `readAll(String,  BiConsumer<Throwable, String>)`
* Usar API Assíncrona `=>` implementar API Assíncrona
* !!!! **NÃO bloquear** !!!! `=>` evitar `.get()` ou `.join()`
* Desenho de uma API assíncrona para o `countLines`: 
  * `void countLines(BiConsumer<Throwable, Integer> callback, String...paths)`

## <a name="aula-26">Aula 26 - CompletableFuture (Cap 15.4 -- Java 8 in Action)</a>

* **Modelo de chamada Assíncrono**
* Abordagens de chamada assíncrona:
   1. [Callback](https://en.wikipedia.org/wiki/Callback_(computer_programming)) e.g. node.js
   2. [Promises](https://en.wikipedia.org/wiki/Futures_and_promises), e.g. .net `<=> Task`, Java `<=> CompletableFuture`
   3. [`async`, `await`](https://en.wikipedia.org/wiki/Await)

***

* ` CompletableFuture<T>` implementação em Java do conceito de promise.
* !!!ALERTA!!!! NÃO bloquear na obtenção da resposta : `Response resp = whenResponse.join()`
* _Tell don’t Ask_
* _Promise_:
   * Contentor de um resultado
   * **Continuações** permitem especificar _”o que fazer”_ quando o resultado está completo
* Utilização de continuações para manipular subsequentes transformações do resultado do `CompletableFuture<T>`
* Correspondência entre as operações de `Stream` e de `CompletableFuture`:
  * `map(T --> R)` --- `thenApply(T --> R)`
  * `flatMap(T --> Stream<R>)` --- `thenCompose(T --> CF<R>)`
  * `peek(T --> void)` --- `whenComplete((T, Exception) --> void)`
  * `zip(Stream<R>, (T, R) -> U)` --- `thenCombine(CF<R>, (T,R) -> U)`
  * `forEach(T --> void)` --- `thenAccept(T --> void)`

## <a name="aula-27">Aula 27 - CompletableFuture (Cap 16)</a>

* Operações intermédias de `CompletableFuture` semelhantes às de `Stream`
* Combinar o resultado de dois `CompletableFuture` com `thenCombine()`
* Analogia ao `zip(Stream<U>, BiFunction<T,U,R): Stream<R>`:
  * `thenCombine(CF<U>, BiFunction<T,U,R): CF<R>`
* Utilização do `.thenAccept(n -> assertEquals(...))` no teste unitário para avaliar o resultado do CF
* !!!!**ALERTA** necessidade do `join()` a seguir ao `thenAccept()` no teste unitario.
* Analogia do `thenAccept(Consumer<T>)` com o `forEach(Consumer<T>)` de `Stream`
* Implementação de um `countLines(String...paths)`
* Combinar o resultado de vários `CompletableFuture` com `allOf()`
* `allOf​(CompletableFuture<?>... cfs): CompletableFuture<Void>`
* Utilização de `thenApply` para transformar `CF<void> --> CF<Integer>`
* `thenApply​(Function<T,R>): CompletableFuture<R>`
* Analogia a `map(Function<T,R>): Stream<R>`
* Resumo:
  * `thenCombine(CF<U>, BiFunction<T,U,R): CF<R>`
  * `thenAccept(Consumer<T>): CF<Void>`
  * `allOf​(CF<?>... cfs): CF<Void>`
  * `thenApply​(Function<T,R>): CF<R>`

## <a name="aula-28">Aula 28 - CompletableFuture (Cap 16)</a>

* Pedido HTTP assíncrono em Java com a biblioteca `AsyncHttpClient`:
```java
    CompletableFuture<Response> whenResponse = asyncHttpClient
            .prepareGet(path)
            .addHeader("...", "...")
            .execute()
            .toCompletableFuture();
```
* Implementação de `fetchAndSumBodies(Sring...urls)`
* Implementação de `fetchAndSumBodies(Path folder)`:
  * Pedido HTTP para o URL dado por cada ficheiro presente numa pasta;
  * Composição de resultados obtidos de `AsyncFiles` com `HttpAsyncClient`
  * `thenCompose(Function<T, CF<R>): CF<R>`
* Analogia entre o `thenCompose()` e o `flatMap()`

## <a name="aula-29">Aula 29 - CompletableFuture and Optional (Cap 11)</a>


* Implementação de `WeatherWebApi` com API Assíncrona usando `AsyncHttpClient`.
* Passagem de _return type_ de `Stream<WeatherInfo>` para `CompletableFuture<Stream<WeatherInfo>>`.
* !!! **Problema** na reutilização do `Stream<WeatherInfo>`
* Alteração de _return type_ para `CompletableFuture<List<WeatherInfo>>`
* `AsyncHttpClient` como `AutoCloseable` `=>` libertar recursos (i.e. `close()`)
* !!! **Problema** da impossibilidade de utilização de `try` _with resources_:
  * Execução assíncrona da continuação `.thenApply(Response::getResponseBody)`
* `.thenApply(body -> { close(ahc); return body; })` `<=>` `whenComplete(... -> close(ahc))`
* Analogia com o `peek` de `Stream`.
* Passagem de: 
```java
    .toCompletableFuture()
    .thenApply(resp -> {
                String body = resp.getResponseBody();
                close(ahc);
                PastWeatherDto dto = gson.fromJson(body, PastWeatherDto.class);
                return fromDtoToWeatherInfo(dto);
            });
```
para:
```java
    .toCompletableFuture()                 // CF<Response>
    .thenApply(Response::getResponseBody)  // CF<String>
    .whenComplete((res, ex) -> close(ahc)) // CF<String>
    .thenApply(WeatherWebApi::fromDtoToWeatherInfo) // CF<List<WeatherInfo>>
```

***

* _Using Optional as a better alternative to null_ Cap 11
* _How do you model the absence of a value?_
* _Reducing NullPointerExceptions with defensive checking_
* _Extracting and transforming values from Optionals with map_
* Correspondência entre operações de `Stream`, `Optional` e `CompletableFuture`:
<a href="https://gist.github.com/fmcarvalho/2be5ff6419f9d5d8df8c9c11fcd45271"><img width="800" alt="Stream-Optional-CF" src="https://user-images.githubusercontent.com/578217/57518402-d4e59f00-7310-11e9-8ae0-f41a91aafd64.png"></a>


(*) does not exist in JDK.

## <a name="aula-30">Aula 30 - Reactive Streams (Cap 17.1, 17.2.1 e 17.2.2)</a>

* _Reactive Streams_:
  1. _Streams_
  2. _potentially unbounded_
  3. Assíncronas
  4. _Nonblocking  backpressure_
* _composing asynchronous and event-based programs using observable collections_
* História:
  1. 2009 [.Net Reactive Extensions](https://github.com/dotnet/reactive). Um dos autores [Erik Meijer](https://en.wikipedia.org/wiki/Erik_Meijer_(computer_scientist)).
  2. 2013 [ReactiveX](http://reactivex.io/) suporte para Java, Js, Scala, etc
  3. 2013 envolvimento da Netflix, Pivotal, Lightbend, entre outras.
  4. 2013 Bibliotecas alternativas: Akka, Play, Reactor, Vert.X, etc.
  5. 2015 Standard integrante do JDK 9 `java.util.concurrent.Flow`.
* Baseado no padrão _publish-subscribe_ (_observer_ ou _listener_ no Android ).
* Revisão do padrão de desenho `Observer`
* Exemplo do `OnClickListener`
* **_Backpressure_** - possibilidade de o _listener_ dizer ao _publisher_
  (produtor de eventos) quantos eventos quer receber.
* Objectivo: o _publisher_ não "esmagar" o _subscriber_ (_observer_ ou _listener_)
* Detalhes das interfaces incluidas em `java.util.concurrent.Flow`:
  * `Publisher<T>`
  * `Subscription`
  * `Subscriber<T>`
* Implementação de um exemplo de geração aleatóra de temperaturas para uma cidade.

## <a name="aula-30">Aula 31 - Processor -- operação intermédia (Cap 17.2.3)</a>

* Interface `Processor<T,R>`
* Implementação de um `TempProcessor` que converte Fahrenheits em Celcius.
* Implementação da operação genérica: `Publisher<R> map(Publisher<T> src, Function<T,R> mapper)`

## <a name="aula-32">Aula 32 - _Adding an Executor to the Subscription_ (Cap 17.2.2)</a>

* _Adding an Executor to the TempSubscription_
* **Exercício**: implementar `static <T> Publisher<T> of(T...args)` com base no algoritmo 
de `TempSubscription`. Abordagem do método `of(...)`:
  * `return sub -> sub.onSubscribe(new SubscriptionFromArray<>(args, sub));`
  * implementar a classe `SubscriptionFromArray<T>`
* **TPC**: implementar `Publisher<T> filter(Publisher<T> src, Predicate<T> p)` com base no método `map()`

## <a name="aula-33">Aula 33 - RxJava (Cap 17.3)</a>

* Anatomia de um [_pipeline_ de _streams_](https://developer.ibm.com/articles/j-java-streams-3-brian-goetz/#stream-pipelines):
  * _data source_ `->` _intermediate op._`*` `->` _terminal op._
    1. _data source_ e.g. `Stream.of()`, `col.stream()`, `StreamSupport.stream(...)`, etc
    2. 0 ou várias operações intermédias: `map()`, `filter()`, `flatMap()`, `peek()`, `limit()`, etc
    3. Operação terminal: `forEach()`, `reduce()`, `collect()`, etc
* Implementar operações para `Publisher`:
  *  _data source_: `static <T> Publisher<T> of(T...args)`
  * operações intermédias: 
     * `Publisher<R> map(Publisher<T> src, Function<T,R> mapper)`
     * `Publisher<T> filter(Publisher<T> src, Predicate<T> p)`
* Diagramas de sequência demonstrando interacções entre:
  * _data source_ `<->` `Subscriber` intermédio `<->` `Subscriber` terminal.

***
* Implementações de `Publisher`:
  * `Flux` da biblioteca [Reactor](https://github.com/reactor/reactor-core)
  * `Flowable` da biblioteca [RxJava](https://github.com/ReactiveX/RxJava)
* Introdução ao RxJava:
* Distinção entre `Flowable` e `Observable` (**sem backpressure**)
* Interface `Observer`
* Criação de _data source_: `Observable.just( "first", "second" )`
* Operações terminais: 
  * `obs.subscribe(Observer<T>)`
  * `obs.subscribe(Consumer<T>)`
  * `obs.subscribe(Consumer<T>, Consumer<Throwable>)`
  * distinção entre `subscribe()` e `blockingSubscribe()`

## <a name="aula-34">Aula 34 - Modelo Reactivo</a>

* `CompletableFuture<Stream<WeatherInfo>>`
  * Resultado **assíncrono** de uma **sequência** de objectos `WeatherInfo`
  * _asynchronous stream_ `<=>` `Publisher` ou `Observable`
* Passagem de `CompletableFuture<Stream<WeatherInfo>>` para: 
  * `Observable<WeatherInfo>`
```java
CompletableFuture<Stream<WeatherInfo>> cfStrm = ...
Observable<WeatherInfo> pub = Observable
            .fromFuture(cfStrm)
            .flatMap(strm -> fromIterable(strm::iterator));
```
* **worldweatheronline**: _the enddate parameter must have the same month and
  year as the date parameter._
* **Exercício**: 
  * dado um intervalo de datas que inclui vários meses, repartir em
    sub-intervalos distintos para cada um dos meses. E.g.
    [pastWeatherOnSeveralMonths()](https://github.com/isel-leic-mpd/mpd-2019-i41n/blob/master/aula34-reactive-model/src/test/java/org/isel/mpd/weather/WeatherWebApiTest.java#L44)
  * juntar num único `Observable<WeatherInfo>` o histório de informações
    climatéricas de todos os sub-intervalos anteriores.
  * Implementar em `WeatherService` num método `Observable<WeatherInfo> pastWeather(...)`
* [TPC12](https://github.com/isel-leic-mpd/mpd-2019-i41n/wiki/TPC#tpc-12)

## <a name="aula-35">Aula 35 - Modelo Reactivo</a>

* Continução do exercício do [TPC12](https://github.com/isel-leic-mpd/mpd-2019-i41n/wiki/TPC#tpc-12)

<a href="https://raw.githubusercontent.com/wiki/isel-leic-mpd/mpd-2019-i41n/WS-WWA-Observable.png" target="_blank">
   <img src="WS-WWA-Observable.png" width="700px">
</a>

## <a name="aula-38">Aula 38 - Aplicação Web; Async Handlers; VertX</a>

* **Schemes**, e.g. _scheme_ `http://`--DNS e protocolo http
* _scheme_`/`domínio`/`_path_
* Passagem de parâmetros/dados por:
   1. _query-string_ 
   3. _path parameters_
   3. corpo do pedido
* Aplicação Web:
  * **Rota**: Associação  entre _path_ e _handler_
  * _handler_:
    1. Extrai parametros do pedido HTTP e passa-os ao serviço.
    2. Transforma o retorno do serviço em HTML e envia resposta HTTP.
  * _controller_ = `{handler1, handler2, ...}`
  * _view_ = representação do modelo (e.g. HTML)
  * _model_ - inclui _entidades de domínio_ (e.g. `WeatherInfo`, `Location`, etc )

***

* Utilização do [VertX](https://vertx.io/docs/vertx-web/java/#_using_vert_x_web)
para construção de uma aplicação Web com handlers assíncronos:
```java
Vertx vertx = Vertx.vertx();
Router router = Router.router(vertx);

router.route("/search/city").handler(ctx -> {
   HttpServerRequest req = ctx.request();
   HttpServerResponse resp = ctx.response();
   resp.putHeader("content-type", "text/plain");
   weather
         .search(req.getParam("name"))
         .subscribe(location -> resp.write(...);
});
router.route("/weather/:lat/:log").handler(ctx -> {
   ...
});

vertx
      .createHttpServer()
      .requestHandler(router)
      .listen(3000);
```