# LeetCode 704 — Binary Search

* **Problema:** [LeetCode 704](https://leetcode.com/problems/binary-search/)
* **Referência:** Missão BigTech — Busca Binária
* **Dificuldade:** Easy

---

## Visão Geral das Abordagens

| Abordagem | Tempo | Espaço | Característica |
| :--- | :---: | :---: | :--- |
| **1. Busca Binária com Invariante (`left + 1 < right`)** | $O(\log N)$ | $O(1)$ | Separa casos de borda, mantém `nums[left] <= target < nums[right]` e evita loops infinitos |

*(Onde $N$ é o tamanho do array ordenado `nums`.)*

---

## Solução 1: Busca Binária com Invariante (`left + 1 < right`)

Estruturamos a busca binária em três etapas bem definidas para manter uma invariante simples durante todo o laço:

1. **Casos de borda:**
   - Se `nums[0] > target`, o alvo é menor que todo o array → retorna `-1`.
   - Se `nums[right] <= target`, o alvo só pode estar na última posição (`right`) ou não existe → retorna `right` se for igual, ou `-1` caso contrário.
2. **Busca binária (`while left + 1 < right`):** garantidos `nums[left] <= target` e `nums[right] > target`, testamos `mid = (left + right) // 2`:
   - Se `nums[mid] <= target`, avançamos `left = mid`.
   - Caso contrário, recuamos `right = mid`.
3. **Verificação final:** ao sair do laço, `left` e `right` são adjacentes (`right == left + 1`) e `left` aponta para o maior elemento `<= target`. Basta checar se `nums[left] == target`.

* **Tempo:** $O(\log N)$, dividindo o espaço de busca pela metade a cada iteração.
* **Espaço:** $O(1)$, usando apenas variáveis inteiras auxiliares.

<details open>
<summary><strong>Python</strong></summary>

```python
class Solution:
    def search(self, nums: List[int], target: int) -> int:
        left = 0
        right = len(nums) - 1

        # Casos de borda (1)
        if nums[0] > target:
            return -1

        if nums[right] <= target:
            if nums[right] == target:
                return right
            return -1

        # Busca binária (2)
        while(left + 1 < right):
            mid = int((left + right) / 2)

            if nums[mid] <= target: # condição de verificação
                left = mid
            else:
                right = mid

        # Verificação da resposta (3)
        if nums[left] == target:
            return left

        return -1
```

</details>

<details>
<summary><strong>Java</strong></summary>

```java
class Solution {
    public int search(int[] nums, int target) {
        int left = 0;
        int right = nums.length - 1;

        // Casos de borda (1)
        if (nums[0] > target) {
            return -1;
        }

        if (nums[right] <= target) {
            if (nums[right] == target) {
                return right;
            }
            return -1;
        }

        // Busca binária (2)
        while (left + 1 < right) {
            int mid = (left + right) / 2;

            if (nums[mid] <= target) { // condição de verificação
                left = mid;
            } else {
                right = mid;
            }
        }

        // Verificação da resposta (3)
        if (nums[left] == target) {
            return left;
        }

        return -1;
    }
}
```

</details>

<details>
<summary><strong>C++</strong></summary>

```cpp
class Solution {
public:
    int search(vector<int>& nums, int target) {
        int left = 0;
        int right = (int)nums.size() - 1;

        // Casos de borda (1)
        if (nums[0] > target) {
            return -1;
        }

        if (nums[right] <= target) {
            if (nums[right] == target) {
                return right;
            }
            return -1;
        }

        // Busca binária (2)
        while (left + 1 < right) {
            int mid = (left + right) / 2;

            if (nums[mid] <= target) { // condição de verificação
                left = mid;
            } else {
                right = mid;
            }
        }

        // Verificação da resposta (3)
        if (nums[left] == target) {
            return left;
        }

        return -1;
    }
};
```

</details>
