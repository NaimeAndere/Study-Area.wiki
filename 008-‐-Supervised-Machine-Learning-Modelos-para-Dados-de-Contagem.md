# Supervised Machine Learning Modelos para Dados de Contagem


Modelos de **Machine Learning Supervisionado** para **dados de contagem** são aqueles usados para prever variáveis dependentes que representam contagens de eventos, como o número de compras, falhas de máquinas, ou visitas a uma página. Essas variáveis de contagem são inteiras não negativas e podem ter distribuições não normais, o que requer abordagens especiais. A seguir estão os principais modelos utilizados nesse contexto:

### 1. **Regressão de Poisson**

- Um dos modelos mais comuns para dados de contagem é a **regressão de Poisson**. Ele assume que a variável dependente "Y" segue uma distribuição de Poisson, com uma média (taxa esperada de eventos) que é modelada como uma função exponencial dos preditores "X":

"P(Y = y dado X) = (exp(-lambda) * lambda^y) / y!"

Onde "lambda" é igual a exp(X * beta), ou seja, a média é exponencialmente relacionada às variáveis preditoras X multiplicadas pelos coeficientes beta.

- **Limitações**: A regressão de Poisson assume que a média e a variância dos dados são iguais, o que pode não ser o caso. Isso pode levar a problemas de superdispersão, quando a variância é maior que a média.

### 2. **Regressão Binomial Negativa**

- Para lidar com a **superdispersão**, a **regressão binomial negativa** é usada. Esse modelo relaxa a suposição da igualdade entre a média e a variância, permitindo que a variância seja maior que a média.

A variância é modelada assim:

"Var(Y dado X) = media + alpha * media^2"

Onde "alpha" é um parâmetro adicional de dispersão que ajusta a relação entre a média e a variância.

- **Vantagens**: Mais flexível que a regressão de Poisson quando os dados apresentam superdispersão.

### 3. **Modelos Hurdle e Zero-Inflated**

- Para lidar com dados de contagem que têm uma grande quantidade de **zeros**, como a contagem de visitas de clientes que nunca retornam a uma loja, existem modelos que tratam separadamente o excesso de zeros:
    - **Hurdle Models**: Separam o processo em dois estágios: primeiro, modela-se a probabilidade de ter zero (ou não), e, em seguida, modela-se a contagem positiva usando Poisson ou binomial negativa.
    - **Zero-Inflated Models**: Modelam os zeros como provenientes de dois processos: um que gera sempre zeros (por exemplo, uma proporção fixa de usuários que nunca visitarão a loja) e outro que gera contagens (incluindo alguns zeros) a partir de uma distribuição de contagem.

### 4. **Machine Learning Supervisionado com Algoritmos Genéricos**

- **Árvores de Decisão**, **Random Forests**, e **Gradient Boosting** podem ser usados em dados de contagem. Nesses casos, os algoritmos funcionam da mesma forma que para variáveis contínuas ou categóricas, mas exigem alguma preparação dos dados (por exemplo, lidar com zeros ou dispersão excessiva).
- Esses modelos não assumem distribuições específicas para a variável de contagem, tornando-os mais flexíveis, embora possam perder interpretabilidade estatística.

### 5. **Modelos com Penalização (Lasso, Ridge)**

- Modelos como **Poisson com Lasso** ou **Binomial Negativa com Ridge** podem ser usados para selecionar características relevantes em grandes conjuntos de dados com muitas variáveis preditoras. A penalização ajuda a evitar o overfitting, especialmente com dados de alta dimensionalidade.

### Considerações Finais

- O modelo escolhido para dados de contagem depende das características dos dados. Se houver **superdispersão**, um modelo de binomial negativa pode ser mais apropriado do que a regressão de Poisson. Se houver **muitos zeros**, modelos como **Zero-Inflated Poisson** ou **Hurdle** podem ser preferíveis.
- Além disso, modelos genéricos de machine learning podem ser aplicados a dados de contagem, mas pode ser necessário ajustar a forma como os zeros e a dispersão são tratados.

Esses modelos supervisionados podem ser implementados usando bibliotecas como `scikit-learn`, `statsmodels` e `PyMC3` para realizar predições e inferências sobre dados de contagem.

---

Essa versão usa fórmulas em formato textual para que você possa copiar e colar em um bloco de notas sem perder o entendimento.

#  A DISTRIBUIÇÃO ZERO-INFLATED POISSON (ZIP) - PARTE CONCEITUAL
```python
# LAMBERT, D. Zero-inflated Poisson regression, with an application to defects
#in manufacturing. Technometrics, v. 34, n. 1, p. 1-14, 1992.

# Exemplo de uma função da distribuição ZI Poisson, com lambda=1 e plogit=0,7
def zip_lambda1_plogit07(m):
    lmbda = 1
    plogit = 0.7
    
    if m == 0:
        return (plogit) + ((1 - plogit) * exp(-lmbda))
    else:
        return (1 - plogit) * ((exp(-lmbda) * lmbda ** m) / factorial(m))
```

### Criando um DataFrame

```python
#Criando um dataframe ('df_zip') com m variando de 0 a 20

m = np.arange(0,21)

zip_lambda1_plogit07 = [zip_lambda1_plogit07(i) for i in m]

df_zip = pd.DataFrame({'m':m,
                       'zip_lambda1_plogit07':zip_lambda1_plogit07})
df_zip
```

```python
Out[51]: 
     m  zip_lambda1_plogit07
0    0          8.103638e-01
1    1          1.103638e-01
2    2          5.518192e-02
3    3          1.839397e-02
4    4          4.598493e-03
5    5          9.196986e-04
6    6          1.532831e-04
7    7          2.189759e-05
8    8          2.737198e-06
9    9          3.041331e-07
10  10          3.041331e-08
11  11          2.764847e-09
12  12          2.304039e-10
13  13          1.772338e-11
14  14          1.265955e-12
15  15          8.439703e-14
16  16          5.274814e-15
17  17          3.102832e-16
18  18          1.723796e-17
19  19          9.072608e-19
20  20          4.536304e-20
```

### Gráfico para comparar as distribuições Poisson, BNeg e ZIP

```python
Gráfico para comparar as distribuições Poisson, BNeg e ZIP

def smooth_line_plot(x,y):
    x_new = np.linspace(x.min(), x.max(),500)
    f = interp1d(x, y, kind='quadratic')
    y_smooth=f(x_new)
    return x_new, y_smooth

x_new, zip_lambda1_plogit07 = smooth_line_plot(df_zip.m,
                                               df_zip.zip_lambda1_plogit07)

plt.figure(figsize=(15,10))
plt.plot(x_new,lambda_1, linewidth=3, color='#404688FF')
plt.plot(x_new,lambda_2, linewidth=3, color='#2C728EFF')
plt.plot(x_new,lambda_4, linewidth=3, color='#20A486FF')
plt.plot(x_new,bneg_theta2_delta2, linewidth=3, color='#75D054FF')
plt.plot(x_new,bneg_theta3_delta1, linewidth=3, color='#C7E020FF')
plt.plot(x_new,bneg_theta3_delta05, linewidth=3, color='#FDE725FF')
plt.plot(x_new,zip_lambda1_plogit07, linewidth=7, color="#440154FF")
plt.xlabel('m', fontsize=20, style='italic')
plt.ylabel('Probabilidades', fontsize=20)
plt.xticks(fontsize=14)
plt.yticks(fontsize=14)
plt.legend([r'Poisson: $\lambda$ = 1',
            r'Poisson: $\lambda$ = 2',
            r'Poisson: $\lambda$ = 4',
            r'BNeg: $\theta$ = 2 e $\delta$ = 2',
            r'BNeg: $\theta$ = 3 e $\delta$ = 1',
            r'BNeg: $\theta$ = 3 e $\delta$ = 0.5',
            r'ZIP: $\lambda$ = 1 e plogit = 0.7'],
           fontsize=24)
plt.show
```

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/ed5c9723-2c6b-4e68-9eef-26f3e75b8625/c6ec3015-7e59-4928-993d-a48b39411ad2/image.png)

