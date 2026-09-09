# Relatório Trabalho 1 - Busca
---
*Discentes: Arthur Padilha e Roberto Orlandini*

*Professor Lucas Pessutto*

*INF01048 - Inteligência Artificial*

--- 

## 1. Implementação dos métodos de busca genéricos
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

Nenhuma outra informação do `GameState`, tais como posição dos fantasmas, comida fora dos cantos, e cápsulas, influencia se o objetivo foi atingido ou como o espaço de busca se expande neste problema. Portanto, incluí-las seria redundante e tornaria a busca muito mais lenta e com muito mais estados, uma vez que `GameState` completo não é comparável de forma eficiente e gera estados praticamente únicos a cada frame do jogo.

Além disso, cada um dos 4 booleanos é necessário, porque dois estados com a mesma posição mas conjuntos diferentes de cantos visitados têm, em geral, custos diferentes até o objetivo: o caminho restante depende de quais cantos ainda faltam. Portanto, eles não podem ser colapsados em um único estado sem perder informação essencial para a busca. Ao mesmo tempo, não há nenhum campo dispensável: remover a posição impediria calcular sucessores, eqnaunto remover qualquer booleano de "visitado" impediria detectar corretamente o objetivo. Por ser imutável, a tupla pode servir diretamente como chave em estruturas de visitados, essencial para a versão de busca em grafo.

Dessa maneira, é possível concluir que a representação escolhida é suficiente e mínima.

## 3. Heurísticas Implementadas
### Heurística Implementada em cornersHeuristic
A heurística usa a posição atual do Pacman e o conjunto de cantos ainda não visitados (extraídos do estado). Como há no máximo 4 cantos, o número de cantos restantes nunca passa de 4, o que torna viável resolver exatamente o problema de "menor caminho que visita todos os pontos restantes" por força bruta: geram-se todas as permutações (ordens de visita) dos cantos não visitados e, para cada uma, soma-se a distância real de labirinto (via BFS, com mazeDistance) entre a posição do Pacman e o primeiro canto da ordem, e entre cantos consecutivos da ordem. 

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

Como `dist(a, b)` é a distância real de menor caminho no labirinto e a heurística testa todas as ordens possíveis de visitar os cantos restantes, o valor retornado é exatamente o custo do melhor caminho real que sai da posição atual e passa por todos os cantos não visitados. Ou seja, *h (estado) = h** *(estado)*, a heurística é, na prática, uma solução exata para o subproblema de visitar os cantos restantes, não uma aproximação. Isso faz com que ela seja:

- Admissível: por definição, nunca supera o custo real ótimo até o objetivo, pois é o custo real ótimo.
- Consistente: como usa distâncias reais de labirinto, para qualquer sucessor `s'` de `s` vale `h(s) ≤ custo(s,s') + h(s')`, já que o caminho ótimo a partir de `s` não pode ser mais curto do que ir até `s'` e continuar pelo melhor caminho restante a partir dali.

#### Resultados obtidos:

| Labirinto | Algoritmo | Custo do caminho | Nós expandidos | Tempo |
|---|---|---|---|---|
| tinyCorners | BFS (sem heurística) | 28 | 252 | 0,0 s |
| mediumCorners | BFS (sem heurística) | 106 | 1966 | 0,0 s |
| mediumCorners | A* com `cornersHeuristic` | 106 | 189 | 0,1 s |

#### Comparação com os valores de referência do enunciado:

- Em `tinyCorners`, o enunciado indica que o menor caminho possui 28 passos. Nosso BFS encontrou exatamente esse valor, confirmando que a formulação do problema (estado, sucessores e teste de objetivo) está correta.
- Em `mediumCorners`, o enunciado afirma que a implementação de referência do BFS expande "pouco menos de 2000 nós". Nossa implementação expandiu 1966 nós, valor consistente com essa referência.
- Ao trocar de BFS para A* com `cornersHeuristic` em `mediumCorners`, o número de nós expandidos caiu de 1966 para 189, mantendo o mesmo custo ótimo de caminho, 106. Isso confirma que a heurística é admissível, pois, caso contrário, o A* poderia ter retornado um caminho subótimo (custo diferente de 106). Também, reduziu drasticamente o espaço de busca explorado sem sacrificar a otimalidade da solução. O pequeno aumento no tempo de execução (0,1 s vs 0,0 s) se deve ao custo computacional de calcular `mazeDistance`, que roda um BFS, para os pares de pontos, parcialmente amenizado pelo cache de distâncias.

### Heurística Implementada em foodHeuristic

## 4. Uso de ferramentas de IA
O Claude foi utilizado como apoio na Questão 6 para compreender melhor os problemas resultantes das heurísticas e depurar por que a versão inicial da `cornersHeuristic` (baseada em MST) passava no primeiro critério mas falhava no segundo. A partir dessa orientação, a heurística foi reformulada para calcular o custo ótimo exato entre os cantos restantes, o que resolveu a inconsistência.
