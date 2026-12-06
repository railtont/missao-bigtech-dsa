# LeetCode 2600 — K Items With the Maximum Sum

* **Problema:** [LeetCode 2600](https://leetcode.com/problems/k-items-with-the-maximum-sum/)
* **Referência:** Missão BigTech — Algoritmos Gulosos
* **Dificuldade:** Easy

---

## Visão Geral das Abordagens

| Abordagem | Tempo | Espaço | Característica |
| :--- | :---: | :---: | :--- |
| **1. Escolha Gulosa em Ordem Decrescente (`+1` → `0` → `-1`)** | $O(1)$ | $O(1)$ | Consome primeiro todos os itens `1`, depois `0`, e só por último `-1` |

---

## Solução 1: Escolha Gulosa por Valor Decrescente (`+1`, `0`, `-1`)

Para maximizar a soma de exatamente `k` itens escolhidos da sacola, pegamos sempre os itens de maior valor primeiro:

1. **Itens `+1`:** pegamos `qtd_1 = min(numOnes, k)`, somamos `qtd_1` em `ans` e reduzimos `k`.
2. **Itens `0`:** com o `k` restante, pegamos `qtd_0 = min(numZeros, k)` — não alteram `ans`, mas consomem parte de `k`.
3. **Itens `-1`:** se ainda faltar escolher itens (`k > 0`), somos obrigados a pegar `qtd_neg1 = min(numNegOnes, k)` e subtrair esse valor de `ans`.

* **Tempo:** $O(1)$, utilizando apenas operações aritméticas diretas.
* **Espaço:** $O(1)$, usando apenas variáveis escalares.

<details open>
<summary><strong>Python</strong></summary>

```python
class Solution:
    def kItemsWithMaximumSum(self, numOnes: int, numZeros: int, numNegOnes: int, k: int) -> int:
        ans = 0

        # 1) Pega o máximo possível de itens com valor +1
        qtd_1 = min(numOnes, k)
        ans += qtd_1
        k -= qtd_1

        # 2) Consome itens com valor 0 (não alteram a soma)
        qtd_0 = min(numZeros, k)
        k -= qtd_0

        # 3) Só pega itens -1 se ainda restar k > 0
        qtd_neg1 = min(numNegOnes, k)
        ans -= qtd_neg1
        k -= qtd_neg1

        return ans
```

</details>

<details>
<summary><strong>Java</strong></summary>

```java
class Solution {
    public int kItemsWithMaximumSum(int numOnes, int numZeros, int numNegOnes, int k) {
        int ans = 0;

        // 1) Pega o máximo possível de itens com valor +1
        int qtd1 = Math.min(numOnes, k);
        ans += qtd1;
        k -= qtd1;

        // 2) Consome itens com valor 0 (não alteram a soma)
        int qtd0 = Math.min(numZeros, k);
        k -= qtd0;

        // 3) Só pega itens -1 se ainda restar k > 0
        int qtdNeg1 = Math.min(numNegOnes, k);
        ans -= qtdNeg1;
        k -= qtdNeg1;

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
    int kItemsWithMaximumSum(int numOnes, int numZeros, int numNegOnes, int k) {
        int ans = 0;

        // 1) Pega o máximo possível de itens com valor +1
        int qtd_1 = min(numOnes, k);
        ans += qtd_1;
        k -= qtd_1;

        // 2) Consome itens com valor 0 (não alteram a soma)
        int qtd_0 = min(numZeros, k);
        k -= qtd_0;

        // 3) Só pega itens -1 se ainda restar k > 0
        int qtd_neg1 = min(numNegOnes, k);
        ans -= qtd_neg1;
        k -= qtd_neg1;

        return ans;
    }
};
```

</details>
