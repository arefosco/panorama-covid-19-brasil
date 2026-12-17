# Panorama da COVID-19 no mundo e no Brasil

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/arefosco/panorama-covid-19-brasil/blob/main/Projeto_Panorama_do_COVID_19_no_Brasil.ipynb)

Análise exploratória dos dados públicos da pandemia compilados pela [Our World in Data](https://github.com/owid/covid-19-data/tree/master/public/data), com recorte para o Brasil. Estudo feito em dezembro de 2022.

## Perguntas
- Quais países lideram em casos e mortes, em números absolutos e por milhão de habitantes?
- Qual a relação entre casos e mortes nos países com mais casos?
- Como casos e mortes evoluíram no Brasil, e quanto tempo passou entre o primeiro caso e a primeira morte?

## Resultados (dados até 30/11/2022)

| Pergunta | Resultado |
|---|---|
| Países com mais casos | Estados Unidos (98,8 mi), Índia (44,7 mi), França (37,9 mi), Alemanha (36,5 mi), Brasil (35,2 mi) |
| Países com mais mortes | Estados Unidos (1.080.444), **Brasil (689.665)**, Índia (530.622), Rússia (384.103), México (330.495) |
| Casos por morte, entre os 5 países com mais casos | Brasil tem a menor razão: **51,08** casos por morte, contra 91,43 nos EUA e 238,25 na França |
| Brasil: primeiro caso e primeira morte | 26/02/2020 e 17/03/2020 |

## Como rodar
Abra o notebook no Colab pelo botão acima, ou rode localmente com Python, pandas, matplotlib e seaborn.

## Limitações
- Fotografia de 30/11/2022: os números mudaram depois disso e o notebook não foi atualizado.
- Análise descritiva, sem modelagem. Casos dependem da testagem de cada país, então comparações entre países são aproximadas.

## Licença
Código sob [MIT](LICENSE). Dados da Our World in Data (CC BY 4.0).
