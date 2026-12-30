# Inteligência Artificial (INF01048 — UFRGS)

Trabalhos e implementações desenvolvidos para a disciplina de **Inteligência Artificial (INF01048)** da Universidade Federal do Rio Grande do Sul (**UFRGS**).

## Conteúdo

- **`trabalho1 - busca/`** — Implementação de algoritmos clássicos de busca em grafo (**DFS**, **BFS**, **UCS** e **A\***) e heurísticas no ambiente Pac-Man (baseado no projeto *UC Berkeley CS188*).
- **[`relatorio.md`](./relatorio.md)** — Relatório técnico do Trabalho 1 com análise das implementações e comandos de teste.
- **`Descrição do Trabalho.pdf`** — Enunciado oficial da atividade.

## Como executar (Trabalho 1 — Busca)

```bash
cd "trabalho1 - busca"

# Rodar o autograder
python autograder.py

# Visualizar agentes no labirinto
python pacman.py -l mediumMaze -p SearchAgent -a fn=dfs
python pacman.py -l mediumMaze -p SearchAgent -a fn=bfs
python pacman.py -l mediumMaze -p SearchAgent -a fn=astar
```

## Licença

Distribuído sob a licença MIT. Consulte [`LICENSE`](./LICENSE) para mais informações.
