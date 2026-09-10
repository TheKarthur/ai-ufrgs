# Relatório Trabalho 1 - Busca

*Discentes: Arthur Padilha (Cartão: 00590333) e Roberto Orlandini (Cartão: 00341867)*

*Professor: Lucas Pessutto*

*Disciplina: INF01048 - Inteligência Artificial*

---

## 1. Implementação dos métodos de busca genéricos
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

O DFS foi o mais simples de implementar, usando uma pilha para ir sempre para o nó mais profundo até encontrar um beco sem saída e voltar. No `mediumMaze`, ele acha um caminho, mas longe de ser o melhor: 246 passos, expandindo 269 nós. Dá para ver visualmente que o Pacman fica meio perdido andando em várias direções antes de achar a comida.

O BFS já resolve isso usando uma fila (`util.Queue`), garantindo que o primeiro caminho encontrado é o mais curto em número de ações. No mesmo mapa, achou os 68 passos ótimos, expandindo os mesmos 269 nós que o DFS (o que faz sentido, já que, sem heurística, os dois exploram bastante o espaço de forma parecida).

UCS troca a fila simples por uma fila de prioridade (`util.PriorityQueue`) ordenada pelo custo acumulado. Como no Pacman todo movimento custa 1, o resultado empata com o BFS: 68 passos, 269 nós expandidos. A diferença só aparece de verdade quando os custos das ações não são uniformes.

O ganho real vem no A*, que usa $f(n) = g(n) + h(n)$ pra guiar a busca na direção do objetivo em vez de expandir "às cegas". Com a heurística de Manhattan, ele chega no mesmo caminho ótimo de 68 passos, mas expandindo só 221 nós, bem menos que BFS e UCS. Dá para perceber que a heurística realmente ajuda a evitar a expansão de nós que não levam a lugar nenhum.

## 2. Representação do estado do CornersProblem

A estrutura escolhida para a representação do estado de CornersPRoblem foi a seguinte:

*estado = (posição_pacman, (visitado_canto0, visitado_canto1, visitado_canto2, visitado_canto3))*

Ou seja, uma tupla contendo:
- A posição `(x, y)` atual do Pacman.
- Uma tupla de 4 booleanos, um para cada canto do labirinto, indicando se aquele canto já foi visitado.

### Justificativa da Escolha

Para decidir se um estado é objetivo (todos os cantos visitados) e para gerar corretamente os sucessores, é necessário saber apenas duas coisas:
- onde o Pacman está agora, para calcular os movimentos válidos, já que a movimentação depende só da posição e das paredes;
- quais dos 4 cantos já foram alcançados, para saber quando parar e para atualizar corretamente o estado ao passar por um canto.

Nenhuma outra informação do `GameState`, como posição dos fantasmas, comida fora dos cantos, e cápsulas, influencia se o objetivo foi atingido ou como o espaço de busca se expande neste problema. Portanto, incluí-las seria redundante e tornaria a busca muito mais lenta e com muito mais estados, uma vez que `GameState` completo não é comparável de forma eficiente e gera estados praticamente únicos a cada frame do jogo.

Além disso, cada um dos 4 booleanos é necessário, porque dois estados com a mesma posição mas conjuntos diferentes de cantos visitados têm, em geral, custos diferentes até o objetivo: o caminho restante depende de quais cantos ainda faltam. Portanto, eles não podem ser colapsados em um único estado sem perder informação essencial para a busca. Ao mesmo tempo, não há nenhum dado dispensável: remover a posição impediria calcular sucessores, enquanto remover qualquer booleano de "visitado" impediria detectar corretamente o objetivo. Por ser imutável, a tupla pode servir diretamente como chave em estruturas de visitados, essencial para a versão de busca em grafo.

Dessa maneira, é possível concluir que a representação escolhida é suficiente e mínima.

Comandos usados para execução e visualização gráfica:
```bash
python pacman.py -l tinyCorners -p SearchAgent -a fn=bfs,prob=CornersProblem
python pacman.py -l mediumCorners -p SearchAgent -a fn=bfs,prob=CornersProblem
python autograder.py -q q5
```

## 3. Heurísticas Implementadas
### Heurística Implementada em cornersHeuristic
Inicialmente, a heurística para resolver o `CornersProblem` foi implementada utilizando uma árvore geradora mínima (MST, com Prim) entre a posição atual do Pacman e os cantos ainda não visitados, somando o custo das arestas necessárias para conectar todos esses pontos. Essa ideia se mostrou admissível, mas não consistente, pois ao visitar um canto, ele deixava de fazer parte do cálculo da MST, o que podia reduzir bruscamente o valor da heurística em mais de uma unidade em um único passo, violando a condição de consistência.

