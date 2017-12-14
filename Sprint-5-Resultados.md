**Histórico de Revisão**

**Data** | **Versão** | **Descrição** | **Autor(es)**
---------|------------|---------------|---------------
07/11/2017 | 0.1      | Inicio do documento | Mateus Andrade

# Resultados da Sprint 5

## Quadro de presença das Dailies

**Integrante / Dia** | **31/10** | **01/11** | **02/11** | **03/11** | **04/11** | **05/11** | **06/11**
---------|---|---|---|---|---|---|---
Gustavo Lopes | :white_check_mark:  | :white_check_mark:| :white_check_mark: | :white_check_mark:| :white_check_mark:| :white_check_mark:|:white_check_mark: |
Harrison Pedro | :white_check_mark:  |:white_check_mark: | :white_check_mark: | :x: | :white_check_mark:| :x: | :white_check_mark: |
Guilherme Sant'Ana | :x: | :x: | :white_check_mark: |:white_check_mark:| :white_check_mark:|:white_check_mark: | :white_check_mark: |
Felipe Osório | :x:  | :x: | :x: | :white_check_mark:| :white_check_mark:| :x:| :white_check_mark:|
Mateus Andrade | :x:  |:white_check_mark: | :x: |:white_check_mark:| :white_check_mark: | :x: | :white_check_mark: |
Filipe Toyoshima | :white_check_mark:  |:white_check_mark: | :white_check_mark: | :white_check_mark:| :white_check_mark:| :white_check_mark:| :white_check_mark:|
Gabriel Alves | :x:  |:x: | :x: |:white_check_mark: | :white_check_mark: | :x: |:white_check_mark: |
Lucas Vitor | :white_check_mark:  | :white_check_mark:| :white_check_mark: | :white_check_mark:| :white_check_mark:| :white_check_mark:|:white_check_mark: |
Andrew Lucas | :white_check_mark:  |:white_check_mark: | :white_check_mark: | :white_check_mark:| :white_check_mark:| :white_check_mark: | :white_check_mark: |
Eduardo Lima | :white_check_mark:  |:white_check_mark: |:white_check_mark:  |:white_check_mark: |:white_check_mark: | :white_check_mark: | :white_check_mark: |
João Pedro | :x:  | :x: | :white_check_mark: |:white_check_mark: | :x: |:x: | :x: |
William Almeida | :white_check_mark: | :x: | :white_check_mark: |:white_check_mark: | :x: |:white_check_mark:| :white_check_mark:|

## Status das Histórias de usuário planejadas

A seguir estão descritos os quadros em relação as histórias planejadas para a Sprint.

**Histórias de Usuário** | **Status** |
---------|------------|
US38 | <ul> <li> __Concluído__ </li> </ul> |
US37 | <ul> <li> __Concluído__ </li> </ul> |
US32 | <ul> <li> __Concluído__ </li> </ul> |
US36 | <ul> <li> __Não Concluído__ </li> </ul> |
US35 | <ul> <li> __Não Concluído__ </li> </ul> |
TS02 | <ul> <li> __Não Concluído__ </li> </ul> |

__Pontos entregues: 14/23__

## Burndown

<img src="burndown_sprint5.png" alt="Burndown Sprint 5">

## Velocity

<img src="https://i.imgur.com/XUVFL08.png" alt="Velocity Sprint 5">

## Retrospectiva

### Pontos positivos:

- Comunicação com o cliente
- Comunicação da equipe
- Melhoria em relação a sprint passada

### Pontos negativos:

- A equipe não está trabalhando 10 horas
- Dificuldades com pareamento
- Histórias complexas
- Histórias não concluídas
- Deploy
- Projeto desandando
- Modelo Entitade - Relacionamento errado
- Simpósio de segurança
- Requisitos errados

### Pontos a melhorar:

- Levar o projeto a sério, temos cliente real!
- Implementar testes de aceitação
- Mais reuniões presenciais da equipe
- Continuação de pareamento a histórias incompletas
- Marcar reunião com o técnico da GigaCandanga

## Cobertura de testes

A Sprint terminou com 66% de cobertura de testes na API, houve um aumento não muito significativo devido a US 38 utilizar recursos padrões de usuário providos pelo framework.

```
Name                                           Stmts   Miss  Cover
------------------------------------------------------------------
dgo/__init__.py                                    0      0   100%
dgo/admin.py                                       0      0   100%
dgo/migrations/0001_initial.py                     7      0   100%
dgo/migrations/__init__.py                         0      0   100%
dgo/models.py                                     24     24     0%
dgo/serializers.py                                25      0   100%
dgo/views.py                                      19      0   100%
gbic/__init__.py                                   0      0   100%
gbic/admin.py                                      0      0   100%
gbic/models.py                                     7      7     0%
gbic/serializers.py                               10      0   100%
gbic/views.py                                      9      0   100%
ipa/__init__.py                                    0      0   100%
ipa/admin.py                                       0      0   100%
ipa/migrations/0001_initial.py                     8      0   100%
ipa/migrations/__init__.py                         0      0   100%
ipa/models.py                                     49     49     0%
ipa/serializers.py                                54      0   100%
ipa/views.py                                      56      0   100%
sigi_op/__init__.py                                0      0   100%
sigi_op/serializers.py                            16      0   100%
sigi_op/settings.py                               28     28     0%
technical_reserve/__init__.py                      0      0   100%
technical_reserve/admin.py                         1      1     0%
technical_reserve/migrations/0001_initial.py       6      0   100%
technical_reserve/migrations/__init__.py           0      0   100%
technical_reserve/models.py                        7      7     0%
technical_reserve/serializers.py                   6      0   100%
technical_reserve/views.py                         7      0   100%
underground_box/__init__.py                        0      0   100%
underground_box/admin.py                           0      0   100%
underground_box/migrations/0001_initial.py         7      0   100%
underground_box/migrations/__init__.py             0      0   100%
underground_box/models.py                         13     13     0%
underground_box/serializers.py                    15      0   100%
underground_box/views.py                          10      0   100%
------------------------------------------------------------------
TOTAL                                            384    129    66%
----------------------------------------------------------------------
Ran 34 tests in 0.156s
```

O projeto do front-end terminou com 38% de cobertura, mesma taxa da sprint anterior.

```
=============================== Coverage summary ===============================
Statements   : 40% ( 96/240 )
Branches     : 11.11% ( 2/18 )
Functions    : 28% ( 7/25 )
Lines        : 40% ( 96/240 )
================================================================================
```

## Métricas

Nesta Sprint foram coletadas as métricas de acordo com o fechamento da tag `v1.5` da API com a ferramenta [Pylint](https://www.pylint.org/), a ferramenta gera métricas de acordo com o PEP8 e outras métricas relacionadas. O projeto do front-end não foram geradas métricas devido as regras serem definidas no momento da compilação se não estiver de acordo o projeto não é compilado e não foram geradas métricas relevantes de acordo com a ferramenta `eslint-metrics`, então será desconsiderada a partir desta sprint a parte do front-end uma vez que o projeto está totalmente de acordo com as regras definidas.

Métricas da API geradas de acordo com a tag `v1.5`

```
Your code has been rated at 5.08/10 (previous run: 9.63/10, -4.55)
```
