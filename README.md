# Linguagem C — Lógica de Programação e Estruturas de Dados

Repositório acadêmico de materiais de estudo, exercícios e projetos desenvolvidos ao longo das disciplinas de Algoritmos e Programação I, Algoritmos e Estruturas de Dados I (AED I) e Algoritmos e Estruturas de Dados II (AED II).

| Informação | Descrição |
| :--- | :--- |
| Instituição | Universidade Federal Rural do Semi-Árido (UFERSA) |
| Campus | Pau dos Ferros |
| Curso | Engenharia de Computação |
| Linguagem | C |

## Acesso pelo navegador

[Portal de estudos](https://enthonyaraujo.github.io/algorithms-and-data-structures/).

O portal utiliza os mesmos arquivos Markdown deste repositório. Para publicar, configure Settings > Pages > Deploy from a branch > main > / (root). O Obsidian continua utilizando a raiz do repositório como cofre, sem duplicação das anotações. O portal lê diretamente os arquivos Markdown, com suporte a tabelas, imagens, fórmulas KaTeX, diagramas Mermaid, índice de tópicos e busca. Os documentos adicionais dos projetos estão disponíveis no menu lateral.

## Conteúdo

Os materiais estão organizados por disciplina, com anotações teóricas em Markdown, exemplos de código e projetos práticos.

| Módulo | Assuntos | Material |
| :--- | :--- | :--- |
| **01. Lógica de Programação** | Tipos de dados, operadores, estruturas de controle, vetores, matrizes e funções. | [Anotações](01-logica-fundamentos/01%20-%20Fundamentos%20e%20L%C3%B3gica.md) · [Códigos](01-logica-fundamentos/src/) |
| **02. AED I** | Ponteiros, alocação dinâmica, estruturas, listas encadeadas, pilhas e filas. | [Anotações](02-estruturas-de-dados-1/02%20-%20Estruturas%20de%20Dados%201.md) · [Projetos](02-estruturas-de-dados-1/projetos/) |
| **03. AED II** | Árvores binárias, árvores de busca, percursos, tabelas hash e grafos. | [Anotações](03-estruturas-de-dados-2/03%20-%20Estruturas%20de%20Dados%202.md) · [Códigos](03-estruturas-de-dados-2/src/) · [Projetos](03-estruturas-de-dados-2/projetos/) |

Os [exercícios complementares](00-exercicios/) reúnem implementações destinadas à prática dos conceitos estudados.

## Projetos acadêmicos

| Disciplina | Projeto | Descrição |
| :--- | :--- | :--- |
| AED I | [Sistema de oficina mecânica](02-estruturas-de-dados-1/projetos/auto-repair-shop/) | Gerenciamento de clientes, veículos e ordens de serviço, com validação de dados, relatórios e persistência em arquivos. |
| AED II | [Biblioteca IBGE](03-estruturas-de-dados-2/projetos/biblioteca_ibge/) | Consulta de municípios brasileiros, distâncias geográficas, grafos, algoritmo de Dijkstra e problema do caixeiro viajante. |
| AED II | [Tabela hash](03-estruturas-de-dados-2/projetos/hash_table/) | Implementação de tabela hash com capacidade fixa, função hash por dobra, sondagem linear, indexação de palavras e análise experimental. |

Cada projeto possui documentação própria, código-fonte e os créditos de seus respectivos autores. Os materiais complementares incluem o [manual da oficina mecânica](02-estruturas-de-dados-1/projetos/auto-repair-shop/Manual_de_Uso_Sistema_de_Gerenciamento_para_Oficina_Mec%C3%A2nica.pdf), o [relatório da Biblioteca IBGE](03-estruturas-de-dados-2/projetos/biblioteca_ibge/RELATORIO.md) e a [apresentação sobre tabelas hash](03-estruturas-de-dados-2/projetos/hash_table/slides/main.pdf).

## Estrutura do repositório

```text
algorithms-and-data-structures/
├── 00-exercicios/
├── 01-logica-fundamentos/
│   ├── 01 - Fundamentos e Lógica.md
│   └── src/
├── 02-estruturas-de-dados-1/
│   ├── 02 - Estruturas de Dados 1.md
│   ├── assets/
│   ├── src/
│   └── projetos/
│       └── auto-repair-shop/
├── 03-estruturas-de-dados-2/
│   ├── 03 - Estruturas de Dados 2.md
│   ├── src/
│   └── projetos/
│       ├── biblioteca_ibge/
│       └── hash_table/
├── site/                           # Estilos e lógica do portal
├── index.html                     # Entrada do GitHub Pages
├── .nojekyll                       # Publicação estática sem Jekyll
├── .obsidian/
├── .gitignore
└── README.md
```

## Compilação e execução

### Pré-requisitos

- Compilador GCC.
- GNU Make para os projetos que possuem Makefile.
- Git para obter uma cópia local do repositório (opcional).

```bash
git clone https://github.com/enthonyaraujo/algorithms-and-data-structures.git
cd algorithms-and-data-structures
```

### Programas individuais

Compile os exemplos isolados utilizando o padrão C adequado ao código. Para os exemplos em C23, utilize uma versão do GCC compatível:

```bash
gcc -Wall -Wextra -std=c23 caminho/do/arquivo.c -o programa.out
./programa.out
```

### Sistema de oficina mecânica (AED I)

A partir da raiz do repositório:

```bash
cd 02-estruturas-de-dados-1/projetos/auto-repair-shop
gcc -Wall -Wextra -std=gnu11 -Iinclude src/*.c -o oficina.out
./oficina.out
```

Execute o programa na pasta do projeto para garantir o acesso ao diretório `data/`.

### Biblioteca IBGE (AED II)

A partir da raiz do repositório:

```bash
cd 03-estruturas-de-dados-2/projetos/biblioteca_ibge
make all
make help
```

Consulte as [instruções de uso da biblioteca](03-estruturas-de-dados-2/projetos/biblioteca_ibge/docs/como_usar.md) para conhecer os exercícios e seus requisitos.

### Tabela hash (AED II)

A partir da raiz do repositório:

```bash
cd 03-estruturas-de-dados-2/projetos/hash_table
make all
./hashapp
```

Para executar e salvar os resultados dos experimentos:

```bash
make run
```

## Visualização dos materiais

As anotações podem ser consultadas diretamente no GitHub ou localmente pelo [Obsidian](https://obsidian.md/). Para utilizar o Obsidian, abra a pasta `algorithms-and-data-structures` como um cofre. Os materiais incluem fórmulas matemáticas em LaTeX, diagramas Mermaid e imagens de apoio.

### Pré-visualização local

Para consultar o portal sem publicar, execute na raiz do repositório:

```bash
python3 -m http.server 8000
```

Acesse `http://localhost:8000/`. O portal carrega os Markdown diretamente, portanto precisa de um servidor HTTP (não deve ser aberto com `file://`). As bibliotecas de renderização são carregadas por CDN, com versões fixadas.

As notas originais permanecem compatíveis com o Obsidian. Para adicionar uma nota à navegação principal, inclua seu caminho no catálogo `pages` em `site/app.js`. Links Markdown relativos entre notas também são reconhecidos pelo leitor.
