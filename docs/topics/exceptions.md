[//]: # (title: Tratamento de exceções e erros)

<web-summary>Saiba como o Kotlin usa exceções para tratar erros em tempo de execução.</web-summary>

As exceções ajudam o seu código a rodar de forma mais previsível, mesmo quando ocorrem erros em tempo de execução que
poderiam interromper a execução do programa.
Por padrão, o Kotlin trata todas as exceções como _unchecked_.
Exceções unchecked simplificam o processo de tratamento de exceções: você pode capturá-las, mas não precisa tratá-las
explicitamente nem [declará-las](java-to-kotlin-interop.md#checked-exceptions).

> Saiba mais sobre como o Kotlin trata exceções ao interagir com Java, Swift e Objective-C na seção
> [Interoperabilidade de exceções com Java, Swift e Objective-C](#exception-interoperability-with-java-swift-and-objective-c).
> 
{style="tip"}

Trabalhar com exceções consiste em duas ações principais:

* **Lançar exceções:** indicar quando um problema ocorre.
* **Capturar exceções:** tratar a exceção inesperada manualmente, resolvendo o problema ou notificando o desenvolvedor ou o
usuário da aplicação.

As exceções são representadas por subclasses da classe [`Exception`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-exception/),
que é uma subclasse da classe [`Throwable`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-throwable/). Para mais informações sobre a
hierarquia, consulte a seção [Hierarquia de exceções](#exception-hierarchy). Como `Exception` é uma [`open
class`](inheritance.md), você pode criar [exceções personalizadas](#create-custom-exceptions) para atender às necessidades
específicas da sua aplicação.

## Lançar exceções {id="throw-exceptions"}

Você pode lançar exceções manualmente com a palavra-chave `throw`.
Lançar uma exceção indica que um erro inesperado de tempo de execução ocorreu no código.
As exceções são [objetos](classes.md#creating-instances), e lançar uma cria uma instância de uma classe de exceção.

Você pode lançar uma exceção sem nenhum parâmetro:

```kotlin
throw IllegalArgumentException()
```

Para entender melhor a origem do problema, inclua informações adicionais, como uma mensagem personalizada e a causa original:

```kotlin
val cause = IllegalStateException("Original cause: illegal state")

// Throws an IllegalArgumentException if userInput is negative 
// Additionally, it shows the original cause, represented by the cause IllegalStateException
if (userInput < 0) {
    throw IllegalArgumentException("Input must be non-negative", cause)
}
```

Neste exemplo, uma `IllegalArgumentException` é lançada quando o usuário informa um valor negativo.
Você pode criar mensagens de erro personalizadas e manter a causa original (`cause`) da exceção,
que será incluída no [stack trace](#stack-trace).

### Lançar exceções com funções de pré-condição {id="throw-exceptions-with-precondition-functions"}

O Kotlin oferece outras formas de lançar exceções automaticamente usando funções de pré-condição.
As funções de pré-condição incluem:

| Função de pré-condição           | Caso de uso                                 | Exceção lançada                                                                                                  |
|----------------------------------|------------------------------------------|------------------------------------------------------------------------------------------------------------------|
| [`require()`](#require-function) | Verifica a validade da entrada do usuário | [`IllegalArgumentException`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-illegal-argument-exception/)   |
| [`check()`](#check-function)     | Verifica a validade do estado de um objeto ou variável | [`IllegalStateException`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-illegal-state-exception/)         |
| [`error()`](#error-function)     | Indica um estado ou condição ilegal  | [`IllegalStateException`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-illegal-state-exception/)         |

Essas funções são adequadas para situações em que o fluxo do programa não pode continuar se determinadas condições não forem atendidas.
Isso simplifica o código e torna o tratamento dessas verificações eficiente.

#### Função require() {id="require-function"}

Use a função [`require()`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/require.html) para validar argumentos de entrada quando eles são
essenciais para o funcionamento da função, e ela não pode prosseguir se esses argumentos forem inválidos.

Se a condição em `require()` não for atendida, ela lança uma [`IllegalArgumentException`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-illegal-argument-exception/):

```kotlin
fun getIndices(count: Int): List<Int> {
    require(count >= 0) { "Count must be non-negative. You set count to $count." }
    return List(count) { it + 1 }
}

fun main() {
    // This fails with an IllegalArgumentException
    println(getIndices(-1))
    
    // Uncomment the line below to see a working example
    // println(getIndices(3))
    // [1, 2, 3]
}
```
{kotlin-runnable="true"}

> A função `require()` permite que o compilador faça um [smart casting](typecasts.md#smart-casts).
> Após uma verificação bem-sucedida, a variável é convertida automaticamente para um tipo não nullable.
> Essas funções são frequentemente usadas para verificações de nullability, garantindo que a variável não seja null antes de prosseguir. Por exemplo:
>
> ```kotlin
> fun printNonNullString(str: String?) {
>     // Nullability check
>     require(str != null) 
>     // After this successful check, 'str' is guaranteed to be 
>     // non-null and is automatically smart cast to non-nullable String
>     println(str.length)
> }
> ```
>
{style="note"}

#### Função check() {id="check-function"}

Use a função [`check()`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/check.html) para validar o estado de um objeto ou variável.
Se a verificação falhar, isso indica um erro de lógica que precisa ser corrigido.

Se a condição especificada em `check()` for `false`, ela lança uma [`IllegalStateException`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-illegal-state-exception/):

```kotlin
fun main() {
    var someState: String? = null

    fun getStateValue(): String {

        val state = checkNotNull(someState) { "State must be set beforehand!" }
        check(state.isNotEmpty()) { "State must be non-empty!" }
        return state
    }
    // If you uncomment the line below then the program fails with IllegalStateException
    // getStateValue()

    someState = ""

    // If you uncomment the line below then the program fails with IllegalStateException
    // getStateValue() 
    someState = "non-empty-state"

    // This prints "non-empty-state"
    println(getStateValue())
}
```
{kotlin-runnable="true"}

> A função `check()` permite que o compilador faça um [smart casting](typecasts.md#smart-casts).
> Após uma verificação bem-sucedida, a variável é convertida automaticamente para um tipo não nullable.
> Essas funções são frequentemente usadas para verificações de nullability, garantindo que a variável não seja null antes de prosseguir. Por exemplo:
>
> ```kotlin
> fun printNonNullString(str: String?) {
>     // Nullability check
>     check(str != null) 
>     // After this successful check, 'str' is guaranteed to be 
>     // non-null and is automatically smart cast to non-nullable String
>     println(str.length)
> }
> ```
>
{style="note"}

#### Função error() {id="error-function"}

A função [`error()`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/error.html) é usada para sinalizar um estado ilegal ou uma condição no código
que, logicamente, não deveria ocorrer.
Ela é indicada para cenários em que você quer lançar uma exceção de propósito no código, como quando o código encontra
um estado inesperado.
Essa função é especialmente útil em expressões `when`, oferecendo uma forma clara de tratar casos que, logicamente, não deveriam acontecer.

No exemplo a seguir, a função `error()` é usada para tratar um papel de usuário não definido.
Se o papel não for um dos predefinidos, uma [`IllegalStateException`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-illegal-state-exception/) é lançada:

```kotlin
class User(val name: String, val role: String)

fun processUserRole(user: User) {
    when (user.role) {
        "admin" -> println("${user.name} is an admin.")
        "editor" -> println("${user.name} is an editor.")
        "viewer" -> println("${user.name} is a viewer.")
        else -> error("Undefined role: ${user.role}")
    }
}

fun main() {
    // This works as expected
    val user1 = User("Alice", "admin")
    processUserRole(user1)
    // Alice is an admin.

    // This throws an IllegalStateException
    val user2 = User("Bob", "guest")
    processUserRole(user2)
}
```
{kotlin-runnable="true"}

## Tratar exceções com blocos try-catch {id="handle-exceptions-using-try-catch-blocks"}

Quando uma exceção é lançada, ela interrompe a execução normal do programa.
Você pode tratar exceções de forma elegante com as palavras-chave `try` e `catch` para manter o programa estável.
O bloco `try` contém o código que pode lançar uma exceção, enquanto o bloco `catch` captura e trata a exceção, caso ela ocorra.
A exceção é capturada pelo primeiro bloco `catch` que corresponder ao tipo específico dela ou a uma [superclasse](inheritance.md) dela.

Veja como você pode usar as palavras-chave `try` e `catch` juntas:

```kotlin
try {
    // Code that may throw an exception
} catch (e: SomeException) {
    // Code for handling the exception
}
```

É comum usar `try-catch` como expressão, para que ele retorne um valor tanto do bloco `try` quanto do bloco `catch`:

```kotlin
fun main() {
    val num: Int = try {

        // If count() completes successfully, its return value is assigned to num
        count()
        
    } catch (e: ArithmeticException) {
        
        // If count() throws an exception, the catch block returns -1, 
        // which is assigned to num
        -1
    }
    println("Result: $num")
}

// Simulates a function that might throw ArithmeticException
fun count(): Int {
    
    // Change this value to return a different value to num
    val a = 0
    
    return 10 / a
}
```
{kotlin-runnable="true"}

Você pode tratar uma exceção sem usar a instância da exceção.
Por exemplo, você pode fornecer um valor de fallback ou uma mensagem de erro genérica no bloco `catch`.

Use um sublinhado (`_`) no lugar do nome do parâmetro da exceção para indicar que a instância da exceção é ignorada de propósito:

```kotlin
import java.io.File
import java.io.IOException

//sampleStart
fun main() {
    val userSettings = try {
        File("user-settings.json").readText()
    
    // Catches IOException without using the exception instance
    } catch (_: IOException) {
        // Uses a fallback value if loading the file fails
        "{}"
    }

    println(userSettings)
}
//sampleEnd
```
{kotlin-runnable="true"}

Você pode usar vários handlers `catch` para o mesmo bloco `try`.
Você pode adicionar quantos blocos `catch` forem necessários para tratar exceções diferentes de forma distinta.
Quando há vários blocos `catch`, é importante ordená-los da exceção mais específica para a menos específica, seguindo
uma ordem de cima para baixo no código.
Essa ordem acompanha o fluxo de execução do programa.

Considere este exemplo com [exceções personalizadas](#create-custom-exceptions):

```kotlin
open class WithdrawalException(message: String) : Exception(message)
class InsufficientFundsException(message: String) : WithdrawalException(message)

fun processWithdrawal(amount: Double, availableFunds: Double) {
    if (amount > availableFunds) {
        throw InsufficientFundsException("Insufficient funds for the withdrawal.")
    }
    if (amount < 1 || amount % 1 != 0.0) {
        throw WithdrawalException("Invalid withdrawal amount.")
    }
    println("Withdrawal processed")
}

fun main() {
    val availableFunds = 500.0

    // Change this value to test different scenarios
    val withdrawalAmount = 500.5

    try {
        processWithdrawal(withdrawalAmount.toDouble(), availableFunds)

    // The order of catch blocks is important!
    } catch (e: InsufficientFundsException) {
        println("Caught an InsufficientFundsException: ${e.message}")
    } catch (e: WithdrawalException) {
        println("Caught a WithdrawalException: ${e.message}")
    }
}
```
{kotlin-runnable="true"}

Um bloco catch genérico que trata `WithdrawalException` captura todas as exceções do tipo dele, incluindo as específicas,
como `InsufficientFundsException`, a menos que elas já tenham sido capturadas antes por um bloco catch mais específico.

### O bloco finally {id="the-finally-block"}

O bloco `finally` contém código que é sempre executado, independentemente de o bloco `try` ser concluído com sucesso ou
de lançar uma exceção.
Com o bloco `finally`, você pode limpar o código depois da execução dos blocos `try` e `catch`.
Isso é especialmente importante ao trabalhar com recursos como arquivos ou conexões de rede, pois o `finally` garante que eles
sejam fechados ou liberados corretamente.

Veja como você normalmente usaria os blocos `try-catch-finally` juntos:

```kotlin
try {
    // Code that may throw an exception
}
catch (e: YourException) {
    // Exception handler
}
finally {
    // Code that is always executed
}
```

O valor retornado de uma expressão `try` é determinado pela última expressão executada, seja no bloco `try`, seja no `catch`.
Se nenhuma exceção ocorrer, o resultado vem do bloco `try`; se uma exceção for tratada, ele vem do bloco `catch`.
O bloco `finally` é sempre executado, mas não altera o resultado do bloco `try-catch`.

Vamos ver um exemplo para demonstrar:

```kotlin
fun divideOrNull(a: Int): Int {
    
    // The try block is always executed
    // An exception here (division by zero) causes an immediate jump to the catch block
    try {
        val b = 44 / a
        println("try block: Executing division: $b")
        return b
    }
    
    // The catch block is executed due to the ArithmeticException (division by zero if a ==0)
    catch (e: ArithmeticException) {
        println("catch block: Encountered ArithmeticException $e")
        return -1
    }
    finally {
        println("finally block: The finally block is always executed")
    }
}

fun main() {
    
    // Change this value to get a different result. An ArithmeticException will return: -1
    divideOrNull(0)
}
```
{kotlin-runnable="true"}

> No Kotlin, a forma idiomática de gerenciar recursos que implementam a interface [`AutoClosable`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-auto-closeable/),
> como streams de arquivo, por exemplo `FileInputStream` ou `FileOutputStream`, é usar a função [`.use()`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/use.html).
> Essa função fecha o recurso automaticamente quando o bloco de código termina, independentemente de ocorrer uma exceção,
> eliminando a necessidade de um bloco `finally`.
> Por isso, o Kotlin não exige uma sintaxe especial como o [try-with-resources do Java](https://docs.oracle.com/javase/tutorial/essential/exceptions/tryResourceClose.html) para gerenciamento de recursos.
> 
> ```kotlin
> FileWriter("test.txt").use { writer ->
>     writer.write("some text")
>     // After this block, the .use function automatically calls writer.close(), similar to a finally block
> }
> ```
> 
{style="note"}

Se o seu código precisa de limpeza de recursos sem tratar exceções, você também pode usar `try` com o bloco `finally` e sem blocos `catch`:

```kotlin
class MockResource { 
    fun use() { 
        println("Resource being used") 
        // Simulate a resource being used 
        // This throws an ArithmeticException if division by zero occurs
        val result = 100 / 0
        
        // This line is not executed if an exception is thrown
        println("Result: $result") 
    }
    
    fun close() { 
        println("Resource closed") 
    }
}

fun main() { 
    val resource = MockResource()
//sampleStart 
    try {
        
        // Attempts to use the resource 
        resource.use()
        
    } finally {
        
        // Ensures that the resource is always closed, even if an exception occurs 
        resource.close()
    }

    // This line is not printed if an exception is thrown
    println("End of the program")
//sampleEnd
}
```
{kotlin-runnable="true"}

Como você pode ver, o bloco `finally` garante que o recurso seja fechado, independentemente de ocorrer uma exceção.

No Kotlin, você tem a flexibilidade de usar apenas um bloco `catch`, apenas um bloco `finally` ou os dois, conforme a sua
necessidade. Mas um bloco `try` sempre deve ser acompanhado de pelo menos um bloco `catch` ou um bloco `finally`.

## Criar exceções personalizadas {id="create-custom-exceptions"}

No Kotlin, você pode definir exceções personalizadas criando classes que estendem a classe `Exception` integrada.
Isso permite criar tipos de erro mais específicos, adaptados às necessidades da sua aplicação.

Para criar uma, você pode definir uma classe que estenda `Exception`:

```kotlin
class MyException: Exception("My message")
```

Neste exemplo, há uma mensagem de erro padrão, "My message", mas você pode deixá-la em branco, se quiser.

> As exceções no Kotlin são objetos com estado, que carregam informações específicas do contexto da criação delas, conhecidas como [stack trace](#stack-trace).
> Evite criar exceções usando [declarações de objeto](object-declarations.md#object-declarations-overview).
> Em vez disso, crie uma nova instância da exceção sempre que precisar dela.
> Assim, você garante que o estado da exceção reflita com precisão o contexto específico.
>
{style="tip"}

Exceções personalizadas também podem ser subclasses de qualquer subclasse de exceção já existente, como a subclasse `ArithmeticException`:

```kotlin
class NumberTooLargeException: ArithmeticException("My message")
```

> Se você quiser criar subclasses de exceções personalizadas, precisa declarar a classe pai como `open`,
> porque [classes são final por padrão](inheritance.md) e não podem ser estendidas de outra forma.
> 
> Por exemplo:
>
> ```kotlin
> // Declares a custom exception as an open class, making it subclassable
> open class MyCustomException(message: String): Exception(message)
>
> // Creates a subclass of the custom exception
> class SpecificCustomException: MyCustomException("Specific error message")
> ```
>
{style="note"}

Exceções personalizadas se comportam exatamente como as exceções integradas. Você pode lançá-las usando a palavra-chave `throw`
e tratá-las com blocos `try-catch-finally`. Vamos ver um exemplo para demonstrar:

```kotlin
class NegativeNumberException: Exception("Parameter is less than zero.")
class NonNegativeNumberException: Exception("Parameter is a non-negative number.")

fun myFunction(number: Int) {
    if (number < 0) throw NegativeNumberException()
    else if (number >= 0) throw NonNegativeNumberException()
}

fun main() {
    
    // Change the value in this function to a get a different exception
    myFunction(1)
}
```
{kotlin-runnable="true"}

Em aplicações com cenários de erro variados,
criar uma hierarquia de exceções pode deixar o código mais claro e específico.
Você pode fazer isso usando uma [classe abstrata](classes.md#abstract-classes) ou uma
[sealed class](sealed-classes.md#constructors) como base para os recursos comuns das exceções e criando subclasses específicas
para os tipos de exceção detalhados.
Além disso, exceções personalizadas com parâmetros que têm valores padrão oferecem flexibilidade, permitindo a inicialização com
mensagens variadas, o que possibilita um tratamento de erros mais granular.

Vamos ver um exemplo usando a sealed class `AccountException` como base para uma hierarquia de exceções,
e a classe `APIKeyExpiredException`, uma subclasse, que mostra o uso de parâmetros com valores padrão para um detalhamento
melhor da exceção:

```kotlin
//sampleStart
// Creates a sealed class as the base for an exception hierarchy for account-related errors
sealed class AccountException(message: String, cause: Throwable? = null):
Exception(message, cause)

// Creates a subclass of AccountException
class InvalidAccountCredentialsException : AccountException("Invalid account credentials detected")

// Creates a subclass of AccountException, which allows the addition of custom messages and causes
class APIKeyExpiredException(message: String = "API key expired", cause: Throwable? = null)	: AccountException(message, cause)

// Change values of placeholder functions to get different results
fun areCredentialsValid(): Boolean = true
fun isAPIKeyExpired(): Boolean = true
//sampleEnd

// Validates account credentials and API key
fun validateAccount() {
    if (!areCredentialsValid()) throw InvalidAccountCredentialsException()
    if (isAPIKeyExpired()) {
        // Example of throwing APIKeyExpiredException with a specific cause
        val cause = RuntimeException("API key validation failed due to network error")
        throw APIKeyExpiredException(cause = cause)
    }
}

fun main() {
    try {
        validateAccount()
        println("Operation successful: Account credentials and API key are valid.")
    } catch (e: AccountException) {
        println("Error: ${e.message}")
        e.cause?.let { println("Caused by: ${it.message}") }
    }
}
```
{kotlin-runnable="true"}

## O tipo Nothing {id="the-nothing-type"}

No Kotlin, toda expressão tem um tipo.
O tipo da expressão `throw IllegalArgumentException()` é [`Nothing`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-nothing.html), um tipo integrado que é
subtipo de todos os outros tipos, também conhecido como [bottom type](https://en.wikipedia.org/wiki/Bottom_type).
Isso significa que `Nothing` pode ser usado como tipo de retorno ou tipo genérico onde qualquer outro tipo é esperado, sem causar erros de tipo.

`Nothing` é um tipo especial no Kotlin, usado para representar funções ou expressões que nunca são concluídas com sucesso,
seja porque sempre lançam uma exceção, seja porque entram em um caminho de execução infinito, como um loop infinito.
Você pode usar `Nothing` para marcar funções que ainda não foram implementadas ou que foram feitas para sempre lançar uma exceção,
deixando clara a sua intenção tanto para o compilador quanto para quem lê o código.
Se o compilador inferir um tipo `Nothing` na assinatura de uma função, ele emitirá um aviso.
Declarar explicitamente `Nothing` como tipo de retorno pode eliminar esse aviso.

Este código Kotlin demonstra o uso do tipo `Nothing`, em que o compilador marca o código após a chamada da função
como inalcançável:

```kotlin
class Person(val name: String?)

fun fail(message: String): Nothing {
    throw IllegalArgumentException(message)
    // This function will never return successfully.
    // It will always throw an exception.
}

fun main() {
    // Creates an instance of Person with 'name' as null
    val person = Person(name = null)
    
    val s: String = person.name ?: fail("Name required")

    // 's' is guaranteed to be initialized at this point
    println(s)
}
```
{kotlin-runnable="true"}

A função [`TODO()`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-t-o-d-o.html) do Kotlin, que também usa o tipo `Nothing`, serve como um marcador para destacar
trechos do código que precisam ser implementados no futuro:

```kotlin
fun notImplementedFunction(): Int {
    TODO("This function is not yet implemented")
}

fun main() {
    val result = notImplementedFunction()
    // This throws a NotImplementedError
    println(result)
}
```
{kotlin-runnable="true"}

Como você pode ver, a função `TODO()` sempre lança uma exceção [`NotImplementedError`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-not-implemented-error/).

## Classes de exceção {id="exception-classes"}

Vamos explorar alguns tipos comuns de exceção encontrados no Kotlin, todos subclasses da classe [`RuntimeException`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-runtime-exception/):

* [`ArithmeticException`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-arithmetic-exception/): esta exceção ocorre quando uma operação aritmética não pode ser realizada, como uma divisão por zero.

    ```kotlin
    val example = 2 / 0 // throws ArithmeticException
    ```

* [`IndexOutOfBoundsException`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-index-out-of-bounds-exception/): esta exceção é lançada para indicar que um índice, como o de um array ou de uma string, está fora do intervalo.

    ```kotlin
    val myList = mutableListOf(1, 2, 3)
    myList.removeAt(3)  // throws IndexOutOfBoundsException
    ```

    > Para evitar essa exceção, use uma alternativa mais segura, como a função [`getOrNull()`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/get-or-null.html):
    > 
    > ```kotlin
    > val myList = listOf(1, 2, 3)
    > // Returns null, instead of IndexOutOfBoundsException
    > val element = myList.getOrNull(3)
    > println("Element at index 3: $element")
    > ```
    > 
    {style="note"}

* [`NoSuchElementException`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-no-such-element-exception/): esta exceção é lançada quando se acessa um elemento que não existe em
uma coleção específica. Ela ocorre ao usar métodos que esperam um elemento específico,
como [`first()`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/first.html) ou [`last()`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/last.html).

    ```kotlin
    val emptyList = listOf<Int>()
    val firstElement = emptyList.first()  // throws NoSuchElementException
    ```

    > Para evitar essa exceção, use uma alternativa mais segura, como a função [`firstOrNull()`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/first-or-null.html):
    >
    > ```kotlin
    > val emptyList = listOf<Int>()
    > // Returns null, instead of NoSuchElementException
    > val firstElement = emptyList.firstOrNull()
    > println("First element in empty list: $firstElement")
    > ```
    >
    {style="note"}

* [`NumberFormatException`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-number-format-exception/): esta exceção ocorre ao tentar converter uma string para um tipo numérico,
mas a string não tem um formato adequado.

    ```kotlin
    val string = "This is not a number"
    val number = string.toInt() // throws NumberFormatException
    ```
    
    > Para evitar essa exceção, use uma alternativa mais segura, como a função [`toIntOrNull()`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.text/to-int-or-null.html):
    >
    > ```kotlin
    > val nonNumericString = "not a number"
    > // Returns null, instead of NumberFormatException
    > val number = nonNumericString.toIntOrNull()
    > println("Converted number: $number")
    > ```
    >
    {style="note"}

* [`NullPointerException`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-null-pointer-exception/): esta exceção é lançada quando a aplicação tenta usar uma referência de objeto que tem o valor `null`.
Mesmo que os recursos de null safety do Kotlin reduzam bastante o risco de NullPointerExceptions,
elas ainda podem ocorrer, seja pelo uso deliberado do operador `!!`, seja ao interagir com Java, que não tem
a null safety do Kotlin.

    ```kotlin
    val text: String? = null
    println(text!!.length)  // throws a NullPointerException
    ```

Embora todas as exceções sejam unchecked no Kotlin, e você não precise capturá-las explicitamente, ainda tem a flexibilidade de capturá-las, se quiser.

### Hierarquia de exceções {id="exception-hierarchy"}

A raiz da hierarquia de exceções do Kotlin é a classe [`Throwable`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-throwable/).
Ela tem duas subclasses diretas, [`Error`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-error/) e [`Exception`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-exception/):

* A subclasse `Error` representa problemas fundamentais graves dos quais uma aplicação pode não conseguir se recuperar sozinha.
São problemas que você geralmente não tentaria tratar, como [`OutOfMemoryError`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-out-of-memory-error/) ou `StackOverflowError`.

* A subclasse `Exception` é usada para condições que você pode querer tratar. Subtipos do
tipo `Exception`, como [`RuntimeException`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-runtime-exception/) e `IOException` (Input/Output Exception),
lidam com eventos excepcionais nas aplicações.

![Hierarquia de exceções: a classe Throwable](throwable.svg){width=700}

`RuntimeException` geralmente é causada por verificações insuficientes no código do programa e pode ser evitada programaticamente.
O Kotlin ajuda a prevenir `RuntimeExceptions` comuns, como `NullPointerException`, e fornece avisos em tempo de compilação para possíveis erros
de tempo de execução, como a divisão por zero. A imagem a seguir mostra uma hierarquia de subtipos derivados de `RuntimeException`:

![Hierarquia de RuntimeExceptions](runtime-exception.svg){width=700}

## Stack trace

O _stack trace_ é um relatório gerado pelo ambiente de execução, usado para depuração.
Ele mostra a sequência de chamadas de função que levam a um ponto específico do programa, especialmente onde ocorreu um erro ou uma exceção.

Vamos ver um exemplo em que o stack trace é impresso automaticamente por causa de uma exceção em um ambiente JVM:

```kotlin
fun main() {
//sampleStart    
    throw ArithmeticException("This is an arithmetic exception!")
//sampleEnd    
}
```
{kotlin-runnable="true"}

Executar este código em um ambiente JVM produz a seguinte saída:

```text
Exception in thread "main" java.lang.ArithmeticException: This is an arithmetic exception!
    at MainKt.main(Main.kt:3)
    at MainKt.main(Main.kt)
```

A primeira linha é a descrição da exceção, que inclui:

* Tipo da exceção: `java.lang.ArithmeticException`
* Thread: `main` 
* Mensagem da exceção: `"This is an arithmetic exception!"`

Cada outra linha que começa com `at` depois da descrição da exceção faz parte do stack trace. Uma única linha é chamada de _stack trace element_ ou _stack frame_:

* `at MainKt.main (Main.kt:3)`: mostra o nome do método (`MainKt.main`) e o arquivo de origem e o número da linha onde o método foi chamado (`Main.kt:3`).
* `at MainKt.main (Main.kt)`: mostra que a exceção ocorre na função `main()` do arquivo `Main.kt`.

## Interoperabilidade de exceções com Java, Swift e Objective-C {id="exception-interoperability-with-java-swift-and-objective-c"}

Como o Kotlin trata todas as exceções como unchecked, isso pode gerar complicações quando elas são chamadas a partir de
linguagens que distinguem exceções checked e unchecked.
Para lidar com essa diferença no tratamento de exceções entre o Kotlin e linguagens como Java, Swift e Objective-C,
você pode usar a anotação [`@Throws`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-throws/).
Essa anotação alerta os chamadores sobre as possíveis exceções.
Para mais informações, consulte [Chamando Kotlin a partir de Java](java-to-kotlin-interop.md#checked-exceptions) e
[Interoperabilidade com Swift/Objective-C](native-objc-interop.md#errors-and-exceptions).

<!-- ia-translate: true -->
