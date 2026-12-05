# Union-Find — Conjuntos Disjuntos

## Identificação acadêmica

| Campo | Informação |
| --- | --- |
| Aluno | Fábio de Souza Ferraz Filho |
| Matrícula | 20250018539 |
| Disciplina | Estrutura de Dados I |
| Período | 2026.2 |
| Professor | Daniel Faustino Lacerda de Souza |
| Avaliação | Terceira avaliação — Projeto Final Individual |
| Algoritmo | Algoritmo 16 — Union-Find (Conjuntos Disjuntos) |
| Linguagem | C |
| Prazo de entrega | 11/12/2026 |

## Sobre o projeto

Este repositório reúne o projeto final da disciplina de Estrutura de Dados I. O objetivo do trabalho é estudar e implementar o algoritmo Union-Find em C.

## Objetivo do algoritmo

Union-Find mantém uma coleção de conjuntos disjuntos. A estrutura permite unir conjuntos e identificar a qual conjunto pertence um elemento. Em um problema de conectividade, dois elementos estão conectados quando pertencem ao mesmo conjunto. [CP-Algorithms — Disjoint Set Union](https://cp-algorithms.com/data_structures/disjoint_set_union.html)

## Requisitos da implementação

- Manter a coleção de conjuntos como uma floresta de árvores.
- Ler uma sequência de ligações entre elementos.
- Informar a quantidade de grupos após cada ligação.
- Responder, após todas as ligações, a consultas sobre a conectividade entre dois elementos.
- Utilizar união por tamanho.
- Utilizar compressão de caminho.
- Organizar o Union-Find como um Tipo Abstrato de Dados (TAD).
- Separar a interface do TAD em um arquivo `.h` e a implementação em um arquivo `.c`.
- Utilizar apenas as bibliotecas permitidas, sem recorrer a bibliotecas externas de estruturas de dados prontas.
- Permitir que o professor utilize suas próprias entradas.

## Estrutura do repositório

```text
union-find-ed1/
├── src/
│   ├── main.c
│   └── union_find.c
├── include/
│   └── union_find.h
├── examples/
│   ├── entrada.txt
│   └── saida_esperada.txt
├── README.md
└── .gitignore
```

| Arquivo | Responsabilidade |
| --- | --- |
| `src/main.c` | Programa principal, responsável pela leitura das entradas, pelo processamento das operações e pela apresentação dos resultados. |
| `src/union_find.c` | Implementação do TAD Union-Find. |
| `include/union_find.h` | Interface pública do TAD Union-Find. |
| `examples/entrada.txt` | Exemplo de entrada para demonstrar o funcionamento do programa. |
| `examples/saida_esperada.txt` | Saída correspondente ao exemplo de entrada. |
| `README.md` | Documentação acadêmica e técnica do projeto. |
| `.gitignore` | Regras para os arquivos que devem ficar fora do versionamento. |

## Compilação

A compilação somente estará disponível após a implementação do código. O comando previsto, a partir da raiz do repositório, é o seguinte.

```bash
gcc -std=c11 -Wall -Wextra -Wpedantic -Iinclude src/main.c src/union_find.c -o union_find
```

## Execução

O programa ainda não está implementado. O comando previsto para executá-lo, após a compilação, é o seguinte.

```bash
./union_find
```

## Formato da entrada

O formato da entrada será definido e documentado posteriormente.

## Exemplo de entrada

O exemplo de entrada será adicionado posteriormente em `examples/entrada.txt`.

## Saída esperada

A saída esperada será adicionada posteriormente em `examples/saida_esperada.txt`.

## Complexidade computacional

Esta seção será preenchida com a análise de tempo e espaço após a implementação.

## Vídeo de apresentação

O link do vídeo de apresentação será adicionado após a gravação.

## Referências

- Robert Sedgewick e Kevin Wayne. *Algorithms*, 4ª edição, seção 1.5.
- [CP-Algorithms — Disjoint Set Union](https://cp-algorithms.com/data_structures/disjoint_set_union.html).

Caso algum código do repositório `exemplosed1` seja reaproveitado futuramente, sua origem deverá ser citada nesta seção.

## Status do projeto

O projeto está em fase inicial de organização. A publicação do repositório no GitHub está pendente.

- [ ] Criação do repositório.
- [x] Organização da estrutura de arquivos.
- [x] Documentação inicial.
- [ ] Definição do formato de entrada.
- [ ] Definição da interface do TAD.
- [ ] Implementação do Union-Find.
- [ ] Implementação da união por tamanho.
- [ ] Implementação da compressão de caminho.
- [ ] Implementação das consultas de conectividade.
- [ ] Testes e validação.
- [ ] Documentação final.
- [ ] Gravação do vídeo.
- [ ] Entrega do projeto.
