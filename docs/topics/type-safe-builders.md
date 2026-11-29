[//]: # (title: Builders com segurança de tipos)

Ao usar funções com nomes bem escolhidos como builders, em combinação com [expressões lambda com receiver](lambdas.md#function-literals-with-receiver),
é possível criar builders com segurança de tipos e tipagem estática em Kotlin.

Builders com segurança de tipos permitem criar DSLs (domain-specific languages, ou linguagens específicas de domínio) baseadas em Kotlin,
adequadas para construir estruturas de dados hierárquicas complexas de forma semideclarativa. Exemplos de casos de uso para esses builders são:

* Gerar markup com código Kotlin, como [HTML](https://github.com/Kotlin/kotlinx.html) ou XML
* Configurar rotas para um servidor web: [Ktor](https://ktor.io/docs/routing.html)

Considere o código a seguir:

```kotlin
package html

fun main() {
    //sampleStart
    val result = html {
        head {
            title { +"HTML encoding with Kotlin" }
        }
        body {
            h1 { +"HTML encoding with Kotlin" }
            p {
                +"this format can be used as an"
                +"alternative markup to HTML"
            }

            // An element with attributes and text content
            a(href = "http://kotlinlang.org") { +"Kotlin" }

            // Mixed content
            p {
                +"This is some"
                b { +"mixed" }
                +"text. For more see the"
                a(href = "http://kotlinlang.org") {
                    +"Kotlin"
                }
                +"project"
            }
            p {
                +"some text"
                ul {
                    for (i in 1..5)
                        li { +"${i}*2 = ${i*2}" }
                }
            }
        }
    }
    //sampleEnd
    println(result)
}

interface Element {
    fun render(builder: StringBuilder, indent: String)
}

class TextElement(val text: String) : Element {
    override fun render(builder: StringBuilder, indent: String) {
        builder.append("$indent$text\n")
    }
}

@DslMarker
annotation class HtmlTagMarker

@HtmlTagMarker
abstract class Tag(val name: String) : Element {
    val children = arrayListOf<Element>()
    val attributes = hashMapOf<String, String>()

    protected fun <T : Element> initTag(tag: T, init: T.() -> Unit): T {
        tag.init()
        children.add(tag)
        return tag
    }

    override fun render(builder: StringBuilder, indent: String) {
        builder.append("$indent<$name${renderAttributes()}>\n")
        for (c in children) {
            c.render(builder, indent + "  ")
        }
        builder.append("$indent</$name>\n")
    }

    private fun renderAttributes(): String {
        val builder = StringBuilder()
        for ((attr, value) in attributes) {
            builder.append(" $attr=\"$value\"")
        }
        return builder.toString()
    }

    override fun toString(): String {
        val builder = StringBuilder()
        render(builder, "")
        return builder.toString()
    }
}

abstract class TagWithText(name: String) : Tag(name) {
    operator fun String.unaryPlus() {
        children.add(TextElement(this))
    }
}
class HTML() : TagWithText("html") {
    fun head(init: Head.() -> Unit) = initTag(Head(), init)
    fun body(init: Body.() -> Unit) = initTag(Body(), init)
}


class Head() : TagWithText("head") {
    fun title(init: Title.() -> Unit) = initTag(Title(), init)
}

class Title() : TagWithText("title")

abstract class BodyTag(name: String) : TagWithText(name) {
    fun b(init: B.() -> Unit) = initTag(B(), init)
    fun p(init: P.() -> Unit) = initTag(P(), init)
    fun h1(init: H1.() -> Unit) = initTag(H1(), init)
    fun ul(init: UL.() -> Unit) = initTag(UL(), init)
    fun a(href: String, init: A.() -> Unit) {
        val a = initTag(A(), init)
        a.href = href
    }
}

class Body() : BodyTag("body")
class UL() : BodyTag("ul") {
    fun li(init: LI.() -> Unit) = initTag(LI(), init)
}

class B() : BodyTag("b")
class LI() : BodyTag("li")
class P() : BodyTag("p")
class H1() : BodyTag("h1")

class A : BodyTag("a") {
    var href: String
        get() = attributes["href"]!!
        set(value) {
            attributes["href"] = value
        }
}

fun html(init: HTML.() -> Unit): HTML {
    val html = HTML()
    html.init()
    return html
}
```
{kotlin-runnable="true" id="kotlin-type-safe-builders"}

```
<html>
  <head>
    <title>
      HTML encoding with Kotlin
    </title>
  </head>
  <body>
    <h1>
      HTML encoding with Kotlin
    </h1>
    <p>
      this format can be used as an
      alternative markup to HTML
    </p>
    <a href="http://kotlinlang.org">
      Kotlin
    </a>
    <p>
      This is some
      <b>
        mixed
      </b>
      text. For more see the
      <a href="http://kotlinlang.org">
        Kotlin
      </a>
      project
    </p>
    <p>
      some text
      <ul>
        <li>
          1*2 = 2
        </li>
        <li>
          2*2 = 4
        </li>
        <li>
          3*2 = 6
        </li>
        <li>
          4*2 = 8
        </li>
        <li>
          5*2 = 10
        </li>
      </ul>
    </p>
  </body>
</html>
```
{collapsible="true" collapsed-title="Exemplo de saída"}

## Como funciona {id="how-it-works"}

Suponha que você precise implementar um builder com segurança de tipos em Kotlin.
Antes de tudo, defina o modelo que você quer construir. Nesse caso, você precisa modelar as tags HTML.
Isso é feito facilmente com um conjunto de classes.
Por exemplo, `HTML` é uma classe que descreve a tag `<html>`, definindo filhos como `<head>` e `<body>`.
(Veja a declaração dela [abaixo](#full-definition-of-the-com-example-html-package).)

Agora, vamos relembrar por que você consegue escrever algo assim no código:

```kotlin
html {
 // ...
}
```

`html` é, na verdade, uma chamada de função que recebe uma [expressão lambda](lambdas.md) como argumento.
Essa função é definida da seguinte forma:

```kotlin
fun html(init: HTML.() -> Unit): HTML {
    val html = HTML()
    html.init()
    return html
}
```

Essa função recebe um parâmetro chamado `init`, que é ele próprio uma função.
O tipo dessa função é `HTML.() -> Unit`, que é um *tipo de função com receiver*.
Isso significa que você precisa passar para a função uma instância do tipo `HTML` (o *receiver*),
e você pode chamar os membros dessa instância dentro da função.

O receiver pode ser acessado pela palavra-chave `this`:

```kotlin
html {
    this.head { ... }
    this.body { ... }
}
```

(`head` e `body` são funções membro de `HTML`.)

Agora, o `this` pode ser omitido, como de costume, e você já tem algo que se parece muito com um builder:

```kotlin
html {
    head { ... }
    body { ... }
}
```

Então, o que essa chamada faz? Vamos olhar o corpo da função `html`, definida acima.
Ela cria uma nova instância de `HTML`, depois a inicializa chamando a função passada como argumento
(neste exemplo, isso se resume a chamar `head` e `body` na instância de `HTML`) e, por fim, retorna essa instância.
Exatamente o que um builder deveria fazer.

As funções `head` e `body` da classe `HTML` são definidas de forma semelhante a `html`.
A única diferença é que elas adicionam as instâncias criadas à coleção `children` da instância `HTML` que as contém:

```kotlin
fun head(init: Head.() -> Unit): Head {
    val head = Head()
    head.init()
    children.add(head)
    return head
}

fun body(init: Body.() -> Unit): Body {
    val body = Body()
    body.init()
    children.add(body)
    return body
}
```

Na prática, essas duas funções fazem exatamente a mesma coisa, então você pode ter uma versão genérica, `initTag`:

```kotlin
protected fun <T : Element> initTag(tag: T, init: T.() -> Unit): T {
    tag.init()
    children.add(tag)
    return tag
}
```

Agora, suas funções ficam bem simples:

```kotlin
fun head(init: Head.() -> Unit) = initTag(Head(), init)

fun body(init: Body.() -> Unit) = initTag(Body(), init)
```

E você pode usá-las para construir as tags `<head>` e `<body>`.

Outro ponto a discutir aqui é como você adiciona texto ao corpo das tags. No exemplo acima, você escreve algo como:

```kotlin
html {
    head {
        title {+"XML encoding with Kotlin"}
    }
    // ...
}
```

Basicamente, você apenas coloca uma string dentro do corpo da tag, mas há esse pequeno `+` na frente dela,
então trata-se de uma chamada que invoca a operação de prefixo `unaryPlus()`.
Essa operação é definida por uma extension function `unaryPlus()`, que é membro da classe abstrata `TagWithText`
(pai de `Title`):

```kotlin
operator fun String.unaryPlus() {
    children.add(TextElement(this))
}
```

Portanto, o que o prefixo `+` faz aqui é envolver uma string em uma instância de `TextElement` e adicioná-la à coleção `children`,
para que ela se torne uma parte de fato da árvore de tags.

Tudo isso é definido em um pacote `com.example.html`, importado no topo do exemplo de builder acima.
Na última seção, você pode ler a definição completa desse pacote.

## Controle de escopo: @DslMarker {id="scope-control-dslmarker"}

Ao usar DSLs, você pode ter esbarrado no problema de que funções demais podem ser chamadas no contexto.
Dentro de uma lambda, você pode chamar métodos de qualquer [receiver implícito](lambdas.md#function-literals-with-receiver) disponível e, por isso, obter um resultado inconsistente,
como a tag `head` dentro de outra `head`: 

```kotlin
html {
    head {
        head {} // should be forbidden
    }
    // ...
}
```

Neste exemplo, apenas os membros do receiver implícito mais próximo, `this@head`, devem estar disponíveis; `head()` é um membro do
receiver externo `this@html`, então chamá-lo deve ser ilegal.

Para resolver esse problema, existe um mecanismo especial para controlar o escopo do receiver.

Para que o compilador comece a controlar os escopos, basta anotar os tipos de todos os receivers usados na DSL com
a mesma anotação de marcador.
Por exemplo, para builders de HTML, você declara uma anotação `@HtmlTagMarker`:

```kotlin
@DslMarker
@Target(AnnotationTarget.CLASS)
annotation class HtmlTagMarker
```

Uma classe de anotação é chamada de marcador de DSL se for anotada com `@DslMarker`.

A anotação `@Target` restringe os lugares onde `@HtmlTagMarker` pode ser aplicada.
Marcadores de DSL afetam o controle de escopo somente quando aplicados a:

* Declarações de tipo (`CLASS`): classes ou interfaces usadas como receivers de DSL.
* Usos de tipo (`TYPE`): tipos de receiver em assinaturas de tipos de função.
* Aliases de tipo (`TYPEALIAS`): aliases de tipo que se expandem para tipos de receiver de DSL.

Aplicar um marcador de DSL a outros alvos (como funções ou propriedades) não tem efeito no controle de escopo.

> Para mais detalhes sobre como o marcador de DSL funciona, veja o [documento KEEP](https://github.com/Kotlin/KEEP/blob/main/notes/0005-dsl-marker.md) correspondente.
>
{style="note"}

Na nossa DSL, todas as classes de tag estendem a mesma superclasse `Tag`.
Basta anotar somente a superclasse com `@HtmlTagMarker`, e a partir daí o compilador Kotlin trata todas as
classes herdadas como anotadas:

```kotlin
@HtmlTagMarker
abstract class Tag(val name: String) { ... }
```

Você não precisa anotar as classes `HTML` ou `Head` com `@HtmlTagMarker`, porque a superclasse delas já está anotada:

```kotlin
class HTML() : Tag("html") { ... }

class Head() : Tag("head") { ... }
```

Depois de adicionar essa anotação, o compilador Kotlin sabe quais receivers implícitos fazem parte da mesma DSL e permite chamar apenas os membros dos receivers mais próximos: 

```kotlin
html {
    head {
        head { } // error: a member of outer receiver
    }
    // ...
}
```

Observe que ainda é possível chamar os membros do receiver externo, mas, para isso, você precisa especificar esse receiver explicitamente:

```kotlin
html {
    head {
        this@html.head { } // possible
    }
    // ...
}
```

Você também pode aplicar a anotação `@DslMarker` diretamente a [tipos de função](lambdas.md#function-types).
Para isso, é preciso incluir `AnnotationTarget.TYPE` nos alvos da anotação:

```kotlin
@DslMarker
@Target(AnnotationTarget.CLASS, AnnotationTarget.TYPE)
annotation class HtmlTagMarker
```

Como resultado, a anotação `@DslMarker` pode ser aplicada a tipos de função, mais comumente a lambdas com receivers. Por exemplo:

```kotlin
fun html(init: @HtmlTagMarker HTML.() -> Unit): HTML { ... }

fun HTML.head(init: @HtmlTagMarker Head.() -> Unit): Head { ... }

fun Head.title(init: @HtmlTagMarker Title.() -> Unit): Title { ... }
```

Ao chamar essas funções, a anotação `@DslMarker` restringe o acesso aos receivers externos no corpo de uma lambda marcada com ela, a menos que você os especifique explicitamente:

```kotlin
html {
    head {
        title {
            // Access to title, head or other functions of outer receivers is restricted here.
        }
    }
}
```

Dentro de uma lambda, somente os membros e as extensões do receiver mais próximo ficam acessíveis, o que evita interações não intencionais entre escopos aninhados.

Quando um membro de um receiver implícito e uma declaração de um [context parameter](context-parameters.md) estão no mesmo escopo com o mesmo nome,
o compilador emite um aviso, porque o receiver implícito é sombreado (ocultado) pelo context parameter.
Para resolver isso, use o qualificador `this` para chamar o receiver explicitamente, ou use `contextOf<T>()` para chamar a declaração de contexto:

```kotlin
interface HtmlTag {
    fun setAttribute(name: String, value: String)
}

// Declares a top-level function with the same name,
// which is available through a context parameter
context(tag: HtmlTag)
fun setAttribute(name: String, value: String) { tag.setAttribute(name, value) }

fun test(head: HtmlTag, extraInfo: HtmlTag) {
    with(head) {
        // Introduces a context value of the same type in an inner scope
        context(extraInfo) {
            // Reports a warning:
            // Uses an implicit receiver shadowed by a context parameter
            setAttribute("user", "1234")

            // Calls the receiver's member explicitly
            this.setAttribute("user", "1234")

            // Calls the context declaration explicitly
            contextOf<HtmlTag>().setAttribute("user", "1234")
        }
    }
}
```

### Definição completa do pacote com.example.html {id="full-definition-of-the-com-example-html-package"}

Assim é definido o pacote `com.example.html` (somente os elementos usados no exemplo acima).
Ele constrói uma árvore HTML e faz uso intenso de [extension functions](extensions.md) e
[expressões lambda com receiver](lambdas.md#function-literals-with-receiver).

```kotlin
package com.example.html

interface Element {
    fun render(builder: StringBuilder, indent: String)
}

class TextElement(val text: String) : Element {
    override fun render(builder: StringBuilder, indent: String) {
        builder.append("$indent$text\n")
    }
}

@DslMarker
@Target(AnnotationTarget.CLASS, AnnotationTarget.TYPE)
annotation class HtmlTagMarker

@HtmlTagMarker
abstract class Tag(val name: String) : Element {
    val children = arrayListOf<Element>()
    val attributes = hashMapOf<String, String>()

    protected fun <T : Element> initTag(tag: T, init: T.() -> Unit): T {
        tag.init()
        children.add(tag)
        return tag
    }

    override fun render(builder: StringBuilder, indent: String) {
        builder.append("$indent<$name${renderAttributes()}>\n")
        for (c in children) {
            c.render(builder, indent + "  ")
        }
        builder.append("$indent</$name>\n")
    }

    private fun renderAttributes(): String {
        val builder = StringBuilder()
        for ((attr, value) in attributes) {
            builder.append(" $attr=\"$value\"")
        }
        return builder.toString()
    }

    override fun toString(): String {
        val builder = StringBuilder()
        render(builder, "")
        return builder.toString()
    }
}

abstract class TagWithText(name: String) : Tag(name) {
    operator fun String.unaryPlus() {
        children.add(TextElement(this))
    }
}

class HTML : TagWithText("html") {
    fun head(init: Head.() -> Unit) = initTag(Head(), init)

    fun body(init: Body.() -> Unit) = initTag(Body(), init)
}

class Head : TagWithText("head") {
    fun title(init: Title.() -> Unit) = initTag(Title(), init)
}

class Title : TagWithText("title")

abstract class BodyTag(name: String) : TagWithText(name) {
    fun b(init: B.() -> Unit) = initTag(B(), init)
    fun p(init: P.() -> Unit) = initTag(P(), init)
    fun h1(init: H1.() -> Unit) = initTag(H1(), init)
    fun a(href: String, init: A.() -> Unit) {
        val a = initTag(A(), init)
        a.href = href
    }
}

class Body : BodyTag("body")
class B : BodyTag("b")
class P : BodyTag("p")
class H1 : BodyTag("h1")

class A : BodyTag("a") {
    var href: String
        get() = attributes["href"]!!
        set(value) {
            attributes["href"] = value
        }
}

fun html(init: HTML.() -> Unit): HTML {
    val html = HTML()
    html.init()
    return html
}
```

<!-- ia-translate: true -->
