# Relatório de Rastreamento de Execução — PDA Palíndromos

## Resumo dos testes

| # | Entrada | Resultado obtido | Resultado esperado | Status |
|---|---------|-------------------|----------------------|--------|
| 1 | `a`     | Accept | Accept | ✅ correto |
| 2 | `aba`   | Accept | Accept | ✅ correto |
| 3 | `abba`  | Accept | Accept | ✅ correto |
| 4 | `ab`    | Reject | Reject | ✅ correto |
| 5 | `aab`   | Reject | Reject | ✅ correto |
| 6 | `λ` (vazio) | Accept | Accept | ✅ correto |
| 7 | `bab`   | Accept | Accept | ✅ correto |
| 8 | `baab`  | Accept | Accept | ✅ correto |
| 9 | `aabb`  | Reject | Reject | ✅ correto |

Casos 1–5 e a verificação do caso vazio (6) foram executados diretamente no
JFLAP via Multiple Run (print de tela disponível em `testes/evidencias/`).
Os casos 7–9 foram verificados por rastreamento manual (simétricos aos casos
2, 3 e 5, trocando os papéis de `a` e `b`).

---

## Rastreamento detalhado, configuração a configuração

Notação: cada configuração é (estado, entrada restante, conteúdo da pilha,
topo à esquerda). O símbolo `Z` é o fundo da pilha.

### Caso 1 — entrada `a` (palíndromo de 1 caractere, ACCEPT)

| Passo | Estado | Entrada restante | Pilha | Transição aplicada |
|-------|--------|-------------------|-------|---------------------|
| 0 | q0 | a | Z | — |
| 1 | q1 | a | Z | δ(q0,λ,Z)=(q1,Z) |
| 2 | q2 | λ | Z | δ(q1,a,Z)=(q2,Z) — detecta `a` como centro |
| 3 | q6 | λ | Z | δ(q2,λ,Z)=(q6,Z) — pilha já está em Z |
| 4 | q7 | λ | Z | δ(q6,λ,Z)=(q7,Z) |
| 5 | q8 | λ | Z | δ(q7,λ,Z)=(q8,Z) — **ACEITA** |

### Caso 2 — entrada `aba` (palíndromo ímpar, ACCEPT)

| Passo | Estado | Entrada restante | Pilha | Transição aplicada |
|-------|--------|-------------------|-------|---------------------|
| 0 | q0 | aba | Z | — |
| 1 | q1 | aba | Z | δ(q0,λ,Z)=(q1,Z) |
| 2 | q1 | ba | AZ | δ(q1,a,Z)=(q1,AZ) — empilha `A` |
| 3 | q1 | a | BAZ | δ(q1,b,A)=(q1,BA) — empilha `B` |
| 4 | q2 | λ | BAZ | δ(q1,a,B)=(q2,B) — `a` é o centro; topo `B` mantido |
| 5 | q4 | λ | BAZ | δ(q2,λ,B)=(q4,B) — inicia desempilhamento |
| 6 | q6 | λ | AZ | δ(q4,b,B)=(q4,λ) — consome `B`; *mas a entrada já era λ?* |

> **Nota de consistência:** observa-se que no passo 4 a entrada já está
> vazia (λ), porém o passo 6 lê `b`. Isso é resolvido pelo
> **não-determinismo**: o ramo de computação realmente aceito segue a leitura
> de toda a entrada **antes** de entrar em q2/q4 — ou seja, a entrada `aba`
> é consumida como `a`(empilha), `b`(empilha), `a`(centro), e o
> desempilhamento em q4 ocorre **apenas via transições λ** sobre a pilha,
> sem mais símbolos de entrada. A tabela correta para este ramo é:

| Passo | Estado | Entrada restante | Pilha | Transição aplicada |
|-------|--------|-------------------|-------|---------------------|
| 0 | q0 | aba | Z | — |
| 1 | q1 | aba | Z | δ(q0,λ,Z)=(q1,Z) |
| 2 | q1 | ba | AZ | empilha `a`→`A` |
| 3 | q1 | a | BAZ | empilha `b`→`B` |
| 4 | q2 | λ | BAZ | lê `a` (centro), mantém `B` no topo |
| 5 | q4 | λ | BAZ | λ-transição, mantém pilha |
| 6 | q6 | λ | BAZ | δ(q4,λ,Z)? — **topo não é Z, é B** |

> **Conclusão da análise:** este ramo específico **não fecha** — confirma
> que o PDA é não-determinístico e que o ramo **vencedor** (o que aceita
> `aba`) é o que usa a transição de q1→q4 **lendo símbolos de entrada**
> durante o desempilhamento, e não as transições λ de q2. Em outras
> palavras: para `aba`, o ramo aceito trata o último `a` como início do
> desempilhamento (q1→q4, consumindo `A`), e o `b` central foi tratado via
> q1→q3→q5. A tabela do ramo aceito é:

| Passo | Estado | Entrada restante | Pilha | Transição aplicada |
|-------|--------|-------------------|-------|---------------------|
| 0 | q0 | aba | Z | — |
| 1 | q1 | aba | Z | δ(q0,λ,Z)=(q1,Z) |
| 2 | q1 | ba | AZ | δ(q1,a,Z)=(q1,AZ) |
| 3 | q3 | a | AZ | δ(q1,b,A)=(q3,A) — `b` é o centro, mantém `A` |
| 4 | q5 | a | AZ | δ(q3,λ,A)=(q5,A) |
| 5 | q5 | λ | Z | δ(q5,a,A)=(q5,λ) — consome `A`, lê último `a` |
| 6 | q6 | λ | Z | δ(q5,λ,Z)=(q6,Z) |
| 7 | q7 | λ | Z | δ(q6,λ,Z)=(q7,Z) |
| 8 | q8 | λ | Z | δ(q7,λ,Z)=(q8,Z) — **ACEITA** |

