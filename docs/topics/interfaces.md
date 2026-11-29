[//]: # (title: Interfaces)

As interfaces em Kotlin podem conter declarações de métodos abstratos, além de implementações de métodos. O que as diferencia das classes abstratas é que interfaces não podem armazenar estado. Elas podem ter propriedades, mas estas precisam ser abstratas ou fornecer implementações de acessores.

Uma interface é definida usando a palavra-chave `interface`:

```kotlin
interface MyInterface {
    fun bar()
    fun foo() {
      // optional body
    }
}
```

## Implementando interfaces {id="implementing-interfaces"}

Uma classe ou objeto pode implementar uma ou mais interfaces:

```kotlin
class Child : MyInterface {
    override fun bar() {
        // body
    }
}
```

## Propriedades em interfaces {id="properties-in-interfaces"}

Você pode declarar propriedades em interfaces. Uma propriedade declarada em uma interface pode ser abstrata ou fornecer implementações para os acessores. Propriedades declaradas em interfaces não podem ter backing fields e, por isso, os acessores declarados em interfaces não podem referenciá-los:

```kotlin
interface MyInterface {
    val prop: Int // abstract

    val propertyWithImplementation: String
        get() = "foo"

    fun foo() {
        print(prop)
    }
}

class Child : MyInterface {
    override val prop: Int = 29
}
```

## Herança de interfaces {id="interfaces-inheritance"}

Uma interface pode derivar de outras interfaces, ou seja, pode tanto fornecer implementações para os membros delas quanto declarar novas funções e propriedades. Naturalmente, as classes que implementam essa interface só precisam definir as implementações que faltam:

```kotlin
interface Named {
    val name: String
}

interface Person : Named {
    val firstName: String
    val lastName: String
    
    override val name: String get() = "$firstName $lastName"
}

data class Employee(
    // implementing 'name' is not required
    override val firstName: String,
    override val lastName: String,
    val position: Position
) : Person
```

## Resolvendo conflitos de sobrescrita {id="resolving-overriding-conflicts"}

Quando você declara muitos tipos na sua lista de supertipos, pode herdar mais de uma implementação do mesmo método:

```kotlin
interface A {
    fun foo() { print("A") }
    fun bar()
}

interface B {
    fun foo() { print("B") }
    fun bar() { print("bar") }
}

class C : A {
    override fun bar() { print("bar") }
}

class D : A, B {
    override fun foo() {
        super<A>.foo()
        super<B>.foo()
    }

    override fun bar() {
        super<B>.bar()
    }
}
```

As interfaces *A* e *B* declaram as funções *foo()* e *bar()*. Ambas implementam *foo()*, mas apenas *B* implementa *bar()* (*bar()* não é marcada como abstract em *A*, porque esse é o padrão para interfaces quando a função não tem corpo). Agora, se você derivar uma classe concreta *C* de *A*, precisa sobrescrever *bar()* e fornecer uma implementação.

Por outro lado, se você derivar *D* de *A* e *B*, precisa implementar todos os métodos herdados de múltiplas interfaces e especificar exatamente como *D* deve implementá-los. Essa regra se aplica tanto aos métodos para os quais você herdou uma única implementação (*bar()*) quanto àqueles para os quais herdou múltiplas implementações (*foo()*).

## Geração de métodos default da JVM para funções de interface {id="jvm-default-method-generation-for-interface-functions"}

Na JVM, funções declaradas em interfaces são compiladas como métodos default.
Você pode controlar esse comportamento usando a opção de compilador `-jvm-default` com os seguintes valores:

* `enable` (padrão): gera implementações default em interfaces e inclui funções de ponte em subclasses e classes `DefaultImpls`. Use este modo para manter compatibilidade binária com versões anteriores do Kotlin.
* `no-compatibility`: gera apenas implementações default em interfaces. Este modo pula as pontes de compatibilidade e as classes `DefaultImpls`, o que o torna adequado para código Kotlin novo.
* `disable`: pula os métodos default e gera apenas as pontes de compatibilidade e as classes `DefaultImpls`.

Para configurar a opção de compilador `-jvm-default`, defina a propriedade `jvmDefault` no seu Gradle Kotlin DSL:

```kotlin
kotlin {
    compilerOptions {
        jvmDefault = JvmDefaultMode.NO_COMPATIBILITY
    }
}
```

<!-- ia-translate: true -->
