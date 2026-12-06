# LeetCode 303 — Range Sum Query - Immutable

* **Problema:** [LeetCode 303](https://leetcode.com/problems/range-sum-query-immutable/)
* **Referência:** Missão BigTech — Soma de Prefixos
* **Dificuldade:** Easy

---

## Visão Geral das Abordagens

| Abordagem | Tempo | Espaço | Característica |
| :--- | :---: | :---: | :--- |
| **1. Soma de Prefixos (*Prefix Sum*)** | $O(N)$ pré-proc. / $O(1)$ por consulta | $O(1)$ auxiliar (*in-place*) / $O(N)$ com cópia | Pré-computa somas acumuladas para responder qualquer intervalo em tempo constante |

*(Onde $N$ é o tamanho do array `nums`.)*

---

## Solução 1: Soma de Prefixos (*Prefix Sum*)

Como o array `nums` é imutável e podem ser feitas até $10^4$ chamadas a `sumRange`, pré-computamos um array `prefix_sum` onde `prefix_sum[i]` guarda a soma de todos os elementos de `nums[0]` até `nums[i]`:

1. **Construção (`__init__`):** percorremos o array a partir do índice `1`, acumulando `prefix_sum[i] = prefix_sum[i - 1] + nums[i]`.
2. **Consulta (`sumRange`):**
   - Se `left == 0`, a soma de `0` até `right` já é `prefix_sum[right]`.
   - Caso contrário, subtraímos a parte anterior ao intervalo: `prefix_sum[right] - prefix_sum[left - 1]`.

* **Tempo:** $O(N)$ no pré-processamento (`__init__`) e $O(1)$ por consulta (`sumRange`).
* **Espaço:** $O(1)$ auxiliar em Python e Java reutilizando `nums` *in-place* (ou $O(N)$ em C++, onde armazenamos uma cópia segura do vetor como atributo da classe).

<details open>
<summary><strong>Python</strong></summary>

```python
class NumArray:

    def __init__(self, nums: list[int]):
        n = len(nums)
        # Constrói a soma de prefixos reaproveitando o próprio array (in-place)
        self.prefix_sum = nums

        for i in range(1, n):
            self.prefix_sum[i] = self.prefix_sum[i-1] + nums[i]

    def sumRange(self, left: int, right: int) -> int:
        # Se começa no índice 0, o prefixo já é a resposta; senão, subtrai o prefixo anterior
        if left == 0:
            return self.prefix_sum[right]
        else:
            return self.prefix_sum[right] - self.prefix_sum[left - 1]


# Your NumArray object will be instantiated and called as such:
# obj = NumArray(nums)
# param_1 = obj.sumRange(left,right)
```

</details>

<details>
<summary><strong>Java</strong></summary>

```java
class NumArray {
    private int[] prefixSum;

    public NumArray(int[] nums) {
        int n = nums.length;
        // Constrói a soma de prefixos reaproveitando o próprio array (in-place)
        this.prefixSum = nums;

        for (int i = 1; i < n; i++) {
            this.prefixSum[i] = this.prefixSum[i - 1] + nums[i];
        }
    }

    public int sumRange(int left, int right) {
        // Se começa no índice 0, o prefixo já é a resposta; senão, subtrai o prefixo anterior
        if (left == 0) {
            return this.prefixSum[right];
        } else {
            return this.prefixSum[right] - this.prefixSum[left - 1];
        }
    }
}
```

</details>

<details>
<summary><strong>C++</strong></summary>

```cpp
class NumArray {
private:
    vector<int> prefix_sum;

public:
    NumArray(vector<int>& nums) {
        int n = nums.size();
        // Armazena uma cópia do vetor e calcula a soma de prefixos acumulada
        prefix_sum = nums;

        for (int i = 1; i < n; i++) {
            prefix_sum[i] = prefix_sum[i - 1] + nums[i];
        }
    }

    int sumRange(int left, int right) {
        // Se começa no índice 0, o prefixo já é a resposta; senão, subtrai o prefixo anterior
        if (left == 0) {
            return prefix_sum[right];
        } else {
            return prefix_sum[right] - prefix_sum[left - 1];
        }
    }
};
```

</details>
