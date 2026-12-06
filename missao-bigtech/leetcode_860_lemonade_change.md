# LeetCode 860 — Lemonade Change

* **Problema:** [LeetCode 860](https://leetcode.com/problems/lemonade-change/)
* **Referência:** Missão BigTech — Algoritmos Gulosos
* **Dificuldade:** Easy

---

## Visão Geral das Abordagens

| Abordagem | Tempo | Espaço | Característica |
| :--- | :---: | :---: | :--- |
| **1. Simulação Gulosa de Troco** | $O(N)$ | $O(1)$ | Prioriza usar cédulas de `$10` no troco de `$20` para preservar as cédulas de `$5` |

*(Onde $N$ é o número de clientes / tamanho do array `bills`.)*

---

## Solução 1: Simulação Gulosa de Troco

Cada limonada custa `$5`, e mantemos a contagem das cédulas em caixa (`cnt_5`, `cnt_10` e `cnt_20`):

- **Nota de `$5`:** não precisa de troco; apenas incrementamos `cnt_5`.
- **Nota de `$10`:** precisamos devolver `$5`. Se não houver nota de `$5`, retornamos `False`.
- **Nota de `$20`:** precisamos devolver `$15`. A escolha gulosa é **sempre preferir `1 x $10 + 1 x $5`** antes de `3 x $5`, pois a nota de `$5` é mais versátil (serve tanto para troco de `$10` quanto de `$20`, enquanto a de `$10` só serve para o troco de `$20`). Se nenhuma combinação for possível, retornamos `False`.

* **Tempo:** $O(N)$, processando cada pagamento em $O(1)$.
* **Espaço:** $O(1)$, mantendo apenas os contadores de cédulas.

<details open>
<summary><strong>Python</strong></summary>

```python
class Solution:
    def lemonadeChange(self, bills: list[int]) -> bool:
        cnt_5 = cnt_10 = cnt_20 = 0

        for bill in bills:
            if bill == 5:
                cnt_5 += 1
            elif bill == 10:
                cnt_10 += 1
                # Troco de $5 obrigatório
                if cnt_5 == 0:
                    return False
                cnt_5 -= 1
            elif bill == 20:
                cnt_20 += 1
                # Escolha gulosa: prioriza dar $10 + $5 para economizar notas de $5
                if cnt_5 >= 1 and cnt_10 >= 1:
                    cnt_5 -= 1
                    cnt_10 -= 1
                elif cnt_5 >= 3:
                    cnt_5 -= 3
                else:
                    return False

        return True
```

</details>

<details>
<summary><strong>Java</strong></summary>

```java
class Solution {
    public boolean lemonadeChange(int[] bills) {
        int cnt5 = 0, cnt10 = 0, cnt20 = 0;

        for (int bill : bills) {
            if (bill == 5) {
                cnt5++;
            } else if (bill == 10) {
                cnt10++;
                // Troco de $5 obrigatório
                if (cnt5 == 0) {
                    return false;
                }
                cnt5--;
            } else if (bill == 20) {
                cnt20++;
                // Escolha gulosa: prioriza dar $10 + $5 para economizar notas de $5
                if (cnt5 >= 1 && cnt10 >= 1) {
                    cnt5--;
                    cnt10--;
                } else if (cnt5 >= 3) {
                    cnt5 -= 3;
                } else {
                    return false;
                }
            }
        }

        return true;
    }
}
```

</details>

<details>
<summary><strong>C++</strong></summary>

```cpp
class Solution {
public:
    bool lemonadeChange(vector<int>& bills) {
        int cnt_5 = 0, cnt_10 = 0, cnt_20 = 0;

        for (int bill : bills) {
            if (bill == 5) {
                cnt_5++;
            } else if (bill == 10) {
                cnt_10++;
                // Troco de $5 obrigatório
                if (cnt_5 == 0) {
                    return false;
                }
                cnt_5--;
            } else if (bill == 20) {
                cnt_20++;
                // Escolha gulosa: prioriza dar $10 + $5 para economizar notas de $5
                if (cnt_5 >= 1 && cnt_10 >= 1) {
                    cnt_5--;
                    cnt_10--;
                } else if (cnt_5 >= 3) {
                    cnt_5 -= 3;
                } else {
                    return false;
                }
            }
        }

        return true;
    }
};
```

</details>
