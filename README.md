# Detecção de Fraudes em Cartões de Crédito

Projeto de Machine Learning desenvolvido para identificar transações
potencialmente fraudulentas em cartões de crédito, utilizando Python e
algoritmos de classificação.

## Objetivo

Construir e avaliar modelos capazes de distinguir transações legítimas
de transações fraudulentas. O principal desafio é o forte
desbalanceamento da base: as fraudes representam uma parcela muito
pequena das operações.

## Base de dados

Foi utilizado o conjunto **Credit Card Fraud Detection**,
disponibilizado publicamente.

-   **Arquivo CSV:**
    [creditcard.csv](https://storage.googleapis.com/download.tensorflow.org/data/creditcard.csv)
-   **Origem:** Google Cloud Storage (arquivo de dados utilizado no
    projeto).
-   **Tamanho da base:** 284.807 transações.
-   **Variáveis:** 30 atributos preditores e a coluna `Class`, que
    indica se a transação é legítima (`0`) ou fraude (`1`).

O CSV não foi incluído neste repositório. O notebook faz o download
diretamente pelo endereço acima.

## Etapas realizadas

1.  **Carregamento e exploração dos dados:** visualização das primeiras
    linhas, dimensões da base, distribuição das classes e verificação de
    valores ausentes.
2.  **Preparação:** criação da variável `Amount_log` com `log1p`,
    separação entre atributos (`X`) e alvo (`y`) e divisão entre treino
    e teste.
3.  **Divisão estratificada:** 80% dos dados para treinamento e 20% para
    teste, preservando a proporção entre as classes.
4.  **Treinamento:** comparação entre Regressão Logística, Random Forest
    e XGBoost.
5.  **Avaliação:** análise de precision, recall, F1-score e matriz de
    confusão.
6.  **Ajuste do limiar:** comparação do Random Forest com os limiares de
    decisão 0,5 e 0,3.
7.  **Interpretabilidade:** utilização de SHAP para visualizar a
    importância e a contribuição das variáveis nas previsões do Random
    Forest.

## Desbalanceamento dos dados

A base contém:

  Classe                          Quantidade   Percentual aproximado
  ---------------------------- ------------- -----------------------
  Transações legítimas (`0`)         284.315                  99,83%
  Fraudes (`1`)                          492                   0,17%
  **Total**                      **284.807**                **100%**

Por esse motivo, a acurácia isolada não é suficiente para avaliar o
desempenho. Foram observadas principalmente as métricas da classe
fraude, em especial recall, precision e F1-score.

## Resultados dos modelos

Resultados obtidos no conjunto de teste, considerando o limiar padrão de
0,5:

  Modelo                  Precision (fraude)   Recall (fraude)   F1-score (fraude)
  --------------------- -------------------- ----------------- -------------------
  Regressão Logística                   0,06              0,92                0,11
  Random Forest                         0,84              0,79                0,81
  XGBoost                               0,35              0,87                0,50

O Random Forest apresentou o melhor F1-score entre os três modelos
avaliados, oferecendo o melhor equilíbrio entre precisão e recall nesse
experimento.

### Teste de limiar do Random Forest

Também foi testado o limiar de decisão de 0,3:

  Métrica                                                 Limiar 0,5   Limiar 0,3
  ----------------------------------------------------- ------------ ------------
  Fraudes identificadas (verdadeiros positivos)                   77           84
  Fraudes não identificadas (falsos negativos)                    21           14
  Transações legítimas sinalizadas (falsos positivos)             15           34
  Precision (fraude)                                            0,84         0,71
  Recall (fraude)                                               0,79         0,86
  F1-score (fraude)                                             0,81         0,78

A redução do limiar aumentou a quantidade de fraudes identificadas, mas
também elevou os falsos positivos. Isso demonstra a importância de
escolher o limiar conforme o custo de cada tipo de erro.

## Interpretabilidade com SHAP

Foi utilizada a biblioteca SHAP para explicar as previsões do Random
Forest. O gráfico de importância global permite observar quais atributos
mais contribuíram para as decisões do modelo. A análise visual está
disponível nas células finais do notebook.

## Tecnologias e bibliotecas

-   Python
-   Pandas
-   NumPy
-   Matplotlib
-   Scikit-learn
-   XGBoost
-   SHAP
-   Google Colab

## Como executar

1.  Abra o notebook `.ipynb` deste repositório no Google Colab.
2.  Execute as células em ordem, começando pelo carregamento dos dados.
3.  O notebook fará o download do CSV diretamente da fonte indicada na
    seção **Base de dados**.
4.  Execute as etapas de preparação, treinamento, avaliação e
    interpretação.

Algumas bibliotecas podem ser instaladas durante a execução do próprio
notebook.

## Observações

-   Os resultados apresentados correspondem a uma execução específica do
    projeto e podem variar conforme o ambiente e a configuração.
-   O GridSearchCV foi iniciado para testar hiperparâmetros, mas sua
    execução foi interrompida devido ao tempo de processamento.
    Portanto, os resultados documentados neste README são dos modelos
    treinados e avaliados antes dessa etapa.
-   Este projeto tem finalidade educacional e experimental. Não deve ser
    utilizado isoladamente para tomar decisões financeiras reais.

## Autor

Projeto desenvolvido como atividade prática de estudo de Machine
Learning e detecção de fraudes.
