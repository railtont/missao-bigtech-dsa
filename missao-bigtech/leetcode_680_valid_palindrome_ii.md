# LeetCode 680 — Valid Palindrome II

* **Problema:** [LeetCode 680](https://leetcode.com/problems/valid-palindrome-ii/)
* **Referência:** Missão BigTech — Algoritmos Gulosos
* **Dificuldade:** Easy

---

## Visão Geral das Abordagens

| Abordagem | Tempo | Espaço | Característica |
| :--- | :---: | :---: | :--- |
| **1. Dois Ponteiros com Remoção Gulosa** | $O(N)$ | $O(1)$ | Avança das extremidades e, na primeira divergência, testa pular o caractere da esquerda ou da direita |

*(Onde $N$ é o comprimento da string `s`.)*

---

## Solução 1: Dois Ponteiros com Remoção Gulosa

Mantemos dois ponteiros `i` (início) e `j` (fim) caminhando em direção ao centro enquanto `s[i] == s[j]`.

- Se os ponteiros se cruzarem sem encontrar divergências, `s` já é um palíndromo (`True`).
- Na **primeira divergência** (`s[i] != s[j]`), como só podemos remover **no máximo 1 caractere**, obrigatoriamente precisamos eliminar `s[i]` ou `s[j]`. Portanto, basta verificar com a função auxiliar `checkPalindrome` se o trecho restante `s[i + 1 .. j]` **ou** `s[i .. j - 1]` é um palíndromo exato.

* **Tempo:** $O(N)$, pois cada caractere é inspecionado no máximo uma vez no laço principal e no máximo duas vezes nas verificações restantes.
* **Espaço:** $O(1)$, usando apenas índices sem criar substrings auxiliares.

<details open>
<summary><strong>Python</strong></summary>

```python
class Solution:
    def checkPalindrome(self, s, i, j):
        # Verifica se o trecho s[i..j] é um palíndromo exato
        while(i<j):
            if s[i] != s[j]:
                return False
            i+=1
            j-=1
        return True

    def validPalindrome(self, s: str) -> bool:

        i=0
        j=len(s)-1

        while(i<j):
            # Na primeira divergência, testa remover s[i] ou s[j]
            if s[i] != s[j]:
                return self.checkPalindrome(s, i+1, j) \
                    or self.checkPalindrome(s, i, j-1)

            i+=1
            j-=1

        return True
```

</details>

<details>
<summary><strong>Java</strong></summary>

```java
class Solution {
    private boolean checkPalindrome(String s, int i, int j) {
        // Verifica se o trecho s[i..j] é um palíndromo exato
        while (i < j) {
            if (s.charAt(i) != s.charAt(j)) {
                return false;
            }
            i++;
            j--;
        }
        return true;
    }

    public boolean validPalindrome(String s) {
        int i = 0;
        int j = s.length() - 1;

        while (i < j) {
            // Na primeira divergência, testa remover s[i] ou s[j]
            if (s.charAt(i) != s.charAt(j)) {
                return checkPalindrome(s, i + 1, j) || checkPalindrome(s, i, j - 1);
            }
            i++;
            j--;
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
    bool checkPalindrome(const string& s, int i, int j) {
        // Verifica se o trecho s[i..j] é um palíndromo exato
        while (i < j) {
            if (s[i] != s[j]) {
                return false;
            }
            i++;
            j--;
        }
        return true;
    }

    bool validPalindrome(string s) {
        int i = 0;
        int j = (int)s.size() - 1;

        while (i < j) {
            // Na primeira divergência, testa remover s[i] ou s[j]
            if (s[i] != s[j]) {
                return checkPalindrome(s, i + 1, j) || checkPalindrome(s, i, j - 1);
            }
            i++;
            j--;
        }

        return true;
    }
};
```

</details>
