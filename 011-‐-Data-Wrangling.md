Data Wrangling é o processo de preparar dados brutos para análise. Isso envolve transformar e limpar os dados para que estejam organizados e prontos para serem utilizados em análises e modelagem. Durante essa etapa, dados desorganizados ou incompletos são refinados e convertidos para facilitar insights precisos.

### O que é e como funciona o Data Wrangling

No contexto de ciência de dados e análise, dados brutos costumam ter inconsistências, valores ausentes e outras imperfeições. Data Wrangling é o processo que lida com esses desafios, reorganizando e padronizando os dados para que possam ser facilmente manipulados em ferramentas de análise e machine learning.

Os processos podem variar em função da complexidade e volume de dados, mas em geral, são realizados com ferramentas de manipulação de dados como Python (com as bibliotecas `pandas` e `numpy`), R, Power Query, SQL, entre outras.

### Passos principais do Data Wrangling

1. **Coleta dos Dados**:
   - Antes de qualquer manipulação, os dados precisam ser adquiridos. Eles podem vir de diversas fontes como bancos de dados, APIs, arquivos CSV, Excel ou até mesmo da web. Essa etapa envolve acessar e importar os dados para o ambiente de trabalho.

2. **Exploração dos Dados**:
   - Consiste em examinar o conteúdo, verificar as variáveis, tipos de dados e entender o layout das informações. Isso inclui identificar inconsistências e valores nulos.

3. **Limpeza dos Dados**:
   - Remove ou corrige dados problemáticos, como valores ausentes (filling ou imputação), outliers, duplicatas e erros de digitação. Esse passo é essencial para assegurar que os dados sejam precisos e úteis.

4. **Transformação dos Dados**:
   - Envolve ajustar os dados para que estejam no formato ideal para análise. Esse passo pode incluir:
     - **Conversão de tipos de dados** (por exemplo, transformar strings em datas),
     - **Normalização** (ajuste de escala dos dados),
     - **Criação de novas variáveis** (features) baseadas nos dados existentes,
     - **Agregação** (resumo de dados em médias, totais, etc.),
     - **Filtragem** e **amostragem** de dados específicos.

5. **Integração e Enriquecimento dos Dados**:
   - Combina diferentes conjuntos de dados, quando necessário, para criar uma visão mais completa das informações. Por exemplo, a integração pode envolver a junção de tabelas (JOINs) ou a incorporação de dados externos, como informações de mercado ou demográficas.

6. **Validação dos Dados**:
   - Realiza testes para garantir que os dados estejam consistentes e que o processo de wrangling preservou a integridade das informações.

7. **Documentação e Armazenamento**:
   - Documenta as transformações realizadas e armazena o conjunto de dados final, para que o trabalho seja reproduzível e compreensível. Isso também facilita o rastreamento de quaisquer ajustes futuros nos dados.

### Exemplos Práticos

Em Python, o `pandas` é muito usado para Data Wrangling. Veja alguns exemplos rápidos de tarefas comuns:
- **Remover valores nulos**: `df.dropna()`
- **Preencher valores nulos**: `df.fillna(valor)`
- **Remover duplicatas**: `df.drop_duplicates()`
- **Conversão de tipos de dados**: `df['coluna'] = pd.to_datetime(df['coluna'])`

Data Wrangling é uma etapa essencial no fluxo de trabalho da análise de dados, pois sem dados limpos e bem organizados, as conclusões e modelos podem ser imprecisos ou enganosos.

O **Data Wrangling** envolve transformar e limpar dados para prepará-los para análise ou modelagem. Em Python, as bibliotecas mais utilizadas para essa tarefa são `pandas` e `numpy`, que oferecem uma ampla gama de comandos para manipulação de dados. Abaixo estão os comandos principais e suas funcionalidades:

### 1. Carregar e Inspecionar Dados

- **`pd.read_csv()`**: Carrega um arquivo CSV em um DataFrame.
  ```python
  import pandas as pd
  df = pd.read_csv('file.csv')
  ```
  
