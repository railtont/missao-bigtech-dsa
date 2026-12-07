# LeetCode 98 — Validate Binary Search Tree

* **Problema:** [LeetCode 98](https://leetcode.com/problems/validate-binary-search-tree/)
* **Referência:** Missão BigTech — Árvores
* **Dificuldade:** Medium

---

## Visão Geral das Abordagens

| Abordagem | Tempo | Espaço | Característica |
| :--- | :---: | :---: | :--- |
| **1. DFS com Intervalo de Limites** `⭐ Solução ótima` | $O(N)$ | $O(H)$ auxiliar | Valida cada nó contra o intervalo aberto `(rangeLow, rangeHigh)` herdado dos ancestrais, sem mutar a árvore |

*(Onde $N$ é o número total de nós e $H$ é a altura da árvore — $O(\log N)$ em árvore balanceada e $O(N)$ no pior caso em árvore degenerada.)*

---

## Solução 1: DFS com Intervalo de Limites `⭐ Solução ótima`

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
