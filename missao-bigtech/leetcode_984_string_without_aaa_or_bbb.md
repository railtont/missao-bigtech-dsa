# LeetCode 984 — String Without AAA or BBB

* **Problema:** [LeetCode 984](https://leetcode.com/problems/string-without-aaa-or-bbb/)
* **Referência:** Missão BigTech — Algoritmos Gulosos
* **Dificuldade:** Medium

---

## Visão Geral das Abordagens

| Abordagem | Tempo | Espaço | Característica |
| :--- | :---: | :---: | :--- |
| **1. Construção Gulosa com Controle de Sequência** | $O(a + b)$ | $O(a + b)$ | Escolhe sempre a letra restante em maior quantidade, alternando obrigatoriamente ao atingir 2 repetições seguidas |

*(Onde $a$ e $b$ são as quantidades de letras `'a'` e `'b'` a serem inseridas.)*

---

## Solução 1: Construção Gulosa com Contadores de Sequência

Mantemos `seq_a` e `seq_b` indicando quantas letras `'a'` ou `'b'` consecutivas acabaram de ser adicionadas ao final da resposta. Enquanto ainda houver letras disponíveis (`a + b > 0`):

- Adicionamos `'a'` se:
  1. Ainda temos mais `'a'` do que `'b'` e não atingimos o limite de dois `'a'` seguidos (`a > b and seq_a < 2`), **ou**
  2. Acabamos de colocar dois `'b'` consecutivos (`seq_b == 2`), o que obriga a inserir `'a'` para não formar `"bbb"`.
- Caso contrário, adicionamos `'b'`.

A cada inserção, incrementamos o contador de sequência da letra escolhida, zeramos o da outra letra e decrementamos a quantidade restante.

* **Tempo:** $O(a + b)$, pois cada iteração do laço acrescenta exatamente 1 caractere em $O(1)$.
* **Espaço:** $O(a + b)$ para armazenar a string de saída (ou $O(1)$ auxiliar desconsiderando o retorno).

<details open>
<summary><strong>Python</strong></summary>

```python
class Solution:
    def strWithout3a3b(self, a: int, b: int) -> str:
        seq_a = seq_b = 0

        ans = []
        while(a + b > 0):
            # Escolhe 'a' se há mais 'a' disponíveis (sem exceder 2 seguidos) ou se já há "bb"
            if (a > b and seq_a < 2) or (seq_b == 2):
                seq_a +=1
                seq_b = 0
                a -=1
                ans.append('a')
            else:
                seq_b +=1
                seq_a = 0
                b-=1
                ans.append('b')

        return "".join(ans)
```

</details>

<details>
<summary><strong>Java</strong></summary>

```java
class Solution {
    public String strWithout3a3b(int a, int b) {
        int seqA = 0, seqB = 0;

        StringBuilder ans = new StringBuilder();
        while (a + b > 0) {
            // Escolhe 'a' se há mais 'a' disponíveis (sem exceder 2 seguidos) ou se já há "bb"
            if ((a > b && seqA < 2) || (seqB == 2)) {
                seqA++;
                seqB = 0;
                a--;
                ans.append('a');
            } else {
                seqB++;
                seqA = 0;
                b--;
                ans.append('b');
            }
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
    string strWithout3a3b(int a, int b) {
        int seq_a = 0, seq_b = 0;

        string ans;
        while (a + b > 0) {
            // Escolhe 'a' se há mais 'a' disponíveis (sem exceder 2 seguidos) ou se já há "bb"
            if ((a > b && seq_a < 2) || (seq_b == 2)) {
                seq_a++;
                seq_b = 0;
                a--;
                ans.push_back('a');
            } else {
                seq_b++;
                seq_a = 0;
                b--;
                ans.push_back('b');
            }
        }

        return ans;
    }
};
```

</details>
