**Histórico de Revisão**

**Data** | **Versão** | **Descrição** | **Autor(es)**
---------|------------|---------------|---------------
16/10/2017 | 0.1      | Quadro de presença e estrutura do documento | Felipe Osório
17/10/2017 | 0.2      | Status das Histórias, Burndown, Velocity, Retrospectiva e Cobertura de testes | Felipe Osório

# Resultados da Sprint 2

## Quadro de presença das Dailies

**Integrante / Dia** | **09/10** | **10/10** | **11/10** | **12/10** | **13/10** | **14/10** | **15/10**
---------|---|---|---|---|---|---|---
Gustavo Lopes | :white_check_mark:  | :white_check_mark:| :white_check_mark: | :white_check_mark:| :white_check_mark:| :white_check_mark:|:white_check_mark: |
Harrison Pedro | :white_check_mark:  |:white_check_mark: | :x: | :white_check_mark:| :white_check_mark:|:white_check_mark: |:white_check_mark: |
Guilherme Sant'Ana | :white_check_mark:  |:white_check_mark: | :white_check_mark: |:x: | :x:|:white_check_mark: | :white_check_mark:|
Felipe Osório | :white_check_mark:  |:white_check_mark: | :x: | :white_check_mark:| :white_check_mark:| :white_check_mark:| :x:|
Mateus Andrade | :white_check_mark:  |:white_check_mark: | :white_check_mark: |:x: |:white_check_mark: |:x: |:white_check_mark: |
Filipe Toyoshima | :white_check_mark:  |:white_check_mark: | :white_check_mark: | :white_check_mark:| :white_check_mark:| :white_check_mark:| :white_check_mark:|
Gabriel Alves | :white_check_mark:  |:white_check_mark: | :x: |:white_check_mark: | :white_check_mark: |:x: |:white_check_mark: |
Lucas Vitor | :white_check_mark:  | :white_check_mark:| :x: | :white_check_mark:| :white_check_mark:| :white_check_mark:|:white_check_mark: |
Andrew Lucas | :white_check_mark:  |:white_check_mark: | :white_check_mark: | :white_check_mark:| :white_check_mark:| :white_check_mark:| :white_check_mark: |
Eduardo Lima | :white_check_mark:  |:white_check_mark: |:white_check_mark:  |:white_check_mark: |:white_check_mark: | :x:| :x:|
João Pedro | :white_check_mark:  | :white_check_mark:| :x: |:white_check_mark: |:x: |:white_check_mark: |:x: |
William Almeida | :white_check_mark:  | :x: | :white_check_mark: |:white_check_mark: | :x:|:x: | :x:|

## Status das Histórias de usuário planejadas

A seguir estão descritos os quadros em relação as histórias planejadas para a Sprint.

**Histórias de Usuário** | **Status** |
---------|------------|
US01 | <ul> <li> Front-end: __Concluído__</li> </ul>     |
US02 | <ul> <li> Front-end: __Concluído__</li> </ul>      |
US08 | <ul> <li> Front-end: __Concluído__</li> </ul>    |
US09 | <ul> <li> Back-end: __Concluído__ </li> <li> Front-end: __Concluído__</li> </ul>      |
US27 | <ul> <li> Back-end: __Concluído__ </li> <li> Front-end: __Concluído__</li> </ul>      |
US25 | <ul> <li> __Não Concluído__ </li> </ul> |
TS02 | <ul> <li> __Não Concluído__ </li> </ul> |

__Pontos entregues: 31/37__

## Burndown

![Burndown](https://i.imgur.com/bnw5q8Q.png)

## Velocity

![Velocity](https://i.imgur.com/wYPfl0f.png)

## Retrospectiva

![Retrospectiva](https://i.imgur.com/1nxOcjz.png)

## Cobertura de Testes

A cobertura de testes do backend permance em 100%.

![BackEnd](https://imgur.com/z19JB9j.png)

A cobertura de testes do front aumentou pois foi possível realizar o teste das requisições GET, mas somente foram testado nesse quesito os componentes que foram desenvolvidos durante essa sprint.

![FrontEnd](https://imgur.com/9OmLVNf.png)

## Métricas

Nesta Sprint foram coletadas as métricas de acordo com o fechamento da tag `v1.2` da API com a ferramenta [Pylint](https://www.pylint.org/), a ferramenta gera métricas de acordo com o PEP8 e outras métricas relacionadas. O projeto do front-end não foram geradas métricas devido as regras serem definidas no momento da compilação se não estiver de acordo o projeto não é compilado e não foram geradas métricas relevantes de acordo com a ferramenta `eslint-metrics`, então será desconsiderada a partir desta sprint a parte do front-end uma vez que o projeto está totalmente de acordo com as regras definidas.

Métricas da API geradas de acordo com a tag `v1.2`

```
------------------------------------------------------------------
Your code has been rated at 5.12/10 (previous run: 5.12/10, +0.00)
```
