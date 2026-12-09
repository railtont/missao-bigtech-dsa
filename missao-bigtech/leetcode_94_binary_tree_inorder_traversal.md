# LeetCode 94 — Binary Tree Inorder Traversal

* **Problema:** [LeetCode 94](https://leetcode.com/problems/binary-tree-inorder-traversal/)
* **Referência:** Missão BigTech — Árvores
* **Dificuldade:** Easy

---

## Visão Geral das Abordagens

| Abordagem | Tempo | Espaço | Característica |
| :--- | :---: | :---: | :--- |
| **1. DFS *In-Order* Recursiva** `⭐ Solução ótima` | $O(N)$ | $O(H)$ auxiliar | Implementação direta e enxuta; percorre `esquerda → nó atual → direita` sem mutar a árvore |

*(Onde $N$ é o número total de nós e $H$ é a altura da árvore — $O(\log N)$ em árvore balanceada e $O(N)$ no pior caso em árvore degenerada. O espaço auxiliar desconsidera a lista de saída `ans` de tamanho $N$.)*

---

## Solução 1: DFS *In-Order* Recursiva `⭐ Solução ótima`

A travessia ***in-order*** (em ordem) visita toda subárvore seguindo estritamente a sequência **esquerda → nó atual → direita**. Para montar o vetor de resposta de forma limpa, delegamos a recursão ao método auxiliar `inOrderDFS(root, ans)`, compartilhando a mesma lista acumuladora `ans` entre as chamadas (por referência em C++ e via referência ao objeto mutável em Python e Java):

1. **Caso base:** se `root` for nulo, retornamos imediatamente (também cobre diretamente o caso de árvore vazia `[]`).
2. **Subárvore esquerda:** chamamos `inOrderDFS(root.left, ans)`.
3. **Nó atual:** adicionamos `root.val` ao final de `ans`.
4. **Subárvore direita:** chamamos `inOrderDFS(root.right, ans)`.

* **Tempo:** $O(N)$, pois visitamos cada um dos $N$ nós exatamente uma vez e cada inserção ao final de `ans` leva tempo $O(1)$ amortizado.
* **Espaço:** $O(H)$ auxiliar devido à pilha de recursão ($O(\log N)$ em árvore balanceada e $O(N)$ no pior caso em árvore degenerada). Incluindo a lista de saída obrigatória `ans`, o espaço total é $O(N)$. *(Abordagem ótima para entrevistas sem alterar os ponteiros da árvore; a travessia de Morris reduz o espaço auxiliar para $O(1)$ modificando ponteiros temporariamente, e o follow-up iterativo com pilha explícita mantém as mesmas complexidades $O(N)$ de tempo e $O(H)$ auxiliar. Como o enunciado garante $0 \le N \le 100$, não há risco de `RecursionError` em Python.)*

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
    def inOrderDFS(self, root, ans):
        if root is None:
            return

        # Travessia in-order: esquerda -> nó atual -> direita
        self.inOrderDFS(root.left, ans)
        ans.append(root.val)
        self.inOrderDFS(root.right, ans)

    def inorderTraversal(self, root: TreeNode | None) -> list[int]:
        ans = []
        self.inOrderDFS(root, ans)
        return ans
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

import java.util.ArrayList;
import java.util.List;

class Solution {
    private void inOrderDFS(TreeNode root, List<Integer> ans) {
        if (root == null) {
            return;
        }

        // Travessia in-order: esquerda -> nó atual -> direita
        inOrderDFS(root.left, ans);
        ans.add(root.val);
        inOrderDFS(root.right, ans);
    }

    public List<Integer> inorderTraversal(TreeNode root) {
        List<Integer> ans = new ArrayList<>();
        inOrderDFS(root, ans);
        return ans;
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
private:
    void inOrderDFS(TreeNode* root, vector<int>& ans) {
        if (root == nullptr) {
            return;
        }

        // Travessia in-order: esquerda -> nó atual -> direita
        inOrderDFS(root->left, ans);
        ans.push_back(root->val);
        inOrderDFS(root->right, ans);
    }

public:
    vector<int> inorderTraversal(TreeNode* root) {
        vector<int> ans;
        inOrderDFS(root, ans);
        return ans;
    }
};
```

</details>
