# Calculadora

Uma calculadora simples feita com HTML, CSS e JavaScript puro. Faz as quatro operações básicas e usa a função `eval()` para calcular o resultado.

🔗 **Acesse online:** https://SEU-USUARIO.github.io/calculadora-js/

📁 **Repositório:** https://github.com/SEU-USUARIO/calculadora-js

## A atividade

> Calculadora simples usando JavaScript e a função `eval()` para avaliar expressões matemáticas. Deve realizar as operações básicas `+`, `-`, `/` e `*`.
>
> - Utilize a função `eval()` para calcular o resultado da expressão.
> - Implemente validações para garantir que a entrada do usuário seja segura e que somente expressões matemáticas possam ser avaliadas.

Como cada requisito foi atendido:

| Requisito                        | Onde está no código                                              |
|----------------------------------|------------------------------------------------------------------|
| Operações `+`, `-`, `/`, `*`     | Botões amarelos, que chamam `adicionar('+')` e os outros         |
| Usar `eval()`                    | Função `calcular()`                                              |
| Entrada segura                   | Visor `readonly` e só os botões escrevem nele (veja abaixo)      |
| Só expressões matemáticas        | Validações em `adicionar()` e `calcular()` (veja abaixo)         |

## Como usar

Abra o arquivo `index.html` no navegador (dois cliques no arquivo já funcionam). Não precisa instalar nada.

| Botão        | O que faz                          |
|--------------|------------------------------------|
| `0` a `9`    | Escreve o número no visor          |
| `+ - * /`    | Escreve a operação no visor        |
| `=`          | Calcula o resultado                |
| `C`          | Apaga tudo                         |

## Como funciona por dentro

O visor é só **texto**. A calculadora não guarda números, guarda uma frase como `"12+3*2"`. Cada botão cola mais um pedaço no fim desse texto.

Quando você aperta `=`, o `eval()` pega o texto e **roda como se fosse código JavaScript**. `eval("12+3*2")` dá `18`, e o próprio JavaScript já respeita a ordem das operações (multiplicação antes da soma).

## Validações

O `eval()` é perigoso porque roda **qualquer** código JavaScript, não só contas. Se alguém conseguisse escrever `alert("oi")` no visor, o `eval` executaria. Por isso a calculadora controla o que pode chegar até ele.

### 1. Ninguém digita no visor

```html
<input type="text" id="visor" readonly>
```

O `readonly` impede o teclado de escrever no visor. O único jeito de colocar algo lá é pelos botões, e os botões só escrevem números e `+ - * /`.

### 2. Não começa com operação

Em `adicionar()`: se o visor está vazio e você aperta uma operação, nada acontece. Isso evita contas como `*5`.

### 3. Não deixa duas operações seguidas

Também em `adicionar()`: antes de escrever uma operação, o código olha o último caractere do visor. Se ele **já é** uma operação, troca pela nova em vez de juntar.

- `7` `+` `*` → fica `7*` (e não `7+*`, que daria erro)

### 4. Não calcula conta incompleta

Em `calcular()`: o `=` não faz nada se:

- o visor está **vazio** (senão `eval("")` devolve `undefined`, e essa palavra iria parar no visor)
- a conta **termina em operação**, como `7+` (senão o `eval` dá erro)

## Estrutura

```
Calculadora/
├── index.html   # página, estilos e script, tudo num arquivo só
└── README.md
```
