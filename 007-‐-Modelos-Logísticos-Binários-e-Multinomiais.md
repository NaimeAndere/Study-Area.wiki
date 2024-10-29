# Modelos Logísticos Binários e Multinomiais

## **FUNDAMENTAÇÃO e DEFINIÇÃO:**

Modelos logísticos binários e multinomiais são tipos de modelos de regressão usados para prever a probabilidade de ocorrência de certos eventos categóricos. Esses modelos são amplamente utilizados em estatística e aprendizado de máquina quando a variável dependente (aquela que se quer prever) é categórica.

### Modelo Logístico Binário

- **Definição**: É utilizado quando a variável dependente tem apenas duas categorias, ou seja, o desfecho é binário (sim/não, 0/1, sucesso/falha).
    - A regressão logística binária é um tipo de análise estatística usada para prever a probabilidade de um evento que tem duas possibilidades, como "sim" ou "não". Por exemplo, pode ser usada para prever se um cliente vai comprar um produto (sim ou não) com base em suas características. Em vez de prever um número contínuo, como em outras regressões, a regressão logística fornece uma probabilidade entre 0 e 1.
- **Função Logística**: A função logística (ou sigmoid) é usada para mapear os valores preditos a uma probabilidade entre 0 e 1. A fórmula da função logística é:
    
    ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/ed5c9723-2c6b-4e68-9eef-26f3e75b8625/b6b28198-2043-4bc0-b4a6-a818c70306f9/image.png)
    
    onde ***m*** é a probabilidade do evento de interesse, *B* é o intercepto, ***B1 , … , Bk*** são os coeficientes dos preditores ***X1***, … , ***Xk***.
    
- **Interpretação**: Os coeficientes ***B*** indicam a mudança no logaritmo das chances (log-odds) do evento, dada uma unidade de mudança no preditor.

### Modelo Logístico Multinomial

- **Definição**: É utilizado quando a variável dependente tem mais de duas categorias e não há uma ordem natural entre elas (por exemplo, tipos de produtos, categorias de risco).
- **Generalização do Binário**: Enquanto o modelo binário lida com uma única função logística, o multinomial modela uma função logística para cada categoria (exceto uma de referência). A probabilidade para a i-ésima categoria é dada por:
    
    ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/ed5c9723-2c6b-4e68-9eef-26f3e75b8625/81200f76-54cf-4c96-aec7-e4c84f6cbaf1/image.png)
    
    onde ***m*** é o número de categorias da variável dependente.
    
- **Interpretação**: Assim como no modelo binário, os coeficientes ***B*** indicam a influência dos preditores nas probabilidades das diferentes categorias em relação à categoria de referência.

### Aplicações

- **Modelo Logístico Binário**: Pode ser usado para prever se um cliente irá ou não comprar um produto, se um paciente tem ou não uma doença, etc.
- **Modelo Logístico Multinomial**: Pode ser usado para prever a categoria de um produto que um cliente vai comprar, a escolha de um candidato em uma eleição com mais de dois candidatos, etc.

Ambos os modelos são poderosos em situações onde a resposta é categórica, permitindo a análise e a previsão de probabilidades de desfechos múltiplos com base em variáveis explicativas.

## Variável Dicotônicas

Uma variável dicotômica é um tipo de variável categórica que assume apenas dois valores distintos. Esses dois valores representam duas categorias ou estados mutuamente exclusivos, ou seja, um valor exclui o outro.

### Exemplos de Variáveis Dicotômicas:

1. **Gênero (binário)**: Pode ser codificado como `0` para "masculino" e `1` para "feminino" (em contextos onde apenas duas categorias são consideradas).
2. **Resultado de um teste**: Pode ser `0` para "falha" e `1` para "sucesso".
3. **Resposta de uma pergunta sim/não**: Pode ser `0` para "não" e `1` para "sim".

### Importância em Modelagem Estatística:

Variáveis dicotômicas são frequentemente usadas em modelos de regressão logística binária, onde o objetivo é prever a probabilidade de um dos dois possíveis desfechos.

A simplicidade das variáveis dicotômicas facilita a análise, especialmente em estudos onde os resultados podem ser claramente divididos em duas categorias.

## Conceito de Probabilidade

A probabilidade é uma medida que quantifica a chance ou a possibilidade de um determinado evento ocorrer. É um conceito fundamental em estatística, matemática e várias áreas da ciência, usado para expressar a incerteza e prever a ocorrência de eventos futuros com base em informações conhecidas.

