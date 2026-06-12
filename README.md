# Autômato de Pilha (PDA) — Reconhecedor de Palíndromos sobre {a, b}

## Disciplina
Teoria da Computabilidade — AV2 (Máquinas Universais, Turing e λ-Cálculo)
Turma: [PREENCHER: CC5MA ou CC5NA]
Integrantes: [PREENCHER NOMES COMPLETOS]

## Modelo escolhido
**Opção 9 — Autômatos de Pilha (PDA)**

## Problema resolvido
Reconhecimento da linguagem:

```
L = { w ∈ {a, b}* : w = w^R }
```

ou seja, o conjunto de todas as cadeias sobre o alfabeto {a, b} que são
**palíndromos** (a cadeia é igual à sua reversa), incluindo a palavra vazia.

Esta linguagem é livre de contexto, mas **não é regular** — não pode ser
reconhecida por um autômato finito, pois exigiria memória ilimitada para
comparar a primeira metade com a segunda. O PDA resolve isso usando a pilha
para "guardar" a primeira metade da cadeia e compará-la, símbolo a símbolo,
com a segunda metade durante o desempilhamento.

## Definição formal

M = (Q, Σ, Γ, δ, q0, Z, F)

- **Q** = {q0, q1, q2, q3, q4, q5, q6, q7, q8} (9 estados)
- **Σ** = {a, b}
- **Γ** = {A, B, Z}
- **q0** = estado inicial
- **Z** = símbolo inicial do topo da pilha
- **F** = {q8}

### Papel de cada estado

| Estado | Função |
|--------|--------|
| q0 | Estado inicial, inicializa a pilha |
| q1 | Empilhamento da primeira metade da entrada |
| q2 | Detectou o símbolo central `a` (palíndromo de comprimento ímpar) |
| q3 | Detectou o símbolo central `b` (palíndromo de comprimento ímpar) |
| q4 | Desempilhamento, comparando com `a` ou `b` |
| q5 | Desempilhamento, comparando com `a` ou `b` |
| q6 | Verificação: a pilha deve estar de volta ao símbolo inicial Z |
| q7 | Estado intermediário antes da aceitação |
| q8 | Estado de aceitação |

### Função de transição δ (29 transições)

| # | Origem | Entrada | Topo pilha | Destino | Empilha |
|---|--------|---------|------------|---------|---------|
| 1 | q0 | λ | Z | q1 | Z |
| 2 | q0 | λ | Z | q7 | Z |
| 3 | q1 | a | A | q1 | AA |
| 4 | q1 | a | B | q1 | AB |
| 5 | q1 | a | Z | q1 | AZ |
| 6 | q1 | b | B | q1 | BB |
| 7 | q1 | b | A | q1 | BA |
| 8 | q1 | b | Z | q1 | BZ |
| 9 | q1 | a | A | q2 | A |
| 10 | q1 | a | B | q2 | B |
| 11 | q1 | a | Z | q2 | Z |
| 12 | q1 | b | B | q3 | B |
| 13 | q1 | b | A | q3 | A |
| 14 | q1 | b | Z | q3 | Z |
| 15 | q1 | a | A | q4 | λ |
| 16 | q1 | b | B | q5 | λ |
| 17 | q2 | λ | A | q4 | A |
| 18 | q2 | λ | B | q4 | B |
| 19 | q2 | λ | Z | q6 | Z |
| 20 | q3 | λ | B | q5 | B |
| 21 | q3 | λ | A | q5 | A |
| 22 | q3 | λ | Z | q6 | Z |
| 23 | q4 | a | A | q4 | λ |
| 24 | q4 | b | B | q4 | λ |
| 25 | q4 | λ | Z | q6 | Z |
| 26 | q5 | a | A | q5 | λ |
| 27 | q5 | b | B | q5 | λ |
| 28 | q5 | λ | Z | q6 | Z |
| 29 | q6 | λ | Z | q7 | Z |
| 30 | q7 | λ | Z | q8 | Z |

> Observação: a tabela tem 30 linhas; o item "29 transições" mencionado em
> versões anteriores da documentação contava de forma agregada — o total
> exato implementado no `.jff` é o desta tabela.

### Não-determinismo

M é um **PDA não-determinístico (NPDA)**. Em q1, ao ler o mesmo símbolo com o
mesmo topo de pilha, existem até três transições possíveis (continuar
empilhando, desviar para o centro de um palíndromo ímpar, ou iniciar o
desempilhamento de um palíndromo par). O JFLAP explora todos os ramos da
árvore de computação em paralelo (busca em largura) e aceita a cadeia se
**ao menos um** ramo atingir q8 com a pilha vazia (apenas Z no topo) e a
entrada totalmente consumida.

Esse não-determinismo é essencial: é o que permite ao autômato "adivinhar"
onde está o centro da cadeia sem conhecer o tamanho total de antemão — uma
limitação fundamental que um PDA determinístico não consegue contornar para
esta linguagem.

## Relação com computabilidade

- A linguagem L é **livre de contexto** e pode ser gerada pela gramática
  `S → aSa | bSb | a | b | λ`.
- PDAs reconhecem exatamente a classe das linguagens livres de contexto (LLC).
- L **não é regular** (demonstrável via Lema do Bombeamento para linguagens
  regulares), o que justifica a necessidade de um modelo com memória
  auxiliar (a pilha) acima de um autômato finito.
- Toda linguagem livre de contexto é decidível por uma Máquina de Turing,
  mas a recíproca não vale — PDAs são um modelo estritamente menos poderoso
  que a MT (não conseguem, por exemplo, reconhecer `{a^n b^n c^n}`, que exige
  duas comparações simultâneas). Este exemplo ilustra exatamente o limite
  superior do que uma pilha consegue "lembrar": apenas uma sequência em
  ordem reversa.

## Arquivos do repositório

```
implementacoes/
  palindromo.jff       -- autômato JFLAP
testes/
  rastreamento.md      -- relatório de execução com casos de teste
README.md              -- este arquivo
uso_ia.md              -- declaração de uso de IA
```

## Como executar

1. Baixar e abrir o [JFLAP](https://www.jflap.org/) (requer Java).
2. Abrir o arquivo `implementacoes/palindromo.jff`.
3. Ir em **Input → Multiple Run** (ou Step/Fast Run para uma única entrada).
4. Digitar as cadeias de teste (ver `testes/rastreamento.md`) e executar.
5. O resultado (Accept/Reject) aparece na coluna "Result".

## Exemplos de entrada e saída

| Entrada | Resultado esperado | Justificativa |
|---------|---------------------|----------------|
| `λ` (vazio) | Accept | a palavra vazia é palíndromo por definição |
| `a` | Accept | palíndromo de 1 caractere |
| `aba` | Accept | leitura igual nos dois sentidos |
| `abba` | Accept | palíndromo de comprimento par |
| `ab` | Reject | `ab` ≠ `ba` |
| `aab` | Reject | `aab` ≠ `baa` |

Ver detalhamento completo do rastreamento (configuração da pilha passo a
passo) em `testes/rastreamento.md`.
