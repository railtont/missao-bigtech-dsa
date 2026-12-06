# LeetCode 48 — Rotate Image

* **Problema:** [LeetCode 48](https://leetcode.com/problems/rotate-image/)
* **Referência:** Missão BigTech — Matrizes
* **Dificuldade:** Medium

---

## Visão Geral das Abordagens

| Abordagem | Tempo | Espaço | Característica |
| :--- | :---: | :---: | :--- |
| **1. Rotação Cíclica de 4 Posições (*In-Place*)** | $O(N^2)$ | $O(1)$ | Move diretamente cada grupo de 4 células simétricas em 90° no sentido horário sem matriz auxiliar |

*(Onde $N$ é a dimensão da matriz quadrada $N \times N$.)*

---

## Solução 1: Rotação Cíclica de 4 Posições (*In-Place*)

Ao rotacionar uma matriz $N \times N$ em **90° no sentido horário**, qualquer célula na posição $(r, c)$ vai exatamente para a posição:

$$(r, c) \mapsto (c,\; n - 1 - r)$$

Aplicando essa transformação 4 vezes consecutivas, percorremos um **ciclo fechado de 4 células** e voltamos à posição inicial. Para rotacionar toda a matriz *in-place* sem mover nenhuma célula duas vezes:

1. Percorremos apenas o **quadrante superior esquerdo**: linhas `0 .. (n + 1) // 2 - 1` e colunas `0 .. n // 2 - 1`. Essa escolha cobre exatamente um representante de cada ciclo de 4 células — tanto para $N$ par quanto para $N$ ímpar (deixando o elemento central fixo quando $N$ é ímpar).
2. A partir de cada `(i, j)` desse quadrante, guardamos o valor atual em `cur_value` e percorremos os 4 elementos do ciclo seguindo `(cur_i, cur_j) = (cur_j, n - 1 - cur_i)` — deslocando cada um deles uma posição adiante (90° no sentido horário) e carregando o valor substituído para a próxima célula do ciclo.

* **Tempo:** $O(N^2)$, pois cada célula da matriz (exceto o centro quando $N$ é ímpar) é visitada e movida exatamente uma vez.
* **Espaço:** $O(1)$, realizando toda a rotação *in-place* com apenas variáveis auxiliares constantes.

<details open>
<summary><strong>Python</strong></summary>

```python
class Solution:
    def rotate(self, matrix: list[list[int]]) -> None:

        n = len(matrix)

        # Percorre o quadrante superior esquerdo para iniciar cada ciclo de 4 células
        for i in range((n+1)//2):
            for j in range(n//2):

                cur_i, cur_j = i, j
                cur_value = matrix[i][j]

                # Desloca os 4 elementos do ciclo uma posição adiante (90 graus no sentido horário): (r, c) -> (c, n - 1 - r)
                for _ in range(4):
                    cur_i, cur_j = cur_j, n -1 -cur_i
                    prev_value = cur_value
                    cur_value = matrix[cur_i][cur_j]
                    matrix[cur_i][cur_j] = prev_value
```

</details>

<details>
<summary><strong>Java</strong></summary>

```java
class Solution {
    public void rotate(int[][] matrix) {
        int n = matrix.length;

        // Percorre o quadrante superior esquerdo para iniciar cada ciclo de 4 células
        for (int i = 0; i < (n + 1) / 2; i++) {
            for (int j = 0; j < n / 2; j++) {
                int curI = i;
                int curJ = j;
                int curValue = matrix[i][j];

                // Desloca os 4 elementos do ciclo uma posição adiante (90 graus no sentido horário): (r, c) -> (c, n - 1 - r)
                for (int step = 0; step < 4; step++) {
                    int nextI = curJ;
                    int nextJ = n - 1 - curI;
                    curI = nextI;
                    curJ = nextJ;

                    int prevValue = curValue;
                    curValue = matrix[curI][curJ];
                    matrix[curI][curJ] = prevValue;
                }
            }
        }
    }
}
```

</details>

<details>
<summary><strong>C++</strong></summary>

```cpp
class Solution {
public:
    void rotate(vector<vector<int>>& matrix) {
        int n = matrix.size();

        // Percorre o quadrante superior esquerdo para iniciar cada ciclo de 4 células
        for (int i = 0; i < (n + 1) / 2; i++) {
            for (int j = 0; j < n / 2; j++) {
                int cur_i = i;
                int cur_j = j;
                int cur_value = matrix[i][j];

                // Desloca os 4 elementos do ciclo uma posição adiante (90 graus no sentido horário): (r, c) -> (c, n - 1 - r)
                for (int step = 0; step < 4; step++) {
                    int next_i = cur_j;
                    int next_j = n - 1 - cur_i;
                    cur_i = next_i;
                    cur_j = next_j;

                    int prev_value = cur_value;
                    cur_value = matrix[cur_i][cur_j];
                    matrix[cur_i][cur_j] = prev_value;
                }
            }
        }
    }
};
```

</details>
