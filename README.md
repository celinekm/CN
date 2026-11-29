# Cálculo Numérico

Repositório destinado à organização das atividades, exercícios e experimentos computacionais desenvolvidos na disciplina de **Cálculo Numérico**, utilizando Python e Google Colab.

O material reúne implementações de métodos numéricos, análises de erros, visualizações e comparações entre diferentes algoritmos. A sequência abaixo foi organizada por assunto, seguindo uma progressão dos conceitos fundamentais até os métodos de interpolação.

**Autora:** Celine Kazumi Miyajima

---

## Sumário

1. [Como utilizar este repositório](#como-utilizar-este-repositório)
2. [Trilha de atividades](#trilha-de-atividades)
   - [01 — Erros numéricos](#01--erros-numéricos)
   - [02 — Estabilidade numérica](#02--estabilidade-numérica)
   - [03 — Zeros de funções](#03--zeros-de-funções)
   - [04 — Sistemas lineares](#04--sistemas-lineares)
   - [05 — Interpolação polinomial](#05--interpolação-polinomial)
   - [06 — Erros em métodos de interpolação](#06--erros-em-métodos-de-interpolação)
4. [Atividades complementares e versões anteriores](#atividades-complementares-e-versões-anteriores)
5. [Estrutura dos arquivos](#estrutura-dos-arquivos)
6. [Tecnologias utilizadas](#tecnologias-utilizadas)
7. [Referências bibliográficas](#referências-bibliográficas)

---

## Como utilizar este repositório

Os notebooks foram desenvolvidos para execução no **Google Colab**, ambiente que permite executar Python diretamente no navegador, sem necessidade de instalar o interpretador ou configurar bibliotecas localmente.

### Executar uma atividade pelo Google Colab

1. Acesse a atividade desejada pelos links **Abrir no Colab** apresentados nesta página.
2. Aguarde o carregamento do notebook.
3. Caso solicitado, faça login em uma conta Google.
4. No menu superior, selecione **Ambiente de execução → Executar tudo** para executar todas as células em sequência. Também é possível executar cada célula individualmente pelo botão de reprodução.
5. Aguarde a conclusão dos cálculos e a geração de tabelas, gráficos ou animações.
6. Para modificar os exemplos, altere os parâmetros indicados no próprio notebook e execute novamente as células necessárias.

> **Atenção:** alguns notebooks geram gráficos ou animações e podem levar alguns instantes para concluir a execução. Para reproduzir os resultados desde o início, recomenda-se executar as células na ordem em que aparecem.

### Executar localmente (opcional)

Também é possível baixar ou clonar o repositório e abrir os arquivos `.ipynb` em um ambiente Jupyter.

```bash
git clone https://github.com/celinekm/CN.git
cd CN
pip install numpy pandas matplotlib imageio scipy
jupyter notebook
```

As bibliotecas necessárias podem variar de acordo com a atividade. Caso o notebook indique uma dependência adicional, instale-a com `pip install nome-da-biblioteca`.

---

## Trilha de atividades

A trilha está organizada por assunto, e não necessariamente pela data de entrega. Cada etapa apresenta o objetivo do estudo, os principais conceitos e o caminho para acessar o arquivo correspondente.

### 01 — Erros numéricos

**Objetivo:** compreender como aproximações numéricas afetam os resultados de cálculos e como quantificar a diferença entre um valor exato e um valor aproximado.

A atividade compara os processos de **truncamento** e **arredondamento**, considerando diferentes quantidades de casas decimais. São calculados os erros absoluto, relativo e percentual. Em uma segunda parte, as aproximações são aplicadas a um conjunto de medidas de pressão arterial, permitindo observar os efeitos sobre medidas estatísticas, como média, mínimo, máximo, amplitude e desvio-padrão.

**Conceitos estudados:** representação aproximada de números, truncamento, arredondamento e análise de erros.

- **Arquivo:** [`atv1CN_celine_miyajima.ipynb`](./atv1CN_celine_miyajima.ipynb)
- **Abrir no Colab:** [Executar atividade](https://colab.research.google.com/github/celinekm/CN/blob/main/atv1CN_celine_miyajima.ipynb)

### 02 — Estabilidade numérica

**Objetivo:** analisar a estabilidade de um método numérico e compreender como os parâmetros de discretização e a precisão dos tipos numéricos influenciam os resultados computacionais.

A atividade simula a difusão de velocidade em um fluido por meio de um esquema explícito de diferenças finitas. São investigados o efeito do passo de tempo, do refinamento da malha e dos tipos `float32` e `float64`. A análise evidencia que uma escolha inadequada dos parâmetros pode provocar instabilidade e overflow.

**Conceitos estudados:** estabilidade numérica, diferenças finitas, discretização, precisão de máquina e overflow.

- **Arquivo:** [`atv2_celine.ipynb`](./atv2_celine.ipynb)
- **Abrir no Colab:** [Executar atividade](https://colab.research.google.com/github/celinekm/CN/blob/main/atv2_celine.ipynb)

### 03 — Zeros de funções

**Objetivo:** encontrar aproximações para as raízes de funções não lineares e comparar o desempenho de diferentes métodos iterativos.

São implementados os métodos da **bisseção**, de **Newton-Raphson** e da **secante**. Os algoritmos são aplicados a diferentes funções, permitindo comparar as raízes aproximadas, os resíduos e a quantidade de iterações necessárias para atingir a tolerância estabelecida. O notebook também apresenta animações que ajudam a visualizar o processo de convergência.

**Conceitos estudados:** raízes de funções, métodos iterativos, critérios de parada, convergência e tolerância numérica.

- **Arquivo:** [`atv3_celine.ipynb`](./atv3_celine.ipynb)
- **Abrir no Colab:** [Executar atividade](https://colab.research.google.com/github/celinekm/CN/blob/main/atv3_celine.ipynb)

### 04 — Sistemas lineares

**Objetivo:** resolver sistemas de equações lineares por métodos numéricos e visualizar os procedimentos envolvidos.

#### 4.1 — Eliminação de Gauss

A atividade apresenta o método da eliminação de Gauss com pivoteamento parcial. As operações elementares realizadas nas linhas da matriz são representadas por uma animação 3D, na qual cada equação pode ser interpretada geometricamente como um plano. A visualização permite acompanhar as transformações até a obtenção da solução do sistema.

- **Arquivo:** [`animaçãogauss_celine.ipynb`](./anima%C3%A7%C3%A3ogauss_celine.ipynb)
- **Abrir no Colab:** [Executar atividade](https://colab.research.google.com/github/celinekm/CN/blob/main/anima%C3%A7%C3%A3ogauss_celine.ipynb)

#### 4.2 — Método de Gauss-Seidel

A atividade implementa o método iterativo de Gauss-Seidel para resolver um sistema linear. A partir de uma aproximação inicial, as incógnitas são atualizadas sucessivamente até que a diferença entre iterações atenda à tolerância definida. Também são analisadas as condições que favorecem a convergência, como a dominância diagonal da matriz.

- **Notebook:** [`tarefaGauss_celine.ipynb`](./tarefaGauss_celine.ipynb)
- **Material complementar:** [`ATV Gauss Seidel.pdf`](./ATV%20Gauss%20Seidel.pdf)
- **Abrir no Colab:** [Executar atividade](https://colab.research.google.com/github/celinekm/CN/blob/main/tarefaGauss_celine.ipynb)

### 05 — Interpolação polinomial

**Objetivo:** estudar como construir funções aproximadoras a partir de um conjunto de pontos conhecidos.

A atividade explanatória aborda a escolha dos nós de interpolação, o grau do polinômio, a diferença entre interpolação e extrapolação e a distinção entre interpolação e regressão. Também explora a sensibilidade do polinômio aos dados e o fenômeno de Runge, que evidencia possíveis oscilações em interpolações polinomiais de grau elevado.

**Conceitos estudados:** polinômios interpoladores, nós, grau do polinômio, extrapolação e fenômeno de Runge.

- **Arquivo:** [`Atividade_Explanatoria_Interpolacao_Polinomial.ipynb`](./Atividade_Explanatoria_Interpolacao_Polinomial.ipynb)
- **Abrir no Colab:** [Executar atividade](https://colab.research.google.com/github/celinekm/CN/blob/main/Atividade_Explanatoria_Interpolacao_Polinomial.ipynb)

### 06 — Erros em métodos de interpolação

**Objetivo:** comparar diferentes técnicas de interpolação e avaliar a precisão das aproximações em um problema aplicado.

A atividade considera a reconstrução do perfil de temperatura de uma barra aquecida a partir de pontos de medição. São comparados o polinômio global de Lagrange e splines lineares, quadráticas e cúbicas naturais. Também são investigados os efeitos da escolha dos nós, da inclusão de ruído nos dados e do tempo de execução.

**Conceitos estudados:** interpolação de Lagrange, splines, nós equiespaçados, nós de Chebyshev-Lobatto e erro quadrático médio (RMSE).

- **Arquivo:** [`Tarefa_Interpolacao_Erros_Resolvida.ipynb`](./Tarefa_Interpolacao_Erros_Resolvida.ipynb)
- **Abrir no Colab:** [Executar atividade](https://colab.research.google.com/github/celinekm/CN/blob/main/Tarefa_Interpolacao_Erros_Resolvida.ipynb)

---

## Atividades complementares e versões anteriores

Além da trilha principal, o repositório mantém outros notebooks e materiais que complementam os estudos ou registram versões anteriores das atividades. Eles foram preservados para consulta e comparação.

| Arquivo | Acesso |
|---|---|
| `atv1CN_celine_miyajima.ipynb` | [GitHub](./atv1CN_celine_miyajima.ipynb) · [Colab](https://colab.research.google.com/github/celinekm/CN/blob/main/atv1CN_celine_miyajima.ipynb) |
| `atv2_celine.ipynb` | [GitHub](./atv2_celine.ipynb) · [Colab](https://colab.research.google.com/github/celinekm/CN/blob/main/atv2_celine.ipynb) |
| `atv3_celine.ipynb` | [GitHub](./atv3_celine.ipynb) · [Colab](https://colab.research.google.com/github/celinekm/CN/blob/main/atv3_celine.ipynb) |
| `animaçãogauss_celine.ipynb` | [GitHub](./anima%C3%A7%C3%A3ogauss_celine.ipynb) · [Colab](https://colab.research.google.com/github/celinekm/CN/blob/main/anima%C3%A7%C3%A3ogauss_celine.ipynb) |
| `tarefaGauss_celine.ipynb` | [GitHub](./tarefaGauss_celine.ipynb) · [Colab](https://colab.research.google.com/github/celinekm/CN/blob/main/tarefaGauss_celine.ipynb) |

---

## Estrutura dos arquivos

Atualmente, os arquivos estão armazenados na raiz do repositório. Os caminhos abaixo correspondem aos nomes efetivamente presentes no GitHub.

```text
CN/
├── README.md
├── atv1CN_celine_miyajima.ipynb
├── atv2_celine.ipynb
├── atv3_celine.ipynb
├── animaçãogauss_celine.ipynb
├── tarefaGauss_celine.ipynb
├── ATV Gauss Seidel.pdf
├── Atividade_Explanatoria_Interpolacao_Polinomial.ipynb
└── Tarefa_Interpolacao_Erros_Resolvida.ipynb
```

---

## Tecnologias utilizadas

- **Python 3:** linguagem utilizada na implementação dos métodos numéricos.
- **Google Colab / Jupyter Notebook:** ambientes para desenvolvimento e execução interativa dos códigos.
- **NumPy:** operações matemáticas e manipulação de vetores e matrizes.
- **Pandas:** organização e apresentação de dados em tabelas.
- **Matplotlib:** geração de gráficos e visualizações.
- **ImageIO:** geração e manipulação de animações.
- **SciPy:** ferramentas de apoio a cálculos científicos, quando necessárias.

---

## Referências bibliográficas

As obras a seguir constituem referências para os conceitos teóricos e métodos computacionais abordados nas atividades.

1. RUGGIERO, M. A. G.; LOPES, V. L. R. **Cálculo numérico: aspectos teóricos e computacionais**. São Paulo: Makron Books, 1997.

2. BURDEN, R. L.; FAIRES, J. D.; BURDEN, A. M. **Análise numérica**. 10. ed. São Paulo: Cengage Learning, 2016.

3. FRANCO, N. B. **Cálculo numérico**. São Paulo: Pearson, 2006.

4. ARENALES, S.; DAREZZO, A. **Cálculo numérico: aprendizagem com apoio de software**. São Paulo: Cengage Learning, 2008.

5. CHAPRA, S. C.; CANALE, R. P. **Métodos numéricos para engenharia**. 7. ed. São Paulo: McGraw Hill Brasil, 2016.

---

<p align="center">
  Repositório acadêmico desenvolvido como material de estudo e consulta para a disciplina de Cálculo Numérico.
</p>
