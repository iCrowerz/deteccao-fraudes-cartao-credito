# Detecção de Fraudes em Cartões de Crédito

Projeto de Machine Learning desenvolvido em Python como parte de um desafio prático da DIO, com o objetivo de identificar transações potencialmente fraudulentas em cartões de crédito.

## Objetivo

Desenvolver e avaliar modelos de classificação capazes de identificar fraudes em transações financeiras, considerando o forte desbalanceamento entre operações legítimas e fraudulentas.

## Base de dados

Foi utilizado o conjunto de dados `creditcard.csv`, disponibilizado publicamente pela DIO:

[Download da base de dados](https://storage.googleapis.com/download.tensorflow.org/data/creditcard.csv)

O dataset contém 284.807 transações, sendo:

- 284.315 transações legítimas.
- 492 transações fraudulentas.

A classe fraudulenta representa aproximadamente 0,17% dos registros. Por isso, a acurácia isolada não é suficiente para avaliar o desempenho dos modelos.

## Tecnologias e bibliotecas

- Python
- Pandas e NumPy
- Matplotlib e Seaborn
- Scikit-learn
- XGBoost
- SHAP
- Google Colab

## Etapas do projeto

1. **Análise exploratória:** inspeção dos dados e identificação do desbalanceamento entre as classes.
2. **Pré-processamento:** transformação logarítmica da variável `Amount`, preparação das variáveis e divisão estratificada entre treino e teste.
3. **Treinamento:** desenvolvimento de modelos com Regressão Logística, Random Forest e XGBoost.
4. **Avaliação:** comparação por Precision, Recall, F1-score, ROC-AUC e Average Precision.
5. **Otimização:** ajuste de hiperparâmetros com GridSearchCV, utilização de Pipeline e análise de diferentes limiares de classificação.
6. **Interpretabilidade:** aplicação de SHAP para investigar a influência das variáveis nas previsões.

## Comparação dos modelos

Resultados para a classe fraudulenta no conjunto de teste, utilizando o limiar padrão de 0,5:

| Modelo | Precision | Recall | F1-score |
|---|---:|---:|---:|
| Regressão Logística | 0,06 | 0,92 | 0,11 |
| Random Forest | 0,96 | 0,76 | 0,85 |
| XGBoost | 0,49 | 0,85 | 0,62 |

Os resultados demonstram diferentes comportamentos entre os modelos. A Regressão Logística apresentou alto Recall, mas com muitos falsos positivos. O Random Forest apresentou maior Precision, enquanto o XGBoost apresentou um equilíbrio intermediário.

## Otimização e modelo final

A Regressão Logística foi otimizada com GridSearchCV, utilizando Recall como métrica de avaliação na validação cruzada.

Melhores parâmetros encontrados:

- `C = 0.1`
- Recall médio na validação cruzada: aproximadamente 0,9175.

Após avaliar diferentes limiares na validação, foi selecionado o limiar 0,9 por apresentar o melhor F1-score entre os valores testados.

### Resultado final no conjunto de teste

| Métrica | Resultado |
|---|---:|
| Precision (fraudes) | 0,22 |
| Recall (fraudes) | 0,89 |
| F1-score (fraudes) | 0,35 |
| ROC-AUC | 0,9722 |
| Average Precision | 0,7091 |

**Matriz de confusão:**

| | Previsto: legítima | Previsto: fraude |
|---|---:|---:|
| Real: legítima | 56.551 | 313 |
| Real: fraude | 11 | 87 |

O modelo identificou 87 das 98 fraudes presentes no conjunto de teste, deixando de detectar 11 transações fraudulentas. Também classificou 313 transações legítimas incorretamente como fraude.

A escolha do limiar representa uma decisão de equilíbrio entre a identificação de fraudes e o volume de falsos alertas. Em uma aplicação real, esse valor deveria ser definido considerando os custos operacionais e financeiros de cada tipo de erro.

## Interpretabilidade com SHAP

A biblioteca SHAP foi utilizada para interpretar as previsões do modelo.

Foram analisados:

- **Beeswarm:** apresenta a influência global das variáveis nas previsões.
- **Waterfall:** detalha como as variáveis contribuíram para a classificação de uma transação específica.

As variáveis `V1` até `V28` são componentes transformados por PCA. Portanto, sua influência pode ser analisada estatisticamente, mas não é possível atribuir diretamente a elas significados como localização, perfil do cliente ou tipo de compra.

## Como executar

O projeto foi desenvolvido no Google Colab.

[Abrir notebook de detecção de fraudes](./deteccao_fraudes_cartao_credito.ipynb)

1. Acesse o notebook disponível neste repositório.
2. Abra-o no Google Colab.
3. Execute as células na sequência apresentada.
4. O conjunto de dados é carregado diretamente da URL pública, não sendo necessário adicionar o CSV ao repositório.

## Conclusão

O projeto permitiu explorar técnicas de classificação aplicadas a um problema realista de detecção de fraudes, trabalhando com dados desbalanceados, diferentes algoritmos, avaliação de métricas, otimização de hiperparâmetros e interpretabilidade.

Um dos principais aprendizados foi compreender que, em problemas de fraude, a acurácia pode transmitir uma impressão equivocada de desempenho. Métricas como Precision, Recall e F1-score são fundamentais para avaliar a capacidade de identificar transações fraudulentas e controlar falsos alertas.

Este projeto faz parte da minha jornada de aprendizado em Python, Ciência de Dados e Machine Learning.
