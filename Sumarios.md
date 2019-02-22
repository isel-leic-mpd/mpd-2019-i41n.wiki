**Aulas**:
* _19-02-2019_ - [Aula 01 - Apresentação e Padrões de Desenho](#aula-01)
* _21-02-2019_ - [Aula 02 - PD Decorator, try-with-resources, AutoCloseable](#aula-02)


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

## <a name="aula-01">PD Decorator, try-with-resources, AutoCloseable</a>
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