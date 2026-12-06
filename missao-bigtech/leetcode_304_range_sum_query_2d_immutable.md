# LeetCode 304 — Range Sum Query 2D - Immutable

* **Problema:** [LeetCode 304](https://leetcode.com/problems/range-sum-query-2d-immutable/)
* **Referência:** Missão BigTech — Soma de Prefixos
* **Dificuldade:** Medium

---

## Visão Geral das Abordagens

| Abordagem | Tempo | Espaço | Característica |
| :--- | :---: | :---: | :--- |
| **1. Soma de Prefixos 2D (1-indexada)** | $O(M \cdot N)$ pré-proc. / $O(1)$ por consulta | $O(M \cdot N)$ | Usa borda de zeros (*padding*) para simplificar o cálculo sem tratar bordas com `if` |

*(Onde $M$ é o número de linhas e $N$ é o número de colunas da matriz.)*

---

## Solução 1: Soma de Prefixos 2D com Padding (Inclusão-Exclusão)

Como a matriz é imutável e podem ocorrer até $10^4$ consultas `sumRegion`, pré-computamos uma matriz `prefix` de dimensões `(rows + 1) x (cols + 1)` onde `prefix[i][j]` armazena a soma de todos os elementos do retângulo de `(0, 0)` até `(i - 1, j - 1)`.

O deslocamento de `+1` (*padding* 1-indexado) garante uma linha `0` e uma coluna `0` preenchidas com zeros, eliminando verificações extras de borda:

1. **Construção (`__init__`):** para cada célula `(i, j)` (de `1` até `rows` e `cols`), aplicamos inclusão-exclusão:
   $$\text{prefix}[i][j] = \text{matrix}[i-1][j-1] + \text{prefix}[i-1][j] + \text{prefix}[i][j-1] - \text{prefix}[i-1][j-1]$$
   (somamos o retângulo acima e o da esquerda, e subtraímos a interseção `prefix[i-1][j-1]` somada duas vezes).
2. **Consulta (`sumRegion`):** para o retângulo de `(row1, col1)` até `(row2, col2)`, partimos da soma acumulada até `(row2 + 1, col2 + 1)`, removemos as faixas fora da região (acima de `row1` e à esquerda de `col1`) e devolvemos a interseção `prefix[row1][col1]` subtraída duas vezes.

* **Tempo:** $O(M \cdot N)$ no pré-processamento (`__init__`) e $O(1)$ por consulta (`sumRegion`).
* **Espaço:** $O(M \cdot N)$ para armazenar a matriz de somas de prefixos `prefix`.

<details open>
<summary><strong>Python</strong></summary>

```python
class NumMatrix:

    def __init__(self, matrix: list[list[int]]):
        rows, cols = len(matrix), len(matrix[0])

        # Matriz de prefixos 1-indexada com borda de zeros (padding)
        self.prefix = [[0]*(cols+1) for _ in range(rows + 1)]

        for i in range(1,rows+1): # 1-indexed (padding)
            for j in range(1,cols+1): # 1-indexed (padding)
                self.prefix[i][j] = (
                    matrix[i-1][j-1] # 0 - indexed
                    + self.prefix[i-1][j]
                    + self.prefix[i][j-1]
                    - self.prefix[i-1][j-1]
                )

    def sumRegion(self, row1: int, col1: int, row2: int, col2: int) -> int:
        # Inclusão-exclusão para obter a soma do sub-retângulo em O(1)
        ans = self.prefix[row2+1][col2+1]
        ans -= self.prefix[row2+1][col1]
        ans -= self.prefix[row1][col2+1]
        ans += self.prefix[row1][col1]
        return ans


# Your NumMatrix object will be instantiated and called as such:
# obj = NumMatrix(matrix)
# param_1 = obj.sumRegion(row1,col1,row2,col2)
```

</details>

<details>
<summary><strong>Java</strong></summary>

```java
class NumMatrix {
    private int[][] prefix;

    public NumMatrix(int[][] matrix) {
        int rows = matrix.length;
        int cols = matrix[0].length;

        // Matriz de prefixos 1-indexada com borda de zeros (padding)
        this.prefix = new int[rows + 1][cols + 1];

        for (int i = 1; i <= rows; i++) {
            for (int j = 1; j <= cols; j++) {
                this.prefix[i][j] =
                    matrix[i - 1][j - 1]
                    + this.prefix[i - 1][j]
                    + this.prefix[i][j - 1]
                    - this.prefix[i - 1][j - 1];
            }
        }
    }

    public int sumRegion(int row1, int col1, int row2, int col2) {
        // Inclusão-exclusão para obter a soma do sub-retângulo em O(1)
        int ans = this.prefix[row2 + 1][col2 + 1];
        ans -= this.prefix[row2 + 1][col1];
        ans -= this.prefix[row1][col2 + 1];
        ans += this.prefix[row1][col1];
        return ans;
    }
}
```

</details>

<details>
<summary><strong>C++</strong></summary>

```cpp
class NumMatrix {
private:
    vector<vector<int>> prefix;

public:
    NumMatrix(vector<vector<int>>& matrix) {
        int rows = matrix.size();
        int cols = matrix[0].size();

        // Matriz de prefixos 1-indexada com borda de zeros (padding)
        prefix.assign(rows + 1, vector<int>(cols + 1, 0));

        for (int i = 1; i <= rows; i++) {
            for (int j = 1; j <= cols; j++) {
                prefix[i][j] =
                    matrix[i - 1][j - 1]
                    + prefix[i - 1][j]
                    + prefix[i][j - 1]
                    - prefix[i - 1][j - 1];
            }
        }
    }

    int sumRegion(int row1, int col1, int row2, int col2) {
        // Inclusão-exclusão para obter a soma do sub-retângulo em O(1)
        int ans = prefix[row2 + 1][col2 + 1];
        ans -= prefix[row2 + 1][col1];
        ans -= prefix[row1][col2 + 1];
        ans += prefix[row1][col1];
        return ans;
    }
};
```

</details>