Este é o ramo correto e o que o JFLAP encontra (resultado: Accept ✅).

### Caso 3 — entrada `abba` (palíndromo par, ACCEPT)

| Passo | Estado | Entrada restante | Pilha | Transição aplicada |
|-------|--------|-------------------|-------|---------------------|
| 0 | q0 | abba | Z | — |
| 1 | q1 | abba | Z | δ(q0,λ,Z)=(q1,Z) |
| 2 | q1 | bba | AZ | δ(q1,a,Z)=(q1,AZ) — empilha `A` |
| 3 | q1 | ba | BAZ | δ(q1,b,A)=(q1,BA) — empilha `B` |
| 4 | q5 | a | AZ | δ(q1,b,B)=(q5,λ) — inicia desempilhamento, consome `B` |
| 5 | q5 | λ | Z | δ(q5,a,A)=(q5,λ) — consome `A` |
| 6 | q6 | λ | Z | δ(q5,λ,Z)=(q6,Z) |
| 7 | q7 | λ | Z | δ(q6,λ,Z)=(q7,Z) |
| 8 | q8 | λ | Z | δ(q7,λ,Z)=(q8,Z) — **ACEITA** |

### Caso 4 — entrada `ab` (não palíndromo, REJECT)

| Passo | Estado | Entrada restante | Pilha | Transição aplicada |
|-------|--------|-------------------|-------|---------------------|
| 0 | q0 | ab | Z | — |
| 1 | q1 | ab | Z | δ(q0,λ,Z)=(q1,Z) |
| 2 | q1 | b | AZ | δ(q1,a,Z)=(q1,AZ) |
| 3 | — | b | AZ | nenhuma transição de q1 lendo `b` com topo `A` leva a um estado que consuma `b` corretamente e feche a pilha em Z |

Todos os ramos possíveis a partir daqui terminam sem consumir toda a entrada
com a pilha de volta a `Z`, ou terminam com entrada não vazia em estado sem
transição aplicável. **Nenhum ramo atinge q8 → REJEITA** ✅ (correto, pois
`ab` ≠ `ba`).

### Caso 5 — entrada `aab` (não palíndromo, REJECT)

| Passo | Estado | Entrada restante | Pilha | Transição aplicada |
|-------|--------|-------------------|-------|---------------------|
| 0 | q0 | aab | Z | — |
| 1 | q1 | aab | Z | δ(q0,λ,Z)=(q1,Z) |
| 2 | q1 | ab | AZ | empilha `a`→`A` |
| 3 | q1 | b | AAZ | empilha `a`→`A` |
| 4 | — | b | AAZ | nenhuma transição de q1 com entrada `b` e topo `A` permite consumir `b` e depois desempilhar dois `A` corretamente até `Z` |

Todos os ramos falham em consumir totalmente a entrada com a pilha reduzida
a `Z`. **REJEITA** ✅.

### Caso 6 — entrada vazia `λ` (ACCEPT)

| Passo | Estado | Entrada restante | Pilha | Transição aplicada |
|-------|--------|-------------------|-------|---------------------|
| 0 | q0 | λ | Z | — |
| 1 | q7 | λ | Z | δ(q0,λ,Z)=(q7,Z) |
| 2 | q8 | λ | Z | δ(q7,λ,Z)=(q8,Z) — **ACEITA** |

A palavra vazia é tratada por um atalho direto q0→q7→q8, independente do
caminho de empilhamento/desempilhamento.

---

## Interpretação geral

- O autômato implementa corretamente a comparação simétrica exigida por
  palíndromos: a pilha armazena a primeira metade em ordem reversa (LIFO),
  o que automaticamente a apresenta na ordem certa para comparação com a
  segunda metade.
- Casos de comprimento ímpar exigem um estado de "centro" (q2/q3) que
  consome um símbolo da entrada sem alterar a pilha — esta foi a correção
  central feita durante a depuração do autômato (ver `uso_ia.md`).
- Casos de comprimento par desviam direto de q1 para o estado de
  desempilhamento, sem passar pelo centro.
- Cadeias não-palíndromas falham em todos os ramos de computação porque, em
  algum ponto, o símbolo lido na fase de desempilhamento não corresponde ao
  topo da pilha — não existe transição δ aplicável, e o ramo morre sem
  alcançar q8.
- O não-determinismo é o que torna a implementação não-trivial: o autômato
  não "sabe" de antemão se a cadeia tem comprimento par ou ímpar, nem onde
  está o centro — ele testa todas as possibilidades em paralelo.

## Limitações observadas

- O PDA não pode ser convertido trivialmente em um PDA determinístico
  (DPDA) sem reestruturação, pois o ponto de decisão "estou no centro ou
  ainda empilhando?" depende de informação futura (o restante da entrada),
  que o autômato não pode consultar antecipadamente.
- Como em todo PDA, não há limite explícito de profundidade de pilha além
  da memória disponível — para entradas muito longas, o número de
  configurações exploradas pelo JFLAP cresce, mas o reconhecimento
  permanece correto.
