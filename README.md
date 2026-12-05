# Classificação de Atividades Humanas com Sensores de Smartphone

**Unidade curricular:** Machine Learning II  
**Estudante:** Lopo Rafael  
**Docente:** Bruno Saraiva  
**Dataset:** UCI Human Activity Recognition Using Smartphones

## 1. Descrição do projeto

Este projeto tem como objetivo desenvolver e comparar modelos de Machine Learning capazes de reconhecer atividades humanas através dos dados recolhidos pelos sensores de um smartphone.

Foram utilizados três modelos diferentes:
- Random Forest
- Multi-Layer Perceptron (MLP)
- Convolutional Neural Network 1D (CNN 1D)

O objetivo é analisar o desempenho de cada modelo e perceber quais apresentam melhores resultados na classificação das atividades.

## 2. Dataset

Foi utilizado o conjunto de dados **UCI Human Activity Recognition Using Smartphones (UCI-HAR)**.

O dataset contém registos de 30 participantes a realizar seis atividades:

1. Andar
2. Subir escadas
3. Descer escadas
4. Sentar
5. Permanecer de pé
6. Deitado

Os dados foram recolhidos através do acelerómetro e do giroscópio de um smartphone, com uma frequência de amostragem de 50 Hz.

Cada janela contém 128 instantes de sinal, correspondentes a aproximadamente 2,56 segundos.

O projeto utiliza:
- 561 características fornecidas pelo dataset para o Random Forest e o MLP.
- 9 canais de sinais inerciais para a CNN 1D.

**Fonte do dataset:**  
https://archive.ics.uci.edu/dataset/240/humanactivityrecognitionusingsmartphones

## 3. Metodologia

O projeto mantém a divisão oficial entre treino e teste por participante. Uma parte dos participantes do conjunto de treino foi reservada para validação, sem misturar participantes entre os diferentes conjuntos.

Foram utilizadas as seguintes ferramentas:
- Python
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- PyTorch

Os modelos foram treinados e avaliados utilizando métricas como Accuracy, Macro-Precision, Macro-Recall e Macro-F1.

## 4. Resultados

Os resultados obtidos no conjunto de teste foram os seguintes:

| Modelo | Accuracy | Macro-F1 |
|---|---:|---:|
| MLP | 94,30% | 94,26% |
| Random Forest | 93,04% | 92,65% |
| CNN 1D | 90,70% | 90,65% |

O MLP apresentou o melhor desempenho no conjunto de teste, enquanto a CNN 1D obteve o melhor resultado durante a validação.

A análise das matrizes de confusão permitiu identificar algumas dificuldades na distinção entre atividades com padrões semelhantes, especialmente entre sentar e permanecer de pé.

## 5. Estrutura do repositório

- `Projeto_ML2_UCI_HAR.ipynb` — Notebook com a implementação, treino, avaliação e comparação dos modelos.
- `Relatorio_UCI_HAR_ML2.docx` — Relatório com a descrição do projeto, metodologia e análise dos resultados.
- `README.md` — Apresentação e documentação do projeto.

## 6. Como executar o projeto

O notebook foi desenvolvido para ser executado no Google Colab.

1. Abrir o notebook `Projeto_ML2_UCI_HAR.ipynb`.
2. Executar as células pela ordem apresentada, desde o início até ao fim.
3. Aguardar pelo carregamento e preparação do dataset.
4. Aguardar pelo treino e avaliação dos três modelos.
5. Consultar os resultados, gráficos e matrizes de confusão.

## 7. Conclusão

Com este projeto foi possível comparar três abordagens diferentes de classificação de atividades humanas.

Os resultados mostraram que o MLP apresentou o melhor desempenho no conjunto de teste, seguido do Random Forest e da CNN 1D.

Este trabalho permitiu aplicar conceitos de Machine Learning e Deep Learning, explorar dados provenientes de sensores e analisar o comportamento de diferentes modelos de classificação.

## 8. Referência

Reyes-Ortiz, J. et al. (2013). *Human Activity Recognition Using Smartphones*. UCI Machine Learning Repository.

https://doi.org/10.24432/C54S4K
