# LeetCode 127 — Word Ladder

* **Problema:** [LeetCode 127](https://leetcode.com/problems/word-ladder/)
* **Referência:** Missão BigTech — Grafos
* **Dificuldade:** Hard

---

## Visão Geral das Abordagens

| Abordagem | Tempo | Espaço | Característica |
| :--- | :---: | :---: | :--- |
| **1. BFS com Geração de Vizinhos por Letra** | $O(N \cdot M^2)$ | $O(N \cdot M + M^2)$ | Evita comparar todos os pares de palavras ($O(N^2 \cdot M)$) gerando diretamente as $26 \cdot M$ variações de 1 letra e consultando um `set` em $O(M)$ |

*(Onde $N$ é o número de palavras em `wordList` e $M$ é o comprimento de cada palavra.)*

---

## Solução 1: BFS com Geração de Palavras Vizinhas

Modelamos o problema como um **grafo não-ponderado** onde cada palavra é um vértice e existe uma aresta entre duas palavras se elas diferem em exatamente **1 caractere**. Como queremos a **menor sequência** de `beginWord` até `endWord`, aplicamos **BFS**:

1. Colocamos `wordList` em um conjunto (`wordListSet`) para consultas rápidas.
2. Iniciamos a fila com `beginWord` e distância `dist[beginWord] = 1` (o enunciado conta o número de palavras na sequência, incluindo `beginWord`).
3. Em vez de comparar a palavra atual `cur` contra todas as $N$ palavras da lista ($O(N^2 \cdot M)$ no total), `getSimilarWords` gera todas as $26 \cdot M$ strings alterando uma única posição para `'a'..'z'` (o que inclui a própria `cur`, ignorada naturalmente por já estar em `dist`).
4. Para cada candidata `s` que exista em `wordListSet` e ainda não esteja em `dist`, registramos `dist[s] = 1 + dist[cur]` e enfileiramos `s`.
5. Ao final, retornamos `dist[endWord]` se alcançada, ou `0` caso contrário.

* **Tempo:** $O(N \cdot M^2)$, pois cada uma das $O(N)$ palavras entra na fila no máximo uma vez e gera $26 \cdot M$ candidatas de tamanho $M$ (com construção e busca no conjunto/mapa em $O(M)$).
* **Espaço:** $O(N \cdot M + M^2)$, sendo $O(N \cdot M)$ para armazenar `wordListSet`, `dist` e a fila `fila`, e $O(M^2)$ para a lista temporária `similar` ($26 \cdot M$ strings de comprimento $M$).

<details open>
<summary><strong>Python</strong></summary>

```python
from collections import deque

class Solution:
    def getSimilarWords(self, cur):
        # Gera todas as variações mudando apenas 1 letra de cur
        similar = []
        for i in range(len(cur)):
            for c in range(ord('a'), ord('z') + 1):
                s = cur[:i] + chr(c) + cur[i+1:]
                similar.append(s)
        return similar

    def ladderLength(self, beginWord: str, endWord: str, wordList: list[str]) -> int:
        # Complexidade:
        # (comparando pares) O(N * N * M) -> 5000 * 5000 * 10 = 250.000.000
        # (gerando vizinhos) O(N * 26 * M * M) = O(N * M^2) -> ~13.000.000
        fila = deque([beginWord])
        dist = {beginWord: 1}
        wordListSet = set(wordList)

        while(len(fila) > 0): # O(N)
            cur = fila.popleft()

            similar = self.getSimilarWords(cur)
            for s in similar:
                if s in dist:
                    continue
                if not s in wordListSet:
                    continue

                fila.append(s)
                dist[s] = 1 + dist[cur]

        return dist.get(endWord, 0)
```

</details>

<details>
<summary><strong>Java</strong></summary>

```java
import java.util.ArrayDeque;
import java.util.ArrayList;
import java.util.HashMap;
import java.util.HashSet;
import java.util.List;
import java.util.Map;
import java.util.Queue;
import java.util.Set;

class Solution {
    private List<String> getSimilarWords(String cur) {
        // Gera todas as variações mudando apenas 1 letra de cur
        List<String> similar = new ArrayList<>();
        char[] chars = cur.toCharArray();

        for (int i = 0; i < chars.length; i++) {
            char original = chars[i];
            for (char c = 'a'; c <= 'z'; c++) {
                chars[i] = c;
                similar.add(new String(chars));
            }
            chars[i] = original;
        }

        return similar;
    }

    public int ladderLength(String beginWord, String endWord, List<String> wordList) {
        Queue<String> fila = new ArrayDeque<>();
        fila.offer(beginWord);

        Map<String, Integer> dist = new HashMap<>();
        dist.put(beginWord, 1);

        Set<String> wordListSet = new HashSet<>(wordList);

        while (!fila.isEmpty()) {
            String cur = fila.poll();

            List<String> similar = getSimilarWords(cur);
            for (String s : similar) {
                if (dist.containsKey(s)) {
                    continue;
                }
                if (!wordListSet.contains(s)) {
                    continue;
                }

                fila.offer(s);
                dist.put(s, 1 + dist.get(cur));
            }
        }

        return dist.getOrDefault(endWord, 0);
    }
}
```

</details>

<details>
<summary><strong>C++</strong></summary>

```cpp
class Solution {
public:
    vector<string> getSimilarWords(const string& cur) {
        // Gera todas as variações mudando apenas 1 letra de cur
        vector<string> similar;
        string s = cur;

        for (int i = 0; i < (int)s.size(); i++) {
            char original = s[i];
            for (char c = 'a'; c <= 'z'; c++) {
                s[i] = c;
                similar.push_back(s);
            }
            s[i] = original;
        }

        return similar;
    }

    int ladderLength(string beginWord, string endWord, vector<string>& wordList) {
        queue<string> fila;
        fila.push(beginWord);

        unordered_map<string, int> dist;
        dist[beginWord] = 1;

        unordered_set<string> wordListSet(wordList.begin(), wordList.end());

        while (!fila.empty()) {
            string cur = fila.front();
            fila.pop();

            vector<string> similar = getSimilarWords(cur);
            for (const string& s : similar) {
                if (dist.count(s)) {
                    continue;
                }
                if (!wordListSet.count(s)) {
                    continue;
                }

                fila.push(s);
                dist[s] = 1 + dist[cur];
            }
        }

        return dist.count(endWord) ? dist[endWord] : 0;
    }
};
```

</details>