## ESTIMAÇÃO DO MODELO ZERO-INFLATED POISSON (ZIP)

```python
# Estimação do modelo ZIP pela função 'ZeroInflatedPoisson' do pacote
#'statsmodels.discrete.count_model'

# Definição da variável dependente (voltando ao dataset 'df_corruption')
y = df_corruption['violations']

# Definição das variáveis preditoras que entrarão no componente de contagem
x1 = df_corruption[['staff','post','corruption']]
X1 = sm.add_constant(x1)

# Dummização da variável 'post'
# Se estimarmos o modelo sem dummizar as variáveis categóricas, o modelo retorna
#um erro
X1 = pd.get_dummies(X1, columns=['post'], dtype=int, drop_first=True)

# Definição das variáveis preditoras que entrarão no componente logit (inflate)
x2 = df_corruption[['corruption']]
X2 = sm.add_constant(x2)

# O argumento 'exog_infl' corresponde às variáveis que entram no componente
#logit (inflate)
modelo_zip = sm.ZeroInflatedPoisson(y, X1, exog_infl=X2,
                                    inflation='logit').fit()

# Parâmetros do 'modelo_zip'
modelo_zip.summary()
```

```python

"""
                     ZeroInflatedPoisson Regression Results                    
===============================================================================
Dep. Variable:              violations   No. Observations:                  298
Model:             ZeroInflatedPoisson   Df Residuals:                      294
Method:                            MLE   Df Model:                            3
Date:                 Tue, 17 Sep 2024   Pseudo R-squ.:                  0.1975
Time:                         21:39:01   Log-Likelihood:                -1781.3
converged:                        True   LL-Null:                       -2219.8
Covariance Type:             nonrobust   LLR p-value:                8.828e-190
======================================================================================
                         coef    std err          z      P>|z|      [0.025      0.975]
--------------------------------------------------------------------------------------
inflate_const         -1.6116      0.240     -6.714      0.000      -2.082      -1.141
inflate_corruption    -0.9523      0.195     -4.875      0.000      -1.335      -0.569
const                  2.4889      0.032     78.990      0.000       2.427       2.551
staff                  0.0200      0.001     16.154      0.000       0.018       0.022
corruption             0.0937      0.030      3.127      0.002       0.035       0.152
post_yes              -4.2879      0.201    -21.291      0.000      -4.683      -3.893
======================================================================================
"""
```

### Teste de Vuong

```python
# VUONG, Q. H. Likelihood ratio tests for model selection and non-nested
#hypotheses. Econometrica, v. 57, n. 2, p. 307-333, 1989.

# Definição de função para elaboração do teste de Vuong
# Autores: Luiz Paulo Fávero e Helder Prado Santos

def vuong_test(m1, m2):

    from scipy.stats import norm    

    if m1.__class__.__name__ == "GLMResultsWrapper":
        
        glm_family = modelo_poisson.model.family

        X = pd.DataFrame(data=m1.model.exog, columns=m1.model.exog_names)
        y = pd.Series(m1.model.endog, name=m1.model.endog_names)

        if glm_family.__class__.__name__ == "Poisson":
            m1 = Poisson(endog=y, exog=X).fit()
            
        if glm_family.__class__.__name__ == "NegativeBinomial":
            m1 = NegativeBinomial(endog=y, exog=X, loglike_method='nb2').fit()

    supported_models = [ZeroInflatedPoisson,ZeroInflatedNegativeBinomialP,Poisson,NegativeBinomial]
    
    if type(m1.model) not in supported_models:
        raise ValueError(f"Model type not supported for first parameter. List of supported models: (ZeroInflatedPoisson, ZeroInflatedNegativeBinomialP, Poisson, NegativeBinomial) from statsmodels discrete collection.")
        
    if type(m2.model) not in supported_models:
        raise ValueError(f"Model type not supported for second parameter. List of supported models: (ZeroInflatedPoisson, ZeroInflatedNegativeBinomialP, Poisson, NegativeBinomial) from statsmodels discrete collection.")
    
    # Extração das variáveis dependentes dos modelos
    m1_y = m1.model.endog
    m2_y = m2.model.endog

    m1_n = len(m1_y)
    m2_n = len(m2_y)

    if m1_n == 0 or m2_n == 0:
        raise ValueError("Could not extract dependent variables from models.")

    if m1_n != m2_n:
        raise ValueError("Models appear to have different numbers of observations.\n"
                         f"Model 1 has {m1_n} observations.\n"
                         f"Model 2 has {m2_n} observations.")

    if np.any(m1_y != m2_y):
        raise ValueError("Models appear to have different values on dependent variables.")
        
    m1_linpred = pd.DataFrame(m1.predict(which="prob"))
    m2_linpred = pd.DataFrame(m2.predict(which="prob"))        

    m1_probs = np.repeat(np.nan, m1_n)
    m2_probs = np.repeat(np.nan, m2_n)

    which_col_m1 = [list(m1_linpred.columns).index(x) if x in list(m1_linpred.columns) else None for x in m1_y]    
    which_col_m2 = [list(m2_linpred.columns).index(x) if x in list(m2_linpred.columns) else None for x in m2_y]

    for i, v in enumerate(m1_probs):
        m1_probs[i] = m1_linpred.iloc[i, which_col_m1[i]]

    for i, v in enumerate(m2_probs):
        m2_probs[i] = m2_linpred.iloc[i, which_col_m2[i]]

    lm1p = np.log(m1_probs)
    lm2p = np.log(m2_probs)

    m = lm1p - lm2p

    v = np.sum(m) / (np.std(m) * np.sqrt(len(m)))

    pval = 1 - norm.cdf(v) if v > 0 else norm.cdf(v)

    print("Vuong Non-Nested Hypothesis Test-Statistic (Raw):")
    print(f"Vuong z-statistic: {round(v, 3)}")
    print(f"p-value: {pval:.3f}")
    print("")
    print("==================Result======================== \n")
    if pval <= 0.05:
        print("H1: Indicates inflation of zeros at 95% confidence level")
    else:
        print("H0: Indicates no inflation of zeros at 95% confidence level")
```

### Chamando o teste

```python
# In[35]: Teste de Vuong propriamente dito para verificação de existência de
#inflação de zeros no modelo ZIP, em comparação com o modelo Poisson

vuong_test(modelo_poisson, modelo_zip)

# Ocorrência de inflação de zeros!
```

```python
Optimization terminated successfully.
         Current function value: 6.952328
         Iterations 9
Vuong Non-Nested Hypothesis Test-Statistic (Raw):
Vuong z-statistic: -2.993
p-value: 0.001

==================Result======================== 

H1: Indicates inflation of zeros at 95% confidence level
```

### Comparando os modelos Poisson e ZIP

```python
summary_col([modelo_poisson, modelo_zip], 
            model_names=["Poisson","ZIP"],
            stars=True,
            info_dict = {
                'N':lambda x: "{0:d}".format(int(x.nobs)),
                'Log-lik':lambda x: "{:.2f}".format(x.llf)
                })
```

```python
========================================
                    Poisson      ZIP    
----------------------------------------
Intercept          2.2127***            
                   (0.0311)             
const                         2.4889*** 
                              (0.0315)  
corruption         0.3418***  0.0937*** 
                   (0.0275)   (0.0300)  
inflate_const                 -1.6116***
                              (0.2401)  
inflate_corruption            -0.9523***
                              (0.1954)  
post[T.yes]        -4.2968***           
                   (0.1974)             
post_yes                      -4.2879***
                              (0.2014)  
staff              0.0219***  0.0200*** 
                   (0.0012)   (0.0012)  
Log-lik            -2071.79   -1781.31  
N                  298        298       
========================================
Standard errors in parentheses.
* p<.1, ** p<.05, ***p<.01
"""
```

### Definição da função para realização do teste de razão de verossimilhança

