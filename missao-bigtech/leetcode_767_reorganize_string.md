# LeetCode 767 — Reorganize String

* **Problema:** [LeetCode 767](https://leetcode.com/problems/reorganize-string/)
* **Referência:** Missão BigTech — Algoritmos Gulosos
* **Dificuldade:** Medium

---

## Visão Geral das Abordagens

| Abordagem | Tempo | Espaço | Característica |
| :--- | :---: | :---: | :--- |
| **1. Preenchimento Intercalado (Pares → Ímpares)** | $O(N)$ | $O(N)$ | Posiciona primeiro o caractere mais frequente nos índices pares e intercala os demais sem precisar ordenar ou usar heap |

*(Onde $N$ é o comprimento da string `s`.)*

---

## Solução 1: Preenchimento Guloso por Posições Pares e Ímpares

Para evitar dois caracteres iguais adjacentes, o fator limitante é a frequência `maior_cnt` da letra que mais aparece (`maior_char`):

1. **Contagem e viabilidade:** contamos a frequência de cada caractere em `cnt_map` e guardamos `maior_char` e `maior_cnt`. Com $N$ posições, existem $\lceil N / 2 \rceil$ índices pares (`0, 2, 4, ...`). Se `maior_cnt > n - maior_cnt + 1` (equivalente a `maior_cnt > (n + 1) // 2`), é impossível separar todas as ocorrências de `maior_char`, então retornamos `""`.
2. **Alocação intercalada:** começando por `maior_char`, preenchemos primeiro **todas as posições pares** (`0, 2, 4, ...`) e, em seguida, **todas as posições ímpares** (`1, 3, 5, ...`). Sempre que a contagem do caractere atual chega a `0`, removemos essa chave do mapa e pegamos o próximo caractere disponível.

Como nenhum caractere aparece mais que $\lceil N / 2 \rceil$ vezes e `maior_char` é colocado primeiro nos índices pares, nenhuma letra consegue encostar em si mesma na transição de pares para ímpares.

* **Tempo:** $O(N)$, com uma passagem para contar frequências e uma passagem intercalada para preencher as $N$ posições.
* **Espaço:** $O(N)$ para construir a string resultante `ans` (o mapa de frequências ocupa $O(1)$ auxiliar por ter no máximo 26 letras minúsculas).

<details open>
<summary><strong>Python</strong></summary>

```python
class Solution:
    def reorganizeString(self, s: str) -> str:
        n = len(s)

        # Conta a quantidade de cada letra
        cnt_map = {}
        maior_cnt = 0
        maior_char = None

        for i in range(n):
            cnt_map[s[i]] = cnt_map.get(s[i], 0) + 1

            if cnt_map[s[i]] > maior_cnt:
                maior_cnt = cnt_map[s[i]]
                maior_char = s[i]

        # Caso quando a resposta não é possível
        if maior_cnt > n - maior_cnt + 1:
            return ""

        # Monta a resposta
        ans = [""] * n
        cur_char = maior_char

        # PAR
        pos = 0
        while pos < n:
            if cnt_map[cur_char] == 0:
                cnt_map.pop(cur_char)
                cur_char = next(iter(cnt_map))

            ans[pos] = cur_char
            cnt_map[cur_char] -= 1
            pos += 2

        # IMPAR
        pos = 1
        while pos < n:
            if cnt_map[cur_char] == 0:
                cnt_map.pop(cur_char)
                cur_char = next(iter(cnt_map))

            ans[pos] = cur_char
            cnt_map[cur_char] -= 1
            pos += 2

        return "".join(ans)
```

</details>

<details>
<summary><strong>Java</strong></summary>

```java
import java.util.LinkedHashMap;
import java.util.Map;

class Solution {
    public String reorganizeString(String s) {
        int n = s.length();

        // Conta a quantidade de cada letra
        Map<Character, Integer> cntMap = new LinkedHashMap<>();
        int maiorCnt = 0;
        char maiorChar = 0;

        for (int i = 0; i < n; i++) {
            char c = s.charAt(i);
            int cnt = cntMap.getOrDefault(c, 0) + 1;
            cntMap.put(c, cnt);

            if (cnt > maiorCnt) {
                maiorCnt = cnt;
                maiorChar = c;
            }
        }

        // Caso quando a resposta não é possível
        if (maiorCnt > n - maiorCnt + 1) {
            return "";
        }

        // Monta a resposta preenchendo primeiro posições pares e depois ímpares
        char[] ans = new char[n];
        char curChar = maiorChar;

        // PAR
        int pos = 0;
        while (pos < n) {
            if (cntMap.get(curChar) == 0) {
                cntMap.remove(curChar);
                curChar = cntMap.keySet().iterator().next();
            }

            ans[pos] = curChar;
            cntMap.put(curChar, cntMap.get(curChar) - 1);
            pos += 2;
        }

        // IMPAR
        pos = 1;
        while (pos < n) {
            if (cntMap.get(curChar) == 0) {
                cntMap.remove(curChar);
                curChar = cntMap.keySet().iterator().next();
            }

            ans[pos] = curChar;
            cntMap.put(curChar, cntMap.get(curChar) - 1);
            pos += 2;
        }

        return new String(ans);
    }
}
```

</details>

<details>
<summary><strong>C++</strong></summary>

```cpp
class Solution {
public:
    string reorganizeString(string s) {
        int n = s.size();

        // Conta a quantidade de cada letra
        unordered_map<char, int> cnt_map;
        int maior_cnt = 0;
        char maior_char = 0;

        for (int i = 0; i < n; i++) {
            cnt_map[s[i]]++;

            if (cnt_map[s[i]] > maior_cnt) {
                maior_cnt = cnt_map[s[i]];
                maior_char = s[i];
            }
        }

        // Caso quando a resposta não é possível
        if (maior_cnt > n - maior_cnt + 1) {
            return "";
        }

        // Monta a resposta preenchendo primeiro posições pares e depois ímpares
        string ans(n, ' ');
        char cur_char = maior_char;

        // PAR
        int pos = 0;
        while (pos < n) {
            if (cnt_map[cur_char] == 0) {
                cnt_map.erase(cur_char);
                cur_char = cnt_map.begin()->first;
            }

            ans[pos] = cur_char;
            cnt_map[cur_char]--;
            pos += 2;
        }

        // IMPAR
        pos = 1;
        while (pos < n) {
            if (cnt_map[cur_char] == 0) {
                cnt_map.erase(cur_char);
                cur_char = cnt_map.begin()->first;
            }

            ans[pos] = cur_char;
            cnt_map[cur_char]--;
            pos += 2;
        }

        return ans;
    }
};
```

</details>
