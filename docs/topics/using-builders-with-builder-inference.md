[//]: # (title: Usando builders com inferência de tipo de builder)

O Kotlin oferece suporte à _inferência de tipo de builder_ (ou builder inference), que pode ser útil ao trabalhar com
builders genéricos. Ela ajuda o compilador a inferir os argumentos de tipo de uma chamada de builder com base nas informações de tipo
sobre outras chamadas dentro do argumento lambda.

Considere este exemplo de uso de [`buildMap()`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/build-map.html):

```kotlin
fun addEntryToMap(baseMap: Map<String, Number>, additionalEntry: Pair<String, Int>?) {
   val myMap = buildMap {
       putAll(baseMap)
       if (additionalEntry != null) {
           put(additionalEntry.first, additionalEntry.second)
       }
   }
}
```

Aqui não há informação de tipo suficiente para inferir os argumentos de tipo da forma tradicional, mas a builder inference consegue
analisar as chamadas dentro do argumento lambda. Com base nas informações de tipo das chamadas `putAll()` e `put()`,
o compilador consegue inferir automaticamente os argumentos de tipo da chamada `buildMap()` como `String` e `Number`.
A builder inference permite omitir os argumentos de tipo ao usar builders genéricos.

## Escrevendo seus próprios builders {id="writing-your-own-builders"}

### Requisitos para habilitar a builder inference {id="requirements-for-enabling-builder-inference"}

> Antes do Kotlin 1.7.0, habilitar a builder inference para uma função builder exigia a opção de compilador `-Xenable-builder-inference`.
> Na versão 1.7.0, a opção passou a ser habilitada por padrão.
>
{style="note"}

Para que a builder inference funcione com o seu próprio builder, garanta que a declaração dele tenha um parâmetro lambda de builder
de um tipo de função com receiver. Também há dois requisitos para o tipo do receiver:

1. Ele deve usar os argumentos de tipo que a builder inference deve inferir. Por exemplo:
   ```kotlin
   fun <V> buildList(builder: MutableList<V>.() -> Unit) { ... }
   ```
   
   > Observe que passar o tipo do parâmetro de tipo diretamente, como em `fun <T> myBuilder(builder: T.() -> Unit)`, ainda não é permitido.
   > 
   {style="note"}

2. Ele deve fornecer membros públicos ou extensões que contenham os parâmetros de tipo correspondentes na assinatura. 
   Por exemplo:
   ```kotlin
   class ItemHolder<T> {
       private val items = mutableListOf<T>()

       fun addItem(x: T) {
           items.add(x)
       }
 
       fun getLastItem(): T? = items.lastOrNull()
   }
   
   fun <T> ItemHolder<T>.addAllItems(xs: List<T>) {
       xs.forEach { addItem(it) }
   }

   fun <T> itemHolderBuilder(builder: ItemHolder<T>.() -> Unit): ItemHolder<T> = 
       ItemHolder<T>().apply(builder)

   fun test(s: String) {
       val itemHolder1 = itemHolderBuilder { // Type of itemHolder1 is ItemHolder<String>
           addItem(s)
       }
       val itemHolder2 = itemHolderBuilder { // Type of itemHolder2 is ItemHolder<String>
           addAllItems(listOf(s)) 
       }
       val itemHolder3 = itemHolderBuilder { // Type of itemHolder3 is ItemHolder<String?>
           val lastItem: String? = getLastItem()
           // ...
       }
   }
   ```

### Recursos disponíveis {id="supported-features"}

A builder inference funciona com:
* Inferência de vários argumentos de tipo
  ```kotlin
  fun <K, V> myBuilder(builder: MutableMap<K, V>.() -> Unit): Map<K, V> { ... }
  ```
* Inferência de argumentos de tipo de várias lambdas de builder em uma mesma chamada, incluindo as interdependentes
  ```kotlin
  fun <K, V> myBuilder(
      listBuilder: MutableList<V>.() -> Unit,
      mapBuilder: MutableMap<K, V>.() -> Unit
  ): Pair<List<V>, Map<K, V>> =
      mutableListOf<V>().apply(listBuilder) to mutableMapOf<K, V>().apply(mapBuilder)
  
  fun main() {
      val result = myBuilder(
          { add(1) },
          { put("key", 2) }
      )
      // result has Pair<List<Int>, Map<String, Int>> type
  }
  ```
* Inferência de argumentos de tipo cujos parâmetros de tipo são tipos de parâmetro ou de retorno da lambda
  ```kotlin
  fun <K, V> myBuilder1(
      mapBuilder: MutableMap<K, V>.() -> K
  ): Map<K, V> = mutableMapOf<K, V>().apply { mapBuilder() }
  
  fun <K, V> myBuilder2(
      mapBuilder: MutableMap<K, V>.(K) -> Unit
  ): Map<K, V> = mutableMapOf<K, V>().apply { mapBuilder(2 as K) }
  
  fun main() {
      // result1 has the Map<Long, String> type inferred
      val result1 = myBuilder1 {
          put(1L, "value")
          2
      }
      val result2 = myBuilder2 {
          put(1, "value 1")
          // You can use `it` as "postponed type variable" type
          // See the details in the section below
          put(it, "value 2")
      }
  }
  ```

## Como a builder inference funciona {id="how-builder-inference-works"}

### Variáveis de tipo adiadas {id="postponed-type-variables"}

A builder inference funciona em termos de _variáveis de tipo adiadas_, que aparecem dentro da lambda do builder durante
a análise de builder inference. Uma variável de tipo adiada é o tipo de um argumento de tipo que está em processo de inferência.
O compilador a usa para coletar informações de tipo sobre o argumento de tipo.

Considere o exemplo com [`buildList()`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/build-list.html):

```kotlin
val result = buildList {
    val x = get(0)
}
```

Aqui, `x` tem o tipo de uma variável de tipo adiada: a chamada `get()` retorna um valor do tipo `E`, mas o próprio `E` ainda não
está fixado. Nesse momento, o tipo concreto de `E` é desconhecido.

Quando um valor de uma variável de tipo adiada passa a ser associado a um tipo concreto, a builder inference coleta essa informação
para inferir o tipo resultante do argumento de tipo correspondente ao final da análise. Por exemplo:

```kotlin
val result = buildList {
    val x = get(0)
    val y: String = x
} // result has the List<String> type inferred
```

Depois que a variável de tipo adiada é atribuída a uma variável do tipo `String`, a builder inference obtém a informação
de que `x` é um subtipo de `String`. Essa atribuição é a última instrução da lambda do builder, então a análise
de builder inference termina com o resultado da inferência do argumento de tipo `E` como `String`.

Observe que você sempre pode chamar as funções `equals()`, `hashCode()` e `toString()` com uma variável de tipo adiada como
receiver.

### Contribuindo para os resultados da builder inference {id="contributing-to-builder-inference-results"}

A builder inference pode coletar diferentes tipos de informação de tipo que contribuem para o resultado da análise.
Ela considera:
* Chamar métodos no receiver de uma lambda que usam o tipo do parâmetro de tipo
  ```kotlin
  val result = buildList {
      // Type argument is inferred into String based on the passed "value" argument
      add("value")
  } // result has the List<String> type inferred
  ```
* Especificar o tipo esperado para chamadas que retornam o tipo do parâmetro de tipo
  ```kotlin
  val result = buildList {
      // Type argument is inferred into Float based on the expected type
      val x: Float = get(0)
  } // result has the List<Float> type
  ```
  ```kotlin
  class Foo<T> {
      val items = mutableListOf<T>()
  }

  fun <K> myBuilder(builder: Foo<K>.() -> Unit): Foo<K> = Foo<K>().apply(builder)

  fun main() {
      val result = myBuilder {
          val x: List<CharSequence> = items
          // ...
      } // result has the Foo<CharSequence> type
  }
  ```
* Passar os tipos de variáveis de tipo adiadas para métodos que esperam tipos concretos
  ```kotlin
  fun takeMyLong(x: Long) { ... }

  fun String.isMoreThan3() = length > 3

  fun takeListOfStrings(x: List<String>) { ... }

  fun main() {
      val result1 = buildList {
          val x = get(0)
          takeMyLong(x)
      } // result1 has the List<Long> type

      val result2 = buildList {
          val x = get(0)
          val isLong = x.isMoreThan3()
      // ...
      } // result2 has the List<String> type
  
      val result3 = buildList {
          takeListOfStrings(this)
      } // result3 has the List<String> type
  }
  ```
* Obter uma referência de callable para um membro do receiver da lambda
  ```kotlin
  fun main() {
      val result = buildList {
          val x: KFunction1<Int, Float> = ::get
      } // result has the List<Float> type
  }
  ```
  ```kotlin
  fun takeFunction(x: KFunction1<Int, Float>) { ... }

  fun main() {
      val result = buildList {
          takeFunction(::get)
      } // result has the List<Float> type
  }
  ```

No fim da análise, a builder inference considera todas as informações de tipo coletadas e tenta uni-las
no tipo resultante. Veja o exemplo.

```kotlin
val result = buildList { // Inferring postponed type variable E
    // Considering E is Number or a subtype of Number
    val n: Number? = getOrNull(0)
    // Considering E is Int or a supertype of Int
    add(1)
    // E gets inferred into Int
} // result has the List<Int> type
```

O tipo resultante é o tipo mais específico que corresponde às informações de tipo coletadas durante a análise.
Se as informações de tipo fornecidas forem contraditórias e não puderem ser unidas, o compilador reporta um erro.

Observe que o compilador Kotlin usa a builder inference somente se a inferência de tipo comum não conseguir inferir um argumento de tipo.
Isso significa que você pode fornecer informações de tipo fora da lambda do builder, e aí a análise
de builder inference não é necessária. Considere o exemplo:

```kotlin
fun someMap() = mutableMapOf<CharSequence, String>()

fun <E> MutableMap<E, String>.f(x: MutableMap<E, String>) { ... }

fun main() {
    val x: Map<in String, String> = buildMap {
        put("", "")
        f(someMap()) // Type mismatch (required String, found CharSequence)
    }
}
```

Aqui aparece uma incompatibilidade de tipos porque o tipo esperado do mapa é especificado fora da lambda do builder.
O compilador analisa todas as instruções internas com o tipo de receiver fixo `Map<in String, String>`.

<!-- ia-translate: true -->
