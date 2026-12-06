# LeetCode 69 — Sqrt(x)

* **Problema:** [LeetCode 69](https://leetcode.com/problems/sqrtx/)
* **Referência:** Missão BigTech — Busca Binária
* **Dificuldade:** Easy

---

## Visão Geral das Abordagens

| Abordagem | Tempo | Espaço | Característica |
| :--- | :---: | :---: | :--- |
| **1. Busca Binária Contínua (com Precisão `delta`)** | $O(\log(x / \delta))$ | $O(1)$ | Aproxima $\sqrt{x}$ em ponto flutuante até atingir precisão $\delta = 10^{-6}$ e ajusta o caso de borda de raízes exatas |

*(Onde $x$ é o número de entrada e $\delta = 10^{-6}$ é a tolerância de precisão da busca binária.)*

---

## Solução 1: Busca Binária Contínua em Ponto Flutuante

Como a função $f(m) = m^2$ é estritamente crescente para $m \ge 0$, podemos aplicar **busca binária contínua** no intervalo $[0, x]$:

1. Enquanto `left + delta < right` (com `delta = 0.000001`), calculamos o ponto médio `mid = (left + right) / 2`.
   - Se `mid * mid < x`, a raiz está à direita (`left = mid`).
   - Caso contrário, está em `mid` ou à esquerda (`right = mid`).
2. **Caso de borda de precisão:** quando $x$ é um quadrado perfeito (por exemplo, $x = 4$), a aproximação em ponto flutuante pode terminar em `left = 1.999999...`. Por isso, verificamos se `abs(left - round(left)) < delta` e, nesse caso, retornamos `round(left)`; caso contrário, truncamos com `int(left)`.

* **Tempo:** $O(\log(x / \delta))$, reduzindo o intervalo pela metade a cada iteração (para $x \le 2^{31} - 1$ e $\delta = 10^{-6}$, são no máximo cerca de 51 iterações).
* **Espaço:** $O(1)$, utilizando apenas variáveis escalares.

<details open>
<summary><strong>Python</strong></summary>

```python
class Solution:
    def mySqrt(self, x: int) -> int:

        left = 0
        right = x

        delta = 0.000001
        while left + delta < right:
            mid = (left + right)/2

            if mid * mid < x:
                left = mid
            else:
                right = mid

        # Caso de borda de ponto flutuante -> ex.: 1.999999999 para raiz exata 2
        if abs(left - round(left)) < delta:
            return round(left)

        return int(left)
```

</details>

<details>
<summary><strong>Java</strong></summary>

```java
class Solution {
    public int mySqrt(int x) {
        double left = 0;
        double right = x;

        double delta = 0.000001;
        while (left + delta < right) {
            double mid = (left + right) / 2.0;

            if (mid * mid < x) {
                left = mid;
            } else {
                right = mid;
            }
        }

        // Caso de borda de ponto flutuante -> ex.: 1.999999999 para raiz exata 2
        if (Math.abs(left - Math.round(left)) < delta) {
            return (int) Math.round(left);
        }

        return (int) left;
    }
}
```

</details>

<details>
<summary><strong>C++</strong></summary>

```cpp
class Solution {
public:
    int mySqrt(int x) {
        double left = 0;
        double right = x;

        double delta = 0.000001;
        while (left + delta < right) {
            double mid = (left + right) / 2.0;

            if (mid * mid < x) {
                left = mid;
            } else {
                right = mid;
            }
        }

        // Caso de borda de ponto flutuante -> ex.: 1.999999999 para raiz exata 2
        if (abs(left - round(left)) < delta) {
            return (int) llround(left);
        }

        return (int) left;
    }
};
```

</details>
