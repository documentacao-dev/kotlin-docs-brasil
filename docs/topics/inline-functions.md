[//]: # (title: Funções inline)

Usar [funções de ordem superior](lambdas.md) impõe certas penalidades em tempo de execução: cada função é um objeto, e ela captura
um closure. Um closure é um escopo de variáveis que podem ser acessadas no corpo da função.
Alocações de memória (tanto para objetos de função quanto para classes) e chamadas virtuais introduzem overhead em tempo de execução.

Mas, em muitos casos, esse tipo de overhead pode ser eliminado ao fazer inlining das expressões lambda.
As funções mostradas abaixo são bons exemplos dessa situação. A função `lock()` poderia ser facilmente incorporada nos pontos de chamada.
Considere o caso a seguir:

```kotlin
lock(l) { foo() }
```

Em vez de criar um objeto de função para o parâmetro e gerar uma chamada, o compilador poderia emitir o seguinte código:

```kotlin
l.lock()
try {
    foo()
} finally {
    l.unlock()
}
```

Para que o compilador faça isso, marque a função `lock()` com o modificador `inline`:

```kotlin
inline fun <T> lock(lock: Lock, body: () -> T): T { ... }
```

O modificador `inline` afeta tanto a própria função quanto as lambdas passadas a ela: todas elas serão incorporadas
no ponto de chamada.

O inlining pode fazer o código gerado crescer. No entanto, se você fizer isso de forma razoável (evitando fazer inlining de funções grandes),
compensa em desempenho, especialmente em pontos de chamada "megamórficos" dentro de loops.

## noinline

Se você não quiser que todas as lambdas passadas a uma função inline sejam incorporadas, marque alguns dos parâmetros
da função com o modificador `noinline`:

```kotlin
inline fun foo(inlined: () -> Unit, noinline notInlined: () -> Unit) { ... }
```

Lambdas inlináveis só podem ser chamadas dentro de funções inline ou passadas como argumentos inlináveis. Já as lambdas `noinline`
podem ser manipuladas de qualquer forma que você quiser, inclusive sendo armazenadas em campos ou passadas adiante.

> Se uma função inline não tiver parâmetros de função inlináveis e nenhum
> [parâmetro de tipo reified](#reified-type-parameters), o compilador emitirá um aviso, já que é muito improvável que fazer inlining
> dessas funções traga benefícios (você pode usar a anotação `@Suppress("NOTHING_TO_INLINE")` para suprimir o aviso
> se tiver certeza de que o inlining é necessário).
>
{style="note"}

## Expressões de salto não locais {id="non-local-jump-expressions"}

### Retornos {id="returns"}

Em Kotlin, você só pode usar um `return` normal, sem qualificador, para sair de uma função nomeada ou de uma função anônima.
Para sair de uma lambda, use um [rótulo](returns.md#return-to-labels). Um `return` simples é proibido
dentro de uma lambda, porque uma lambda não pode fazer a função que a envolve dar `return`:

```kotlin
fun ordinaryFunction(block: () -> Unit) {
    println("hi!")
}
//sampleStart
fun foo() {
    ordinaryFunction {
        return // ERROR: cannot make `foo` return here
    }
}
//sampleEnd
fun main() {
    foo()
}
```
{kotlin-runnable="true" validate="false"}

Mas, se a função para a qual a lambda é passada for inline, o return também pode ser incorporado. Por isso, ele é permitido:

```kotlin
inline fun inlined(block: () -> Unit) {
    println("hi!")
}
//sampleStart
fun foo() {
    inlined {
        return // OK: the lambda is inlined
    }
}
//sampleEnd
fun main() {
    foo()
}
```
{kotlin-runnable="true"}

Esses retornos (localizados em uma lambda, mas que saem da função que os envolve) são chamados de *retornos não locais*. Esse tipo de
construção costuma ocorrer em loops, que funções inline frequentemente envolvem:

```kotlin
fun hasZeros(ints: List<Int>): Boolean {
    ints.forEach {
        if (it == 0) return true // returns from hasZeros
    }
    return false
}
```

Observe que algumas funções inline podem chamar as lambdas passadas a elas como parâmetros não diretamente do corpo da função,
mas de outro contexto de execução, como um objeto local ou uma função aninhada. Nesses casos, o fluxo de controle não local
também não é permitido nas lambdas. Para indicar que o parâmetro lambda da função inline não pode usar retornos não locais,
marque o parâmetro lambda com o modificador `crossinline`:

```kotlin
inline fun f(crossinline body: () -> Unit) {
    val f = object: Runnable {
        override fun run() = body()
    }
    // ...
}
```

### Break e continue {id="break-and-continue"}

Assim como o `return` não local, você pode aplicar as [expressões de salto](returns.md) `break` e `continue` em lambdas passadas
como argumentos para uma função inline que envolve um loop:

```kotlin
fun processList(elements: List<Int>): Boolean {
    for (element in elements) {
        val variable = element.nullableMethod() ?: run {
            log.warning("Element is null or invalid, continuing...")
            continue
        }
        if (variable == 0) return true
    }
    return false
}
```

## Parâmetros de tipo reified {id="reified-type-parameters"}

Às vezes, você precisa acessar um tipo passado como parâmetro:

```kotlin
fun <T> TreeNode.findParentOfType(clazz: Class<T>): T? {
    var p = parent
    while (p != null && !clazz.isInstance(p)) {
        p = p.parent
    }
    @Suppress("UNCHECKED_CAST")
    return p as T?
}
```

Aqui, você percorre uma árvore subindo pelos pais e usa reflexão para verificar se um nó tem determinado tipo.
Está tudo certo, mas o ponto de chamada não é muito bonito:

```kotlin
treeNode.findParentOfType(MyTreeNode::class.java)
```

Uma solução melhor seria simplesmente passar um tipo para essa função. Você pode chamá-la assim:

```kotlin
treeNode.findParentOfType<MyTreeNode>()
```

Para isso, funções inline oferecem suporte a *parâmetros de tipo reified*, então você pode escrever algo como isto:

```kotlin
inline fun <reified T> TreeNode.findParentOfType(): T? {
    var p = parent
    while (p != null && p !is T) {
        p = p.parent
    }
    return p as T?
}
```

O código acima marca o parâmetro de tipo com o modificador `reified` para torná-lo acessível dentro da função,
quase como se fosse uma classe normal. Como a função é incorporada, não é necessária reflexão, e operadores comuns como `!is`
e `as` ficam disponíveis para uso. Além disso, você pode chamar a função como mostrado acima: `myTree.findParentOfType<MyTreeNodeType>()`.

Embora a reflexão possa não ser necessária em muitos casos, você ainda pode usá-la com um parâmetro de tipo reified:

```kotlin
inline fun <reified T> membersOf() = T::class.members

fun main(s: Array<String>) {
    println(membersOf<StringBuilder>().joinToString("\n"))
}
```

Funções normais (não marcadas como inline) não podem ter parâmetros reified.
Um tipo que não tem representação em tempo de execução (por exemplo, um parâmetro de tipo não reified ou um tipo fictício como
`Nothing`) não pode ser usado como argumento de um parâmetro de tipo reified.

## Propriedades inline {id="inline-properties"}

O modificador `inline` pode ser usado nos acessores de propriedades que não têm [backing fields](properties.md#backing-fields).
Você pode anotar acessores de propriedade individualmente:

```kotlin
val foo: Foo
    inline get() = Foo()

var bar: Bar
    get() = ...
    inline set(v) { ... }
```

Você também pode anotar a propriedade inteira, o que marca os dois acessores como `inline`:

```kotlin
inline var bar: Bar
    get() = ...
    set(v) { ... }
```

No ponto de chamada, os acessores inline são incorporados como funções inline comuns.

## Restrições para funções inline da API pública {id="restrictions-for-public-api-inline-functions"}

Quando uma função inline é `public` ou `protected`, mas não faz parte de uma declaração `private` ou `internal`,
ela é considerada parte da API pública de um [módulo](visibility-modifiers.md#modules). Ela pode ser chamada em outros módulos e é
incorporada nesses pontos de chamada também.

Isso impõe certos riscos de incompatibilidade binária causados por mudanças no módulo que declara a função inline,
caso o módulo chamador não seja recompilado após a mudança.

Para eliminar o risco de que essa incompatibilidade seja introduzida por uma mudança em uma API *não* pública do módulo, funções inline
da API pública não podem usar, em seus corpos, declarações que não fazem parte da API pública, ou seja, declarações `private` e `internal`
e suas partes.

Uma declaração `internal` pode ser anotada com `@PublishedApi`, o que permite seu uso em funções inline da API pública.
Quando uma função inline `internal` é marcada com `@PublishedApi`, seu corpo também é verificado, como se fosse público.

<!-- ia-translate: true -->