Portanto, foi necessário pensarmos em uma nova heurística. Ela usa a posição atual do Pacman e o conjunto de cantos ainda não visitados (extraídos do estado). Como há no máximo 4 cantos, o número de cantos restantes nunca passa de 4, o que torna viável resolver exatamente o problema de "menor caminho que visita todos os pontos restantes" por força bruta: geram-se todas as permutações (ordens de visita) dos cantos não visitados e, para cada uma, soma-se a distância real de labirinto (via BFS, com mazeDistance) entre a posição do Pacman e o primeiro canto da ordem, e entre cantos consecutivos da ordem. 

O menor valor entre todas as permutações é retornado. As distâncias já calculadas são armazenadas em memória cache para evitar o recálculo do mesmo par de pontos. Como o `CornersProblem` tem sempre exatamente 4 cantos fixos, o número de ordens possíveis de visitá-los é, no máximo, 4! = 24, um valor pequeno e constante, que não cresce com o tamanho do labirinto. Isso torna viável testar todas as permutações e escolher a de menor custo a cada chamada da heurística.

#### Pseudocódigo:
```
não_visitados = cantos ainda não marcados como True em `visited`
se não_visitados é vazio: retorna 0

melhor_caminho = +inf
para cada ordem de todas as ordens possíveis permutadas dos cantos:
  total = distancia da posição atual ao começo da ordem + distancia total da ordem
  melhor_caminho = min(melhor_caminho, total)

retorna melhor_caminho
```
#### Admissibilidade e consistência:

Como `dist(a, b)` é a distância real de menor caminho no labirinto e a heurística testa todas as ordens possíveis de visitar os cantos restantes, o valor retornado é exatamente o custo do melhor caminho real que sai da posição atual e passa por todos os cantos não visitados. Ou seja, $h(estado) = h*(estado)$, a heurística é, na prática, uma solução exata para o subproblema de visitar os cantos restantes, não uma aproximação. Isso faz com que ela seja:

- Admissível: por definição, nunca supera o custo real ótimo até o objetivo, pois é o custo real ótimo.
- Consistente: como usa distâncias reais de labirinto, para qualquer sucessor `s'` de `s` vale $h(s) ≤ custo(s,s') + h(s')$, já que o caminho ótimo a partir de `s` não pode ser mais curto do que ir até `s'` e continuar pelo melhor caminho restante a partir dali.

#### Resultados obtidos:

| Labirinto | Algoritmo | Custo do caminho | Nós expandidos | Tempo |
|---|---|---|---|---|
| mediumCorners | BFS (sem heurística) | 106 | 1966 | 0,0 s |
| mediumCorners | A* com `cornersHeuristic` | 106 | 189 | 0,1 s |

#### Comparação com os valores de referência do enunciado:

- Em `mediumCorners`, o enunciado afirma que a implementação de referência do BFS expande "pouco menos de 2000 nós". Nossa implementação expandiu 1966 nós, valor consistente com essa referência.
- Ao trocar de BFS para A* com `cornersHeuristic` em `mediumCorners`, o número de nós expandidos caiu de 1966 para 189, mantendo o mesmo custo ótimo de caminho, 106. Isso confirma que a heurística é admissível, pois, caso contrário, o A* poderia ter retornado um caminho subótimo (custo diferente de 106). Também, reduziu drasticamente o espaço de busca explorado sem sacrificar a otimalidade da solução. O pequeno aumento no tempo de execução (0,1 s vs 0,0 s) se deve ao custo computacional de calcular `mazeDistance`, que roda um BFS, para os pares de pontos, parcialmente amenizado pelo cache de distâncias.

Comandos para execução e visualização gráfica:
```bash
python pacman.py -l mediumCorners -p AStarCornersAgent -z 0.5
python autograder.py -q q6
```

### Heurística Implementada em foodHeuristic
Essa foi a parte mais complicada do trabalho. Nessa questão, o objetivo é o Pacman comer todas as comidas do mapa no menor número de passos possível.

Nossa primeira ideia foi montar uma Árvore Geradora Mínima (MST, com Prim) incluindo a posição do Pacman junto com todas as comidas restantes como vértices, usando a distância real de labirinto (`mazeDistance`, calculada via BFS) como peso das arestas. Fazia sentido na teoria, porém o autograder reprovou nos testes de consistência e nós não entendíamos muito bem o porquê, já que o caminho parecia correto.

