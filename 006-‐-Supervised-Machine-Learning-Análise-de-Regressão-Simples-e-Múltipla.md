# Supervised Machine Learning Análise de Regressão Simples e Múltipla

<html>
<body>
<!--StartFragment--><blockquote>
<p><strong>Modelos é uma simplificação da realidade, que omitem ou distorções da realidade.</strong></p>
</blockquote>
<blockquote>
<p>Diferentes pesquisadores, a partir de uma mesma base de dados, podem estimar diferentes modelos e consequentemente, obter diferentes valores previstos do fenômeno de estudo.”</p>
</blockquote>

<p>DEFINIÇÃO</p>
<p>1-  Correlação não implica casualidade</p>
<p>2 - Predição na Interpolação (dentro do intervalo máximo e mínimo)</p>
<p>Você não conhece as ações fora do intervalo máximo e mínimo, sendo assim, o estudo deve ser considerado somente dentro dos intervalos calculados</p>
<h2>Conceitos e Descrições</h2>

Conceito | Descrição | Função em Python (usando bibliotecas comuns)
-- | -- | --
Alfa (α) | Nível de significância, a probabilidade de rejeitar a hipótese nula quando ela é verdadeira (erro tipo I). | Definido pelo usuário (comum: 0.05 ou 5%)
Beta (β) | Probabilidade de não rejeitar a hipótese nula quando ela é falsa (erro tipo II). | Calculado através de análises de poder estatístico
R² (Coeficiente de Determinação) | Medida da proporção da variação total que é explicada pelo modelo. | sklearn.metrics.r2_score
R² Ajustado | Versão ajustada do R² que penaliza pela inclusão de variáveis irrelevantes no modelo. | Calculado manualmente: 1 - (1-R²)*(n-1)/(n-k-1)
Teste F | Teste para comparar modelos estatísticos ajustados a um conjunto de dados para identificar o melhor ajuste. | scipy.stats.f_oneway
Teste t | Teste para determinar se há uma diferença significativa entre as médias de dois grupos. | scipy.stats.ttest_ind (para duas amostras independentes)
Teste t de Student | Variante do teste t usada para amostras pequenas, assumindo que a distribuição das amostras é normal. | scipy.stats.ttest_rel (para amostras pareadas)
p-valor | Probabilidade de observar um resultado extremo se a hipótese nula for verdadeira. | Retornado pelos testes estatísticos (ex: ttest_ind)
Intervalo de Confiança | Intervalo onde se espera que o parâmetro populacional verdadeiro esteja com uma certa confiança (ex: 95%). | statsmodels.stats.weightstats.DescrStatsW.tconfint_mean


<pre><code class="language-python">#Examplo

import numpy as np
import scipy.stats as stats
from sklearn.metrics import r2_score

# Dados fictícios
x = np.random.rand(100)
y = 2 * x + np.random.rand(100)

# R² e R² Ajustado
r2 = r2_score(x, y)
n = len(x)
k = 1  # número de preditores
r2_adjusted = 1 - (1 - r2) * (n - 1) / (n - k - 1)

# Teste F (ANOVA)
f_stat, p_value_f = stats.f_oneway(x, y)

# Teste t para duas amostras independentes
t_stat, p_value_t = stats.ttest_ind(x, y)

# Intervalo de Confiança (exemplo com statsmodels)
import statsmodels.stats.api as sms
desc = sms.DescrStatsW(y)
conf_int = desc.tconfint_mean()

print(f&quot;R²: {r2}&quot;)
print(f&quot;R² Ajustado: {r2_adjusted}&quot;)
print(f&quot;Teste F: estatística = {f_stat}, p-valor = {p_value_f}&quot;)
print(f&quot;Teste t: estatística = {t_stat}, p-valor = {p_value_t}&quot;)
print(f&quot;Intervalo de Confiança (95%): {conf_int}&quot;)

