# Algoritmos de Busca em Grafos com Python

Este guia reúne as implementações, explicações e análises de complexidade dos algoritmos **Busca em Largura (BFS)**, **Busca em Profundidade (DFS)**, **Aprofundamento Iterativo (IDDFS)** e **Algoritmo A*** discutidos anteriormente.

---

## Grafo Base Utilizado nos Exemplos

A maioria dos exemplos utiliza o seguinte grafo não direcionado representado por lista de adjacência:

```python
grafo_exemplo = {
    'A': ['B', 'C'],
    'B': ['A', 'D', 'E'],
    'C': ['A', 'F'],
    'D': ['B'],
    'E': ['B', 'F'],
    'F': ['C', 'E'],
}
```

---

## 1. Busca em Largura (BFS - Breadth-First Search)

A Busca em Largura utiliza uma fila (`deque`) para explorar o grafo nível por nível, garantindo o menor número de arestas em grafos sem peso.

### Percurso Completo

```python
from collections import deque


def busca_em_largura(grafo, inicio):
    visitados = set()
    fila = deque([inicio])
    visitados.add(inicio)

    ordem_percurso = []

    while fila:
        vertice_atual = fila.popleft()
        ordem_percurso.append(vertice_atual)

        for vizinho in grafo.get(vertice_atual, []):
            if vizinho not in visitados:
                visitados.add(vizinho)
                fila.append(vizinho)

    return ordem_percurso


resultado = busca_em_largura(grafo_exemplo, 'A')
print('Ordem de visitação (BFS):', resultado)
```

### Caminho Mais Curto com BFS (A até F)

```python
from collections import deque


def caminho_mais_curto_bfs(grafo, inicio, objetivo):
    fila = deque([[inicio]])
    visitados = set([inicio])

    if inicio == objetivo:
        return [inicio]

    while fila:
        caminho_atual = fila.popleft()
        vertice_atual = caminho_atual[-1]

        for vizinho in grafo.get(vertice_atual, []):
            if vizinho not in visitados:
                novo_caminho = list(caminho_atual)
                novo_caminho.append(vizinho)

                if vizinho == objetivo:
                    return novo_caminho

                visitados.add(vizinho)
                fila.append(novo_caminho)

    return None


caminho = caminho_mais_curto_bfs(grafo_exemplo, 'A', 'F')
print('Caminho mais curto (BFS):', ' -> '.join(caminho))  # Saída: A -> C -> F
```

---

## 2. Busca em Profundidade (DFS - Depth-First Search)

A Busca em Profundidade explora cada ramo até o limite antes de retroceder, utilizando recursão ou uma pilha explícita (LIFO).

### Versão Recursiva

```python
def busca_em_profundidade(grafo, inicio, visitados=None, ordem_percurso=None):
    if visitados is None:
        visitados = set()
    if ordem_percurso is None:
        ordem_percurso = []

    visitados.add(inicio)
    ordem_percurso.append(inicio)

    for vizinho in grafo.get(inicio, []):
        if vizinho not in visitados:
            busca_em_profundidade(grafo, vizinho, visitados, ordem_percurso)

    return ordem_percurso


resultado = busca_em_profundidade(grafo_exemplo, 'A')
print('Ordem de visitação (DFS Recursiva):', resultado)
```

### Versão Iterativa

```python
def busca_em_profundidade_iterativa(grafo, inicio):
    visitados = set()
    pilha = [inicio]
    ordem_percurso = []

    while pilha:
        vertice_atual = pilha.pop()

        if vertice_atual not in visitados:
            visitados.add(vertice_atual)
            ordem_percurso.append(vertice_atual)

            for vizinho in reversed(grafo.get(vertice_atual, [])):
                if vizinho not in visitados:
                    pilha.append(vizinho)

    return ordem_percurso


resultado_iterativo = busca_em_profundidade_iterativa(grafo_exemplo, 'A')
print('Ordem de visitação (DFS Iterativa):', resultado_iterativo)
```

### Caminho Mais Curto com DFS (Backtracking)

Como a DFS padrão não garante o menor trajeto, esta variação explora todos os caminhos válidos e compara seus tamanhos:

