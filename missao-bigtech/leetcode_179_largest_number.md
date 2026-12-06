# LeetCode 179 — Largest Number

* **Problema:** [LeetCode 179](https://leetcode.com/problems/largest-number/)
* **Referência:** Missão BigTech — Algoritmos Gulosos
* **Dificuldade:** Medium

---

## Visão Geral das Abordagens

| Abordagem | Tempo | Espaço | Característica |
| :--- | :---: | :---: | :--- |
| **1. Ordenação Gulosa com Comparador Customizado** | $O(N \log N \cdot D)$ | $O(N \cdot D)$ | Ordena strings comparando diretamente as concatenações `x + y` e `y + x` |

*(Onde $N$ é o tamanho de `nums` e $D$ é o número máximo de dígitos por elemento; como $\text{nums}[i] \le 10^9$, $D \le 10$.)*

---

## Solução 1: Ordenação Gulosa com Comparador Customizado

Para formar o maior número possível concatenando todos os elementos de `nums`, convertemos cada inteiro para string e decidimos a ordem relativa entre dois números `x` e `y` comparando diretamente as duas concatenações possíveis:

- Se `x + y > y + x` lexicograficamente, `x` deve vir **antes** de `y` (ex.: `"9"` antes de `"34"`, pois `"934" > "349"`).
- Caso contrário, `y` deve vir antes de `x`.

Após ordenar em ordem decrescente segundo esse critério e juntar todas as strings em `ans`, tratamos o caso de borda em que todos os números são zero: se o primeiro caractere for `'0'`, retornamos apenas `"0"` (evitando saídas como `"000"`).

* **Tempo:** $O(N \log N \cdot D)$, devido à ordenação de $N$ strings com comparações de tamanho $O(D)$ (na prática $O(N \log N)$, pois $D \le 10$).
* **Espaço:** $O(N \cdot D)$ para armazenar o vetor de strings convertidas e a string final.

<details open>
<summary><strong>Python</strong></summary>

```python
from functools import cmp_to_key

class Solution:
    def largestNumber(self, nums: List[int]) -> str:
        def customCompare(x, y):
            if x == y:
                return 0  # 0 significa que são iguais
            if x + y > y + x:
                return 1  # 1 significa que x é maior que y
            return -1  # -1 significa que x é menor que y

        nums_str = [str(num) for num in nums]

        # Ordena em ordem decrescente segundo a maior concatenação possível
        nums_str.sort(key=cmp_to_key(customCompare), reverse=True)

        ans = "".join(nums_str)
        # Se o maior dígito inicial for "0", todos os elementos são zero
        if ans[0] == "0":
            ans = "0"

        return ans
```

</details>

<details>
<summary><strong>Java</strong></summary>

```java
import java.util.Arrays;

class Solution {
    public String largestNumber(int[] nums) {
        String[] numsStr = new String[nums.length];
        for (int i = 0; i < nums.length; i++) {
            numsStr[i] = String.valueOf(nums[i]);
        }

        // Ordena em ordem decrescente segundo a maior concatenação possível (y + x vs x + y)
        Arrays.sort(numsStr, (x, y) -> (y + x).compareTo(x + y));

        // Se o maior elemento inicial for "0", todos os elementos são zero
        if (numsStr[0].equals("0")) {
            return "0";
        }

        StringBuilder ans = new StringBuilder();
        for (String s : numsStr) {
            ans.append(s);
        }

        return ans.toString();
    }
}
```

</details>

<details>
<summary><strong>C++</strong></summary>

```cpp
class Solution {
public:
    string largestNumber(vector<int>& nums) {
        vector<string> nums_str;
        for (int num : nums) {
            nums_str.push_back(to_string(num));
        }

        // Ordena em ordem decrescente segundo a maior concatenação possível
        sort(nums_str.begin(), nums_str.end(), [](const string& x, const string& y) {
            return x + y > y + x;
        });

        string ans;
        for (const string& s : nums_str) {
            ans += s;
        }

        // Se o maior dígito inicial for '0', todos os elementos são zero
        if (ans[0] == '0') {
            ans = "0";
        }

        return ans;
    }
};
```

</details>