Usamos IA pra ajudar a entender o que estava acontecendo. O problema é que colocar o Pacman dentro da MST fez ele virar um nó de junção do grafo. Então, quando ele anda em direção a uma comida, a distância dele até outras comidas em direções opostas aumenta, e isso faz o valor da MST oscilar de uma forma que não é monótona entre estados vizinhos. Ou seja, ele viola a condição de consistência ($h(s) <= custo do passo + h(s')$).

A solução foi separar o cálculo em duas partes:

1. Distância mínima de labirinto do Pacman até a comida mais próxima.
2. Custo da MST calculada só com as comidas restantes, sem contar o Pacman.

$$h(s) = \min_{f \in \text{comidas}} \text{mazeDistance}(\text{Pacman}, f) + \text{MST}(\text{comidas})$$

Isso é admissível porque o Pacman vai ter que andar até pelo menos uma comida necessariamente, e, a partir dali, o custo mínimo pra conectar o resto é dado pela MST. Ela também é consistente porque a posição do Pacman só afeta o primeiro termo (a distância até a comida mais próxima), que muda no máximo 1 a cada passo dado.

Ainda achamos meio contraintuitivo ter que tirar o Pacman da MST para funcionar, mas, depois de entender a lógica, fez sentido.

Como cada `mazeDistance` roda uma BFS por baixo dos panos, chamar isso toda hora deixaria a busca lenta. Pra resolver, guardamos as distâncias já calculadas num dicionário (`problem.heuristicInfo['dist_cache']`), evitando recalcular a mesma coisa várias vezes.

#### Pseudocódigo e Memoização:
```
função get_maze_dist(p1, p2):
    par = (min(p1, p2), max(p1, p2))
    se par não está em dist_cache:
        dist_cache[par] = mazeDistance(p1, p2) // BFS no labirinto
    retorna dist_cache[par]

função computeMST(comidas):
    se tamanho(comidas) <= 1: retorna 0
    iniciar visitados = [Falso] * tamanho(comidas)
    min_edge = [+infinito] * tamanho(comidas)
    min_edge[0] = 0
    custo_total = 0

    para cada i de 0 até tamanho(comidas)-1:
        u = nó não visitado com menor valor em min_edge
        visitados[u] = Verdadeiro
        custo_total += min_edge[u]
        para cada v de 0 até tamanho(comidas)-1:
            se v não visitado:
                dist = get_maze_dist(comidas[u], comidas[v])
                min_edge[v] = min(min_edge[v], dist)
                
    retorna custo_total

função foodHeuristic(estado, problema):
    posicao_pacman, comidas = estado
    lista_comidas = comidas.asList()
    se lista_comidas é vazia: retorna 0

    min_dist_pacman = min(get_maze_dist(posicao_pacman, f) para f em lista_comidas)
    custo_mst = computeMST(lista_comidas)

    retorna min_dist_pacman + custo_mst
```

#### Resultados obtidos:

| Labirinto | Algoritmo | Custo do Caminho | Nós Expandidos | Tempo | Referência / Limites do Enunciado |
|---|---|---|---|---|---|
| `testSearch` | UCS (referência) | 7 | 14 | 0,0 s | Referência do enunciado |
| `testSearch` | A* com `foodHeuristic` | 7 | 7 | 0,0 s | Redução de 50% dos nós expandidos em relação ao UCS |
| `trickySearch` | BCU (referência) | 60 | >16.000 | ~13,0 s | Referência do enunciado |
| `trickySearch` | A* com `foodHeuristic` | 60 | **255** | **0,2 s** | Limite Crédito Extra (5/4): ≤ 7.000 nós |

#### Comparação com os valores de referência do enunciado:

- Em `testSearch`, a busca encontrou o caminho ótimo de custo 7 expandindo apenas 7 nós (metade dos 14 nós expandidos pela UCS de referência).
- Em `trickySearch`, a busca de custo uniforme (BCU/UCS) leva aproximadamente 13 segundos explorando mais de 16.000 nós. Com a `foodHeuristic`, o A* encontrou a solução ótima de custo 60 expandindo apenas **255 nós** em cerca de **0,2 segundos**.
- O resultado de 255 nós expandidos em `trickySearch` ficou substancialmente abaixo do limite de 7.000 nós exigido pelo autograder para pontuação máxima e crédito extra (obtendo a nota 5/4 na questão), comprovando a alta eficiência e consistência da combinação da distância mínima de labirinto ao Pacman com a MST de Prim sobre os pontos de comida.

Comandos para execução e visualização gráfica:
```bash
python pacman.py -l testSearch -p AStarFoodSearchAgent
python pacman.py -l trickySearch -p AStarFoodSearchAgent
python autograder.py -q q7
```

## 4. Uso de ferramentas de IA
Usamos Inteligência Artificial (Claude e ChatGPT) em alguns pontos específicos do trabalho:

- Para compreender melhor os problemas resultantes das heurísticas e depurar por que a versão inicial da `cornersHeuristic` (baseada em MST) passava no primeiro critério mas falhava no segundo.
- Para entender por que a heurística da Tarefa 7 não passava no teste de consistência (a parte da MST com o Pacman incluído).
- Para ajustar os algoritmos de busca genérica (Tarefas 1 a 4) às estruturas de dados que o projeto Berkeley já espera, como `util.PriorityQueue` e `util.Queue`.
- Para revisar e organizar a formatação desse relatório.

