# Detecção de fraude em transações de cartão

Projeto do desafio **Detecção de Anomalias em Transações em Python**, da DIO. O notebook compara regressão logística, Random Forest e XGBoost para decidir quais transações encaminhar à revisão.

## Resultado

O **XGBoost**, com limiar **0,30**, identificou **87 das 98 fraudes** no teste e gerou **85 alertas sobre transações legítimas**. Isso corresponde a recall de 88,78%, precisão de 50,58% e F1 de 0,6444 para a classe de fraude.

## Dados e preparação

A base contém 284.807 transações, das quais 492 são fraudes (0,17%). Marcar tudo como normal daria cerca de 99,83% de acurácia e deixaria passar todas as fraudes. Por isso, o projeto avalia quantas fraudes o modelo detecta (recall), quantos alertas correspondem a fraude (precisão) e como essas duas medidas se equilibram (F1).

O notebook lê o CSV diretamente pela URL. Substituímos Amount por log(1 + Amount), preservando valores iguais a zero. Mantivemos Time e V1 a V28. A coluna Class é o alvo. A divisão estratificada destina cerca de 60% ao treino, 20% à validação e 20% ao teste, com semente 42. Na regressão, o StandardScaler é ajustado no treino dentro de um pipeline. A floresta usa pesos balanceados e o XGBoost testa pesos 1 e 25 para a classe positiva. A configuração do XGBoost escolhida em três dobras pelo recall teve profundidade 3 e peso positivo 25.

[Fonte dos dados usados no desafio](https://storage.googleapis.com/download.tensorflow.org/data/creditcard.csv)

## Comparação no teste

As linhas usam o mesmo limiar de 0,50. AP resume a curva de precisão e recall. VP são fraudes encontradas, FP são compras legítimas sinalizadas e FN são fraudes perdidas.

| Modelo | Limiar | Recall | Precisão | F1 | AP | VP | FP | FN |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| Logística | 0,50 | 64,29% | 82,89% | 0,7241 | 0,7420 | 63 | 13 | 35 |
| Random Forest | 0,50 | 79,59% | 88,64% | 0,8387 | 0,8510 | 78 | 10 | 20 |
| XGBoost | 0,50 | 86,73% | 71,43% | 0,7834 | 0,8422 | 85 | 34 | 13 |

## Escolha do limiar

A escolha do modelo e do limiar aconteceu na validação. O critério foi maior recall, seguido de maior precisão e, persistindo o empate, maior limiar. Para o XGBoost, passar de 0,50 para 0,30 levou o recall de 81,82% a 82,83% e os falsos alertas de 26 a 60. O ponto selecionado foi 0,30. No teste, esse ponto enviou 172 transações para revisão e deixou passar 11 fraudes.

## O que o SHAP mostrou

Em uma amostra aleatória de 500 transações do teste, as maiores contribuições médias absolutas foram de **V4, V14, V10, V12**, em ordem decrescente. Para a análise local, examinamos o primeiro alerta na ordem do teste. A linha de índice 190263 recebeu escore 0,9569, acima do limiar 0,30, e seu rótulo real era **normal**.

As maiores contribuições locais em log-odds foram **V10** (+2,153), **V17** (+1,404), **V12** (+1,157), **V14** (+1,157). O sinal indica se a variável elevou ou reduziu a saída em relação à referência do explicador. O notebook verifica numericamente se as contribuições reconstroem o escore da transação. A anonimização por PCA impede atribuir um significado comercial específico às componentes.

## O que mudou em relação ao roteiro da aula

- Reservamos um conjunto específico de validação para escolher entre os dois limiares nos três modelos.
- Mostramos quantos alertas a equipe teria de revisar e quantas fraudes passariam despercebidas.
- Selecionamos o exemplo SHAP por uma regra reproduzível e conferimos a soma das contribuições.

Esta é uma avaliação retrospectiva com divisão aleatória estratificada. Para estimar o desempenho em um período futuro, seria preciso testar em transações posteriores ao treino.

## Como executar

Abra o notebook abaixo no GitHub para ver as saídas salvas. Para treinar novamente, importe o arquivo no Google Colab e escolha **Ambiente de execução → Executar tudo**. A execução usa CPU e precisa de internet para ler o CSV. O relatório de classificação, as curvas ROC e precisão–recall e os gráficos SHAP aparecem nas próprias células.

[Notebook com código, tabelas e gráficos](deteccao-fraude.ipynb)
