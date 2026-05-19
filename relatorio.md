# O Problema SSSP e o Artigo de Duan et al. (2025)

O problema de **Single-Source Shortest Path (SSSP)** consiste em encontrar os menores caminhos de um vértice origem (s) para todos os demais vértices de um grafo ponderado. Em grafos direcionados com pesos não negativos, o algoritmo clássico utilizado é o de Edsger W. Dijkstra, publicado em 1959, cuja complexidade tradicional é (O(m + n \log n)), onde (n) representa o número de vértices e (m) o número de arestas. 

Historicamente, acreditava-se que esse limite era difícil de superar em grafos esparsos, pois o algoritmo de Dijkstra depende de estruturas de prioridade que realizam operações de ordenação dos vértices. Essa limitação ficou conhecida como **sorting barrier**, isto é, a barreira imposta pelo custo de ordenação, geralmente associado ao termo (n \log n). 

O artigo Breaking the Sorting Barrier for Directed Single-Source Shortest Paths, de Ran Duan e colaboradores, apresenta um avanço importante nesse contexto. Os autores propõem o primeiro algoritmo determinístico para SSSP em grafos direcionados com pesos reais não negativos capaz de quebrar essa barreira de ordenação, alcançando complexidade (O(m \log^{2/3} n)). 

O trabalho se destaca porque demonstra que o algoritmo de Dijkstra não é ótimo para todos os casos de SSSP em grafos direcionados esparsos. Antes desse artigo, existiam melhorias para casos específicos, como grafos não direcionados ou modelos computacionais com pesos inteiros. Entretanto, ainda não havia um algoritmo determinístico mais rápido que Dijkstra no modelo de comparação-adição para grafos direcionados com pesos reais. 

A principal ideia do artigo é combinar conceitos dos algoritmos de Dijkstra e Bellman-Ford. Enquanto Dijkstra utiliza filas de prioridade para selecionar continuamente o vértice de menor distância, Bellman-Ford realiza relaxamentos sucessivos das arestas sem exigir ordenação. Os autores introduzem uma técnica recursiva de particionamento e redução da “fronteira” de vértices relevantes, chamada de **FindPivots**, diminuindo significativamente a necessidade de ordenação global dos vértices. 

Além do resultado teórico, o artigo possui grande relevância na área de algoritmos e teoria dos grafos por mostrar que problemas clássicos ainda podem receber melhorias substanciais mesmo após décadas de estudo. O trabalho também abre espaço para novas pesquisas sobre algoritmos de caminhos mínimos que evitem custos associados à ordenação tradicional.

Em síntese, Duan et al. (2025) apresentam uma contribuição histórica para o problema SSSP ao quebrar a chamada sorting barrier em grafos direcionados, estabelecendo um novo marco na complexidade de algoritmos de caminhos mínimos.

# Pseudocódigo Comentado das Funções Principais

## 1. Dijkstra

```text
Algoritmo DIJKSTRA(G, s)

Entrada:
    G -> grafo direcionado ponderado
    s -> vértice fonte

Saída:
    dist -> vetor de distâncias mínimas
    pred -> vetor de predecessores

1. Para cada vértice v em G:
       dist[v] <- infinito
       pred[v] <- nulo

2. dist[s] <- 0

3. Criar heap mínimo H

4. Inserir (0, s) em H

5. Enquanto H não estiver vazio:

       (d, u) <- extrair mínimo de H

       Se d > dist[u]:
            continuar

       Para cada aresta (u,v,w):

            nova_dist <- dist[u] + w

            Se nova_dist < dist[v]:

                 dist[v] <- nova_dist

                 pred[v] <- u

                 inserir (nova_dist, v) em H

6. Retornar dist e pred
```

## 2. Bellman-Ford

```text
Algoritmo BELLMAN_FORD(G, s)

Entrada:
    G -> grafo direcionado ponderado
    s -> vértice fonte

Saída:
    dist -> distâncias mínimas
    pred -> predecessores
    ciclo_negativo -> booleano

1. Para cada vértice v:
       dist[v] <- infinito
       pred[v] <- nulo

2. dist[s] <- 0

3. Repetir |V|-1 vezes:

       atualizado <- falso

       Para cada aresta (u,v,w):

            Se dist[u] + w < dist[v]:

                 dist[v] <- dist[u] + w

                 pred[v] <- u

                 atualizado <- verdadeiro

       Se atualizado = falso:
            parar

4. Para cada aresta (u,v,w):

       Se dist[u] + w < dist[v]:

            existe ciclo negativo

5. Retornar dist, pred e ciclo_negativo
```

