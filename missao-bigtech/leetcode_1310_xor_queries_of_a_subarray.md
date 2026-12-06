# LeetCode 1310 — XOR Queries of a Subarray

* **Problema:** [LeetCode 1310](https://leetcode.com/problems/xor-queries-of-a-subarray/)
* **Referência:** Missão BigTech — Soma de Prefixos
* **Dificuldade:** Medium

---

## Visão Geral das Abordagens

| Abordagem | Tempo | Espaço | Característica |
| :--- | :---: | :---: | :--- |
| **1. Prefixo de XOR (*In-Place*)** | $O(N + Q)$ | $O(1)$ auxiliar | Aproveita a propriedade $x \oplus x = 0$ para responder cada intervalo em $O(1)$ |

*(Onde $N$ é o tamanho de `arr` e $Q$ é a quantidade de consultas em `queries`.)*

---

## Solução 1: Prefixo de XOR (*In-Place*)

A operação XOR (`^`) é associativa e tem uma propriedade fundamental: qualquer número operado consigo mesmo resulta em zero ($x \oplus x = 0$) e $x \oplus 0 = x$. Isso permite aplicar a mesma ideia de soma de prefixos:

1. **Pré-processamento:** construímos `prefix_xor` diretamente sobre `arr` (*in-place*), onde `prefix_xor[i]` armazena o XOR acumulado de `arr[0]` até `arr[i]`.
2. **Consultas:** para cada intervalo `[left, right]`:
   - Se `left == 0`, o resultado já é `prefix_xor[right]`.
   - Caso contrário, calculamos `prefix_xor[right] ^ prefix_xor[left - 1]`, pois o prefixo `0 .. left - 1` aparece duas vezes e se cancela automaticamente.

* **Tempo:** $O(N + Q)$, sendo $O(N)$ para montar os prefixos e $O(1)$ por consulta para as $Q$ queries.
* **Espaço:** $O(1)$ de espaço auxiliar (reutilizando `arr` *in-place*, desconsiderando o vetor de resposta `ans` de tamanho $Q$).

<details open>
<summary><strong>Python</strong></summary>

```python
class Solution:
    def xorQueries(self, arr: list[int], queries: list[list[int]]) -> list[int]:
        n = len(arr)

        # Constrói o prefixo de XOR reaproveitando o próprio array (in-place)
        prefix_xor = arr

        for i in range(1,n):
            prefix_xor[i] = prefix_xor[i-1] ^ arr[i]

        ans = []
        for left, right in queries:
            # Se começa no índice 0, o prefixo já é a resposta; senão, cancela o prefixo anterior
            if left == 0:
                ans.append(prefix_xor[right])
            else:
                ans.append(prefix_xor[right] ^ prefix_xor[left - 1])

        return ans
```

</details>

<details>
<summary><strong>Java</strong></summary>

```java
class Solution {
    public int[] xorQueries(int[] arr, int[][] queries) {
        int n = arr.length;

        // Constrói o prefixo de XOR reaproveitando o próprio array (in-place)
        int[] prefixXor = arr;

        for (int i = 1; i < n; i++) {
            prefixXor[i] = prefixXor[i - 1] ^ arr[i];
        }

        int[] ans = new int[queries.length];
        for (int i = 0; i < queries.length; i++) {
            int left = queries[i][0];
            int right = queries[i][1];

            // Se começa no índice 0, o prefixo já é a resposta; senão, cancela o prefixo anterior
            if (left == 0) {
                ans[i] = prefixXor[right];
            } else {
                ans[i] = prefixXor[right] ^ prefixXor[left - 1];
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
    vector<int> xorQueries(vector<int>& arr, vector<vector<int>>& queries) {
        int n = arr.size();

        // Constrói o prefixo de XOR reaproveitando o próprio vetor (in-place)
        vector<int>& prefix_xor = arr;

        for (int i = 1; i < n; i++) {
            prefix_xor[i] = prefix_xor[i - 1] ^ arr[i];
        }

        vector<int> ans;
        for (const auto& q : queries) {
            int left = q[0];
            int right = q[1];

            // Se começa no índice 0, o prefixo já é a resposta; senão, cancela o prefixo anterior
            if (left == 0) {
                ans.push_back(prefix_xor[right]);
            } else {
                ans.push_back(prefix_xor[right] ^ prefix_xor[left - 1]);
            }
        }

        return ans;
    }
};
```

</details>
