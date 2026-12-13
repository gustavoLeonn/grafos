# Algoritmos em grafos

Trabalhos acadêmicos sobre modelagem de grafos, busca, caminhos, coloração e fluxo. Cada atividade tem seu próprio código e, quando aplicável, exemplos de entrada em `dados/`.

| Atividade | Algoritmo ou problema | Entrada |
| --- | --- | --- |
| [Unidade 2 · T1](und2/T1) | Componentes conexas, busca em largura e detecção de ciclos | Grade definida no código |
| [Unidade 2 · T3](und2/T3) | Circuito euleriano em grafo direcionado | [Grafo eulerizado](und2/T3/dados/entrada_eulerizada.txt) |
| [Unidade 2 · T4](und2/T4) | Caixeiro viajante com visualização | [10 pontos](und2/T4/dados/tsp10.txt) |
| [Unidade 2 · T5](und2/T5) | Coloração de grafos com DSatur | [Adjacências entre estados brasileiros](und2/T5/dados/brasil.txt) |
| [Unidade 2 · T6](und2/T6) | Isomorfismo de árvores por codificação canônica | [Árvore 1](und2/T6/dados/tree1.txt) e [árvore 2](und2/T6/dados/tree2.txt) |
| [Unidade 3 · T1](und3/T1) | Árvore geradora mínima com Kruskal e Union-Find | [Quatro pontos na grade](und3/T1/dados/tree1.txt) |
| [Unidade 3 · T2](und3/T2) | Quase menor caminho com duas execuções de Dijkstra | [Casos de entrada](und3/T2/dados/InPut) |
| [Unidade 3 · T3](und3/T3) | Alocação de questões com fluxo máximo de Edmonds-Karp | [Casos de entrada](und3/T3/dados/InPut) |

## Exemplo — árvore geradora mínima

Execute a partir da pasta `und3/T1`, com o JDK e o [algs4.jar de Princeton](https://algs4.cs.princeton.edu/code/) na mesma pasta:

```powershell
$fontes = (Get-ChildItem src -Filter '*.java').FullName
javac -encoding UTF-8 -cp algs4.jar -d out $fontes
java -cp 'out;algs4.jar' edu.princeton.cs.algs4.Main
```

O arquivo de entrada tem os pontos `(0,0)`, `(0,1)`, `(1,0)` e `(1,1)`. Com distância Manhattan como peso, o programa imprime três arestas de custo unitário, com `TOTAL = 3`.

No [exemplo de isomorfismo](und2/T6), os dois arquivos de entrada produzem a codificação canônica `((()())(()))`, e o programa conclui que as árvores são isomorfas.