## 3. Dijkstra Parcial

```text
Algoritmo PARTIAL_DIJKSTRA(G, s, limite)

Entrada:
    G -> grafo
    s -> vértice fonte
    limite -> número máximo de vértices processados

Saída:
    dist
    pred
    U_hat -> vértices processados
    S -> fronteira
    B -> última distância processada

1. Inicializar Dijkstra normalmente

2. Enquanto heap não vazio
   E |U_hat| < limite:

       extrair vértice mínimo

       adicionar vértice em U_hat

       relaxar arestas

3. Construir fronteira S:

       vértices adjacentes a U_hat
       mas fora de U_hat

4. B <- última distância removida do heap

5. Retornar resultados
```

## 4. FindPivots (Algoritmo 1)

```text
Algoritmo FIND_PIVOTS(B, S, k)

Entrada:
    B -> limite de distância
    S -> conjunto fronteira
    k -> parâmetro do algoritmo

Saída:
    P -> pivôs
    W -> vértices visitados
    F -> floresta de relaxamentos

1. W <- S

2. W_prev <- S

3. Inicializar floresta F

4. Repetir exatamente k vezes:

       W_i <- vazio

       Para cada u em W_prev:

            Para cada aresta (u,v,w):

                 Se d_hat[u] + w <= d_hat[v]:

                      d_hat[v] <- d_hat[u] + w

                      adicionar aresta (u,v) em F

                      Se d_hat[v] < B:

                           adicionar v em W_i

       W <- W união W_i

       Se |W| > k|S|:

            retornar S como pivôs

       W_prev <- W_i

5. Para cada raiz s em S:

       calcular tamanho da árvore em F

       Se tamanho >= k:

            adicionar s em P

6. Retornar P, W e F
```

## 5. Cálculo da Cobertura

```text
Algoritmo COMPUTE_COVERAGE(U_hat, W, P)

Entrada:
    U_hat -> vértices processados
    W -> conjunto expandido
    P -> pivôs

Saída:
    porcentagem de cobertura

1. covered <- 0

2. Para cada vértice x em U_hat:

       Se x pertence a W:

            covered++

       Senão:

            seguir predecessores de x

            Se algum predecessor pertence a P:

                 covered++

3. cobertura <- covered / |U_hat|

4. Retornar cobertura
```

## 6. Dijkstra com Pré-processamento

```text
Algoritmo DIJKSTRA_WITH_PIVOTS(G, s, k)

Entrada:
    G -> grafo
    s -> fonte
    k -> parâmetro do FindPivots

Saída:
    distâncias aproximadas

1. Executar Dijkstra parcial

2. Obter:
       U_hat
       S
       B

3. Inicializar d_hat

4. Executar FindPivots(B,S,k)

5. Obter pivôs P

6. Para cada pivô p em P:

       executar Dijkstra(p)

       combinar resultados

7. Retornar distâncias finais
```

## 7. Geração de Grafos Esparsos

```text
Algoritmo GENERATE_SPARSE_GRAPH(n, mult)

Entrada:
    n -> número de vértices
    mult -> multiplicador de arestas

Saída:
    grafo esparso

1. Criar n vértices

2. Criar árvore inicial:

       conectar cada novo vértice
       a um vértice anterior

3. Enquanto número de arestas < mult*n:

       gerar aresta aleatória

       evitar laços e repetição

4. Retornar grafo
```

## 8. Geração de Grafos Densos

```text
Algoritmo GENERATE_DENSE_GRAPH(n, divisor)

Entrada:
    n -> vértices
    divisor -> densidade

Saída:
    grafo denso

1. edges_target <- n(n-1)/divisor

2. Enquanto número de arestas < edges_target:

       gerar aresta aleatória

       evitar repetição

3. Retornar grafo
```

## 9. Experimento de Escalabilidade

```text
Algoritmo EXPERIMENT_SCALABILITY()

1. Para cada tamanho n:

       gerar grafo

       executar Dijkstra

       executar Bellman-Ford

       executar FindPivots+Dijkstra

       medir tempos

       medir precisão

       calcular speedup

2. Gerar gráficos

3. Salvar resultados
```

## 10. Experimento de Sensibilidade ao k

```text
Algoritmo EXPERIMENT_K_SENSITIVITY()

1. Para cada k:

       executar FindPivots

       executar Dijkstra com pivôs

       medir:
            |P|
            precisão
            speedup
            cobertura

2. Gerar gráficos

3. Salvar resultados
```