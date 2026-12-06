# LeetCode 733 — Flood Fill

* **Problema:** [LeetCode 733](https://leetcode.com/problems/flood-fill/)
* **Referência:** Missão BigTech — Grafos
* **Dificuldade:** Easy

---

## Visão Geral das Abordagens

| Abordagem | Tempo | Espaço | Característica |
| :--- | :---: | :---: | :--- |
| **1. DFS Iterativa com Pilha** | $O(N \cdot M)$ | $O(N \cdot M)$ | Percorre os pixels conectados da mesma cor original sem risco de estouro da pilha de recursão |

*(Onde $N$ é o número de linhas e $M$ é o número de colunas da matriz `image`.)*

---

## Solução 1: DFS Iterativa com Pilha

Começando no pixel `(sr, sc)`, guardamos sua cor inicial em `old_color`:

1. **Caso de borda:** se `color == old_color`, nenhum pixel precisa mudar — retornamos `image` imediatamente (evitando revisitar células em loop infinito).
2. **DFS iterativa:** inicializamos a pilha `dfs` com `(sr, sc)` e já pintamos esse pixel com `color`. Enquanto a pilha não estiver vazia, desempilhamos `(x, y)` e verificamos seus 4 vizinhos ortogonais (`dx`, `dy`):
   - Se o vizinho estiver dentro dos limites do grid e ainda tiver `old_color`, empilhamos suas coordenadas e já atualizamos sua cor para `color` (evitando empilhá-lo novamente).

* **Tempo:** $O(N \cdot M)$, pois cada pixel da matriz é colorido e processado no máximo uma vez.
* **Espaço:** $O(N \cdot M)$ no pior caso para a pilha `dfs` (quando todos os pixels da imagem possuem `old_color`).

<details open>
<summary><strong>Python</strong></summary>

```python
class Solution:
    def floodFill(self, image: list[list[int]], sr: int, sc: int, color: int) -> list[list[int]]:
        old_color = image[sr][sc]
        # Evita loop infinito caso a nova cor já seja igual à cor original
        if color == old_color:
            return image

        n = len(image)
        m = len(image[0])

        dfs = [(sr, sc)]
        image[sr][sc] = color

        while(len(dfs) > 0):
            x, y = dfs.pop()

            dx = [0,0,-1,1]
            dy = [1,-1,0,0]
            for i in range(4):
                next_x = x + dx[i]
                next_y = y + dy[i]

                # Fora dos limites do grid
                if not (next_x >= 0 and next_x < n and next_y >= 0 and next_y <m):
                    continue

                if image[next_x][next_y] == old_color:
                    dfs.append((next_x, next_y))
                    image[next_x][next_y] = color

        return image
```

</details>

<details>
<summary><strong>Java</strong></summary>

```java
import java.util.ArrayDeque;
import java.util.Deque;

class Solution {
    public int[][] floodFill(int[][] image, int sr, int sc, int color) {
        int oldColor = image[sr][sc];
        // Evita loop infinito caso a nova cor já seja igual à cor original
        if (color == oldColor) {
            return image;
        }

        int n = image.length;
        int m = image[0].length;

        Deque<int[]> dfs = new ArrayDeque<>();
        dfs.push(new int[]{sr, sc});
        image[sr][sc] = color;

        int[] dx = {0, 0, -1, 1};
        int[] dy = {1, -1, 0, 0};

        while (!dfs.isEmpty()) {
            int[] curr = dfs.pop();
            int x = curr[0];
            int y = curr[1];

            for (int i = 0; i < 4; i++) {
                int nextX = x + dx[i];
                int nextY = y + dy[i];

                // Fora dos limites do grid
                if (!(nextX >= 0 && nextX < n && nextY >= 0 && nextY < m)) {
                    continue;
                }

                if (image[nextX][nextY] == oldColor) {
                    dfs.push(new int[]{nextX, nextY});
                    image[nextX][nextY] = color;
                }
            }
        }

        return image;
    }
}
```

</details>

<details>
<summary><strong>C++</strong></summary>

```cpp
class Solution {
public:
    vector<vector<int>> floodFill(vector<vector<int>>& image, int sr, int sc, int color) {
        int old_color = image[sr][sc];
        // Evita loop infinito caso a nova cor já seja igual à cor original
        if (color == old_color) {
            return image;
        }

        int n = image.size();
        int m = image[0].size();

        vector<pair<int, int>> dfs = {{sr, sc}};
        image[sr][sc] = color;

        int dx[] = {0, 0, -1, 1};
        int dy[] = {1, -1, 0, 0};

        while (!dfs.empty()) {
            auto [x, y] = dfs.back();
            dfs.pop_back();

            for (int i = 0; i < 4; i++) {
                int next_x = x + dx[i];
                int next_y = y + dy[i];

                // Fora dos limites do grid
                if (!(next_x >= 0 && next_x < n && next_y >= 0 && next_y < m)) {
                    continue;
                }

                if (image[next_x][next_y] == old_color) {
                    dfs.push_back({next_x, next_y});
                    image[next_x][next_y] = color;
                }
            }
        }

        return image;
    }
};
```

</details>