```python
# Definição da função 'lrtest'

def lrtest(modelos):
    modelo_1 = modelos[0]
    llk_1 = modelo_1.llnull
    llk_2 = modelo_1.llf
    
    if len(modelos)>1:
        llk_1 = modelo_1.llf
        llk_2 = modelos[1].llf
    LR_statistic = -2*(llk_1-llk_2)
    p_val = stats.chi2.sf(LR_statistic, 2) # 2 graus de liberdade
    
    print("Likelihood Ratio Test:")
    print(f"-2.(LL0-LLm): {round(LR_statistic, 2)}")
    print(f"p-value: {p_val:.3f}")
    print("")
    print("==================Result======================== \n")
    if p_val <= 0.05:
        print("H1: Different models, favoring the one with the highest Log-Likelihood")
    else:
        print("H0: Models with log-likelihoods that are not statistically different at 95% confidence level")

```

### Teste de razão de verossimilhança

```python
# In[38]: Teste de de razão de verossimilhança para comparar as estimações dos
#'modelo_poisson' e 'modelo_zip'

lrtest([modelo_poisson, modelo_zip])
```

```python

Likelihood Ratio Test:
-2.(LL0-LLm): 580.97
p-value: 0.000

==================Result======================== 

H1: Different models, favoring the one with the highest Log-Likelihood
```

### Gráfico para a comparação dos LogLiks dos modelos Poisson, binomial negativo e ZIP

```python
# Definição do dataframe com os modelos e respectivos LogLiks
df_llf = pd.DataFrame({'modelo':['Poisson','ZIP','BNeg'],
                      'loglik':[modelo_poisson.llf,
                                modelo_zip.llf,
                                modelo_bneg.llf]})
df_llf

# Plotagem propriamente dita
fig, ax = plt.subplots(figsize=(15,10))

c = ['indigo', 'deeppink', 'darkgoldenrod']

ax1 = ax.barh(df_llf.modelo,df_llf.loglik, color = c)
ax.bar_label(ax1, label_type='center', color='white', fontsize=30)
ax.set_ylabel("Modelo Proposto", fontsize=20)
ax.set_xlabel("LogLik", fontsize=20)
ax.tick_params(axis='y', labelsize=20)
ax.tick_params(axis='x', labelsize=20)
plt.show()
```

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/ed5c9723-2c6b-4e68-9eef-26f3e75b8625/4b3e3af0-4164-4917-a72f-a25189bccf2f/image.png)

# REGRESSÃO PARA DADOS DE CONTAGEM

### Instalação dos Pacotes

```python
# In[0.1]: Instalação dos pacotes

!pip install pandas
!pip install numpy
!pip install -U seaborn
!pip install matplotlib
!pip install plotly
!pip install scipy
!pip install statsmodels
!pip install scikit-learn
!pip install statstests
```

### Importação dos Pacotes

```python
import pandas as pd # manipulação de dados em formato de dataframe
import numpy as np # operações matemáticas
import seaborn as sns # visualização gráfica
import matplotlib.pyplot as plt # visualização gráfica
from math import exp, factorial # funções matemáticas 'exp' e 'factorial'
import statsmodels.api as sm # estimação de modelos
import statsmodels.formula.api as smf # estimação de modelos de contagem
from statsmodels.discrete.count_model import ZeroInflatedNegativeBinomialP,ZeroInflatedPoisson
# pacote acima para a estimação dos modelos ZINB e ZIP, respectivamente
from statsmodels.discrete.discrete_model import NegativeBinomial, Poisson
# pacote anterior para a realização do teste de Vuong
from scipy import stats # estatística chi2
from statsmodels.iolib.summary2 import summary_col # comparação entre modelos

import warnings
warnings.filterwarnings('ignore')
```

### Distribuição de Poisson

```python
#Estabelecendo uma função da distribuição Poisson para determinados valores
#de lambda
def poisson_lambda(lmbda,m):
    return (exp(-lmbda) * lmbda ** m) / factorial(m)
```

### Plotagem da função definida

```python
m = np.arange(0,21)

lmbda_1 = []
lmbda_2 = []
lmbda_4 = []

for item in m:
    # Estabelecendo a distribuição com lambda = 1
    lmbda_1.append(poisson_lambda(1,item))
    # Estabelecendo a distribuição com lambda = 2
    lmbda_2.append(poisson_lambda(2,item))
    # Estabelecendo a distribuição com lambda = 4
    lmbda_4.append(poisson_lambda(4,item))

# Criando um dataframe com m variando de 0 a 20 e diferentes valores de lambda
df_lambda = pd.DataFrame({'m':m,
                          'lambda_1':lmbda_1,
                          'lambda_2':lmbda_2,
                          'lambda_4':lmbda_4})
df_lambda
```

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/ed5c9723-2c6b-4e68-9eef-26f3e75b8625/619e9e57-c1da-444c-96eb-d8e7c8067795/image.png)

### Plotagem propriamente dita

```python
from scipy.interpolate import interp1d

def smooth_line_plot(x,y):
    x_new = np.linspace(x.min(), x.max(),500)
    f = interp1d(x, y, kind='quadratic')
    y_smooth=f(x_new)
    return x_new, y_smooth

x_new, lambda_1 = smooth_line_plot(df_lambda.m, df_lambda.lambda_1)
x_new, lambda_2 = smooth_line_plot(df_lambda.m, df_lambda.lambda_2)
x_new, lambda_4 = smooth_line_plot(df_lambda.m, df_lambda.lambda_4)

plt.figure(figsize=(15,10))
plt.plot(x_new, lambda_1, linewidth=5, color='#440154FF')
plt.plot(x_new, lambda_2, linewidth=5, color='#22A884FF')
plt.plot(x_new, lambda_4, linewidth=5, color='#FDE725FF')
plt.xlabel('m', fontsize=20, style='italic')
plt.ylabel('Probabilidades', fontsize=20)
plt.xticks(fontsize=14)
plt.yticks(fontsize=14)
plt.legend([r'$\lambda$ = 1',r'$\lambda$ = 2',r'$\lambda$ = 4'], fontsize=24)
plt.show
```

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/ed5c9723-2c6b-4e68-9eef-26f3e75b8625/1f7fd7e9-86a9-4509-b23d-91fc9ac3b3c7/image.png)

### Carregar dados

```python
# Fisman, R.; Miguel, E. Corruption, Norms, and Legal Enforcement: Evidence
#from Diplomatic Parking Tickets.
# Journal of Political Economy, v. 15, n. 6, p. 1020-1048, 2007.
# https://www.journals.uchicago.edu/doi/abs/10.1086/527495

df_corruption = pd.read_csv('[corruption.csv](https://prod-files-secure.s3.us-west-2.amazonaws.com/ed5c9723-2c6b-4e68-9eef-26f3e75b8625/cbd6b587-3707-45cf-a76b-113e019550d1/corruption.csv)', delimiter=',')
df_corruption

# Características das variáveis do dataset
df_corruption.info()

# Estatísticas univariadas
df_corruption.describe()
```

[corruption.csv](https://prod-files-secure.s3.us-west-2.amazonaws.com/ed5c9723-2c6b-4e68-9eef-26f3e75b8625/cbd6b587-3707-45cf-a76b-113e019550d1/corruption.csv)

### Analise dos dados

```python
Tabela de frequências da variável dependente 'violations'
# Função 'values_counts' do pacote 'pandas', sem e com o argumento
#'normalize=True', para gerar as contagens e os percentuais, respectivamente

contagem = df_corruption['violations'].value_counts(dropna=False)
percent = (df_corruption['violations'].value_counts(dropna=False, normalize=True)*100).round(2)
table = pd.concat([contagem, percent], axis=1, keys=['contagem', '%'], sort=True)
table
```

### Visualização da tabela de frequências da variável dependente 'violations’

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/ed5c9723-2c6b-4e68-9eef-26f3e75b8625/f980ca41-638a-40d8-85bb-bba1bba01705/image.png)

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/ed5c9723-2c6b-4e68-9eef-26f3e75b8625/a117730e-d640-4f5c-be21-2a3773eee380/image.png)

### Histograma da variável dependente 'violations’

