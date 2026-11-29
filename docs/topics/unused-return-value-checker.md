[//]: # (title: Verificador de valores de retorno não utilizados)

<primary-label ref="experimental-general"/>

> Este recurso está previsto para ser estabilizado e melhorado em versões futuras do Kotlin.
> Agradecemos seu feedback no nosso rastreador de issues [YouTrack](https://youtrack.jetbrains.com/issue/KT-12719).
> 
> Para mais informações, consulte a [proposta KEEP](https://github.com/Kotlin/KEEP/blob/main/proposals/KEEP-0412-unused-return-value-checker.md) relacionada.
>
{style="note"}

O verificador de valores de retorno não utilizados permite detectar _resultados ignorados_.
São valores retornados por expressões que produzem algo diferente de
`Unit`, `Nothing` ou `Nothing?` e que não são:

* Armazenados em uma variável ou propriedade.
* Retornados ou lançados.
* Passados como argumento para outra função.
* Usados como receptor em uma chamada ou chamada segura.
* Verificados em uma condição como `if`, `when` ou `while`.
* Usados como a última instrução de um lambda.

O verificador não reporta resultados ignorados em operações de incremento como `++` e `--`,
nem em atalhos booleanos em que o lado direito encerra a função atual, por exemplo, `condition || return`.

Você pode usar o verificador de valores de retorno não utilizados para capturar bugs em que uma chamada de função produz um resultado significativo, mas o resultado é descartado silenciosamente.
Isso ajuda a evitar comportamentos inesperados e facilita a localização desses problemas.

Veja um exemplo em que uma string é criada, mas nunca usada, então o verificador a reporta como resultado ignorado:

```kotlin
fun formatGreeting(name: String): String {
    if (name.isBlank()) return "Hello, anonymous user!"
    if (!name.contains(' ')) {
        // The checker reports a warning that this result is ignored:
        // "Unused return value of 'plus'."
        "Hello, " + name.replaceFirstChar(Char::titlecase) + "!"
    }
    val (first, last) = name.split(' ')
    return "Hello, $first! Or should I call you Dr. $last?"
}
```

## Configurar o verificador de valores de retorno não utilizados {id="configure-the-unused-return-value-checker"}

Você pode controlar como o compilador reporta resultados ignorados com a opção de compilador `-Xreturn-value-checker`.

Ela tem os seguintes modos:

* `disable` desativa o verificador de valores de retorno não utilizados (padrão).
* `check` ativa o verificador e reporta avisos para resultados ignorados de [funções marcadas](#mark-functions-to-check-ignored-results).
* `full` ativa o verificador, trata todas as funções do seu projeto como [marcadas](#mark-functions-to-check-ignored-results) e reporta avisos para resultados ignorados.

> Todas as funções marcadas são propagadas como tal, e os resultados ignorados são reportados se o verificador estiver ativado em projetos que usam seu código como dependência.
> 
{style="note"}

Para usar o verificador de valores de retorno não utilizados no seu projeto, adicione a opção de compilador ao arquivo de configuração do build:

<tabs>
<tab id="kotlin" title="Gradle">

```kotlin
// build.gradle(.kts)
kotlin {
    compilerOptions {
        freeCompilerArgs.add("-Xreturn-value-checker=check")
    }
}
```
</tab>

<tab id="maven" title="Maven">

```xml
<!-- pom.xml -->
<plugin>
    <groupId>org.jetbrains.kotlin</groupId>
    ..
    <configuration>
        <args>
            <arg>-Xreturn-value-checker=check</arg>
        </args>
    </configuration>
</plugin>
```

</tab>
</tabs>

## Marcar funções para verificar resultados ignorados {id="mark-functions-to-check-ignored-results"}

Quando você define [a opção de compilador `-Xreturn-value-checker`](#configure-the-unused-return-value-checker) como `check`,
o verificador reporta resultados ignorados apenas de expressões marcadas, como a maioria das funções da biblioteca padrão do Kotlin.

Para marcar o seu próprio código,
use a anotação [`@MustUseReturnValues`](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-must-use-return-values/).
Você pode aplicá-la a um arquivo, classe ou função, dependendo do escopo que deseja que o verificador cubra.

Por exemplo, você pode marcar um arquivo inteiro:

```kotlin
// Marks all functions and classes in this file so the checker reports unused return values
@file:MustUseReturnValues

package my.project

fun someFunction(): String
```

Ou uma classe específica:

```kotlin
// Marks all functions in this class so the checker reports unused return values
@MustUseReturnValues
class Greeter {
    fun greet(name: String): String = "Hello, $name"
}

fun someFunction(): Int = ...
```

> Você pode aplicar o verificador a todo o projeto definindo a opção de compilador `-Xreturn-value-checker` como `full`.
> Com essa opção, você não precisa anotar seu código com `@MustUseReturnValues`.
>
{style="note"}

## Suprimir relatórios de resultados ignorados {id="suppress-reports-for-ignored-results"}

Você pode suprimir relatórios em funções específicas anotando-as com [`@IgnorableReturnValue`](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-ignorable-return-value/).
Anote funções em que ignorar o resultado é comum e esperado, como `MutableList.add`:

```kotlin
@IgnorableReturnValue
fun <T> MutableList<T>.addAndIgnoreResult(element: T): Boolean {
    return add(element)
}
```

Você pode suprimir um aviso sem anotar a própria função.
Para isso, atribua o resultado a uma variável especial sem nome, com a sintaxe de sublinhado (`_`):

```kotlin
// Non-ignorable function
fun computeValue(): Int = 42

fun main() {

    // Reports a warning: result is ignored
    computeValue()

    // Suppresses the warning only at this call site with a special unused variable
    val _ = computeValue()
}
```

### Resultados ignorados em sobrescritas de funções {id="ignored-results-in-function-overrides"}

Quando você sobrescreve uma função, a sobrescrita herda as regras de relatório definidas pelas anotações na declaração base.
Isso também vale quando a declaração base faz parte da biblioteca padrão do Kotlin ou de outras dependências de biblioteca, então o verificador reporta resultados ignorados em sobrescritas de funções como `Any.hashCode()`.

Além disso, você não pode sobrescrever uma função marcada com `@IgnorableReturnValue` por outra função que [exige que o valor de retorno seja usado](#mark-functions-to-check-ignored-results).
No entanto, você pode marcar uma sobrescrita com `@IgnorableReturnValue` em uma classe ou interface anotada com `@MustUseReturnValues` quando o resultado puder ser ignorado com segurança:

```kotlin
@MustUseReturnValues
interface Greeter {
    fun greet(name: String): String
}

object SilentGreeter : Greeter {
    @IgnorableReturnValue
    override fun greet(name: String): String = ""
}

fun check(g: Greeter) {
    // Reports a warning: unused return value
    g.greet("John")

    // No warning
    SilentGreeter.greet("John")
}
```

## Verificar resultados não utilizados em funções de ordem superior {id="check-for-unused-results-in-higher-order-functions"}

Algumas funções de ordem superior, como a função de escopo `let`, retornam o resultado de um lambda.
Para verificar resultados de lambda não utilizados em funções de ordem superior, adicione o contrato `returnsResultOf()` [Experimental](components-stability.md#stability-levels-explained) ao contrato da função.

> Os contratos do Kotlin são Experimental. Para aderir, adicione a anotação `@OptIn(ExperimentalContracts::class)` ao declarar uma função com contrato.
>
{style="warning"}

Veja um exemplo:

```kotlin
import kotlin.contracts.ExperimentalContracts
import kotlin.contracts.contract

@OptIn(ExperimentalContracts::class)
inline fun <T, R> T.customLet(block: (T) -> R): R {
    contract {
        returnsResultOf(block)
    }
    return block(this)
}
```

Você pode então usar uma função com esse contrato, como `.customLet()`, para verificar se o resultado do lambda é usado:

```kotlin
fun handleNullablePackageName(packageName: String?, builder: StringBuilder) {
    // The checker doesn't report a warning because the return value of append() can be ignored
    packageName?.customLet { builder.append(it) }

    // The checker reports a warning because the returned string is unused
    packageName?.customLet { "kotlin.$it" }
}
```

> O contrato `returnsResultOf()` exige uma opção de compilador separada para ser habilitado.
> Lembre-se de que usá-lo produz binários de pré-lançamento que versões do compilador do Kotlin anteriores à 2.4.0 não conseguem ler.
>
{style="warning"}

Para habilitar no seu projeto, adicione a seguinte opção de compilador ao arquivo de build:

<tabs group="build-system">
<tab title="Gradle" group-key="gradle">

```kotlin
// build.gradle(.kts)
kotlin {
    compilerOptions {
        freeCompilerArgs.add("-Xallow-returns-result-of")
    }
}
```

</tab> 
<tab title="Maven" group-key="maven">

```xml
<!-- pom.xml -->
<build>
    <plugins>
        <plugin>
            <groupId>org.jetbrains.kotlin</groupId>
            <artifactId>kotlin-maven-plugin</artifactId>
            <configuration>
                <args>
                    <arg>-Xallow-returns-result-of</arg>
                </args>
            </configuration>
        </plugin>
    </plugins>
</build>
```
</tab> 
</tabs>

## Interoperabilidade com anotações do Java {id="interoperability-with-java-annotations"}

Algumas bibliotecas Java usam mecanismos semelhantes com anotações diferentes.
O verificador de valores de retorno não utilizados trata as seguintes anotações como equivalentes a usar `@MustUseReturnValues`:

* [`com.google.errorprone.annotations.CheckReturnValue`](https://errorprone.info/api/latest/com/google/errorprone/annotations/CheckReturnValue.html)
* [`edu.umd.cs.findbugs.annotations.CheckReturnValue`](https://findbugs.sourceforge.net/api/edu/umd/cs/findbugs/annotations/CheckReturnValue.html)
* [`org.jetbrains.annotations.CheckReturnValue`](https://javadoc.io/doc/org.jetbrains/annotations/latest/org/jetbrains/annotations/CheckReturnValue.html)
* [`org.springframework.lang.CheckReturnValue`](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/lang/CheckReturnValue.html)
* [`org.jooq.CheckReturnValue`](https://www.jooq.org/javadoc/latest/org.jooq/org/jooq/CheckReturnValue.html)

Ele também trata [`com.google.errorprone.annotations.CanIgnoreReturnValue`](https://errorprone.info/api/latest/com/google/errorprone/annotations/CanIgnoreReturnValue.html) como equivalente a usar `@IgnorableReturnValue`.

<!-- ia-translate: true -->
