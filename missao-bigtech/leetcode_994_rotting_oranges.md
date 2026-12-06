# LeetCode 994 — Rotting Oranges

* **Problema:** [LeetCode 994](https://leetcode.com/problems/rotting-oranges/)
* **Referência:** Missão BigTech — Grafos
* **Dificuldade:** Medium

---

## Visão Geral das Abordagens

| Abordagem | Tempo | Espaço | Característica |
| :--- | :---: | :---: | :--- |
| **1. BFS Multi-Origem (*Multi-Source BFS*)** | $O(N \cdot M)$ | $O(N \cdot M)$ | Inicia simultaneamente a partir de todas as laranjas podres para encontrar o menor tempo até apodrecer cada laranja fresca |

*(Onde $N$ é o número de linhas e $M$ é o número de colunas de `grid`.)*

---

## Solução 1: BFS Multi-Origem (*Multi-Source BFS*)

Como todas as laranjas podres (`2`) contaminam suas vizinhas frescas (`1`) **ao mesmo tempo** a cada minuto, o problema equivale a calcular a menor distância de cada laranja fresca até a laranja podre mais próxima usando **BFS multi-origem**:

1. **Inicialização:** enfileiramos todas as posições com `grid[i][j] == 2` em `fila` com distância inicial `dist[i][j] = 0`.
2. **Propagação (BFS):** a cada passo, removemos `(x, y)` do início da fila e verificamos seus 4 vizinhos ortogonais. Sempre que um vizinho válido for uma laranja fresca (`grid[next_x][next_y] == 1`), registramos `dist[next_x][next_y] = 1 + dist[x][y]`, marcamos como podre (`2`) *in-place* (evitando revisitar a célula sem precisar de uma matriz `visited` extra) e enfileiramos.
3. **Verificação final:** percorremos o grid ao fim da BFS:
   - Se restar qualquer laranja fresca (`1`), é impossível contaminar todas → retornamos `-1`.
   - Caso contrário, retornamos o maior valor de `dist[i][j]` encontrado (ou `0` caso não houvesse laranjas frescas).

* **Tempo:** $O(N \cdot M)$, pois cada célula entra na fila da BFS no máximo uma vez e inspeciona no máximo 4 vizinhos.
* **Espaço:** $O(N \cdot M)$ para a matriz `dist` e a fila `fila`.

<details open>
<summary><strong>Python</strong></summary>

```python
from collections import deque

class Solution:
    def orangesRotting(self, grid: list[list[int]]) -> int:
        n = len(grid)
        m = len(grid[0])

        # BFS multi-origem: enfileira todas as laranjas inicialmente podres
        fila = deque()
        dist = [[-1]*m for _ in range(n)]

        for i in range(n):
            for j in range(m):
                if(grid[i][j] == 2):
                    fila.append((i,j))
                    dist[i][j] = 0

        while(len(fila) > 0):
            x, y = fila.popleft()

            dx = [0,0,-1,1]
            dy = [1,-1,0,0]
            for i in range(4):
                next_x = x + dx[i]
                next_y = y + dy[i]

                # Fora dos limites do grid
                if next_x < 0 or next_x >=n:
                    continue
                if next_y < 0 or next_y >=m:
                    continue

                # Contamina laranja fresca adjacente no minuto seguinte
                if(grid[next_x][next_y] == 1):
                    dist[next_x][next_y] = 1 + dist[x][y]
                    fila.append((next_x, next_y))
                    grid[next_x][next_y] = 2

        # Se sobrar alguma laranja fresca, retorna -1; senão, o tempo máximo
        ans = 0
        for i in range(n):
            for j in range(m):
                if(grid[i][j] == 1):
                    return -1
                if(grid[i][j] == 2):
                    ans = max(ans, dist[i][j])
        return ans
```

</details>

<details>
<summary><strong>Java</strong></summary>

```java
import java.util.ArrayDeque;
import java.util.Arrays;
import java.util.Queue;

class Solution {
    public int orangesRotting(int[][] grid) {
        int n = grid.length;
        int m = grid[0].length;

        // BFS multi-origem: enfileira todas as laranjas inicialmente podres
        Queue<int[]> fila = new ArrayDeque<>();
        int[][] dist = new int[n][m];
        for (int i = 0; i < n; i++) {
            Arrays.fill(dist[i], -1);
        }

        for (int i = 0; i < n; i++) {
            for (int j = 0; j < m; j++) {
                if (grid[i][j] == 2) {
                    fila.offer(new int[]{i, j});
                    dist[i][j] = 0;
                }
            }
        }

        int[] dx = {0, 0, -1, 1};
        int[] dy = {1, -1, 0, 0};

        while (!fila.isEmpty()) {
            int[] curr = fila.poll();
            int x = curr[0];
            int y = curr[1];

            for (int i = 0; i < 4; i++) {
                int nextX = x + dx[i];
                int nextY = y + dy[i];

                // Fora dos limites do grid
                if (nextX < 0 || nextX >= n) {
                    continue;
                }
                if (nextY < 0 || nextY >= m) {
                    continue;
                }

                // Contamina laranja fresca adjacente no minuto seguinte
                if (grid[nextX][nextY] == 1) {
                    dist[nextX][nextY] = 1 + dist[x][y];
                    fila.offer(new int[]{nextX, nextY});
                    grid[nextX][nextY] = 2;
                }
            }
        }

        // Se sobrar alguma laranja fresca, retorna -1; senão, o tempo máximo
        int ans = 0;
        for (int i = 0; i < n; i++) {
            for (int j = 0; j < m; j++) {
                if (grid[i][j] == 1) {
                    return -1;
                }
                if (grid[i][j] == 2) {
                    ans = Math.max(ans, dist[i][j]);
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
    int orangesRotting(vector<vector<int>>& grid) {
        int n = grid.size();
        int m = grid[0].size();

        // BFS multi-origem: enfileira todas as laranjas inicialmente podres
        queue<pair<int, int>> fila;
        vector<vector<int>> dist(n, vector<int>(m, -1));

        for (int i = 0; i < n; i++) {
            for (int j = 0; j < m; j++) {
                if (grid[i][j] == 2) {
                    fila.push({i, j});
                    dist[i][j] = 0;
                }
            }
        }

        int dx[] = {0, 0, -1, 1};
        int dy[] = {1, -1, 0, 0};

        while (!fila.empty()) {
            auto [x, y] = fila.front();
            fila.pop();

            for (int i = 0; i < 4; i++) {
                int next_x = x + dx[i];
                int next_y = y + dy[i];

                // Fora dos limites do grid
                if (next_x < 0 || next_x >= n) {
                    continue;
                }
                if (next_y < 0 || next_y >= m) {
                    continue;
                }

                // Contamina laranja fresca adjacente no minuto seguinte
                if (grid[next_x][next_y] == 1) {
                    dist[next_x][next_y] = 1 + dist[x][y];
                    fila.push({next_x, next_y});
                    grid[next_x][next_y] = 2;
                }
            }
        }

        // Se sobrar alguma laranja fresca, retorna -1; senão, o tempo máximo
        int ans = 0;
        for (int i = 0; i < n; i++) {
            for (int j = 0; j < m; j++) {
                if (grid[i][j] == 1) {
                    return -1;
                }
                if (grid[i][j] == 2) {
                    ans = max(ans, dist[i][j]);
                }
            }
        }

        return ans;
    }
};
```

</details>
