# LeetCode 463 — Island Perimeter

* **Problema:** [LeetCode 463](https://leetcode.com/problems/island-perimeter/)
* **Referência:** Missão BigTech — Grafos em Grid
* **Dificuldade:** Easy

---

## Visão Geral das Abordagens

| Abordagem | Tempo | Espaço | Característica |
| :--- | :---: | :---: | :--- |
| **1. Varredura do Grid com 4 Direções (`dx`, `dy`)** | $O(N \cdot M)$ | $O(1)$ | Percorre cada célula de terra e conta quantos dos 4 lados encostam em água ou na borda da matriz |

*(Onde $N$ é o número de linhas e $M$ é o número de colunas do grid.)*

---

## Solução 1: Varredura do Grid com Vetores de Direção (`dx`, `dy`)

Cada célula de terra (`grid[i][j] == 1`) contribui com `1` para o perímetro em cada uma das 4 direções ortogonais (direita, esquerda, baixo e cima) onde **não** há outra célula de terra adjacente — ou seja, quando a posição vizinha `(x, y)`:

1. Está **fora dos limites** da matriz (`!isValid(x, y, n, m)`), **ou**
2. É **água** (`grid[x][y] == 0`).

Percorremos toda a matriz pulando células de água e, para cada célula de terra, testamos seus 4 vizinhos usando os vetores de deslocamento `dx = {0, 0, 1, -1}` e `dy = {1, -1, 0, 0}`, incrementando `ans` sempre que o lado formar uma borda da ilha.

* **Tempo:** $O(N \cdot M)$, pois visitamos cada célula da matriz uma única vez e inspecionamos no máximo 4 vizinhos em tempo constante.
* **Espaço:** $O(1)$, utilizando apenas variáveis auxiliares e os vetores de direção de tamanho fixo 4.

<details open>
<summary><strong>Python</strong></summary>

```python
class Solution:
    def is_valid(self, x: int, y: int, n: int, m: int) -> bool:
        return 0 <= x < n and 0 <= y < m

    def islandPerimeter(self, grid: list[list[int]]) -> int:
        n = len(grid)
        m = len(grid[0])
        ans = 0

        # Vetores de deslocamento para as 4 direções (direita, esquerda, baixo, cima)
        dx = [0, 0, 1, -1]
        dy = [1, -1, 0, 0]

        for i in range(n):
            for j in range(m):
                # Ignora células de água
                if grid[i][j] == 0:
                    continue

                # Conta cada lado voltado para fora do grid ou para uma célula de água
                for k in range(4):
                    x = i + dx[k]
                    y = j + dy[k]

                    if not self.is_valid(x, y, n, m) or grid[x][y] == 0:
                        ans += 1

        return ans
```

</details>

<details>
<summary><strong>Java</strong></summary>

```java
class Solution {
    boolean isValid(int x, int y, int n, int m){
        return x>=0 && x<n && y>=0 && y<m;
    }

    public int islandPerimeter(int[][] grid) {
        int n = grid.length;
        int m = grid[0].length;
        int ans = 0;

        // Vetores de deslocamento para as 4 direções (direita, esquerda, baixo, cima)
        int[] dx = {0, 0, 1, -1};
        int[] dy = {1, -1, 0, 0};

        for (int i = 0; i < n; i++){
            for(int j=0; j<m; j++){
                // Ignora células de água
                if(grid[i][j] == 0)
                    continue;

                // Conta cada lado voltado para fora do grid ou para uma célula de água
                for(int k=0; k<4; k++){
                    int x = i + dx[k];
                    int y = j + dy[k];

                    if(!isValid(x,y,n,m) || grid[x][y]==0)
                        ans+=1;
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
    bool isValid(int x, int y, int n, int m) {
        return x >= 0 && x < n && y >= 0 && y < m;
    }

    int islandPerimeter(vector<vector<int>>& grid) {
        int n = grid.size();
        int m = grid[0].size();
        int ans = 0;

        // Vetores de deslocamento para as 4 direções (direita, esquerda, baixo, cima)
        int dx[] = {0, 0, 1, -1};
        int dy[] = {1, -1, 0, 0};

        for (int i = 0; i < n; i++) {
            for (int j = 0; j < m; j++) {
                // Ignora células de água
                if (grid[i][j] == 0)
                    continue;

                // Conta cada lado voltado para fora do grid ou para uma célula de água
                for (int k = 0; k < 4; k++) {
                    int x = i + dx[k];
                    int y = j + dy[k];

                    if (!isValid(x, y, n, m) || grid[x][y] == 0)
                        ans += 1;
                }
            }
        }
        return ans;
    }
};
```

</details>