- **`df.head()`** e **`df.tail()`**: Exibe as primeiras e últimas linhas do DataFrame para uma rápida inspeção.
  ```python
  df.head()  # Primeiras 5 linhas
  df.tail()  # Últimas 5 linhas
  ```

- **`df.info()`**: Mostra informações gerais sobre o DataFrame, incluindo tipos de dados e contagem de valores não nulos.
  ```python
  df.info()
  ```

- **`df.describe()`**: Retorna estatísticas descritivas para colunas numéricas.
  ```python
  df.describe()
  ```

### 2. Limpeza de Dados

- **`df.dropna()`**: Remove linhas (ou colunas) com valores ausentes (NaN).
  ```python
  df.dropna(inplace=True)
  ```

- **`df.fillna()`**: Substitui valores ausentes por um valor específico, como a média ou a mediana.
  ```python
  df['coluna'] = df['coluna'].fillna(df['coluna'].mean())
  ```

- **`df.duplicated()`** e **`df.drop_duplicates()`**: Detecta e remove duplicatas no DataFrame.
  ```python
  df = df.drop_duplicates()
  ```

### 3. Manipulação de Colunas

- **`df['nova_coluna'] = ...`**: Cria uma nova coluna com base em uma expressão ou outra coluna.
  ```python
  df['nova_coluna'] = df['coluna1'] + df['coluna2']
  ```

- **`df.rename()`**: Renomeia colunas do DataFrame.
  ```python
  df.rename(columns={'coluna_antiga': 'coluna_nova'}, inplace=True)
  ```

- **`df.drop()`**: Remove colunas ou linhas especificadas.
  ```python
  df = df.drop(columns=['coluna_para_remover'])
  ```

### 4. Transformação de Dados

- **`df['coluna'] = df['coluna'].astype(tipo)`**: Converte o tipo de dados de uma coluna.
  ```python
  df['coluna'] = df['coluna'].astype(float)
  ```

- **`pd.to_datetime()`**: Converte uma coluna para o formato datetime, essencial para dados temporais.
  ```python
  df['data'] = pd.to_datetime(df['data'])
  ```

- **`df.apply()`**: Aplica uma função a cada valor de uma coluna ou linha.
  ```python
  df['coluna'] = df['coluna'].apply(lambda x: x**2)
  ```

### 5. Filtragem e Seleção de Dados

- **`df[df['coluna'] > valor]`**: Filtra linhas com base em uma condição.
  ```python
  df_filtrado = df[df['coluna'] > 100]
  ```

- **`df.loc[]` e `df.iloc[]`**: Seleciona linhas e colunas por rótulos (loc) ou por posição (iloc).
  ```python
  df_subset = df.loc[:, ['coluna1', 'coluna2']]  # Com loc
  df_subset = df.iloc[0:10, [0, 1]]  # Com iloc
  ```

### 6. Agrupamento e Agregação

- **`df.groupby()`**: Agrupa os dados por uma coluna e aplica operações agregadas.
  ```python
  df_agrupado = df.groupby('categoria')['valor'].sum()
  ```

- **`df.pivot_table()`**: Cria uma tabela dinâmica para análise multidimensional.
  ```python
  df_pivot = df.pivot_table(values='valor', index='categoria', columns='ano', aggfunc='mean')
  ```

### 7. Combinação de Dados

- **`pd.concat()`**: Concatena múltiplos DataFrames, útil para empilhar dados.
  ```python
  df_total = pd.concat([df1, df2], axis=0)
  ```

- **`pd.merge()`**: Mescla (join) DataFrames com base em uma ou mais colunas chave.
  ```python
  df_merged = pd.merge(df1, df2, on='chave', how='inner')
  ```

Esses comandos permitem realizar a maioria das operações essenciais para limpeza, transformação e estruturação de dados em Python, facilitando o processo de Data Wrangling.