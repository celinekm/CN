# CN
# Cálculo Numérico

Atividades da disciplina de Cálculo Numérico, resolvidas em Python (Google Colab).

**Autora:** Celine Kazumi Miyajima

## Índice

| Tema | Atividade | Arquivo | Abrir |
|---|---|---|---|
| Estabilidade numérica | [Difusão de velocidade e overflow](#1-estabilidade-numérica) | [notebook](01-estabilidade-numerica/atv2-difusao-estabilidade.ipynb) | [Colab](https://colab.research.google.com/github/celinekm/CN/blob/main/01-estabilidade-numerica/atv2-difusao-estabilidade.ipynb) |
| Zeros de funções | [Bisseção, Newton e secante](#2-zeros-de-funções) | [notebook](02-zeros-de-funcoes/atv3-bissecao-newton-secante.ipynb) | [Colab](https://colab.research.google.com/github/celinekm/CN/blob/main/02-zeros-de-funcoes/atv3-bissecao-newton-secante.ipynb) |
| Sistemas lineares | [Eliminação de Gauss (animação)](#31-eliminação-de-gauss) | [notebook](03-sistemas-lineares/eliminacao-gauss-animacao.ipynb) | [Colab](https://colab.research.google.com/github/celinekm/CN/blob/main/03-sistemas-lineares/eliminacao-gauss-animacao.ipynb) |
| Sistemas lineares | [Gauss-Seidel](#32-gauss-seidel) | [notebook](03-sistemas-lineares/gauss-seidel.ipynb) · [PDF](03-sistemas-lineares/gauss-seidel-resolucao-2026-10-19.pdf) | [Colab](https://colab.research.google.com/github/celinekm/CN/blob/main/03-sistemas-lineares/gauss-seidel.ipynb) |
| Interpolação | [Interpolação polinomial](#41-interpolação-polinomial) | [notebook](04-interpolacao/interpolacao-polinomial.ipynb) | [Colab](https://colab.research.google.com/github/celinekm/CN/blob/main/04-interpolacao/interpolacao-polinomial.ipynb) |
| Interpolação | [Erros em métodos de interpolação](#42-erros-em-métodos-de-interpolação) | [notebook](04-interpolacao/interpolacao-erros.ipynb) | [Colab](https://colab.research.google.com/github/celinekm/CN/blob/main/04-interpolacao/interpolacao-erros.ipynb) |

> A Atividade 1 ([arquivo](pendentes/atv1.ipynb)) está vazia e ainda precisa ser enviada.

## Estrutura

```
.
├── 01-estabilidade-numerica/
├── 02-zeros-de-funcoes/
├── 03-sistemas-lineares/
├── 04-interpolacao/
├── imagens/            # figuras usadas neste README
├── pendentes/          # arquivos incompletos
├── requirements.txt
└── README.md
```

A numeração das pastas organiza os temas e não indica a ordem em que as atividades foram entregues.

## 1. Estabilidade numérica

**Problema:** um fluido parado entre duas paredes passa a ser arrastado por uma delas. A difusão da velocidade é simulada com um esquema explícito de diferenças finitas:

$$u_i^{n+1} = u_i^n + r\,(u_{i+1}^n - 2u_i^n + u_{i-1}^n), \qquad r = \frac{\nu\,\Delta t}{\Delta y^2}$$

**O que é investigado:** a condição de estabilidade $r \le 1/2$, o overflow em `float32` e `float64` e o efeito do refinamento da malha.

| Pontos | Δt (s) | r | Resultado |
|---:|---:|---:|---|
| 21 | 0,001 | 0,4 | estável |
| 21 | 0,002 | 0,8 | instável (overflow no passo 121 em `float32` e 917 em `float64`) |
| 41 | 0,001 | 1,6 | instável |
| 41 | 0,00015625 | 0,25 | estável |

**Conclusão:** maior precisão numérica apenas adia o overflow. A correção é reduzir Δt.

![Crescimento da velocidade nos casos instáveis](imagens/estabilidade-overflow.png)

## 2. Zeros de funções

Implementação dos métodos da **bisseção**, de **Newton** e da **secante**, com tolerância de 10⁻⁶ e animações em GIF. Newton e secante param quando a variação de x e |f(x)| ficam abaixo da tolerância; a bisseção usa a metade do intervalo e |f(x)|.

Número de iterações até a convergência:

| Função | Raiz aproximada | Bisseção | Newton | Secante |
|---|---:|---:|---:|---:|
| x² − 2 | 1,414214 | 21 | 4 | 6 |
| x³ − x − 2 | 1,521380 | 22 | 3 | 7 |
| e⁻ˣ − x | 0,567143 | 20 | 3 | 5 |
| x³ − 2x + 2 | −1,769292 | 21 | 4 | 7 |

Nesses quatro casos, Newton exigiu menos iterações (mas precisa da derivada) e a bisseção exigiu mais (mas tem convergência garantida para função contínua com troca de sinal no intervalo).

![Método de Newton em e^(-x) - x](imagens/newton.gif)

## 3. Sistemas lineares

### 3.1 Eliminação de Gauss

Animação 3D da eliminação de Gauss com pivoteamento parcial. Cada equação é um plano, e as operações entre linhas mudam os planos sem mudar o ponto de solução. No exemplo (x + y + z = 6; 2x − y + z = 3; x + 2y − z = 2), a solução é (1, 2, 3). Para testar outro sistema, altere a matriz `M`.

![Planos durante a eliminação de Gauss](imagens/eliminacao-gauss.gif)

### 3.2 Gauss-Seidel

Resolução do sistema:

$$\begin{cases}10x - y + 2z = 6\\ -x + 11y - z = 22\\ 2x - y + 10z = -10\end{cases}$$

A matriz é estritamente diagonal dominante, o que garante a convergência. Partindo de (0, 0, 0) com tolerância 10⁻⁵ (norma do máximo da diferença entre iterações), o método converge em **6 iterações** para aproximadamente (1, 2, −1). O PDF traz as três primeiras iterações feitas à mão, a tabela e os gráficos.

![Erro entre iterações do método de Gauss-Seidel](imagens/gauss-seidel-erro.png)

## 4. Interpolação

### 4.1 Interpolação polinomial

Atividade guiada sobre nós e grau do polinômio, interpolação × extrapolação, sensibilidade aos dados, **fenômeno de Runge** e diferença entre interpolação e regressão. Exemplo: os pontos (−2, 9), (−1, 4), (0, 1) e (1, 0) resultam em P(x) = (x − 1)².

![Fenômeno de Runge com nós igualmente espaçados](imagens/fenomeno-runge.png)

### 4.2 Erros em métodos de interpolação

Reconstrução da temperatura de uma barra aquecida, T(x) = 18 + 2,4·x/6 + 2,5·sen(πx/6), comparando Lagrange global, splines linear, quadrática e cúbica natural, nós equiespaçados e de Chebyshev-Lobatto, tempo de execução e ruído.

RMSE em °C com 7 sensores:

| Método | Dados exatos | Com ruído (σ = 0,20 °C, semente 42) |
|---|---:|---:|
| Lagrange global | 0,000033 | 0,243 |
| Spline cúbica natural | 0,000239 | 0,225 |
| Spline quadrática | 0,016466 | 0,247 |
| Spline linear | 0,043967 | 0,207 |

Com dados exatos, Lagrange teve o menor erro. Na simulação com ruído, a spline linear teve o menor erro, e todos os métodos reproduziram o ruído nos nós.

## Como executar

**No Google Colab:** use os links da coluna "Abrir" do índice.

**No computador:**

```bash
git clone https://github.com/celinekm/CN.git
cd CN
pip install -r requirements.txt
jupyter notebook
```

## Literatura

### Livros-texto da disciplina

- RUGGIERO, M. A. G.; LOPES, V. L. R. **Cálculo numérico: aspectos teóricos e computacionais**. São Paulo: Makron Books, 1997. *Zeros de funções, sistemas lineares e interpolação.*
- BURDEN, R. L.; FAIRES, J. D.; BURDEN, A. M. **Análise numérica**. Tradução da 10. ed. São Paulo: Cengage Learning. ISBN 978-85-221-2340-7. *Referência mais aprofundada, com análise de erro e convergência.*
- FRANCO, N. B. **Cálculo numérico**. São Paulo: Pearson, 2006.
- ARENALES, S.; DAREZZO, A. **Cálculo numérico: aprendizagem com apoio de software**. São Paulo: Cengage Learning, 2008.
- CHAPRA, S. C.; CANALE, R. P. **Métodos numéricos para engenharia**. 7. ed. McGraw Hill Brasil, 2016. ISBN 978-85-8055-569-1. *Exemplos aplicados à engenharia.*

### Material gratuito

- REAMAT/UFRGS. [**Cálculo Numérico: um livro colaborativo, versão com Python**](https://www.ufrgs.br/reamat/CalculoNumerico/livro-py/main.html).
- SciPy. [**Tutorial de interpolação unidimensional**](https://docs.scipy.org/doc/scipy/tutorial/interpolate/1D.html) (em inglês).

### Leituras por atividade

| Atividade | Leitura (em inglês) |
|---|---|
| Estabilidade e overflow | GOLDBERG, D. [What every computer scientist should know about floating-point arithmetic](https://docs.oracle.com/cd/E19957-01/816-2464/ncg_goldberg.html). *ACM Computing Surveys*, 1991. |
| Estabilidade em diferenças finitas | LEVEQUE, R. J. [Finite difference methods for ordinary and partial differential equations](https://faculty.washington.edu/rjl/fdmbook/). SIAM, 2007. |
| Lagrange e nós de Chebyshev | BERRUT, J.-P.; TREFETHEN, L. N. [Barycentric Lagrange interpolation](https://people.maths.ox.ac.uk/trefethen/barycentric.pdf). *SIAM Review*, v. 46, n. 3, p. 501–517, 2004. |
