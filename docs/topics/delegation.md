[//]: # (title: Delegação)

O [padrão de delegação](https://en.wikipedia.org/wiki/Delegation_pattern) se mostrou uma boa alternativa à herança de implementação, e o Kotlin oferece suporte nativo a ele, sem exigir código repetitivo (boilerplate).

Uma classe `Derived` pode implementar uma interface `Base` delegando todos os seus membros públicos a um objeto especificado:

```kotlin
interface Base {
    fun print()
}

class BaseImpl(val x: Int) : Base {
    override fun print() { print(x) }
}

class Derived(b: Base) : Base by b

fun main() {
    val base = BaseImpl(10)
    val derived = Derived(base) 
    
    derived.print()
    // 10
}
```
{kotlin-runnable="true"}

A cláusula `by` na lista de supertipos de `Derived` indica que `b` será armazenado internamente nos objetos de `Derived`, e o compilador vai gerar todos os métodos de `Base` que encaminham para `b`.

## Sobrescrevendo um membro de uma interface implementada por delegação {id="overriding-a-member-of-an-interface-implemented-by-delegation"}

[Sobrescritas](inheritance.md#overriding-methods) funcionam como você espera: o compilador usa as suas implementações com `override` em vez das do objeto delegado. Se você adicionar `override fun printMessage() { print("abc") }` a `Derived`, o programa imprimirá *abc* em vez de *10* quando `printMessage` for chamado:

```kotlin
interface Base {
    fun printMessage()
    fun printMessageLine()
}

class BaseImpl(val x: Int) : Base {
    override fun printMessage() { print(x) }
    override fun printMessageLine() { println(x) }
}

class Derived(b: Base) : Base by b {
    override fun printMessage() { println("abc") }
}

fun main() {
    val base = BaseImpl(10)
    val derived = Derived(base)

    derived.printMessage()
    // abc
    derived.printMessageLine()
    // 10
}
```
{kotlin-runnable="true"}

Observe, porém, que membros sobrescritos dessa forma não são chamados a partir dos membros do objeto delegado, que só pode acessar as próprias implementações dos membros da interface:

```kotlin
interface Base {
    val message: String
    fun print()
}

class BaseImpl(x: Int) : Base {
    override val message = "BaseImpl: x = $x"
    override fun print() { println(message) }
}

class Derived(b: Base) : Base by b {
    // This property is not accessible
    // from b's implementation of `print()`
    override val message = "Message of Derived"
}

fun main() {
    val base = BaseImpl(10)
    val derived = Derived(base)
    
    derived.print()
    // BaseImpl: x = 10
    println(derived.message)
    // Message of Derived
}
```
{kotlin-runnable="true"}

Saiba mais sobre [propriedades delegadas](delegated-properties.md).

<!-- ia-translate: true -->
