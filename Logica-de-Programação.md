# Lógica de Programação

 Ideia Principal

Antes de escrever código, preciso entender como o computador pensa, representa informações e executa instruções.

Programar significa ensinar o computador a resolver problemas através de passos lógicos, organizados e bem definidos.

---

 O que é Lógica de Programação?

Lógica de Programação é a forma de organizar o pensamento para resolver problemas usando uma sequência de instruções.

Antes de aprender linguagens como Python, Java, JavaScript ou C#, é necessário entender:

- Qual é o problema?
- Quais informações entram?
- O que será feito com elas?
- Qual resultado deve sair?
- Quais passos levam até esse resultado?

Programar não é decorar comandos, mas aprender a pensar de forma estruturada.

 Analogia

Ensinar um computador é como explicar uma tarefa para alguém que não sabe absolutamente nada sobre ela.

Exemplo:

"Faça um café."

O computador não entende contexto, então seria necessário detalhar:

1. Pegue a água.
2. Coloque a água para ferver.
3. Pegue o pó de café.
4. Coloque o filtro.
5. Passe a água pelo pó.
6. Coloque o café na xícara.

---

 Desenvolvimento de Algoritmos

Um algoritmo é uma sequência de passos usada para resolver um problema.

 Estrutura

Entrada
Dados fornecidos ao sistema.

 Processamento
Operações realizadas com os dados.

 Saída
Resultado final.

 Exemplo

Problema: Somar dois números.

1. Ler o primeiro número.
2. Ler o segundo número.
3. Somar os números.
4. Mostrar o resultado.

---

 História da Computação

 Ábaco

Primeira ferramenta usada para facilitar cálculos.

Características:

- Representava números.
- Auxiliava operações matemáticas.
- Não era um computador.

---

 John Napier

Criou os Bastões de Napier.

Objetivo:

- Facilitar multiplicações.
- Facilitar divisões.
- Organizar cálculos complexos.

---

 George Boole

Criou a Lógica Booleana.

Trabalha com dois estados:

- Verdadeiro
- Falso

Na computação:

- 1 = Verdadeiro
- 0 = Falso

Exemplo:

```text
Se senha correta:
    Entrar
Senão:
    Mostrar erro
```

---

 Hermann Hollerith

Criou máquinas que utilizavam cartões perfurados para processar informações.

Utilizado no censo dos Estados Unidos.

---

 Konrad Zuse

Desenvolveu uma das primeiras máquinas computacionais eletromecânicas.

---

 ENIAC

Primeiro computador eletrônico digital de uso geral.

Características:

- Ocupava uma sala inteira.
- Utilizava válvulas eletrônicas.
- Executava cálculos em alta velocidade.

---

 Arquitetura de Von Neumann

Modelo clássico dos computadores modernos.

Componentes:

- Entrada
- Processamento
- Memória
- Controle
- Saída

Modelo básico

```text
Entrada → Processamento → Saída
```

---

 Entrada, Processamento e Saída

 Entrada

Informações recebidas pelo sistema.

Exemplos:

- Teclado
- Mouse
- Microfone
- Arquivos
- Dados digitados

---

Processamento

Momento em que o computador trabalha os dados.

Exemplos:

- Cálculos
- Comparações
- Decisões
- Organização de informações

---

 Saída

Resultado gerado após o processamento.

Exemplos:

- Mensagem
- Relatório
- Arquivo
- Imagem
- Som

---

 Exemplo Completo

 Entrada

```text
10 e 20
```

 Processamento

```text
10 + 20
```

 Saída

```text
30
```

---

 Base Decimal

Sistema utilizado pelos seres humanos.

Utiliza 10 símbolos:

```text
0 1 2 3 4 5 6 7 8 9
```

Exemplo:

```text
235
```

Representação:

```text
2 × 100 = 200
3 × 10  = 30
5 × 1   = 5

Resultado = 235
```

---

 Sistema Binário

Computadores trabalham utilizando apenas:

```text
0 e 1
```