</code></pre>
<h2>Variável Preditora</h2>
<p>Uma variável preditora, também conhecida como variável independente, é uma variável que é usada para prever ou explicar mudanças em outra variável, chamada de variável resposta ou dependente. Em termos mais simples, uma variável preditora é aquela que você acredita ter um impacto ou uma influência sobre a variável que você está tentando entender ou prever.</p>
<h3>Exemplo:</h3>
<p>Vamos supor que você está tentando prever o preço de venda de uma casa. As variáveis preditoras podem incluir:</p>
<ul>
<li><strong>Área da casa (em metros quadrados)</strong></li>
<li><strong>Número de quartos</strong></li>
<li><strong>Número de banheiros</strong></li>
<li><strong>Localização</strong></li>
<li><strong>Ano de construção</strong></li>
</ul>
<p>Neste caso, o <strong>preço de venda</strong> é a variável resposta, e todas as outras variáveis listadas são variáveis preditoras. Elas são chamadas assim porque se acredita que elas podem prever ou explicar variações no preço de venda.</p>
<h3>Exemplos em Modelagem Estatística:</h3>
<ol>
<li><strong>Regressão Linear</strong>:
<ul>
<li><strong>Variável resposta (dependente)</strong>: Preço de venda da casa.</li>
<li><strong>Variáveis preditoras (independentes)</strong>: Área da casa, número de quartos, localização, etc.</li>
</ul>
</li>
<li><strong>Classificação</strong>:
<ul>
<li><strong>Variável resposta (dependente)</strong>: Diagnóstico de uma doença (presença ou ausência).</li>
<li><strong>Variáveis preditoras (independentes)</strong>: Idade, nível de colesterol, pressão sanguínea, etc.</li>
</ul>
</li>
</ol>
<h3>Visualização em Python:</h3>
<p>Para entender como isso funciona na prática, vamos considerar um exemplo simples de regressão linear em Python usando a biblioteca <code>sklearn</code>:</p>
<pre><code class="language-python">import numpy as np
from sklearn.linear_model import LinearRegression
import matplotlib.pyplot as plt

# Dados fictícios: Área da casa (em metros quadrados) e Preço de venda (em milhares de dólares)
area = np.array([50, 60, 70, 80, 90, 100]).reshape(-1, 1)  # Variável preditora
preco = np.array([150, 180, 210, 240, 270, 300])  # Variável resposta

# Criando o modelo de regressão linear
modelo = LinearRegression()
modelo.fit(area, preco)

# Fazendo previsões
previsoes = modelo.predict(area)

# Plotando os resultados
plt.scatter(area, preco, color='blue', label='Dados reais')
plt.plot(area, previsoes, color='red', label='Linha de regressão')
plt.xlabel('Área da casa (m²)')
plt.ylabel('Preço de venda (milhares de dólares)')
plt.title('Regressão Linear')
plt.legend()
plt.show()

# Coeficientes do modelo
print(f&quot;Coeficiente (slope): {modelo.coef_[0]}&quot;)
print(f&quot;Intercepto (intercept): {modelo.intercept_}&quot;)

</code></pre>
<p>Neste exemplo, <code>area</code> é a variável preditora e <code>preco</code> é a variável resposta. O modelo de regressão linear tenta encontrar a melhor linha que se ajusta aos dados para prever o preço de venda com base na área da casa.</p>
<!-- notionvc: 4f0a5824-a4d7-4951-b185-cfa233f60a4e --><!--EndFragment-->
</body>
</html>> **Modelos é uma simplificação da realidade, que omitem ou distorções da realidade.**
> 

> Diferentes pesquisadores, a partir de uma mesma base de dados, podem estimar diferentes modelos e consequentemente, obter diferentes valores previstos do fenômeno de estudo.”
> 

