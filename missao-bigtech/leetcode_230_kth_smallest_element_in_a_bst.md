# LeetCode 230 — Kth Smallest Element in a BST

* **Problema:** [LeetCode 230](https://leetcode.com/problems/kth-smallest-element-in-a-bst/)
* **Referência:** Missão BigTech — Árvores
* **Dificuldade:** Medium

---

## Visão Geral das Abordagens

| Abordagem | Tempo | Espaço | Característica |
| :--- | :---: | :---: | :--- |
| **1. Travessia *In-Order* com Contador e Parada Antecipada** `⭐ Solução ótima` | $O(H + k)$ | $O(H)$ auxiliar | Dispensa a lista auxiliar e interrompe a recursão assim que o $k$-ésimo menor elemento é encontrado |
| **2. Travessia *In-Order* com Lista Auxiliar** | $O(N)$ | $O(N)$ auxiliar | Mais direta: coleta todos os valores em ordem crescente em `ans` e retorna `ans[k - 1]` |

*(Onde $N$ é o número total de nós da BST, $H$ é a altura da árvore — $O(\log N)$ em uma árvore balanceada e $O(N)$ no pior caso em uma árvore degenerada — e $k$ é a posição buscada, 1-indexada.)*

> **Follow-up:** Para o cenário em que a BST sofre inserções e remoções frequentes, veja **[Follow-up: BST Modificada com Frequência](#follow-up-bst-modificada-com-frequência)** — consultas e atualizações em $O(\log N)$ usando árvore autobalanceada e peso das subárvores.

---

## Solução 1: Travessia *In-Order* com Contador e Parada Antecipada `⭐ Solução ótima`

Em uma Árvore Binária de Busca (BST), a travessia ***in-order*** (`esquerda → nó atual → direita`) visita todos os nós em **ordem crescente** de valor. Portanto, não precisamos armazenar a sequência inteira em uma lista nem percorrer o restante da árvore após encontrar o $k$-ésimo elemento (com `k` **1-indexado**):

1. Inicializamos `cnt = 0` (quantidade de nós já processados) e `ans` para guardar o resultado (`None` em Python e `null` em Java; em C++, `cnt >= k` indica que a resposta já foi encontrada).
2. Na função recursiva `dfs(root)`:
   - **Caso base (com parada antecipada):** se `root` for nulo ou o $k$-ésimo elemento já tiver sido encontrado (`ans is not None`), retornamos imediatamente.
   - Visitamos primeiro a subárvore esquerda (`dfs(root.left)`).
   - Incrementamos `cnt`; se `cnt == k`, registramos `ans = root.val`.
   - Visitamos a subárvore direita (`dfs(root.right)`), que retorna em $O(1)$ caso a resposta já tenha sido encontrada.
3. Como o enunciado garante $1 \le k \le N$, `ans` sempre será preenchido antes do retorno.

* **Tempo:** $O(H + k)$. A descida inicial até o menor elemento custa $O(H)$, a visita em ordem até o $k$-ésimo nó custa $O(k)$ e, após definir `ans`, o desempilhamento dos ancestrais restantes executa trabalho $O(1)$ por nível (`cnt` ainda é incrementado para valores maiores que `k`, sem sobrescrever `ans`, e cada chamada à direita retorna imediatamente). No pior caso (árvore degenerada ou $k = N$), equivale a $O(N)$.
* **Espaço:** $O(H)$ auxiliar devido à pilha de recursão ($O(\log N)$ em árvore balanceada e $O(N)$ no pior caso em árvore degenerada). *(Abordagem ótima para entrevistas sem alterar os ponteiros da árvore; a travessia de Morris atinge $O(1)$ de espaço modificando ponteiros temporariamente. Como $N \le 10^4$, em Python uma BST degenerada com altura a partir de ~1000 pode atingir o limite padrão de recursão e lançar `RecursionError` — nesses casos, uma travessia in-order iterativa com pilha explícita evita o erro mantendo tempo $O(H + k)$ e espaço $O(H)$.)*

<details open>
<summary><strong>Python</strong></summary>

```python
# Definition for a binary tree node.
# class TreeNode:
#     def __init__(self, val=0, left=None, right=None):
#         self.val = val
#         self.left = left
#         self.right = right

class Solution:  # Complexidade: tempo O(H + k), espaço O(H)
    def kthSmallest(self, root: TreeNode | None, k: int) -> int:
        ans = None
        cnt = 0

        def dfs(root):  # Pilha de recursão: espaço O(H)
            nonlocal ans, cnt
            # Interrompe ao atingir nó nulo ou após encontrar a resposta
            if root is None or ans is not None:
                return

            dfs(root.left)
            # Conta o nó atual na ordem crescente (in-order)
            cnt += 1
            if cnt == k:
                ans = root.val
            dfs(root.right)

        dfs(root)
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

class Solution {
    private Integer ans;
    private int cnt;

    private void dfs(TreeNode root, int k) {
        // Interrompe ao atingir nó nulo ou após encontrar a resposta
        if (root == null || ans != null) {
            return;
        }

        dfs(root.left, k);
        // Conta o nó atual na ordem crescente (in-order)
        cnt++;
        if (cnt == k) {
            ans = root.val;
        }
        dfs(root.right, k);
    }

    public int kthSmallest(TreeNode root, int k) {
        ans = null;
        cnt = 0;
        dfs(root, k);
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
    void dfs(TreeNode* root, int k, int& cnt, int& ans) {
        // Interrompe ao atingir nó nulo ou após encontrar o k-ésimo nó
        if (root == nullptr || cnt >= k) {
            return;
        }

        dfs(root->left, k, cnt, ans);
        // Conta o nó atual na ordem crescente (in-order)
        cnt++;
        if (cnt == k) {
            ans = root->val;
        }
        dfs(root->right, k, cnt, ans);
    }

public:
    int kthSmallest(TreeNode* root, int k) {
        int ans = 0;
        int cnt = 0;
        dfs(root, k, cnt, ans);
        return ans;
    }
};
```

</details>

---

## Solução 2: Travessia *In-Order* com Lista Auxiliar

Esta versão aplica a propriedade da travessia ***in-order*** em BST de forma ainda mais direta:

1. Criamos uma lista vazia `ans`.
2. Executamos `dfs(root, ans)` visitando `root.left`, adicionando `root.val` ao final de `ans` e visitando `root.right`. Ao término, `ans` contém todos os valores da BST ordenados em ordem crescente.
3. Como `k` é **1-indexado**, retornamos `ans[k - 1]`.

* **Tempo:** $O(N)$, visitando cada um dos $N$ nós uma única vez (inserção ao final da lista em $O(1)$ amortizado) e realizando acesso final em $O(1)$.
* **Espaço:** $O(N)$ auxiliar — $O(N)$ para armazenar todos os valores em `ans` somados a $O(H)$ da pilha de recursão, resultando em $O(N + H) = O(N)$. *(Assim como na Solução 1, em Python árvores degeneradas com $N \le 10^4$ podem exceder o limite padrão de recursão.)*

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
    def kthSmallest(self, root: TreeNode | None, k: int) -> int:

        def dfs(root, ans):
            if root is None:
                return

            # Travessia in-order: esquerda -> nó atual -> direita
            dfs(root.left, ans)
            ans.append(root.val)
            dfs(root.right, ans)

        ans = []
        dfs(root, ans)
        # k é 1-indexado, portanto o k-ésimo menor está no índice k - 1
        return ans[k-1]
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
    private void dfs(TreeNode root, List<Integer> ans) {
        if (root == null) {
            return;
        }

        // Travessia in-order: esquerda -> nó atual -> direita
        dfs(root.left, ans);
        ans.add(root.val);
        dfs(root.right, ans);
    }

    public int kthSmallest(TreeNode root, int k) {
        List<Integer> ans = new ArrayList<>();
        dfs(root, ans);
        // k é 1-indexado, portanto o k-ésimo menor está no índice k - 1
        return ans.get(k - 1);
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
    void dfs(TreeNode* root, vector<int>& ans) {
        if (root == nullptr) {
            return;
        }

        // Travessia in-order: esquerda -> nó atual -> direita
        dfs(root->left, ans);
        ans.push_back(root->val);
        dfs(root->right, ans);
    }

public:
    int kthSmallest(TreeNode* root, int k) {
        vector<int> ans;
        dfs(root, ans);
        // k é 1-indexado, portanto o k-ésimo menor está no índice k - 1
        return ans[k - 1];
    }
};
```

</details>

---

## Follow-up: BST Modificada com Frequência

> *E se a BST for modificada com frequência (inserções e remoções) e precisarmos consultar o $k$-ésimo menor elemento repetidas vezes?*

**Solução:** Combinar uma **BST autobalanceada** (**AVL**, **Red-Black Tree** ou **Treap**) com o armazenamento do **peso (tamanho da subárvore)** em cada nó — estrutura conhecida como ***Order Statistic Tree*** (Árvore de Estatística de Ordem), onde `size(node) = 1 + size(node.left) + size(node.right)`.

Com o tamanho de cada subárvore disponível em $O(1)$, a busca decide em qual ramo descer a cada nó, percorrendo **um único caminho** da raiz até a resposta:

* Seja `left_size = size(node.left)` (ou `0` se `node.left` for nulo):
  1. Se `k <= left_size`: o elemento está na **subárvore esquerda** → descemos para `node.left` mantendo `k`.
  2. Se `k == left_size + 1`: o **nó atual** é o $k$-ésimo menor → retornamos `node.val`.
  3. Se `k > left_size + 1`: o elemento está na **subárvore direita** → descemos para `node.right` atualizando `k = k - left_size - 1`.

Como o balanceamento mantém a altura da árvore em $H = O(\log N)$:

* **Consulta (`kthSmallest`):** $O(\log N)$ *(pior caso em AVL e Red-Black Tree; esperado em Treap)*.
* **Manutenção (inserção e remoção):** $O(\log N)$ por operação — os pesos são atualizados apenas nos nós do caminho percorrido, e cada rotação de balanceamento recalcula `size` em $O(1)$.
* **Espaço:** $O(N)$ para armazenar a árvore ($O(1)$ extra por nó para o peso da subárvore), com $O(1)$ de espaço auxiliar na consulta iterativa (ou $O(\log N)$ na recursiva).
