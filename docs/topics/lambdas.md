[//]: # (title: Funções de ordem superior e lambdas)

Funções em Kotlin são [de primeira classe](https://en.wikipedia.org/wiki/First-class_function), o que significa que podem ser armazenadas em variáveis e estruturas de dados, e podem ser passadas como argumentos para e retornadas de outras
[funções de ordem superior](#higher-order-functions). Você pode realizar com funções quaisquer operações que são possíveis para outros
valores que não são funções.

Para isso, o Kotlin, como uma linguagem de tipagem estática, usa uma família de
[tipos de função](#function-types) para representar funções, e oferece um conjunto de construções de linguagem especializadas, como
[expressões lambda](#lambda-expressions-and-anonymous-functions).

## Funções de ordem superior {id="higher-order-functions"}

Uma função de ordem superior é uma função que recebe funções como parâmetros ou retorna uma função.

Um bom exemplo de função de ordem superior é o [idioma de programação funcional `fold`](https://en.wikipedia.org/wiki/Fold_(higher-order_function))
para coleções. Ele recebe um valor inicial de acumulador e uma função de combinação, e constrói seu valor de retorno combinando consecutivamente
o valor atual do acumulador com cada elemento da coleção, substituindo o valor do acumulador a cada vez:

```kotlin
fun <T, R> Collection<T>.fold(
    initial: R, 
    combine: (acc: R, nextElement: T) -> R
): R {
    var accumulator: R = initial
    for (element: T in this) {
        accumulator = combine(accumulator, element)
    }
    return accumulator
}
```

No código acima, o parâmetro `combine` tem o [tipo de função](#function-types) `(R, T) -> R`, então aceita uma função
que recebe dois argumentos dos tipos `R` e `T` e retorna um valor do tipo `R`.
Ele é [invocado](#invoking-a-function-type-instance) dentro do loop `for`, e o valor retornado é então atribuído a `accumulator`.

Para chamar `fold`, você precisa passar a ele uma [instância do tipo de função](#instantiating-a-function-type) como argumento,
e expressões lambda ([descritas em mais detalhes abaixo](#lambda-expressions-and-anonymous-functions)) são amplamente usadas para
essa finalidade nas chamadas de funções de ordem superior:

```kotlin
fun main() {
    //sampleStart
    val items = listOf(1, 2, 3, 4, 5)
    
    // Lambdas are code blocks enclosed in curly braces.
    items.fold(0, { 
        // When a lambda has parameters, they go first, followed by '->'
        acc: Int, i: Int -> 
        print("acc = $acc, i = $i, ") 
        val result = acc + i
        println("result = $result")
        // The last expression in a lambda is considered the return value:
        result
    })
    
    // Parameter types in a lambda are optional if they can be inferred:
    val joinedToString = items.fold("Elements:", { acc, i -> acc + " " + i })
    
    // Function references can also be used for higher-order function calls:
    val product = items.fold(1, Int::times)
    //sampleEnd
    println("joinedToString = $joinedToString")
    println("product = $product")
}
```
{kotlin-runnable="true"}

## Tipos de função {id="function-types"}

O Kotlin usa tipos de função, como `(Int) -> String`, em declarações que lidam com funções: `val onClick: () -> Unit = ...`.

Esses tipos têm uma notação especial que corresponde às assinaturas das funções: seus parâmetros e valores de retorno:

* Todos os tipos de função têm uma lista entre parênteses de tipos de parâmetros e um tipo de retorno: `(A, B) -> C` denota um tipo que
  representa funções que recebem dois argumentos dos tipos `A` e `B` e retornam um valor do tipo `C`.
  A lista de tipos de parâmetros pode estar vazia, como em `() -> A`. O [tipo de retorno `Unit`](functions.md#unit-returning-functions)
  não pode ser omitido.

* Tipos de função podem opcionalmente ter um tipo *receiver* adicional, que é especificado antes do ponto na notação:
  o tipo `A.(B) -> C` representa funções que podem ser chamadas em um objeto receiver `A` com um parâmetro `B` e
  que retornam um valor `C`.
  [Literais de função com receiver](#function-literals-with-receiver) são frequentemente usados junto com esses tipos.

* [Funções suspend](coroutines-basics.md) pertencem a um tipo especial de tipo de função que tem
  um modificador *suspend* na notação, como `suspend () -> Unit` ou `suspend A.(B) -> C`.

A notação de tipo de função pode opcionalmente incluir nomes para os parâmetros: `(x: Int, y: Int) -> Point`.
Esses nomes podem ser usados para documentar o significado dos parâmetros.

Para especificar que um tipo de função é [nullable](null-safety.md#nullable-types-and-non-nullable-types), use parênteses assim:
`((Int, Int) -> Int)?`.

Tipos de função também podem ser combinados usando parênteses: `(Int) -> ((Int) -> Unit)`.

> A notação de seta é associativa à direita: `(Int) -> (Int) -> Unit` é equivalente ao exemplo anterior, mas não a `((Int) -> (Int)) -> Unit`.
>
{style="note"}

Você também pode dar a um tipo de função um nome alternativo usando [um alias de tipo](type-aliases.md):

```kotlin
typealias ClickHandler = (Button, ClickEvent) -> Unit
```

### Instanciando um tipo de função {id="instantiating-a-function-type"}

Há várias formas de obter uma instância de um tipo de função:

* Use um bloco de código dentro de um literal de função, em uma das seguintes formas:
    * uma [expressão lambda](#lambda-expressions-and-anonymous-functions): `{ a, b -> a + b }`,
    * uma [função anônima](#anonymous-functions): `fun(s: String): Int { return s.toIntOrNull() ?: 0 }`

  [Literais de função com receiver](#function-literals-with-receiver) podem ser usados como valores de tipos de função com receiver.

* Use uma referência chamável (callable reference) para uma declaração existente:
    * uma [função](#function-references) de nível superior, local, membro ou de extensão: `::isOdd`, `String::toInt`,
    * uma [propriedade](#property-references) de nível superior, membro ou de extensão: `List<Int>::size`,
    * um [construtor](#constructor-references): `::Regex`

  Incluem as [referências chamáveis vinculadas](#bound-and-unbound-references) que apontam para um membro de uma instância específica: `foo::toString`.

* Use instâncias de uma classe customizada que implementa um tipo de função como uma interface:

```kotlin
class IntTransformer: (Int) -> Int {
    override operator fun invoke(x: Int): Int = TODO()
}

val intFunction: (Int) -> Int = IntTransformer()
```

O compilador pode inferir os tipos de função de variáveis se houver informação suficiente:

```kotlin
val a = { i: Int -> i + 1 } // The inferred type is (Int) -> Int
```

Valores *não literais* de tipos de função com e sem receiver são intercambiáveis, então o receiver pode substituir
o primeiro parâmetro, e vice-versa. Por exemplo, um valor do tipo `(A, B) -> C` pode ser passado ou atribuído onde se espera um valor
do tipo `A.(B) -> C`, e o contrário também:

```kotlin
fun main() {
    //sampleStart
    val repeatFun: String.(Int) -> String = { times -> this.repeat(times) }
    val twoParameters: (String, Int) -> String = repeatFun // OK
    
    fun runTransformation(f: (String, Int) -> String): String {
        return f("hello", 3)
    }
    val result = runTransformation(repeatFun) // OK
    //sampleEnd
    println("result = $result")
}
```
{kotlin-runnable="true"}

> Um tipo de função sem receiver é inferido por padrão, mesmo que a variável seja inicializada com uma referência
> a uma função de extensão.
> Para mudar isso, especifique o tipo da variável explicitamente.
>
{style="note"}

### Invocando uma instância de tipo de função {id="invoking-a-function-type-instance"}

Um valor de tipo de função pode ser invocado usando seu [operador `invoke(...)`](operator-overloading.md#invoke-operator):
`f.invoke(x)` ou simplesmente `f(x)`.

Se o valor tiver um tipo receiver, o objeto receiver deve ser passado como o primeiro argumento.
Outra forma de invocar um valor de tipo de função com receiver é colocar o objeto receiver antes dele,
como se o valor fosse uma [função de extensão](extensions.md): `1.foo(2)`.

Exemplo:

```kotlin
fun main() {
    //sampleStart
    val stringPlus: (String, String) -> String = String::plus
    val intPlus: Int.(Int) -> Int = Int::plus
    
    println(stringPlus.invoke("<-", "->"))
    println(stringPlus("Hello, ", "world!"))
    
    println(intPlus.invoke(1, 1))
    println(intPlus(1, 2))
    println(2.intPlus(3)) // extension-like call
    //sampleEnd
}
```
{kotlin-runnable="true"}

### Funções inline {id="inline-functions"}

Às vezes é vantajoso usar [funções inline](inline-functions.md), que oferecem fluxo de controle flexível, em funções de ordem superior.

## Referência chamável {id="callable-reference"}

Referências chamáveis permitem referir-se a uma função, propriedade ou construtor sem chamá-lo ou acessá-lo imediatamente.
Você pode armazenar a referência em uma variável, passá-la para outra função ou invocá-la depois.

Para criar uma referência chamável, use o operador `::`:

```kotlin
fun isOdd(number: Int) = number % 2 != 0

fun main() {
    val numbers = listOf(1, 2, 3, 4, 5)

    // Pass a reference to isOdd()
    println(numbers.filter(::isOdd))
    // [1, 3, 5]
}
```
{kotlin-runnable="true"}

Objetos de referência chamável implementam interfaces de [reflexão](reflection.md), como `KFunction` e `KProperty`.

### Referências de função {id="function-references"}

Use uma referência de função para passar ou armazenar uma função existente como valor. Para se referir a uma função nomeada de nível superior ou local,
use `::functionName`:

```kotlin
fun calculateLength(text: String) = text.length

fun main() {
    val length: (String) -> Int = ::calculateLength

    println(length("Kotlin"))
    // 6
    println(::calculateLength.name)
    // calculateLength
}
```
{kotlin-runnable="true"}

Referências de função pertencem a um dos subtipos de [`KFunction<out R>`](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin.reflect/-k-function/), dependendo da quantidade de parâmetros.
Por exemplo, `KFunction3<T1, T2, T3, R>`.

Se várias funções tiverem o mesmo nome, o compilador usa o tipo de função esperado para selecionar a sobrecarga correspondente:

```kotlin
fun parse(value: String) = "String: $value"
fun parse(value: Int) = "Int: $value"

fun main() {
    val parseString: (String) -> String = ::parse
    val parseInt: (Int) -> String = ::parse

    println(parseString("Kotlin"))
    // String: Kotlin
    println(parseInt(22))
    // Int: 22
}
```
{kotlin-runnable="true"}

### Referências de propriedade {id="property-references"}

Use uma referência de propriedade quando precisar passar um acessor de propriedade verificado estaticamente. Por exemplo, outra função pode
usar a referência para selecionar qual valor ler ou atualizar.

Para criar uma referência de propriedade, use o operador `::`. Você pode ler a propriedade chamando a referência como uma função
ou usando a função `get()`. Uma referência de propriedade mutável também fornece `set()`:

```kotlin
var greeting = "Hello"

class User(var name: String)

fun main() {
    // A top-level property reference
    // No receiver is needed
    println(::greeting.get())
    // Hello

    ::greeting.set("Hi")
    println(greeting)
    // Hi

    val user = User("Jane")

    // An unbound member property reference
    // Pass a User receiver explicitly
    val unboundName = User::name
    println(unboundName.get(user))
    // Jane

    unboundName.set(user, "Jane Doe")
    println(user.name)
    // Jane Doe

    // A bound member property reference
    // Captures the user receiver
    val boundName = user::name

    println(boundName.get())
    // Jane Doe

    boundName.set("Jane Smith")
    println(user.name)
    // Jane Smith
}
```
{kotlin-runnable="true"}

Os tipos de referência de propriedade indicam quantos receivers são necessários:

* [`KProperty0<V>`](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin.reflect/-k-property0/) não requer receiver. Isso inclui propriedades de nível superior e propriedades vinculadas a um objeto.
* [`KProperty1<T, V>`](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin.reflect/-k-property1/) requer um receiver.
* [`KProperty2<D, E, V>`](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin.reflect/-k-property2/) requer dois receivers e representa uma propriedade de extensão de membro: um receiver para a classe que a contém e outro para o tipo estendido.

Propriedades mutáveis têm os tipos correspondentes [`KMutableProperty0`](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin.reflect/-k-mutable-property0/), [`KMutableProperty1`](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin.reflect/-k-mutable-property1/) e [`KMutableProperty2`](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin.reflect/-k-mutable-property2/).
Geralmente, você não precisa escrever esses tipos explicitamente, porque o compilador os infere a partir da referência.

> Para descobrir a propriedade em tempo de execução, use a [reflexão do Kotlin](reflection.md).
>
{style="tip"}

### Referências de construtor {id="constructor-references"}

Use uma referência de construtor quando uma API precisar de uma fábrica e um construtor existente já tiver os parâmetros
e o tipo de retorno exigidos. A referência de construtor permite que a API crie novas instâncias por meio de um valor de função.

Para criar uma referência a um construtor, use `::ClassName`:

```kotlin
data class User(val name: String, val age: Int)

fun createUser(factory: (String, Int) -> User): User =
    factory("Jane Doe", 22)

fun main() {
    val user = createUser(::User)
    println(user)
    // User(name=Jane Doe, age=22)
}
```
{kotlin-runnable="true"}

Referências chamáveis a construtores têm como tipo um dos subtipos de [`KFunction<out R>`](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin.reflect/-k-function/), dependendo da quantidade de parâmetros.

### Referências vinculadas e não vinculadas {id="bound-and-unbound-references"}

Uma referência a um membro pode ser _vinculada_ (bound) e _não vinculada_ (unbound):

* Uma referência vinculada captura uma instância específica e exige apenas os argumentos declarados da função. Use-a quando cada
  invocação deve usar o mesmo objeto.
* Uma referência não vinculada não está ligada a uma instância, então seu tipo de função inclui o receiver. Use-a quando quem chama
  deve fornecer o objeto.

```kotlin
class User(val name: String) {
    fun hasName(prefix: String) = name.startsWith(prefix)
}

fun main() {
    // The first parameter of an unbound reference is the User receiver
    val unbound: (User, String) -> Boolean = User::hasName
    println(unbound(User("Jane"), "Ja"))
    // true

    val jane = User("Jane")

    // Reference captures jane as its receiver
    val bound: (String) -> Boolean = jane::hasName
    println(bound("Doe"))
    // false
}
```
{kotlin-runnable="true"}

Funções de extensão seguem a mesma regra. Por exemplo, `String::isBlank` é não vinculada e precisa de um receiver `String`.
`"Kotlin"::isBlank` é vinculada e não recebe parâmetros.

## Expressões lambda e funções anônimas {id="lambda-expressions-and-anonymous-functions"}

Expressões lambda e funções anônimas são *literais de função*. Literais de função são funções que não são declaradas,
mas são passadas imediatamente como uma expressão. Considere o exemplo a seguir:

```kotlin
max(strings, { a, b -> a.length < b.length })
```

A função `max` é uma função de ordem superior, já que recebe um valor de função como seu segundo argumento. Esse segundo argumento
é uma expressão que é ela mesma uma função, chamada literal de função, que é equivalente à seguinte função nomeada:

```kotlin
fun compare(a: String, b: String): Boolean = a.length < b.length
```

Você também pode criar uma _expressão lambda suspend_ usando a palavra-chave `suspend`.
Uma lambda suspend tem o tipo de função `suspend () -> Unit` e pode chamar outras funções suspend:

```kotlin
val suspendingTask = suspend { doSuspendingWork() }
```

### Sintaxe de expressão lambda {id="lambda-expression-syntax"}

A forma sintática completa de expressões lambda é a seguinte:

```kotlin
val sum: (Int, Int) -> Int = { x: Int, y: Int -> x + y }
```

* Uma expressão lambda é sempre delimitada por chaves.
* As declarações de parâmetros, na forma sintática completa, ficam dentro das chaves e têm anotações de tipo opcionais.
* O corpo vem depois do `->`.
* Se o tipo de retorno inferido da lambda não for `Unit`, a última expressão (ou a única) dentro do corpo da lambda é tratada como valor de retorno.

Se você omitir todas as anotações opcionais, o que sobra fica assim:

```kotlin
val sum = { x: Int, y: Int -> x + y }
```

### Passando lambdas no final {id="passing-trailing-lambdas"}

De acordo com a convenção do Kotlin, se o último parâmetro de uma função for uma função, a expressão lambda passada como
argumento correspondente pode ser colocada fora dos parênteses:

```kotlin
val product = items.fold(1) { acc, e -> acc * e }
```

Essa sintaxe também é conhecida como *trailing lambda* (lambda no final).

Se a lambda for o único argumento dessa chamada, os parênteses podem ser omitidos por completo:

```kotlin
run { println("...") }
```

### it: nome implícito de um único parâmetro {id="it-implicit-name-of-a-single-parameter"}

É muito comum uma expressão lambda ter apenas um parâmetro.

Se o compilador conseguir interpretar a assinatura sem nenhum parâmetro declarado, esse parâmetro não precisa ser declarado, e o `->` pode ser omitido. O parâmetro será declarado implicitamente com o nome `it`:

```kotlin
ints.filter { it > 0 } // this literal is of type '(it: Int) -> Boolean'
```

### Retornando um valor de uma expressão lambda {id="returning-a-value-from-a-lambda-expression"}

Você pode retornar explicitamente um valor da lambda usando a sintaxe de [return qualificado](returns.md#return-to-labels).
Caso contrário, o valor da última expressão é retornado implicitamente.

Portanto, os dois trechos a seguir são equivalentes:

```kotlin
ints.filter {
    val shouldFilter = it > 0
    shouldFilter
}

ints.filter {
    val shouldFilter = it > 0
    return@filter shouldFilter
}
```

Essa convenção, junto com [passar uma expressão lambda fora dos parênteses](#passing-trailing-lambdas), permite um código no
estilo [LINQ](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/concepts/linq/):

```kotlin
strings.filter { it.length == 5 }.sortedBy { it }.map { it.uppercase() }
```

### Underscore para variáveis não utilizadas {id="underscore-for-unused-variables"}

Se o parâmetro da lambda não for usado, você pode colocar um underscore no lugar do nome dele:

```kotlin
map.forEach { (_, value) -> println("$value!") }
```

### Desestruturação em lambdas {id="destructuring-in-lambdas"}

A desestruturação em lambdas é descrita como parte das [declarações de desestruturação](destructuring-declarations.md#destructuring-in-lambdas).

### Funções anônimas {id="anonymous-functions"}

A sintaxe de expressão lambda acima não permite uma coisa: especificar o tipo de retorno da função. Na maioria dos casos,
isso é desnecessário, porque o tipo de retorno pode ser inferido automaticamente. No entanto, se você precisar especificá-lo explicitamente,
pode usar uma sintaxe alternativa: uma *função anônima*.

```kotlin
fun(x: Int, y: Int): Int = x + y
```

Uma função anônima se parece muito com uma declaração de função comum, exceto que o nome é omitido. O corpo dela pode ser
uma expressão (como mostrado acima) ou um bloco:

```kotlin
fun(x: Int, y: Int): Int {
    return x + y
}
```

Os parâmetros e o tipo de retorno são especificados da mesma forma que em funções comuns, exceto que os tipos dos parâmetros podem
ser omitidos se puderem ser inferidos do contexto:

```kotlin
ints.filter(fun(item) = item > 0)
```

A inferência do tipo de retorno em funções anônimas funciona como em funções normais: o tipo de retorno é inferido automaticamente
para funções anônimas com corpo de expressão, mas precisa ser especificado explicitamente (ou é assumido como `Unit`) para funções anônimas
com corpo de bloco.

> Ao passar funções anônimas como parâmetros, coloque-as dentro dos parênteses. A sintaxe abreviada que permite deixar a função fora dos parênteses funciona apenas para expressões lambda.
>
{style="note"}

Outra diferença entre expressões lambda e funções anônimas é o comportamento dos [returns não locais](inline-functions.md#returns).
Uma instrução `return` sem rótulo sempre retorna da função declarada com a palavra-chave `fun`. Isso significa que
um `return` dentro de uma expressão lambda retorna da função que a envolve, enquanto um `return` dentro de uma função anônima
retorna da própria função anônima.

### Closures

Uma expressão lambda ou função anônima (assim como uma [função local](functions.md#local-functions) e uma [expressão de objeto](object-declarations.md#object-expressions))
pode acessar o *closure* dela, que inclui as variáveis declaradas no escopo externo. As variáveis capturadas no closure
podem ser modificadas dentro da lambda:

```kotlin
var sum = 0
ints.filter { it > 0 }.forEach {
    sum += it
}
print(sum)
```

### Literais de função com receiver {id="function-literals-with-receiver"}

[Tipos de função](#function-types) com receiver, como `A.(B) -> C`, podem ser instanciados com uma forma especial de literais de função:
literais de função com receiver.

Como mencionado acima, o Kotlin permite [chamar uma instância](#invoking-a-function-type-instance) de um tipo de função com receiver fornecendo o *objeto receiver*.

Dentro do corpo do literal de função, o objeto receiver passado na chamada se torna um `this` *implícito*, para que você
possa acessar os membros desse objeto sem qualificadores adicionais, ou acessar o próprio objeto receiver usando
uma [expressão `this`](this-expressions.md).

Esse comportamento é semelhante ao de [funções de extensão](extensions.md), que também permitem acessar os membros do
objeto receiver dentro do corpo da função.

Aqui está um exemplo de literal de função com receiver junto com seu tipo, em que `plus` é chamado no objeto receiver:

```kotlin
val sum: Int.(Int) -> Int = { other -> plus(other) }
```

A sintaxe de função anônima permite especificar diretamente o tipo receiver de um literal de função.
Isso pode ser útil se você precisar declarar uma variável de tipo de função com receiver e usá-la depois.

```kotlin
val sum = fun Int.(other: Int): Int = this + other
```

Expressões lambda podem ser usadas como literais de função com receiver quando o tipo receiver puder ser inferido do contexto.
Um dos exemplos mais importantes desse uso são os [builders type-safe](type-safe-builders.md):

```kotlin
class HTML {
    fun body() { ... }
}

fun html(init: HTML.() -> Unit): HTML {
    val html = HTML()  // create the receiver object
    html.init()        // pass the receiver object to the lambda
    return html
}

html {       // lambda with receiver begins here
    body()   // calling a method on the receiver object
}
```

<!-- ia-translate: true -->
