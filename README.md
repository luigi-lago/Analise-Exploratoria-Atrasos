# Análise Exploratória: Atrasos em Companhias Aéreas

Trabalho da pós-graduação MBA em Data Science & Advanced Analytics da Faculdade Impacta, entregue em setembro de 2024.
Foi feito em grupo de quatro alunos (nomes na apresentação em PDF). O código e a análise deste repositório foram executados por Luigi Lago.

## Perguntas de pesquisa

1. Quais companhias registram mais atrasos?
2. A rota ou a aeronave influenciam os atrasos?
3. Existe padrão ou tendência nos atrasos (mês, dia, hora)?

## Dados

Voos que partiram dos três aeroportos de Nova York (JFK, LGA e EWR) em 2013: 336.776 voos e 16 colunas, lidos de
`https://raw.githubusercontent.com/JackyP/testing/master/datasets/nycflights.csv`. Os dados não são versionados aqui.

## Conteúdo

| Arquivo | O que é |
|---|---|
| `Notebooks/analise_exploratoria.ipynb` | Notebook original de 2024, mantido como foi entregue |
| `Analise exploratória - Atrasos Aeroportos.pdf` | Apresentação final do grupo (19 slides) |
| `Notebooks/limitacoes_e_reanalise.ipynb` | Complemento de 2026: quantifica as limitações da versão original e refaz as três perguntas |
| `figures/` | Figuras geradas pelo notebook complementar |

A tag `v1.0-impacta` marca o estado do repositório na entrega de 2024.

## Limitações conhecidas da versão original

O notebook original foi mantido sem alterações. Os números abaixo vêm do notebook complementar.

1. **A limpeza mantém só os voos atrasados.** A versão original remove qualquer linha com algum valor negativo.
   Com isso saem todos os voos adiantados e também 35.648 voos que partiram adiantados mas chegaram atrasados.
   Dos 327.346 voos com dados completos, sobram 99.624 (30,4%). O "atraso médio" de 49,3 minutos vale só para
   esse subconjunto. Na base completa, a média é 6,9 minutos e a mediana é -5 minutos.
2. **Os rankings usam amostras pequenas.** A companhia OO, primeira da lista, tem 8 voos na base limpa e 29 na base
   completa. Várias aeronaves no topo têm 1 voo só.
3. **A hora do dia é a hora real de partida, não a programada.** Os "atrasos de 288 minutos às 3h" são voos da noite
   que atrasaram até depois da meia-noite: nenhum voo da base está programado entre 0h e 4h.
4. **O texto diverge da saída em três pontos.** EWR-TYS aparece com 83,58 min no texto e 83,76 na saída; a aeronave
   N545UW do texto é a N452UW da saída; N384HA aparece com 219 min no texto e 270,4 na saída.

## O que muda com a reanálise

Usando a base completa e considerando atrasado o voo que chega 15 minutos ou mais depois do horário:

| Pergunta | Versão original (2024) | Reanálise (2026) |
|---|---|---|
| Companhias | OO e HA no topo pela média | F9 (38,8%), FL (34,7%), YV (32,9%) e EV (32,1%) com as maiores taxas; HA com a menor (12,9%); OO fora por ter 29 voos |
| Rotas | JFK-SDF, EWR-TYS e LGA-TVC no topo | Entre rotas com 100+ voos: EWR-OKC, EWR-TYS e EWR-TUL, perto de 50% de atrasos |
| Aeronaves | Aeronaves com 1 voo no topo | Só aeronaves com 20+ voos entram no ranking |
| Hora do dia | Madrugada com os maiores atrasos | Pela hora programada, o atraso cresce ao longo do dia e chega a cerca de 17-18 min entre 19h e 21h |
| Mês | Junho e julho no topo | Junho, julho e dezembro com as maiores taxas (32% a 34%); setembro com a menor (13,7%) |

Continuam valendo estas limitações: um único ano, três aeroportos e nenhum dado de clima ou de causa do atraso. As associações são descritivas, não causais.

## Como executar

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook Notebooks/
```

O notebook complementar usa apenas pandas, numpy e matplotlib, que já estão em `requirements.txt`.
