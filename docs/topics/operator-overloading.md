[//]: # (title: Sobrecarga de operadores)

O Kotlin permite fornecer implementações personalizadas para o conjunto predefinido de operadores de tipos. Esses operadores têm
representação simbólica (como `+` ou `*`) e precedência predefinidas. Para implementar um operador, forneça uma [função membro](functions.md#member-functions)
ou uma [extension function](extensions.md) com um nome específico para o tipo correspondente. Esse tipo se torna o tipo do lado esquerdo
em operações binárias e o tipo do argumento em operações unárias.

Para sobrecarregar um operador, marque a função correspondente com o modificador `operator`:

```kotlin
interface IndexedContainer {
    operator fun get(index: Int)
}
```
Ao [sobrescrever](inheritance.md#overriding-methods) suas sobrecargas de operadores, você pode omitir `operator`:

```kotlin
class OrdersList: IndexedContainer {
    override fun get(index: Int) { /*...*/ }   
}
```

## Operações unárias {id="unary-operations"}

### Operadores unários prefixados {id="unary-prefix-operators"}

| Expressão  | Traduzido para   |
|------------|------------------|
| `+a`       | `a.unaryPlus()`  |
| `-a`       | `a.unaryMinus()` |
| `!a`       | `a.not()`        |

Esta tabela significa que, quando o compilador processa, por exemplo, uma expressão `+a`, ele executa os seguintes passos:

* Determina o tipo de `a`, seja ele `T`.
* Procura uma função `unaryPlus()` com o modificador `operator` e sem parâmetros para o receiver `T`, ou seja, uma função membro
ou uma extension function.
* Se a função estiver ausente ou for ambígua, é um erro de compilação.
* Se a função estiver presente e o tipo de retorno for `R`, a expressão `+a` tem o tipo `R`.

> Essas operações, assim como todas as outras, são otimizadas para [tipos básicos](types-overview.md) e não introduzem
> overhead de chamadas de função para eles.
>
{style="note"}

Como exemplo, veja como você pode sobrecarregar o operador de menos unário:

```kotlin
data class Point(val x: Int, val y: Int)

operator fun Point.unaryMinus() = Point(-x, -y)

val point = Point(10, 20)

fun main() {
   println(-point)  // prints "Point(x=-10, y=-20)"
}
```
{kotlin-runnable="true"}

### Incrementos e decrementos {id="increments-and-decrements"}

| Expressão  | Traduzido para        |
|------------|-----------------------|
| `a++`      | `a.inc()` + veja abaixo |
| `a--`      | `a.dec()` + veja abaixo |

As funções `inc()` e `dec()` devem retornar um valor, que será atribuído à variável sobre a qual a operação `++` ou `--` foi usada. Elas não devem
modificar o objeto sobre o qual `inc` ou `dec` foi invocado.

O compilador executa os seguintes passos para resolver um operador na forma *pós-fixada*, por exemplo `a++`:

* Determina o tipo de `a`, seja ele `T`.
* Procura uma função `inc()` com o modificador `operator` e sem parâmetros, aplicável ao receiver do tipo `T`.
* Verifica se o tipo de retorno da função é um subtipo de `T`.

O efeito do cálculo da expressão é:

* Armazena o valor inicial de `a` em um armazenamento temporário `a0`.
* Atribui o resultado de `a0.inc()` a `a`.
* Retorna `a0` como resultado da expressão.

Para `a--`, os passos são completamente análogos.

Para as formas *pré-fixadas* `++a` e `--a`, a resolução funciona da mesma forma, e o efeito é:

* Atribui o resultado de `a.inc()` a `a`.
* Retorna o novo valor de `a` como resultado da expressão.

## Operações binárias {id="binary-operations"}

### Operadores aritméticos {id="arithmetic-operators"}

| Expressão  | Traduzido para    |
|------------|-------------------|
| `a + b`    | `a.plus(b)`       |
| `a - b`    | `a.minus(b)`      |
| `a * b`    | `a.times(b)`      |
| `a / b`    | `a.div(b)`        |
| `a % b`    | `a.rem(b)`        |
| `a..b`     | `a.rangeTo(b)`    |
| `a..<b`    | `a.rangeUntil(b)` |

Para as operações desta tabela, o compilador apenas resolve a expressão na coluna *Traduzido para*.

Abaixo está um exemplo da classe `Counter`, que começa em um valor dado e pode ser incrementada usando o operador `+` sobrecarregado:

```kotlin
data class Counter(val dayIndex: Int) {
    operator fun plus(increment: Int): Counter {
        return Counter(dayIndex + increment)
    }
}
```

### Operador in {id="in-operator"}

| Expressão  | Traduzido para   |
|------------|------------------|
| `a in b`   | `b.contains(a)`  |
| `a !in b`  | `!b.contains(a)` |

Para `in` e `!in` o procedimento é o mesmo, mas a ordem dos argumentos é invertida.

### Operador de acesso indexado {id="indexed-access-operator"}

| Expressão               | Traduzido para            |
|-------------------------|---------------------------|
| `a[i]`                  | `a.get(i)`                |
| `a[i, j]`               | `a.get(i, j)`             |
| `a[i_1, ...,  i_n]`     | `a.get(i_1, ...,  i_n)`   |
| `a[i] = b`              | `a.set(i, b)`             |
| `a[i, j] = b`           | `a.set(i, j, b)`          |
| `a[i_1, ...,  i_n] = b` | `a.set(i_1, ..., i_n, b)` |

Colchetes são traduzidos em chamadas a `get` e `set` com o número apropriado de argumentos.

### Operador invoke {id="invoke-operator"}

| Expressão           | Traduzido para             |
|---------------------|----------------------------|
| `a()`               | `a.invoke()`               |
| `a(i)`              | `a.invoke(i)`              |
| `a(i, j)`           | `a.invoke(i, j)`           |
| `a(i_1, ...,  i_n)` | `a.invoke(i_1, ...,  i_n)` |

Parênteses são traduzidos em chamadas a `invoke` com o número apropriado de argumentos.

### Atribuições aumentadas {id="augmented-assignments"}

| Expressão  | Traduzido para     |
|------------|--------------------|
| `a += b`   | `a.plusAssign(b)`  |
| `a -= b`   | `a.minusAssign(b)` |
| `a *= b`   | `a.timesAssign(b)` |
| `a /= b`   | `a.divAssign(b)`   |
| `a %= b`   | `a.remAssign(b)`   |

Para as operações de atribuição, por exemplo `a += b`, o compilador executa os seguintes passos:

* Se a função da coluna da direita estiver disponível:
  * Se a função binária correspondente (ou seja, `plus()` para `plusAssign()`) também estiver disponível, `a` for uma variável mutável e o tipo de retorno de `plus` for um subtipo do tipo de `a`, reporta um erro (ambiguidade).
  * Garanta que o tipo de retorno seja `Unit` e reporte um erro caso contrário.
  * Gera código para `a.plusAssign(b)`.
* Caso contrário, tenta gerar código para `a = a + b` (isso inclui uma verificação de tipo: o tipo de `a + b` deve ser um subtipo de `a`).

> Atribuições *NÃO* são expressões em Kotlin.
>
{style="note"}

### Operadores de igualdade e desigualdade {id="equality-and-inequality-operators"}

| Expressão  | Traduzido para                    |
|------------|-----------------------------------|
| `a == b`   | `a?.equals(b) ?: (b === null)`    |
| `a != b`   | `!(a?.equals(b) ?: (b === null))` |

Esses operadores funcionam apenas com a função [`equals(other: Any?): Boolean`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-any/equals.html),
que você pode sobrescrever para fornecer uma implementação personalizada de verificação de igualdade.
Qualquer outra função com o mesmo nome (como `equals(other: Foo)`) é ignorada.

O Kotlin chama `.equals()` quando nenhum dos operandos é comparado diretamente com `null` na expressão `==` e a comparação não é entre dois tipos de ponto flutuante.
Caso contrário, o Kotlin usa `===` para comparações diretas com `null` e compara valores de ponto flutuante não nulos pelo valor numérico.

> `===` e `!==` (verificações de identidade) não são sobrecarregáveis, então não existem convenções para eles.
>
{style="note"}

### Operadores de comparação {id="comparison-operators"}

| Expressão  | Traduzido para        |
|------------|-----------------------|
| `a > b`    | `a.compareTo(b) > 0`  |
| `a < b`    | `a.compareTo(b) < 0`  |
| `a >= b`   | `a.compareTo(b) >= 0` |
| `a <= b`   | `a.compareTo(b) <= 0` |

Todas as comparações são traduzidas em chamadas a `compareTo`, que deve retornar `Int`.

### Operadores de delegação de propriedades {id="property-delegation-operators"}

As funções de operador `provideDelegate`, `getValue` e `setValue` são descritas
em [Propriedades delegadas](delegated-properties.md).

## Chamadas infixas para funções nomeadas {id="infix-calls-for-named-functions"}

Você pode simular operações infixas personalizadas usando [chamadas de funções infixas](functions.md#infix-notation).

<!-- ia-translate: true -->
