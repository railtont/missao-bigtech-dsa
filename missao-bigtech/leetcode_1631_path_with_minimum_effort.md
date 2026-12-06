# LeetCode 1631 — Path With Minimum Effort

* **Problema:** [LeetCode 1631](https://leetcode.com/problems/path-with-minimum-effort/)
* **Referência:** Missão BigTech — Busca Binária
* **Dificuldade:** Medium

---

## Visão Geral das Abordagens

| Abordagem | Tempo | Espaço | Característica |
| :--- | :---: | :---: | :--- |
| **1. Busca Binária na Resposta + DFS** | $O(N \cdot M \cdot \log H)$ | $O(N \cdot M)$ | Explora a monotonicidade do esforço máximo permitido e verifica a travessia com DFS no grid |

*(Onde $N$ e $M$ são as dimensões do grid `heights` e $H$ é o limite superior do esforço testado na busca binária, $H = 2 \times 10^6$.)*

---

## Solução 1: Busca Binária na Resposta com DFS

A propriedade-chave do problema é **monotônica**: se é possível ir de `(0, 0)` até `(n - 1, m - 1)` usando apenas arestas com diferença de altura $\le \text{cap}$, então também é possível para qualquer capacidade maior que `cap`.

Isso permite aplicar **busca binária diretamente sobre o valor da resposta** (`cap` entre `0` e `2e6`):

1. **Verificação (`sucessoAtravessia`):** executamos uma **DFS** a partir de `(0, 0)` transitando apenas para vizinhos ortogonais cuja diferença absoluta de altura seja `<= cap`. Ao final, verificamos se `(n - 1, m - 1)` foi visitado.
2. **Caso de borda:** se `cap = 0` já permite atravessar, retornamos `0` imediatamente.
3. **Busca binária (`while left + 1 < right`):** mantemos a invariante de que `left` **não** permite atravessar e `right` **permite** atravessar. Se `mid` permite a travessia, atualizamos `right = mid`; caso contrário, `left = mid`. Ao término, `right` é o menor esforço possível.

* **Tempo:** $O(N \cdot M \cdot \log H)$, realizando $O(\log H)$ iterações da busca binária (cerca de 21 iterações para $H = 2 \times 10^6$), cada uma rodando uma DFS em $O(N \cdot M)$.
* **Espaço:** $O(N \cdot M)$ para a matriz `visitado` e a pilha de recursão da DFS.

<details open>
<summary><strong>Python</strong></summary>

```python
class Solution:
    def isInside(self, x, y, n, m):
        return x >= 0 and x < n and y >= 0 and y < m

    def dfs(self, x, y, n, m, heights, visitado, cap):
        visitado[x][y] = True
        dx = [1, -1, 0, 0]
        dy = [0, 0, 1, -1]

        for i in range(4):
            n_x = x + dx[i]
            n_y = y + dy[i]

            if not self.isInside(n_x, n_y, n, m):
                continue

            # Só atravessa para o vizinho se a diferença de altura respeitar o limite cap
            if abs(heights[x][y] - heights[n_x][n_y]) <= cap and not visitado[n_x][n_y]:
                self.dfs(n_x, n_y, n, m, heights, visitado, cap)

    def sucessoAtravessia(self, cap, heights):
        n = len(heights)
        m = len(heights[0])

        visitado = [[False] * m for _ in range(n)]
        self.dfs(0, 0, n, m, heights, visitado, cap)

        return visitado[n - 1][m - 1]

    def minimumEffortPath(self, heights: List[List[int]]) -> int:

        left = 0
        right = 2e6

        # Casos de borda
        if self.sucessoAtravessia(0, heights):
            return 0

        # Busca binária na resposta
        while left + 1 < right:  # O(log H)
            mid = int((left + right) / 2)

            if self.sucessoAtravessia(mid, heights):  # O(N * M)
                right = mid
            else:
                left = mid

        return right
```

</details>

<details>
<summary><strong>Java</strong></summary>

```java
class Solution {
    private boolean isInside(int x, int y, int n, int m) {
        return x >= 0 && x < n && y >= 0 && y < m;
    }

    private void dfs(int x, int y, int n, int m, int[][] heights, boolean[][] visitado, int cap) {
        visitado[x][y] = true;
        int[] dx = {1, -1, 0, 0};
        int[] dy = {0, 0, 1, -1};

        for (int i = 0; i < 4; i++) {
            int nX = x + dx[i];
            int nY = y + dy[i];

            if (!isInside(nX, nY, n, m)) {
                continue;
            }

            // Só atravessa para o vizinho se a diferença de altura respeitar o limite cap
            if (Math.abs(heights[x][y] - heights[nX][nY]) <= cap && !visitado[nX][nY]) {
                dfs(nX, nY, n, m, heights, visitado, cap);
            }
        }
    }

    private boolean sucessoAtravessia(int cap, int[][] heights) {
        int n = heights.length;
        int m = heights[0].length;

        boolean[][] visitado = new boolean[n][m];
        dfs(0, 0, n, m, heights, visitado, cap);

        return visitado[n - 1][m - 1];
    }

    public int minimumEffortPath(int[][] heights) {
        int left = 0;
        int right = 2_000_000;

        // Casos de borda
        if (sucessoAtravessia(0, heights)) {
            return 0;
        }

        // Busca binária na resposta
        while (left + 1 < right) {
            int mid = (left + right) / 2;

            if (sucessoAtravessia(mid, heights)) {
                right = mid;
            } else {
                left = mid;
            }
        }

        return right;
    }
}
```

</details>

<details>
<summary><strong>C++</strong></summary>

```cpp
class Solution {
public:
    bool isInside(int x, int y, int n, int m) {
        return x >= 0 && x < n && y >= 0 && y < m;
    }

    void dfs(int x, int y, int n, int m, const vector<vector<int>>& heights,
             vector<vector<bool>>& visitado, int cap) {
        visitado[x][y] = true;
        int dx[] = {1, -1, 0, 0};
        int dy[] = {0, 0, 1, -1};

        for (int i = 0; i < 4; i++) {
            int n_x = x + dx[i];
            int n_y = y + dy[i];

            if (!isInside(n_x, n_y, n, m)) {
                continue;
            }

            // Só atravessa para o vizinho se a diferença de altura respeitar o limite cap
            if (abs(heights[x][y] - heights[n_x][n_y]) <= cap && !visitado[n_x][n_y]) {
                dfs(n_x, n_y, n, m, heights, visitado, cap);
            }
        }
    }

    bool sucessoAtravessia(int cap, const vector<vector<int>>& heights) {
        int n = heights.size();
        int m = heights[0].size();

        vector<vector<bool>> visitado(n, vector<bool>(m, false));
        dfs(0, 0, n, m, heights, visitado, cap);

        return visitado[n - 1][m - 1];
    }

    int minimumEffortPath(vector<vector<int>>& heights) {
        int left = 0;
        int right = 2000000;

        // Casos de borda
        if (sucessoAtravessia(0, heights)) {
            return 0;
        }

        // Busca binária na resposta
        while (left + 1 < right) {
            int mid = (left + right) / 2;

            if (sucessoAtravessia(mid, heights)) {
                right = mid;
            } else {
                left = mid;
            }
        }

        return right;
    }
};
```

</details>