---

 Bit

Menor unidade de informação.

Pode armazenar:

```text
0 ou 1
```

Representações possíveis:

- Ligado/Desligado
- Verdadeiro/Falso
- Sim/Não

---

 Byte

Um conjunto de 8 bits.

```text
1 Byte = 8 Bits
```

Exemplo:

```text
01010101
```

---

 Conversão Decimal para Binário

Passos:

1. Dividir por 2.
2. Guardar o resto.
3. Continuar dividindo.
4. Ler os restos de baixo para cima.

 Exemplo

Converter:

```text
20
```

Divisões:

```text
20 ÷ 2 = 10 resto 0
10 ÷ 2 = 5  resto 0
5  ÷ 2 = 2  resto 1
2  ÷ 2 = 1  resto 0
1  ÷ 2 = 0  resto 1
```

Lendo de baixo para cima:

```text
10100
```

Resultado:

```text
20₁₀ = 10100₂
```

---

 Conversão Binário para Decimal

Exemplo:

```text
10110
```

Posições:

```text
1    0    1    1    0
16   8    4    2    1
```

Cálculo:

```text
1 × 16 = 16
0 × 8  = 0
1 × 4  = 4
1 × 2  = 2
0 × 1  = 0
```

Resultado:

```text
16 + 4 + 2 = 22
```

Portanto:

```text
10110₂ = 22₁₀
```

---

 Ordem das Operações (PEMDAS)

Ordem correta para resolver expressões:

1. Parênteses
2. Expoentes
3. Multiplicação
4. Divisão
5. Adição
6. Subtração

 Exemplo

```text
2 + 3 × 4
```

Primeiro:

```text
3 × 4 = 12
```

Depois:

```text
2 + 12 = 14
```

Resultado:

```text
14
```

---

 Exemplo com Parênteses

```text
(2 + 3) × 4
```

Primeiro:

```text
2 + 3 = 5
```

Depois:

```text
5 × 4 = 20
```

Resultado:

```text
20
```

---

 Matemática e Programação

A programação utiliza constantemente lógica matemática.

Exemplos:

```text
idade >= 18
```

```text
nota >= 6
```

```text
senha == senha_cadastrada
```

Essas expressões geram respostas:

- Verdadeiro
- Falso

---

 Algoritmo como Receita de Bolo

 Receita

 Entrada

- Farinha
- Ovos
- Leite
- Açúcar
- Fermento

 Processamento

Misturar os ingredientes e assar.

 Saída

Bolo pronto.

---

 Programação

 Entrada

Dois números.

 Processamento

Somar os números.

 Saída

Resultado da soma.

---

 Conceito Fundamental

O computador trabalha com:

- Instruções
- Dados
- Sistema binário

Nós usamos base decimal.

O computador entende apenas:

```text
0 e 1
```

A programação cria algoritmos que transformam:

```text
Entrada → Processamento → Saída
```

---

 Em Resumo

Aprendi que:

- A computação evoluiu do ábaco até os computadores modernos.
- George Boole criou a base da lógica utilizada na programação.
- O computador trabalha usando sistema binário.
- Bit é a menor unidade de informação.
- Byte é formado por 8 bits.
- Posso converter números entre decimal e binário.
- Algoritmos são sequências de passos para resolver problemas.
- Todo sistema segue o modelo Entrada → Processamento → Saída.

---

 Resumo Relâmpago

- Lógica de programação organiza o pensamento para resolver problemas.
- Algoritmo é uma sequência de passos.
- Todo sistema possui entrada, processamento e saída.
- O ábaco foi uma das primeiras ferramentas de cálculo.
- George Boole criou a lógica booleana.
- Computadores trabalham em binário.
- Binário utiliza apenas 0 e 1.
- Bit é a menor unidade de informação.
- Byte possui 8 bits.
- Conversões binárias utilizam potências de 2.
- PEMDAS define a ordem correta das operações matemáticas.
- Programação transforma entradas em saídas por meio de processamento.