```python
with sns.axes_style("whitegrid"):
    plt.figure(figsize=(15,10))
    sns.histplot(data=df_corruption, x='violations', bins=20,
                 color='dodgerblue', edgecolor='white', kde=False)
    plt.xlabel('Quantidade de Violações de Trânsito', fontsize=20)
    plt.ylabel('Contagem', fontsize=20)
    plt.xticks(fontsize=14)
    plt.yticks(fontsize=14)
    plt.show()
```

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/ed5c9723-2c6b-4e68-9eef-26f3e75b8625/f7696a2d-923b-40a4-805c-462854230328/image.png)

### Diagnóstico preliminar para observação de eventual igualdade entre a média e a variância da variável dependente 'violations'

```python
pd.DataFrame({'Média':[df_corruption.violations.mean()],
              'Variância':[df_corruption.violations.var()]})
```

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/ed5c9723-2c6b-4e68-9eef-26f3e75b8625/da58434d-b04b-405e-a153-351615f2b376/image.png)

### Comportamento das variáveis 'corruption' e 'violations' antes e depois do início da vigência da lei

```python
fig, axs = plt.subplots(ncols=2, figsize=(20,10), sharey=True)

fig.suptitle('Diferença entre as violações de trânsito em NY antes e depois da vigência da lei',
             fontsize=22)

post = ['no', 'yes']

def label_point(x, y, val, ax):
    a = pd.concat({'x': x, 'y': y, 'val': val}, axis=1)
    for i, point in a.iterrows():
        ax.text(point['x']+.02, point['y']+.1, str(point['val']))

for i, v in enumerate(post):
    df = df_corruption[df_corruption.post==v]
    df['violations'] = np.log(df.violations)
    df.loc[df['violations'] == np.inf, 'violations'] = 0
    df.loc[df['violations'] == -np.inf, 'violations'] = 0
    sns.regplot(data=df, x='corruption', y='violations',
                order=3, ax=axs[i], ci=False,
                line_kws={'color':'darkorchid', 'linewidth': 3,
                          'label':'Fitted Values'},
                scatter_kws={'color':'orange'})
    axs[i].set_title(v, fontsize=20)
    axs[i].set_ylabel("Violações de Trânsito em NY (log)", fontsize=20)
    axs[i].set_xlabel("Índice de Corrupção dos Países", fontsize=20)
    label_point(df.corruption, df.violations, df.code, axs[i])

for ax in axs:
    ax.tick_params(axis='both', which='major', labelsize=17)
    
axs[0].legend(loc='upper left', fontsize=15)

plt.show()
```

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/ed5c9723-2c6b-4e68-9eef-26f3e75b8625/b08b2a7d-533e-4026-bcc8-ff743ff3955f/image.png)

### Estimação do modelo Poisson

```python
# O argumento 'family=sm.families.Poisson()' da função 'smf.glm' define a
#estimação de um modelo Poisson

modelo_poisson = smf.glm(formula='violations ~ staff + post + corruption',
                         data=df_corruption,
                         family=sm.families.Poisson()).fit()

# Parâmetros do 'modelo_poisson'
modelo_poisson.summary()
```

```python
"""
                 Generalized Linear Model Regression Results                  
==============================================================================
Dep. Variable:             violations   No. Observations:                  298
Model:                            GLM   Df Residuals:                      294
Model Family:                 Poisson   Df Model:                            3
Link Function:                    Log   Scale:                          1.0000
Method:                          IRLS   Log-Likelihood:                -2071.8
Date:                Tue, 17 Sep 2024   Deviance:                       3644.0
Time:                        20:15:43   Pearson chi2:                 6.77e+03
No. Iterations:                     7   Pseudo R-squ. (CS):             0.9999
Covariance Type:            nonrobust                                         
===============================================================================
                  coef    std err          z      P>|z|      [0.025      0.975]
-------------------------------------------------------------------------------
Intercept       2.2127      0.031     71.134      0.000       2.152       2.274
post[T.yes]    -4.2968      0.197    -21.762      0.000      -4.684      -3.910
staff           0.0219      0.001     17.807      0.000       0.019       0.024
corruption      0.3418      0.027     12.430      0.000       0.288       0.396
===============================================================================
"""
```

### Outro modo mais completo de apresentar os outputs do modelo, pela função 'summary_col’

```python
summary_col([modelo_poisson],
            model_names=["MODELO"],
            stars=True,
            info_dict = {
                'N':lambda x: "{0:d}".format(int(x.nobs)),
                'Log-lik':lambda x: "{:.2f}".format(x.llf)
        })

```

```python
"""

======================
              MODELO  
----------------------
Intercept   2.2127*** 
            (0.0311)  
post[T.yes] -4.2968***
            (0.1974)  
staff       0.0219*** 
            (0.0012)  
corruption  0.3418*** 
            (0.0275)  
N           298       
Log-lik     -2071.79  
======================
Standard errors in
parentheses.
* p<.1, ** p<.05,
***p<.01
"""
```

> Todas as variáveis preditoras se mostraram estatisticamente diferentes de zero, considerando-se um nível de significância de 5%, ceteris paribus. Porém, já se pode afirmar que a estimação Poisson é a mais adequada?
> 
> 
> 
> TESTE DE SUPERDISPERSÃO DE CAMERON E TRIVEDI (1990)
> 
> CAMERON, A. C.; TRIVEDI, P. K. Regression-based tests for overdispersion in the Poisson model. Journal of Econometrics, v. 46, n. 3, p. 347-364, 1990.
> 
> 1º Passo: estimar um modelo Poisson;
> 
> 2º Passo: criar uma nova variável (Y*) utilizando os fitted values do modelo Poisson estimado anteriormente;
> 
> 3º Passo: estimar um modelo auxiliar OLS, com a variável Y* como variável
> 
> dependente, os fitted values do modelo Poisson como única variável preditora e
> 
> sem o intercepto;
> 
> 4º Passo: Observar a significância do parâmetro beta.
> 

```python
# Adicionando os fitted values do modelo Poisson ('lambda_poisson') ao dataframe
df_corruption['lambda_poisson'] = modelo_poisson.fittedvalues
df_corruption

# Criando a nova variável Y* ('ystar')
df_corruption['ystar'] = (((df_corruption['violations']
                            -df_corruption['lambda_poisson'])**2)
                          -df_corruption['violations'])/df_corruption['lambda_poisson']
df_corruption

# Estimando o modelo auxiliar OLS, sem o intercepto
modelo_auxiliar = sm.OLS.from_formula('ystar ~ 0 + lambda_poisson',
                                      df_corruption).fit()

# Parâmetros do 'modelo_auxiliar'
modelo_auxiliar.summary()
```

```python
"""
                                 OLS Regression Results                                
=======================================================================================
Dep. Variable:                  ystar   R-squared (uncentered):                   0.025
Model:                            OLS   Adj. R-squared (uncentered):              0.022
Method:                 Least Squares   F-statistic:                              7.584
Date:                Tue, 17 Sep 2024   Prob (F-statistic):                     0.00625
Time:                        20:19:19   Log-Likelihood:                         -1952.9
No. Observations:                 298   AIC:                                      3908.
Df Residuals:                     297   BIC:                                      3911.
Df Model:                           1                                                  
Covariance Type:            nonrobust                                                  
==================================================================================
                     coef    std err          t      P>|t|      [0.025      0.975]
----------------------------------------------------------------------------------
lambda_poisson     2.6525      0.963      2.754      0.006       0.757       4.548
==============================================================================
Omnibus:                      607.263   Durbin-Watson:                   2.001
Prob(Omnibus):                  0.000   Jarque-Bera (JB):           446004.649
Skew:                          13.265   Prob(JB):                         0.00
Kurtosis:                     190.659   Cond. No.                         1.00
==============================================================================

Notes:
[1] R² is computed without centering (uncentered) since the model does not contain a constant.
[2] Standard Errors assume that the covariance matrix of the errors is correctly specified.
"""
```

> Caso o p-value do parâmetro de lambda_poisson seja maior que 0.05, verifica-se a existência de equidispersão nos dados.
> 
> 
> Caso contrário, diagnostica-se a existência de superdispersão nos dados, fato que favorecerá a estimação de um modelo binomial negativo, como ocorre nesse caso.
> 

### Função 'overdisp’

