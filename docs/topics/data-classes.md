[//]: # (title: Data classes)

As data classes no Kotlin são usadas principalmente para armazenar dados. Para cada data class, o compilador gera automaticamente
funções membro adicionais que permitem imprimir uma instância em uma saída legível, comparar instâncias, copiar instâncias e muito mais.
Data classes são marcadas com `data`:

```kotlin
data class User(val name: String, val age: Int)
```

O compilador deriva automaticamente os seguintes membros a partir de todas as propriedades declaradas no construtor primário:

* O par `equals()`/`hashCode()`.
* `toString()` no formato `"User(name=John, age=42)"`.
* [Funções `componentN()`](destructuring-declarations.md) correspondentes às propriedades, na ordem em que foram declaradas.
* [Função `copy()`](#copying).

Para garantir a consistência e um comportamento significativo do código gerado, data classes precisam atender aos seguintes requisitos:

* O construtor primário deve ter pelo menos um parâmetro.
* Todos os parâmetros do construtor primário devem ser marcados como `val` ou `var`.
* Data classes não podem ser abstract, open, sealed ou inner.

Além disso, a geração dos membros de data classes segue estas regras em relação à herança desses membros:

* Se houver implementações explícitas de `equals()`, `hashCode()` ou `toString()` no corpo da data class, ou
  implementações `final` em uma superclasse, então essas funções não são geradas, e as
  implementações existentes são usadas.
* Se um supertipo tiver funções `componentN()` que sejam `open` e retornem tipos compatíveis, as
  funções correspondentes são geradas para a data class e sobrescrevem as do supertipo. Se as funções do
  supertipo não puderem ser sobrescritas por causa de assinaturas incompatíveis ou por serem `final`, um erro é reportado.
* Fornecer implementações explícitas para as funções `componentN()` e `copy()` não é permitido.

Data classes podem estender outras classes (veja [Sealed classes](sealed-classes.md) para exemplos).

> Na JVM, se a classe gerada precisar ter um construtor sem parâmetros, valores padrão para as propriedades devem ser
> especificados (veja [Construtores](classes.md#constructors-and-initializer-blocks)):
>
> ```kotlin
> data class User(val name: String = "", val age: Int = 0)
> ```
>
{style="note"}

## Propriedades declaradas no corpo da classe {id="properties-declared-in-the-class-body"}

O compilador usa apenas as propriedades definidas dentro do construtor primário para as funções geradas automaticamente.
Para excluir uma propriedade das implementações geradas, declare-a dentro do corpo da classe:

```kotlin
data class Person(val name: String) {
    var age: Int = 0
}
```

No exemplo abaixo, apenas a propriedade `name` é usada por padrão nas implementações de `toString()`, `equals()`, `hashCode()`
e `copy()`, e há apenas uma função de componente, `component1()`.
A propriedade `age` é declarada no corpo da classe e fica de fora.
Por isso, dois objetos `Person` com o mesmo `name`, mas com valores de `age` diferentes, são considerados iguais, já que `equals()`
avalia apenas as propriedades do construtor primário:

```kotlin
data class Person(val name: String) {
    var age: Int = 0
}
fun main() {
//sampleStart
    val person1 = Person("John")
    val person2 = Person("John")
    person1.age = 10
    person2.age = 20

    println("person1 == person2: ${person1 == person2}")
    // person1 == person2: true
  
    println("person1 with age ${person1.age}: ${person1}")
    // person1 with age 10: Person(name=John)
  
    println("person2 with age ${person2.age}: ${person2}")
    // person2 with age 20: Person(name=John)
//sampleEnd
}
```
{kotlin-runnable="true"}

## Copiando {id="copying"}

Use a função `copy()` para copiar um objeto, permitindo alterar _algumas_ de suas propriedades enquanto mantém o restante inalterado.
A implementação dessa função para a classe `User` acima seria a seguinte:

```kotlin
fun copy(name: String = this.name, age: Int = this.age) = User(name, age)
```

Então você pode escrever o seguinte:

```kotlin
val jack = User(name = "Jack", age = 1)
val olderJack = jack.copy(age = 2)
```

A função `copy()` cria uma cópia _rasa_ da instância. Em outras palavras, ela não copia os componentes recursivamente.
Como resultado, as referências a outros objetos são compartilhadas.

Por exemplo, se uma propriedade contiver uma lista mutável, as alterações feitas pelo valor "original" também ficam visíveis na cópia,
e as alterações feitas na cópia ficam visíveis no original:

```kotlin
data class Employee(val name: String, val roles: MutableList<String>)

fun main() {
    val original = Employee("Jamie", mutableListOf("developer"))
    val duplicate = original.copy()

    duplicate.roles.add("team lead")

    println(original) 
    // Employee(name=Jamie, roles=[developer, team lead])
    println(duplicate) 
    // Employee(name=Jamie, roles=[developer, team lead])
}
```
{kotlin-runnable="true"}

Como você pode ver, modificar `duplicate.roles` também altera `original.roles`, porque as duas propriedades compartilham a mesma referência de lista.

## Data classes e declarações de desestruturação {id="data-classes-and-destructuring-declarations"}

_Funções de componente_ geradas para data classes permitem usá-las em [declarações de desestruturação](destructuring-declarations.md):

```kotlin
val jane = User("Jane", 35)
val (name, age) = jane
println("$name, $age years of age") 
// Jane, 35 years of age
```

## Data classes da biblioteca padrão {id="standard-data-classes"}

A biblioteca padrão fornece as classes `Pair` e `Triple`. Na maioria dos casos, porém, data classes com nomes são uma escolha de design melhor,
porque tornam o código mais fácil de ler ao fornecer nomes significativos para as propriedades.

<!-- ia-translate: true -->
