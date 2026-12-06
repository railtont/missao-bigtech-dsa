# Codeforces 1843C — Sum in Binary Tree

* **Problema:** [Codeforces 1843C](https://codeforces.com/problemset/problem/1843/C)
* **Referência:** Missão BigTech — Fundamentos de Árvores
* **Rating:** 800

---

## Visão Geral das Abordagens

| Abordagem | Tempo | Espaço | Característica |
| :--- | :---: | :---: | :--- |
| **1. Subida Iterativa até a Raiz (`n // 2`)** | $O(\log N)$ por caso | $O(1)$ | Explora a indexação de árvore binária completa para subir diretamente de `n` até `1` sem construir a árvore |

*(Onde $N$ é o número do vértice consultado; para $T$ casos de teste, o tempo total é $O(T \log N)$.)*

---

## Solução 1: Subida Iterativa até a Raiz (Divisão Inteira por 2)

A árvore binária infinita do enunciado segue a indexação clássica de árvores binárias completas (a mesma usada em *heaps* 1-indexados):

- A raiz possui índice `1`.
- Para qualquer vértice `v`, seus filhos esquerdo e direito possuem índices `2v` e `2v + 1`.

Como consequência direta dessa numeração, o **pai** de qualquer vértice `v` (com `v > 1`) é sempre $\lfloor v / 2 \rfloor$ (divisão inteira por 2).

Em vez de descer a partir da raiz procurando o vértice `n`, fazemos o caminho inverso — **subindo de `n` até a raiz (`1`)**:

1. Inicializamos `ans = 0`.
2. Enquanto `n > 0`:
   - Somamos o vértice atual `n` em `ans`.
   - Subimos para o pai fazendo `n = n // 2` (divisão inteira).
3. Ao atingir `n == 0` (logo após somar a raiz `1`), `ans` contém a soma exata de todos os vértices no caminho da raiz até `n`.

> **Atenção ao tipo inteiro:** Como $1 \le N \le 10^{16}$, a soma pode se aproximar de $2N \le 2 \times 10^{16}$, excedendo um inteiro de 32 bits. Em **Java** e **C++**, é obrigatório utilizar inteiros de 64 bits (`long` e `long long`, respectivamente).

* **Tempo:** $O(\log N)$ por caso de teste (ou $O(T \log N)$ para $T$ casos de teste), pois `n` é dividido por 2 a cada iteração — executando $\lfloor \log_2 N \rfloor + 1$ passos (no máximo 54 iterações para $N \le 10^{16}$).
* **Espaço:** $O(1)$ auxiliar por caso de teste, usando apenas variáveis escalares.

<details open>
<summary><strong>Python</strong></summary>

```python
import sys


def solve(n: int) -> int:
    ans = 0

    # Sobe do nó n até a raiz (1), somando cada vértice do caminho
    while n > 0:
        ans += n
        n //= 2  # Pai de n na árvore binária indexada a partir de 1

    return ans


def main() -> None:
    entrada = sys.stdin.read().split()
    if not entrada:
        return

    testes = int(entrada[0])
    resultados = []

    for i in range(1, testes + 1):
        n = int(entrada[i])
        resultados.append(str(solve(n)))

    print("\n".join(resultados))


if __name__ == "__main__":
    main()
```

</details>

<details>
<summary><strong>Java</strong></summary>

```java
import java.io.BufferedReader;
import java.io.IOException;
import java.io.InputStreamReader;
import java.util.StringTokenizer;

public class Main {
    private static long solve(long n) {
        // Usa long (64 bits) pois n <= 10^16 e a soma pode chegar perto de 2 * 10^16
        long ans = 0;

        // Sobe do nó n até a raiz (1), somando cada vértice do caminho
        while (n > 0) {
            ans += n;
            n /= 2; // Pai de n na árvore binária indexada a partir de 1
        }

        return ans;
    }

    public static void main(String[] args) throws IOException {
        BufferedReader br = new BufferedReader(new InputStreamReader(System.in));
        StringTokenizer st = new StringTokenizer(br.readLine());
        int testes = Integer.parseInt(st.nextToken());
        StringBuilder out = new StringBuilder();

        while (testes-- > 0) {
            while (!st.hasMoreTokens()) {
                st = new StringTokenizer(br.readLine());
            }
            long n = Long.parseLong(st.nextToken());
            out.append(solve(n)).append('\n');
        }

        System.out.print(out);
    }
}
```

</details>

<details>
<summary><strong>C++</strong></summary>

```cpp
#include <bits/stdc++.h>

using namespace std;

void solve() {
    // Usa long long (64 bits) pois n <= 10^16 e a soma pode chegar perto de 2 * 10^16
    long long n, ans = 0;
    cin >> n;

    // Sobe do nó n até a raiz (1), somando cada vértice do caminho
    while (n > 0) {
        ans += n;
        n = n / 2; // Pai de n na árvore binária indexada a partir de 1
    }
    cout << ans << endl;
}

int main() {
    int testes;
    cin >> testes;

    while (testes--) {
        solve();
    }
}
```

</details>
