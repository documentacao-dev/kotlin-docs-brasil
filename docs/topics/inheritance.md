[//]: # (title: Herança)

> Antes de criar uma hierarquia de herança com classes, considere usar [classes abstratas](classes.md#abstract-classes) ou [interfaces](interfaces.md).
> Você pode herdar de classes abstratas e interfaces por padrão. Elas são projetadas para que outras classes possam herdar seus membros e implementá-los.
>
{style="tip"}

Todas as classes em Kotlin têm uma superclasse comum, `Any`, que é a superclasse padrão para uma classe sem supertipos declarados:

```kotlin
class Example // Implicitly inherits from Any
```

`Any` tem três métodos: `equals()`, `hashCode()` e `toString()`. Assim, esses métodos são definidos para todas as classes Kotlin.

Por padrão, as classes em Kotlin são final: não podem ser herdadas. Para tornar uma classe herdável, marque-a com a palavra-chave `open`:

```kotlin
open class Base // Class is open for inheritance

```

[Para mais informações, veja a palavra-chave `open`](#open-keyword).

Para declarar um supertipo explícito, coloque o tipo depois de dois-pontos no cabeçalho da classe:

```kotlin
open class Base(p: Int)

class Derived(p: Int) : Base(p)
```

Se a classe derivada tiver um construtor primário, a classe base pode (e deve) ser inicializada nesse construtor primário de acordo com os seus parâmetros.

Se a classe derivada não tiver um construtor primário, cada construtor secundário precisa inicializar o tipo base usando a palavra-chave `super` ou delegar para outro construtor que faça isso. Observe que, nesse caso, construtores secundários diferentes podem chamar construtores diferentes do tipo base:

```kotlin
class MyView : View {
    constructor(ctx: Context) : super(ctx)

    constructor(ctx: Context, attrs: AttributeSet) : super(ctx, attrs)
}
```

## Palavra-chave `open` {id="open-keyword"}

Em Kotlin, a palavra-chave `open` indica que uma classe ou um membro (função ou propriedade) pode ser sobrescrito em subclasses.
Por padrão, classes Kotlin e seus membros são _final_, o que significa que não podem ser herdadas (no caso de classes) ou sobrescritas (no caso de membros), a menos que você os marque explicitamente como `open`:

```kotlin
// Base class with the open keyword to allow inheritance
open class Person(
    val name: String,
) {
    // Open function that can be overridden in a subclass
    open fun introduce() {
        println("Hello, my name is $name.")
    }
}

// Subclass that inherits from Person and overrides the introduce() function
class Student(
    name: String,
    val school: String,
) : Person(name) {
    override fun introduce() {
        println("Hi, I'm $name, and I study at $school.")
    }
}
```

Se você sobrescrever um membro de uma classe base, o membro que sobrescreve também é open por padrão. Se quiser mudar isso e proibir que subclasses da sua classe sobrescrevam sua implementação, marque explicitamente o membro que sobrescreve como `final`:

```kotlin
// Base class with the open keyword to allow inheritance
open class Person(
    val name: String,
) {
    // Open function that can be overridden in a subclass
    open fun introduce() {
        println("Hello, my name is $name.")
    }
}

// Subclass that inherits from Person and overrides the introduce() function
class Student(
    name: String,
    val school: String,
) : Person(name) {
    // The final keyword prevents further overrides in subclasses
    final override fun introduce() {
        println("Hi, I'm $name, and I study at $school.")
    }
}
```

## Sobrescrevendo métodos {id="overriding-methods"}

Kotlin exige modificadores explícitos para membros sobrescrevíveis e para sobrescritas:

```kotlin
open class Shape {
    open fun draw() { /*...*/ }
    fun fill() { /*...*/ }
}

class Circle() : Shape() {
    override fun draw() { /*...*/ }
}
```

O modificador `override` é obrigatório em `Circle.draw()`. Se ele estiver ausente, o compilador vai reclamar. Se uma função não tiver o modificador `open`, como `Shape.fill()`, não é permitido declarar um método com a mesma assinatura em uma subclasse, nem com `override` nem sem ele. O modificador `open` não tem efeito quando adicionado a membros de uma classe final – uma classe sem o modificador `open`.

Um membro marcado com `override` é, por si só, open, então pode ser sobrescrito em subclasses. Se você quiser proibir novas sobrescritas, use `final`:

```kotlin
open class Rectangle() : Shape() {
    final override fun draw() { /*...*/ }
}
```

## Sobrescrevendo propriedades {id="overriding-properties"}

O mecanismo de sobrescrita funciona com propriedades da mesma forma que funciona com métodos. Propriedades declaradas em uma superclasse que sejam redeclaradas em uma classe derivada precisam ser precedidas por `override` e devem ter um tipo compatível. Cada propriedade declarada pode ser sobrescrita por uma propriedade com inicializador ou por uma propriedade com um método `get`:

```kotlin
open class Shape {
    open val vertexCount: Int = 0
}

class Rectangle : Shape() {
    override val vertexCount = 4
}
```

Você também pode sobrescrever uma propriedade `val` com uma propriedade `var`, mas não o contrário. Isso é permitido porque uma propriedade `val` essencialmente declara um método `get`, e sobrescrevê-la como `var` adiciona também um método `set` na classe derivada.

Observe que você pode usar a palavra-chave `override` como parte da declaração da propriedade em um construtor primário:

```kotlin
interface Shape {
    val vertexCount: Int
}

class Rectangle(override val vertexCount: Int = 4) : Shape // Always has 4 vertices

class Polygon : Shape {
    override var vertexCount: Int = 0  // Can be set to any number later
}
```

## Ordem de inicialização da classe derivada {id="derived-class-initialization-order"}

Durante a construção de uma nova instância de uma classe derivada, a inicialização da classe base é feita como primeiro passo (precedida apenas pela avaliação dos argumentos do construtor da classe base), o que significa que ela acontece antes da lógica de inicialização da classe derivada ser executada.

```kotlin
//sampleStart
open class Base(val name: String) {

    init { println("Initializing a base class") }

    open val size: Int = 
        name.length.also { println("Initializing size in the base class: $it") }
}

class Derived(
    name: String,
    val lastName: String,
) : Base(name.replaceFirstChar { it.uppercase() }.also { println("Argument for the base class: $it") }) {

    init { println("Initializing a derived class") }

    override val size: Int =
        (super.size + lastName.length).also { println("Initializing size in the derived class: $it") }
}
//sampleEnd

fun main() {
    println("Constructing the derived class(\"hello\", \"world\")")
    Derived("hello", "world")
}
```
{kotlin-runnable="true"}

Isso significa que, quando o construtor da classe base é executado, as propriedades declaradas ou sobrescritas na classe derivada ainda não foram inicializadas. Usar qualquer uma dessas propriedades na lógica de inicialização da classe base (diretamente ou indiretamente, por meio de outra implementação de membro `open` sobrescrita) pode levar a comportamento incorreto ou a uma falha em tempo de execução. Por isso, ao projetar uma classe base, evite usar membros `open` nos construtores, nos inicializadores de propriedades ou nos blocos `init`.

## Chamando a implementação da superclasse {id="calling-the-superclass-implementation"}

Código em uma classe derivada pode chamar as funções da superclasse e as implementações de acessores de propriedade usando a palavra-chave `super`:

```kotlin
open class Rectangle {
    open fun draw() { println("Drawing a rectangle") }
    val borderColor: String get() = "black"
}

class FilledRectangle : Rectangle() {
    override fun draw() {
        super.draw()
        println("Filling the rectangle")
    }

    val fillColor: String get() = super.borderColor
}
```

Dentro de uma classe interna, o acesso à superclasse da classe externa é feito usando a palavra-chave `super` qualificada pelo nome da classe externa: `super@Outer`:

```kotlin
open class Rectangle {
    open fun draw() { println("Drawing a rectangle") }
    val borderColor: String get() = "black"
}

//sampleStart
class FilledRectangle: Rectangle() {
    override fun draw() {
        val filler = Filler()
        filler.drawAndFill()
    }
    
    inner class Filler {
        fun fill() { println("Filling") }
        fun drawAndFill() {
            super@FilledRectangle.draw() // Calls Rectangle's implementation of draw()
            fill()
            println("Drawn a filled rectangle with color ${super@FilledRectangle.borderColor}") // Uses Rectangle's implementation of borderColor's get()
        }
    }
}
//sampleEnd

fun main() {
    val fr = FilledRectangle()
        fr.draw()
}
```
{kotlin-runnable="true"}

## Regras de sobrescrita {id="overriding-rules"}

Em Kotlin, a herança de implementação é regida pela seguinte regra: se uma classe herda múltiplas implementações do mesmo membro de suas superclasses imediatas, ela deve sobrescrever esse membro e fornecer a própria implementação (talvez usando uma das herdadas).

Para indicar de qual supertipo vem a implementação herdada, use `super` qualificado pelo nome do supertipo entre colchetes angulares, como `super<Base>`:

```kotlin
open class Rectangle {
    open fun draw() { /* ... */ }
}

interface Polygon {
    fun draw() { /* ... */ } // interface members are 'open' by default
}

class Square() : Rectangle(), Polygon {
    // The compiler requires draw() to be overridden:
    override fun draw() {
        super<Rectangle>.draw() // call to Rectangle.draw()
        super<Polygon>.draw() // call to Polygon.draw()
    }
}
```

Não há problema em herdar de `Rectangle` e de `Polygon`, mas ambos têm suas próprias implementações de `draw()`, então você precisa sobrescrever `draw()` em `Square` e fornecer uma implementação separada para eliminar a ambiguidade.

<!-- ia-translate: true -->
