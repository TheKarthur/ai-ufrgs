# Relatório Trabalho 1 - Busca

**Discentes:** Arthur Padilha e Roberto Orlandini
**Professor:** Lucas Pessutto
**Disciplina:** INF01048 - Inteligência Artificial

---

## 1. Métodos de Busca Genéricos (Tarefas 1 a 4)

Implementamos os algoritmos de busca no `search.py`, todos seguindo busca em grafo (mantendo um `visited` pra não expandir o mesmo estado duas vezes e evitar loop).

Comandos do autograder:
```bash
python autograder.py -q q1
python autograder.py -q q2
python autograder.py -q q3
python autograder.py -q q4
```

Comandos para visualização gráfica no labirinto:
```bash
python pacman.py -l mediumMaze -p SearchAgent -a fn=dfs
python pacman.py -l mediumMaze -p SearchAgent -a fn=bfs
python pacman.py -l mediumMaze -p SearchAgent -a fn=ucs
python pacman.py -l mediumMaze -p SearchAgent -a fn=astar,heuristic=manhattanHeuristic
```

O DFS foi o mais simples de implementar, usando pilha pra ir sempre pro nó mais profundo até dar de cara com um beco sem saída e voltar. No `mediumMaze` ele acha um caminho, mas longe de ser o melhor: 246 passos, expandindo 269 nós. Dá pra ver visualmente que o Pacman fica meio perdido andando em várias direções antes de achar a comida.

BFS já resolve isso usando uma fila (`util.Queue`), garantindo que o primeiro caminho encontrado é o mais curto em número de ações. No mesmo mapa, achou os 68 passos ótimos, expandindo os mesmos 269 nós que o DFS (faz sentido, já que sem heurística os dois exploram bastante o espaço de forma parecida).

UCS troca a fila simples por uma fila de prioridade (`util.PriorityQueue`) ordenada pelo custo acumulado. Como no Pacman todo movimento custa 1, o resultado empata com o BFS: 68 passos, 269 nós expandidos. A diferença só aparece de verdade quando os custos das ações não são uniformes.

O ganho real vem no A*, que usa $f(n) = g(n) + h(n)$ pra guiar a busca na direção do objetivo em vez de expandir "às cegas". Com a heurística de Manhattan, ele chega no mesmo caminho ótimo de 68 passos, mas expandindo só 221 nós, bem menos que BFS e UCS. Dá pra perceber que a heurística realmente ajuda a evitar expandir nós que não levam a lugar nenhum.

---

## 2. Heurística da Comida (`foodHeuristic` - Tarefa 7)

Essa foi a parte mais chata do trabalho. O objetivo aqui é o Pacman comer todas as comidas do mapa no menor número de passos possível.

Comandos para execução e visualização gráfica:
```bash
python pacman.py -l testSearch -p AStarFoodSearchAgent
python pacman.py -l trickySearch -p AStarFoodSearchAgent
python autograder.py -q q7
```

Nossa primeira ideia foi montar uma Árvore Geradora Mínima (MST, com Prim) incluindo a posição do Pacman junto com todas as comidas restantes como vértices, usando a distância real de labirinto (`mazeDistance`, calculada via BFS) como peso das arestas. Fazia sentido na cabeça, mas o autograder reprovou nos testes de consistência e a gente não entendia muito bem o porquê, já que o caminho parecia certo.

Usamos IA pra ajudar a entender o que estava acontecendo. O problema é que colocar o Pacman dentro da MST faz ele virar um nó de junção do grafo. Aí quando ele anda em direção a uma comida, a distância dele até outras comidas em direções opostas aumenta, e isso faz o valor da MST oscilar de um jeito que não é monótono entre estados vizinhos, ou seja, viola a condição de consistência (h(s) <= custo do passo + h(s')).

A solução foi separar o cálculo em duas partes:

1. Distância mínima de labirinto do Pacman até a comida mais próxima.
2. Custo da MST calculada só com as comidas restantes, sem contar o Pacman.

$$h(s) = \min_{f \in \text{comidas}} \text{mazeDistance}(\text{Pacman}, f) + \text{MST}(\text{comidas})$$

Isso é admissível porque o Pacman vai ter que andar até pelo menos uma comida de qualquer jeito, e a partir dali o custo mínimo pra conectar o resto é dado pela MST. E fica consistente porque a posição do Pacman só afeta o primeiro termo (a distância até a comida mais próxima), que muda no máximo 1 a cada passo dado.

Ainda achamos meio contraintuitivo ter que tirar o Pacman da MST pra funcionar, mas depois de entender a lógica fez sentido.

Como cada `mazeDistance` roda uma BFS por baixo dos panos, chamar isso toda hora deixaria a busca lenta. Pra resolver, guardamos as distâncias já calculadas num dicionário (`problem.heuristicInfo['dist_cache']`), evitando recalcular a mesma coisa várias vezes.

No `trickySearch`, o algoritmo expandiu 255 nós. Como o limite pra nota máxima era 9.000 e pra crédito extra 7.000, ficamos bem abaixo dos dois.

---

## 3. Uso de Ferramentas de IA

Usamos IA em alguns pontos específicos do trabalho:

- Pra entender por que a heurística da Tarefa 7 não passava no teste de consistência (a parte da MST com o Pacman incluído).
- Pra ajustar os algoritmos de busca genérica (Tarefas 1 a 4) às estruturas de dados que o projeto Berkeley já espera, tipo `util.PriorityQueue` e `util.Queue`.
- Pra revisar e organizar a formatação desse relatório.