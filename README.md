# Estruturas de Dados em Python

Repositório de estudos e implementações práticas de estruturas de dados fundamentais, gerenciamento de memória e resolução de problemas reais em Python.

![Estrutura de Dados](assets/5b900809-4057-4edf-ace1-92a4464c6075.png)

## Objetivo

Consolidar os fundamentos de algoritmos e estruturas de dados por meio de explicações teóricas e scripts executáveis em Python, cobrindo desde alocação de memória até estruturas lineares (listas, filas e pilhas) e um estudo de caso de atendimento técnico.

## Arquitetura e Organização do Repositório

```mermaid
flowchart LR
    A["EstruturasDeDados"] --> B["Introdução"]
    A --> C["Definição-Importância"]
    A --> D["Conceitos-Fundamentais"]
    D --> D1["Alocação-Estática"]
    D --> D2["Alocação-Dinâmica"]
    A --> E["Estruturas-Lineares"]
    E --> E1["Listas"]
    E --> E2["Filas"]
    E --> E3["Pilhas"]
    A --> F["PROBLEMA_PRATICO.py (Fila de Suporte)"]
```

Cada diretório contém documentação (`README.md`) e exemplos práticos em Python (`exemplo.py`).

## Como Rodar Localmente

Pré-requisito: **Python 3.10+**

```bash
git clone https://github.com/OLIVEIRA028/EstruturasDeDados.git
cd EstruturasDeDados

# Executar a aplicação prática de fila de chamados (FIFO)
python3 PROBLEMA_PRATICO.py
```

Para executar um exemplo específico de estrutura linear:

```bash
python3 Estruturas-Lineares/Filas/exemplo.py
```

## Exemplos de Uso

O arquivo `PROBLEMA_PRATICO.py` implementa a classe `SuporteTecnico` utilizando `collections.deque` para gerenciar chamados em ordem FIFO (*First-In, First-Out*):

```python
suporte = SuporteTecnico()
suporte.adicionar_chamado("Problema de conexão")
suporte.adicionar_chamado("Erro no sistema")
suporte.visualizar_fila()   # ['Problema de conexão', 'Erro no sistema']
suporte.atender_chamado()   # Atendendo chamado: Problema de conexão
```

## Referências

- Cormen, T. H., Leiserson, C. E., Rivest, R. L., & Stein, C. — *Introduction to Algorithms*. MIT Press.
- Goodrich, M. T., & Tamassia, R. — *Data Structures and Algorithms in Python*. Wiley.
- Sedgewick, R., & Wayne, K. — *Algorithms*. Addison-Wesley.
- Aho, A. V., Hopcroft, J. E., & Ullman, J. D. — *Data Structures and Algorithms*. Addison-Wesley.
- Knuth, D. E. — *The Art of Computer Programming*. Addison-Wesley.
- Carvalho, T. L. — *Estruturas de Dados: Domine as práticas essenciais em C, Java, C#, Python e JavaScript*. Casa do Código.
