# LeetCode 766 — Toeplitz Matrix

* **Problema:** [LeetCode 766](https://leetcode.com/problems/toeplitz-matrix/)
* **Referência:** Missão BigTech — Matrizes
* **Dificuldade:** Easy

---

## Visão Geral das Abordagens

| Abordagem | Tempo | Espaço | Característica |
| :--- | :---: | :---: | :--- |
| **1. Identificação da Diagonal por `i - j`** | $O(N \cdot M)$ | $O(1)$ | Compara cada célula diretamente com o elemento inicial da sua diagonal na primeira linha ou primeira coluna |

*(Onde $N$ é o número de linhas e $M$ é o número de colunas da matriz.)*

---

## Solução 1: Identificação da Diagonal pela Diferença `i - j`

Em uma matriz, todas as células `(i, j)` pertencentes à mesma diagonal (no sentido superior-esquerdo → inferior-direito) possuem exatamente a mesma diferença `i - j`. Além disso, o **elemento inicial** de cada diagonal fica sempre na borda superior ou na borda esquerda da matriz:

- Se `i - j < 0` (acima da diagonal principal), a diagonal começa na **primeira linha**, na posição `(0, -(i - j))`.
- Se `i - j >= 0` (na diagonal principal ou abaixo dela), a diagonal começa na **primeira coluna**, na posição `(i - j, 0)`.

Percorremos todas as células da matriz comparando `matrix[i][j]` com o elemento inicial da sua diagonal. Se qualquer elemento divergir, retornamos `False` imediatamente; se todos coincidirem, a matriz é de Toeplitz (`True`).

* **Tempo:** $O(N \cdot M)$, visitando cada célula da matriz no máximo uma vez com comparação em $O(1)$.
* **Espaço:** $O(1)$, sem utilizar nenhuma estrutura auxiliar (como mapas de diagonais).

<details open>
<summary><strong>Python</strong></summary>

```python
class Solution:
    def isToeplitzMatrix(self, matrix: list[list[int]]) -> bool:
        n = len(matrix)
        m = len(matrix[0])

        for i in range(n):
            for j in range(m):
                # Células na mesma diagonal compartilham o mesmo valor de (i - j)
                digonal = i-j

                # Compara com o elemento inicial da diagonal (primeira linha ou primeira coluna)
                if(digonal < 0):
                    if(matrix[i][j] != matrix[0][-digonal]):
                        return False
                else:
                    if(matrix[i][j] != matrix[digonal][0]):
                        return False
        return True
```

</details>

<details>
<summary><strong>Java</strong></summary>

```java
class Solution {
    public boolean isToeplitzMatrix(int[][] matrix) {
        int n = matrix.length;
        int m = matrix[0].length;

        for (int i = 0; i < n; i++) {
            for (int j = 0; j < m; j++) {
                // Células na mesma diagonal compartilham o mesmo valor de (i - j)
                int diagonal = i - j;

                // Compara com o elemento inicial da diagonal (primeira linha ou primeira coluna)
                if (diagonal < 0) {
                    if (matrix[i][j] != matrix[0][-diagonal]) {
                        return false;
                    }
                } else {
                    if (matrix[i][j] != matrix[diagonal][0]) {
                        return false;
                    }
                }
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
public:
    bool isToeplitzMatrix(vector<vector<int>>& matrix) {
        int n = matrix.size();
        int m = matrix[0].size();

        for (int i = 0; i < n; i++) {
            for (int j = 0; j < m; j++) {
                // Células na mesma diagonal compartilham o mesmo valor de (i - j)
                int diagonal = i - j;

                // Compara com o elemento inicial da diagonal (primeira linha ou primeira coluna)
                if (diagonal < 0) {
                    if (matrix[i][j] != matrix[0][-diagonal]) {
                        return false;
                    }
                } else {
                    if (matrix[i][j] != matrix[diagonal][0]) {
                        return false;
                    }
                }
            }
        }

        return true;
    }
};
```

</details>
