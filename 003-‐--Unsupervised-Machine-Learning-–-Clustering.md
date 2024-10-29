#Unsupervised Machine Learning – Clustering



A clusterização é uma técnica de aprendizado não supervisionado em machine learning que agrupa dados não rotulados com base em características ou similaridades. Ela é aplicada em várias situações e domínios, incluindo, mas não se limitando a:

**• Dentro do grupo:** observações semelhantes com base nas variáveis
utilizadas na análise **• Entre grupos distintos:** observações diferentes com base nas variáveis
utilizadas na análise



<aside>
💡 Ex.: Selecionar clientes de acordo com suas observações em grupo



É uma análise exploratória, onde não gera um modelo preditivo. Onde os resultados obtidos são validos para a amostra analisada apenas.

### Medidas de Dissimilaridade

A medida de Dissimilaridade mais comum de uso é a Euclidiana. Sendo analisado todos os pares de OBJSERVAÇÃO do banco de dados

Banco de Dados:

| **estudante**   | **matemática** | **física** | **química** |
| --------------- | -------------- | ---------- | ----------- |
| **Gabriela**    | 3.70           | 2.70       | 9.10        |
| **Luiz Felipe** | 7.80           | 8.00       | 1.50        |
| **Patrícia**    | 8.90           | 1.00       | 2.70        |
| **Ovídio**      | 7.00           | 1.00       | 9.00        |
| **Leonor**      | 3.40           | 2.00       | 5.00        |

### Euclidiana Quadrática

Distância Euclidiana Quadrática Fórmula:

> =($B$2-B3)^2+($C$2-C3)^2+($D$2-D3)^2

### Eucladiana

Distância usando a Euclidiana - Formula:

é a Raiz Quadrada da Euclidiana Quadrática

=SQRT(H3)

### Manhattan

Somatória das diferencias absolutas

=ABS($B$2-B3)+ABS($C$2-C3)+ABS($D$2-D3)

### Pearson

é analisado de maneira inversa das demais, onde o mais alto o valor (próximo a 1 é mais proximo, e -1 é a mais longe)

### RESULTADO DAS ANALISES

# PASSO A PASSO PARA FAZER O CLUSTER

Para o exemplo abaixo:

1. Carregar o banco de dados em uma variável
   
   ```python
   dados_cartao = pd.read_csv('cartao_credito.csv')
   ```

2. Remover as variáveis (colunas) não utilizadas (ID, nome, Telefone, etc..)
   
   ```python
   cartao_cluster = dados_cartao.drop(columns=['Sl_No', 'Customer Key'])
   ```

3. Identificar as informações internas, e se está padronizado
   
   ```python
   tab_descritivas = cartao_cluster.describe().T
   ```

4. Aplicar o Zscore para padronização dos valores
   
   ```python
   cartao_pad = cartao_cluster.apply(zscore, ddof=1)
   ```

5. Verificar a média, ele deverá dar zero
   
   ```python
   media = round(cartao_pad.mean(), 3)
   ```
   
   ![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/ed5c9723-2c6b-4e68-9eef-26f3e75b8625/f2dfb93f-54cf-4de8-981f-16b800ada364/Untitled.png)

6. Verificar o desvio Padrão, deverá dar 1
   
   ```python
   std = round(cartao_pad.std(), 3)
   ```

7. Identificar a quantidade de clusters pelo método Elbow (cotovelo)
   
   ```python
   #%% Identificação da quantidade de clusters (Método Elbow)
   
   elbow = []
   K = range(1,11) # ponto de parada pode ser parametrizado manualmente - 10 clusters
   for k in K:
      kmeanElbow = KMeans(n_clusters=k, init='random', random_state=100).fit(cartao_pad)
      elbow.append(kmeanElbow.inertia_)
   
   plt.figure(figsize=(16,8))
   plt.plot(K, elbow, marker='o')
   plt.xlabel('Nº Clusters', fontsize=16)
   plt.xticks(range(1,11)) # ajustar range
   plt.ylabel('WCSS', fontsize=16)
   plt.title('Método de Elbow', fontsize=16)
   plt.show()
   ```

8. Criar o Cluester de acordo com a quantidade identificada pelo método Elbow
   
   ```python
   kmeans_final = KMeans(n_clusters = 3, init = 'random', random_state=100).fit(cartao_pad)
   ```

9. Gerando a variável para identificarmos os clusters gerados
   
   ```python
   kmeans_clusters = kmeans_final.labels_
   cartao_cluster['cluster_kmeans'] = kmeans_clusters
   cartao_pad['cluster_kmeans'] = kmeans_clusters
   cartao_cluster['cluster_kmeans'] = cartao_cluster['cluster_kmeans'].astype('category')
   cartao_pad['cluster_kmeans'] = cartao_pad['cluster_kmeans'].astype('category')
   ```

10. Análise de variância de um fator (ANOVA)
    
    ```python
    # Avg_Credit_Limit
    pg.anova(dv='Avg_Credit_Limit', 
           between='cluster_kmeans', 
           data=cartao_pad,
           detailed=True).T
    ```
    
    ```python
    # Total_Credit_Cards
    pg.anova(dv='Total_Credit_Cards', 
           between='cluster_kmeans', 
           data=cartao_pad,
           detailed=True).T
    ```
    
    ```python
    # Total_visits_bank
    pg.anova(dv='Total_visits_bank', 
           between='cluster_kmeans', 
           data=cartao_pad,
           detailed=True).T
    ```
    
    ```python
    OUTPUT:
                       0           1
    Source  cluster_kmeans      Within
    SS          479.901385  179.098615
    DF                   2         657
    MS          239.950692    0.272601
    F           880.227938         NaN
    p-unc              0.0         NaN
    np2           0.728227         NaN
    ```
    
    <aside>
    💡 **Interpretação do output:**
    
    cluster_kmeans MS: indica a variabilidade entre grupos
    
    Within MS: indica a variabilidade dentro dos grupos
    
    F: estatística de teste (cluster_kmeans MS / Within MS)
    
    p-unc: p-valor da estatística F
    
    se p-valor < 0.05: pelo menos um cluster apresenta média estatisticamente diferente dos demais
    
    </aside>

11. Gráfico 3D dos Clusters
    
    ```python
    fig = px.scatter_3d(cartao_cluster, 
                      x='Avg_Credit_Limit', 
                      y='Total_Credit_Cards', 
                      z='Total_visits_online',
                      color='cluster_kmeans')
    fig.show()
    
    # Eixo x = 'Avg_Credit_Limit'
    # Eixo y = 'Total_Credit_Cards' 
    # Eixo z = 'Total_visits_online'
    ```

12. Agrupamento dos dados em uma tabela
    
    ```python
    cartao_grupo = cartao_cluster.groupby(by=['cluster_kmeans'])
    ```

13. Estatística descritiva do K-means
    
    ```python
    tab_desc_grupo = cartao_grupo.describe().T
    ```
