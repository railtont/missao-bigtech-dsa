# LeetCode 200 — Number of Islands

* **Problema:** [LeetCode 200](https://leetcode.com/problems/number-of-islands/)
* **Referência:** Missão BigTech — Grafos
* **Dificuldade:** Medium

---

## Visão Geral das Abordagens

| Abordagem | Tempo | Espaço | Característica |
| :--- | :---: | :---: | :--- |
| **1. Contagem de Componentes Conexos com DFS Iterativa** | $O(N \cdot M)$ | $O(N \cdot M)$ | Explora cada ilha inteira sem modificar o `grid` original e sem risco de estouro de recursão |

*(Onde $N$ é o número de linhas e $M$ é o número de colunas de `grid`.)*

---

## Solução 1: Contagem de Componentes Conexos com DFS Iterativa

Cada ilha corresponde a um **componente conexo** de células `'1'` conectadas horizontal ou verticalmente:

1. Mantemos uma matriz `visited` (inicializada com `False`) para marcar as células já exploradas sem alterar o `grid` original.
2. Percorremos todas as células `(i, j)` da matriz: sempre que encontramos terra (`grid[i][j] == '1'`) ainda não visitada, disparamos uma **DFS iterativa** (usando `deque` como pilha via `pop()` / `append()`) para marcar todas as células pertencentes àquela mesma ilha e incrementamos `ans`.
3. Ao final da varredura, `ans` contém a quantidade exata de ilhas.

* **Tempo:** $O(N \cdot M)$, pois cada célula é visitada e empilhada no máximo uma vez, inspecionando 4 vizinhos em $O(1)$.
* **Espaço:** $O(N \cdot M)$ para a matriz `visited` e a pilha `q` da DFS no pior caso.

<details open>
<summary><strong>Python</strong></summary>

```python
from collections import deque

class Solution:
    def isValid(self, i, j, n, m):
        return i>=0 and i<n and j>=0 and j<m

    def dfs(self, i, j, n, m, grid, visited):
        # DFS iterativa marcando toda a ilha conectada à célula (i, j)
        q = deque([(i,j)])
        visited[i][j] = True

        while(len(q) > 0):
            x, y = q.pop()

            dx = [0,0,-1,1]
            dy = [1,-1,0,0]
            for idx in range(4):
                a = x + dx[idx]
                b = y + dy[idx]

                if self.isValid(a, b, n, m) and grid[a][b] == '1' and visited[a][b] == False:
                    q.append((a,b))
                    visited[a][b] = True

    def numIslands(self, grid: list[list[str]]) -> int:
        n = len(grid)
        m = len(grid[0])
        ans = 0
        visited = [[False]*m for _ in range(n)]

        # Cada célula '1' ainda não visitada inicia uma nova ilha
        for i in range(n):
            for j in range(m):
                if grid[i][j] == '1' and visited[i][j] == False:
                    self.dfs(i,j,n,m,grid,visited)
                    ans += 1
        return ans
```

</details>

<details>
<summary><strong>Java</strong></summary>

```java
import java.util.ArrayDeque;
import java.util.Deque;

class Solution {
    private boolean isValid(int i, int j, int n, int m) {
        return i >= 0 && i < n && j >= 0 && j < m;
    }

    private void dfs(int i, int j, int n, int m, char[][] grid, boolean[][] visited) {
        // DFS iterativa marcando toda a ilha conectada à célula (i, j)
        Deque<int[]> q = new ArrayDeque<>();
        q.addLast(new int[]{i, j});
        visited[i][j] = true;

        int[] dx = {0, 0, -1, 1};
        int[] dy = {1, -1, 0, 0};

        while (!q.isEmpty()) {
            int[] curr = q.removeLast();
            int x = curr[0];
            int y = curr[1];

            for (int idx = 0; idx < 4; idx++) {
                int a = x + dx[idx];
                int b = y + dy[idx];

                if (isValid(a, b, n, m) && grid[a][b] == '1' && !visited[a][b]) {
                    q.addLast(new int[]{a, b});
                    visited[a][b] = true;
                }
            }
        }
    }

    public int numIslands(char[][] grid) {
        int n = grid.length;
        int m = grid[0].length;
        int ans = 0;
        boolean[][] visited = new boolean[n][m];

        // Cada célula '1' ainda não visitada inicia uma nova ilha
        for (int i = 0; i < n; i++) {
            for (int j = 0; j < m; j++) {
                if (grid[i][j] == '1' && !visited[i][j]) {
                    dfs(i, j, n, m, grid, visited);
                    ans++;
                }
            }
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
    bool isValid(int i, int j, int n, int m) {
        return i >= 0 && i < n && j >= 0 && j < m;
    }

    void dfs(int i, int j, int n, int m, const vector<vector<char>>& grid,
             vector<vector<bool>>& visited) {
        // DFS iterativa marcando toda a ilha conectada à célula (i, j)
        deque<pair<int, int>> q;
        q.push_back({i, j});
        visited[i][j] = true;

        int dx[] = {0, 0, -1, 1};
        int dy[] = {1, -1, 0, 0};

        while (!q.empty()) {
            auto [x, y] = q.back();
            q.pop_back();

            for (int idx = 0; idx < 4; idx++) {
                int a = x + dx[idx];
                int b = y + dy[idx];

                if (isValid(a, b, n, m) && grid[a][b] == '1' && !visited[a][b]) {
                    q.push_back({a, b});
                    visited[a][b] = true;
                }
            }
        }
    }

    int numIslands(vector<vector<char>>& grid) {
        int n = grid.size();
        int m = grid[0].size();
        int ans = 0;
        vector<vector<bool>> visited(n, vector<bool>(m, false));

        // Cada célula '1' ainda não visitada inicia uma nova ilha
        for (int i = 0; i < n; i++) {
            for (int j = 0; j < m; j++) {
                if (grid[i][j] == '1' && !visited[i][j]) {
                    dfs(i, j, n, m, grid, visited);
                    ans++;
                }
            }
        }

        return ans;
    }
};
```

</details>