[[Estudo - ANÁLISE DE REGRESSÃO SIMPLES E MÚLTIPLA](https://www.notion.so/Estudo-AN-LISE-DE-REGRESS-O-SIMPLES-E-M-LTIPLA-b15c8f8d1eb84bbcbe3ab54331355959?pvs=21)](https://www.notion.so/Estudo-AN-LISE-DE-REGRESS-O-SIMPLES-E-M-LTIPLA-b15c8f8d1eb84bbcbe3ab54331355959?pvs=21)

[Exemplo 4 -  REGRESSÃO NÃO LINEAR E TRANSFORMAÇÃO DE BOX-COX   ](https://www.notion.so/Exemplo-4-REGRESS-O-N-O-LINEAR-E-TRANSFORMA-O-DE-BOX-COX-e3ed832291a24193a79c522f6cc762f5?pvs=21)

[Exemplo 5 -  REGRESSÃO NÃO LINEAR MÚLTIPLA        ](https://www.notion.so/Exemplo-5-REGRESS-O-N-O-LINEAR-M-LTIPLA-4c4ff46c03da4bbf960b9907adca9b89?pvs=21)

[[Exemplo 6 - DIAGNÓSTICO DE MULTICOLINEARIDADE EM MODELOS DE REGRESSÃO](https://www.notion.so/Exemplo-6-DIAGN-STICO-DE-MULTICOLINEARIDADE-EM-MODELOS-DE-REGRESS-O-5495ce3565cf413ca7ae83f221f8fb2f?pvs=21)](https://www.notion.so/Exemplo-6-DIAGN-STICO-DE-MULTICOLINEARIDADE-EM-MODELOS-DE-REGRESS-O-5495ce3565cf413ca7ae83f221f8fb2f?pvs=21)

[Exemplo 7 -  DIAGNÓSTICO DE HETEROCEDASTICIDADE EM MODELOS DE REGRESSÃO](https://www.notion.so/Exemplo-7-DIAGN-STICO-DE-HETEROCEDASTICIDADE-EM-MODELOS-DE-REGRESS-O-c5e0e4847d5d4b57bcc06df472674d7d?pvs=21)

[[Exemplo 8 - REGRESSÃO NÃO LINEAR MÚLTIPLA COM DUMMIES ](https://www.notion.so/Exemplo-8-REGRESS-O-N-O-LINEAR-M-LTIPLA-COM-DUMMIES-9d12cca15dbf48129164e1aa9c23c36b?pvs=21)](https://www.notion.so/Exemplo-8-REGRESS-O-N-O-LINEAR-M-LTIPLA-COM-DUMMIES-9d12cca15dbf48129164e1aa9c23c36b?pvs=21)

DEFINIÇÃO

1-  Correlação não implica casualidade

2 - Predição na Interpolação (dentro do intervalo máximo e mínimo)

Você não conhece as ações fora do intervalo máximo e mínimo, sendo assim, o estudo deve ser considerado somente dentro dos intervalos calculados

## Conceitos e Descrições

| **Conceito** | **Descrição** | **Função em Python** (usando bibliotecas comuns) |
| --- | --- | --- |
| **Alfa (α)** | Nível de significância, a probabilidade de rejeitar a hipótese nula quando ela é verdadeira (erro tipo I). | Definido pelo usuário (comum: 0.05 ou 5%) |
| **Beta (β)** | Probabilidade de não rejeitar a hipótese nula quando ela é falsa (erro tipo II). | Calculado através de análises de poder estatístico |
| **R² (Coeficiente de Determinação)** | Medida da proporção da variação total que é explicada pelo modelo. | `sklearn.metrics.r2_score` |
| **R² Ajustado** | Versão ajustada do R² que penaliza pela inclusão de variáveis irrelevantes no modelo. | Calculado manualmente: `1 - (1-R²)*(n-1)/(n-k-1)` |
| **Teste F** | Teste para comparar modelos estatísticos ajustados a um conjunto de dados para identificar o melhor ajuste. | `scipy.stats.f_oneway` |
| **Teste t** | Teste para determinar se há uma diferença significativa entre as médias de dois grupos. | `scipy.stats.ttest_ind` (para duas amostras independentes) |
| **Teste t de Student** | Variante do teste t usada para amostras pequenas, assumindo que a distribuição das amostras é normal. | `scipy.stats.ttest_rel` (para amostras pareadas) |
| **p-valor** | Probabilidade de observar um resultado extremo se a hipótese nula for verdadeira. | Retornado pelos testes estatísticos (ex: `ttest_ind`) |
| **Intervalo de Confiança** | Intervalo onde se espera que o parâmetro populacional verdadeiro esteja com uma certa confiança (ex: 95%). | `statsmodels.stats.weightstats.DescrStatsW.tconfint_mean` |

```python
#Examplo

import numpy as np
import scipy.stats as stats
from sklearn.metrics import r2_score

# Dados fictícios
x = np.random.rand(100)
y = 2 * x + np.random.rand(100)

# R² e R² Ajustado
r2 = r2_score(x, y)
n = len(x)
k = 1  # número de preditores
r2_adjusted = 1 - (1 - r2) * (n - 1) / (n - k - 1)

# Teste F (ANOVA)
f_stat, p_value_f = stats.f_oneway(x, y)

# Teste t para duas amostras independentes
t_stat, p_value_t = stats.ttest_ind(x, y)

# Intervalo de Confiança (exemplo com statsmodels)
import statsmodels.stats.api as sms
desc = sms.DescrStatsW(y)
conf_int = desc.tconfint_mean()

print(f"R²: {r2}")
print(f"R² Ajustado: {r2_adjusted}")
print(f"Teste F: estatística = {f_stat}, p-valor = {p_value_f}")
print(f"Teste t: estatística = {t_stat}, p-valor = {p_value_t}")
print(f"Intervalo de Confiança (95%): {conf_int}")

```

## Variável Preditora

Uma variável preditora, também conhecida como variável independente, é uma variável que é usada para prever ou explicar mudanças em outra variável, chamada de variável resposta ou dependente. Em termos mais simples, uma variável preditora é aquela que você acredita ter um impacto ou uma influência sobre a variável que você está tentando entender ou prever.

### Exemplo:

Vamos supor que você está tentando prever o preço de venda de uma casa. As variáveis preditoras podem incluir:

- **Área da casa (em metros quadrados)**
- **Número de quartos**
- **Número de banheiros**
- **Localização**
- **Ano de construção**

Neste caso, o **preço de venda** é a variável resposta, e todas as outras variáveis listadas são variáveis preditoras. Elas são chamadas assim porque se acredita que elas podem prever ou explicar variações no preço de venda.

### Exemplos em Modelagem Estatística:

1. **Regressão Linear**:
    - **Variável resposta (dependente)**: Preço de venda da casa.
    - **Variáveis preditoras (independentes)**: Área da casa, número de quartos, localização, etc.
2. **Classificação**:
    - **Variável resposta (dependente)**: Diagnóstico de uma doença (presença ou ausência).
    - **Variáveis preditoras (independentes)**: Idade, nível de colesterol, pressão sanguínea, etc.

### Visualização em Python:

Para entender como isso funciona na prática, vamos considerar um exemplo simples de regressão linear em Python usando a biblioteca `sklearn`:

```python
import numpy as np
from sklearn.linear_model import LinearRegression
import matplotlib.pyplot as plt

# Dados fictícios: Área da casa (em metros quadrados) e Preço de venda (em milhares de dólares)
area = np.array([50, 60, 70, 80, 90, 100]).reshape(-1, 1)  # Variável preditora
preco = np.array([150, 180, 210, 240, 270, 300])  # Variável resposta

# Criando o modelo de regressão linear
modelo = LinearRegression()
modelo.fit(area, preco)

# Fazendo previsões
previsoes = modelo.predict(area)

# Plotando os resultados
plt.scatter(area, preco, color='blue', label='Dados reais')
plt.plot(area, previsoes, color='red', label='Linha de regressão')
plt.xlabel('Área da casa (m²)')
plt.ylabel('Preço de venda (milhares de dólares)')
plt.title('Regressão Linear')
plt.legend()
plt.show()

# Coeficientes do modelo
print(f"Coeficiente (slope): {modelo.coef_[0]}")
print(f"Intercepto (intercept): {modelo.intercept_}")

```

Neste exemplo, `area` é a variável preditora e `preco` é a variável resposta. O modelo de regressão linear tenta encontrar a melhor linha que se ajusta aos dados para prever o preço de venda com base na área da casa.