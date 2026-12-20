# MVP — Análise de Dados e Boas Práticas: consumo de combustível (Auto MPG)

Trabalho de MVP da Especialização em Data Science e Analytics (PUC-Rio).
Análise exploratória e pré-processamento da base **Auto MPG**, preparando os dados para um futuro modelo de regressão do consumo de combustível (`mpg`). O trabalho não inclui treino de modelos.

**Autor:** Rafael Pereira Kox

## Acesso rápido
- **Notebook no Colab:** https://colab.research.google.com/drive/1vEmlELx0gkp0E7o6sYkXDos1WQ9z7y-G?usp=sharing
- **Notebook no repositório:** `MVP_Analise_de_dados_e_boas_praticas.ipynb`

## Problema e perguntas
Cada linha da base representa um modelo de carro em um ano-modelo (1970 a 1982), com características como peso, potência, cilindros e origem.

- **H1:** Carros mais pesados e com maior potência tendem a consumir mais (menor `mpg`).
- **H2:** Carros de diferentes origens (EUA, Europa e Japão) podem apresentar consumos diferentes, mesmo com peso semelhante.

## Dados
| Item | Descrição |
|---|---|
| Fonte | [UCI Machine Learning Repository — Auto MPG (id 9)](https://archive.ics.uci.edu/dataset/9/auto+mpg) |
| Período | Modelos de 1970 a 1982 |
| Tamanho | 398 registros e 9 variáveis (6 ausências em `horsepower`) |
| Licença | CC BY 4.0 |
| Recorte | Carros de 3 e 5 cilindros excluídos do treino (decisão D1) |

O dicionário completo das variáveis está na seção 2.2 do notebook.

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
A base foi dividida em treino e teste (80/20) **antes** de qualquer transformação, com `GroupShuffleSplit` agrupado por `car_name` e semente fixa (`SEED = 42`). Assim, o mesmo modelo de carro não aparece nos dois conjuntos. Todos os parâmetros foram aprendidos só no treino, e o teste foi preservado sem alterações.

| Decisão | Descrição | Versão gerada |
|---|---|---|
| D1 | Exclusão dos carros de 3 e 5 cilindros (1,8% da base) | `treino_D1` |
| D2 | Padronização dos fabricantes extraídos de `car_name` | `treino_D2` |
| D3 | Imputação de `horsepower`: mediana por fabricante+modelo, depois por fabricante e, por fim, geral (comparada com a mediana geral) | `treino_D3` |
| D4 | One-hot encoding de `origin` | `treino_D4` |
| D5 | Padronização (`StandardScaler`) de `displacement`, `horsepower`, `weight` e `acceleration` | `treino_D5` |

## Como executar
1. Abra o notebook pelo link do Colab acima.
2. Use **Ambiente de execução → Executar tudo**. Não é preciso fazer upload de arquivos nem ter credenciais.
3. Os dados são carregados automaticamente (veja a seção 3.3 do notebook).

## Dependências
Python 3 (Colab), `pandas`, `numpy`, `matplotlib`, `seaborn`, `scipy`, `scikit-learn` e `ucimlrepo`. As versões exatas são impressas na seção 3.1 do notebook.

## Uso de IA
Ferramentas de IA foram usadas como apoio em código e revisão. A análise, as interpretações e as conclusões são do autor. Os detalhes estão na seção 8 do notebook.

## Referências
- Quinlan, R. (1993). *Auto MPG* [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5859H
- Documentação de [pandas](https://pandas.pydata.org/docs/), [scikit-learn](https://scikit-learn.org/stable/), [seaborn](https://seaborn.pydata.org/) e [matplotlib](https://matplotlib.org/).
