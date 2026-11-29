[//]: # (title: Condições e loops)

O Kotlin oferece ferramentas flexíveis para controlar o fluxo do seu programa. Use `if`, `when` e loops para definir uma lógica
clara e expressiva para as suas condições.

## Expressão if {id="if-expression"}

Para usar `if` no Kotlin, coloque a condição a ser verificada entre parênteses `()` e a ação a ser executada caso o resultado
seja verdadeiro entre chaves `{}`. Você pode usar `else` e `else if` para ramificações e verificações adicionais.

Você também pode escrever `if` como uma expressão, o que permite atribuir o valor retornado diretamente a uma variável.
Nessa forma, um ramo `else` é obrigatório. A expressão `if` tem a mesma função do operador ternário
(`condition ? then : else`) encontrado em outras linguagens.

Por exemplo:

```kotlin
fun main() {
    val heightAlice = 160
    val heightBob = 175

    //sampleStart
    var taller = heightAlice
    if (heightAlice < heightBob) taller = heightBob

    // Uses an else branch
    if (heightAlice > heightBob) {
        taller = heightAlice
    } else {
        taller = heightBob
    }

    // Uses if as an expression
    taller = if (heightAlice > heightBob) heightAlice else heightBob

    // Uses else if as an expression:
    val heightLimit = 150
    val heightOrLimit = if (heightLimit > heightAlice) heightLimit else if (heightAlice > heightBob) heightAlice else heightBob

    println("Taller height is $taller")
    // Taller height is 175
    println("Height or limit is $heightOrLimit")
    // Height or limit is 175
    //sampleEnd
}
```
{kotlin-runnable="true" id="if-else-if-kotlin"}

Cada ramo de uma expressão `if` pode ser um bloco, em que o valor da última expressão se torna o resultado:

```kotlin
fun main() {
    //sampleStart
    val heightAlice = 160
    val heightBob = 175

    val taller = if (heightAlice > heightBob) {
        print("Choose Alice\n")
        heightAlice
    } else {
        print("Choose Bob\n")
        heightBob
    }

    println("Taller height is $taller")
    //sampleEnd
}
```
{kotlin-runnable="true" id="if-else-blocks-kotlin"}

## Expressões e instruções when {id="when-expressions-and-statements"}

`when` é uma expressão condicional que executa código com base em vários valores ou condições possíveis. Ele é
semelhante à instrução `switch` do Java, do C e de outras linguagens. O `when` avalia o argumento dele e compara o resultado
com cada ramo, em ordem, até que a condição de um ramo seja satisfeita. Por exemplo:

```kotlin
fun main() {
    //sampleStart
    val userRole = "Editor"
    when (userRole) {
        "Viewer" -> print("User has read-only access")
        "Editor" -> print("User can edit content")
        else -> print("User role is not recognized")
    }
    // User can edit content
    //sampleEnd
}
```
{kotlin-runnable="true" id="kotlin-conditions-when-statement"}

Você pode usar `when` como **expressão** ou como **instrução**. Como expressão, `when` retorna um valor que você pode usar
mais adiante no código. Como instrução, `when` executa uma ação sem retornar um resultado:

<table>
   <tr>
       <td>Expressão</td>
       <td>Instrução</td>
   </tr>
   <tr>
<td>

```kotlin
// Returns a string assigned to the 
// text variable
val text = when (x) {
    1 -> "x == 1"
    2 -> "x == 2"
    else -> "x is neither 1 nor 2"
}
```

</td>
<td>

```kotlin
// Returns no result but triggers a 
// print statement
when (x) {
    1 -> print("x == 1")
    2 -> print("x == 2")
    else -> print("x is neither 1 nor 2")
}
```

</td>
</tr>
</table>

Em seguida, você pode usar `when` com ou sem um sujeito. O comportamento é o mesmo nos dois casos. Usar um sujeito geralmente
deixa o código mais legível e fácil de manter, porque mostra claramente o que você está verificando.

<table>
   <tr>
       <td>Com sujeito <code>x</code></td>
       <td>Sem sujeito</td>
   </tr>
   <tr>
<td>

```kotlin
when(x) { ... }
```

</td>
<td>

```kotlin
when { ... }
```

</td>
</tr>
</table>

A forma como você usa `when` determina se é preciso cobrir todos os casos possíveis nos seus ramos. Cobrir todos os casos
possíveis é chamado de ser _exaustivo_.

### Instruções {id="statements"}

Se você usar `when` como instrução, não precisa cobrir todos os casos possíveis. Neste exemplo, alguns casos não são cobertos,
então nenhum ramo é acionado. Mesmo assim, nenhum erro ocorre:

```kotlin
fun main() {
    //sampleStart
    val deliveryStatus = "OutForDelivery"
    when (deliveryStatus) {
        // Not all cases are covered
        "Pending" -> print("Your order is being prepared")
        "Shipped" -> print("Your order is on the way")
    }
    //sampleEnd
}
```
{kotlin-runnable="true" id="kotlin-when-statement"}

Assim como no `if`, cada ramo pode ser um bloco, e o valor dele é o valor da última expressão do bloco.

### Expressões {id="expressions"}

Se você usar `when` como expressão, **precisa** cobrir todos os casos possíveis. O valor do primeiro ramo correspondente se
torna o valor da expressão como um todo. Se você não cobrir todos os casos, o compilador gera um erro.

Se a sua expressão `when` tiver um sujeito, você pode usar um ramo `else` para garantir que todos os casos possíveis estejam
cobertos, mas isso não é obrigatório. Por exemplo, se o sujeito for um `Boolean`, uma [`enum` class](enum-classes.md), uma
[`sealed` class](sealed-classes.md) ou a versão nullable de algum deles, você pode cobrir todos os casos sem um ramo `else`:

```kotlin
import kotlin.random.Random
//sampleStart
enum class Bit {
    ZERO, ONE
}

fun getRandomBit(): Bit {
    return if (Random.nextBoolean()) Bit.ONE else Bit.ZERO
}

fun main() {
    val numericValue = when (getRandomBit()) {
        // No else branch is needed because all cases are covered
        Bit.ZERO -> 0
        Bit.ONE -> 1
    }

    println("Random bit as number: $numericValue")
    // Random bit as number: 0
    //sampleEnd
}
```
{kotlin-runnable="true" id="kotlin-when-expression-subject"}

> Para simplificar expressões `when` e reduzir a repetição, experimente a resolução sensível ao contexto (atualmente em prévia).
> Esse recurso permite omitir o nome do tipo ao usar entradas de enum ou membros de sealed class em expressões `when`,
> se o tipo esperado for conhecido.
> 
> Para mais informações, consulte [Prévia da resolução sensível ao contexto](whatsnew22.md#preview-of-context-sensitive-resolution)
> ou a [proposta KEEP](https://github.com/Kotlin/KEEP/blob/improved-resolution-expected-type/proposals/context-sensitive-resolution.md) relacionada.
> 
{style="tip"}

Se a sua expressão `when` **não** tiver um sujeito, você **precisa** ter um ramo `else`, senão o compilador gera um erro.
O ramo `else` é avaliado quando nenhuma das outras condições dos ramos é satisfeita:

```kotlin
fun main() {
    //sampleStart
    val localFileSize = 1200
    val remoteFileSize = 1200

    val message = when {
        localFileSize > remoteFileSize -> "Local file is larger than remote file"
        localFileSize < remoteFileSize -> "Local file is smaller than remote file"
        else -> "Local and remote files are the same size"
    }

    println(message)
    // Local and remote files are the same size
    //sampleEnd
}
```
{kotlin-runnable="true" id="kotlin-when-no-subject"}

### Outras formas de usar when {id="other-ways-to-use-when"}

As expressões e instruções `when` oferecem formas diferentes de simplificar o código, tratar várias condições e fazer
verificações de tipo.

Agrupe várias condições em um único ramo usando vírgulas: 

```kotlin
fun main() {
    val ticketPriority = "High"
    //sampleStart
    when (ticketPriority) {
        "Low", "Medium" -> print("Standard response time")
        else -> print("High-priority handling")
    }
    //sampleEnd
}
```
{kotlin-runnable="true" id="kotlin-when-multiple-cases"}

Use expressões que resultam em `true` ou `false` como condições dos ramos:

```kotlin
fun main() {
    val storedPin = "1234"
    val enteredPin = 1234
  
    //sampleStart
    when (enteredPin) {
        // Expression
        storedPin.toInt() -> print("PIN is correct")
        else -> print("Incorrect PIN")
    }
    //sampleEnd
}
```
{kotlin-runnable="true" id="kotlin-when-branch-expression"}

Verifique se um valor está ou não contido em um [intervalo](ranges.md) ou em uma coleção usando as palavras-chave `in` ou `!in`:

```kotlin
fun main() {
    val x = 7
    val validNumbers = setOf(15, 16, 17)

    //sampleStart
    when (x) {
        in 1..10 -> print("x is in the range")
        in validNumbers -> print("x is valid")
        !in 10..20 -> print("x is outside the range")
        else -> print("none of the above")
    }
    //sampleEnd
}
```
{kotlin-runnable="true" id="kotlin-when-ranges"}

Verifique o tipo de um valor usando as palavras-chave `is` ou `!is`. Graças aos [smart casts](typecasts.md#smart-casts), você
pode acessar diretamente as funções e propriedades membro do tipo:

```kotlin
fun hasPrefix(input: Any): Boolean = when (input) {
    is String -> input.startsWith("ID-")
    else -> false
}

fun main() {
    val testInput = "ID-98345"
    println(hasPrefix(testInput))
    // true
}
```
{kotlin-runnable="true" id="kotlin-when-type-checks"}

Use `when` no lugar de uma cadeia tradicional de `if`-`else if`.
Sem sujeito, as condições dos ramos são simplesmente expressões booleanas. O primeiro ramo com condição `true` é executado:

```kotlin
fun Int.isOdd() = this % 2 != 0
fun Int.isEven() = this % 2 == 0

fun main() {
    //sampleStart
    val x = 5
    val y = 8

    when {
        x.isOdd() -> print("x is odd")
        y.isEven() -> print("y is even")
        else -> print("x+y is odd")
    }
    // x is odd
    //sampleEnd
}
```
{kotlin-runnable="true" id="kotlin-when-replace-if"}

Por fim, capture o sujeito em uma variável usando a seguinte sintaxe:

```kotlin
fun main() {
    val message = when (val input = "yes") {
        "yes" -> "You said yes"
        "no" -> "You said no"
        else -> "Unrecognized input: $input"
    }

    println(message)
    // You said yes
}
```
{kotlin-runnable="true" id="kotlin-when-capture-subject"}

O escopo de uma variável introduzida como sujeito fica restrito ao corpo da expressão ou instrução `when`.

### Condições de guarda {id="guard-conditions-in-when-expressions"}

As condições de guarda permitem incluir mais de uma condição nos ramos de uma expressão ou instrução `when`, tornando o fluxo
de controle complexo mais explícito e conciso. Você pode usar condições de guarda com `when` desde que ele tenha um sujeito.

Coloque uma condição de guarda depois da condição principal, no mesmo ramo, separada por `if`:

```kotlin
sealed interface Animal {
    data class Cat(val mouseHunter: Boolean) : Animal
    data class Dog(val breed: String) : Animal
}

fun feedDog() = println("Feeding a dog")
fun feedCat() = println("Feeding a cat")

//sampleStart
fun feedAnimal(animal: Animal) {
    when (animal) {
        // Branch with only primary condition
        // Calls feedDog() when animal is Dog
        is Animal.Dog -> feedDog()
        // Branch with both primary and guard conditions
        // Calls feedCat() when animal is Cat and not mouseHunter
        is Animal.Cat if !animal.mouseHunter -> feedCat()
        // Prints "Unknown animal" if none of the above conditions match
        else -> println("Unknown animal")
    }
}

fun main() {
    val animals = listOf(
        Animal.Dog("Beagle"),
        Animal.Cat(mouseHunter = false),
        Animal.Cat(mouseHunter = true)
    )

    animals.forEach { feedAnimal(it) }
    // Feeding a dog
    // Feeding a cat
    // Unknown animal
}
//sampleEnd
```
{kotlin-runnable="true" kotlin-min-compiler-version="2.2" id="kotlin-when-guard-conditions"}

Você não pode usar condições de guarda quando há várias condições separadas por vírgula. Por exemplo:

```kotlin
0, 1 -> print("x == 0 or x == 1")
```

Em uma mesma expressão ou instrução `when`, você pode combinar ramos com e sem condições de guarda.
O código de um ramo com condição de guarda só é executado se a condição principal e a condição de guarda resultarem em `true`.
Se a condição principal não corresponder, a condição de guarda não é avaliada.

Como as instruções `when` não precisam cobrir todos os casos, usar condições de guarda nelas sem um ramo `else`
significa que, se nenhuma condição corresponder, nenhum código é executado.

Diferentemente das instruções, as expressões `when` precisam cobrir todos os casos. Se você usar condições de guarda em
expressões `when` sem um ramo `else`, o compilador exige que você trate todos os casos possíveis para evitar erros em tempo de execução.

Combine várias condições de guarda em um único ramo usando os operadores booleanos `&&` (E) ou `||` (OU).
Use parênteses em volta das expressões booleanas para [evitar confusão](coding-conventions.md#guard-conditions-in-when-expression):

```kotlin
when (animal) {
    is Animal.Cat if (!animal.mouseHunter && animal.hungry) -> feedCat()
}
```

As condições de guarda também aceitam `else if`:

```kotlin
when (animal) {
    // Checks if `animal` is `Dog`
    is Animal.Dog -> feedDog()
    // Guard condition that checks if `animal` is `Cat` and not `mouseHunter`
    is Animal.Cat if !animal.mouseHunter -> feedCat()
    // Calls giveLettuce() if none of the above conditions match and animal.eatsPlants is true
    else if animal.eatsPlants -> giveLettuce()
    // Prints "Unknown animal" if none of the above conditions match
    else -> println("Unknown animal")
}
```

### Geração de bytecode na JVM {id="bytecode-generation-on-the-jvm"}

Ao compilar código Kotlin para a JVM 21 ou posterior, o compilador gera uma instrução
[`invokedynamic`](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/invoke/package-summary.html)
para expressões `when` elegíveis. Isso produz um bytecode menor, semelhante ao bytecode gerado por instruções `switch` do Java.

O compilador usa `invokedynamic` com o método [`SwitchBootstraps.typeSwitch()`](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/runtime/SwitchBootstraps.html)
quando todas as condições a seguir são atendidas:

* Todas as condições, exceto `else`, são verificações com `is` ou `null`.
* A expressão `when` não contém [condições de guarda (`if`)](#guard-conditions-in-when-expressions).
* As condições não incluem tipos que não podem ser verificados diretamente, como coleções mutáveis do Kotlin
  (`MutableList`) ou tipos de função (`kotlin.Function1`, `kotlin.Function2`, e assim por diante).
* A expressão `when` tem pelo menos duas condições além de `else`.
* Todos os ramos verificam o mesmo sujeito da expressão `when`.

Por exemplo:

```kotlin
open class Shape

class Circle : Shape()
class Rectangle : Shape()
class Triangle : Shape()

fun countCorners(shape: Shape) = when (shape) {
    is Circle -> 0
    is Rectangle -> 4
    is Triangle -> 3
    else -> -1
}
```

Aqui, a expressão `when (shape)` é compilada para um único type switch via `invokedynamic`, em vez de várias verificações
`instanceof` no bytecode.

## Loops for {id="for-loops"}

Use o loop `for` para iterar sobre uma [coleção](collections-overview.md), um [array](arrays.md) ou um [intervalo](ranges.md):

```kotlin
for (item in collection) print(item)
```

O corpo de um loop `for` pode ser um bloco entre chaves `{}`.

```kotlin
fun main() {
    val shoppingList = listOf("Milk", "Bananas", "Bread")
    //sampleStart
    println("Things to buy:")
    for (item in shoppingList) {
        println("- $item")
    }
    // Things to buy:
    // - Milk
    // - Bananas
    // - Bread
    //sampleEnd
}
```
{kotlin-runnable="true" id="kotlin-for-loop"}

### Intervalos {id="ranges"}

Para iterar sobre um intervalo de números, use uma [expressão de intervalo](ranges.md) com os operadores `..` e `..<`:

```kotlin
fun main() {
//sampleStart
    println("Range with an inclusive upper bound:")
    for (i in 1..6) {
        print(i)
    }
    // Range with an inclusive upper bound:
    // 123456
  
    println("\nRange with an exclusive upper bound:")
    for (i in 1..<6) {
        print(i)
    }
    // Range with an exclusive upper bound:
    // 12345
  
    println("\nReverse order in steps of 2:")
    for (i in 6 downTo 0 step 2) {
        print(i)
    }
    // Reverse order in steps of 2:
    // 6420
//sampleEnd
}
```
{kotlin-runnable="true" id="kotlin-for-loop-range"}

### Arrays

Se você quiser iterar sobre um array ou uma lista com índice, pode usar a propriedade `indices`:

```kotlin
fun main() {
    val routineSteps = arrayOf("Wake up", "Brush teeth", "Make coffee")
    //sampleStart
    for (i in routineSteps.indices) {
        println(routineSteps[i])
    }
    // Wake up
    // Brush teeth
    // Make coffee
    //sampleEnd
}
```
{kotlin-runnable="true" id="kotlin-for-loop-array"}

Como alternativa, você pode usar a função [`.withIndex()`](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin.collections/with-index.html) da biblioteca padrão:

```kotlin
fun main() {
    val routineSteps = arrayOf("Wake up", "Brush teeth", "Make coffee")
    //sampleStart
    for ((index, value) in routineSteps.withIndex()) {
        println("The step at $index is \"$value\"")
    }
    // The step at 0 is "Wake up"
    // The step at 1 is "Brush teeth"
    // The step at 2 is "Make coffee"
    //sampleEnd
}
```
{kotlin-runnable="true" id="kotlin-for-loop-array-index"}

### Iteradores {id="iterators"}

O loop `for` itera sobre qualquer coisa que forneça um [iterador](iterators.md). As coleções fornecem iteradores por padrão,
enquanto intervalos e arrays são compilados em loops baseados em índice.

Você pode criar os seus próprios iteradores fornecendo uma função membro ou de extensão chamada `iterator()` que retorna um
`Iterator<>`. A função `iterator()` precisa ter uma função `next()` e uma função `hasNext()` que retorna um `Boolean`.

A forma mais fácil de criar um iterador próprio para uma classe é herdar da interface [`Iterable<T>`](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin.collections/-iterable/)
e sobrescrever as funções `iterator()`, `next()` e `hasNext()` que já estão lá. Por exemplo:

```kotlin
class Booklet(val totalPages: Int) : Iterable<Int> {
    override fun iterator(): Iterator<Int> {
        return object : Iterator<Int> {
            var current = 1
            override fun hasNext() = current <= totalPages
            override fun next() = current++
        }
    }
}

fun main() {
    val booklet = Booklet(3)
    for (page in booklet) {
        println("Reading page $page")
    }
    // Reading page 1
    // Reading page 2
    // Reading page 3
}
```
{kotlin-runnable="true" id="kotlin-for-loop-inherit-iterator"}

> Saiba mais sobre [interfaces](interfaces.md) e [herança](inheritance.md).
> 
{style="tip"}

Como alternativa, você pode criar as funções do zero. Nesse caso, adicione a palavra-chave `operator` às funções:

```kotlin
//sampleStart
class Booklet(val totalPages: Int) {
    operator fun iterator(): Iterator<Int> {
        return object {
            var current = 1

            operator fun hasNext() = current <= totalPages
            operator fun next() = current++
        }.let {
            object : Iterator<Int> {
                override fun hasNext() = it.hasNext()
                override fun next() = it.next()
            }
        }
    }
}
//sampleEnd

fun main() {
    val booklet = Booklet(3)
    for (page in booklet) {
        println("Reading page $page")
    }
    // Reading page 1
    // Reading page 2
    // Reading page 3
}
```
{kotlin-runnable="true" id="kotlin-for-loop-iterator-from-scratch"}

## Loops while {id="while-loops"}

Os loops `while` e `do-while` executam o código do corpo continuamente enquanto a condição for satisfeita.
A diferença entre eles está no momento em que a condição é verificada:

* `while` verifica a condição e, se ela for satisfeita, executa o código do corpo e depois volta a verificar a condição.
* `do-while` executa o código do corpo e depois verifica a condição. Se ela for satisfeita, o loop se repete. Assim, o corpo
do `do-while` é executado pelo menos uma vez, independentemente da condição.

Em um loop `while`, coloque a condição a ser verificada entre parênteses `()` e o corpo entre chaves `{}`:

```kotlin
fun main() {
    var carsInGarage = 0
    val maxCapacity = 3
//sampleStart
    while (carsInGarage < maxCapacity) {
        println("Car entered. Cars now in garage: ${++carsInGarage}")
    }
    // Car entered. Cars now in garage: 1
    // Car entered. Cars now in garage: 2
    // Car entered. Cars now in garage: 3

    println("Garage is full!")
    // Garage is full!
//sampleEnd
}
```
{kotlin-runnable="true" id="kotlin-while-loop"}

Em um loop `do-while`, coloque primeiro o corpo entre chaves `{}` e depois a condição a ser verificada entre parênteses `()`:

```kotlin
import kotlin.random.Random

fun main() {
    var roll: Int
//sampleStart
    do {
        roll = Random.nextInt(1, 7)
        println("Rolled a $roll")
    } while (roll != 6)
    // Rolled a 2
    // Rolled a 6
    
    println("Got a 6! Game over.")
    // Got a 6! Game over.
//sampleEnd
}
```
{kotlin-runnable="true" id="kotlin-do-while-loop"}

## Break e continue em loops {id="break-and-continue-in-loops"}

O Kotlin tem os operadores tradicionais `break` e `continue` para loops. Veja [Retornos e saltos](returns.md).

<!-- ia-translate: true -->