```python
# Uma abordagem mais direta para a detecção da superdispersão pelo Teste de
#Cameron e Trivedi (1990) é por meio da utilização da função 'overdisp' do
#pacote 'statstests.tests'

# Instalação e carregamento da função 'overdisp' do pacote 'statstests.tests'
# Autores do pacote: Luiz Paulo Fávero e Helder Prado Santos
# https://stats-tests.github.io/statstests/

from statstests.tests import overdisp

# Elaboração direta do teste de superdispersão
overdisp(modelo_poisson, df_corruption)
```

```python
Estimating model...: 
 GLM
                        Results: Ordinary least squares
===============================================================================
Model:                  OLS              Adj. R-squared (uncentered): 0.022    
Dependent Variable:     ystar            AIC:                         3907.7809
Date:                   2024-09-17 20:24 BIC:                         3911.4780
No. Observations:       298              Log-Likelihood:              -1952.9  
Df Model:               1                F-statistic:                 7.584    
Df Residuals:           297              Prob (F-statistic):          0.00625  
R-squared (uncentered): 0.025            Scale:                       28915.   
-------------------------------------------------------------------------------------
            Coef.        Std.Err.         t          P>|t|        [0.025       0.975]
-------------------------------------------------------------------------------------
lmbda       2.6525         0.9632       2.7538       0.0063       0.7569       4.5480
-------------------------------------------------------------------------------
Omnibus:                 607.263          Durbin-Watson:             2.001     
Prob(Omnibus):           0.000            Jarque-Bera (JB):          446004.649
Skew:                    13.265           Prob(JB):                  0.000     
Kurtosis:                190.659          Condition No.:             1         
===============================================================================
Notes:
[1] R² is computed without centering (uncentered) since the
model does not contain a constant.
[2] Standard Errors assume that the covariance matrix of the errors is
correctly specified. 

==================Result======================== 

p-value: 0.00625298535242628 

Indicates overdispersion at 95% confidence level
```

### Teste prático do modelo

```python
 Apenas para fins didáticos, caso considerássemos a estimação Poisson
#como a mais adequada, qual seria a quantidade média esperada de violações
#de trânsito para um país cujo corpo diplomático fosse composto por 23 membros,
#considerando o período anterior à vigência da lei e cujo índice de corrupção
#seja igual a 0.5?

modelo_poisson.predict(pd.DataFrame({'staff':[23],
                                     'post':['no'],
                                     'corruption':[0.5]}))

```

```python
Out[17]: 
0    17.93284
dtype: float64
```

```python
# Qual seria a quantidade média esperada de violações de trânsito para o mesmo
#país, porém agora considerando a vigência da lei?

modelo_poisson.predict(pd.DataFrame({'staff':[23],
                                     'post':['yes'],
                                     'corruption':[0.5]}))
```

```python
Out[18]: 
0    0.244112
dtype: float64
```

# DISTRIBUIÇÃO BINOMIAL NEGATIVA

> Estabelecendo uma função da distribuição binomial negativa para determinados valores de theta e delta 
**theta:** parâmetro de forma da distribuição Poisson-Gama (binomial negativa)
> 
> 
> **delta:** parâmetro de taxa de decaimento da distribuição Poisson-Gama
> 

```python
def bneg(theta, delta, m):
    return ((delta ** theta) * (m ** (theta - 1)) * (exp(-m * delta))) / factorial(theta - 1)
```

### Plotagem das funções estabelecidas para diferentes valores de theta e delta (Binomial Negativa 1)

```python
m = np.arange(1,21)

bneg_theta2_delta2 = []
bneg_theta3_delta1 = []
bneg_theta3_delta05 = []

for item in m:
    # Estabelecendo a distribuição binomial negativa com theta=2 e delta=2
    bneg_theta2_delta2.append(bneg(2,2,item))
    # Estabelecendo a distribuição binomial negativa com theta=3 e delta=1
    bneg_theta3_delta1.append(bneg(3,1,item))
    # Estabelecendo a distribuição binomial negativa com theta=3 e delta=0.5
    bneg_theta3_delta05.append(bneg(3,0.5,item))
   
# Criando um dataframe com m variando de 1 a 20 e diferentes valores de
#theta e delta
df_bneg = pd.DataFrame({'m':m,
                        'bneg_theta2_delta2':bneg_theta2_delta2,
                        'bneg_theta3_delta1':bneg_theta3_delta1,
                        'bneg_theta3_delta05':bneg_theta3_delta05})

df_bneg
```

```python
Out[20]: 
     m  bneg_theta2_delta2  bneg_theta3_delta1  bneg_theta3_delta05
0    1        5.413411e-01        1.839397e-01             0.037908
1    2        1.465251e-01        2.706706e-01             0.091970
2    3        2.974503e-02        2.240418e-01             0.125511
3    4        5.367402e-03        1.465251e-01             0.135335
4    5        9.079986e-04        8.422434e-02             0.128258
5    6        1.474611e-04        4.461754e-02             0.112021
6    7        2.328280e-05        2.234111e-02             0.092479
7    8        3.601126e-06        1.073480e-02             0.073263
8    9        5.482793e-07        4.998097e-03             0.056239
9   10        8.244614e-08        2.269996e-03             0.042112
10  11        1.227366e-08        1.010453e-03             0.030906
11  12        1.812065e-09        4.423833e-04             0.022309
12  13        2.656726e-10        1.909978e-04             0.015880
13  14        3.872064e-11        8.148981e-05             0.011171
14  15        5.614574e-12        3.441401e-05             0.007778
15  16        8.105066e-13        1.440450e-05             0.005367
16  17        1.165458e-13        5.982210e-06             0.003675
17  18        1.670056e-14        2.467257e-06             0.002499
18  19        2.385741e-15        1.011305e-06             0.001689
19  20        3.398683e-16        4.122307e-07             0.001135
```

### Plotagem propriamente dita (Binomial Negativa 2)

```python
def smooth_line_plot(x,y):
    x_new = np.linspace(x.min(), x.max(),500)
    f = interp1d(x, y, kind='quadratic')
    y_smooth=f(x_new)
    return x_new, y_smooth

x_new, bneg_theta2_delta2 = smooth_line_plot(df_bneg.m,
                                             df_bneg.bneg_theta2_delta2)
x_new, bneg_theta3_delta1 = smooth_line_plot(df_bneg.m,
                                             df_bneg.bneg_theta3_delta1)
x_new, bneg_theta3_delta05 = smooth_line_plot(df_bneg.m,
                                              df_bneg.bneg_theta3_delta05)

plt.figure(figsize=(15,10))
plt.plot(x_new,bneg_theta2_delta2, linewidth=5, color='#440154FF')
plt.plot(x_new,bneg_theta3_delta1, linewidth=5, color='#22A884FF')
plt.plot(x_new,bneg_theta3_delta05, linewidth=5, color='#FDE725FF')
plt.xlabel('m', fontsize=20, style='italic')
plt.ylabel('Probabilidades', fontsize=20)
plt.xticks(fontsize=14)
plt.yticks(fontsize=14)
plt.legend([r'$\theta$ = 2 e $\delta$ = 2',
            r'$\theta$ = 3 e $\delta$ = 1',
            r'$\theta$ = 3 e $\delta$ = 0.5'],
           fontsize=24)
plt.show
```

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/ed5c9723-2c6b-4e68-9eef-26f3e75b8625/6e4d4094-13b0-4c98-b97b-9e8a9e517d91/image.png)

### Estimação do modelo binomial negativo do tipo NB2

> O argumento 'family=sm.families.NegativeBinomial(alpha=2.0963)' da função 'smf.glm' define a estimação de um modelo binomial negativo do tipo NB2 com valor de 'fi' ('alpha' no Python) igual a 2.0963 (valor proveniente da estimação realizada por meio do Solver do Excel). Lembramos que 'fi' é o inverso do parâmetro de forma 'theta' da distribuição Poisson-Gama.
> 

```python
modelo_bneg = smf.glm(formula='violations ~ staff + post + corruption',
                      data=df_corruption,
                      family=sm.families.NegativeBinomial(alpha=2.0963)).fit()

# Parâmetros do 'modelo_bneg'
modelo_bneg.summary()
```

