# LeetCode 133 — Clone Graph

* **Problema:** [LeetCode 133](https://leetcode.com/problems/clone-graph/)
* **Referência:** Missão BigTech — Grafos
* **Dificuldade:** Medium

---

## Visão Geral das Abordagens

| Abordagem | Tempo | Espaço | Característica |
| :--- | :---: | :---: | :--- |
| **1. Busca Iterativa com Mapa de Cópias (`orig → clone`)** | $O(V + E)$ | $O(V)$ auxiliar | Cria cada nó clonado uma única vez, trata ciclos automaticamente via mapa e conecta todos os vizinhos |

*(Onde $V$ é o número de vértices e $E$ é o número de arestas do grafo.)*

---

## Solução 1: Busca Iterativa com Mapa de Cópias

Como o grafo pode conter ciclos, precisamos garantir que cada vértice original seja clonado **exatamente uma vez** e que todas as arestas apontem para as instâncias clonadas:

1. **Caso de borda:** se `node` for nulo, retornamos nulo.
2. **Mapa `copies`:** mapeia cada nó original para o seu respectivo clone (`orig -> clone`). Inicializamos com `copies[node] = Node(node.val)` e colocamos `node` em `q`.
3. **Travessia iterativa (DFS via `q.pop()`):** apesar de a variável se chamar `q` (`deque`), usar `pop()`/`append()` percorre o grafo em **DFS iterativa** (trocar para `popleft()` tornaria a busca uma BFS com o mesmo resultado). Retiramos o vértice atual `cur` e obtemos sua cópia `cur_copy = copies[cur]`. Para cada vizinho `v` em `cur.neighbors`:
   - Se `v` ainda não foi clonado, criamos `copies[v] = Node(v.val)` e inserimos `v` em `q` para processar seus vizinhos depois.
   - Adicionamos `copies[v]` à lista `cur_copy.neighbors`.
4. Ao final, retornamos `copies[node]`.

* **Tempo:** $O(V + E)$, pois cada vértice é empilhado/visitado uma única vez e cada aresta é percorrida uma vez em cada sentido.
* **Espaço:** $O(V)$ para armazenar o mapa `copies` e a estrutura `q` (além do próprio grafo clonado retornado).

<details open>
<summary><strong>Python</strong></summary>

```python
"""
# Definition for a Node.
class Node:
    def __init__(self, val = 0, neighbors = None):
        self.val = val
        self.neighbors = neighbors if neighbors is not None else []
"""

from typing import Optional
from collections import deque

class Solution:
    def cloneGraph(self, node: Optional['Node']) -> Optional['Node']:
        if node is None:
            return None

        q = deque([node])
        # Mapeia cada nó original para sua respectiva cópia (também marca visitados)
        copies = {node: Node(node.val)}

        while(len(q) > 0):
            cur = q.pop()
            cur_copy = copies[cur]

            for v in cur.neighbors:
                # Clona o vizinho na primeira vez que ele é encontrado
                if not v in copies:
                    copies[v] = Node(v.val)
                    q.append(v)

                cur_copy.neighbors.append(copies[v])

        return copies[node]
```

</details>

<details>
<summary><strong>Java</strong></summary>

```java
/*
// Definition for a Node.
class Node {
    public int val;
    public List<Node> neighbors;
    public Node() {
        val = 0;
        neighbors = new ArrayList<Node>();
    }
    public Node(int _val) {
        val = _val;
        neighbors = new ArrayList<Node>();
    }
    public Node(int _val, ArrayList<Node> _neighbors) {
        val = _val;
        neighbors = _neighbors;
    }
}
*/

import java.util.ArrayDeque;
import java.util.Deque;
import java.util.HashMap;
import java.util.Map;

class Solution {
    public Node cloneGraph(Node node) {
        if (node == null) {
            return null;
        }

        Deque<Node> q = new ArrayDeque<>();
        q.addLast(node);

        // Mapeia cada nó original para sua respectiva cópia (também marca visitados)
        Map<Node, Node> copies = new HashMap<>();
        copies.put(node, new Node(node.val));

        while (!q.isEmpty()) {
            Node cur = q.removeLast();
            Node curCopy = copies.get(cur);

            for (Node v : cur.neighbors) {
                // Clona o vizinho na primeira vez que ele é encontrado
                if (!copies.containsKey(v)) {
                    copies.put(v, new Node(v.val));
                    q.addLast(v);
                }

                curCopy.neighbors.add(copies.get(v));
            }
        }

        return copies.get(node);
    }
}
```

</details>

<details>
<summary><strong>C++</strong></summary>

```cpp
/*
// Definition for a Node.
class Node {
public:
    int val;
    vector<Node*> neighbors;
    Node() {
        val = 0;
        neighbors = vector<Node*>();
    }
    Node(int _val) {
        val = _val;
        neighbors = vector<Node*>();
    }
    Node(int _val, vector<Node*> _neighbors) {
        val = _val;
        neighbors = _neighbors;
    }
};
*/

class Solution {
public:
    Node* cloneGraph(Node* node) {
        if (node == nullptr) {
            return nullptr;
        }

        deque<Node*> q;
        q.push_back(node);

        // Mapeia cada nó original para sua respectiva cópia (também marca visitados)
        unordered_map<Node*, Node*> copies;
        copies[node] = new Node(node->val);

        while (!q.empty()) {
            Node* cur = q.back();
            q.pop_back();
            Node* cur_copy = copies[cur];

            for (Node* v : cur->neighbors) {
                // Clona o vizinho na primeira vez que ele é encontrado
                if (!copies.count(v)) {
                    copies[v] = new Node(v->val);
                    q.push_back(v);
                }

                cur_copy->neighbors.push_back(copies[v]);
            }
        }

        return copies[node];
    }
};
```

</details>
