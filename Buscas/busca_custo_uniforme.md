# Busca de Custo Uniforme (Uniform Cost Search - UCS)

A **Busca de Custo Uniforme** (ou *Uniform Cost Search - UCS*) é um algoritmo de busca cega (não informada) utilizado em Inteligência Artificial e teoria dos grafos para encontrar o caminho de menor custo acumulado da raiz (nó inicial) até o nó objetivo.

## Principais Características

* **Como funciona:** Diferente da busca em largura (que expande pelo número de passos), a busca de custo uniforme expande primeiro o nó da fronteira que possui o **menor custo acumulado** $g(n)$.
* **Estrutura de dados:** Utiliza uma fila de prioridades (geralmente um *min-heap*) para ordenar os caminhos da fronteira em ordem crescente de custo.
* **Completude:** É **completa**, garantindo que encontrará uma solução se ela existir (desde que os custos das arestas sejam maiores que uma pequena constante positiva $\epsilon > 0$).
* **Otimidade:** É **ótima**, pois expande os nós em ordem crescente de custo total, assegurando que o primeiro caminho objetivo encontrado seja o de menor custo possível.
* **Casos em que falha:** Não funciona corretamente (ou entra em loop infinito) se houver custos negativos, ciclos de custo zero ou caminhos infinitos de custo zero/negativo.

## Relação com Outros Algoritmos

* É uma variação da **Busca em Largura**, adaptada para custos variáveis por aresta.
* Pode ser vista como um caso especial do algoritmo **A*** quando a função heurística é zero ($h(n) = 0$).

---

## Exemplo Passo a Passo

Vamos encontrar o caminho de menor custo do nó **A** (início) até o nó **E** (objetivo) em um grafo ponderado.

### Definição do Grafo

```text
    2       2
A ----> B ----> D
|        \      |
| 5       \ 10  | 3
v          v    v
C ------------> E
        1
```

* **A → B:** custo 2
* **A → C:** custo 5
* **B → D:** custo 2
* **B → E:** custo 10
* **C → E:** custo 1
* **D → E:** custo 3

### Execução Passo a Passo

O algoritmo utiliza uma **Fila de Prioridades** (ordenada pelo menor custo acumulado $g(n)$) e uma lista de **Nós Visitados**.

1. **Passo 1 (Início):** Inserimos o nó inicial **A** na fila com custo 0.
   * *Fila:* `[(A, custo: 0)]`
   * *Visitados:* `{}`

2. **Passo 2 (Expansão de A):** Removemos o nó de menor custo (**A**) e o marcamos como visitado. Adicionamos seus vizinhos (**B** e **C**) na fila somando os custos das arestas.
   * *Fila:* `[(B, custo: 2), (C, custo: 5)]`
   * *Visitados:* `{A}`

3. **Passo 3 (Expansão de B):** O menor custo na fila agora é **B** (custo 2). Removemos **B**, marcamos como visitado e adicionamos seus vizinhos (**D** e **E**).
   * *Custo até D:* $2 + 2 = 4$
   * *Custo até E:* $2 + 10 = 12$
   * *Fila:* `[(D, custo: 4), (C, custo: 5), (E, custo: 12)]`
   * *Visitados:* `{A, B}`

4. **Passo 4 (Expansão de D):** O menor custo na fila é **D** (custo 4). Removemos **D**, marcamos como visitado e olhamos seu vizinho (**E**).
   * *Novo custo até E:* $4 + 3 = 7$. Atualizamos o caminho até E na fila para o custo 7.
   * *Fila:* `[(C, custo: 5), (E, custo: 7)]`
   * *Visitados:* `{A, B, D}`

5. **Passo 5 (Expansão de C):** O menor custo na fila agora é **C** (custo 5). Removemos **C**, marcamos como visitado e olhamos seu vizinho (**E**).
   * *Novo custo até E:* $5 + 1 = 6$. Atualizamos o caminho até E na fila para o custo 6.
   * *Fila:* `[(E, custo: 6)]`
   * *Visitados:* `{A, B, D, C}`

6. **Passo 6 (Objetivo Alcançado):** Removemos o próximo nó de menor custo da fila, que é **E** (custo 6). Como **E** é o nó objetivo, o algoritmo encerra e retorna o caminho ótimo.

### Resultado Final

* **Caminho ótimo encontrado:** `A → C → E`
* **Custo total:** `6`

---

## Implementação em Python

```python
import heapq

def busca_custo_uniforme(grafo, inicio, objetivo):
    # A fila de prioridades armazena tuplas no formato: (custo_acumulado, no_atual, caminho)
    fila = [(0, inicio, [inicio])]
    visitados = set()

    while fila:
        # Remove o elemento com o menor custo acumulado
        custo, no_atual, caminho = heapq.heappop(fila)

        # Se chegamos ao objetivo, retornamos o custo e o caminho encontrado
        if no_atual == objetivo:
            return custo, caminho

        # Se o nó ainda não foi visitado, processamos seus vizinhos
        if no_atual not in visitados:
            visitados.add(no_atual)

            for vizinho, peso in grafo.get(no_atual, []):
                if vizinho not in visitados:
                    novo_custo = custo + peso
                    novo_caminho = caminho + [vizinho]
                    heapq.heappush(fila, (novo_custo, vizinho, novo_caminho))

    return float("inf"), []  # Retorna infinito se não houver caminho

# Definição do grafo do exemplo anterior
grafo_exemplo = {
    'A': [('B', 2), ('C', 5)],
    'B': [('D', 2), ('E', 10)],
    'C': [('E', 1)],
    'D': [('E', 3)],
    'E': []
}

# Execução do algoritmo
custo_total, melhor_caminho = busca_custo_uniforme(grafo_exemplo, 'A', 'E')

print(f"Caminho ótimo: {' -> '.join(melhor_caminho)}")
print(f"Custo total: {custo_total}")
```