```python
def caminho_mais_curto_dfs(grafo, inicio, objetivo, caminho_atual=None, melhor_caminho=None):
    if caminho_atual is None:
        caminho_atual = []
    if melhor_caminho is None:
        melhor_caminho = []

    caminho_atual = caminho_atual + [inicio]

    if inicio == objetivo:
        if not melhor_caminho or len(caminho_atual) < len(melhor_caminho):
            return caminho_atual
        return melhor_caminho

    for vizinho in grafo.get(inicio, []):
        if vizinho not in caminho_atual:
            if not melhor_caminho or len(caminho_atual) + 1 < len(melhor_caminho):
                melhor_caminho = caminho_mais_curto_dfs(
                    grafo, vizinho, objetivo, caminho_atual, melhor_caminho
                )

    return melhor_caminho


caminho = caminho_mais_curto_dfs(grafo_exemplo, 'A', 'F')
print('Caminho mais curto via DFS:', ' -> '.join(caminho))  # Saída: A -> C -> F
```

---

## 3. Aprofundamento Iterativo (IDDFS)

O IDDFS combina o baixo consumo de memória da DFS com a garantia de caminho mais curto da BFS, aumentando gradualmente o limite de profundidade.

```python
def busca_profundidade_limitada(grafo, atual, objetivo, limite, caminho_atual):
    if atual == objetivo:
        return caminho_atual

    if limite <= 0:
        return None

    for vizinho in grafo.get(atual, []):
        if vizinho not in caminho_atual:
            resultado = busca_profundidade_limitada(
                grafo, vizinho, objetivo, limite - 1, caminho_atual + [vizinho]
            )
            if resultado is not None:
                return resultado

    return None


def iddfs(grafo, inicio, objetivo, profundidade_maxima=10):
    for limite in range(profundidade_maxima + 1):
        caminho = busca_profundidade_limitada(grafo, inicio, objetivo, limite, [inicio])
        if caminho is not None:
            return caminho

    return None


caminho = iddfs(grafo_exemplo, 'A', 'F')
print('Caminho mais curto via IDDFS:', ' -> '.join(caminho))  # Saída: A -> C -> F
```

---

## 4. Comparativo de Complexidade e Desempenho

Considerando um grafo com fator de ramificação `b` (média de vizinhos por nó), profundidade da solução `d` e profundidade máxima `m`:

| Critério | Busca em Largura (BFS) | Busca em Profundidade (DFS) | Aprofundamento Iterativo (IDDFS) |
| :--- | :--- | :--- | :--- |
| **Estrutura de Dados** | Fila (FIFO) | Pilha (LIFO) ou Recursão | Pilha / Recursão com limite |
| **Caminho mais curto?** | **Sim** (grafos sem peso) | **Não** | **Sim** (grafos sem peso) |
| **Completude** | **Sim** (se `b` for finito) | **Não** | **Sim** (se `b` for finito) |
| **Complexidade de Tempo** | `O(b^d)` | `O(b^m)` | `O(b^d)` |
| **Complexidade de Memória** | `O(b^d)` (Alto consumo) | `O(b * m)` (Baixo consumo) | `O(b * d)` (Baixo consumo) |
| **Quando utilizar?** | Grafos pequenos ou solução próxima à raiz. | Detectar ciclos, conectividade ou percorrer tudo. | Grafos grandes/infinitos exigindo menor caminho. |

---

## 5. Busca Informada: Algoritmo A* (A-Estrela)

Utilizado em grafos ponderados, o **A*** combina o custo real percorrido (`g`) com uma estimativa heurística (`h`) até o destino (`f = g + h`).

```python
import heapq


def a_estrela(grafo, inicio, objetivo, heuristica):
    fila_prioridade = [(heuristica[inicio], 0, inicio, [inicio])]
    visitados = set()

    while fila_prioridade:
        f_score, custo_atual, vertice_atual, caminho = heapq.heappop(fila_prioridade)

        if vertice_atual == objetivo:
            return caminho, custo_atual

        if vertice_atual in visitados:
            continue
        visitados.add(vertice_atual)

        for vizinho, peso in grafo.get(vertice_atual, []):
            if vizinho not in visitados:
                novo_custo = custo_atual + peso
                prioridade = novo_custo + heuristica.get(vizinho, 0)
                heapq.heappush(
                    fila_prioridade, (prioridade, novo_custo, vizinho, caminho + [vizinho])
                )

    return None, float('inf')


grafo_ponderado = {
    'A': [('B', 2), ('C', 4)],
    'B': [('A', 2), ('D', 5), ('E', 3)],
    'C': [('A', 4), ('F', 2)],
    'D': [('B', 5)],
    'E': [('B', 3), ('F', 1)],
    'F': [('C', 2), ('E', 1)],
}

heuristica_para_f = {'A': 5, 'B': 4, 'C': 2, 'D': 8, 'E': 1, 'F': 0}

caminho, custo = a_estrela(grafo_ponderado, 'A', 'F', heuristica_para_f)
print(f"Melhor caminho (A*): {' -> '.join(caminho)} (Custo total: {custo})")
```
