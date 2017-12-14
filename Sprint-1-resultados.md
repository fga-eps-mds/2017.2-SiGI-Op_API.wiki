**Histórico de Revisão**

**Data** | **Versão** | **Descrição** | **Autor(es)**
---------|------------|---------------|---------------
10/10/2017 | 0.1      | Introdução ao documento | Gustavo Lopes
10/10/2017 | 0.2      | Métricas | Mateus Andrade

# Resultados da Sprint 1


## Quadro de presença das Dailies

**Integrante / Dia** | **02/10** | **03/10** | **04/10** | **05/10** | **06/10** | **07/10** | **08/10**
---------|---|---|---|---|---|---|---
Gustavo Lopes | :white_check_mark:  | :white_check_mark:| :white_check_mark: | :white_check_mark:| :white_check_mark:| :white_check_mark: |:white_check_mark: |
Harrison Pedro | :white_check_mark:  |:white_check_mark: | :white_check_mark: | :white_check_mark:| :white_check_mark:|:white_check_mark: |:x: |
Guilherme Sant'Ana | :white_check_mark:  |:white_check_mark: | :white_check_mark: |:white_check_mark: | :x:|:x: | :white_check_mark:|
Felipe Osório | :white_check_mark:  |:white_check_mark: | :white_check_mark: | :white_check_mark:| :white_check_mark:| :x:| :white_check_mark:|
Mateus Andrade | :white_check_mark:  |:white_check_mark: | :white_check_mark: |:white_check_mark: |:white_check_mark: |:x: |:x: |
Filipe Toyoshima | :white_check_mark:  |:white_check_mark: | :white_check_mark: | :white_check_mark:| :white_check_mark:| :white_check_mark:| :white_check_mark:|
Gabriel Alves | :white_check_mark:  |:white_check_mark: | :white_check_mark: |:white_check_mark: | :white_check_mark: |:x: |:x: |
Lucas Vitor | :white_check_mark:  | :white_check_mark:| :white_check_mark: | :white_check_mark:| :white_check_mark:| :white_check_mark:|:x: |
Andrew Lucas | :white_check_mark:  |:white_check_mark: | :white_check_mark: | :white_check_mark:| :white_check_mark:| :white_check_mark:| :white_check_mark: |
Eduardo Lima | :white_check_mark:  |:white_check_mark: |:white_check_mark:  |:white_check_mark: |:white_check_mark: | :white_check_mark:| :x:|
João Pedro | :white_check_mark:  | :white_check_mark:| :white_check_mark: |:white_check_mark: |:white_check_mark: |:white_check_mark: |:x: |
William Almeida | :white_check_mark:  | :white_check_mark: | :white_check_mark: |:white_check_mark: | :white_check_mark:|:white_check_mark: | :white_check_mark:|

## Status das Histórias de usuário planejadas

A seguir estão descritos os quadros em relação as histórias planejadas para a Sprint, onde algumas histórias foram quebradas em tarefas de back-end e front-end.

**Histórias de Usuário** | **Status** |
---------|------------|
US01 | <ul> <li> Back-end: __Concluído__ </li> <li> Front-end: __Não Concluído__</li> </ul>     |
US02 | <ul> <li> Back-end: __Concluído__ </li> <li> Front-end: __Não Concluído__</li> </ul>      |
US03 | <ul> <li> Back-end: __Concluído__ </li> <li> Front-end: __Não Concluído__</li> </ul>    |
US08 | <ul> <li> Back-end: __Concluído__ </li> <li> Front-end: __Não Concluído__</li> </ul>      |
US20 | __Não Concluído__     |
US25 | <ul> <li> Back-end: __Concluído__ </li> <li> Front-end: __Não Concluído__</li> </ul>      |
TS02 |  <ul> <li> Back-end: __Concluído__ </li> <li> Front-end: __Não Concluído__</li> </ul>     |
TS04 |   __Concluído__   |

__Pontos entregues: 23/49__

## Burndown

![Burndown](https://i.imgur.com/eBjUqsV.png)

## Velocity

![Velocity](https://i.imgur.com/A1qfUfJ.png)

O velocity da Sprint 1 foi de 23 pontos, a evolução desse valor vai ser visualizado ao decorrer das sprints futuras.

## Retrospectiva

![Quadro de Retrospectiva](https://i.imgur.com/ZXYdGse.png)

### Ações tomadas

* Em relação a demora para iniciar tarefas ,durante a sprint review, foi-se discutido a importância de iniciar as tarefas mais cedos, e já foi alertado para o Scrum Master tomar atitudes de forma que a equipe se concientize de forma a codificar e resolver as Issues levantadas para entrega ou reconhecimento de problemas de forma antecipada. 

* Em relação a dificuldade com componetização, testes de front-end e as pendências(refletidas apenas nas tarefas de front-end), foi-se decidido aumentar a quantidade de estudo e buscar voluntários que entendem melhor de VueJS para dar dicas sobre essas dificuldades. 

* Em relação a comunicação com o PO, foi proposto o envio de relatórios semanais, além de um encontro presencial semanal na sede da GigaCandanga.

## Cobertura de Testes

Foi proposto que para se obter um produto de qualidade, a cobertura de testes tem que estar acima de 90%. Abaixo estão descritos os relatórios da ferramenta Coveralls em relação aos repositórios de front-end e back-end.

A cobertura do back-end está em 65%, faltando testar apenas as models presents nos apps.

![Cobertura API](https://i.imgur.com/KCaFQQL.png)

A cobertura do front-end está abaixo de 5%, o que é o mesmo valor desde a Relase 01, isso se deve a dificuldade em realizar os testes com a tecnologia como foi discutido no quadro de retrospectiva da sprint, além de que nenhuma tarefa de front-end foi entregue nessa sprint. O objetivo é melhorar esse aspecto compensando essas dívidas técnicas nas próximas sprints.

![Coveralls Front-end](https://i.imgur.com/x3h4GZm.png)

## Métricas

Nesta Sprint foram coletadas as métricas de acordo com o fechamento da tag `v1.4` da API com a ferramenta [Pylint](https://www.pylint.org/), a ferramenta gera métricas de acordo com o PEP8 e outras métricas relacionadas. O projeto do front-end não foram geradas métricas devido as regras serem definidas no momento da compilação se não estiver de acordo o projeto não é compilado e não foram geradas métricas relevantes de acordo com a ferramenta `eslint-metrics`, então será desconsiderada a partir desta sprint a parte do front-end uma vez que o projeto está totalmente de acordo com as regras definidas.

Métricas da API geradas de acordo com a tag `v1.4`

```
Your code has been rated at 9.64/10 (previous run: 5.10/10, +4.54)
```