# LeetCode 3898 — Find the Degree of Each Vertex

* **Problema:** [LeetCode 3898](https://leetcode.com/problems/find-the-degree-of-each-vertex/)
* **Referência:** Missão BigTech — Grafos
* **Dificuldade:** Easy

---

## Visão Geral das Abordagens

| Abordagem | Tempo | Espaço | Característica |
| :--- | :---: | :---: | :--- |
| **1. Contagem de Arestas por Linha da Matriz de Adjacência** | $O(N^2)$ | $O(1)$ auxiliar | Conta quantas entradas `1` existem em cada linha `i` para obter o grau do vértice `i` |

*(Onde $N$ é o número de vértices do grafo, ou seja, a dimensão da matriz de adjacência $N \times N$.)*

---

## Solução 1: Contagem de Arestas na Matriz de Adjacência

Em um grafo não-direcionado simples representado por uma matriz de adjacência $N \times N$, `matrix[i][j] == 1` indica que existe uma aresta conectando os vértices `i` e `j` (com `matrix[i][i] == 0`).

Portanto, o **grau** de cada vértice `i` é exatamente a quantidade de valores `1` presentes na linha `i` da matriz:

1. Para cada vértice `i` de `0` a `n - 1`, inicializamos `cnt = 0`.
2. Percorremos todas as colunas `j` de `0` a `n - 1`, incrementando `cnt` sempre que `matrix[i][j] == 1`.
3. Armazenamos `cnt` no vetor de resposta `ans`.

* **Tempo:** $O(N^2)$, pois inspecionamos cada célula da matriz $N \times N$ uma única vez.
* **Espaço:** $O(1)$ auxiliar (ou $O(N)$ considerando o vetor de resposta `ans`).

<details open>
<summary><strong>Python</strong></summary>

```python
class Solution:
    def findDegrees(self, matrix: list[list[int]]) -> list[int]:
        n = len(matrix)
        ans = []
        for i in range(n):
            # O grau do vértice i é a quantidade de arestas (1s) na linha i
            cnt = 0
            for j in range(n):
                if matrix[i][j] == 1:
                    cnt+=1
            ans.append(cnt)
        return ans
```

</details>

<details>
<summary><strong>Java</strong></summary>

```java
class Solution {
    public int[] findDegrees(int[][] matrix) {
        int n = matrix.length;
        int[] ans = new int[n];

        for (int i = 0; i < n; i++) {
            // O grau do vértice i é a quantidade de arestas (1s) na linha i
            int cnt = 0;
            for (int j = 0; j < n; j++) {
                if (matrix[i][j] == 1) {
                    cnt++;
                }
            }
            ans[i] = cnt;
        }

        return ans;
    }
}
```

</details>

<details>
<summary><strong>C++</strong></summary>

```cpp
class Solution {
public:
    vector<int> findDegrees(vector<vector<int>>& matrix) {
        int n = matrix.size();
        vector<int> ans;

        for (int i = 0; i < n; i++) {
            // O grau do vértice i é a quantidade de arestas (1s) na linha i
            int cnt = 0;
            for (int j = 0; j < n; j++) {
                if (matrix[i][j] == 1) {
                    cnt++;
                }
            }
            ans.push_back(cnt);
        }

        return ans;
    }
};
```

</details>
