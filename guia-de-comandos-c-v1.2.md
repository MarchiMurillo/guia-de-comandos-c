# Guia de Bolso — Comandos, Sintaxe e Anatomia do C

**Autor:** Murillo Marchi  
**Versão:** 1.2 — revisão pontual de acabamento  
**Origem:** Guia de comandos em C, v7.0 (07/07/2026).

Material de consulta rápida desenvolvido durante estudos de linguagem C. Reúne funções da biblioteca padrão, operadores, estruturas de controle e padrões de aplicação. Os exemplos são independentes: salvo quando incluem `main()`, devem ser inseridos no corpo de uma função, com os cabeçalhos indicados. Sintaxes genéricas e anatomias são esquemas didáticos, não código executável. Referência de linguagem: C17.

**Como consultar:** cada bloco reúne nomenclatura, cabeçalhos (quando necessários), função, vinculação, sintaxe, código limpo e anatomia. As delimitações `└───┬───┘` abrangem exatamente os componentes descritos; a marca `└┐` delimita componentes de dois caracteres e barras simples identificam componentes pontuais. Cada seta sai da marca vertical (central ou na extremidade direita de `└┐`) até sua explicação; as linhas da anatomia correspondem ao código do exemplo.

## Sumário

- [Nível 01 — Entrada e saída básica de dados](#nivel-01)
  - [1.1 — `printf()` — Saída formatada](#bloco-1-1)
  - [1.2.1 — `scanf()` — Variante A: Captura de números primitivos](#bloco-1-2-1)
  - [1.2.2 — `scanf()` — Variante B: Captura de strings isoladas](#bloco-1-2-2)
  - [1.3 — `fgets()`](#bloco-1-3)
- [Nível 02 — Manipulação de strings](#nivel-02)
  - [2.1 — `strcspn()` — Remoção da quebra de linha](#bloco-2-1)
  - [2.2 — `strcpy()`](#bloco-2-2)
  - [2.3 — `strlen()`](#bloco-2-3)
  - [2.4.1 — `strcmp()` — Variante A: Comparação simples de igualdade](#bloco-2-4-1)
  - [2.4.2 — `strcmp()` — Variante B: Múltiplas opções para a mesma ação](#bloco-2-4-2)
  - [2.4.3 — `strcmp()` — Variante C: Árvore de decisão com ações diferentes](#bloco-2-4-3)
  - [2.4.4 — `strcmp()` — Variante D: Filtro de exclusão](#bloco-2-4-4)
- [Nível 03 — Conversões numéricas e tipos](#nivel-03)
  - [3.1 — `strtof()`](#bloco-3-1)
  - [3.2 — `strtod()`](#bloco-3-2)
  - [3.3.1 — `strtol()` — Variante A: Conversão decimal direta](#bloco-3-3-1)
  - [3.3.2 — `strtol()` — Variante B: Detecção de caracteres remanescentes](#bloco-3-3-2)
  - [3.4 — Conversão explícita de tipo — Casting](#bloco-3-4)
- [Nível 04 — Estruturas de fluxo e repetição](#nivel-04)
  - [4.1 — Incremento e decremento — `++` e `--`](#bloco-4-1)
  - [4.1.2 — Atribuição simples e composta](#bloco-4-1-2)
  - [4.2 — Condicionais — `if`, `else if` e `else`](#bloco-4-2)
  - [4.3 — Seleção discreta — `switch-case`](#bloco-4-3)
  - [4.4 — Desvio de fluxo interno — `continue`](#bloco-4-4)
  - [4.5 — Repetição com pré-avaliação — `while`](#bloco-4-5)
  - [4.6 — Repetição com pós-avaliação — `do-while`](#bloco-4-6)
  - [4.7 — Validação de entradas vazias e espaços — Filtro básico](#bloco-4-7)
  - [4.8 — Validação de limites numéricos — Versão compacta](#bloco-4-8)
  - [4.9 — Captura, limpeza e validação textual](#bloco-4-9)
  - [4.10 — Validação de limites numéricos — Versão isolada](#bloco-4-10)
- [Nível 05 — Validação combinada e consolidação de dados](#nivel-05)
  - [5.1 — Validação combinada de entradas](#bloco-5-1)
  - [5.2 — Validação de números inteiros — `strtol()` + ponteiro de erro + `continue`](#bloco-5-2)
  - [5.3 — Validação de números flutuantes — `strtof()` e limite de grandeza](#bloco-5-3)
  - [5.4 — Acumuladores e relatórios condicionais](#bloco-5-4)
  - [5.5 — Formatação condicional de concordância — Singular e plural](#bloco-5-5)
- [Nível 06 — Funções e ponteiros](#nivel-06)
  - [6.1 — Protótipos, parâmetros e funções `void`](#bloco-6-1)
  - [6.2 — Chamada de função](#bloco-6-2)
  - [6.3 — Acumulação indireta via ponteiros](#bloco-6-3)

<a id="nivel-01"></a>

## Nível 01 — Entrada e saída básica de dados

<a id="bloco-1-1"></a>

### 1.1 — `printf()` — Saída formatada

**Nomenclatura:** Print Formatted (Imprimir formatado)

**Biblioteca:** `<stdio.h>`

**Função:** Montar uma mensagem na saída padrão, substituindo cada marcador de formato pelo valor correspondente.

**Vinculação:** A string de formato pode conter texto e especificadores; os argumentos, quando necessários, devem corresponder aos especificadores.

**Sintaxe:**

```text
printf(formato, ...); /* cada argumento corresponde a um especificador, quando houver */
```

**Código limpo — Preview**

```c
char txt_array[50] = "Oi";
const char *txt_ptr = "Oi";
printf("Array: %s | Ponteiro: %s\n", txt_array, txt_ptr);
```

**Anatomia detalhada — Deep Dive**

```text
printf("Array: %s | Ponteiro: %s\n", txt_array, txt_ptr);
└─┬──┘ └────────────┬─────────────┘  └───┬───┘  └──┬──┘
  │                 │                    │         └──> Alimenta o 2º %s
  │                 │                    └──> Alimenta o 1º %s
  │                 └──> Máscara de formato
  └──> Função de saída
```

**Como funciona:** a máscara é o molde da mensagem. O primeiro `%s` recebe `txt_array` e o segundo recebe `txt_ptr`. A sequência `\n` quebra a linha. Ambos os argumentos apontam para caracteres terminados em nulo. O array (vetor) possui armazenamento próprio (50 elementos, modificáveis); o ponteiro guarda um endereço e pode ser reatribuído, mas o literal apontado não pode ser alterado.

**Saída:** `Array: Oi | Ponteiro: Oi`. `printf()` retorna o número de caracteres escritos ou um valor negativo em caso de erro.

---

<a id="bloco-1-2-1"></a>

### 1.2.1 — `scanf()` — Variante A: Captura de números primitivos

**Nomenclatura:** Scan Formatted (Ler formatado)

**Biblioteca:** `<stdio.h>`

**Função:** Ler dados formatados a partir da entrada padrão e armazená-los em objetos.

**Vinculação:** O especificador deve corresponder ao tipo apontado; o operador & fornece o endereço da variável. Verificar a quantidade de atribuições realizadas.

**Sintaxe:**

```text
scanf("%especificador", &variavel);
```

**Código limpo — Preview**

```c
int num_idade = 25;
float peso = 0.0f;

if (scanf("%d", &num_idade) != 1 || getchar() != '\n') {
    puts("Idade invalida ou leitura incompleta.");
    return 1;
}

if (scanf("%f", &peso) != 1 || getchar() != '\n') {
    puts("Peso invalido ou leitura incompleta.");
    return 1;
}

printf("Idade: %d\n", num_idade);
printf("Peso: %.2f\n", peso);
```

**Anatomia detalhada — Deep Dive**

```text
if (scanf("%d", &num_idade) != 1 || getchar() != '\n') {
    └─┬─┘  └┐   │└───┬───┘  └┬─┘ └┐ └───────┬───────┘
      │     │   │    │       │    │         └──> Não terminou a linha
      │     │   │    │       │    └──> OU lógico
      │     │   │    │       └──> Atribuição falhou
      │     │   │    └──> Variável de destino
      │     │   └──> Operador de endereço
      │     └──> Converte para int
      └──> Leitura formatada

    return 1;
    └──┬───┘
       └──> Encerra main com status de falha

if (scanf("%f", &peso) != 1 || getchar() != '\n') {
           └┐   └─┬─┘  └┬─┘ └┐ └───────┬───────┘
            │     │     │    │         └──> Há sobra ou fim de entrada
            │     │     │    └──> OU
            │     │     └──> Leitura falhou
            │     └──> Endereço do float
            └──> Converte para float
```

**Como funciona:** pense na variável como uma gaveta: `&num_idade` informa onde ela está, e `%d` determina o tipo de dado a gravar. O teste `!= 1` detecta uma atribuição malsucedida. Pelo curto-circuito de `||`, `getchar()` só é chamado após uma atribuição bem-sucedida e deve encontrar a quebra de linha. Se qualquer teste falhar, a mensagem é exibida e `return 1` encerra o exemplo antes de prosseguir. Assim, `25abc` ou `25.5` não contaminam a leitura seguinte. `%f` recebe `float *`; para `double *`, use `%lf`.

**Política do exemplo:** digite um número representável por linha e pressione Enter, sem caracteres adicionais após o número (nem espaços). `scanf()` ignora espaços em branco iniciais, inclusive quebras de linha; o exemplo não tenta recuperar a entrada após falha. Se houver EOF (End of File — fim da entrada) sem uma quebra de linha final, a leitura também será rejeitada.

**Atenção:** entradas numéricas fora da faixa de representação podem causar comportamento indefinido em `scanf()`. A verificação acima não substitui a validação robusta com leitura textual limitada e conversão validada; consulte os blocos [5.1](#bloco-5-1) e [5.3](#bloco-5-3).

---

<a id="bloco-1-2-2"></a>

### 1.2.2 — `scanf()` — Variante B: Captura de strings isoladas

**Nomenclatura:** Scan Formatted (Leitura formatada)

**Biblioteca:** `<stdio.h>`

**Função:** Ler uma palavra delimitada por espaços em branco (whitespace), com limite de largura.

**Vinculação:** O array se converte em ponteiro para o primeiro char; %29s permite até 29 caracteres mais o terminador num array de 30.

**Sintaxe:**

```text
scanf("%Ns", array);  /* N = largura numerica; ex.: %29s */
```

**Código limpo — Preview**

```c
char nome_usuario[30];
if (scanf("%29s", nome_usuario) == 1) {
    printf("Nome: %s\n", nome_usuario);
}
```

**Anatomia detalhada — Deep Dive**

```text
char nome_usuario[30];
└┬─┘ └────┬─────┘ └┐
 │        │        └──> Capacidade total
 │        └──> Array de destino
 └──> Tipo dos elementos

if (scanf("%29s", nome_usuario) == 1) {
           └┬─┘   └────┬─────┘  └┬─┘
            │          │         └──> Uma atribuição
            │          └──> Endereço do 1º char
            └──> Lê até 29 bytes
```

**Como funciona:** o nome do array, nessa expressão, é convertido em ponteiro para seu primeiro elemento; não use `&nome_usuario` para `%s`. Com `%29s`, 29 bytes de conteúdo cabem no array de 30, deixando espaço para `\0`. A leitura descarta espaços em branco iniciais e para no próximo, ou quando a largura é atingida; o excedente permanece no fluxo. Para frases com espaços, use [1.3](#bloco-1-3).

---

<a id="bloco-1-3"></a>

### 1.3 — `fgets()`

**Nomenclatura:** File Get String (Ler string de um fluxo)

**Biblioteca:** `<stdio.h>`

**Função:** Capturar texto de um fluxo, inclusive espaços, lendo no máximo `n - 1` caracteres e reservando espaço para o terminador nulo em caso de sucesso.

**Vinculação:** Recebe array de destino, limite de pelo menos 2 no exemplo, compatível com sua capacidade e fluxo; verificar retorno antes de acessar os dados.

**Sintaxe:**

```text
fgets(array_destino, tamanho_limite, fluxo);
```

**Código limpo — Preview**

```c
char buffer_entrada[50];
if (fgets(buffer_entrada, 50, stdin) != NULL) {
    printf("%s", buffer_entrada);
}
```

**Anatomia detalhada — Deep Dive**

```text
if (fgets(buffer_entrada, 50, stdin) != NULL) {
    └─┬─┘ └─────┬──────┘  └┐  └─┬─┘  └──┬──┘
      │         │          │    │       └──> Leitura bem-sucedida
      │         │          │    └──> Entrada padrão
      │         │          └──> Limite (inclui o nulo)
      │         └──> Array de destino
      └──> Leitura limitada
```

**Como funciona:** o buffer (área temporária de memória) é a gaveta de destino; o limite de 50 permite guardar até 49 caracteres mais `\0`. `stdin` é a entrada padrão, geralmente o teclado, mas pode vir de um arquivo ou redirecionamento. Se a quebra de linha couber, ela será mantida; veja [2.1](#bloco-2-1) para removê-la. Um retorno nulo indica erro de leitura ou EOF sem leitura bem-sucedida. Se a linha for longa, o restante pode ficar no fluxo; veja [5.1](#bloco-5-1).

---

<a id="nivel-02"></a>

## Nível 02 — Manipulação de strings

<a id="bloco-2-1"></a>

### 2.1 — `strcspn()` — Remoção da quebra de linha

**Nomenclatura:** String Complement Span (Comprimento do prefixo complementar)

**Biblioteca:** `<string.h>`

**Função:** Obter o comprimento do prefixo que não contém nenhum caractere do conjunto rejeitado.

**Vinculação:** Com uma string terminada em nulo, strcspn(texto, "\n") retorna a posição da primeira quebra de linha (newline) ou o comprimento da string se não encontrar.

**Sintaxe:**

```text
string[strcspn(string, "\n")] = '\0';
```

**Código limpo — Preview**

```c
char texto_limpar[50] = "Oi\n";
texto_limpar[strcspn(texto_limpar, "\n")] = '\0';
```

**Anatomia detalhada — Deep Dive**

```text
texto_limpar[strcspn(texto_limpar, "\n")] = '\0';
└────┬─────┘ └──┬──┘ └────┬─────┘  └┬─┘     └┬─┘
     │          │         │         │        └──> Novo terminador
     │          │         │         └──> Conjunto rejeitado
     │          │         └──> String examinada
     │          └──> Calcula o índice
     └──> Array que será modificado
```

**Passo a passo:** em `"Oi\n"`, os índices são 0, 1 e 2; `strcspn()` devolve 2 e a atribuição escreve `\0` nessa posição. Assim a string passa a terminar antes da quebra de linha. Sem quebra de linha, o índice é o do terminador existente e nada muda. A função não altera a string por si só.

---

<a id="bloco-2-2"></a>

### 2.2 — `strcpy()`

**Nomenclatura:** String Copy (Cópia de string)

**Biblioteca:** `<string.h>`

**Função:** Copiar a string de origem para o destino, incluindo o terminador nulo.

**Vinculação:** O destino deve comportar todos os caracteres mais o terminador; os objetos não podem se sobrepor.

**Sintaxe:**

```text
strcpy(string_destino, string_origem);
```

**Código limpo — Preview**

```c
char destino[40];
char origem[] = "Texto";
strcpy(destino, origem);
```

**Anatomia detalhada — Deep Dive**

```text
strcpy(destino, origem);
└─┬──┘ └──┬──┘  └─┬──┘
  │       │       └──> Texto de origem
  │       └──> Área de destino
  └──> Copia todos os bytes da string, inclusive o nulo
```

**Como funciona:** a origem fornece o conteúdo; o destino é a área de memória que recebe a cópia. `"Texto"` ocupa 6 bytes, incluindo `\0`, e cabe nos 40 elementos de `destino`. `strcpy()` não conhece a capacidade do destino nem apaga os bytes que ficam depois do terminador; devolve um ponteiro para o destino. Com dados de tamanho variável, confira antes se `strlen(origem) < capacidade` e se as áreas não se sobrepõem.

---

<a id="bloco-2-3"></a>

### 2.3 — `strlen()`

**Nomenclatura:** String Length (Comprimento de string)

**Biblioteca:** `<string.h>`

**Função:** Calcular o número de bytes antes do terminador nulo de uma string.

**Vinculação:** Recebe string válida e retorna size_t; não conta o terminador nem indica capacidade do array.

**Sintaxe:**

```text
size_t tamanho = strlen(string_alvo);
```

**Código limpo — Preview**

```c
char frase_medir[30] = "Teste";
size_t tamanho_texto = strlen(frase_medir);
```

**Anatomia detalhada — Deep Dive**

```text
size_t tamanho_texto = strlen(frase_medir);
└─┬──┘ └─────┬─────┘   └─┬──┘ └────┬────┘
  │          │           │         └──> String medida
  │          │           └──> Conta bytes
  │          └──> Armazena a contagem
  └──> Tipo do comprimento
```

**Resultado:** 5. A função percorre a string até `\0`, sem contar esse terminador. Não confunda comprimento do texto com capacidade do array: neste exemplo, `strlen(frase_medir)` vale 5 e `sizeof frase_medir` vale 30. Em UTF-8, um caractere pode ocupar mais de um byte. Use `%zu` em `printf()` para exibir um `size_t`.

---

<a id="bloco-2-4-1"></a>

### 2.4.1 — `strcmp()` — Variante A: Comparação simples de igualdade

**Nomenclatura:** String Compare (Comparação de strings)

**Biblioteca:** `<string.h>`

**Cabeçalhos adicionais do exemplo:** `<stdio.h>`.

**Função:** Comparar duas strings lexicograficamente, byte a byte como unsigned char, até diferença ou terminador.

**Vinculação:** Retorna zero se iguais, negativo se a primeira precede a segunda e positivo caso contrário; não necessariamente -1 ou +1.

**Sintaxe:**

```text
strcmp(string_a, string_b);
```

**Código limpo — Preview**

```c
char texto_a[] = "A";
char texto_b[] = "B";
if (strcmp(texto_a, texto_b) == 0) {
    printf("Strings iguais.\n");
}
```

**Anatomia detalhada — Deep Dive**

```text
if (strcmp(texto_a, texto_b) == 0) {
    └─┬──┘ └──┬──┘  └──┬──┘  └┬─┘
      │       │        │      └──> Iguais?
      │       │        └──> Segunda string
      │       └──> Primeira string
      └──> Comparação lexical
```

**Como funciona:** `strcmp()` não devolve um booleano de igualdade: zero é o sinal de que os textos são idênticos. Como A e B diferem, a mensagem não aparece. A comparação diferencia maiúsculas e minúsculas.

---

<a id="bloco-2-4-2"></a>

### 2.4.2 — `strcmp()` — Variante B: Múltiplas opções para a mesma ação

**Nomenclatura:** String Compare (Comparação de strings)

**Biblioteca:** `<string.h>`

**Cabeçalhos adicionais do exemplo:** `<stdio.h>`.

**Função:** Validar alternativas diferentes para executar uma única ação.

**Vinculação:** Cada chamada precisa de seu próprio teste == 0; || combina as condições com curto-circuito.

**Sintaxe:**

```text
if (strcmp(str, "A") == 0 || strcmp(str, "B") == 0) { ... }
```

**Código limpo — Preview**

```c
char cupom_or[20] = "PROMO15";
if (strcmp(cupom_or, "DESCONTO15") == 0 || strcmp(cupom_or, "PROMO15") == 0) {
    float subtotal = 100.0f, desconto = subtotal * 0.15f;
    printf("Desconto: %.2f\n", desconto);
}
```

**Anatomia detalhada — Deep Dive**

```text
if (strcmp(cupom_or, "DESCONTO15") == 0 || strcmp(cupom_or, "PROMO15") == 0) {
    └────────────────┬────────────────┘ └┐ └──────────────┬───────────────┘
                     │                   │                └──> Segunda alternativa
                     │                   └──> OU lógico
                     └──> Primeira alternativa
```

**Como funciona:** são duas portas de entrada para a mesma ação. Se a primeira comparação for verdadeira, `||` nem precisa avaliar a segunda. Não se deve escrever um único `== 0` depois de juntar as chamadas.

---

<a id="bloco-2-4-3"></a>

### 2.4.3 — `strcmp()` — Variante C: Árvore de decisão com ações diferentes

**Nomenclatura:** String Compare (Comparação de strings)

**Biblioteca:** `<string.h>`

**Função:** Executar rotas exclusivas conforme o texto correspondente.

**Vinculação:** Combine comparação de igualdade com else if e else.

**Sintaxe:**

```text
if (strcmp(s, "A") == 0) { ... }
else if (strcmp(s, "B") == 0) { ... }
else { ... }
```

**Código limpo — Preview**

```c
char cupom_tree[20] = "VIP20";
float desc = 0.0f;
if (strcmp(cupom_tree, "DESCONTO10") == 0) {
    desc = 10.0f;
} else if (strcmp(cupom_tree, "VIP20") == 0) {
    desc = 20.0f;
} else {
    desc = 0.0f;
}
```

**Anatomia detalhada — Deep Dive**

```text
if (strcmp(cupom_tree, "DESCONTO10") == 0) {
│   └─────────────────┬─────────────────┘
│                     └──> Aceita primeiro cupom
└──> Primeira rota

} else if (strcmp(cupom_tree, "VIP20") == 0) {
  └──┬──┘  └──────────────┬───────────────┘
     │                    └──> Aceita segundo cupom
     └──> Só testa se a primeira falhar

} else {
  └┬─┘
   └──> Rota padrão: nenhum cupom correspondeu
```

**Como funciona:** cada texto abre uma rota diferente. Como o cupom é `VIP20`, `desc` termina em 20. A última rota só é executada se nenhuma anterior foi aceita.

---

<a id="bloco-2-4-4"></a>

### 2.4.4 — `strcmp()` — Variante D: Filtro de exclusão

**Nomenclatura:** String Compare — Not Equal (Comparação de diferença)

**Biblioteca:** `<string.h>`

**Cabeçalhos adicionais do exemplo:** `<stdio.h>`.

**Função:** Rejeitar uma string quando ela não corresponde a nenhuma opção aceita.

**Vinculação:** != 0 expressa diferença; && exige que todos os testes de exclusão sejam verdadeiros.

**Sintaxe:**

```text
if (strcmp(str, "A") != 0 && strcmp(str, "B") != 0) { ... }
```

**Código limpo — Preview**

```c
char cupom[10] = "Talvez";
if ((strcmp(cupom, "Sim") != 0) && (strcmp(cupom, "Nao") != 0)) {
    printf("Digite Sim OU Nao.\n");
}
```

**Anatomia detalhada — Deep Dive**

```text
if ((strcmp(cupom, "Sim") != 0) && (strcmp(cupom, "Nao") != 0)) {
     └───────────┬───────────┘  └┐  └───────────┬───────────┘
                 │               │              └──> Também não é Nao
                 │               └──> E lógico
                 └──> Não é Sim
```

**Como funciona:** um filtro de exclusão (gatekeeper) rejeita o texto somente quando ele é diferente de Sim E de Nao. Se uma opção for reconhecida, o bloco de erro não executa. Com `||` no lugar de `&&`, a lógica rejeitaria até essas opções válidas.

---

<a id="nivel-03"></a>

## Nível 03 — Conversões numéricas e tipos

<a id="bloco-3-1"></a>

### 3.1 — `strtof()`

**Nomenclatura:** String to Float (String para float)

**Biblioteca:** `<stdlib.h>`

**Função:** Converter o prefixo numérico de uma string em float.

**Vinculação:** O segundo argumento recebe o endereço de um ponteiro final ou NULL quando não se deseja inspecioná-lo; a conversão direta não valida toda a entrada.

**Sintaxe:**

```text
float variavel = strtof(string_origem, NULL);
```

**Código limpo — Preview**

```c
char texto_float[] = "4.50";
float preco_convertido = strtof(texto_float, NULL);
```

**Anatomia detalhada — Deep Dive**

```text
float preco_convertido = strtof(texto_float, NULL);
└─┬─┘ └──────┬───────┘   └─┬──┘ └────┬────┘  └┬─┘
  │          │             │         │        └──> Ignora a posição final
  │          │             │         └──> String de origem
  │          │             └──> Conversão textual
  │          └──> Recebe o número
  └──> Tipo do resultado
```

**Como funciona:** `"4.50"` entra como texto e sai como valor numérico `4.5f`. `NULL` informa que não precisamos saber onde a leitura parou. Para entrada do usuário, não ignore o ponteiro final, a faixa e valores especiais como NaN (Not a Number — não é um número) ou infinito (bloco [5.3](#bloco-5-3)). O separador decimal depende da localidade; na localidade C, é o ponto.

---

<a id="bloco-3-2"></a>

### 3.2 — `strtod()`

**Nomenclatura:** String to Double (String para double)

**Biblioteca:** `<stdlib.h>`

**Função:** Converter o prefixo numérico de uma string em double.

**Vinculação:** O ponteiro final e errno permitem validar a conversão; NULL ignora a posição final.

**Sintaxe:**

```text
double variavel = strtod(string_origem, NULL);
```

**Código limpo — Preview**

```c
char texto_double[] = "123.456";
double preco_double = strtod(texto_double, NULL);
```

**Anatomia detalhada — Deep Dive**

```text
double preco_double = strtod(texto_double, NULL);
└─┬──┘ └────┬─────┘   └─┬──┘ └────┬─────┘  └┬─┘
  │         │           │         │         └──> Ignora a posição final
  │         │           │         └──> String de origem
  │         │           └──> Conversão textual
  │         └──> Recebe o número
  └──> Tipo do resultado
```

**Como funciona:** é a mesma ideia de `strtof()`, mas o resultado tem tipo `double`, que oferece ao menos a precisão de `float`, sem garantir representação exata de todo decimal. Em C17 os tamanhos dos tipos dependem da implementação. Para entrada não confiável, confirme o ponteiro final e `errno`; aplique a lógica do bloco [5.3](#bloco-5-3) com `strtod()` e `double`.

---

<a id="bloco-3-3-1"></a>

### 3.3.1 — `strtol()` — Variante A: Conversão decimal direta

**Nomenclatura:** String to Long (String para long)

**Biblioteca:** `<stdlib.h>`

**Função:** Converter o prefixo inteiro de uma string em long.

**Vinculação:** A base 10 indica decimal; 0 permite autodetecção, e bases de 2 a 36 são admitidas. NULL omite o ponteiro final.

**Sintaxe:**

```text
long variavel = strtol(string_origem, NULL, base_numerica);
```

**Código limpo — Preview**

```c
char texto_long[] = "10";
long idade_long = strtol(texto_long, NULL, 10);
```

**Anatomia detalhada — Deep Dive**

```text
long idade_long = strtol(texto_long, NULL, 10);
└┬─┘ └───┬────┘   └─┬──┘ └───┬────┘  └┬─┘  └┐
 │       │          │        │        │     └──> Base decimal
 │       │          │        │        └──> Ignora a posição final
 │       │          │        └──> String de origem
 │       │          └──> Conversão textual
 │       └──> Recebe o número
 └──> Tipo inteiro do resultado
```

**Resultado:** 10. A base diz como interpretar os dígitos, não quantos caracteres ler. Com base 10, `"10abc"` também produz o prefixo 10; por isso esta variante é adequada apenas quando a origem é conhecida. Para rejeitar sobras e estouros, veja [3.3.2](#bloco-3-3-2).

---

<a id="bloco-3-3-2"></a>

### 3.3.2 — `strtol()` — Variante B: Detecção de caracteres remanescentes

**Nomenclatura:** String to Long (String para long)

**Biblioteca:** `<stdlib.h>`

**Cabeçalhos adicionais do exemplo:** `<stdio.h>`, `<errno.h>`.

**Função:** Identificar se a conversão consumiu a entrada completa e se o valor cabe em long.

**Vinculação:** O segundo argumento é char **, recebe o endereço de um char *; a função grava a posição onde a conversão parou.

**Sintaxe:**

```text
errno = 0;
long valor = strtol(string, &ponteiro_erro, 10);
if (ponteiro_erro == string || *ponteiro_erro != '\0' || errno == ERANGE) { ... }
```

**Código limpo — Preview**

```c
char opcao_suja[10] = "2a";
char *ponteiro_erro;
errno = 0;
long lopcao = strtol(opcao_suja, &ponteiro_erro, 10);
if (ponteiro_erro == opcao_suja || *ponteiro_erro != '\0' || errno == ERANGE) {
    printf("Codigo invalido. Digite um numero inteiro.\n");
} else {
    printf("%ld\n", lopcao);
}
```

**Anatomia detalhada — Deep Dive**

```text
char *ponteiro_erro;
└─┬──┘└─────┬─────┘
  │         └──> Receberá um endereço dentro da string
  └──> Tipo do ponteiro final

errno = 0;
└─┬─┘   │
  │     └──> Limpa o erro anterior
  └──> Indicador de erro

long lopcao = strtol(opcao_suja, &ponteiro_erro, 10);
└┬─┘ └─┬──┘   └─┬──┘ └───┬────┘  └─────┬──────┘  └┐
 │     │        │        │             │          └──> Base decimal
 │     │        │        │             └──> Endereço do ponteiro
 │     │        │        └──> Texto analisado
 │     │        └──> Conversão
 │     └──> Valor convertido
 └──> Tipo do resultado

if (ponteiro_erro == opcao_suja || *ponteiro_erro != '\0' || errno == ERANGE) {
    └────────────┬────────────┘ └┐ └─────────┬──────────┘ └┐ └──────┬──────┘
                 │               │           │             │        └──> Erro de faixa
                 │               │           │             └──> OU
                 │               │           └──> Sobrou texto
                 │               └──> OU
                 └──> Nenhum dígito convertido
```

**Como funciona:** em `"2a"`, o valor parcial é 2 e o ponteiro final fica sobre `a`. Se nada foi convertido, ele aponta para o início da string; se tudo foi consumido, aponta para `\0`. `errno = 0` antes da chamada ajuda a detectar `ERANGE` sem confundir um erro antigo. O ponteiro é chamado de “ponteiro de erro” didaticamente, mas ele também indica o fim de uma conversão bem-sucedida. Sinais e espaços iniciais podem ser aceitos; para exigir somente dígitos, é necessário um filtro adicional.

---

<a id="bloco-3-4"></a>

### 3.4 — Conversão explícita de tipo — Casting

**Nomenclatura:** Cast (Conversão explícita)

**Biblioteca:** Nenhuma — recurso nativo da linguagem C.

**Função:** Converter explicitamente uma expressão para outro tipo.

**Vinculação:** A conversão pode perder precisão ou faixa; um cast não valida automaticamente o valor.

**Sintaxe:**

```text
variavel_destino = (tipo_novo)expressao;
```

**Código limpo — Preview**

```c
long quanttemp = 5;
float quant_float = (float)quanttemp;
```

**Anatomia detalhada — Deep Dive**

```text
float quant_float = (float)quanttemp;
└─┬─┘ └────┬────┘   └──┬──┘└───┬───┘
  │        │           │       └──> Expressão original (long)
  │        │           └──> Cast explícito
  │        └──> Recebe o valor
  └──> Tipo de destino
```

**Como funciona:** o tipo colocado entre parênteses é a forma que a expressão terá naquele cálculo. `quanttemp` continua sendo `long`; apenas seu valor é convertido para `float` na atribuição. O resultado é 5.0. Valores inteiros grandes podem perder precisão; converter um valor flutuante fora da faixa de um tipo inteiro pode causar comportamento indefinido.

---

<a id="nivel-04"></a>

## Nível 04 — Estruturas de fluxo e repetição

<a id="bloco-4-1"></a>

### 4.1 — Incremento e decremento — `++` e `--`

**Nomenclatura:** Increment / Decrement (Incremento / Decremento)

**Biblioteca:** Nenhuma — recurso nativo da linguagem C.

**Função:** Aumentar ou reduzir em uma unidade o valor de um objeto aritmético modificável (ou avançar/recuar um ponteiro válido).

**Vinculação:** Na forma prefixada, a expressão produz o novo valor; na pós-fixada, o valor anterior.

**Sintaxe:**

```text
++variavel;  --variavel;
variavel++;  variavel--;
```

**Código limpo — Preview**

```c
int c = 0;
c++;
int anterior = c++;
int novo = --c;
```

**Anatomia detalhada — Deep Dive**

```text
c++;
│└┐
│ └──> Soma uma unidade
└──> Variável modificada

int anterior = c++;
    └──┬───┘   └┬┘
       │        └──> Pós-incremento
       └──> Guarda o valor antigo

int novo = --c;
    └┬─┘   └┬┘
     │      └──> Pré-decremento
     └──> Guarda o valor atualizado
```

**Como funciona:** partindo de 0, `c++` deixa `c` igual a 1. Em `anterior = c++`, salva-se 1, depois `c` passa a 2. Em `novo = --c`, primeiro `c` passa a 1, depois entrega 1. Em um ponteiro válido, o avanço usa elementos do tipo apontado e precisa respeitar os limites do array. Evite modificar o mesmo objeto mais de uma vez sem sequenciamento adequado; inteiros com sinal não podem ultrapassar sua faixa.

---

<a id="bloco-4-1-2"></a>

### 4.1.2 — Atribuição simples e composta

**Nomenclatura:** Compound Assignment Operators (Operadores de atribuição composta)

**Biblioteca:** Nenhuma — recurso nativo da linguagem C.

**Função:** Guardar um valor ou atualizar o valor anterior usando uma operação.

**Vinculação:** +=, -=, *=, /= e %= combinam operação e atribuição; o operando esquerdo é avaliado uma única vez.

**Sintaxe:**

```text
variavel = valor;
variavel += valor;
variavel -= valor;
variavel *= fator;
variavel /= divisor;
variavel_inteira %= divisor_inteiro;
```

**Código limpo — Preview**

```c
float total = 100.0f;
total += 50.0f;
total -= 10.0f;
total *= 2.0f;
total /= 4.0f;

int resto = 17;
resto %= 5;
```

**Anatomia detalhada — Deep Dive**

```text
total += 50.0f;
└─┬─┘ └┐ └─┬─┘
  │    │   └──> Valor acrescentado
  │    └──> Soma e atribui
  └──> Acumulador

total -= 10.0f;
      └┐ └─┬─┘
       │   └──> Valor retirado
       └──> Subtrai e atribui

total *= 2.0f;
      └┐ └┬─┘
       │  └──> Fator
       └──> Multiplica e atribui

total /= 4.0f;
└─┬─┘ └┐ └┬─┘
  │    │  └──> Divisor
  │    └──> Divide e atribui
  └──> Valor atualizado

resto %= 5;
└─┬─┘ └┐ │
  │    │ └──> Divisor inteiro
  │    └──> Calcula o resto e atribui
  └──> Variável inteira
```

**Como funciona:** `total += 50.0f` equivale neste exemplo a `total = total + 50.0f`. A gaveta guarda o resultado atualizado: 100 → 150 → 140 → 280 → 70. Separadamente, `resto %= 5` calcula `17 % 5` e armazena 2. O operando esquerdo deve ser modificável. Na divisão inteira, `/=` trunca a parte fracionária em direção a zero. `%=` exige operandos inteiros; o divisor não pode ser zero.

---

<a id="bloco-4-2"></a>

### 4.2 — Condicionais — `if`, `else if` e `else`

**Nomenclatura:** If / Else (Se / Senão)

**Biblioteca:** Nenhuma — recurso nativo da linguagem C.

**Função:** Executar uma das rotas conforme as condições avaliadas.

**Vinculação:** A primeira condição verdadeira ativa seu bloco; else cobre as demais possibilidades.

**Sintaxe:**

```text
if (condicao_a) { ... }
else if (condicao_b) { ... }
else { ... }
```

**Código limpo — Preview**

```c
int condicao_teste = 2;
if (condicao_teste == 1) {
    condicao_teste = 0;
} else if (condicao_teste == 2) {
    condicao_teste = 1;
} else {
    condicao_teste = -1;
}
```

**Anatomia detalhada — Deep Dive**

```text
if (condicao_teste == 1) {
│   └────────┬────────┘
│            └──> Teste de igualdade
└──> Primeira decisão

} else if (condicao_teste == 2) {
  └──┬──┘  └────────┬────────┘
     │              └──> Segundo teste
     └──> Outra condição se a primeira falhar

} else {
  └┬─┘
   └──> Rota sem correspondência anterior
```

**Como funciona:** imagine uma bifurcação. O primeiro caminho verdadeiro é executado, e os restantes são ignorados. Aqui, a segunda condição é verdadeira, então o valor final é 1. As chaves delimitam cada bloco; embora possam ser omitidas para uma única instrução, prefira mantê-las.

---

<a id="bloco-4-3"></a>

### 4.3 — Seleção discreta — `switch-case`

**Nomenclatura:** Switch / Case (Seleção por caso)

**Biblioteca:** Nenhuma — recurso nativo da linguagem C.

**Função:** Selecionar um caso conforme uma expressão inteira ou enumeração.

**Vinculação:** case usa expressão constante inteira; break evita continuidade para o caso seguinte; default é opcional.

**Sintaxe:**

```text
switch (expressao) {
    case constante: ...; break;
    default: ...;
}
```

**Código limpo — Preview**

```c
int seletor_opcao = 1;
switch (seletor_opcao) {
    case 1: seletor_opcao = 10; break;
    case 2: seletor_opcao = 20; break;
    default: seletor_opcao = 0; break;
}
```

**Anatomia detalhada — Deep Dive**

```text
switch (seletor_opcao) {
└─┬──┘  └─────┬─────┘
  │           └──> Expressão inteira avaliada
  └──> Seleciona um caso

    case 1: seletor_opcao = 10; break;
    └──┬──┘ └───────┬────────┘  └─┬─┘
       │            │             └──> Sai do switch
       │            └──> Instrução do caso
       └──> Rótulo constante

    default: seletor_opcao = 0; break;
    └──┬───┘ └───────┬───────┘  └─┬─┘
       │             │            └──> Sai do switch
       │             └──> Instrução de reserva
       └──> Rota padrão
```

**Como funciona:** o seletor é avaliado uma vez. O valor 1 leva ao primeiro caso, que atribui 10. O `break` sai do `switch`; sem ele, a execução pode cair no caso seguinte. `default` é a rota opcional para um valor sem correspondência.

---

<a id="bloco-4-4"></a>

### 4.4 — Desvio de fluxo interno — `continue`

**Nomenclatura:** Continue (Continuar / Próxima iteração)

**Cabeçalhos necessários:** `<stdio.h>`.

**Função:** Pular o restante da iteração atual e prosseguir no laço.

**Vinculação:** Em while/do-while, retorna ao teste; em for, passa pela expressão de iteração antes do teste.

**Sintaxe:**

```text
if (condicao) { continue; }
```

**Código limpo — Preview**

```c
int numero = 0;
while (numero < 3) {
    numero++;
    if (numero == 2) {
        continue;
    }
    printf("%d\n", numero);
}
```

**Anatomia detalhada — Deep Dive**

```text
while (numero < 3) {
└─┬─┘  └───┬────┘
  │        └──> Condição de continuidade
  └──> Laço de repetição

    numero++;
    └──┬───┘
       └──> Atualiza antes de um possível desvio

    if (numero == 2) {
        └────┬────┘
             └──> Gatilho para pular esta volta

        continue;
        └──┬───┘
           └──> Descarta o restante da iteração; volta ao teste

    printf("%d\n", numero);
    └─┬──┘
      └──> Só executa se a iteração não foi pulada
```

**Resultado:** 1 e 3, em linhas separadas. Quando numero vale 2, `continue` ignora o `printf()` e volta ao teste do laço. Diferentemente de `break`, não encerra a repetição. O mesmo mecanismo pode rejeitar entradas inválidas, como no bloco [5.2](#bloco-5-2).

---

<a id="bloco-4-5"></a>

### 4.5 — Repetição com pré-avaliação — `while`

**Nomenclatura:** While (Enquanto)

**Biblioteca:** Nenhuma — recurso nativo da linguagem C.

**Função:** Repetir um bloco enquanto a condição for verdadeira.

**Vinculação:** A condição é avaliada antes de cada volta; o corpo pode não executar nenhuma vez.

**Sintaxe:**

```text
while (condicao) { ... }
```

**Código limpo — Preview**

```c
int loop_voltas = 0;
while (loop_voltas < 3) {
    loop_voltas++;
}
```

**Anatomia detalhada — Deep Dive**

```text
while (loop_voltas < 3) {
└─┬─┘  └──────┬──────┘
  │           └──> Condição de continuidade
  └──> Teste antes do corpo

    loop_voltas++;
    └────┬────┘└┐
         │      └──> Incremento a cada volta
         └──> Contador
```

**Como funciona:** o teste é a porta de entrada e o incremento é o motor do laço. Os valores no início de cada volta são 0, 1 e 2. Ao atingir 3, a porta se fecha. Se a condição nunca ficar falsa e não houver uma saída explícita, o laço pode ser infinito.

---

<a id="bloco-4-6"></a>

### 4.6 — Repetição com pós-avaliação — `do-while`

**Nomenclatura:** Do / While (Faça / Enquanto)

**Biblioteca:** Nenhuma para o laço.

**Cabeçalhos da aplicação complementar:** `<stdio.h>`, `<string.h>`, `<stdlib.h>`, `<errno.h>`, `<math.h>` e `<float.h>`.

**Função:** Executar o corpo pelo menos uma vez, repetindo enquanto a condição for verdadeira.

**Vinculação:** O teste ocorre depois do corpo; o ponto e vírgula final é obrigatório.

**Sintaxe:**

```text
do { ... } while (condicao);
```

**Código limpo — Preview**

```c
int voltas = 0;
do {
    voltas++;
} while (voltas < 3);
```

**Anatomia detalhada — Deep Dive**

```text
do {
│
└──> Entra no corpo sem testar

} while (voltas < 3);
  └─┬─┘  └───┬────┘ │
    │        │      └──> Obrigatório
    │        └──> Repete se verdadeiro
    └──> Teste após o corpo
```

**Como funciona:** primeiro o corpo incrementa o contador; só depois o programa consulta a condição. Mesmo que ela fosse falsa de início, o corpo executaria uma vez. O resultado final é 3.

**Aplicação complementar — Acumulação até o valor zero**

Neste exemplo, o zero é o sentinela (valor que encerra a repetição). O limite de entrada e a validação da conversão seguem a lógica do [bloco 5.1](#bloco-5-1). Consulte esse bloco para a anatomia completa da leitura e do descarte de linhas longas. Na localidade C, a primeira vírgula decimal é normalizada para ponto, somente se existir. O acumulador usa `double` e tem uma verificação de faixa antes da soma. A linha deve conter texto comum, sem bytes nulos embutidos.

```c
char entrada_texto[50];
float valor_convertido = 0.0f;
double acumulador = 0.0;
int encerrar = 0;

do {
    if (!fgets(entrada_texto, sizeof entrada_texto, stdin)) break;
    size_t n = strcspn(entrada_texto, "\n");
    if (entrada_texto[n] != '\n') {
        int c = getchar();
        if (c == EOF && ferror(stdin)) break;
        if (c != '\n' && c != EOF) {
            while ((c = getchar()) != '\n' && c != EOF) {}
            puts("Linha longa demais.");
            if (ferror(stdin)) break;
            continue;
        }
    }
    entrada_texto[n] = '\0';

    char *virgula = strchr(entrada_texto, ',');
    if (virgula) *virgula = '.';

    char *fim;
    errno = 0;
    valor_convertido = strtof(entrada_texto, &fim);
    if (fim == entrada_texto || *fim != '\0' ||
        errno == ERANGE || !isfinite(valor_convertido)) {
        puts("Valor invalido.");
        continue;
    }

    if (valor_convertido == 0.0f) {
        encerrar = 1;
    } else if ((valor_convertido > 0.0f && acumulador > DBL_MAX - valor_convertido) ||
               (valor_convertido < 0.0f && acumulador < -DBL_MAX - valor_convertido)) {
        puts("Soma fora da faixa.");
        continue;
    } else {
        acumulador += valor_convertido;
    }
} while (!encerrar);
if (encerrar) {
    puts("Encerramento normal: valor zero.");
} else if (ferror(stdin)) {
    fprintf(stderr, "Erro de leitura. Total parcial: %.2f\n", acumulador);
    return 1;
} else {
    puts("Fim da entrada (EOF).");
}
printf("Total: %.2f\n", acumulador);
```

**Anatomia da aplicação**

```text
    if (!fgets(entrada_texto, sizeof entrada_texto, stdin)) break;
        └─┬──┘ └─────┬─────┘  └────────┬─────────┘  └─┬─┘   └─┬─┘
          │          │                 │              │       └──> Sai do laço
          │          │                 │              └──> Entrada padrão
          │          │                 └──> Capacidade
          │          └──> Buffer de destino
          └──> EOF ou erro de leitura

    if (entrada_texto[n] != '\n') {
        └──────────┬───────────┘
                   └──> Não encontrou quebra no buffer

        if (c == EOF && ferror(stdin)) break;
            └──┬───┘ └┐ └─────┬─────┘  └─┬─┘
               │      │       │          └──> Não usa a linha
               │      │       └──> Confirma erro no fluxo
               │      └──> E lógico
               └──> Leitura interrompida

        if (c != '\n' && c != EOF) {
            └───┬───┘ └┐ └──┬───┘
                │      │    └──> Linha ainda tem conteúdo
                │      └──> E lógico
                └──> Não é quebra

            while ((c = getchar()) != '\n' && c != EOF) {}
                   └──────┬──────┘ └──┬──┘ └┐ └──┬───┘
                          │           │     │    └──> Ou até o fim
                          │           │     └──> E lógico
                          │           └──> Até a quebra
                          └──> Descarta caractere

            if (ferror(stdin)) break;
                └─────┬─────┘  └─┬─┘
                      │          └──> Sai do laço
                      └──> Erro durante o descarte

            continue;
            └──┬───┘
               └──> Rejeita a tentativa e repete o laço

    char *virgula = strchr(entrada_texto, ',');
    └─────┬─────┘   └─┬──┘ └─────┬─────┘  └┬┘
          │           │          │         └──> Vírgula procurada
          │           │          └──> Texto
          │           └──> Localiza o caractere
          └──> Guarda a posição

    if (virgula) *virgula = '.';
        └──┬──┘  └──┬───┘   └┬┘
           │        │        └──> Substitui por ponto
           │        └──> Caractere apontado
           └──> Só altera se encontrada

    errno = 0;
    └─┬─┘   │
      │     └──> Limpa erro anterior
      └──> Indicador de erro

    valor_convertido = strtof(entrada_texto, &fim);
    └──────┬───────┘   └─┬──┘ └─────┬─────┘  └┬─┘
           │             │          │         └──> Posição final
           │             │          └──> Texto
           │             └──> Conversão
           └──> Recebe o valor

    if (fim == entrada_texto || *fim != '\0' ||
        └────────┬─────────┘ └┐ └────┬─────┘ └┐
                 │            │      │        └──> OU
                 │            │      └──> Sufixo não consumido
                 │            └──> OU
                 └──> Nada convertido

        errno == ERANGE || !isfinite(valor_convertido)) {
        └──────┬──────┘ └┐ └────────────┬────────────┘
               │         │              └──> NaN ou infinito
               │         └──> OU
               └──> Erro de faixa

    if (valor_convertido == 0.0f) {
        └──────────┬───────────┘
                   └──> Zero é o sentinela de encerramento

        encerrar = 1;
        └────┬─────┘
             └──> Marca o encerramento normal

    } else if ((valor_convertido > 0.0f && acumulador > DBL_MAX - valor_convertido) ||
                └──────────┬──────────┘ └┐ └──────────────────┬──────────────────┘
                           │             │                    └──> Soma excederia o limite superior
                           │             └──> E
                           └──> Parcela positiva

               (valor_convertido < 0.0f && acumulador < -DBL_MAX - valor_convertido)) {
                └──────────┬──────────┘ └┐ └──────────────────┬───────────────────┘
                           │             │                    └──> Soma excederia o limite inferior
                           │             └──> E
                           └──> Parcela negativa

        acumulador += valor_convertido;
        └───┬────┘ └┐ └──────┬───────┘
            │       │        └──> Valor validado
            │       └──> Soma e grava
            └──> Total

} while (!encerrar);
         └───┬───┘ │
             │     └──> Obrigatório
             └──> Repete até receber zero válido

if (encerrar) {
    └──┬───┘
       └──> Zero válido foi recebido

} else if (ferror(stdin)) {
           └─────┬─────┘
                 └──> O laço saiu por erro de leitura

    return 1;
    └──┬───┘
       └──> Sai com status de falha (main)

    puts("Fim da entrada (EOF).");
         └──────────┬──────────┘
                    └──> Sem zero e sem erro: fim da entrada
```

Exemplo de entrada: `2,5`, `1.5` e `0`, em linhas separadas. Saída: `Encerramento normal: valor zero.` e `Total: 4.00`. Uma entrada inválida não é confundida com zero nem altera a soma.

**Saídas possíveis:**

- **Normal:** zero válido encerra o laço sem somá-lo.
- **EOF (fim da entrada):** encerra sem zero e exibe o total acumulado até aquele momento. Se a última linha terminar em EOF sem quebra de linha, ela ainda pode ser validada e processada.
- **Erro de leitura:** `ferror(stdin)` distingue o erro de um EOF normal; informa o total parcial em `stderr` (saída de erro padrão) e retorna status 1 no `main()`.

---

<a id="bloco-4-7"></a>

### 4.7 — Validação de entradas vazias e espaços — Filtro básico

**Nomenclatura:** Blank Input Validation (Validação de entrada vazia)

**Cabeçalhos necessários:** `<stdio.h>`, `<string.h>`.

**Função:** Repetir a leitura até que haja pelo menos um caractere diferente de espaço.

**Vinculação:** A varredura para no terminador; a forma original filtra o espaço literal, não todos os caracteres de espaço em branco.

**Sintaxe:**

```text
do { ...; while (texto[i] != '\0') { ... } } while (!entrada_valida);
```

**Código limpo — Preview**

```c
char entrada_blindada[50];
int entrada_valida = 0;
do {
    if (!fgets(entrada_blindada, sizeof entrada_blindada, stdin)) break;
    entrada_blindada[strcspn(entrada_blindada, "\n")] = '\0';
    entrada_valida = 0;
    int i = 0;
    while (entrada_blindada[i] != '\0') {
        if (entrada_blindada[i] != ' ') {
            entrada_valida = 1;
            break;
        }
        i++;
    }
    if (!entrada_valida) printf("Erro: Entrada invalida!\n");
} while (!entrada_valida);
```

**Anatomia detalhada — Deep Dive**

```text
    if (!fgets(entrada_blindada, sizeof entrada_blindada, stdin)) break;
        └─┬──┘ └──────┬───────┘  └──────────┬──────────┘  └─┬─┘   └─┬─┘
          │           │                     │               │       └──> Sai do laço
          │           │                     │               └──> Fluxo
          │           │                     └──> Capacidade
          │           └──> Destino
          └──> Captura falhou ou acabou a entrada

    entrada_blindada[strcspn(entrada_blindada, "\n")] = '\0';
    └──────┬───────┘ └──────────────┬──────────────┘    └┬─┘
           │                        │                    └──> Encerra a string
           │                        └──> Localiza a quebra
           └──> Buffer

    while (entrada_blindada[i] != '\0') {
    └─┬─┘  └────────┬────────┘ └──┬──┘
      │             │             └──> Ainda não chegou ao fim
      │             └──> Caractere atual
      └──> Varredura

        if (entrada_blindada[i] != ' ') {
            └────────┬────────┘ └─┬──┘
                     │            └──> Encontrou algo além de espaço
                     └──> Caractere atual

            entrada_valida = 1;
            └───────┬────────┘
                    └──> Aceita o texto inspecionado

            break;
            └─┬─┘
              └──> Não precisa examinar os demais

        i++;
        └┬┘
         └──> Avança para o próximo índice

} while (!entrada_valida);
         └──────┬──────┘
                └──> Repete enquanto não houver entrada válida
```

**Como funciona:** o indicador começa em 0 (entrada inválida). A varredura passa por cada caractere; ao achar um que não seja um espaço literal, muda o indicador para 1 e encerra com `break`. Se a string for vazia, o corpo do `while` nem roda. EOF ou erro encerram a leitura sem garantir uma entrada válida. Para tabulações e outros espaços, pode-se usar `isspace((unsigned char)c)` de `<ctype.h>`. O exemplo examina o trecho recebido; para rejeitar linhas truncadas, veja [5.1](#bloco-5-1).

---

<a id="bloco-4-8"></a>

### 4.8 — Validação de limites numéricos — Versão compacta

**Nomenclatura:** Threshold Validation (Validação de limiar)

**Cabeçalhos necessários:** `<stdio.h>`.

**Função:** Rejeitar entrada vazia, composta apenas de espaços ou valor não positivo.

**Vinculação:** Combina as condições por OR; o valor numérico deve ter sido convertido com sucesso antes deste filtro.

**Sintaxe:**

```text
if (somente_espacos || texto[0] == '\0' || valor <= 0) { ... }
```

**Código limpo — Preview**

```c
char charquant[10] = "0";
int espacos = 0, qcorreta = 1;
long quanttemp = 0; /* resultado de conversao validada */
if (espacos || charquant[0] == '\0' || quanttemp <= 0) {
    printf("Quantidade invalida. Digite um numero maior que zero.\n");
    qcorreta = 0;
}
```

**Anatomia detalhada — Deep Dive**

```text
if (espacos || charquant[0] == '\0' || quanttemp <= 0) {
    └──┬──┘ └┐ └────────┬─────────┘ └┐ └─────┬──────┘
       │     │          │            │       └──> Valor não positivo
       │     │          │            └──> OU
       │     │          └──> Texto vazio
       │     └──> OU
       └──> Indicador: só espaços

    qcorreta = 0;
    └────┬─────┘
         └──> Sinaliza rejeição
```

**Como funciona:** funciona como três sinais de bloqueio ligados por OU: somente espaços, texto vazio ou quantidade não positiva. Basta um deles ser verdadeiro para rejeitar o valor. A variável `espacos` representa o resultado da varredura anterior e `quanttemp` é um valor de exemplo. O filtro não substitui a verificação da conversão; para ponto flutuante, confira também a finitude (bloco [5.3](#bloco-5-3)).

---

<a id="bloco-4-9"></a>

### 4.9 — Captura, limpeza e validação textual

**Nomenclatura:** Input Sanitization (Higienização de entrada)

**Cabeçalhos necessários:** `<stdio.h>`, `<string.h>`.

**Função:** Receber texto limitado, retirar a quebra de linha e verificar se contém algo além de espaços.

**Vinculação:** fgets precisa ter êxito antes de usar o buffer; a limpeza não remove automaticamente todos os espaços.

**Sintaxe:**

```text
if (fgets(texto, capacidade, stdin)) {
    texto[strcspn(texto, "\n")] = '\0';
    while (texto[i] != '\0') { ... }
}
```

**Código limpo — Preview**

```c
char opcao[10];
int espacos2 = 1, i = 0;
if (fgets(opcao, sizeof opcao, stdin)) {
    opcao[strcspn(opcao, "\n")] = '\0';
    while (opcao[i] != '\0') {
        if (opcao[i] != ' ') {
            espacos2 = 0;
            break;
        }
        i++;
    }
}
```

**Anatomia detalhada — Deep Dive**

```text
if (fgets(opcao, sizeof opcao, stdin)) {
    └─┬─┘ └─┬─┘  └────┬─────┘  └─┬─┘
      │     │         │          └──> Entrada padrão
      │     │         └──> Capacidade do array
      │     └──> Destino
      └──> Captura limitada

    opcao[strcspn(opcao, "\n")] = '\0';
    └─┬─┘ └────────┬─────────┘    └┬─┘
      │            │               └──> Novo terminador
      │            └──> Posição da quebra
      └──> Buffer

    while (opcao[i] != '\0') {
           └──┬───┘ └──┬──┘
              │        └──> Segue até o fim do texto
              └──> Caractere atual

        if (opcao[i] != ' ') {
            └──┬───┘ └─┬──┘
               │       └──> Não é espaço literal
               └──> Caractere analisado

            espacos2 = 0;
            └────┬─────┘
                 └──> Marca que existe algum conteúdo

        i++;
        └┬┘
         └──> Avança a varredura
```

**Como funciona:** a entrada percorre três etapas: (1) leitura limitada e testada, (2) remoção da quebra de linha, (3) inspeção caractere a caractere. O indicador permanece 1 para texto vazio ou composto só de espaços; fica 0 quando encontra qualquer caractere não espaço. Se `fgets()` falhar, o buffer não é usado e o indicador permanece 1. O exemplo analisa apenas o trecho recebido; para rejeitar linhas truncadas, veja [5.1](#bloco-5-1).

---

<a id="bloco-4-10"></a>

### 4.10 — Validação de limites numéricos — Versão isolada

**Nomenclatura:** Threshold Validation (Validação de limiar)

**Cabeçalhos necessários:** `<stdio.h>`, `<math.h>`.

**Função:** Rejeitar quantidade menor ou igual a zero, isolando o critério numérico.

**Vinculação:** Após conversão válida de float, testar finitude e o limite para rejeitar também NaN e infinito.

**Sintaxe:**

```text
if (!isfinite(valor) || valor <= 0) { ... }
```

**Código limpo — Preview**

```c
float quanttemp = 0.0f;
int qcorreta = 1;
if (!isfinite(quanttemp) || quanttemp <= 0.0f) {
    printf("Quantidade invalida. Digite um numero maior que zero.\n");
    qcorreta = 0;
}
```

**Anatomia detalhada — Deep Dive**

```text
if (!isfinite(quanttemp) || quanttemp <= 0.0f) {
    └────────┬─────────┘ └┐ └───────┬───────┘
             │            │         └──> Rejeita zero e negativos
             │            └──> OU
             └──> Rejeita NaN e infinito

    qcorreta = 0;
    └────┬─────┘
         └──> Marca a falha da regra de negócio
```

**Como funciona:** use esse filtro quando a conversão já foi validada e a regra exige grandeza estritamente positiva. Ele rejeita zero, negativos, NaN e infinito. `qcorreta = 0` sinaliza uma quantidade inválida; não muda o valor de `quanttemp`.

---

<a id="nivel-05"></a>

## Nível 05 — Validação combinada e consolidação de dados

<a id="bloco-5-1"></a>

### 5.1 — Validação combinada de entradas

**Nomenclatura:** Input Validation Pipeline (Sequência de validação de entrada)

**Cabeçalhos necessários:** `<stdio.h>`, `<string.h>`, `<stdlib.h>`, `<errno.h>`.

**Função:** Combinar captura, higiene, filtro de espaços, conversão integral e seleção de opções em um fluxo de repetição.

**Vinculação:** Cada etapa só é executada após o sucesso da anterior; tratar EOF, excesso de tamanho, conversão inválida e código não previsto.

**Sintaxe:**

```text
do {
    capturar; higienizar; validar; converter;
    switch (codigo) { ... }
} while (!menu_resolvido);
```

**Código limpo — Preview**

```c
char opcao_menu[10];
int menu_resolvido = 0;
do {
    printf("Digite o codigo: ");
    if (!fgets(opcao_menu, sizeof opcao_menu, stdin)) break;

    size_t n = strcspn(opcao_menu, "\n");
    if (opcao_menu[n] != '\n') {
        int c = getchar();
        if (c == EOF && ferror(stdin)) break;
        if (c != '\n' && c != EOF) {
            while ((c = getchar()) != '\n' && c != EOF) {}
            puts("Linha longa demais.");
            if (ferror(stdin)) break;
            continue;
        }
    }
    opcao_menu[n] = '\0';

    int somente_espacos = 1;
    size_t idx = 0;
    while (opcao_menu[idx] != '\0') {
        if (opcao_menu[idx] != ' ') {
            somente_espacos = 0;
            break;
        }
        idx++;
    }
    if (somente_espacos || opcao_menu[0] == '\0') {
        puts("Entrada vazia.");
        continue;
    }

    char *fim;
    errno = 0;
    long codigo_final = strtol(opcao_menu, &fim, 10);
    if (fim == opcao_menu || *fim != '\0' || errno == ERANGE) {
        puts("Codigo invalido.");
        continue;
    }

    switch (codigo_final) {
        case 1:
            puts("Opcao 1 aceita.");
            menu_resolvido = 1;
            break;
        default:
            puts("Opcao inexistente.");
            break;
    }
} while (!menu_resolvido);
```

**Anatomia detalhada — Deep Dive**

```text
    if (!fgets(opcao_menu, sizeof opcao_menu, stdin)) break;
        └─┬──┘ └───┬────┘  └───────┬───────┘  └─┬─┘   └─┬─┘
          │        │               │            │       └──> Encerra
          │        │               │            └──> Fluxo
          │        │               └──> Limite
          │        └──> Destino
          └──> EOF ou erro de leitura

    size_t n = strcspn(opcao_menu, "\n");
    └──┬───┘   └───────────┬───────────┘
       │                   └──> Busca a quebra de linha
       └──> Armazena o índice

    if (opcao_menu[n] != '\n') {
        └─────────┬─────────┘
                  └──> Não há quebra de linha no buffer

        int c = getchar();
        └─┬─┘   └───┬───┘
          │         └──> Consulta o próximo caractere
          └──> Recebe caractere ou EOF

        if (c == EOF && ferror(stdin)) break;
            └──┬───┘ └┐ └─────┬─────┘  └─┬─┘
               │      │       │          └──> Encerra o laço
               │      │       └──> Detecta erro, não EOF normal
               │      └──> E lógico
               └──> Leitura interrompida

        if (c != '\n' && c != EOF) {
            └───┬───┘ └┐ └──┬───┘
                │      │    └──> Ainda há texto
                │      └──> E
                └──> Não era uma quebra

            while ((c = getchar()) != '\n' && c != EOF) {}
                   └──────┬──────┘ └──┬──┘ └┐ └──┬───┘
                          │           │     │    └──> Ou até acabar a entrada
                          │           │     └──> E
                          │           └──> Até a quebra
                          └──> Consome cada caractere

            puts("Linha longa demais.");
            └┬─┘
             └──> Informa a rejeição da linha longa

            if (ferror(stdin)) break;
                └─────┬─────┘  └─┬─┘
                      │          └──> Sai do laço
                      └──> Erro no descarte da sobra

            continue;
            └──┬───┘
               └──> Descarta a tentativa longa

    opcao_menu[n] = '\0';
    └─────┬─────┘   └┬─┘
          │          └──> Fecha a string
          └──> Posição encontrada

    while (opcao_menu[idx] != '\0') {
           └──────┬──────┘ └──┬──┘
                  │           └──> Varre até o fim
                  └──> Caractere atual

        if (opcao_menu[idx] != ' ') {
            └──────┬──────┘ └─┬──┘
                   │          └──> Achou algo além de espaço
                   └──> Caractere atual

    if (somente_espacos || opcao_menu[0] == '\0') {
        └──────┬──────┘ └┐ └─────────┬─────────┘
               │         │           └──> Texto vazio
               │         └──> OU
               └──> Só espaços

        puts("Entrada vazia.");
             └──────┬───────┘
                    └──> Informa a rejeição da entrada vazia

        continue;
        └──┬───┘
           └──> Volta ao início da triagem

    errno = 0;
    └───┬───┘
        └──> Limpa erro anterior

    long codigo_final = strtol(opcao_menu, &fim, 10);
    └───────┬───────┘   └─┬──┘ └───┬────┘  └┬─┘  └┐
            │             │        │        │     └──> Base decimal
            │             │        │        └──> Posição final
            │             │        └──> Texto
            │             └──> Conversão
            └──> Guarda o número

    if (fim == opcao_menu || *fim != '\0' || errno == ERANGE) {
        └───────┬───────┘ └┐ └────┬─────┘ └┐ └──────┬──────┘
                │          │      │        │        └──> Fora da faixa
                │          │      │        └──> OU
                │          │      └──> Sobrou texto
                │          └──> OU
                └──> Nada convertido

        puts("Codigo invalido.");
             └───────┬────────┘
                     └──> Informa a falha da conversão

        continue;
        └──┬───┘
           └──> Volta ao teste do do-while

    switch (codigo_final) {
    └─┬──┘  └────┬─────┘
      │          └──> Valor já validado
      └──> Seleciona a operação

            menu_resolvido = 1;
            └───────┬────────┘
                    └──> Marca a opção aceita

        default:
        └──┬───┘
           └──> Código sem caso correspondente

            puts("Opcao inexistente.");
                 └────────┬─────────┘
                          └──> Informa opção não reconhecida

} while (!menu_resolvido);
         └──────┬──────┘
                └──> Repete até uma opção ser aceita
```

**Como funciona:** o escudo de triagem é uma sequência de portas: captura → limite → limpeza → filtro de espaços → conversão → seleção. Entradas rejeitadas usam `continue` para voltar ao laço. EOF ou erro de leitura encerram o laço; `ferror(stdin)` identifica erro de entrada/saída mesmo quando `getchar()` devolve `EOF`. Uma opção inexistente cai em `default` e mantém o indicador em 0; apenas o caso aceito altera `menu_resolvido` para 1. A verificação de tamanho aceita o preenchimento exato do buffer seguido de quebra de linha ou EOF, mas descarta a sobra de uma linha maior.

**Política:** a entrada é texto comum, sem bytes nulos embutidos. A conversão rejeita sobras, inclusive espaços finais, mas aceita sinal opcional e espaços iniciais reconhecidos por `strtol()`. Um filtro exclusivamente de dígitos seria uma regra adicional. O limite do buffer não garante que a conversão caiba em `long`.

---

<a id="bloco-5-2"></a>

### 5.2 — Validação de números inteiros — `strtol()` + ponteiro de erro + `continue`

**Nomenclatura:** Integer Input Validation (Validação de entrada inteira)

**Cabeçalhos necessários:** `<stdio.h>`, `<stdlib.h>`, `<errno.h>`.

**Função:** Rejeitar entradas sem dígitos, com caracteres remanescentes ou fora da faixa de long.

**Vinculação:** Verificar o ponteiro final e errno após a conversão, e desviar a iteração inválida.

**Sintaxe:**

```text
errno = 0;
valor = strtol(texto, &fim, 10);
if (fim == texto || *fim != '\0' || errno == ERANGE) { continue; }
```

**Código limpo — Preview**

```c
const char *opcoes[] = {"2a", "2"};
int tentativa = 0;
while (tentativa < 2) {
    const char *opcao = opcoes[tentativa++];
    char *ponteiro_erro;
    errno = 0;
    long lopcao = strtol(opcao, &ponteiro_erro, 10);
    if (ponteiro_erro == opcao || *ponteiro_erro != '\0' || errno == ERANGE) {
        printf("Codigo invalido. Digite um numero inteiro.\n");
        continue;
    }
    printf("%ld\n", lopcao);
}
```

**Anatomia detalhada — Deep Dive**

```text
    const char *opcao = opcoes[tentativa++];
                        └────────┬────────┘
                                 └──> Seleciona a tentativa e avança o índice

    long lopcao = strtol(opcao, &ponteiro_erro, 10);
    └────┬────┘   └─┬──┘ └─┬─┘  └─────┬──────┘  └┐
         │          │      │          │          └──> Base decimal
         │          │      │          └──> Endereço do ponteiro final
         │          │      └──> Origem
         │          └──> Converte o texto
         └──> Guarda o número

    if (ponteiro_erro == opcao || *ponteiro_erro != '\0' || errno == ERANGE) {
        └─────────┬──────────┘ └┐ └─────────┬──────────┘ └┐ └──────┬──────┘
                  │             │           │             │        └──> Erro de faixa
                  │             │           │             └──> OU
                  │             │           └──> Sobra de texto
                  │             └──> OU
                  └──> Nada convertido

        continue;
        └──┬───┘
           └──> Ignora o restante desta tentativa
```

**Como funciona:** o array simula duas tentativas, sem depender do teclado. Em `"2a"`, sobra um caractere após a conversão: o erro é mostrado e `continue` pula a impressão do número. A segunda tentativa contém `"2"` e imprime 2. O índice avança antes da validação, evitando repetir indefinidamente a entrada inválida. A regra verifica o consumo total e a faixa de `long`, não a presença exclusiva de dígitos ASCII: sinal e espaços iniciais podem ser aceitos.

---

<a id="bloco-5-3"></a>

### 5.3 — Validação de números flutuantes — `strtof()` e limite de grandeza

**Nomenclatura:** Floating-Point Input Validation (Validação de entrada de ponto flutuante)

**Cabeçalhos necessários:** `<stdio.h>`, `<stdlib.h>`, `<errno.h>`, `<math.h>`.

**Função:** Validar conversão textual e rejeitar números não positivos ou não finitos.

**Vinculação:** Combina filtro textual, ponteiro final, ERANGE, isfinite e limite.

**Sintaxe:**

```text
errno = 0;
valor = strtof(texto, &fim);
if (espacos || texto[0] == '\0' || fim == texto || *fim != '\0' ||
    errno == ERANGE || !isfinite(valor) || valor <= 0) { ... }
```

**Código limpo — Preview**

```c
const char *entradas[] = {"2.5", "2a", "0"};
int tentativa = 0;
while (tentativa < 3) {
    const char *charquant = entradas[tentativa++];
    int espacos = 0; /* resultado da varredura anterior */
    char *fim;
    errno = 0;
    float quanttemp = strtof(charquant, &fim);
    if (espacos || charquant[0] == '\0' || fim == charquant || *fim != '\0' ||
        errno == ERANGE || !isfinite(quanttemp) || quanttemp <= 0.0f) {
        printf("Entrada %s: quantidade invalida.\n", charquant);
    } else {
        printf("Entrada %s: quantidade valida = %.2f\n", charquant, quanttemp);
    }
}
```

**Anatomia detalhada — Deep Dive**

```text
const char *entradas[] = {"2.5", "2a", "0"};
                          └─┬─┘  └┬─┘  └┬┘
                            │     │     └──> Valor fora do limite
                            │     └──> Sufixo inválido
                            └──> Entrada válida

    const char *charquant = entradas[tentativa++];
                └───┬───┘   └─────────┬─────────┘
                    │                 └──> Seleciona e avança a tentativa
                    └──> Texto atual

    errno = 0;
    └───┬───┘
        └──> Limpa erro anterior

    float quanttemp = strtof(charquant, &fim);
    └──────┬──────┘   └─┬──┘ └───┬───┘  └┬─┘
           │            │        │       └──> Endereço do ponteiro final
           │            │        └──> Texto
           │            └──> Converte
           └──> Recebe o número

    if (espacos || charquant[0] == '\0' || fim == charquant || *fim != '\0' ||
        └──┬──┘ └┐ └────────┬─────────┘ └┐ └──────┬───────┘ └┐ └────┬─────┘ └┐
           │     │          │            │        │          │      │        └──> OU
           │     │          │            │        │          │      └──> Sufixo inválido
           │     │          │            │        │          └──> OU
           │     │          │            │        └──> Nada convertido
           │     │          │            └──> OU
           │     │          └──> Vazio
           │     └──> OU
           └──> Só espaços

        errno == ERANGE || !isfinite(quanttemp) || quanttemp <= 0.0f) {
        └──────┬──────┘ └┐ └────────┬─────────┘ └┐ └───────┬───────┘
               │         │          │            │         └──> Valor não positivo
               │         │          │            └──> OU
               │         │          └──> NaN ou infinito
               │         └──> OU
               └──> Erro de faixa

    } else {
      └┬─┘
       └──> Executa apenas se todos os testes de rejeição forem falsos
```

**Como funciona:** o filtro rejeita texto sem conversão, sobras, estouro (overflow) ou subfluxo (underflow) sinalizado por `ERANGE`, valores especiais e números menores ou iguais a zero. O indicador `espacos` simula o resultado da varredura (ver [4.9](#bloco-4-9)); vale 0 nas três entradas. Use ponto decimal na localidade C; outras localidades podem usar separadores diferentes. Um valor positivo e finito não garante que a quantidade seja integral.

**Conferência prática:**

```text
Entrada 2.5: quantidade valida = 2.50
Entrada 2a: quantidade invalida.
Entrada 0: quantidade invalida.
```

A entrada `2a` deixa caracteres não convertidos; `0` é uma conversão completa, mas não passa na regra de grandeza.

---

<a id="bloco-5-4"></a>

### 5.4 — Acumuladores e relatórios condicionais

**Nomenclatura:** Conditional Accumulation (Acumulação condicional)

**Cabeçalhos necessários:** `<stdio.h>`.

**Função:** Somar valores ao longo de operações e exibir apenas categorias com ocorrência.

**Vinculação:** Inicialize acumuladores em zero; condições de exibição não substituem a soma do total geral.

**Sintaxe:**

```text
acumulador += valor;
if (quantidade > 0) { ... }
```

**Código limpo — Preview**

```c
float qtd_sp = 2.0f, tt_sp = 103.80f;
float total_geral = 0.0f;
total_geral += tt_sp;
printf("\n=== RESUMO DA SUA COMPRA ===");
if (qtd_sp > 0) {
    printf("\n- Sao Paulo: %.0f passagens | Total: R$%.2f", qtd_sp, tt_sp);
}
printf("\nTOTAL DA COMPRA: R$%.2f\n", total_geral);
```

**Anatomia detalhada — Deep Dive**

```text
total_geral += tt_sp;
└────┬────┘ └┐ └─┬─┘
     │       │   └──> Subtotal da categoria
     │       └──> Soma e grava
     └──> Total acumulado

if (qtd_sp > 0) {
    └───┬────┘
        └──> Exibe somente categoria utilizada

    printf("\n- Sao Paulo: %.0f passagens | Total: R$%.2f", qtd_sp, tt_sp);
                           └┬─┘                      └┬─┘   └─┬──┘  └─┬─┘
                            │                         │       │       └──> Subtotal
                            │                         │       └──> Quantidade
                            │                         └──> Subtotal com 2 decimais
                            └──> Quantidade sem decimais

printf("\nTOTAL DA COMPRA: R$%.2f\n", total_geral);
                             └┬─┘     └────┬────┘
                              │            └──> Montante acumulado
                              └──> Total com 2 decimais
```

**Como funciona:** o acumulador funciona como uma caixa que preserva o somatório; a cada subtotal, atualize com `+=` uma única vez. A condição `qtd_sp > 0` controla apenas se aquela categoria aparece no relatório. O total geral é independente dessa exibição e o mesmo padrão pode ser repetido para várias categorias. O acumulador não precisa ter escopo global. `float` serve à demonstração; para valores monetários reais, prefira centavos inteiros com faixa suficiente e regras de arredondamento definidas.

---

<a id="bloco-5-5"></a>

### 5.5 — Formatação condicional de concordância — Singular e plural

**Nomenclatura:** Singular / Plural (Singular / Plural)

**Biblioteca:** `<stdio.h>`

**Função:** Adaptar a mensagem conforme a quantidade, mantendo o formato dos valores.

**Vinculação:** Combine if/else com o ponteiro desreferenciado e especificadores compatíveis.

**Sintaxe:**

```text
if (*quantidade == 1) { printf("... singular", ...); }
else { printf("... plural", ...); }
```

**Código limpo — Preview**

```c
float quantidade = 2.0f, subtotal = 103.80f;
float *quant = &quantidade, *total = &subtotal;
if (*quant == 1.0f) {
    printf("%.0f passagem comprada com sucesso! Subtotal: R$%.2f\n", *quant, *total);
} else {
    printf("%.0f passagens compradas com sucesso! Subtotal: R$%.2f\n", *quant, *total);
}
```

**Anatomia detalhada — Deep Dive**

```text
if (*quant == 1.0f) {
    └─┬──┘ └──┬──┘
      │       └──> Seleciona singular
      └──> Acessa quantidade apontada

    printf("%.0f passagem comprada com sucesso! Subtotal: R$%.2f\n", *quant, *total);
            └┬─┘ └──┬───┘                                   └┬─┘     └─┬──┘  └─┬──┘
             │      │                                        │         │       └──> Subtotal lido
             │      │                                        │         └──> Valor lido
             │      │                                        └──> Subtotal com 2 casas
             │      └──> Texto singular
             └──> Quantidade exibida

} else {
  └┬─┘
   └──> Rota do plural

    printf("%.0f passagens compradas com sucesso! Subtotal: R$%.2f\n", *quant, *total);
                 └───┬───┘                                    └┬─┘     └─┬──┘  └─┬──┘
                     │                                         │         │       └──> Subtotal
                     │                                         │         └──> Quantidade
                     │                                         └──> Subtotal com 2 casas
                     └──> Texto plural
```

**Como funciona:** o valor apontado por `quant` define a mensagem. Se for exatamente 1, usa-se o singular; qualquer outra quantidade válida usa o plural. A formatação `%.0f` arredonda a exibição e não valida a integralidade. Para quantidades de itens, um tipo inteiro é mais adequado; o exemplo preserva a aplicação com ponteiros e valores flutuantes do original.

---

<a id="nivel-06"></a>

## Nível 06 — Funções e ponteiros

<a id="bloco-6-1"></a>

### 6.1 — Protótipos, parâmetros e funções `void`

**Nomenclatura:** Void (Sem valor de retorno)

**Cabeçalhos necessários:** `<stdio.h>`.

**Função:** Declarar e definir uma função auxiliar que executa uma ação sem retornar valor.

**Vinculação:** O protótipo apresenta assinatura compatível com a definição; parâmetros ponteiro permitem modificar objetos do chamador. Em parâmetros de função, const char destino[] é ajustado para const char *.

**Sintaxe:**

```text
void nome_funcao(tipo parametro, tipo *saida);
void nome_funcao(tipo parametro, tipo *saida) { ... }
```

**Código limpo — Preview**

```c
void quantidade(const char destino[], float preco, float *quant, float *total);

void quantidade(const char destino[], float preco, float *quant, float *total) {
    float quanttemp = 2.0f;
    printf("Destino: %s\n", destino);
    *quant = quanttemp;
    *total = preco * (*quant);
}

int main(void) {
    float quant = 0.0f, total = 0.0f;
    quantidade("Sao Paulo", 51.90f, &quant, &total);
    printf("Quantidade: %.0f | Total: R$%.2f\n", quant, total);
    return 0;
}
```

**Anatomia detalhada — Deep Dive**

```text
void quantidade(const char destino[], float preco, float *quant, float *total);
└┬─┘ └───┬────┘ └────────┬─────────┘  └────┬────┘  └────┬─────┘  └────┬─────┘ │
 │       │               │                 │            │             │       └──> Protótipo
 │       │               │                 │            │             └──> Ponteiro para total
 │       │               │                 │            └──> Ponteiro para quantidade
 │       │               │                 └──> Preço por valor
 │       │               └──> Parâmetro textual
 │       └──> Nome da função
 └──> Sem valor de retorno

    *quant = quanttemp;
    └─┬──┘   └───┬───┘
      │          └──> Valor local a gravar
      └──> Objeto do chamador

    *total = preco * (*quant);
    └─┬──┘   └─┬─┘ │ └──┬───┘
      │        │   │    └──> Valor desreferenciado
      │        │   └──> Multiplicação
      │        └──> Preço recebido
      └──> Destino externo

    quantidade("Sao Paulo", 51.90f, &quant, &total);
    └───┬────┘ └────┬────┘  └─┬──┘  └─┬──┘  └─┬──┘
        │           │         │       │       └──> Endereço do total
        │           │         │       └──> Endereço da quantidade
        │           │         └──> Preço
        │           └──> Texto
        └──> Chama a função
```

**Como funciona:** o protótipo anuncia a assinatura antes da utilização; a definição traz o corpo da função. Os argumentos ocupam os parâmetros na ordem declarada. O preço é recebido por cópia; os ponteiros permitem escrever nos objetos do chamador. `void` significa ausência de valor retornado, não ausência de efeitos. O parâmetro `const char destino[]` é ajustado para `const char *`; não declara uma capacidade mínima; uma declaração de parâmetro com [30] também é ajustada para ponteiro em C, mas pode induzir diagnósticos de tamanho em compiladores. Os ponteiros de saída devem apontar para objetos válidos e modificáveis. Usa-se 2.0 como valor fixo para destacar os parâmetros sem misturar a leitura de dados ao conceito.

**Saída esperada:**

```text
Destino: Sao Paulo
Quantidade: 2 | Total: R$103.80
```

---

<a id="bloco-6-2"></a>

### 6.2 — Chamada de função

**Nomenclatura:** Function Call (Chamada de função)

**Cabeçalhos necessários:** `<stdio.h>`.

**Função:** Invocar uma função e fornecer seus argumentos.

**Vinculação:** A declaração deve estar visível; argumento precisa ser compatível com o parâmetro.

**Sintaxe:**

```text
nome_funcao(argumento_a, argumento_b, &variavel_saida);
```

**Código limpo — Preview**

```c
void calcular_desconto(const char *produto, float preco, int *estoque, float *final) {
    if (*estoque > 0) {
        printf("%s\n", produto);
        *final = preco * 0.90f;
        (*estoque)--;
    }
}

int main(void) {
    char produto_real[20] = "Cafe";
    float preco_real = 3.90f;
    int estoque_real = 10;
    float final_real = 0.0f;
    calcular_desconto(produto_real, preco_real, &estoque_real, &final_real);
    printf("Estoque restante: %d | Preco final: R$%.2f\n",
           estoque_real, final_real);
    return 0;
}
```

**Anatomia detalhada — Deep Dive**

```text
    calcular_desconto(produto_real, preco_real, &estoque_real, &final_real);
    └───────┬───────┘ └────┬─────┘  └───┬────┘  └─────┬─────┘  └────┬────┘
            │              │            │             │             └──> Endereço do resultado
            │              │            │             └──> Endereço do estoque
            │              │            └──> Cópia do preço
            │              └──> Array vira ponteiro
            └──> Função chamada

        *final = preco * 0.90f;
        └─┬──┘   └─────┬─────┘
          │            └──> Calcula preço menos 10%
          └──> Atualiza o resultado do chamador

        (*estoque)--;
        └───┬────┘└┐
            │      └──> Reduz uma unidade
            └──> Objeto apontado
```

**Como funciona:** os argumentos são os valores reais que ocupam as vagas da assinatura. C passa todos por valor, inclusive os endereços. A função recebe uma cópia do endereço, mas pode modificar o objeto para o qual ele aponta. O array é convertido em ponteiro para o primeiro elemento. Neste exemplo, a função reduz o estoque de 10 para 9 e calcula o preço com 10% de desconto.

**Saída esperada:**

```text
Cafe
Estoque restante: 9 | Preco final: R$3.51
```

---

<a id="bloco-6-3"></a>

### 6.3 — Acumulação indireta via ponteiros

**Nomenclatura:** Pointer Dereference Accumulation (Acumulação por desreferenciação de ponteiro)

**Biblioteca:** Nenhuma — recurso nativo da linguagem C.

**Cabeçalho do exemplo:** `<stdio.h>` (para exibir os resultados).

**Função:** Atualizar um acumulador externo por meio de seu endereço.

**Vinculação:** O parâmetro é um ponteiro para objeto modificável; a desreferenciação fornece acesso àquele objeto.

**Sintaxe:**

```text
*ponteiro_alvo += valor;
```

**Código limpo — Preview**

```c
void adicionar(float *quant) {
    *quant += 2.0f;
}

int main(void) {
    float quantidade = 0.0f;
    adicionar(&quantidade);
    printf("Apos a primeira chamada: %.1f\n", quantidade);
    adicionar(&quantidade);
    printf("Apos a segunda chamada: %.1f\n", quantidade);
    return 0;
}
```

**Anatomia detalhada — Deep Dive**

```text
void adicionar(float *quant) {
└┬─┘ └───┬───┘ └────┬─────┘
 │       │          └──> Parâmetro ponteiro
 │       └──> Nome da função
 └──> Sem valor de retorno

    *quant += 2.0f;
    └─┬──┘ └┐ └┬─┘
      │     │  └──> Novo montante
      │     └──> Soma e atualiza
      └──> Objeto apontado

    adicionar(&quantidade);
    └───┬───┘ └────┬────┘
        │          └──> Fornece o endereço da variável
        └──> Chama a função
```

**Como funciona:** `quant` guarda uma cópia do endereço da variável externa; `*quant` acessa a gaveta original. `+=` lê o valor anterior, soma 2.0 e grava o resultado nela. Duas chamadas deixam a quantidade em 4.0. O ponteiro deve apontar para um objeto válido e modificável. Diferencie `(*quant)++` (incrementa o conteúdo) de `*quant++` (desreferencia o ponteiro anterior e avança o ponteiro, respeitando os limites do array).

**Saída esperada:**

```text
Apos a primeira chamada: 2.0
Apos a segunda chamada: 4.0
```

---

## Referências técnicas

- [Referência da linguagem C e biblioteca padrão — cppreference](https://en.cppreference.com/w/c.html)
- [Documentação GCC](https://gcc.gnu.org/onlinedocs/)
