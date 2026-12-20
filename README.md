# MVP — Análise de Dados e Boas Práticas: consumo de combustível (Auto MPG)

Trabalho de MVP da Especialização em Data Science e Analytics (PUC-Rio).

Análise exploratória e pré-processamento da base **Auto MPG**, preparando os dados para um futuro modelo de regressão do consumo de combustível (`mpg`). Conforme descrito no enunciado, o trabalho não inclui treinamento de modelos se encerra no pré-processamento dos dados.

**Autor:** Rafael Pereira Kox
**Matrícula:** 4052025000448

## Acesso rápido
- **Notebook no Colab:** https://colab.research.google.com/drive/1vEmlELx0gkp0E7o6sYkXDos1WQ9z7y-G?usp=sharing
- **Notebook no repositório:** `MVP_Analise_de_dados_e_boas_praticas.ipynb`

## Problema e perguntas
Cada linha da base representa um modelo de carro em um ano (1970 a 1982). Os modelos podem se repetir conforme o surgimento de novas versões e o lançamento do mesmo modelo em anos distintos. Com a base deseja-se obter a previsão de consumo de veículos inseridos posteriormente com base em características gerais e de performance dos veículos, como peso do veículo, origem (EUA, Europa ou Japão), peso, potência, cilindradas, etc.

As hipóteses que se deseja comprovar estão apresentadas em H1 e H2 e foram discutidas ao longo do notebook.

- **H1:** Carros mais pesados e com maior potência tendem a consumir mais (menor `mpg`).
- **H2:** Carros de diferentes origens (EUA, Europa e Japão) podem apresentar consumos diferentes, mesmo com pesos semelhantes.

## Dados
| Item | Descrição |
|---|---|
| Fonte | [UCI Machine Learning Repository — Auto MPG (id 9)](https://archive.ics.uci.edu/dataset/9/auto+mpg) |
| Período | Modelos de 1970 a 1982 |
| Tamanho | 398 registros e 9 variáveis |
| Licença | CC BY 4.0 |

O notebook conta com features de identificação, qualitativas e quantitativas. O dicionário completo das variáveis está na seção 2.2 do notebook.

## Estrutura do notebook
1. Problema e perguntas
2. Fonte e significado dos dados
3. Ambiente e carregamento
4. Análise exploratória: qualidade, estatísticas, distribuições, correlação e figuras das hipóteses
5. Pré-processamento e decisões
6. Respostas e conclusão
7. Checklist de entrega
8. Referências e declaração de uso de IA

## Pré-processamento
A base foi dividida em treino e teste (80/20) **antes** de qualquer transformação, com `GroupShuffleSplit` agrupado por `car_name`, para que o mesmo modelo de um único carro não apareceria nos dois conjuntos, e seed fixa (`SEED = 42`), evitando que os conjuntos gerados fossem diferentes a cada run.

Conforme explicitado no parágrafo anterior, todas as decisões D1-D5 foram aplicadas apenas no ambiente de treino. A base de testes foi mantida intacta para evitar vazamentos.

| Decisão | Descrição | Versão gerada |
|---|---|---|
| D1 | Exclusão dos carros de 3 e 5 cilindros (1,8% da base) | `treino_D1` |
| D2 | Padronização dos fabricantes extraídos de `car_name` | `treino_D2` |
| D3 | Imputação de `horsepower`: mediana por fabricante+modelo, depois por fabricante e, por fim, geral (comparada com a mediana geral) | `treino_D3` |
| D4 | One-hot encoding de `origin` | `treino_D4` |
| D5 | Padronização (`StandardScaler`) de `displacement`, `horsepower`, `weight` e `acceleration` | `treino_D5` |

## Como executar
1. Abra o notebook pelo link do Colab acima.
2. Use **Ambiente de execução → Executar tudo**. Não é necessário fazer upload de arquivos nem ter credenciais, uma vez que os dados estão disponíveis publicamente na web.
3. Os dados são carregados automaticamente via API (veja a seção 3.3 do notebook).

## Dependências
Python 3 (Colab), `pandas`, `numpy`, `matplotlib`, `seaborn`, `scipy`, `scikit-learn` e `ucimlrepo`. As versões exatas são impressas na seção 3.1 do notebook, onde foram realizadas as instalações e imports de bibliotecas necessárias.

## Uso de IA
Ferramentas de IA foram usadas como apoio em desenvolvimento e correção de códigos e revisões. Os detalhes estão na seção 8 do notebook que criei em vista da presença de uma declaração no checklist presente no item 7.

## Referências
- Quinlan, R. (1993). *Auto MPG* [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5859H
- Documentação de [pandas](https://pandas.pydata.org/docs/), [scikit-learn](https://scikit-learn.org/stable/), [seaborn](https://seaborn.pydata.org/) e [matplotlib](https://matplotlib.org/).
