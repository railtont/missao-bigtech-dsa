# Codeforces 500A — New Year Transportation

* **Problema:** [Codeforces 500A](https://codeforces.com/problemset/problem/500/A)
* **Referência:** Missão BigTech — Grafos
* **Rating:** 1000

---

## Visão Geral das Abordagens

| Abordagem | Tempo | Espaço | Característica |
| :--- | :---: | :---: | :--- |
| **1. Simulação Direta do Caminho de Portais** | $O(N)$ | $O(N)$ | Segue diretamente o único portal de saída de cada célula a partir de `1` até atingir `t` ou `n` |

*(Onde $N$ é o número total de células do sistema de transporte.)*

---

## Solução 1: Simulação Direta do Caminho de Portais

Cada célula `i` (de `1` até `n - 1`) possui exatamente **uma aresta direcionada** para `i + a[i]` (com $a_i \ge 1$ e $i + a_i \le n$). Como existe apenas um caminho possível saindo da célula `1` e o índice sempre aumenta estritamente:

1. Iniciamos em `cur = 1`.
2. Enquanto `cur != n` e `cur != t`, avançamos pelo portal da célula atual: `cur = cur + a[cur - 1]` (ajustando para o vetor 0-indexado `a`). Caso o caminho "pule" por cima de `t` (`cur > t`), ele continua avançando até parar obrigatoriamente em `cur == n` (garantido porque $i + a_i \le n$).
3. Ao sair do laço, verificamos se paramos exatamente na célula alvo (`cur == t`): se sim, imprimimos `YES`; caso contrário, `NO`.

* **Tempo:** $O(N)$ para ler o vetor `a` e percorrer os portais (no máximo $N - 1$ saltos, pois `cur` cresce estritamente).
* **Espaço:** $O(N)$ para armazenar os $N - 1$ valores de `a`.

<details open>
<summary><strong>Python</strong></summary>

```python
if __name__ == '__main__':
    n, t = map(int, input().split())
    a = list(map(int, input().split()))

    # Começa na célula 1 e segue os portais até atingir o destino t ou o fim n
    cur = 1
    while(cur != n and cur != t):
        cur = cur + a[cur-1]

    if cur == t:
        print("YES")
    else:
        print("NO")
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
    public static void main(String[] args) throws IOException {
        // Usa BufferedReader para leitura rápida de até 3 * 10^4 inteiros
        BufferedReader br = new BufferedReader(new InputStreamReader(System.in));
        StringTokenizer st = new StringTokenizer(br.readLine());
        int n = Integer.parseInt(st.nextToken());
        int t = Integer.parseInt(st.nextToken());

        int[] a = new int[n - 1];
        st = new StringTokenizer(br.readLine());
        for (int i = 0; i < n - 1; i++) {
            while (!st.hasMoreTokens()) {
                st = new StringTokenizer(br.readLine());
            }
            a[i] = Integer.parseInt(st.nextToken());
        }

        // Começa na célula 1 e segue os portais até atingir o destino t ou o fim n
        int cur = 1;
        while (cur != n && cur != t) {
            cur = cur + a[cur - 1];
        }

        if (cur == t) {
            System.out.println("YES");
        } else {
            System.out.println("NO");
        }
    }
}
```

</details>

<details>
<summary><strong>C++</strong></summary>

```cpp
#include <bits/stdc++.h>

using namespace std;

int main() {
    int n, t;
    cin >> n >> t;

    vector<int> a(n - 1);
    for (int i = 0; i < n - 1; i++) {
        cin >> a[i];
    }

    // Começa na célula 1 e segue os portais até atingir o destino t ou o fim n
    int cur = 1;
    while (cur != n && cur != t) {
        cur = cur + a[cur - 1];
    }

    if (cur == t) {
        cout << "YES" << endl;
    } else {
        cout << "NO" << endl;
    }
}
```

</details>