### Conceitos Básicos de Probabilidade:

1. **Evento**: Um evento é um resultado ou um conjunto de resultados possíveis em um experimento ou situação aleatória. Por exemplo, em um lançamento de moeda, um evento poderia ser "sair cara".
2. **Espaço Amostral**: O espaço amostral é o conjunto de todos os possíveis resultados de um experimento. No caso de um lançamento de moeda, o espaço amostral é `{cara, coroa}`.
3. **Probabilidade de um Evento**: A probabilidade de um evento é a razão entre o número de resultados favoráveis a esse evento e o número total de resultados possíveis. A probabilidade é um número entre 0 e 1:
    - **0**: Indica que o evento não pode ocorrer.
    - **1**: Indica que o evento ocorrerá com certeza.
    - **Entre 0 e 1**: Indica a chance relativa de o evento ocorrer. Por exemplo, uma probabilidade de 0,5 indica que o evento tem 50% de chance de ocorrer.
    
    A fórmula básica para calcular a probabilidade de um evento \(A\) é:
    
    $$
    P(A) = \frac{\text{Número de resultados favoráveis a A}}{\text{Número total de resultados possíveis}}
    $$
    

### Tipos de Probabilidade:

1. **Probabilidade Clássica**: Baseada em eventos igualmente prováveis. Exemplo: Lançar um dado equilibrado.
2. **Probabilidade Empírica**: Baseada na observação ou na frequência relativa dos eventos após vários experimentos. Exemplo: Probabilidade de chover em um dia específico com base em dados históricos.
3. **Probabilidade Subjetiva**: Baseada em crenças ou estimativas pessoais. Exemplo: A probabilidade de uma equipe de futebol ganhar um jogo, estimada por um torcedor.

### Aplicações:

A probabilidade é usada para modelar incertezas e tomar decisões em situações onde o resultado não é garantido. Ela tem aplicações em diversas áreas, incluindo:

- **Estatística**: Para testar hipóteses e fazer inferências.
- **Economia**: Para prever mercados e riscos.
- **Engenharia**: Para avaliar a confiabilidade de sistemas.
- **Ciências da Saúde**: Para avaliar o risco de doenças e a eficácia de tratamentos.

Em resumo, a probabilidade fornece uma maneira de quantificar a incerteza e de lidar com a aleatoriedade em diversas situações do dia a dia e na ciência.

## Conceito de Change

A **chance**, também conhecida como **odds** em inglês, é uma maneira de expressar a probabilidade de um evento ocorrer em relação à probabilidade de ele não ocorrer. Diferentemente da probabilidade, que mede a proporção de vezes que um evento ocorre em relação ao número total de eventos possíveis, a chance mede a razão entre a ocorrência e a não ocorrência de um evento.

### Fórmula da Chance

A chance de um evento ***A*** ocorrer é dada por:

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/ed5c9723-2c6b-4e68-9eef-26f3e75b8625/c3f74c15-cc14-4e45-a7bd-5525cd6f3615/image.png)

Onde:

- ***P(A)*** é a probabilidade do evento ***A*** ocorrer.
- **(1 - P(A))** é a probabilidade do evento ***A*** não ocorrer.

### Interpretação

- **Chance maior que 1**: Significa que o evento é mais provável de ocorrer do que não ocorrer.
- **Chance igual a 1**: Significa que o evento é tão provável de ocorrer quanto de não ocorrer (probabilidade de 50%).
- **Chance menor que 1**: Significa que o evento é menos provável de ocorrer do que de não ocorrer.

### Exemplo

Se a probabilidade de um time ganhar um jogo é 0,75 (ou 75%), a chance de vitória é:

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/ed5c9723-2c6b-4e68-9eef-26f3e75b8625/f7c2e100-7edb-4b43-9491-f1bf11dbfaee/image.png)

Isso significa que o time tem 3 vezes mais chances de ganhar do que de perder.

### Relação com a Probabilidade

Enquanto a probabilidade é expressa como uma fração ou porcentagem do total de possíveis resultados, a chance compara a probabilidade de um evento ocorrer com a probabilidade de ele não ocorrer. É uma medida comum em áreas como apostas, onde é importante entender a relação entre o sucesso e o fracasso de eventos.