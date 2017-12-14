**Histórico de Revisão**

**Data** | **Versão** | **Descrição** | **Autor(es)**
---------|------------|---------------|---------------
25/10/2017 | 0.1      | Inicio do documento | Harrison Pedro
25/10/2017 | 0.2      | Retrospectiva | Harrison Pedro

# Resultados da Sprint 3

## Quadro de presença das Dailies

**Integrante / Dia** | **16/10** | **17/10** | **18/10** | **19/10** | **20/10** | **21/10** | **22/10**
---------|---|---|---|---|---|---|---
Gustavo Lopes | :white_check_mark:  | :white_check_mark:| :white_check_mark: | :white_check_mark:| :white_check_mark:| :white_check_mark:|:white_check_mark: |
Harrison Pedro | :white_check_mark:  |:white_check_mark: | :white_check_mark: | :white_check_mark:| :white_check_mark:|:white_check_mark: |:white_check_mark: |
Guilherme Sant'Ana | :x: |:white_check_mark: | :white_check_mark: |:white_check_mark:| :white_check_mark:|:white_check_mark: | :white_check_mark:|
Felipe Osório | :x:  |:white_check_mark: | :white_check_mark: | :white_check_mark:| :white_check_mark:| :x:| :x:|
Mateus Andrade | :white_check_mark:  |:white_check_mark: | :x: |:white_check_mark:|:white_check_mark: |:x: |:x:|
Filipe Toyoshima | :white_check_mark:  |:white_check_mark: | :white_check_mark: | :white_check_mark:| :white_check_mark:| :white_check_mark:| :white_check_mark:|
Gabriel Alves | :white_check_mark:  |:white_check_mark: | :white_check_mark: |:white_check_mark: | :x: |:x: |:x: |
Lucas Vitor | :white_check_mark:  | :white_check_mark:| :white_check_mark: | :white_check_mark:| :white_check_mark:| :white_check_mark:|:white_check_mark: |
Andrew Lucas | :white_check_mark:  |:white_check_mark: | :white_check_mark: | :white_check_mark:| :white_check_mark:| :white_check_mark:| :white_check_mark: |
Eduardo Lima | :white_check_mark:  |:white_check_mark: |:white_check_mark:  |:white_check_mark: |:white_check_mark: | :white_check_mark:| :white_check_mark:|
João Pedro | :white_check_mark:  | :white_check_mark:| :white_check_mark: |:white_check_mark: |:x: |:x: |:x: |
William Almeida | :x: | :white_check_mark: | :white_check_mark: |:white_check_mark: | :white_check_mark:|:white_check_mark:| :white_check_mark:|

## Status das Histórias de usuário planejadas

A seguir estão descritos os quadros em relação as histórias planejadas para a Sprint.

**Histórias de Usuário** | **Status** |
---------|------------|
US03 | <ul> <li> Front-end: __Concluído__</li> </ul>     |
US10 | <ul> <li> Back-end: __Concluído__ </li> <li> Front-end: __Não Concluído__</li> </ul>      |
US11 | <ul> <li> Back-end: __Concluído__ </li> <li> Front-end: __Concluído__</li> </ul>      |
US14 | <ul> <li> Back-end: __Concluído__ </li> <li> Front-end: __Concluído__</li> </ul>    |
US25 | <ul> <li> Front-end: __Concluído__</li> </ul>      |
US27 | <ul> <li> Back-end: __Concluído__ </li> <li> Front-end: __Concluído__</li> </ul>      |
TS01 | <ul> <li> __Não Concluído__ </li> </ul> |
TS02 | <ul> <li> __Não Concluído__ </li> </ul> |
TS05 | <ul> <li> __Concluído__ </li> </ul> |

__Pontos entregues: 30/44__ <p align = "justify">Foi planejado inicialmente para a Sprint __33__ pontos, mas ao decorrer da mesma houve a necessidade de incluir mais historias do Backlog para o Backlog da Sprint. Logo, mais __11__ pontos foram incluidos nessa Sprint, totalizando __44__ pontos. 

## Burndown

![Burndown](https://i.imgur.com/VriXHLl.png)

## Velocity

![Velocity](https://i.imgur.com/JqI2ugE.png)

## Retrospectiva

![Retrospectiva](https://i.imgur.com/JtLCPVJ.png)

## Cobertura de Testes

A cobertura de testes do backend esta em 65%. Faltando apenas realizar os testes das models.

![BackEnd](https://i.imgur.com/idUBSRB.png)

A cobertura de testes do front aumentou, devido a reestrutura dos componentes que facilitou a realizacao dos testes dos mesmos. 

![FrontEnd](https://i.imgur.com/zmJYw16.png)

## Métricas

Nesta Sprint foram coletadas as métricas de acordo com o fechamento da tag `v1.3` da API com a ferramenta [Pylint](https://www.pylint.org/), a ferramenta gera métricas de acordo com o PEP8 e outras métricas relacionadas. O projeto do front-end não foram geradas métricas devido as regras serem definidas no momento da compilação se não estiver de acordo o projeto não é compilado e não foram geradas métricas relevantes de acordo com a ferramenta `eslint-metrics`, então será desconsiderada a partir desta sprint a parte do front-end uma vez que o projeto está totalmente de acordo com as regras definidas.

Métricas da API geradas de acordo com a tag `v1.3`

```
Your code has been rated at 5.10/10
```