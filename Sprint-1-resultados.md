**Histórico de Revisão**

**Data** | **Versão** | **Descrição** | **Autor(es)**
---------|------------|---------------|---------------
10/10/2017 | 0.1      | Introdução ao documento | Gustavo Lopes
10/10/2017 | 0.2      | Métricas | Mateus Andrade

# Resultados da Sprint 1


## Quadro de presença das Dailies

**Integrante / Dia** | **02/10** | **03/10** | **04/10** | **05/10** | **06/10** | **07/10** | **08/10**
---------|---|---|---|---|---|---|---
Gustavo Lopes | :white_check_mark:  | :white_check_mark:| :white_check_mark: | :white_check_mark:| :white_check_mark:| :white_check_mark:|:white_check_mark: |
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

![Velocity](https://i.imgur.com/gmxjEnL.png)

O velocity da Sprint 1 foi de 23 pontos, a evolução desse valor vai ser visualizado ao decorrer das sprints futuras.

## Retrospectiva

![Quadro de Retrospectiva](https://i.imgur.com/ZXYdGse.png)

### Ações tomadas

* Em relação a demora para iniciar tarefas ,durante a sprint review, foi-se discutido a importância de iniciar as tarefas mais cedos, e já foi alertado para o Scrum Master tomar atitudes de forma que a equipe se concientize de forma a codificar e resolver as Issues levantadas para entrega ou reconhecimento de problemas de forma antecipada. 

* Em relação a dificuldade com componetização, testes de front-end e as pendências(refletidas apenas nas tarefas de front-end), foi-se decidido aumentar a quantidade de estudo e buscar voluntários que entendem melhor de VueJS para dar dicas sobre essas dificuldades. 

* Em relação a comunicação com o PO, foi proposto o envio de relatórios semanais, além de um encontro presencial semanal na sede da GigaCandanga.

## Cobertura de Testes

Foi proposto que para se obter um produto de qualidade, a cobertura de testes tem que estar acima de 90%. Abaixo estão descritos os relatórios da ferramenta Coveralls em relação aos repositórios de front-end e back-end.

A cobertura do back-end está em 100%, a facilidade na realização das tarefas desse repositório facilitou atingir tal objetivo.

![Coveralls API](https://i.imgur.com/DohSU55.png)

A cobertura do front-end está abaixo de 5%, o que é o mesmo valor desde a Relase 01, isso se deve a dificuldade em realizar os testes com a tecnologia como foi discutido no quadro de retrospectiva da sprint, além de que nenhuma tarefa de front-end foi entregue nessa sprint. O objetivo é melhorar esse aspecto compensando essas dívidas técnicas nas próximas sprints.

![Coveralls Front-end](https://i.imgur.com/x3h4GZm.png)

## Métricas

Nesta Sprint foram coletadas as métricas de acordo com o fechamento da tag `v1.1` da API com a ferramenta [Pylint](https://www.pylint.org/), a ferramenta gera métricas de acordo com o PEP8 e outras métricas relacionadas. O projeto do front-end não foram geradas métricas devido as regras serem definidas no momento da compilação se não estiver de acordo o projeto não é compilado e não foram geradas métricas relevantes de acordo com a ferramenta `eslint-metrics`, então será desconsiderada a partir desta sprint a parte do front-end uma vez que o projeto está totalmente de acordo com as regras definidas.

Métricas da API geradas de acordo com a tag `v1.1`

```
Report
======
739 statements analysed.

Statistics by type
------------------

+---------+-------+-----------+-----------+------------+---------+
|type     |number |old number |difference |%documented |%badname |
+=========+=======+===========+===========+============+=========+
|module   |76     |76         |=          |27.63       |22.37    |
+---------+-------+-----------+-----------+------------+---------+
|class    |105    |105        |=          |0.00        |0.00     |
+---------+-------+-----------+-----------+------------+---------+
|method   |22     |22         |=          |0.00        |50.00    |
+---------+-------+-----------+-----------+------------+---------+
|function |2      |2          |=          |0.00        |0.00     |
+---------+-------+-----------+-----------+------------+---------+

Raw metrics
-----------

+----------+-------+------+---------+-----------+
|type      |number |%     |previous |difference |
+==========+=======+======+=========+===========+
|code      |1275   |64.10 |NC       |NC         |
+----------+-------+------+---------+-----------+
|docstring |215    |10.81 |NC       |NC         |
+----------+-------+------+---------+-----------+
|comment   |120    |6.03  |NC       |NC         |
+----------+-------+------+---------+-----------+
|empty     |379    |19.05 |NC       |NC         |
+----------+-------+------+---------+-----------+

Duplication
-----------

+-------------------------+-------+---------+-----------+
|                         |now    |previous |difference |
+=========================+=======+=========+===========+
|nb duplicated lines      |217    |217      |=          |
+-------------------------+-------+---------+-----------+
|percent duplicated lines |11.813 |11.813   |=          |
+-------------------------+-------+---------+-----------+

Messages by category
--------------------

+-----------+-------+---------+-----------+
|type       |number |previous |difference |
+===========+=======+=========+===========+
|convention |363    |363      |=          |
+-----------+-------+---------+-----------+
|refactor   |53     |53       |=          |
+-----------+-------+---------+-----------+
|warning    |6      |6        |=          |
+-----------+-------+---------+-----------+
|error      |67     |67       |=          |
+-----------+-------+---------+-----------+

% errors / warnings by module
-----------------------------

+---------------------------------------------------+------+--------+---------+-----------+
|module                                             |error |warning |refactor |convention |
+===================================================+======+========+=========+===========+
|ipa.tests                                          |43.28 |16.67   |0.00     |6.34       |
+---------------------------------------------------+------+--------+---------+-----------+
|dgo.tests                                          |14.93 |16.67   |0.00     |12.12      |
+---------------------------------------------------+------+--------+---------+-----------+
|ipa.views                                          |13.43 |0.00    |16.98    |3.03       |
+---------------------------------------------------+------+--------+---------+-----------+
|underground_box.tests                              |8.96  |0.00    |0.00     |6.89       |
+---------------------------------------------------+------+--------+---------+-----------+
|emendation_box.views                               |4.48  |0.00    |5.66     |1.10       |
+---------------------------------------------------+------+--------+---------+-----------+
|dgo.views                                          |4.48  |0.00    |5.66     |1.10       |
+---------------------------------------------------+------+--------+---------+-----------+
|emendation_box.tests                               |2.99  |33.33   |0.00     |1.93       |
+---------------------------------------------------+------+--------+---------+-----------+
|underground_box.views                              |2.99  |0.00    |3.77     |0.83       |
+---------------------------------------------------+------+--------+---------+-----------+
|sigi_op.views                                      |1.49  |16.67   |1.89     |1.93       |
+---------------------------------------------------+------+--------+---------+-----------+
|uplink.views                                       |1.49  |0.00    |1.89     |0.55       |
+---------------------------------------------------+------+--------+---------+-----------+
|technical_reserve.views                            |1.49  |0.00    |1.89     |0.55       |
+---------------------------------------------------+------+--------+---------+-----------+
|uplink.tests                                       |0.00  |16.67   |0.00     |0.28       |
+---------------------------------------------------+------+--------+---------+-----------+
|uplink.migrations.0001_initial                     |0.00  |0.00    |24.53    |1.10       |
+---------------------------------------------------+------+--------+---------+-----------+
|ipa.serializers                                    |0.00  |0.00    |13.21    |11.29      |
+---------------------------------------------------+------+--------+---------+-----------+
|emendation_box.serializers                         |0.00  |0.00    |5.66     |2.20       |
+---------------------------------------------------+------+--------+---------+-----------+
|dgo.serializers                                    |0.00  |0.00    |5.66     |2.20       |
+---------------------------------------------------+------+--------+---------+-----------+
|sigi_op.serializers                                |0.00  |0.00    |5.66     |1.93       |
+---------------------------------------------------+------+--------+---------+-----------+
|underground_box.serializers                        |0.00  |0.00    |3.77     |3.58       |
+---------------------------------------------------+------+--------+---------+-----------+
|technical_reserve.serializers                      |0.00  |0.00    |1.89     |1.10       |
+---------------------------------------------------+------+--------+---------+-----------+
|uplink.serializers                                 |0.00  |0.00    |1.89     |0.83       |
+---------------------------------------------------+------+--------+---------+-----------+
|ipa.migrations.0001_initial                        |0.00  |0.00    |0.00     |3.86       |
+---------------------------------------------------+------+--------+---------+-----------+
|ipa.models                                         |0.00  |0.00    |0.00     |2.75       |
+---------------------------------------------------+------+--------+---------+-----------+
|emendation_box.migrations.0001_initial             |0.00  |0.00    |0.00     |2.75       |
+---------------------------------------------------+------+--------+---------+-----------+
|ipa.migrations.0002_generator_nobreak_switch       |0.00  |0.00    |0.00     |2.48       |
+---------------------------------------------------+------+--------+---------+-----------+
|ipa.urls                                           |0.00  |0.00    |0.00     |1.65       |
+---------------------------------------------------+------+--------+---------+-----------+
|dgo.migrations.0002_auto_20171011_1944             |0.00  |0.00    |0.00     |1.65       |
+---------------------------------------------------+------+--------+---------+-----------+
|emendation_box.urls                                |0.00  |0.00    |0.00     |1.38       |
+---------------------------------------------------+------+--------+---------+-----------+
|underground_box.urls                               |0.00  |0.00    |0.00     |1.10       |
+---------------------------------------------------+------+--------+---------+-----------+
|technical_reserve.migrations.0001_initial          |0.00  |0.00    |0.00     |1.10       |
+---------------------------------------------------+------+--------+---------+-----------+
|emendation_box.models                              |0.00  |0.00    |0.00     |1.10       |
+---------------------------------------------------+------+--------+---------+-----------+
|dgo.urls                                           |0.00  |0.00    |0.00     |1.10       |
+---------------------------------------------------+------+--------+---------+-----------+
|dgo.models                                         |0.00  |0.00    |0.00     |1.10       |
+---------------------------------------------------+------+--------+---------+-----------+
|uplink.urls                                        |0.00  |0.00    |0.00     |0.83       |
+---------------------------------------------------+------+--------+---------+-----------+
|uplink.migrations.0005_auto_20170923_2141          |0.00  |0.00    |0.00     |0.83       |
+---------------------------------------------------+------+--------+---------+-----------+
|uplink.migrations.0004_auto_20170923_2140          |0.00  |0.00    |0.00     |0.83       |
+---------------------------------------------------+------+--------+---------+-----------+
|uplink.migrations.0003_auto_20170923_2138          |0.00  |0.00    |0.00     |0.83       |
+---------------------------------------------------+------+--------+---------+-----------+
|uplink.migrations.0002_auto_20170923_2134          |0.00  |0.00    |0.00     |0.83       |
+---------------------------------------------------+------+--------+---------+-----------+
|underground_box.models                             |0.00  |0.00    |0.00     |0.83       |
+---------------------------------------------------+------+--------+---------+-----------+
|underground_box.migrations.0002_auto_20170922_0028 |0.00  |0.00    |0.00     |0.83       |
+---------------------------------------------------+------+--------+---------+-----------+
|underground_box.migrations.0001_initial            |0.00  |0.00    |0.00     |0.83       |
+---------------------------------------------------+------+--------+---------+-----------+
|emendation_box.migrations.0005_auto_20170923_1821  |0.00  |0.00    |0.00     |0.83       |
+---------------------------------------------------+------+--------+---------+-----------+
|emendation_box.migrations.0004_auto_20170923_1715  |0.00  |0.00    |0.00     |0.83       |
+---------------------------------------------------+------+--------+---------+-----------+
|emendation_box.migrations.0003_auto_20170923_1705  |0.00  |0.00    |0.00     |0.83       |
+---------------------------------------------------+------+--------+---------+-----------+
|emendation_box.migrations.0002_auto_20170923_1658  |0.00  |0.00    |0.00     |0.83       |
+---------------------------------------------------+------+--------+---------+-----------+
|dgo.migrations.0001_initial                        |0.00  |0.00    |0.00     |0.83       |
+---------------------------------------------------+------+--------+---------+-----------+
|uplink.models                                      |0.00  |0.00    |0.00     |0.55       |
+---------------------------------------------------+------+--------+---------+-----------+
|uplink.apps                                        |0.00  |0.00    |0.00     |0.55       |
+---------------------------------------------------+------+--------+---------+-----------+
|underground_box.apps                               |0.00  |0.00    |0.00     |0.55       |
+---------------------------------------------------+------+--------+---------+-----------+
|technical_reserve.models                           |0.00  |0.00    |0.00     |0.55       |
+---------------------------------------------------+------+--------+---------+-----------+
|technical_reserve.apps                             |0.00  |0.00    |0.00     |0.55       |
+---------------------------------------------------+------+--------+---------+-----------+
|sigi_op.urls                                       |0.00  |0.00    |0.00     |0.55       |
+---------------------------------------------------+------+--------+---------+-----------+
|sigi_op.settings                                   |0.00  |0.00    |0.00     |0.55       |
+---------------------------------------------------+------+--------+---------+-----------+
|ipa.apps                                           |0.00  |0.00    |0.00     |0.55       |
+---------------------------------------------------+------+--------+---------+-----------+
|emendation_box.apps                                |0.00  |0.00    |0.00     |0.55       |
+---------------------------------------------------+------+--------+---------+-----------+
|dgo.apps                                           |0.00  |0.00    |0.00     |0.55       |
+---------------------------------------------------+------+--------+---------+-----------+
|technical_reserve.tests                            |0.00  |0.00    |0.00     |0.28       |
+---------------------------------------------------+------+--------+---------+-----------+
|technical_reserve.admin                            |0.00  |0.00    |0.00     |0.28       |
+---------------------------------------------------+------+--------+---------+-----------+
|sigi_op.wsgi                                       |0.00  |0.00    |0.00     |0.28       |
+---------------------------------------------------+------+--------+---------+-----------+


Messages
--------

+-----------------------+------------+
|message id             |occurrences |
+=======================+============+
|missing-docstring      |184         |
+-----------------------+------------+
|no-member              |67          |
+-----------------------+------------+
|invalid-name           |65          |
+-----------------------+------------+
|bad-continuation       |45          |
+-----------------------+------------+
|line-too-long          |31          |
+-----------------------+------------+
|bad-whitespace         |21          |
+-----------------------+------------+
|too-few-public-methods |20          |
+-----------------------+------------+
|too-many-ancestors     |19          |
+-----------------------+------------+
|duplicate-code         |13          |
+-----------------------+------------+
|wrong-import-order     |12          |
+-----------------------+------------+
|unused-import          |4           |
+-----------------------+------------+
|trailing-whitespace    |3           |
+-----------------------+------------+
|wrong-import-position  |1           |
+-----------------------+------------+
|unused-variable        |1           |
+-----------------------+------------+
|ungrouped-imports      |1           |
+-----------------------+------------+
|protected-access       |1           |
+-----------------------+------------+
|no-else-return         |1           |
+-----------------------+------------+

--------------------------------------------------------------------
Your code has been rated at -0.24/10 (previous run: -0.24/10, +0.00)
```