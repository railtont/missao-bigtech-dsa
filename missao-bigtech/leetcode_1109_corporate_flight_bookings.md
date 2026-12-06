# LeetCode 1109 — Corporate Flight Bookings

* **Problema:** [LeetCode 1109](https://leetcode.com/problems/corporate-flight-bookings/)
* **Referência:** Missão BigTech — Soma de Prefixos
* **Dificuldade:** Medium

---

## Visão Geral das Abordagens

| Abordagem | Tempo | Espaço | Característica |
| :--- | :---: | :---: | :--- |
| **1. Array de Diferenças + Soma de Prefixos** | $O(B + N)$ | $O(N)$ | Registra cada reserva em $O(1)$ nos extremos do intervalo e acumula ao final |

*(Onde $B$ é o número de reservas em `bookings` e $N$ é o número total de voos.)*

---

## Solução 1: Array de Diferenças com Soma de Prefixos

Somar `seats` elemento por elemento para cada intervalo `[left, right]` levaria $O(B \cdot N)$ no pior caso. Em vez disso, usamos um **array de diferenças** (`prefix_sum`) 1-indexado de tamanho `n + 2` (com sentinela na posição `n + 1` para evitar checar limite quando `right == n`):

1. **Marcação dos intervalos em $O(1)$:** para cada reserva `(left, right, seats)`:
   - Somamos `seats` em `prefix_sum[left]` (o efeito começa no voo `left`).
   - Subtraímos `seats` em `prefix_sum[right + 1]` (o efeito deixa de valer logo após o voo `right`).
2. **Soma de prefixos:** percorremos `prefix_sum` acumulando `prefix_sum[i] += prefix_sum[i - 1]`. Assim, cada índice `i` de `1` a `n` passa a conter o total exato de assentos reservados no voo `i`.
3. **Extração:** retornamos a fatia correspondente aos voos `1 .. n`.

* **Tempo:** $O(B + N)$, sendo $O(B)$ para processar todas as reservas e $O(N)$ para acumular a soma de prefixos.
* **Espaço:** $O(N)$ para armazenar o array de tamanho $N + 2$.

<details open>
<summary><strong>Python</strong></summary>

```python
class Solution:
    def corpFlightBookings(self, bookings: list[list[int]], n: int) -> list[int]:
        # Array de diferenças 1-indexado com posição sentinela em n + 1
        prefix_sum = (n+2)*[0]

        # Marca o início (+seats) e o encerramento (-seats após right) de cada reserva
        for left, right, seats in bookings:
            prefix_sum[left] += seats
            prefix_sum[right+1] -= seats

        # Acumula a soma de prefixos para obter o total de assentos de cada voo
        for i in range(1,n+2):
            prefix_sum[i] += prefix_sum[i-1]

        return prefix_sum[1:n+1:1]
```

</details>

<details>
<summary><strong>Java</strong></summary>

```java
class Solution {
    public int[] corpFlightBookings(int[][] bookings, int n) {
        // Array de diferenças 1-indexado com posição sentinela em n + 1
        int[] prefixSum = new int[n + 2];

        // Marca o início (+seats) e o encerramento (-seats após right) de cada reserva
        for (int[] booking : bookings) {
            int left = booking[0];
            int right = booking[1];
            int seats = booking[2];

            prefixSum[left] += seats;
            prefixSum[right + 1] -= seats;
        }

        // Acumula a soma de prefixos para obter o total de assentos de cada voo
        for (int i = 1; i < n + 2; i++) {
            prefixSum[i] += prefixSum[i - 1];
        }

        // Extrai o resultado correspondente aos voos de 1 até n
        int[] ans = new int[n];
        for (int i = 0; i < n; i++) {
            ans[i] = prefixSum[i + 1];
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
    vector<int> corpFlightBookings(vector<vector<int>>& bookings, int n) {
        // Array de diferenças 1-indexado com posição sentinela em n + 1
        vector<int> prefix_sum(n + 2, 0);

        // Marca o início (+seats) e o encerramento (-seats após right) de cada reserva
        for (const auto& booking : bookings) {
            int left = booking[0];
            int right = booking[1];
            int seats = booking[2];

            prefix_sum[left] += seats;
            prefix_sum[right + 1] -= seats;
        }

        // Acumula a soma de prefixos para obter o total de assentos de cada voo
        for (int i = 1; i < n + 2; i++) {
            prefix_sum[i] += prefix_sum[i - 1];
        }

        // Retorna apenas o intervalo correspondente aos voos de 1 até n
        return vector<int>(prefix_sum.begin() + 1, prefix_sum.begin() + n + 1);
    }
};
```

</details>