```python
"""
                 Generalized Linear Model Regression Results                  
==============================================================================
Dep. Variable:             violations   No. Observations:                  298
Model:                            GLM   Df Residuals:                      294
Model Family:        NegativeBinomial   Df Model:                            3
Link Function:                    Log   Scale:                          1.0000
Method:                          IRLS   Log-Likelihood:                -567.40
Date:                Tue, 17 Sep 2024   Deviance:                       239.13
Time:                        20:38:01   Pearson chi2:                     466.
No. Iterations:                    18   Pseudo R-squ. (CS):             0.6714
Covariance Type:            nonrobust                                         
===============================================================================
                  coef    std err          z      P>|z|      [0.025      0.975]
-------------------------------------------------------------------------------
Intercept       1.9469      0.162     12.050      0.000       1.630       2.264
post[T.yes]    -4.2746      0.266    -16.071      0.000      -4.796      -3.753
staff           0.0400      0.009      4.497      0.000       0.023       0.057
corruption      0.4527      0.115      3.950      0.000       0.228       0.677
===============================================================================
"""
```

### Construção de uma função para a definição do 'fi' ótimo (argumento 'alpha') que gera a maximização do valor de Log-Likelihood

```python
# Tempo aproximado de estimação desta célula: 1 min 40 seg

from tqdm import tqdm # para mostrar o progresso do loop

n_samples = 10000
alphas = np.linspace(0, 10, n_samples)
llf = np.full(n_samples, fill_value=np.nan)

for i, alpha in tqdm(enumerate(alphas), total=n_samples, desc='Estimating'):
    try:
        model = smf.glm(formula='violations ~ staff + post + corruption',
                        data=df_corruption,
                        family=sm.families.NegativeBinomial(alpha=alpha)).fit()
    except:
        continue
    llf[i] = model.llf

fi_ótimo = alphas[np.nanargmax(llf)].round(4)
fi_ótimo
```

```python
Estimating: 100%|██████████| 10000/10000 [01:43<00:00, 96.28it/s]
Out[23]: 2.0962
```

### Plotagem dos resultados (Log-likelihood x fi)

```python
plt.figure(figsize=(12, 8))
with plt.style.context('seaborn-v0_8-whitegrid'):
    plt.plot(alphas, llf, label='Log-Likelihood', color='darkorchid', linewidth = 4)
    plt.axvline(x=fi_ótimo, color='darkorange', linewidth = 4, linestyle='dashed',
            label=f'$\phi$ ótimo: {round(fi_ótimo, 4)}')
plt.xlabel('alpha', fontsize=20, style='italic')
plt.ylabel('Log-Likelihood', fontsize=20)
plt.xticks(fontsize=15)
plt.yticks(fontsize=15)
plt.legend(loc='lower right', fontsize=17)
plt.show()
```

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/ed5c9723-2c6b-4e68-9eef-26f3e75b8625/d6d185b8-d4c3-443c-95e3-2e0157a39d16/image.png)

### Reestimação do modelo binomial negativo com o parâmetro 'fi_ótimo’

```python
modelo_bneg = smf.glm(formula='violations ~ staff + post + corruption',
                      data=df_corruption,
                      family=sm.families.NegativeBinomial(alpha=fi_ótimo)).fit()

# Parâmetros do 'modelo_bneg'
modelo_bneg.summary()
```

```python
"""
                 Generalized Linear Model Regression Results                  
==============================================================================
Dep. Variable:             violations   No. Observations:                  298
Model:                            GLM   Df Residuals:                      294
Model Family:        NegativeBinomial   Df Model:                            3
Link Function:                    Log   Scale:                          1.0000
Method:                          IRLS   Log-Likelihood:                -567.40
Date:                Tue, 17 Sep 2024   Deviance:                       239.14
Time:                        20:42:58   Pearson chi2:                     466.
No. Iterations:                    18   Pseudo R-squ. (CS):             0.6714
Covariance Type:            nonrobust                                         
===============================================================================
                  coef    std err          z      P>|z|      [0.025      0.975]
-------------------------------------------------------------------------------
Intercept       1.9469      0.162     12.050      0.000       1.630       2.264
post[T.yes]    -4.2746      0.266    -16.071      0.000      -4.796      -3.753
staff           0.0400      0.009      4.497      0.000       0.023       0.057
corruption      0.4527      0.115      3.950      0.000       0.228       0.677
===============================================================================
"""
```

## Comparando os modelos Poisson e binomial negativo

```python
"""

=================================
             Poisson      BNeg   
---------------------------------
Intercept   2.2127***  1.9469*** 
            (0.0311)   (0.1616)  
corruption  0.3418***  0.4527*** 
            (0.0275)   (0.1146)  
post[T.yes] -4.2968*** -4.2746***
            (0.1974)   (0.2660)  
staff       0.0219***  0.0400*** 
            (0.0012)   (0.0089)  
Log-lik     -2071.79   -567.40   
N           298        298       
=================================
Standard errors in parentheses.
* p<.1, ** p<.05, ***p<.01
"""
```

### Definição da função para realização do teste de razão de verossimilhança

```python
# Definição da função 'lrtest'

def lrtest(modelos):
    modelo_1 = modelos[0]
    llk_1 = modelo_1.llnull
    llk_2 = modelo_1.llf
    
    if len(modelos)>1:
        llk_1 = modelo_1.llf
        llk_2 = modelos[1].llf
    LR_statistic = -2*(llk_1-llk_2)
    p_val = stats.chi2.sf(LR_statistic, 1) # 1 grau de liberdade
    
    print("Likelihood Ratio Test:")
    print(f"-2.(LL0-LLm): {round(LR_statistic, 2)}")
    print(f"p-value: {p_val:.3f}")
    print("")
    print("==================Result======================== \n")
    if p_val <= 0.05:
        print("H1: Different models, favoring the one with the highest Log-Likelihood")
    else:
        print("H0: Models with log-likelihoods that are not statistically different at 95% confidence level")
```

### Teste de de razão de verossimilhança para comparar as estimações dos 'modelo_poisson' e 'modelo_bneg'

```python
lrtest([modelo_poisson, modelo_bneg])
```

```python
Likelihood Ratio Test:
-2.(LL0-LLm): 3008.79
p-value: 0.000

==================Result======================== 

H1: Different models, favoring the one with the highest Log-Likelihood
```

### Gráfico para a comparação dos LogLiks dos modelos Poisson e binomial negativo

```python
# Definição do dataframe com os modelos e respectivos LogLiks
df_llf = pd.DataFrame({'modelo':['Poisson','BNeg'],
                      'loglik':[modelo_poisson.llf, modelo_bneg.llf]})
df_llf

# Plotagem propriamente dita
fig, ax = plt.subplots(figsize=(15,10))

c = ['indigo', 'darkgoldenrod']

ax1 = ax.barh(df_llf.modelo,df_llf.loglik, color = c)
ax.bar_label(ax1, label_type='center', color='white', fontsize=30)
ax.set_ylabel("Modelo Proposto", fontsize=20)
ax.set_xlabel("LogLik", fontsize=20)
ax.tick_params(axis='y', labelsize=20)
ax.tick_params(axis='x', labelsize=20)
plt.show()
```

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/ed5c9723-2c6b-4e68-9eef-26f3e75b8625/73ce4bd7-f1a6-44f7-9edd-c79d5e09750c/image.png)

### Gráfico para a comparação dos LogLiks dos modelos Poisson e binomial negativo, com JPG para fins didáticos

