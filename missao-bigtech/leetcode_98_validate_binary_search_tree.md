# LeetCode 98 — Validate Binary Search Tree

* **Problema:** [LeetCode 98](https://leetcode.com/problems/validate-binary-search-tree/)
* **Referência:** Missão BigTech — Árvores
* **Dificuldade:** Medium

---

## Visão Geral das Abordagens

| Abordagem | Tempo | Espaço | Característica |
| :--- | :---: | :---: | :--- |
| **1. DFS com Intervalo de Limites** ⭐ | $O(N)$ | $O(H)$ auxiliar | Valida cada nó contra o intervalo aberto `(rangeLow, rangeHigh)` herdado dos ancestrais, sem mutar a árvore |
| **2. DFS Iterativa com Intervalo de Limites** ⭐ | $O(N)$ | $O(H)$ auxiliar | Mesma validação por intervalo usando pilha explícita na *heap*; evita *stack overflow* em árvores muito profundas |

*(Onde $N$ é o número total de nós e $H$ é a altura da árvore — $O(\log N)$ em árvore balanceada e $O(N)$ no pior caso em árvore degenerada.)*

*(Legenda: ⭐ Solução ótima)*

---

## Solução 1: DFS com Intervalo de Limites ⭐

Um erro clássico neste problema é comparar cada nó apenas com seus filhos diretos (`left.val < root.val < right.val`). Em uma BST válida, **todos** os nós da subárvore esquerda devem ser estritamente menores que `root.val`, e **todos** os nós da subárvore direita devem ser estritamente maiores que `root.val` — por exemplo, em `[5, 4, 6, null, null, 3, 7]`, o nó `3` é menor que o pai `6`, mas viola a raiz `5` por estar na subárvore direita dela.

Para garantir essa restrição global, propagamos na DFS um **intervalo aberto** `(rangeLow, rangeHigh)` de valores permitidos para cada nó:

1. **Caso base:** se `root` for nulo, a subárvore vazia é válida (`true`).
2. **Verificação de limites:**
   - Se `rangeLow` estiver definido e `root.val <= rangeLow`, retornamos `false`.
   - Se `rangeHigh` estiver definido e `root.val >= rangeHigh`, retornamos `false`.
   - *(Note que usar `<=` e `>=` na rejeição — em vez de `<` e `>` — garante a desigualdade estrita `rangeLow < root.val < rangeHigh`, descartando valores duplicados conforme exigido pelo enunciado.)*
3. **Passo recursivo:**
   - Ao descer para a **esquerda**, o nó atual passa a ser o novo limite superior: `(rangeLow, root.val)`.
   - Ao descer para a **direita**, o nó atual passa a ser o novo limite inferior: `(root.val, rangeHigh)`.

> **Atenção aos extremos de 32 bits:** Como $-2^{31} \le \text{Node.val} \le 2^{31} - 1$, usar `null` (`Integer` em Java, `None` em Python e ponteiro `TreeNode*` `nullptr` em C++) para representar limites ausentes evita armadilhas de sentinela quando um nó possui exatamente `INT_MIN` ou `INT_MAX`.

* **Tempo:** $O(N)$, pois no pior caso (por exemplo, quando a árvore é uma BST válida ou a violação ocorre no último nó visitado) visitamos cada um dos $N$ nós exatamente uma vez, realizando trabalho $O(1)$ por nó.
* **Espaço:** $O(H)$ auxiliar devido à pilha de recursão ($O(\log N)$ em árvore balanceada e $O(N)$ em árvore degenerada). *(Abordagem ótima para entrevistas sem alterar os ponteiros da árvore; a travessia de Morris atinge $O(1)$ de espaço modificando a árvore temporariamente. Como $N \le 10^4$, em Python uma árvore degenerada com altura a partir de ~1000 pode ultrapassar o limite padrão de recursão e lançar `RecursionError` — nesses casos, uma DFS iterativa com pilha explícita evita o erro.)*

<details open>
<summary><strong>Python</strong></summary>

```python
# Definition for a binary tree node.
# class TreeNode:
#     def __init__(self, val=0, left=None, right=None):
#         self.val = val
#         self.left = left
#         self.right = right

class Solution:
    def isBST(self, root: Optional[TreeNode], range_low: Optional[int], range_high: Optional[int]) -> bool:
        if root is None:
            return True

        # Verifica se o nó atual viola o intervalo aberto (range_low, range_high)
        if range_low is not None and root.val <= range_low:
            return False
        if range_high is not None and root.val >= range_high:
            return False

        # Restringe o limite superior à esquerda e o limite inferior à direita
        return self.isBST(root.left, range_low, root.val) and self.isBST(root.right, root.val, range_high)

    def isValidBST(self, root: Optional[TreeNode]) -> bool:
        return self.isBST(root, None, None)
```

</details>

<details>
<summary><strong>Java</strong></summary>

```java
/**
 * Definition for a binary tree node.
 * public class TreeNode {
 *     int val;
 *     TreeNode left;
 *     TreeNode right;
 *     TreeNode() {}
 *     TreeNode(int val) { this.val = val; }
 *     TreeNode(int val, TreeNode left, TreeNode right) {
 *         this.val = val;
 *         this.left = left;
 *         this.right = right;
 *     }
 * }
 */

class Solution {
    public boolean isBST(TreeNode root, Integer rangeLow, Integer rangeHigh){
        if(root == null)
            return true;

        // Verifica se o nó atual viola o intervalo aberto (rangeLow, rangeHigh)
        if(rangeLow != null && root.val <= rangeLow)
            return false;
        if(rangeHigh != null && root.val >= rangeHigh)
            return false;

        // Restringe o limite superior à esquerda e o limite inferior à direita
        return isBST(root.left, rangeLow, root.val) && isBST(root.right, root.val, rangeHigh);
    }

    public boolean isValidBST(TreeNode root) {
        return isBST(root, null, null);
    }
}
```

</details>

<details>
<summary><strong>C++</strong></summary>

```cpp
/**
 * Definition for a binary tree node.
 * struct TreeNode {
 *     int val;
 *     TreeNode *left;
 *     TreeNode *right;
 *     TreeNode() : val(0), left(nullptr), right(nullptr) {}
 *     TreeNode(int x) : val(x), left(nullptr), right(nullptr) {}
 *     TreeNode(int x, TreeNode *left, TreeNode *right) : val(x), left(left), right(right) {}
 * };
 */

class Solution {
public:
    bool isBST(TreeNode* root, TreeNode* range_low, TreeNode* range_high) {
        if (root == nullptr) {
            return true;
        }

        // Verifica se o nó atual viola o intervalo aberto (range_low->val, range_high->val), quando definidos
        if (range_low != nullptr && root->val <= range_low->val) {
            return false;
        }
        if (range_high != nullptr && root->val >= range_high->val) {
            return false;
        }

        // Restringe o limite superior à esquerda e o limite inferior à direita
        return isBST(root->left, range_low, root) && isBST(root->right, root, range_high);
    }

    bool isValidBST(TreeNode* root) {
        return isBST(root, nullptr, nullptr);
    }
};
```

</details>

---

## Solução 2: DFS Iterativa com Intervalo de Limites ⭐

Aplica exatamente a mesma ideia de propagação do intervalo aberto `(rangeLow, rangeHigh)` da Solução 1, mas substitui a pilha implícita de recursão (*call stack*) por uma **pilha explícita** alocada na *heap*. Cada entrada da pilha armazena a tripla `(node, rangeLow, rangeHigh)`:

1. Se `root` for nulo, retornamos `true`. Caso contrário, empilhamos `(root, null, null)`.
2. Enquanto a pilha não estiver vazia, removemos o elemento do topo `(node, rangeLow, rangeHigh)`.
3. Verificamos se `node.val` viola o intervalo aberto permitido (`rangeLow` definido com `node.val <= rangeLow`, ou `rangeHigh` definido com `node.val >= rangeHigh`). Se violar, retornamos `false` imediatamente.
4. Empilhamos apenas os filhos não nulos com seus novos limites — primeiro o filho **direito** `(node.right, node.val, rangeHigh)` e depois o **esquerdo** `(node.left, rangeLow, node.val)`, preservando a mesma ordem esquerda → direita da DFS recursiva (LIFO).
5. Se todos os nós passarem pela validação, retornamos `true`.

Assim como na versão recursiva, os limites ausentes são representados por ausência de referência (`None` em Python, `Integer` `null` dentro de `NodeRange` em Java e `TreeNode*` `nullptr` em C++), evitando sentinelas frágeis nos extremos `INT_MIN` e `INT_MAX` e também evitando inserir `null` diretamente na `ArrayDeque` em Java.

* **Tempo:** $O(N)$, pois cada um dos $N$ nós é empilhado e desempilhado no máximo uma vez, com trabalho $O(1)$ amortizado por nó.
* **Espaço:** $O(H)$ auxiliar na pilha explícita alocada na *heap*, onde $H$ é a altura da árvore — $O(\log N)$ em árvore balanceada e $O(N)$ no pior caso em árvore degenerada (por exemplo, espinha à esquerda com filhos direitos pendentes; em uma cadeia puramente linear, a pilha mantém no máximo 1 entrada por vez). *(Como $N \le 10^4$, elimina o risco de `RecursionError` em Python e de estouro da call stack em Java/C++. Abordagem ótima sem alterar os ponteiros da árvore; a travessia de Morris atinge $O(1)$ auxiliar modificando ponteiros temporariamente.)*

<details open>
<summary><strong>Python</strong></summary>

```python
class Solution:
    def isValidBST(self, root: Optional[TreeNode]) -> bool:
        if root is None:
            return True

        stack = [(root, None, None)]

        while stack:
            node, range_low, range_high = stack.pop()

            # Verifica se o nó atual viola o intervalo aberto (range_low, range_high)
            if range_low is not None and node.val <= range_low:
                return False
            if range_high is not None and node.val >= range_high:
                return False

            # Empilha direita antes da esquerda para processar a esquerda primeiro (LIFO)
            if node.right is not None:
                stack.append((node.right, node.val, range_high))
            if node.left is not None:
                stack.append((node.left, range_low, node.val))

        return True
```

</details>

<details>
<summary><strong>Java</strong></summary>

```java
import java.util.ArrayDeque;
import java.util.Deque;

class Solution {
    private static class NodeRange {
        TreeNode node;
        Integer rangeLow;
        Integer rangeHigh;

        NodeRange(TreeNode node, Integer rangeLow, Integer rangeHigh) {
            this.node = node;
            this.rangeLow = rangeLow;
            this.rangeHigh = rangeHigh;
        }
    }

    public boolean isValidBST(TreeNode root) {
        if (root == null) {
            return true;
        }

        Deque<NodeRange> stack = new ArrayDeque<>();
        stack.push(new NodeRange(root, null, null));

        while (!stack.isEmpty()) {
            NodeRange current = stack.pop();
            TreeNode node = current.node;
            Integer rangeLow = current.rangeLow;
            Integer rangeHigh = current.rangeHigh;

            // Verifica se o nó atual viola o intervalo aberto (rangeLow, rangeHigh)
            if (rangeLow != null && node.val <= rangeLow) {
                return false;
            }
            if (rangeHigh != null && node.val >= rangeHigh) {
                return false;
            }

            // Empilha direita antes da esquerda para processar a esquerda primeiro (LIFO)
            if (node.right != null) {
                stack.push(new NodeRange(node.right, node.val, rangeHigh));
            }
            if (node.left != null) {
                stack.push(new NodeRange(node.left, rangeLow, node.val));
            }
        }

        return true;
    }
}
```

</details>

<details>
<summary><strong>C++</strong></summary>

```cpp
class Solution {
    struct NodeRange {
        TreeNode* node;
        TreeNode* range_low;
        TreeNode* range_high;
    };

public:
    bool isValidBST(TreeNode* root) {
        if (root == nullptr) {
            return true;
        }

        stack<NodeRange> st;
        st.push({root, nullptr, nullptr});

        while (!st.empty()) {
            auto [node, range_low, range_high] = st.top();
            st.pop();

            // Verifica se o nó atual viola o intervalo aberto (range_low->val, range_high->val), quando definidos
            if (range_low != nullptr && node->val <= range_low->val) {
                return false;
            }
            if (range_high != nullptr && node->val >= range_high->val) {
                return false;
            }

            // Empilha direita antes da esquerda para processar a esquerda primeiro (LIFO)
            if (node->right != nullptr) {
                st.push({node->right, node, range_high});
            }
            if (node->left != nullptr) {
                st.push({node->left, range_low, node});
            }
        }

        return true;
    }
};
```

</details>
