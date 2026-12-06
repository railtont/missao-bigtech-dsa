# LeetCode 1323 — Maximum 69 Number

* **Problema:** [LeetCode 1323](https://leetcode.com/problems/maximum-69-number/)
* **Referência:** Missão BigTech — Algoritmos Gulosos
* **Dificuldade:** Easy

---

## Visão Geral das Abordagens

| Abordagem | Tempo | Espaço | Característica |
| :--- | :---: | :---: | :--- |
| **1. Troca Gulosa do Primeiro `'6'` à Esquerda** | $O(D)$ | $O(D)$ | Converte para dígitos e substitui apenas o `'6'` mais significativo por `'9'` |

*(Onde $D$ é o número de dígitos de `num`; pelas restrições $\text{num} \le 10^4$, temos $D \le 5$, ou seja, $O(1)$ na prática.)*

---

## Solução 1: Troca Gulosa do Primeiro `'6'` à Esquerda

Como podemos alterar **no máximo um dígito** (e trocar `'9'` por `'6'` só diminuiria o número), a escolha gulosa ótima é trocar por `'9'` o dígito `'6'` na posição **mais significativa** (mais à esquerda), pois é a casa decimal que traz o maior ganho numérico.

Convertendo `num` para uma sequência mutável de caracteres, percorremos da esquerda para a direita, alteramos o primeiro `'6'` encontrado para `'9'`, interrompemos o laço com `break` e convertemos de volta para inteiro. Se não houver nenhum `'6'`, o número permanece inalterado.

* **Tempo:** $O(D)$, percorrendo os dígitos de `num` uma única vez ($O(1)$ para $\text{num} \le 10^4$).
* **Espaço:** $O(D)$ para a representação em caracteres/string de `num` ($O(1)$ para $\text{num} \le 10^4$).

<details open>
<summary><strong>Python</strong></summary>

```python
class Solution:
    def maximum69Number (self, num: int) -> int:
        num_charlist = list(str(num))

        # Troca o primeiro '6' encontrado da esquerda para a direita por '9'
        for i in range(len(num_charlist)):
            if num_charlist[i] == '6':
                num_charlist[i] = '9'
                break

        return int("".join(num_charlist))
```

</details>

<details>
<summary><strong>Java</strong></summary>

```java
class Solution {
    public int maximum69Number(int num) {
        char[] numChars = String.valueOf(num).toCharArray();

        // Troca o primeiro '6' encontrado da esquerda para a direita por '9'
        for (int i = 0; i < numChars.length; i++) {
            if (numChars[i] == '6') {
                numChars[i] = '9';
                break;
            }
        }

        return Integer.parseInt(new String(numChars));
    }
}
```

</details>

<details>
<summary><strong>C++</strong></summary>

```cpp
class Solution {
public:
    int maximum69Number(int num) {
        string num_str = to_string(num);

        // Troca o primeiro '6' encontrado da esquerda para a direita por '9'
        for (int i = 0; i < (int)num_str.size(); i++) {
            if (num_str[i] == '6') {
                num_str[i] = '9';
                break;
            }
        }

        return stoi(num_str);
    }
};
```

</details>