```python

import urllib.request
from PIL import Image

# Define a URL da imagem
url = "https://i.pinimg.com/474x/80/9b/40/809b40f1c99aec99cccbb53d0dc587c5.jpg"

# Carrega a imagem da URL
imagem = Image.open(urllib.request.urlopen(url))

# Define as dimensões e a posição desejada da imagem
nova_largura = 2000  # Largura da imagem redimensionada
nova_altura = 2000   # Altura da imagem redimensionada
posicao_x = 4500       # Posição horizontal da imagem
posicao_y = 3600       # Posição vertical da imagem

# Redimensiona a imagem
imagem_redimensionada = imagem.resize((nova_largura, nova_altura))

# Definição do dataframe com os modelos e respectivos LogLiks
df_llf = pd.DataFrame({'modelo': ['Poisson', 'BNeg'],
                       'loglik': [modelo_poisson.llf, modelo_bneg.llf]})

# Plotagem propriamente dita
fig, ax = plt.subplots(figsize=(15, 10))

c = ['indigo', 'darkgoldenrod']

ax1 = ax.barh(df_llf.modelo, df_llf.loglik, color=c)
ax.bar_label(ax1, label_type='center', color='white', fontsize=30)
ax.set_ylabel("Modelo Proposto", fontsize=20)
ax.set_xlabel("LogLik", fontsize=20)
ax.tick_params(axis='y', labelsize=20)
ax.tick_params(axis='x', labelsize=20)

# Adiciona a imagem redimensionada em uma posição específica do gráfico
plt.figimage(imagem_redimensionada, posicao_x, posicao_y, zorder=1, alpha=0.73)

# Exibe o gráfico com a imagem
plt.show()
```

### COMPARAÇÕES ENTRE AS PREVISÕES:

> Qual seria a quantidade média esperada de violações de trânsito para um país cujo corpo diplomático seja composto por 23 membros, considerando o período anterior à vigência da lei e cujo índice de corrupção seja igual 0.5?
> 

```python
# Modelo Poisson:

modelo_poisson.predict(pd.DataFrame({'staff':[23],
                                     'post':['no'],
                                     'corruption':[0.5]}))
```

```python
Out[33]: 
0    17.93284
dtype: float64
```

```python
# Modelo binomial negativo:

modelo_bneg.predict(pd.DataFrame({'staff':[23],
                                  'post':['no'],
                                  'corruption':[0.5]}))            
```

```python
Out[34]: 
0    22.057246
dtype: float64
```

### COMPARAÇÕES ENTRE AS PREVISÕES (continuação):

> Qual seria a quantidade média esperada de violações de trânsito para o mesmo país, porém agora considerando a vigência da lei?
> 

```python
# Modelo Poisson:
    
modelo_poisson.predict(pd.DataFrame({'staff':[23],
                                     'post':['yes'],
                                     'corruption':[0.5]}))
```

```python
Out[35]: 
0    0.244112
dtype: float64
```

```python
# Modelo binomial negativo:

modelo_bneg.predict(pd.DataFrame({'staff':[23],
                                  'post':['yes'],
                                  'corruption':[0.5]}))
```

```python
Out[36]: 
0    0.306974
dtype: float64
```

### Adicionando os fitted values dos modelos estimados até o momento, para fins de comparação

```python
# Modelo Poisson:
df_corruption['fitted_poisson'] = modelo_poisson.fittedvalues

# Modelo binomial negativo:
df_corruption['fitted_bneg'] = modelo_bneg.fittedvalues

# Visualização do dataframe com os fitted values do modelos estimados
df_corruption[['country','code','violations','fitted_poisson','fitted_bneg']]
```

```python
Out[37]: 
                  country code  violations  fitted_poisson  fitted_bneg
0                  Angola  AGO          50       15.919915    16.138592
1                  Angola  AGO           1        0.216711     0.224603
2                 Albania  ALB          17       13.371720    11.987630
3                 Albania  ALB           0        0.182023     0.166834
4    United Arab Emirates  ARE           0        7.477915     5.551770
..                    ...  ...         ...             ...          ...
293                 Zaire  ZAR           0        0.243691     0.253810
294                Zambia  ZMB          37       13.486751    12.955688
295                Zambia  ZMB           0        0.183589     0.180306
296              Zimbabwe  ZWE          43       12.994217    13.033499
297              Zimbabwe  ZWE           1        0.176885     0.181389

[298 rows x 5 columns]
```

### Fitted values dos modelos Poisson e binomial negativo, considerando, para fins didáticos, apenas a variável preditora 'staff'

```python
plt.figure(figsize=(15,10))
with plt.style.context('seaborn-v0_8-whitegrid'):
    sns.scatterplot(x='staff', y='violations', data=df_corruption, color='darkgrey',
                s=200, label='Valores Reais', alpha=0.8)
    sns.regplot(data=df_corruption, x='staff', y='fitted_poisson', order=3, ci=False,
            scatter=False, color='indigo',
            label='Fitted Values Poisson',
            line_kws={'linewidth': 4})
    sns.regplot(data=df_corruption, x='staff', y='fitted_bneg', order=3, ci=False,
            scatter = False, color='darkgoldenrod',
            label='Fitted Values Binomial Negativo',
            line_kws={'linewidth': 4})
plt.xlabel('Number of Diplomats (staff)', fontsize=20)
plt.ylabel('Unpaid Parking Violations (violations)', fontsize=20)
plt.xticks(fontsize=14)
plt.yticks(fontsize=14)
plt.legend(loc='upper center', fontsize=17)
plt.show
```

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/ed5c9723-2c6b-4e68-9eef-26f3e75b8625/e6d9b395-ab8f-4f7a-bc36-b1992bc1c280/image.png)

## ESTIMAÇÕES MUITO PRÓXIMAS PARA POISSON E BNEG SEM SUPERDISPERSÃO!

> Para fins didáticos, vamos gerar novo dataframe 'df_corruption2', com quantidades de violações de trânsito iguais, no máximo, a 3. Este procedimento poderá, eventualmente, eliminar o fenômeno da superdispersão nos dados da variável dependente e, consequentemente, tornar as estimações dos modelos POISSON e BINOMIAL NEGATIVO praticamente iguais.
> 

```python
# Gerando novo dataframe ('df_corruption2') com seleção das variáveis originais
df_corruption2 = df_corruption.iloc[:, 0:6]

# Seleção das observações com 'violations' menores ou iguais a 3
df_corruption2 = df_corruption2[df_corruption2['violations'] <= 3]

# Visualização do dataframe 'df_corruption2'
df_corruption2

# Características do dataframe (224 observações)
df_corruption2.info()

# Estatísticas univariadas (note que o valor máximo de ocorrências na variável
#'violations' agora é 3)
df_corruption2.describe()
```

```python
Out[38]: 
Index: 224 entries, 1 to 297
Data columns (total 6 columns):
 #   Column      Non-Null Count  Dtype  
---  ------      --------------  -----  
 0   country     224 non-null    object 
 1   code        224 non-null    object 
 2   violations  224 non-null    int64  
 3   staff       224 non-null    int64  
 4   post        224 non-null    object 
 5   corruption  224 non-null    float64
dtypes: float64(1), int64(2), object(3)
memory usage: 12.2+ KB
Out[39]: 
       violations       staff  corruption
count  224.000000  224.000000  224.000000
mean     0.526786   11.415179   -0.085940
std      0.922658   10.509101    1.085816
min      0.000000    2.000000   -2.582988
25%      0.000000    5.000000   -0.499298
50%      0.000000    9.000000    0.279324
75%      1.000000   14.000000    0.702910
max      3.000000   86.000000    1.582807
```

### Histograma da variável dependente 'violations' no dataframe 'df_corruption2’

```python
with sns.axes_style("whitegrid"):
    plt.figure(figsize=(15,10))
    sns.histplot(data=df_corruption2, x='violations', bins=4,
                 color='dodgerblue', edgecolor='white', kde=False)
    plt.xlabel('Quantidade de Violações de Trânsito', fontsize=20)
    plt.ylabel('Contagem', fontsize=20)
    plt.xticks(range(4), fontsize=14)
    plt.yticks(fontsize=14)
    plt.show()
```

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/ed5c9723-2c6b-4e68-9eef-26f3e75b8625/aabea89c-84c7-4a96-b563-3f4a53ed46ed/image.png)

### Diagnostico Preliminar

```python
# In[26]: Diagnóstico preliminar para observação de eventual igualdade entre
#a média e a variância da variável dependente 'violations' no dataframe
#'df_corruption2'

pd.DataFrame({'Média':[df_corruption2['violations'].mean()],
              'Variância':[df_corruption2['violations'].var()]})
```

