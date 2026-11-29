[//]: # (title: Funções)

Para declarar uma função em Kotlin:
* Use a palavra-chave `fun`.
* Especifique os parâmetros entre parênteses `()`.
* Inclua o [tipo de retorno](#return-types), se necessário.

Por exemplo:

```kotlin
//sampleStart
// 'double' is the name of the function
// 'x' is a parameter of Int type
// The expected return value is of Int type too
fun double(x: Int): Int {
    return 2 * x
}
//sampleEnd

fun main() {
    println(double(5))
    // 10
}
```
{kotlin-runnable="true" validate="false" id="kotlin-function-double"}

## Uso de funções {id="function-usage"}

Funções são chamadas da forma usual:

```kotlin
val result = double(2)
```

Para chamar um [membro](classes.md) ou uma [função de extensão](extensions.md#extension-functions), use um ponto `.`:

```kotlin
// Creates an instance of the Stream class and calls read()
Stream().read()
```

### Parâmetros {id="parameters"}

Declare os parâmetros de função usando a notação Pascal: `name: Type`.
Você deve separar os parâmetros com vírgulas e declarar explicitamente o tipo de cada um:

```kotlin
fun powerOf(number: Int, exponent: Int): Int { /*...*/ }
```

Quando você passa um objeto para uma função, o compilador passa uma cópia da referência a esse objeto.
A referência copiada aponta para o mesmo objeto, então a função pode modificar o estado mutável do objeto.

Parâmetros de função são somente leitura dentro do corpo da função (implicitamente declarados como `val`), então você não pode reatribuí-los:

```kotlin
class Counter(var value: Int)

fun reset(counter: Counter) {
    counter.value = 0    // Allowed: modifies the object
    counter = Counter(0) // Error: 'val' cannot be reassigned
}
```

Você pode usar uma [vírgula final](coding-conventions.md#trailing-commas) ao declarar parâmetros de função:

```kotlin
fun powerOf(
    number: Int,
    exponent: Int, // trailing comma
) { /*...*/ }
```

Vírgulas finais ajudam em refatorações e na manutenção do código:
você pode mover parâmetros dentro da declaração sem se preocupar com qual será o último.

> Funções em Kotlin podem receber outras funções como parâmetros e ser passadas como argumentos.
> Para mais informações, veja [](lambdas.md).
> 
{style="note"}

### Parâmetros com valores padrão {id="parameters-with-default-values"}

Você pode tornar um parâmetro de função opcional especificando um valor padrão para ele.
O Kotlin usa o valor padrão quando você chama a função sem fornecer um argumento correspondente a esse parâmetro.
Parâmetros com valores padrão também são conhecidos como _parâmetros opcionais_.

Parâmetros opcionais reduzem a necessidade de múltiplas sobrecargas, já que você não precisa declarar versões diferentes de uma função
apenas para permitir pular um parâmetro com um padrão razoável.

Defina um valor padrão acrescentando `=` à declaração do parâmetro:

```kotlin
fun read(
    b: ByteArray,
    // The default value of 'off' is 0
    off: Int = 0,
    // The default value of 'len' is calculated
    // as the size of the 'b' array
    len: Int = b.size,
) { /*...*/ }
```

Quando você declara um parâmetro **com** valor padrão antes de um parâmetro **sem** valor padrão,
você só pode usar o valor padrão [nomeando o argumento](#named-arguments):

```kotlin
fun greeting(
    userId: Int = 0,
    message: String,
) { /*...*/ }

fun main() {
    // Uses 0 as the default value for 'userId'
    greeting(message = "Hello!")

    // Error: No value passed for parameter 'message'
    greeting("Hello!")
}
```
{kotlin-runnable="true" validate="false" id="default-before-ordinary"}

[Lambdas no final](lambdas.md#passing-trailing-lambdas) são uma exceção a essa regra,
já que o último parâmetro precisa corresponder à função passada:

```kotlin
fun main() {
//sampleStart
fun greeting(
    userId: Int = 0,
    message: () -> Unit,
) {
    println(userId)
    message()
}

// Uses the default value for 'userId'
greeting() { 
    println("Hello!") 
}
// 0
// Hello!
//sampleEnd
}
```
{kotlin-runnable="true" id="default-before-trailing-lambda"}

[Métodos sobrescritos](inheritance.md#overriding-methods) sempre usam os valores padrão de parâmetros do método da base.
Ao sobrescrever um método que tem valores padrão de parâmetros, você deve omitir esses valores da assinatura:

```kotlin
open class Shape {
    open fun draw(width: Int = 10, height: Int = 5) { /*...*/ }
}

class Rectangle : Shape() {
    // It's not allowed to specify default values here
    // but this function also uses 10 for 'width' and 5 for 'height'
    // by default.
    override fun draw(width: Int, height: Int) { /*...*/ }
}
```

#### Expressões não constantes como valores padrão {id="non-constant-expressions-as-default-values"}

Você pode atribuir a um parâmetro um valor padrão que não seja constante.
Por exemplo, o padrão pode ser o resultado de uma chamada de função ou de um cálculo que usa os valores de outros argumentos,
como o parâmetro `len` neste exemplo:

```kotlin
fun read(
    b: ByteArray,
    off: Int = 0,
    len: Int = b.size,
) { /*...*/ }
```

Parâmetros que se referem aos valores de outros parâmetros devem ser declarados depois na ordem.
Neste exemplo, `len` deve ser declarado depois de `b`.

Em geral, você pode atribuir qualquer expressão como valor padrão de um parâmetro.
No entanto, valores padrão só são avaliados quando a função é chamada **sem** o parâmetro correspondente
e um valor padrão precisa ser atribuído.
Por exemplo, esta função imprime uma linha apenas quando é chamada sem o parâmetro `print`:

```kotlin
fun main() {
//sampleStart
    fun read(
        b: Int,
        print: Unit? = println("No argument passed for 'print'")
    ) { println(b) }
    
    // Prints "No argument passed for 'print'", then "1"
    read(1)
    // Prints only "1"
    read(1, null)
//sampleEnd
}
```
{kotlin-runnable="true" id="non-constant-default"}

Se o último parâmetro em uma declaração de função tem tipo funcional,
você pode passar o argumento [lambda](lambdas.md#lambda-expression-syntax) correspondente como argumento nomeado ou [fora dos parênteses](lambdas.md#passing-trailing-lambdas):

```kotlin
fun main() {
    //sampleStart
    fun log(
        level: Int = 0,
        code:  Int = 1,
        action: () -> Unit,
    ) { println (level)
        println (code)
        action() }
    
    // Passes 1 for 'level' and uses the default value 1 for 'code'
    log(1) { println("Connection established") }
    
    // Uses both default values, 0 for 'level' and 1 for 'code'
    log(action = { println("Connection established") })
    
    // Equivalent to the previous call, uses both default values
    log { println("Connection established") }
    //sampleEnd
}
```
{kotlin-runnable="true" id="lambda-outside-parentheses"}

### Argumentos nomeados {id="named-arguments"}

Você pode nomear um ou mais argumentos de uma função ao chamá-la.
Isso pode ajudar quando a chamada tem muitos argumentos.
Nesses casos, é difícil associar um valor a um argumento, especialmente se ele for `null` ou um valor booleano.

Quando você usa argumentos nomeados em uma chamada de função, pode listá-los em qualquer ordem.

Considere a função `reformat()`, que tem 4 argumentos com valores padrão:

```kotlin
fun reformat(
    str: String,
    normalizeCase: Boolean = true,
    upperCaseFirstLetter: Boolean = true,
    divideByCamelHumps: Boolean = false,
    wordSeparator: Char = ' ',
) { /*...*/ }
```

Ao chamar essa função, você pode nomear alguns dos argumentos:

```kotlin
reformat(
    "String!",
    normalizeCase = false,
    upperCaseFirstLetter = false,
    divideByCamelHumps = true,
    '_'
)
```

Você pode pular todos os argumentos com valores padrão:

```kotlin
reformat("This is a long String!")
```

Você também pode pular _alguns_ argumentos com valores padrão, em vez de omitir todos.
No entanto, depois do primeiro argumento pulado, você precisa nomear todos os argumentos seguintes:

```kotlin
reformat(
    "This is a short String!",
    upperCaseFirstLetter = false,
    wordSeparator = '_'
)
```

Você pode passar um [número variável de argumentos](#variable-number-of-arguments-varargs) (`vararg`) nomeando o argumento correspondente.
Neste exemplo, é um array:

```kotlin
fun mergeStrings(vararg strings: String) { /*...*/ }

mergeStrings(strings = arrayOf("a", "b", "c"))
```

<!-- Rationale for named arguments interaction with varargs is here https://youtrack.jetbrains.com/issue/KT-52505#focus=Comments-27-6147916.0-0 -->

> Ao chamar funções Java na JVM, você não pode usar a sintaxe de argumentos nomeados, porque o bytecode Java nem sempre preserva os nomes dos parâmetros de função.
>
{style="note"}

### Tipos de retorno {id="return-types"}

Quando você declara uma função com corpo de bloco (colocando instruções entre chaves `{}`), você deve sempre especificar
um tipo de retorno explicitamente. A única exceção é quando a função retorna `Unit`, [caso em que especificar o tipo de retorno é opcional](#unit-returning-functions).

O Kotlin não infere tipos de retorno para funções com corpo de bloco. O fluxo de controle delas pode ser complexo, o que deixa o
tipo de retorno pouco claro para quem lê e às vezes até para o compilador. No entanto, o Kotlin pode inferir o tipo de retorno de
[funções de expressão única](#single-expression-functions) se você não o especificar.

Funções em Kotlin retornam um único valor, mas esse valor pode conter vários dados. Para formas de representar esses
valores, veja [Retornar múltiplos valores](#return-multiple-values).

#### Retornar múltiplos valores {id="return-multiple-values"}

Quando você precisa retornar vários valores relacionados com significados distintos, declare uma [data class](data-classes.md), mesmo que a use com apenas uma função:

```kotlin
data class OrderSummary(
    val subtotal: Double,
    val tax: Double,
)

fun calculateOrderSummary(prices: List<Double>): OrderSummary {
    val subtotal = prices.sum()
    val tax = subtotal * 0.2
    return OrderSummary(subtotal, tax)
}

fun main() {
    val summary = calculateOrderSummary(listOf(12.50, 8.00, 4.50))

    println(summary.subtotal)
    // 25.0
    println(summary.tax)
    // 5.0
}
```
{kotlin-runnable="true" id="return-multiple-values-data-class"}

Uma data class funciona bem quando você precisa retornar vários valores com significados distintos. Se os valores retornados
forem do mesmo tipo e você quiser tratá-los como um grupo, considere retornar uma coleção:

```kotlin
data class Person(val name: String)

val friendGroups = listOf(
    listOf(Person("Alice"), Person("Bob")),
    listOf(Person("Charlie"), Person("Diana"), Person("Eve")),
    listOf(Person("Frank"))
)

fun findLargestGroupOfFriends(): List<Person> {
    return friendGroups.maxByOrNull { it.size } ?: emptyList()
}

fun main() {
    val largestGroup = findLargestGroupOfFriends()

    println(largestGroup.map { it.name })
    // [Charlie, Diana, Eve]
}
```
{kotlin-runnable="true" kotlin-min-compiler-version="1.4" id="return-multiple-values-list"}

Se você precisa retornar um número fixo de valores, também pode usar as data classes [`Pair`](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-pair/) ou [`Triple`](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-triple/)
da biblioteca padrão. No entanto, as propriedades delas têm nomes genéricos como `first`, `second` e `third`,
o que pode tornar o resultado difícil de entender.

Por exemplo, embora a função `calculateOrderTotals()` retorne um `Pair`, não fica claro o que cada `Double` representa:

```kotlin
fun calculateOrderTotals(prices: List<Double>): Pair<Double, Double> {
    val subtotal = prices.sum()
    val tax = subtotal * 0.2
    return Pair(subtotal, tax)
}

fun main() {
    val totals = calculateOrderTotals(listOf(12.50, 8.00, 4.50))

    // What does 'first' mean?
    println(totals.first)
    // 25.0
  
    // What does 'second' mean?
    println(totals.second)
    // 5.0
}
```
{kotlin-runnable="true" id="return-multiple-values-pair"}

Para resultados com significados distintos, prefira uma data class com nomes de propriedades descritivos, como demonstrado no
[exemplo da data class `OrderSummary`](#return-multiple-values).

### Funções de expressão única {id="single-expression-functions"}

Quando o corpo da função consiste em uma única expressão, você pode omitir as chaves e especificar o corpo após o símbolo `=`:

```kotlin
fun double(x: Int): Int = x * 2
```

Na maioria das vezes, você não precisa declarar explicitamente [o tipo de retorno](#return-types):

```kotlin
// Compiler infers that the function returns Int
fun double(x: Int) = x * 2
```

O compilador às vezes encontra problemas ao inferir tipos de retorno a partir de expressões únicas.
Nesses casos, você deve adicionar o tipo de retorno explicitamente.
Por exemplo, funções recursivas ou mutuamente recursivas (que chamam umas às outras)
e funções com expressões sem tipo, como `fun empty() = null`, sempre exigem um tipo de retorno.

Quando você usa um tipo de retorno inferido,
confira o resultado real, porque o compilador pode inferir um tipo menos útil para você.
No exemplo acima, se você quiser que a função `double()` retorne `Number` em vez de `Int`,
você precisa declarar isso explicitamente.

Se você usar uma instrução `return` dentro de um corpo de expressão, deve especificar o tipo de retorno explicitamente:

```kotlin
fun getDisplayNameOrDefault(userId: String?): String =
    getDisplayName(userId ?: return "default")
```

### Funções que retornam Unit {id="unit-returning-functions"}

Se uma função tem corpo de bloco e nenhum tipo de retorno explícito, o compilador infere o tipo de retorno dela como `Unit`.

`Unit` é um tipo que tem apenas um valor, que também se chama `Unit`. Esse valor é um [objeto](object-declarations.md), então existe apenas uma instância de `Unit`.
Diferente de `void` em outras linguagens, `Unit` é um tipo de verdade, e você pode usar o valor dele se o seu código precisar de um.
Assim, funções que produzem resultados e funções que apenas executam ações se encaixam no mesmo modelo de tipos: ambas retornam um valor
e podem ser representadas por tipos de função ou usadas com APIs genéricas.

Você não precisa especificar `Unit` em declarações de função nem retornar o valor dele explicitamente. No entanto, você deve especificar
`Unit` quando ele faz parte de um tipo de função, como `() -> Unit`. Por exemplo, vamos declarar uma função `printHello()` sem retornar `Unit`:

```kotlin
// The declaration of the functional type parameter ('action') still 
// needs an explicit return type
fun printHello(name: String?, action: () -> Unit) {
    if (name != null)
        println("Hello $name")
    else
        println("Hi there!")

    action()
}

fun main() {
    printHello("Kodee") {
        println("This runs after the greeting.")
        // Hello Kodee
        // This runs after the greeting.
    }

    printHello(null) {
        println("No name provided, but action still runs.")
        // Hi there!
        // No name provided, but action still runs.
    }
}
```
{kotlin-runnable="true" validate="false" id="return-unit-implicit"}

Isso é equivalente à declaração a seguir, mais verbosa, que especifica o tipo e o valor de retorno explicitamente:

```kotlin
//sampleStart
// `Unit` is required in the `() -> Unit` function type,
// but declaring `: Unit` as the return type of `printHello()` is optional
fun printHello(name: String?, action: () -> Unit): Unit {
    if (name != null)
        println("Hello $name")
    else
        println("Hi there!")

    action()
    // Returning the `Unit` value explicitly is optional
    return Unit
}
//sampleEnd
fun main() {
    printHello("Kodee") {
        println("This action runs when a name is given.")
        // Hello Kodee
        // This action runs when a name is given.
    }
    printHello(null) {
        println("This action runs when no name is provided.")
        // Hi there!
        // This action runs when no name is provided.
    }
}
```
{kotlin-runnable="true" validate="false" id="return-unit-explicit"}

### Número variável de argumentos (varargs) {id="variable-number-of-arguments-varargs"}

Para passar um número variável de argumentos para uma função, você pode marcar um dos parâmetros dela
(geralmente o último) com o modificador `vararg`.
Dentro da função, você pode usar um parâmetro `vararg` do tipo `T` como um array de `T`:

```kotlin
fun <T> asList(vararg ts: T): List<T> {
    val result = ArrayList<T>()
    for (t in ts) // ts is an Array
        result.add(t)
    return result
}
```

Depois, você pode passar um número variável de argumentos para a função:

```kotlin
fun <T> asList(vararg ts: T): List<T> {
    val result = ArrayList<T>()
    for (t in ts) // ts is an Array
        result.add(t)
    return result
}

fun main() {
    //sampleStart
    val list = asList(1, 2, 3)
    println(list)
    // [1, 2, 3]
    //sampleEnd
}
```
{kotlin-runnable="true" validate="false" id="varargs-aslist"}

Apenas um parâmetro pode ser marcado como `vararg`.
Se você declarar um parâmetro `vararg` em qualquer posição que não seja a última da lista, deve passar valores para os parâmetros seguintes
usando argumentos nomeados.
Se um parâmetro tiver tipo de função, você também pode passar o valor dele colocando uma lambda fora dos parênteses.

Ao chamar uma função `vararg`, você pode passar os argumentos individualmente, como no exemplo de `asList(1, 2, 3)`.
Se você já tem um array e quer passar o conteúdo dele para uma função como parâmetro `vararg` ou como parte dele,
use o [operador spread](arrays.md#pass-variable-number-of-arguments-to-a-function) colocando `*` antes do nome do array:

```kotlin
fun <T> asList(vararg ts: T): List<T> {
    val result = ArrayList<T>()
    for (t in ts)
        result.add(t)
    return result
}

fun main() {
    //sampleStart
    val a = arrayOf(1, 2, 3)

    // The function receives the array [-1, 0, 1, 2, 3, 4]
    list = asList(-1, 0, *a, 4)

    println(list)
    // [-1, 0, 1, 2, 3, 4]
    //sampleEnd
}
```
{kotlin-runnable="true" validate="false" id="varargs-aslist-with-array"}

Se você quiser passar um [array de tipo primitivo](arrays.md#primitive-type-arrays)
como `vararg`, precisa convertê-lo em um array comum (tipado) usando a função [`.toTypedArray()`](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin.collections/to-typed-array.html):

```kotlin
// 'a' is an IntArray, which is a primitive type array
val a = intArrayOf(1, 2, 3)
val list = asList(-1, 0, *a.toTypedArray(), 4)
```

### Notação infix {id="infix-notation"}

Você pode declarar funções que podem ser chamadas sem parênteses nem ponto usando a palavra-chave `infix`.
Isso pode deixar chamadas simples de função mais fáceis de ler no código.

```kotlin
infix fun Int.shl(x: Int): Int { /*...*/ }

// Calls the function using the general notation 
1.shl(2)

// Calls the function using the infix notation
1 shl 2
```

Funções infix precisam atender aos seguintes requisitos:

* Devem ser funções membro de uma classe ou [funções de extensão](extensions.md).
* Devem ter um único parâmetro.
* O parâmetro não pode [aceitar um número variável de argumentos](#variable-number-of-arguments-varargs) (`vararg`) e não pode ter
  [valor padrão](#parameters-with-default-values).

> Chamadas de funções infix têm precedência menor que os operadores aritméticos, as conversões de tipo (casts) e o operador `rangeTo`.
> As expressões a seguir são equivalentes:
> * `1 shl 2 + 3` é equivalente a `1 shl (2 + 3)`
> * `0 until n * 2` é equivalente a `0 until (n * 2)`
> * `xs union ys as Set<*>` é equivalente a `xs union (ys as Set<*>)`
>
> Por outro lado, a precedência de uma chamada de função infix é maior que a dos operadores booleanos `&&` e `||`, das verificações `is`
> e `in`, e de alguns outros operadores. Estas expressões também são equivalentes:
> * `a && b xor c` é equivalente a `a && (b xor c)`
> * `a xor b in c` é equivalente a `(a xor b) in c`
>
{style="note"}

Observe que funções infix sempre exigem que o receiver e o parâmetro sejam especificados.
Ao chamar um método no receiver atual usando a notação infix, use `this` explicitamente.
Isso garante uma análise sem ambiguidades.

```kotlin
class MyStringCollection {
    val items = mutableListOf<String>()

    infix fun add(s: String) {
        println("Adding: $s")
        items += s
    }

    fun build() {
        add("first")      // Correct: ordinary function call
        this add "second" // Correct: infix call with an explicit receiver
        // add "third"    // Compiler error: needs an explicit receiver
    }

    fun printAll() = println("Items = $items")
}

fun main() {
    val myStrings = MyStringCollection()
    // Adds "first" and "second" to the list
    myStrings.build()
      
    myStrings.printAll()
    // Adding: first
    // Adding: second
    // Items = [first, second]
}
```
{kotlin-runnable="true" id="infix-notation-example"}

## Escopo de funções {id="function-scope"}

Você pode declarar funções Kotlin no nível superior de um arquivo, o que significa que não precisa criar uma classe para conter a função.
Funções também podem ser declaradas localmente como _funções membro_ ou _funções de extensão_.

### Funções locais {id="local-functions"}

O Kotlin permite funções locais, que são funções declaradas dentro de outras funções.
Por exemplo, o código a seguir implementa o algoritmo de busca em profundidade (Depth-first search) para um grafo dado.
A função local `dfs()`, dentro da função `dfs()` externa, serve para esconder a implementação e tratar as chamadas recursivas:

```kotlin
class Person(val name: String) {
    val friends = mutableListOf<Person>()
}
class SocialGraph(val people: List<Person>)
//sampleStart
fun dfs(graph: SocialGraph) {
    fun dfs(current: Person, visited: MutableSet<Person>) {
        if (!visited.add(current)) return
        println("Visited ${current.name}")
        for (friend in current.friends)
            dfs(friend, visited)
    }
    dfs(graph.people[0], HashSet())
}
//sampleEnd
fun main() {
    val alice = Person("Alice")
    val bob = Person("Bob")
    val charlie = Person("Charlie")
    alice.friends += bob
    bob.friends += charlie
    charlie.friends += alice
    val network = SocialGraph(listOf(alice, bob, charlie))
    dfs(network)
}
```
{kotlin-runnable="true" id="local-functions-dfs"}

Uma função local pode acessar variáveis locais de funções externas (o closure).
No exemplo acima, o `visited` pode ser uma variável local da função externa:

```kotlin
class Person(val name: String) {
    val friends = mutableListOf<Person>()
}
class SocialGraph(val people: List<Person>)
//sampleStart
fun dfs(graph: SocialGraph) {
    val visited = HashSet<Person>()
    fun dfs(current: Person) {
        if (!visited.add(current)) return
        println("Visited ${current.name}")
        for (friend in current.friends)
            dfs(friend)
    }
    dfs(graph.people[0])
}
//sampleEnd
fun main() {
    val alice = Person("Alice")
    val bob = Person("Bob")
    val charlie = Person("Charlie")
    alice.friends += bob
    bob.friends += charlie
    charlie.friends += alice
    val network = SocialGraph(listOf(alice, bob, charlie))
    dfs(network)
}
```
{kotlin-runnable="true" id="local-functions-dfs-with-local-variable"}

### Funções membro {id="member-functions"}

Uma função membro é uma função definida dentro de uma classe ou objeto:

```kotlin
class Sample {
    fun foo() { print("Foo") }
}
```

Para chamar funções membro, escreva o nome da instância ou do objeto, depois adicione um `.` e escreva o nome da função:

```kotlin
// Creates an instance of the Stream class and calls read()
Stream().read()
```

Para mais informações sobre classes e sobrescrita de membros, veja [Classes](classes.md) e [Herança](classes.md#inheritance).

## Funções genéricas {id="generic-functions"}

Você pode especificar parâmetros genéricos para uma função usando colchetes angulares `<>` antes do nome da função:

```kotlin
fun <T> singletonList(item: T): List<T> { /*...*/ }
```

Para mais informações sobre funções genéricas, veja [Generics](generics.md).

## Funções de recursão de cauda {id="tail-recursive-functions"}

O Kotlin permite um estilo de programação funcional conhecido como [recursão de cauda](https://en.wikipedia.org/wiki/Tail_call).
Para alguns algoritmos que normalmente usariam loops, você pode usar uma função recursiva, sem o risco de estouro de pilha (stack overflow).
Quando uma função é marcada com o modificador `tailrec` e atende às condições formais exigidas, o compilador otimiza a
recursão, deixando em seu lugar uma versão em loop rápida e eficiente:

```kotlin
import kotlin.math.cos
import kotlin.math.abs

// An arbitrary "good enough" precision
val eps = 1E-10

tailrec fun findFixPoint(x: Double = 1.0): Double =
    if (abs(x - cos(x)) < eps) x else findFixPoint(cos(x))
```

Este código calcula o ponto fixo do cosseno (uma constante matemática).
A função chama `cos()` repetidamente, começando em `1.0`, até que o resultado não mude mais,
resultando em `0.7390851332151611` para a precisão `eps` especificada.
O código é equivalente a este estilo mais tradicional:

```kotlin
import kotlin.math.cos
import kotlin.math.abs

// An arbitrary "good enough" precision
val eps = 1E-10

private fun findFixPoint(): Double {
    var x = 1.0
    while (true) {
        val y = cos(x)
        if (abs(x - y) < eps) return x
        x = cos(x)
    }
}
```

Você só pode aplicar o modificador `tailrec` a uma função quando ela chama a si mesma como sua última operação.
Não é possível usar recursão de cauda quando há mais código depois da chamada recursiva,
dentro de [blocos `try`/`catch`/`finally`](exceptions.md#handle-exceptions-using-try-catch-blocks),
ou quando a função é [open](inheritance.md).

**Veja também**:
* [Funções inline](inline-functions.md)
* [Funções de extensão](extensions.md)
* [Funções de ordem superior e lambdas](lambdas.md)

<!-- ia-translate: true -->
