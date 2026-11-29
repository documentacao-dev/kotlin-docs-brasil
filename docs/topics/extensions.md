[//]: # (title: Extensões)

_Extensões_ do Kotlin permitem estender uma classe ou uma interface com novas funcionalidades sem usar herança ou padrões de projeto como o _Decorator_. Elas são úteis ao trabalhar com bibliotecas de terceiros que você não pode modificar diretamente. Depois de criadas, você chama essas extensões como se fossem membros da classe ou interface original.

As formas mais comuns de extensões são [_extension functions_](#extension-functions) e [_propriedades de extensão_](#extension-properties).

Importante: extensões não modificam as classes ou interfaces que estendem. Ao definir uma extensão, você não adiciona novos membros.
Você torna novas funções chamáveis ou novas propriedades acessíveis usando a mesma sintaxe.

## Receivers

Extensões são sempre chamadas em um receiver. O receiver precisa ter o mesmo tipo da classe ou interface que está sendo estendida.
Para usar uma extensão, prefixe-a com o receiver seguido de um `.` e o nome da função ou propriedade.

Por exemplo, a extension function [`.appendLine()`](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin.text/append-line.html) da biblioteca padrão estende a classe `StringBuilder`.
Nesse caso, o receiver é uma instância de `StringBuilder`, e o _receiver type_ é `StringBuilder`:

```kotlin
fun main() { 
//sampleStart
    // builder is an instance of StringBuilder
    val builder = StringBuilder()
        // Calls .appendLine() extension function on builder
        .appendLine("Hello")
        .appendLine()
        .appendLine("World")
    println(builder.toString())
    // Hello
    //
    // World
}
//sampleEnd
```
{kotlin-runnable="true" id="kotlin-extension-function-stringbuilder"}

## Extension functions {id="extension-functions"}

Antes de criar extension functions próprias, veja se o que você procura já está disponível na [biblioteca padrão](https://kotlinlang.org/api/core/kotlin-stdlib/) do Kotlin.
A biblioteca padrão oferece muitas extension functions úteis para:

* Operar sobre coleções: [`.map()`](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin.collections/map.html), [`.filter()`](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin.collections/filter.html), [`.reduce()`](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin.collections/reduce.html), [`.fold()`](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin.collections/fold.html), [`.groupBy()`](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin.collections/group-by.html).
* Converter para strings: [`.joinToString()`](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin.collections/join-to-string.html).
* Trabalhar com valores nulos: [`.filterNotNull()`](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin.collections/filter-not-null.html).

Para criar sua própria extension function, prefixe o nome dela com um tipo de receiver seguido de um `.`. Neste exemplo, a função
`.truncate()` estende a classe `String`, então o tipo do receiver é `String`:

```kotlin
fun String.truncate(maxLength: Int): String {
    return if (this.length <= maxLength) this else take(maxLength - 3) + "..."
}

fun main() {
    val shortUsername = "KotlinFan42"
    val longUsername = "JetBrainsLoverForever"

    println("Short username: ${shortUsername.truncate(15)}") 
    // KotlinFan42
    println("Long username:  ${longUsername.truncate(15)}")
    // JetBrainsLov...
}
```
{kotlin-runnable="true" id="kotlin-extension-function-truncate"}

A função `.truncate()` trunca qualquer string sobre a qual é chamada usando o número do argumento `maxLength` e adiciona reticências `...`.
Se a string for menor que `maxLength`, a função retorna a string original.

Neste exemplo, a função `.displayInfo()` estende a interface `User`:

```kotlin
interface User {
    val name: String
    val email: String
}

fun User.displayInfo(): String = "User(name=$name, email=$email)"

// Inherits from and implements the properties of the User interface
class RegularUser(override val name: String, override val email: String) : User

fun main() {
    val user = RegularUser("Alice", "alice@example.com")
    println(user.displayInfo()) 
    // User(name=Alice, email=alice@example.com)
}
```
{kotlin-runnable="true" id="kotlin-extension-function-interface"}

A função `.displayInfo()` retorna uma string contendo o `name` e o `email` de uma instância de `RegularUser`. Definir uma extensão em uma interface desse jeito é útil quando você quer adicionar funcionalidade a todos os tipos que implementam uma interface, de uma só vez.

Neste exemplo, a função `.mostVoted()` estende a classe `Map<String, Int>`:

```kotlin
fun Map<String, Int>.mostVoted(): String? {
    return maxByOrNull { (key, value) -> value }?.key
}

fun main() {
    val poll = mapOf(
        "Cats" to 37,
        "Dogs" to 58,
        "Birds" to 22
    )

    println("Top choice: ${poll.mostVoted()}") 
    // Dogs
}
```
{kotlin-runnable="true" id="kotlin-extension-function-mostvoted"}

A função `.mostVoted()` itera pelos pares chave-valor do mapa sobre o qual é chamada e usa a função [`maxByOrNull()`](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin.collections/max-by-or-null.html)
para retornar a chave do par com o maior valor. Se o mapa estiver vazio, `maxByOrNull()` retorna `null`. A função `mostVoted()` usa uma chamada segura `?.` para acessar a propriedade `key` apenas quando `maxByOrNull()`
retorna um valor não nulo.

### Generic extension functions {id="generic-extension-functions"}

Para criar extension functions genéricas, declare o parâmetro de tipo genérico antes do nome da função, para torná-lo disponível na expressão do tipo do receiver. Neste exemplo, a função `.endpoints()` estende `List<T>`,
em que `T` pode ser qualquer tipo:

```kotlin
fun <T> List<T>.endpoints(): Pair<T, T> {
    return first() to last()
}

fun main() {
    val cities = listOf("Paris", "London", "Berlin", "Prague")
    val temperatures = listOf(21.0, 19.5, 22.3)

    val cityEndpoints = cities.endpoints()
    val tempEndpoints = temperatures.endpoints()

    println("First and last cities: $cityEndpoints")
    // (Paris, Prague)
    println("First and last temperatures: $tempEndpoints") 
    // (21.0, 22.3)
}
```
{kotlin-runnable="true" id="kotlin-extension-function-endpoints"}

A função `.endpoints()` retorna um par contendo o primeiro e o último elementos da lista sobre a qual é chamada.
Dentro do corpo da função, ela chama as funções `first()` e `last()` e combina os valores retornados em um `Pair`
usando a função infix `to`.

Para mais informações sobre genéricos, veja [funções genéricas](generics.md).

### Receivers nuláveis {id="nullable-receivers"}

Você pode definir extension functions com um tipo de receiver nulável, o que permite chamá-las em uma variável mesmo que o valor seja null. Quando o receiver é `null`, `this` também é `null`. Garanta que a nulabilidade seja tratada corretamente dentro das suas funções. Por exemplo, use verificações `this == null` dentro dos corpos das funções, [chamadas seguras `?.`](null-safety.md#safe-call-operator) ou o [operador Elvis `?:`](null-safety.md#elvis-operator).

Neste exemplo, você pode chamar a função `.toString()` sem verificar se o valor é `null`, porque a verificação já acontece dentro da extension function:

```kotlin
fun main() {
    //sampleStart
    // Extension function on nullable Any
    fun Any?.toString(): String {
        if (this == null) return "null"
        // After null check, `this` is smart-cast to non-nullable Any
        // So this call resolves to the regular toString() function
        return toString()
    }
    
    val number: Int? = 42
    val nothing: Any? = null
    
    println(number.toString())
    // 42
    println(nothing.toString()) 
    // null
    //sampleEnd
}
```
{kotlin-runnable="true" id="kotlin-extension-function-nullable-receiver"}

### Extension functions ou funções de membro? {id="extension-or-member-functions"}

Como chamadas de extension functions e de funções de membro têm a mesma notação, como o compilador sabe qual usar?
Extension functions são despachadas _estaticamente_, ou seja, o compilador determina qual função chamar com base no tipo do receiver em tempo de compilação. Por exemplo:

```kotlin
fun main() {
//sampleStart
    open class Shape
    class Rectangle: Shape()
    
    fun Shape.getName() = "Shape"
    fun Rectangle.getName() = "Rectangle"
    
    fun printClassName(shape: Shape) {
        println(shape.getName())
    }
    
    printClassName(Rectangle())
    // Shape
//sampleEnd
}
```
{kotlin-runnable="true" id="kotlin-extension-function-shape"}

Neste exemplo, o compilador chama a extension function `Shape.getName()` porque o parâmetro `shape` é declarado como do tipo `Shape`. Como extension functions são resolvidas estaticamente, o compilador escolhe a função com base no tipo declarado, e não na instância real.

Então, mesmo que o exemplo passe uma instância de `Rectangle`, a função `.getName()` resolve para `Shape.getName()`, já que a variável é declarada como do tipo `Shape`.

Se uma classe tiver uma função de membro e existir uma extension function com o mesmo tipo de receiver, o mesmo nome e argumentos compatíveis, a função de membro tem precedência. Por exemplo:

```kotlin
fun main() {
//sampleStart
    class Example {
        fun printFunctionType() { println("Member function") }
    }
    
    fun Example.printFunctionType() { println("Extension function") }
    
    Example().printFunctionType()
    // Member function
//sampleEnd
}
```
{kotlin-runnable="true" id="kotlin-extension-function-member-function"}

No entanto, extension functions podem sobrecarregar funções de membro que têm o mesmo nome, mas uma assinatura _diferente_:

```kotlin
fun main() {
//sampleStart
    class Example {
        fun printFunctionType() { println("Member function") }
    }
    
    // Same name but different signature
    fun Example.printFunctionType(index: Int) { println("Extension function #$index") }
    
    Example().printFunctionType(1)
    // Extension function #1
//sampleEnd
}
```
{kotlin-runnable="true" id="kotlin-extension-function-member-function-overload"}

Neste exemplo, como um `Int` é passado para a função `.printFunctionType()`, o compilador escolhe a extension function porque ela corresponde à assinatura. O compilador ignora a função de membro, que não recebe argumentos.

### Anonymous extension functions {id="anonymous-extension-functions"}

Você pode definir extension functions sem dar um nome a elas. Isso é útil quando você quer evitar poluir o namespace global ou quando precisa passar algum comportamento de extensão como parâmetro.

Por exemplo, suponha que você queira estender uma data class com uma função de uso único para calcular o frete, sem dar um nome a ela:

```kotlin
fun main() {
    //sampleStart
    data class Order(val weight: Double)
    val calculateShipping = fun Order.(rate: Double): Double = this.weight * rate
    
    val order = Order(2.5)
    val cost = order.calculateShipping(3.0)
    println("Shipping cost: $cost") 
    // Shipping cost: 7.5
}
```
{kotlin-runnable="true" id="kotlin-extension-function-anonymous"}

Para passar comportamento de extensão como parâmetro, use uma [expressão lambda](lambdas.md#lambda-expression-syntax) com uma anotação de tipo. Por exemplo, suponha que você queira verificar se um número está dentro de um intervalo sem definir uma função nomeada:

```kotlin
fun main() {
    val isInRange: Int.(min: Int, max: Int) -> Boolean = { min, max -> this in min..max }

    println(5.isInRange(1, 10))
    // true
    println(20.isInRange(1, 10))
    // false
}
```
 {kotlin-runnable="true" id="kotlin-extension-function-anonymous-lambda"}

Neste exemplo, a variável `isInRange` guarda uma função do tipo `Int.(min: Int, max: Int) -> Boolean`. O tipo é uma extension function sobre a classe `Int` que recebe os parâmetros `min` e `max` e retorna um `Boolean`.

O corpo da lambda `{ min, max -> this in min..max }` verifica se o valor `Int` sobre o qual a função é chamada está dentro do intervalo entre os parâmetros `min` e `max`. Se a verificação for bem-sucedida, a lambda retorna `true`.

Para mais informações, veja [Expressões lambda e funções anônimas](lambdas.md).

## Propriedades de extensão {id="extension-properties"}

O Kotlin oferece suporte a propriedades de extensão, que são úteis para realizar transformações de dados ou criar auxiliares de exibição de UI sem poluir a classe com que você está trabalhando.

Para criar uma propriedade de extensão, escreva o nome da classe que você quer estender, seguido de um `.` e o nome da propriedade.

Por exemplo, suponha que você tenha uma data class que representa um usuário com nome e sobrenome, e você queira criar uma propriedade que retorne um nome de usuário no estilo e-mail quando for acessada. Seu código pode ser assim:

```kotlin
data class User(val firstName: String, val lastName: String)

// An extension property to get a username-style email handle
val User.emailUsername: String
    get() = "${firstName.lowercase()}.${lastName.lowercase()}"

fun main() {
    val user = User("Mickey", "Mouse")
    // Calls extension property
    println("Generated email username: ${user.emailUsername}")
    // Generated email username: mickey.mouse
}
```
{kotlin-runnable="true" id="kotlin-extension-function-property"}

Como extensões não adicionam membros de fato às classes, não há uma forma eficiente de uma propriedade de extensão ter um [backing field](properties.md#backing-fields). Por isso, inicializadores não são permitidos em propriedades de extensão. Você só pode definir o comportamento delas fornecendo explicitamente getters e setters. Por exemplo:

```kotlin
data class House(val streetName: String)

// Doesn't compile because there is no getter and setter
// var House.number = 1
// Error: Initializers are not allowed for extension properties

// Compiles successfully
val houseNumbers = mutableMapOf<House, Int>()
var House.number: Int
    get() = houseNumbers[this] ?: 1
    set(value) {
        println("Setting house number for ${this.streetName} to $value")
        houseNumbers[this] = value
    }

fun main() {
    val house = House("Maple Street")

    // Shows the default
    println("Default number: ${house.number} ${house.streetName}") 
    // Default number: 1 Maple Street
    
    house.number = 99
    // Setting house number for Maple Street to 99

    // Shows the updated number
    println("Updated number: ${house.number} ${house.streetName}") 
    // Updated number: 99 Maple Street
}
```
{kotlin-runnable="true" id="kotlin-extension-function-property-error"}

Neste exemplo, o getter usa o [operador Elvis](null-safety.md#elvis-operator) para retornar o número da casa, se ele existir no mapa `houseNumbers`, ou `1`. Para saber mais sobre como escrever getters e setters, veja [Getters e setters personalizados](properties.md#custom-getters-and-setters).

## Extensões de companion object {id="companion-object-extensions"}

Se uma classe define um [companion object](object-declarations.md#companion-objects), você também pode definir extension functions e propriedades de extensão para o companion object. Assim como os membros regulares do companion object, você pode chamá-las usando apenas o nome da classe como qualificador. O compilador nomeia o companion object `Companion` por padrão:

```kotlin
class Logger {
    companion object { }
}

fun Logger.Companion.logStartupMessage() {
    println("Application started.")
}

fun main() {
    Logger.logStartupMessage()
    // Application started.
}
```
{kotlin-runnable="true" id="kotlin-extension-function-companion-object"}

## Declarando extensões como membros {id="declaring-extensions-as-members"}

Você pode declarar extensões para uma classe dentro de outra. Extensões assim têm múltiplos _receivers implícitos_.
Um receiver implícito é um objeto cujos membros você pode acessar sem qualificá-los com [`this`](this-expressions.md#qualified-this):

* A classe onde você declara a extensão é o _dispatch receiver_.
* O tipo de receiver da extension function é o _extension receiver_.

Considere este exemplo em que a classe `Connection` tem uma extension function para a classe `Host` chamada `printConnectionString()`:

```kotlin
class Host(val hostname: String) {
    fun printHostname() { print(hostname) }
}

class Connection(val host: Host, val port: Int) {
    fun printPort() { print(port) }

    // Host is the extension receiver
    fun Host.printConnectionString() {
        // Calls Host.printHostname()
        printHostname() 
        print(":")
        // Calls Connection.printPort()
        // Connection is the dispatch receiver
        printPort()
    }

    fun connect() {
        /*...*/
        // Calls the extension function
        host.printConnectionString() 
    }
}

fun main() {
    Connection(Host("kotl.in"), 443).connect()
    // kotl.in:443
    
    // Triggers an error because the extension function isn't available outside Connection
    // Host("kotl.in").printConnectionString()
    // Unresolved reference 'printConnectionString'.
}
```
{kotlin-runnable="true" id="kotlin-extension-function-members"}

Este exemplo declara a função `printConnectionString()` dentro da classe `Connection`, então a classe `Connection` é o dispatch receiver. O tipo de receiver da extension function é a classe `Host`, então a classe `Host` é o extension receiver.

Se o dispatch receiver e o extension receiver tiverem membros com o mesmo nome, o membro do extension receiver tem precedência. Para acessar o dispatch receiver explicitamente, use a [sintaxe `this` qualificada](this-expressions.md#qualified-this):

```kotlin
class Connection {
    fun Host.getConnectionString() {
        // Calls Host.toString()
        toString()
        // Calls Connection.toString()
        this@Connection.toString()
    }
}
```

### Sobrescrevendo extensões de membro {id="overriding-member-extensions"}

Você pode declarar extensões de membro como `open` e sobrescrevê-las em subclasses, o que é útil quando você quer personalizar o comportamento da extensão para cada subclasse. O compilador trata cada tipo de receiver de forma diferente:

| Tipo de receiver  | Momento da resolução | Tipo de despacho |
|--------------------|-----------------|---------------|
| Dispatch receiver  | Tempo de execução         | Virtual       |
| Extension receiver | Tempo de compilação    | Estático        |

Considere este exemplo, em que a classe `User` é `open` e a classe `Admin` herda dela. A classe `NotificationSender`
define as extensões `sendNotification()` tanto para `User` quanto para `Admin`, e a classe `SpecialNotificationSender` as sobrescreve:

```kotlin
open class User

class Admin : User()

open class NotificationSender {
    open fun User.sendNotification() {
        println("Sending user notification from normal sender")
    }

    open fun Admin.sendNotification() {
        println("Sending admin notification from normal sender")
    }

    fun notify(user: User) {
        user.sendNotification()
    }
}

class SpecialNotificationSender : NotificationSender() {
    override fun User.sendNotification() {
        println("Sending user notification from special sender")
    }

    override fun Admin.sendNotification() {
        println("Sending admin notification from special sender")
    }
}

fun main() {
    // Dispatch receiver is NotificationSender
    // Extension receiver is User
    // Resolves to User.sendNotification() in NotificationSender
    NotificationSender().notify(User())
    // Sending user notification from normal sender
    
    // Dispatch receiver is SpecialNotificationSender
    // Extension receiver is User
    // Resolves to User.sendNotification() in SpecialNotificationSender
    SpecialNotificationSender().notify(User())
    // Sending user notification from special sender 
    
    // Dispatch receiver is SpecialNotificationSender
    // Extension receiver is User NOT Admin
    // The notify() function declares user as type User
    // Statically resolves to User.sendNotification() in SpecialNotificationSender
    SpecialNotificationSender().notify(Admin())
    // Sending user notification from special sender 
}
```
{kotlin-runnable="true" id="kotlin-extension-open"}

O dispatch receiver é resolvido em tempo de execução usando despacho virtual, o que torna o comportamento na função `main()` mais fácil de acompanhar. O que pode surpreender é que, quando você chama a função `notify()` em uma instância de `Admin`, o compilador escolhe a extensão com base no tipo declarado: `user: User`, porque resolve o extension receiver estaticamente.

## Extensões e modificadores de visibilidade {id="extensions-and-visibility-modifiers"}

Extensões usam os mesmos [modificadores de visibilidade](visibility-modifiers.md) que as funções regulares declaradas no mesmo escopo, incluindo extensões declaradas como membros de outras classes.

Por exemplo, uma extensão declarada no nível superior de um arquivo pode acessar outras declarações `private` de nível superior no mesmo arquivo:

```kotlin
// File: StringUtils.kt

private fun removeWhitespace(input: String): String {
    return input.replace("\\s".toRegex(), "")
}

fun String.cleaned(): String {
    return removeWhitespace(this)
}

fun main() {
    val rawEmail = "  user @example. com  "
    val cleaned = rawEmail.cleaned()
    println("Raw:     '$rawEmail'")
    // Raw:     '  user @example. com  '
    println("Cleaned: '$cleaned'")
    // Cleaned: 'user@example.com'
    println("Looks like an email: ${cleaned.contains("@") && cleaned.contains(".")}") 
    // Looks like an email: true
}
```
{kotlin-runnable="true" id="kotlin-extension-visibility-top-level"}

E se uma extensão for declarada fora do seu tipo de receiver, ela não pode acessar os membros `private` ou `protected` do receiver:

```kotlin
class User(private val password: String) {
    fun isLoggedIn(): Boolean = true
    fun passwordLength(): Int = password.length
}

// Extension declared outside the class
fun User.isSecure(): Boolean {
    // Can't access password because it's private:
    // return password.length >= 8

    // Instead, we rely on public members:
    return passwordLength() >= 8 && isLoggedIn()
}

fun main() {
    val user = User("supersecret")
    println("Is user secure: ${user.isSecure()}") 
    // Is user secure: true
}
```
{kotlin-runnable="true" id="kotlin-extension-visibility-outside-receiver"}

Se uma extensão for marcada como `internal`, ela só é acessível dentro do seu [módulo](visibility-modifiers.md#modules):

```kotlin
// Networking module
// JsonParser.kt
internal fun String.parseJson(): Map<String, Any> {
    return mapOf("fakeKey" to "fakeValue")
}
```

## Escopo das extensões {id="scope-of-extensions"}

Na maioria dos casos, você define extensões no nível superior, diretamente sob os pacotes:

```kotlin
package org.example.declarations

fun List<String>.getLongestString() { /*...*/}
```

Para usar uma extensão fora do pacote em que foi declarada, importe-a no ponto de chamada:

```kotlin
package org.example.usage

import org.example.declarations.getLongestString

fun main() {
    val list = listOf("red", "green", "blue")
    list.getLongestString()
}
```

Para mais informações, veja [Importações](packages.md#imports).

<!-- ia-translate: true -->
