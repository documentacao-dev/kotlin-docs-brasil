[//]: # (title: Context parameters)

> Os context parameters substituem um recurso experimental mais antigo chamado [context receivers](whatsnew1620.md#prototype-of-context-receivers-for-kotlin-jvm).
> Você encontra as principais diferenças no [documento de design dos context parameters](https://github.com/Kotlin/KEEP/blob/master/proposals/context-parameters.md#summary-of-changes-from-the-previous-proposal).
> Para migrar de context receivers para context
> parameters, você pode usar o suporte assistido no IntelliJ IDEA, como descrito no
> [post do blog](https://blog.jetbrains.com/kotlin/2025/04/update-on-context-parameters/) relacionado.
>
{style="tip"}

Context parameters permitem que funções e propriedades declarem dependências que ficam disponíveis de forma implícita no
contexto ao redor.

Com context parameters, você não precisa passar manualmente valores, como serviços ou dependências, que são compartilhados e raramente mudam entre conjuntos de chamadas de função.

Para declarar context parameters para propriedades e funções, use a palavra-chave `context`
seguida de uma lista de parâmetros, com cada parâmetro declarado como `name: Type`. Veja um exemplo com uma dependência da interface `UserService`:

```kotlin
// UserService defines the dependency required in context 
interface UserService {
    fun log(message: String)
    fun findUserById(id: Int): String
}

// Declares a function with a context parameter
context(users: UserService)
fun outputMessage(message: String) {
    // Uses log from the context
    users.log("Log: $message")
}

// Declares a property with a context parameter
context(users: UserService)
val firstUser: String
    // Uses findUserById from the context    
    get() = users.findUserById(1)

fun main() {
    val users = object : UserService {
        override fun log(message: String) {
            println(message)
        }

        override fun findUserById(id: Int): String {
            return "User $id"
        }
    }

    context(users) {
        outputMessage("Looking up the first user")
        println(firstUser)
        // User 1
    }
}
```
{kotlin-runnable="true" kotlin-min-compiler-version="2.4"}

Você pode usar `_` como nome de context parameter quando não precisar se referir ao parâmetro diretamente. Um context parameter anônimo ainda pode satisfazer
os context parameters exigidos pelas funções chamadas, mas você não consegue acessá-lo pelo nome. Para acessar o valor explicitamente, use `contextOf<T>()`:

```kotlin
// Uses "_" as context parameter name
context(_: UserService)
fun logWelcome() {
    // The anonymous parameter satisfies the UserService context parameter
    // required by outputMessage()
    outputMessage("Welcome!")

    // Retrieves the UserService value explicitly
    contextOf<UserService>().log("Hi!")
}
```

## Resolução de context parameters {id="context-parameters-resolution"}

O Kotlin resolve os context parameters no ponto de chamada, procurando valores de contexto compatíveis no escopo atual. O Kotlin faz a correspondência pelo tipo.
Se houver vários valores compatíveis no mesmo nível de escopo, o compilador reporta uma ambiguidade:

```kotlin
// UserService defines the dependency required in context
interface UserService {
    fun log(message: String)
}

// Declares a function with a context parameter
context(users: UserService)
fun outputMessage(message: String) {
    users.log("Log: $message")
}

fun main() {
    // Implements UserService 
    val serviceA = object : UserService {
        override fun log(message: String) = println("A: $message")
    }

    // Implements UserService
    val serviceB = object : UserService {
        override fun log(message: String) = println("B: $message")
    }

    // Both serviceA and serviceB match the expected UserService type at the call site
    context(serviceA, serviceB) {
        // This results in an ambiguity error
        outputMessage("This will not compile")
    }
}
```

### Passar argumentos de contexto explicitamente {id="pass-context-arguments-explicitly"}
<primary-label ref="experimental-opt-in"/>

Quando sobrecargas diferem apenas pelos context parameters, uma chamada pode se tornar ambígua se houver vários valores de contexto compatíveis disponíveis.

Para resolver a ambiguidade, passe um argumento de contexto explícito no ponto de chamada:

```kotlin
class EmailSender
class SmsSender

context(emailSender: EmailSender)
fun sendNotification() {
    println("Sent email notification")
}

context(smsSender: SmsSender)
fun sendNotification() {
    println("Sent SMS notification")
}

context(defaultEmailSender: EmailSender, defaultSmsSender: SmsSender)
fun notifyUser() {
    // Selects the overload with the EmailSender context parameter
    sendNotification(emailSender = defaultEmailSender)

    // Selects the overload with the SmsSender context parameter
    sendNotification(smsSender = defaultSmsSender)
}
```

Você também pode usar argumentos de contexto explícitos para reduzir o aninhamento em algumas chamadas de função:

* Para uma única chamada, use argumentos de contexto explícitos para tornar a chamada mais fácil de ler.
* Se várias chamadas usarem os mesmos argumentos de contexto, use a função `context()`.

Este recurso é [Experimental](components-stability.md#stability-levels-explained). Para habilitá-lo, adicione a seguinte opção de compilador ao arquivo de build:

<tabs group="build-system">
<tab title="Gradle" group-key="gradle">

```kotlin
kotlin {
    compilerOptions {
        freeCompilerArgs.add("-Xexplicit-context-arguments")
    }
}
```

</tab>
<tab title="Maven" group-key="maven">

```xml
<build>
    <plugins>
        <plugin>
            <groupId>org.jetbrains.kotlin</groupId>
            <artifactId>kotlin-maven-plugin</artifactId>
            <configuration>
                <args>
                    <arg>-Xexplicit-context-arguments</arg>
                </args>
            </configuration>
        </plugin>
    </plugins>
</build>
```

</tab>
</tabs>

## Restrições {id="restrictions"}

Os context parameters estão em constante evolução, e algumas das restrições atuais incluem:

* Construtores não podem declarar context parameters.
* Propriedades com context parameters não podem ter backing fields nem inicializadores.
* Propriedades com context parameters não podem usar delegação.

Apesar dessas restrições, os context parameters simplificam o gerenciamento de dependências por meio de uma injeção de dependências simplificada,
um design de DSL aprimorado e operações com escopo definido.

<!-- ia-translate: true -->