### Saída Esperada

```text
Caminho ótimo: A -> C -> E
Custo total: 6
```

### Como o Código Funciona

* **`heapq.heappop(fila)`:** Garante que o algoritmo sempre retire da fila o caminho com o menor custo acumulado até o momento.
* **Conjunto `visitados`:** Evita que um nó seja expandido mais de uma vez, já que o primeiro momento em que ele sai do topo da fila representa o menor custo possível para alcançá-lo.
* **Tupla na fila:** Guardar `(custo, no_atual, caminho)` permite reconstruir facilmente a rota completa assim que o nó objetivo for removido da fila.

---

## 1. Definição do Grafo

O grafo é composto por 6 vértices (`A`, `B`, `C`, `D`, `E`, `G`) e 6 arestas direcionadas com seus respectivos custos:

* **A → B:** custo `2`
* **A → C:** custo `1`
* **B → D:** custo `2`
* **C → E:** custo `2`
* **D → G:** custo `5`
* **E → G:** custo `3`

### Representação Visual (Mermaid)

```mermaid
graph LR
    A((A)) -->|2| B((B))
    A((A)) -->|1| C((C))
    B((B)) -->|2| D((D))
    C((C)) -->|2| E((E))
    D((D)) -->|5| G((G))
    E((E)) -->|3| G((G))
    
    style A fill:#e1f5fe,stroke:#0288d1,stroke-width:2px
    style G fill:#e8f5e9,stroke:#388e3c,stroke-width:2px
```

### Caminhos Possíveis

1. **Caminho Superior (`A → B → D → G`):** Custo total = `2 + 2 + 5 = 9`
2. **Caminho Inferior (`A → C → E → G`):** Custo total = `1 + 2 + 3 = 6` *(Menor Caminho)*

---

## 2. Como Funciona a Busca de Custo Uniforme

* **Fila de Prioridade (Fronteira):** Mantém os nós descobertos ordenados pelo menor custo acumulado `g(n)` desde a origem **A**.
* **Critério de Parada:** O algoritmo só encerra quando o nó objetivo **G** é removido da fila para ser expandido, garantindo que o caminho encontrado seja ótimo.

---

## 3. Tabela de Execução Passo a Passo

| Passo | Nó Expandido | Custo `g(n)` | Filhos Gerados (Custo Acumulado) | Fronteira Atualizada (Ordenada) | Visitados |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **0** | — | — | Inicialização em **A** | `[A(0)]` | `{}` |
| **1** | **A** | `0` | **C** (`0 + 1 = 1`), **B** (`0 + 2 = 2`) | `[C(1), B(2)]` | `{A}` |
| **2** | **C** | `1` | **E** (`1 + 2 = 3`) | `[B(2), E(3)]` | `{A, C}` |
| **3** | **B** | `2` | **D** (`2 + 2 = 4`) | `[E(3), D(4)]` | `{A, C, B}` |
| **4** | **E** | `3` | **G** (`3 + 3 = 6`) | `[D(4), G(6)]` | `{A, C, B, E}` |
| **5** | **D** | `4` | **G** (`4 + 5 = 9`) | `[G(6), G(9)]` | `{A, C, B, E, D}` |
| **6** | **G** | `6` | **Objetivo alcançado!** | `[G(9)]` | `{A, C, B, E, D, G}` |

---

## 4. Detalhamento de Cada Etapa

* **Passo 0 — Inicialização:** O nó inicial **A** é inserido na fila de prioridade com custo `0`. A fronteira inicia como `[A(0)]`.
* **Passo 1 — Expansão de A (custo 0):** O nó **A** é removido da fila e marcado como visitado. Seus vizinhos são adicionados com os custos acumulados: **C** (`1`) e **B** (`2`). A fronteira ordenada fica `[C(1), B(2)]`.
* **Passo 2 — Expansão de C (custo 1):** O nó **C** possui o menor custo na fila, sendo removido e visitado. Seu vizinho **E** é adicionado com custo `1 + 2 = 3`. A fronteira fica `[B(2), E(3)]`.
* **Passo 3 — Expansão de B (custo 2):** O nó **B** é o próximo mais barato e é expandido. Seu vizinho **D** entra na fila com custo `2 + 2 = 4`. A fronteira passa a ser `[E(3), D(4)]`.
* **Passo 4 — Expansão de E (custo 3):** O nó **E** é removido da fila e alcança o destino **G** com custo `3 + 3 = 6`. Como **G** ainda não foi removido da fila para expansão, a busca continua com a fronteira `[D(4), G(6)]`.
* **Passo 5 — Expansão de D (custo 4):** Mesmo com **G** já na fronteira, o nó **D** precisa ser verificado pois seu custo (`4`) é menor que `6`. O vizinho **G** é inserido novamente na fila com custo `4 + 5 = 9`, deixando a fronteira em `[G(6), G(9)]`.
* **Passo 6 — Expansão de G (custo 6) e Parada:** O nó **G(6)** está no topo da fila e é removido para expansão. Como **G** é o objetivo, o algoritmo encerra imediatamente, descartando `G(9)`.

---

## 5. Resultado Final

* **Caminho Ótimo Encontrado:** `A → C → E → G`
* **Custo Total Mínimo:** `6`
