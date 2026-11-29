[//]: # (title: Classes)

> Antes de criar classes, considere usar uma [data class](data-classes.md) se o objetivo for armazenar dados.
> Como alternativa, pense em estender uma classe existente com uma [extensão](extensions.md), em vez de criar uma nova do zero.
>
{style="tip"}

Como outras linguagens orientadas a objetos, o Kotlin usa _classes_ para encapsular dados (propriedades) e comportamento (funções)
em código reutilizável e estruturado.

Classes são moldes ou modelos para objetos, que você
cria por meio de [construtores](#constructors-and-initializer-blocks).
Quando você [cria uma instância de uma classe](#creating-instances), está criando
um objeto concreto com base nesse modelo.

O Kotlin oferece uma sintaxe concisa para declarar classes. Para declarar uma classe, use a palavra-chave `class`
seguida do nome da classe:

```kotlin
class Person { /*...*/ }
```

A declaração de classe consiste em:
* **Cabeçalho da classe**, incluindo, entre outros:
  * Palavra-chave `class`
  * Nome da classe
  * Parâmetros de tipo (se houver)
  * [Construtor primário](#primary-constructor) (opcional)
* **Corpo da classe** (opcional), delimitado por chaves `{}`, e incluindo **membros da classe**, como:
  * [Construtores secundários](#secondary-constructors)
  * [Blocos de inicialização](#initializer-blocks)
  * [Funções](functions.md)
  * [Propriedades](properties.md)
  * [Classes aninhadas e internas](nested-classes.md)
  * [Declarações de objeto](object-declarations.md)

Você pode manter o cabeçalho e o corpo da classe no mínimo necessário.
Se a classe não tiver corpo, você pode omitir as chaves `{}`:

```kotlin
// Class with primary constructor, but without a body 
class Person(val name: String, var age: Int)
```

Veja um exemplo que declara uma classe com cabeçalho e corpo,
e depois [cria uma instância](#creating-instances) a partir dela:

```kotlin
// Person class with a primary constructor 
// that initializes the name property
class Person(val name: String) {
    // Class body with age property
    var age: Int = 0
}

fun main() {
    // Creates an instance of the Person class by calling the constructor
    val person = Person("Alice")

    // Accesses the instance's properties
    println(person.name)
    // Alice
    println(person.age)
    // 0
}
```
{kotlin-runnable="true" id="class-with-header-and-body"}

## Criando instâncias {id="creating-instances"}

Uma instância é criada
quando você usa a classe como modelo para construir um objeto real para trabalhar no programa.

Para criar uma instância de uma classe, use o nome da classe seguido de parênteses `()`, de forma semelhante a chamar uma [função](functions.md):

```kotlin
// Creates an instance of the Person class
val anonymousUser = Person()
```

No Kotlin, você pode criar instâncias:

* **Sem argumentos** (`Person()`): cria uma instância usando os valores padrão, se eles forem declarados na classe.
* **Com argumentos** (`Person(value)`): cria uma instância passando valores específicos.

Você pode atribuir a instância criada a uma [variável](basic-syntax.md#variables) mutável (`var`) ou somente leitura (`val`):

```kotlin
// Creates an instance using the default value 
// and assigns it to a mutable variable
var anonymousUser = Person()

// Creates an instance by passing a specific value 
// and assigns it to a read-only variable
val namedUser = Person("Joe")
```

É possível criar instâncias onde você precisar, dentro da [função `main()`](basic-syntax.md#program-entry-point), dentro de outras funções ou dentro de outra classe.
Além disso, você pode criar instâncias dentro de outra função e chamar essa função a partir de `main()`.

O código a seguir declara uma classe `Person` com uma propriedade para armazenar um nome.
Ele também demonstra
como criar uma instância com o valor padrão do construtor e com um valor específico:

```kotlin
// Class header with a primary constructor 
// that initializes name with a default value
class Person(val name: String = "Sebastian")

fun main() {
    // Creates an instance using the default constructor's value
    val anonymousUser = Person()

    // Creates an instance by passing a specific value
    val namedUser = Person("Joe")

    // Accesses the instances' name property
    println(anonymousUser.name)
    // Sebastian
    println(namedUser.name)
    // Joe
}
```
{kotlin-runnable="true" id="create-instance-of-a-class"}

> No Kotlin, diferentemente de outras linguagens de programação orientadas a objetos,
> não é necessário usar a palavra-chave `new` para criar instâncias de classes.
>
{style="note"}

Para informações sobre a criação de instâncias de classes aninhadas, internas e internas anônimas,
consulte a seção [Classes aninhadas](nested-classes.md).

## Construtores e blocos de inicialização {id="constructors-and-initializer-blocks"}

Quando você cria uma instância de classe, chama um dos seus construtores. Uma classe no Kotlin pode ter um
[_construtor primário_](#primary-constructor) e um ou mais [_construtores secundários_](#secondary-constructors).

O construtor primário é a forma principal de inicializar uma classe.
Você o declara no cabeçalho da classe.
Um construtor secundário fornece lógica de inicialização adicional.
Você o declara no corpo da classe.

Tanto o construtor primário quanto os secundários são opcionais, mas uma classe deve ter pelo menos um construtor.

### Construtor primário {id="primary-constructor"}

O construtor primário define o estado inicial de uma instância quando [ela é criada](#creating-instances).

Para declarar um construtor primário, coloque-o no cabeçalho da classe, após o nome da classe:

```kotlin
class Person constructor(name: String) { /*...*/ }
```

Se o construtor primário não tiver nenhuma [anotação](annotations.md) ou [modificador de visibilidade](visibility-modifiers.md#constructors),
você pode omitir a palavra-chave `constructor`:

```kotlin
class Person(name: String) { /*...*/ }
```

O construtor primário pode declarar parâmetros como propriedades. Use a palavra-chave `val` antes do nome do argumento para declarar uma propriedade somente leitura
e a palavra-chave `var` para uma propriedade mutável:

```kotlin
class Person(val name: String, var age: Int) { /*...*/ }
```

Essas propriedades declaradas como parâmetros do construtor são armazenadas como parte da instância e são acessíveis de fora da classe.

Também é possível declarar parâmetros do construtor primário que não são propriedades.
Esses parâmetros não têm
`val` ou `var` na frente, então não são armazenados na instância e ficam disponíveis apenas dentro do corpo da classe:

```kotlin
// Primary constructor parameter that is also a property
class PersonWithProperty(val name: String) {
    fun greet() {
        println("Hello, $name")
    }
}

// Primary constructor parameter only (not stored as a property)
class PersonWithAssignment(name: String) {
    // Must be assigned to a property to be usable later
    val displayName: String = name
    
    fun greet() {
        println("Hello, $displayName")
    }
}
```

As propriedades declaradas no construtor primário são acessíveis pelas
[funções membro](functions.md) da classe:

```kotlin
// Class with a primary constructor declaring properties
class Person(val name: String, var age: Int) {
    // Member function accessing class properties
    fun introduce(): String {
        return "Hi, I'm $name and I'm $age years old."
    }
}
```

Você também pode atribuir valores padrão às propriedades no construtor primário:

```kotlin
class Person(val name: String = "John", var age: Int = 30) { /*...*/ }
```

Se nenhum valor for passado ao construtor durante a [criação da instância](#creating-instances),
as propriedades usam o valor padrão:

```kotlin
// Class with a primary constructor 
// including default values for name and age
class Person(val name: String = "John", var age: Int = 30)

fun main() {
    // Creates an instance using default values
    val person = Person()
    println("Name: ${person.name}, Age: ${person.age}")
    // Name: John, Age: 30
}
```
{kotlin-runnable="true" id="class-with-primary-constructor"}

Você pode usar os parâmetros do construtor primário para inicializar propriedades adicionais da classe diretamente no corpo da classe:

```kotlin
// Class with a primary constructor 
// including default values for name and age
class Person(
    val name: String = "John",
    var age: Int = 30
) {
    // Initializes the description property 
    // from the primary constructor parameters
    val description: String = "Name: $name, Age: $age"
}

fun main() {
    // Creates an instance of the Person class
    val person = Person()
    // Accesses the description property
    println(person.description)
    // Name: John, Age: 30
}
```
{kotlin-runnable="true" id="class-with-default-values"}

Assim como nas funções, você pode usar [vírgulas finais](coding-conventions.md#trailing-commas) nas declarações de construtor:

```kotlin
class Person(
    val name: String,
    val lastName: String,
    var age: Int,
) { /*...*/ }
```

### Blocos de inicialização {id="initializer-blocks"}

O construtor primário inicializa a classe e define suas propriedades.
Na maioria dos casos, você pode resolver isso com código simples.

Se você precisar executar operações mais complexas durante a [criação da instância](#creating-instances),
coloque essa lógica em _blocos de inicialização_ dentro do corpo da classe. Esses blocos são executados quando o construtor primário é executado.

Declare blocos de inicialização com a palavra-chave `init` seguida de chaves `{}`.
Escreva dentro das chaves qualquer código que você queira executar durante a inicialização:

```kotlin
// Class with a primary constructor that initializes name and age
class Person(val name: String, var age: Int) {
    init {
        // Initializer block runs when an instance is created
        println("Person created: $name, age $age.")
    }
}

fun main() {
    // Creates an instance of the Person class
    Person("John", 30)
    // Person created: John, age 30.
}
```
{kotlin-runnable="true" id="class-with-initializer-block"}

Adicione quantos blocos de inicialização (`init {}`) você precisar. Eles são executados na ordem em que aparecem no corpo da classe,
junto com os inicializadores de propriedades:

```kotlin
//sampleStart
// Class with a primary constructor that initializes name and age
class Person(val name: String, var age: Int) {
    // First initializer block
    init {
        // Runs first when an instance is created
        println("Person created: $name, age $age.")
    }

    // Second initializer block
    init {
        // Runs after the first initializer block
        if (age < 18) {
            println("$name is a minor.")
        } else {
            println("$name is an adult.")
        }
    }
}

fun main() {
    // Creates an instance of the Person class
    Person("John", 30)
    // Person created: John, age 30.
    // John is an adult.
}
//sampleEnd
```
{kotlin-runnable="true" id="class-with-second-initializer-block"}

Você pode usar parâmetros do construtor primário nos blocos de inicialização. Por exemplo, no código acima, o primeiro e o segundo inicializadores usam
os parâmetros `name` e `age` do construtor primário.

Um caso de uso comum para blocos `init` é a validação de dados. Por exemplo, chamando a [função `require`](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/require.html):

```kotlin
class Person(val age: Int) {
    init {
        require(age > 0) { "age must be positive" }
    }
}
```

### Construtores secundários {id="secondary-constructors"}

No Kotlin, construtores secundários são construtores adicionais que uma classe pode ter além do seu construtor primário.
Construtores secundários são úteis
quando você precisa de várias formas de inicializar uma classe ou para [interoperabilidade com Java](java-to-kotlin-interop.md).

Para declarar um construtor secundário, use a palavra-chave `constructor`
dentro do corpo da classe, com os parâmetros do construtor entre parênteses `()`.
Adicione a lógica do construtor entre chaves `{}`:

```kotlin
// Class header with a primary constructor that initializes name and age
class Person(val name: String, var age: Int) {

    // Secondary constructor that takes age as a
    // String and converts it to an Int
    constructor(name: String, age: String) : this(name, age.toIntOrNull() ?: 0) {
        println("$name created with converted age: ${this.age}")
    }
}

fun main() {
    // Uses the secondary constructor with age as a String
    Person("Bob", "8")
    // Bob created with converted age: 8
}
```
{kotlin-runnable="true" id="class-with-secondary-constructor"}

> A expressão `age.toIntOrNull() ?: 0` usa o operador Elvis. Para mais informações, consulte [Null safety](null-safety.md#elvis-operator).
>
{style="tip"}

No código acima, o construtor secundário delega ao construtor primário por meio da palavra-chave `this`,
passando `name` e o valor de `age` convertido para inteiro.

No Kotlin, construtores secundários devem delegar ao construtor primário. Essa delegação garante que toda a lógica de inicialização do construtor primário
seja executada antes de qualquer lógica do construtor secundário.

A delegação de construtores pode ser:
* **Direta**, em que o construtor secundário chama o construtor primário imediatamente.
* **Indireta**, em que um construtor secundário chama outro, que por sua vez delega ao construtor primário.

Veja um exemplo que demonstra como funcionam a delegação direta e a indireta:

```kotlin
// Class header with a primary constructor that initializes name and age
class Person(
    val name: String,
    var age: Int
) {
    // Secondary constructor with direct delegation 
    // to the primary constructor
    constructor(name: String) : this(name, 0) {
        println("Person created with default age: $age and name: $name.")
    }

    // Secondary constructor with indirect delegation: 
    // this("Bob") -> constructor(name: String) -> primary constructor
    constructor() : this("Bob") {
        println("New person created with default age: $age and name: $name.")
    }
}

fun main() {
    // Creates an instance based on the direct delegation
    Person("Alice")
    // Person created with default age: 0 and name: Alice.

    // Creates an instance based on the indirect delegation
    Person()
    // Person created with default age: 0 and name: Bob.
    // New person created with default age: 0 and name: Bob.
}
```
{kotlin-runnable="true" id="class-delegation"}

Em classes com blocos de inicialização (`init {}`), o código dentro desses blocos passa a fazer parte do construtor primário.
Como os construtores secundários delegam primeiro ao construtor primário, todos os blocos de inicialização
e os inicializadores de propriedades são executados antes do corpo do construtor secundário. Mesmo que a classe não tenha construtor primário,
a delegação continua acontecendo implicitamente:

```kotlin
// Class header with no primary constructor
class Person {
    // Initializer block runs when an instance is created
    init {
        // Runs before the secondary constructor
        println("1. First initializer block runs")
    }

    // Secondary constructor that takes an integer parameter
    constructor(i: Int) {
        // Runs after the initializer block
        println("2. Person $i is created")
    }
}

fun main() {
    // Creates an instance of the Person class
    Person(1)
    // 1. First initializer block runs
    // 2. Person 1 created
}
```
{kotlin-runnable="true" id="class-delegation-sequence"}

### Classes sem construtores {id="classes-without-constructors"}

Classes que não declaram nenhum construtor (primário ou secundário) têm um construtor primário implícito
sem parâmetros:

```kotlin
// Class with no explicit constructors
class Person {
    // No primary or secondary constructors declared
}

fun main() {
    // Creates an instance of the Person class 
    // using the implicit primary constructor
    val person = Person()
}
```

A visibilidade desse construtor primário implícito é pública, o que significa que ele pode ser acessado de qualquer lugar.
Se você não quiser que sua classe tenha um construtor público, declare um construtor primário vazio com visibilidade diferente da padrão:

```kotlin
class Person private constructor() { /*...*/ }
```

> Na JVM, se todos os parâmetros do construtor primário tiverem valores padrão, o compilador fornece implicitamente
> um construtor sem parâmetros que usa esses valores padrão.
>
> Isso facilita o uso do Kotlin com bibliotecas como [Jackson](https://github.com/FasterXML/jackson)
> ou [Spring Data JPA](https://spring.io/projects/spring-data-jpa), que criam instâncias de classes por meio de
> construtores sem parâmetros.
>
> No exemplo a seguir, o Kotlin fornece implicitamente um construtor sem parâmetros `Person()` que usa o valor padrão `""`:
>
> ```kotlin
> class Person(val personName: String = "")
> ```
>
{style="note"}

## Herança {id="inheritance"}

A herança de classes no Kotlin permite criar uma nova classe (classe derivada) a partir de uma classe existente (classe base),
herdando suas propriedades e funções enquanto adiciona ou modifica comportamentos.

Para informações detalhadas sobre hierarquias de herança e como usar a palavra-chave `open`, consulte a seção [Herança](inheritance.md).

## Classes abstratas {id="abstract-classes"}

No Kotlin, classes abstratas são classes que não podem ser instanciadas diretamente. Elas são projetadas para serem herdadas por outras
classes que definem o comportamento real. Esse comportamento é chamado de _implementação_.

Uma classe abstrata pode declarar propriedades e funções abstratas, que devem ser implementadas
pelas subclasses.

Classes abstratas também podem ter construtores.
Esses construtores inicializam propriedades da classe e impõem parâmetros obrigatórios às subclasses.
Declare uma classe abstrata usando a palavra-chave `abstract`:

```kotlin
abstract class Person(val name: String, val age: Int)
```

Uma classe abstrata pode ter membros abstratos e não abstratos (propriedades e funções).
Para declarar um membro como abstrato, você deve usar explicitamente a palavra-chave `abstract`.

Você não precisa anotar classes ou funções abstratas com a palavra-chave `open`,
porque elas são implicitamente herdáveis por padrão.
Para mais detalhes sobre a palavra-chave `open`, consulte [Herança](inheritance.md#open-keyword).

Membros abstratos não têm uma implementação
na classe abstrata.
Você define a implementação em uma subclasse ou classe herdeira com uma função ou propriedade `override`:

```kotlin
// Abstract class with a primary constructor that declares name and age
abstract class Person(
    val name: String,
    val age: Int
) {
    // Abstract member 
    // Doesn't provide implementation,
    // and it must be implemented by subclasses
    abstract fun introduce()

    // Non-abstract member (has an implementation)
    fun greet() {
        println("Hello, my name is $name.")
    }
}

// Subclass that provides an implementation for the abstract member
class Student(
    name: String,
    age: Int,
    val school: String
) : Person(name, age) {
    override fun introduce() {
        println("I am $name, $age years old, and I study at $school.")
    }
}

fun main() {
    // Creates an instance of the Student class
    val student = Student("Alice", 20, "Engineering University")
    
    // Calls the non-abstract member
    student.greet()
    // Hello, my name is Alice.
    
    // Calls the overridden abstract member
    student.introduce()
    // I am Alice, 20 years old, and I study at Engineering University.
}
```
{kotlin-runnable="true" id="abstract-class"}

## Companion objects

No Kotlin, cada classe pode ter um [companion object](object-declarations.md#companion-objects).
Companion objects são um tipo de declaração de objeto
que permite acessar seus membros usando o nome da classe, sem criar uma instância da classe.

Suponha que você precise escrever uma função que possa ser chamada sem criar uma instância de uma classe, mas que ainda esteja logicamente
ligada à classe (como uma função de fábrica). Nesse caso, você pode declarar a função dentro de uma [declaração de companion object](object-declarations.md) na classe:

```kotlin
// Class with a primary constructor that declares the name property
class Person(
    val name: String
) {
    // Class body with a companion object
    companion object {
        fun createAnonymous() = Person("Anonymous")
    }
}

fun main() {
    // Calls the function without creating an instance of the class
    val anonymous = Person.createAnonymous()
    println(anonymous.name)
    // Anonymous
}
```
{kotlin-runnable="true" id="class-with-companion-object"}

Se você declarar um companion object dentro da sua classe,
pode acessar os membros dele usando apenas o nome da classe como qualificador.

Para mais informações, consulte [Companion objects](object-declarations.md#companion-objects).

<!-- ia-translate: true -->
