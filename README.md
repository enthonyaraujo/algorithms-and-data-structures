# Linguagem C & Estruturas de Dados

Repositório de anotações conceituais, mapas de aprendizado e implementações práticas das disciplinas de **Algoritmos e Programação I** e **Estruturas de Dados (1 e 2)** do curso de Engenharia de Computação da **UFERSA (Universidade Federal Rural do Semi-Árido — Campus Pau dos Ferros)**.

Este repositório é estruturado como um cofre do **[Obsidian](https://obsidian.md)**, com suporte nativo a diagramas em Mermaid, fórmulas matemáticas em KaTeX ($...$) e referências cruzadas entre conceitos.

---

## 🗺️ Mapa de Aprendizado

| Módulo | Conteúdo Principal | Teoria | Prática / Códigos |
| :--- | :--- | :--- | :--- |
| **01. Fundamentos e Lógica** | Tipos primitivos, operadores, controle de fluxo, vetores, matrizes e funções (C23) | [01 - Fundamentos e Lógica](01-logica-fundamentos/01%20-%20Fundamentos%20e%20L%C3%B3gica.md) | [Códigos](01-logica-fundamentos/src/) |
| **02. Estruturas de Dados 1** | Ponteiros, alocação dinâmica (`malloc`/`free`), `struct`, listas encadeadas, pilhas e filas | [02 - Estruturas de Dados 1](02-estruturas-de-dados-1/02%20-%20Estruturas%20de%20Dados%201.md) | [Implementações](02-estruturas-de-dados-1/src/) • [Projetos](02-estruturas-de-dados-1/projetos/) |
| **03. Estruturas de Dados 2** | Árvores binárias, percursos, árvores binárias de busca (BST), tabelas de dispersão e grafos | [03 - Estruturas de Dados 2](03-estruturas-de-dados-2/03%20-%20Estruturas%20de%20Dados%202.md) | [Implementações](03-estruturas-de-dados-2/src/) • [Projetos](03-estruturas-de-dados-2/projetos/) |

---

## 📂 Organização do Repositório

```text
c_lang/
├── 00-exercicios/                 # Exercícios complementares
├── 01-logica-fundamentos/         # Sintaxe, operadores, escopo e desafios de lógica
│   ├── 01 - Fundamentos e Lógica.md
│   └── src/                       # Códigos-fonte e soluções dos desafios
├── 02-estruturas-de-dados-1/       # Memória física, ponteiros e estruturas lineares
│   ├── 02 - Estruturas de Dados 1.md
│   ├── assets/                    # Diagramas e imagens conceituais
│   ├── src/                       # Implementações em C (listas, pilhas, filas)
│   └── projetos/                  # Trabalhos de AED I
│       └── auto-repair-shop/       # Sistema de gerenciamento de oficina mecânica
├── 03-estruturas-de-dados-2/       # Estruturas hierárquicas e avançadas
│   ├── 03 - Estruturas de Dados 2.md
│   ├── src/                       # Implementações em C (árvores binárias e BST)
│   └── projetos/                  # Trabalhos do Laboratório de AED II
│       ├── biblioteca_ibge/        # Grafos, municípios e rotas
│       └── hash_table/             # Tabela hash e análise experimental
└── .obsidian/                     # Preferências do cofre Obsidian
```

---

## Projetos — AED I

| Projeto | Conteúdo |
| :--- | :--- |
| [Oficina mecânica](02-estruturas-de-dados-1/projetos/auto-repair-shop/) | Cadastro de clientes e veículos, gerenciamento de ordens de serviço, relatórios, validações e persistência em arquivos. |

O projeto mantém seus códigos, manual de uso e créditos acadêmicos originais. Consulte o [manual de uso](02-estruturas-de-dados-1/projetos/auto-repair-shop/Manual_de_Uso_Sistema_de_Gerenciamento_para_Oficina_Mec%C3%A2nica.pdf) para instruções detalhadas.

---

## Projetos — Laboratório de AED II

| Projeto | Conteúdo |
| :--- | :--- |
| [Biblioteca IBGE](03-estruturas-de-dados-2/projetos/biblioteca_ibge/) | Consulta de municípios, teoria dos grafos, distâncias, caminhos mínimos (Dijkstra) e caixeiro viajante. |
| [Tabela hash](03-estruturas-de-dados-2/projetos/hash_table/) | Tabela de capacidade fixa, hash por dobra, sondagem linear, índice de palavras e experimentos de desempenho. |

Os dois projetos mantêm seus códigos, documentação, Makefiles e créditos acadêmicos originais. Consulte o README de cada projeto para conhecer suas instruções de uso.

Para compilar separadamente a partir da raiz do repositório:

```bash
make -C 03-estruturas-de-dados-2/projetos/biblioteca_ibge all
make -C 03-estruturas-de-dados-2/projetos/hash_table all
```

---

## 🛠️ Compilação e Execução

Para compilar os programas em C utilizando o compilador GCC:

```bash
# Compilação com avisos rigorosos e padrão moderno
gcc -Wall -Wextra -std=c23 caminho/do/arquivo.c -o programa

# Execução do binário
./programa
```