```python
Out[41]: 
      Média  Variância
0  0.526786   0.851297
```

### Estimação do modelo

```python
In[27]: #Estimação do 'modelo_poisson2'

modelo_poisson2 = smf.glm(formula='violations ~ staff + post + corruption',
                          data=df_corruption2,
                          family=sm.families.Poisson()).fit()

# Parâmetros do 'modelo_poisson2'
modelo_poisson2.summary()
```

```python

"""
                 Generalized Linear Model Regression Results                  
==============================================================================
Dep. Variable:             violations   No. Observations:                  224
Model:                            GLM   Df Residuals:                      220
Model Family:                 Poisson   Df Model:                            3
Link Function:                    Log   Scale:                          1.0000
Method:                          IRLS   Log-Likelihood:                -179.47
Date:                Tue, 17 Sep 2024   Deviance:                       196.25
Time:                        21:17:01   Pearson chi2:                     243.
No. Iterations:                     5   Pseudo R-squ. (CS):             0.3919
Covariance Type:            nonrobust                                         
===============================================================================
                  coef    std err          z      P>|z|      [0.025      0.975]
-------------------------------------------------------------------------------
Intercept       0.1322      0.145      0.909      0.363      -0.153       0.417
post[T.yes]    -2.0552      0.226     -9.108      0.000      -2.497      -1.613
staff           0.0100      0.010      1.001      0.317      -0.010       0.030
corruption      0.3562      0.105      3.398      0.001       0.151       0.562
===============================================================================
"""
```

## Teste de superdispersão no dataset 'corruption2’

```python
# Função 'overdisp'
# Instalação e carregamento da função 'overdisp' do pacote 'statstests.tests'
# Autores do pacote: Luiz Paulo Fávero e Helder Prado Santos
# https://stats-tests.github.io/statstests/

from statstests.tests import overdisp

# Elaboração direta do teste de superdispersão
overdisp(modelo_poisson2, df_corruption2)
```

```python
Estimating model...: 
 GLM
                       Results: Ordinary least squares
==============================================================================
Model:                  OLS              Adj. R-squared (uncentered): -0.004  
Dependent Variable:     ystar            AIC:                         899.5607
Date:                   2024-09-17 21:17 BIC:                         902.9724
No. Observations:       224              Log-Likelihood:              -448.78 
Df Model:               1                F-statistic:                 0.1004  
Df Residuals:           223              Prob (F-statistic):          0.752   
R-squared (uncentered): 0.000            Scale:                       3.2335  
-----------------------------------------------------------------------------------
              Coef.       Std.Err.        t         P>|t|        [0.025      0.975]
-----------------------------------------------------------------------------------
lmbda         0.0500        0.1577      0.3169      0.7516      -0.2607      0.3607
------------------------------------------------------------------------------
Omnibus:                402.605          Durbin-Watson:             1.938     
Prob(Omnibus):          0.000            Jarque-Bera (JB):          137917.906
Skew:                   9.526            Prob(JB):                  0.000     
Kurtosis:               123.058          Condition No.:             1         
==============================================================================
Notes:
[1] R² is computed without centering (uncentered) since the
model does not contain a constant.
[2] Standard Errors assume that the covariance matrix of the errors is
correctly specified. 

==================Result======================== 

p-value: 0.7516055408888043 

Indicates equidispersion at 95% confidence level
```

### Estimando modelo Binomial Negativo

```python
# In[29]: Estimação do modelo binomial negativo ('modelo_bneg2') no dataframe
#'df_corruption2'

from tqdm import tqdm # para mostrar o progresso do loop

n_samples = 1000
alphas = np.linspace(0, 10, n_samples)
llf = np.full(n_samples, fill_value=np.nan)

for i, alpha in tqdm(enumerate(alphas), total=n_samples, desc='Estimating'):
    try:
        model = smf.glm(formula='violations ~ staff + post + corruption',
                        data=df_corruption2,
                        family=sm.families.NegativeBinomial(alpha=alpha)).fit()
    except:
        continue
    llf[i] = model.llf

fi_ótimo2 = alphas[np.nanargmax(llf)].round(4)
fi_ótimo2

# Estimação propriamente dita do 'modelo_bneg2'

modelo_bneg2 = smf.glm(formula='violations ~ staff + post + corruption',
                      data=df_corruption2,
                      family=sm.families.NegativeBinomial(alpha=fi_ótimo2)).fit()

# Parâmetros do 'modelo_bneg2'
modelo_bneg2.summary()
```

```python
"""
                 Generalized Linear Model Regression Results                  
==============================================================================
Dep. Variable:             violations   No. Observations:                  224
Model:                            GLM   Df Residuals:                      220
Model Family:        NegativeBinomial   Df Model:                            3
Link Function:                    Log   Scale:                          1.0000
Method:                          IRLS   Log-Likelihood:                -179.33
Date:                Tue, 17 Sep 2024   Deviance:                       186.10
Time:                        21:18:47   Pearson chi2:                     232.
No. Iterations:                     6   Pseudo R-squ. (CS):             0.3767
Covariance Type:            nonrobust                                         
===============================================================================
                  coef    std err          z      P>|z|      [0.025      0.975]
-------------------------------------------------------------------------------
Intercept       0.1243      0.151      0.824      0.410      -0.172       0.420
post[T.yes]    -2.0603      0.231     -8.936      0.000      -2.512      -1.608
staff           0.0109      0.010      1.069      0.285      -0.009       0.031
corruption      0.3619      0.108      3.336      0.001       0.149       0.574
===============================================================================
"""
```

### Comparando os parâmetros e os valores de LogLiks dos 'modelo_poisson2' e 'modelo_bneg2'

```python
summary_col([modelo_poisson2, modelo_bneg2], 
            model_names=["Poisson","BNeg"],
            stars=True,
            info_dict = {
                'N':lambda x: "{0:d}".format(int(x.nobs)),
                'Log-lik':lambda x: "{:.2f}".format(x.llf)
                })
```

```python
"""

=================================
             Poisson      BNeg   
---------------------------------
Intercept   0.1322     0.1243    
            (0.1453)   (0.1510)  
corruption  0.3562***  0.3619*** 
            (0.1048)   (0.1085)  
post[T.yes] -2.0552*** -2.0603***
            (0.2256)   (0.2306)  
staff       0.0100     0.0109    
            (0.0100)   (0.0102)  
Log-lik     -179.47    -179.33   
N           224        224       
=================================
Standard errors in parentheses.
* p<.1, ** p<.05, ***p<.01
"""
```

### Definição da função para realização do teste de razão de verossimilhança

```python
# Definição da função 'lrtest' (já definida anteriormente neste código)

def lrtest(modelos):
    modelo_1 = modelos[0]
    llk_1 = modelo_1.llnull
    llk_2 = modelo_1.llf
    
    if len(modelos)>1:
        llk_1 = modelo_1.llf
        llk_2 = modelos[1].llf
    LR_statistic = -2*(llk_1-llk_2)
    p_val = stats.chi2.sf(LR_statistic, 1) # 1 grau de liberdade
    
    print("Likelihood Ratio Test:")
    print(f"-2.(LL0-LLm): {round(LR_statistic, 2)}")
    print(f"p-value: {p_val:.3f}")
    print("")
    print("==================Result======================== \n")
    if p_val <= 0.05:
        print("H1: Different models, favoring the one with the highest Log-Likelihood")
    else:
        print("H0: Models with log-likelihoods that are not statistically different at 95% confidence level")

```

### Teste de de razão de verossimilhança para comparar as estimações dos 'modelo_poisson2' e 'modelo_bneg2'

```python
lrtest([modelo_poisson2, modelo_bneg2])

# Quando não há superdispersão, não existem diferenças significantes entre os
#modelos Poisson e binomial negativo!
```

```python
Likelihood Ratio Test:
-2.(LL0-LLm): 0.28
p-value: 0.596

==================Result======================== 

H0: Models with log-likelihoods that are not statistically different at 95% confidence level
```