# LeetCode 701 — Insert into a Binary Search Tree

* **Problema:** [LeetCode 701](https://leetcode.com/problems/insert-into-a-binary-search-tree/)
* **Referência:** Missão BigTech — Árvores
* **Dificuldade:** Medium

---

## Visão Geral das Abordagens

| Abordagem | Tempo | Espaço | Característica |
| :--- | :---: | :---: | :--- |
| **1. Inserção Iterativa** `⭐ Solução ótima` | $O(H)$ | $O(1)$ auxiliar | Melhor uso de memória; percorre a BST até o ponto de inserção sem pilha de recursão |
| **2. Inserção Recursiva** | $O(H)$ | $O(H)$ auxiliar | Código mais enxuto e idiomático; reconecta o novo nó no retorno das chamadas recursivas |

*(Onde $H$ é a altura da árvore — $O(\log N)$ em uma BST balanceada e $O(N)$ no pior caso em uma árvore degenerada, com $N$ sendo o número de nós.)*

---

## Solução 1: Inserção Iterativa `⭐ Solução ótima`

Em uma Árvore Binária de Busca (BST), todo novo valor pode ser inserido diretamente como **folha**, mantendo a propriedade da árvore intacta. Como o enunciado garante que `val` **não existe** previamente na BST, sempre temos `val < cur_node.val` ou `val > cur_node.val`:

1. **Árvore vazia:** se `root` for nulo, criamos e retornamos `TreeNode(val)` como nova raiz.
2. **Descida iterativa:** partindo de `cur_node = root`, repetimos:
   - Se `val < cur_node.val`: avançamos para `cur_node.left` caso exista; caso contrário, inserimos o novo nó em `cur_node.left` e encerramos o laço (`break`).
   - Caso contrário (`val > cur_node.val`): avançamos para `cur_node.right` caso exista; caso contrário, inserimos o novo nó em `cur_node.right` e encerramos o laço (`break`).
3. Retornamos a raiz original `root`.

* **Tempo:** $O(H)$, descendo um único caminho da raiz até o ponto de inserção ($O(\log N)$ em árvore balanceada e $O(N)$ no pior caso em árvore degenerada).
* **Espaço:** $O(1)$ auxiliar (além do novo nó alocado), utilizando apenas o ponteiro `cur_node`.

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
    def insertIntoBST(self, root: Optional[TreeNode], val: int) -> Optional[TreeNode]:
        cur_node = root

        # Se a árvore estiver vazia, o novo nó se torna a raiz
        if root is None:
            return TreeNode(val)

        while True:
            if val < cur_node.val:
                # Desce para a esquerda ou insere quando encontra espaço vazio
                if cur_node.left is not None:
                    cur_node = cur_node.left
                else:
                    cur_node.left = TreeNode(val)
                    break
            else:
                # Desce para a direita ou insere quando encontra espaço vazio
                if cur_node.right is not None:
                    cur_node = cur_node.right
                else:
                    cur_node.right = TreeNode(val)
                    break

        return root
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
    public TreeNode insertIntoBST(TreeNode root, int val) {
        TreeNode cur_node = root;

        // Se a árvore estiver vazia, o novo nó se torna a raiz
        if(root == null)
            return new TreeNode(val);

        while(true){
            if(val < cur_node.val){
                // Desce para a esquerda ou insere quando encontra espaço vazio
                if(cur_node.left != null)
                    cur_node = cur_node.left;
                else{
                    cur_node.left = new TreeNode(val);
                    break;
                }
            }
            else{
                // Desce para a direita ou insere quando encontra espaço vazio
                if(cur_node.right != null)
                    cur_node = cur_node.right;
                else{
                    cur_node.right = new TreeNode(val);
                    break;
                }
            }
        }
        return root;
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
    TreeNode* insertIntoBST(TreeNode* root, int val) {
        TreeNode* cur_node = root;

        // Se a árvore estiver vazia, o novo nó se torna a raiz
        if (root == nullptr) {
            return new TreeNode(val);
        }

        while (true) {
            if (val < cur_node->val) {
                // Desce para a esquerda ou insere quando encontra espaço vazio
                if (cur_node->left != nullptr) {
                    cur_node = cur_node->left;
                } else {
                    cur_node->left = new TreeNode(val);
                    break;
                }
            } else {
                // Desce para a direita ou insere quando encontra espaço vazio
                if (cur_node->right != nullptr) {
                    cur_node = cur_node->right;
                } else {
                    cur_node->right = new TreeNode(val);
                    break;
                }
            }
        }

        return root;
    }
};
```

</details>

---

## Solução 2: Inserção Recursiva

A versão recursiva insere `val` exatamente na mesma posição folha, delegando a inserção para a subárvore esquerda ou direita e reatribuindo o retorno ao ponteiro do pai:

1. **Caso base:** se `root` for nulo, encontramos a posição vazia — criamos e retornamos o novo nó `TreeNode(val)`.
2. **Passo recursivo:** como `val` não existe na BST:
   - Se `val < root.val`, fazemos `root.left = insertIntoBST(root.left, val)`.
   - Caso contrário (`val > root.val`), fazemos `root.right = insertIntoBST(root.right, val)`.
3. Retornamos `root` para manter a ligação com o nó pai (para os ancestrais acima do ponto de inserção, a atribuição apenas mantém o mesmo filho já existente; no pai direto, anexa o novo nó criado no caso base).

* **Tempo:** $O(H)$, visitando um único caminho da raiz até o ponto de inserção ($O(\log N)$ em árvore balanceada e $O(N)$ no pior caso em árvore degenerada).
* **Espaço:** $O(H)$ auxiliar devido à pilha de recursão ($O(\log N)$ balanceada e $O(N)$ degenerada, além do novo nó alocado em $O(1)$). *(Como o enunciado permite até $N = 10^4$ nós, em Python uma árvore degenerada com altura a partir de ~1000 pode ultrapassar o limite padrão de recursão e lançar `RecursionError`; nesses casos, a solução iterativa é mais segura.)*

<details open>
<summary><strong>Python</strong></summary>

```python
class Solution:
    def insertIntoBST(self, root: Optional[TreeNode], val: int) -> Optional[TreeNode]:
        # Caso base: posição vazia encontrada, cria e retorna o novo nó
        if root is None:
            return TreeNode(val)

        # Insere na subárvore correspondente e atualiza o ponteiro do filho
        if val < root.val:
            root.left = self.insertIntoBST(root.left, val)
        else:
            root.right = self.insertIntoBST(root.right, val)

        return root
```

</details>

<details>
<summary><strong>Java</strong></summary>

```java
class Solution {
    public TreeNode insertIntoBST(TreeNode root, int val) {
        // Caso base: posição vazia encontrada, cria e retorna o novo nó
        if (root == null) {
            return new TreeNode(val);
        }

        // Insere na subárvore correspondente e atualiza o ponteiro do filho
        if (val < root.val) {
            root.left = insertIntoBST(root.left, val);
        } else {
            root.right = insertIntoBST(root.right, val);
        }

        return root;
    }
}
```

</details>

<details>
<summary><strong>C++</strong></summary>

```cpp
class Solution {
public:
    TreeNode* insertIntoBST(TreeNode* root, int val) {
        // Caso base: posição vazia encontrada, cria e retorna o novo nó
        if (root == nullptr) {
            return new TreeNode(val);
        }

        // Insere na subárvore correspondente e atualiza o ponteiro do filho
        if (val < root->val) {
            root->left = insertIntoBST(root->left, val);
        } else {
            root->right = insertIntoBST(root->right, val);
        }

        return root;
    }
};
```

</details>
