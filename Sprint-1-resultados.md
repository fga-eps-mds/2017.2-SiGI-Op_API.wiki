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
************* Module ipa.serializers
C: 44, 0: Wrong hanging indentation (remove 8 spaces).
                    'id',
            |       ^ (bad-continuation)
C: 45, 0: Wrong hanging indentation (remove 8 spaces).
                    'name',
            |       ^ (bad-continuation)
C: 46, 0: Wrong hanging indentation (remove 8 spaces).
                    'phone_number',
            |       ^ (bad-continuation)
C: 47, 0: Wrong hanging indentation (remove 8 spaces).
                    'email',
            |       ^ (bad-continuation)
C: 48, 0: Wrong hanging indentation (remove 8 spaces).
                    'priority',
            |       ^ (bad-continuation)
C: 49, 0: Wrong hanging indentation (remove 8 spaces).
                    'contact_type',
            |       ^ (bad-continuation)
C: 50, 0: Wrong hanging indentation (remove 8 spaces).
                    'ipa_code',
            |       ^ (bad-continuation)
C: 51, 0: Wrong hanging indentation.
                ]
        |   |   ^ (bad-continuation)
C: 60, 0: Wrong hanging indentation (remove 8 spaces).
                    'id',
            |       ^ (bad-continuation)
C: 61, 0: Wrong hanging indentation (remove 8 spaces).
                    'power',
            |       ^ (bad-continuation)
C: 62, 0: Wrong hanging indentation (remove 8 spaces).
                    'manufacturer',
            |       ^ (bad-continuation)
C: 63, 0: Wrong hanging indentation (remove 8 spaces).
                    'patrimony',
            |       ^ (bad-continuation)
C: 64, 0: Wrong hanging indentation (remove 8 spaces).
                    'site',
            |       ^ (bad-continuation)
C: 65, 0: Wrong hanging indentation.
                ]
        |   |   ^ (bad-continuation)
C: 73, 0: Wrong hanging indentation (remove 4 spaces).
                'id',
            |   ^ (bad-continuation)
C: 74, 0: Wrong hanging indentation (remove 4 spaces).
                'power',
            |   ^ (bad-continuation)
C: 75, 0: Wrong hanging indentation (remove 4 spaces).
                'proprietary',
            |   ^ (bad-continuation)
C: 76, 0: Wrong hanging indentation (remove 4 spaces).
                'patrimony_number',
            |   ^ (bad-continuation)
C: 77, 0: Wrong hanging indentation (remove 4 spaces).
                'site_id',
            |   ^ (bad-continuation)
C: 86, 0: Wrong hanging indentation (remove 4 spaces).
                'serial_number',
            |   ^ (bad-continuation)
C: 87, 0: Wrong hanging indentation (remove 4 spaces).
                'fabricant',
            |   ^ (bad-continuation)
C: 88, 0: Wrong hanging indentation (remove 4 spaces).
                'slots_quantity',
            |   ^ (bad-continuation)
C: 89, 0: Wrong hanging indentation (remove 4 spaces).
                'patrimony_number',
            |   ^ (bad-continuation)
C: 90, 0: Wrong hanging indentation (remove 4 spaces).
                'site_id',
            |   ^ (bad-continuation)
C:  1, 0: Missing module docstring (missing-docstring)
C: 10, 0: Missing class docstring (missing-docstring)
C: 11, 4: Missing class docstring (missing-docstring)
R: 11, 4: Too few public methods (0/2) (too-few-public-methods)
C: 19, 0: Missing class docstring (missing-docstring)
C: 20, 4: Missing class docstring (missing-docstring)
R: 20, 4: Too few public methods (0/2) (too-few-public-methods)
C: 31, 0: Missing class docstring (missing-docstring)
C: 32, 4: Missing class docstring (missing-docstring)
R: 32, 4: Too few public methods (0/2) (too-few-public-methods)
C: 37, 0: Missing class docstring (missing-docstring)
C: 39, 4: Missing class docstring (missing-docstring)
R: 39, 4: Too few public methods (0/2) (too-few-public-methods)
C: 54, 0: Missing class docstring (missing-docstring)
C: 56, 4: Missing class docstring (missing-docstring)
R: 56, 4: Too few public methods (0/2) (too-few-public-methods)
C: 68, 0: Missing class docstring (missing-docstring)
C: 70, 4: Missing class docstring (missing-docstring)
R: 70, 4: Too few public methods (0/2) (too-few-public-methods)
C: 81, 0: Missing class docstring (missing-docstring)
C: 83, 4: Missing class docstring (missing-docstring)
R: 83, 4: Too few public methods (0/2) (too-few-public-methods)
C:  6, 0: external import "from sigi_op.serializers import SiteSerializer" should be placed before "from .models import InstitutionType, ParticipantInstitution" (wrong-import-order)
C:  7, 0: external import "from rest_framework import serializers" should be placed before "from .models import InstitutionType, ParticipantInstitution" (wrong-import-order)
************* Module ipa.urls
C:  1, 0: Missing module docstring (missing-docstring)
C:  6, 0: Invalid constant name "site" (invalid-name)
C: 11, 0: Invalid constant name "site_detail" (invalid-name)
C: 18, 0: Invalid constant name "sitetype" (invalid-name)
C: 25, 0: Invalid constant name "nobreak" (invalid-name)
C: 30, 0: Invalid constant name "switch" (invalid-name)
************* Module ipa.models
C:  1, 0: Missing module docstring (missing-docstring)
C:  7, 0: Missing class docstring (missing-docstring)
C: 11, 0: Missing class docstring (missing-docstring)
C: 16, 0: Missing class docstring (missing-docstring)
C: 20, 0: Missing class docstring (missing-docstring)
C: 29, 0: Missing class docstring (missing-docstring)
C: 33, 0: Missing class docstring (missing-docstring)
C: 43, 0: Missing class docstring (missing-docstring)
C: 50, 0: Missing class docstring (missing-docstring)
C: 57, 0: Missing class docstring (missing-docstring)
************* Module ipa.views
C:  1, 0: Missing module docstring (missing-docstring)
C: 17, 0: Missing class docstring (missing-docstring)
R: 17, 0: Too many ancestors (12/7) (too-many-ancestors)
E: 18,15: Class 'ParticipantInstitution' has no 'objects' member (no-member)
C: 22, 0: Missing class docstring (missing-docstring)
R: 22, 0: Too many ancestors (12/7) (too-many-ancestors)
E: 23,15: Class 'InstitutionType' has no 'objects' member (no-member)
C: 27, 0: Missing class docstring (missing-docstring)
R: 27, 0: Too many ancestors (12/7) (too-many-ancestors)
E: 28,15: Class 'Site' has no 'objects' member (no-member)
C: 32, 0: Missing class docstring (missing-docstring)
R: 32, 0: Too many ancestors (12/7) (too-many-ancestors)
E: 33,15: Class 'SiteType' has no 'objects' member (no-member)
C: 37, 0: Missing class docstring (missing-docstring)
R: 37, 0: Too many ancestors (12/7) (too-many-ancestors)
E: 38,15: Class 'Contact' has no 'objects' member (no-member)
C: 42, 0: Missing class docstring (missing-docstring)
R: 42, 0: Too many ancestors (12/7) (too-many-ancestors)
E: 43,15: Class 'ContactType' has no 'objects' member (no-member)
C: 47, 0: Missing class docstring (missing-docstring)
R: 47, 0: Too many ancestors (12/7) (too-many-ancestors)
E: 48,15: Class 'Generator' has no 'objects' member (no-member)
C: 52, 0: Missing class docstring (missing-docstring)
R: 52, 0: Too many ancestors (12/7) (too-many-ancestors)
E: 53,15: Class 'NoBreak' has no 'objects' member (no-member)
C: 57, 0: Missing class docstring (missing-docstring)
R: 57, 0: Too many ancestors (12/7) (too-many-ancestors)
E: 58,15: Class 'Switch' has no 'objects' member (no-member)
C: 12, 0: external import "from sigi_op.serializers import SiteTypeSerializer, SiteSerializer" should be placed before "from .serializers import ParticipantInstitutionSerializer" (wrong-import-order)
************* Module ipa.tests
C: 50, 0: Line too long (112/100) (line-too-long)
C: 69, 0: Line too long (130/100) (line-too-long)
C: 88, 0: Line too long (155/100) (line-too-long)
C:100, 0: Line too long (130/100) (line-too-long)
C:101, 0: Line too long (121/100) (line-too-long)
C:110, 0: Line too long (130/100) (line-too-long)
C:111, 0: Line too long (107/100) (line-too-long)
C:120, 0: Wrong hanging indentation (remove 32 spaces).
                                            description="RandomInstitution")
            |                               ^ (bad-continuation)
C:122, 0: Wrong continued indentation (add 8 spaces).
                                            institution_type=instituion_type)
                                            ^       | (bad-continuation)
C:  1, 0: Missing module docstring (missing-docstring)
C: 26, 0: Missing class docstring (missing-docstring)
C: 27, 4: Missing method docstring (missing-docstring)
E: 30,26: Class 'InstitutionType' has no 'objects' member (no-member)
C: 36, 4: Missing method docstring (missing-docstring)
E: 39,26: Class 'InstitutionType' has no 'objects' member (no-member)
E: 41,14: Class 'ParticipantInstitution' has no 'objects' member (no-member)
C: 47, 4: Missing method docstring (missing-docstring)
E: 50,27: Class 'TechnicalReserve' has no 'objects' member (no-member)
C: 54, 4: Missing method docstring (missing-docstring)
E: 57,20: Class 'SiteType' has no 'objects' member (no-member)
C: 62, 4: Missing method docstring (missing-docstring)
E: 65,20: Class 'SiteType' has no 'objects' member (no-member)
E: 66,26: Class 'InstitutionType' has no 'objects' member (no-member)
E: 67,14: Class 'ParticipantInstitution' has no 'objects' member (no-member)
E: 69,15: Class 'Site' has no 'objects' member (no-member)
C: 74, 4: Missing method docstring (missing-docstring)
E: 77,23: Class 'ContactType' has no 'objects' member (no-member)
C: 82, 4: Missing method docstring (missing-docstring)
E: 85,26: Class 'InstitutionType' has no 'objects' member (no-member)
E: 86,14: Class 'ParticipantInstitution' has no 'objects' member (no-member)
E: 87,23: Class 'ContactType' has no 'objects' member (no-member)
E: 88,18: Class 'Contact' has no 'objects' member (no-member)
C: 93, 4: Missing method docstring (missing-docstring)
E: 96,20: Class 'SiteType' has no 'objects' member (no-member)
E: 97,26: Class 'InstitutionType' has no 'objects' member (no-member)
E: 98,14: Class 'ParticipantInstitution' has no 'objects' member (no-member)
E:100,15: Class 'Site' has no 'objects' member (no-member)
E:101,20: Class 'Generator' has no 'objects' member (no-member)
C:104, 4: Missing method docstring (missing-docstring)
E:107,20: Class 'SiteType' has no 'objects' member (no-member)
E:108,26: Class 'InstitutionType' has no 'objects' member (no-member)
E:109,14: Class 'ParticipantInstitution' has no 'objects' member (no-member)
E:110,15: Class 'Site' has no 'objects' member (no-member)
E:111,19: Class 'NoBreak' has no 'objects' member (no-member)
C:116, 4: Missing method docstring (missing-docstring)
E:119,26: Class 'InstitutionType' has no 'objects' member (no-member)
E:121,14: Class 'ParticipantInstitution' has no 'objects' member (no-member)
E:123,20: Class 'SiteType' has no 'objects' member (no-member)
E:124,18: Class 'Site' has no 'objects' member (no-member)
E:130,17: Class 'Switch' has no 'objects' member (no-member)
W: 16, 0: Unused SiteListViewSet imported from views (unused-import)
C: 11, 0: external import "from technical_reserve.models import TechnicalReserve" should be placed before "from .models import InstitutionType, Generator" (wrong-import-order)
C: 12, 0: external import "from technical_reserve.views import TechnicalReserveListViewSet" should be placed before "from .models import InstitutionType, Generator" (wrong-import-order)
************* Module ipa.apps
C:  1, 0: Missing module docstring (missing-docstring)
C:  4, 0: Missing class docstring (missing-docstring)
************* Module ipa.migrations.0002_generator_nobreak_switch
C: 19, 0: Line too long (114/100) (line-too-long)
C: 23, 0: Line too long (104/100) (line-too-long)
C: 29, 0: Line too long (114/100) (line-too-long)
C: 33, 0: Line too long (107/100) (line-too-long)
C: 39, 0: Line too long (114/100) (line-too-long)
C: 44, 0: Line too long (107/100) (line-too-long)
C:  1, 0: Invalid module name "0002_generator_nobreak_switch" (invalid-name)
C:  1, 0: Missing module docstring (missing-docstring)
C:  9, 0: Missing class docstring (missing-docstring)
************* Module ipa.migrations.0001_initial
C: 21, 0: Line too long (114/100) (line-too-long)
C: 24, 0: Line too long (113/100) (line-too-long)
C: 31, 0: Line too long (114/100) (line-too-long)
C: 38, 0: Line too long (114/100) (line-too-long)
C: 45, 0: Line too long (114/100) (line-too-long)
C: 47, 0: Line too long (127/100) (line-too-long)
C: 53, 0: Line too long (114/100) (line-too-long)
C: 58, 0: Line too long (126/100) (line-too-long)
C: 64, 0: Line too long (114/100) (line-too-long)
C: 76, 0: Line too long (103/100) (line-too-long)
C: 81, 0: Line too long (114/100) (line-too-long)
C:  1, 0: Invalid module name "0001_initial" (invalid-name)
C:  1, 0: Missing module docstring (missing-docstring)
C: 10, 0: Missing class docstring (missing-docstring)
************* Module emendation_box.serializers
C:  1, 0: Missing module docstring (missing-docstring)
C:  5, 0: Missing class docstring (missing-docstring)
C:  6, 4: Missing class docstring (missing-docstring)
R:  6, 4: Too few public methods (0/2) (too-few-public-methods)
C: 14, 0: Missing class docstring (missing-docstring)
C: 15, 4: Missing class docstring (missing-docstring)
R: 15, 4: Too few public methods (0/2) (too-few-public-methods)
C: 23, 0: Missing class docstring (missing-docstring)
C: 24, 4: Missing class docstring (missing-docstring)
R: 24, 4: Too few public methods (0/2) (too-few-public-methods)
C:  2, 0: external import "from rest_framework import serializers" should be placed before "from .models import EmendationBoxStructure, EmendationBoxType, EmendationBox" (wrong-import-order)
************* Module emendation_box.urls
C:  1, 0: Missing module docstring (missing-docstring)
C:  7, 0: Invalid constant name "emendation_box" (invalid-name)
C: 12, 0: Invalid constant name "emendation_box_detail" (invalid-name)
C: 19, 0: Invalid constant name "emendation_box_type" (invalid-name)
C: 26, 0: Invalid constant name "emendation_box_structure" (invalid-name)
************* Module emendation_box.models
C:  1, 0: Missing module docstring (missing-docstring)
C:  5, 0: Missing class docstring (missing-docstring)
C:  9, 0: Missing class docstring (missing-docstring)
C: 13, 0: Missing class docstring (missing-docstring)
************* Module emendation_box.views
C:  1, 0: Missing module docstring (missing-docstring)
C:  9, 0: Missing class docstring (missing-docstring)
R:  9, 0: Too many ancestors (12/7) (too-many-ancestors)
E: 10,15: Class 'EmendationBox' has no 'objects' member (no-member)
C: 14, 0: Missing class docstring (missing-docstring)
R: 14, 0: Too many ancestors (12/7) (too-many-ancestors)
E: 15,15: Class 'EmendationBoxType' has no 'objects' member (no-member)
C: 19, 0: Missing class docstring (missing-docstring)
R: 19, 0: Too many ancestors (12/7) (too-many-ancestors)
E: 20,15: Class 'EmendationBoxStructure' has no 'objects' member (no-member)
************* Module emendation_box.tests
C:  1, 0: Missing module docstring (missing-docstring)
C: 12, 0: Missing class docstring (missing-docstring)
C: 14, 4: Invalid method name "test_emendationbox_type_view_set" (invalid-name)
C: 14, 4: Missing method docstring (missing-docstring)
E: 17,29: Class 'EmendationBoxType' has no 'objects' member (no-member)
C: 23, 4: Invalid method name "test_emendationbox_structure_view_set" (invalid-name)
C: 23, 4: Missing method docstring (missing-docstring)
E: 26,34: Class 'EmendationBoxStructure' has no 'objects' member (no-member)
W:  4, 0: Unused EmendationBox imported from models (unused-import)
W:  8, 0: Unused EmendationBoxListViewSet imported from views (unused-import)
C:  7, 0: external import "from rest_framework.test import APIRequestFactory" should be placed before "from .models import EmendationBox" (wrong-import-order)
************* Module emendation_box.apps
C:  1, 0: Missing module docstring (missing-docstring)
C:  4, 0: Missing class docstring (missing-docstring)
************* Module emendation_box.migrations.0004_auto_20170923_1715
C:  1, 0: Invalid module name "0004_auto_20170923_1715" (invalid-name)
C:  1, 0: Missing module docstring (missing-docstring)
C:  8, 0: Missing class docstring (missing-docstring)
************* Module emendation_box.migrations.0002_auto_20170923_1658
C:  1, 0: Invalid module name "0002_auto_20170923_1658" (invalid-name)
C:  1, 0: Missing module docstring (missing-docstring)
C:  8, 0: Missing class docstring (missing-docstring)
************* Module emendation_box.migrations.0003_auto_20170923_1705
C:  1, 0: Invalid module name "0003_auto_20170923_1705" (invalid-name)
C:  1, 0: Missing module docstring (missing-docstring)
C:  8, 0: Missing class docstring (missing-docstring)
************* Module emendation_box.migrations.0005_auto_20170923_1821
C:  1, 0: Invalid module name "0005_auto_20170923_1821" (invalid-name)
C:  1, 0: Missing module docstring (missing-docstring)
C:  8, 0: Missing class docstring (missing-docstring)
************* Module emendation_box.migrations.0001_initial
C: 47, 0: Wrong hanging indentation (add 1 space).
           model_name='emendationbox',
           ^| (bad-continuation)
C: 48, 0: Wrong hanging indentation (add 1 space).
           name='emendation_structure',
           ^| (bad-continuation)
C: 49, 0: Wrong hanging indentation (add 1 space).
           field=models.ForeignKey(on_delete=django.db.models.deletion.CASCADE,
           ^| (bad-continuation)
C: 51, 0: Wrong continued indentation (remove 1 space).
                                   ),
                                  |^ (bad-continuation)
C: 54, 0: Wrong hanging indentation (add 1 space).
           model_name='emendationbox',
           ^| (bad-continuation)
C: 55, 0: Wrong hanging indentation (add 1 space).
           name='emendation_type',
           ^| (bad-continuation)
C: 56, 0: Wrong hanging indentation (add 1 space).
           field=models.ForeignKey(on_delete=django.db.models.deletion.CASCADE,
           ^| (bad-continuation)
C:  1, 0: Invalid module name "0001_initial" (invalid-name)
C:  1, 0: Missing module docstring (missing-docstring)
C:  9, 0: Missing class docstring (missing-docstring)
************* Module dgo.serializers
C:  1, 0: Missing module docstring (missing-docstring)
C:  5, 0: Missing class docstring (missing-docstring)
C:  6, 4: Missing class docstring (missing-docstring)
R:  6, 4: Too few public methods (0/2) (too-few-public-methods)
C: 15, 0: Missing class docstring (missing-docstring)
C: 16, 4: Missing class docstring (missing-docstring)
R: 16, 4: Too few public methods (0/2) (too-few-public-methods)
C: 26, 0: Missing class docstring (missing-docstring)
C: 27, 4: Missing class docstring (missing-docstring)
R: 27, 4: Too few public methods (0/2) (too-few-public-methods)
C:  2, 0: external import "from rest_framework import serializers" should be placed before "from .models import GOD, GODPort, GODPortConnectionType" (wrong-import-order)
************* Module dgo.urls
C:  1, 0: Missing module docstring (missing-docstring)
C:  4, 0: Invalid constant name "god" (invalid-name)
C:  9, 0: Invalid constant name "god_port" (invalid-name)
C: 16, 0: Invalid constant name "god_port_connection_type" (invalid-name)
************* Module dgo.models
C:  1, 0: Missing module docstring (missing-docstring)
C:  7, 0: Missing class docstring (missing-docstring)
C: 13, 0: Missing class docstring (missing-docstring)
C: 17, 0: Missing class docstring (missing-docstring)
************* Module dgo.views
C:  1, 0: Missing module docstring (missing-docstring)
C: 12, 0: Missing class docstring (missing-docstring)
R: 12, 0: Too many ancestors (12/7) (too-many-ancestors)
E: 13,15: Class 'GOD' has no 'objects' member (no-member)
C: 17, 0: Missing class docstring (missing-docstring)
R: 17, 0: Too many ancestors (12/7) (too-many-ancestors)
E: 18,15: Class 'GODPort' has no 'objects' member (no-member)
C: 22, 0: Missing class docstring (missing-docstring)
R: 22, 0: Too many ancestors (12/7) (too-many-ancestors)
E: 23,15: Class 'GODPortConnectionType' has no 'objects' member (no-member)
************* Module dgo.tests
C: 22, 0: Exactly one space required after comma
        response = GOD_detail(request,pk=primaryKey)
                                     ^ (bad-whitespace)
C: 23, 0: Exactly one space required after comma
        self.assertEqual(response.status_code,404)
                                             ^ (bad-whitespace)
C: 28, 0: No space allowed around keyword argument assignment
        tipo = GODPortConnectionType.objects.create(code = "abcd")
                                                         ^ (bad-whitespace)
C: 30, 0: No space allowed after keyword argument assignment
        GODPorttest = GODPort.objects.create(code=1, connection_type= tipo, god_id=GODtest)
                                                                    ^ (bad-whitespace)
C: 37, 0: No space allowed around keyword argument assignment
        tipo = GODPortConnectionType.objects.create(code = "abcd")
                                                         ^ (bad-whitespace)
C: 38, 0: No space allowed around keyword argument assignment
        dgo = GOD.objects.create(code = 198, fabricant="HotAntardida", port_quantity=42)
                                      ^ (bad-whitespace)
C: 39, 0: No space allowed before keyword argument assignment
        GODPorttest2 = GODPort.objects.create(code =999, connection_type= tipo, god_id = dgo)
                                                   ^ (bad-whitespace)
C: 39, 0: No space allowed after keyword argument assignment
        GODPorttest2 = GODPort.objects.create(code =999, connection_type= tipo, god_id = dgo)
                                                                        ^ (bad-whitespace)
C: 39, 0: No space allowed around keyword argument assignment
        GODPorttest2 = GODPort.objects.create(code =999, connection_type= tipo, god_id = dgo)
                                                                                       ^ (bad-whitespace)
C: 46, 0: Line too long (107/100) (line-too-long)
C: 47, 0: No space allowed around keyword argument assignment
        GODPortConnectionTypetest = GODPortConnectionType.objects.create(code = 100)
                                                                              ^ (bad-whitespace)
C: 48, 0: No space allowed around keyword argument assignment
        response = GODPortConnectionType_detail(request, pk = GODPortConnectionTypetest.pk)
                                                            ^ (bad-whitespace)
C: 53, 0: Line too long (107/100) (line-too-long)
C: 54, 0: No space allowed around keyword argument assignment
        GODPortConnectionTypetest2 = GODPortConnectionType.objects.create(code = 100)
                                                                               ^ (bad-whitespace)
C: 56, 0: No space allowed around keyword argument assignment
        response = GODPortConnectionType_detail(request, pk = GODPortConnectionTypetest2.pk)
                                                            ^ (bad-whitespace)
C:  1, 0: Missing module docstring (missing-docstring)
C:  7, 0: Missing class docstring (missing-docstring)
C:  9, 4: Invalid method name "test_GOD_view_set" (invalid-name)
C:  9, 4: Missing method docstring (missing-docstring)
C: 11, 8: Invalid variable name "GOD_detail" (invalid-name)
C: 12, 8: Invalid variable name "GODtest" (invalid-name)
E: 12,18: Class 'GOD' has no 'objects' member (no-member)
C: 16, 4: Invalid method name "test_wrong_GOD_view_set" (invalid-name)
C: 16, 4: Missing method docstring (missing-docstring)
C: 18, 8: Invalid variable name "GOD_detail" (invalid-name)
C: 19, 8: Invalid variable name "GODtest2" (invalid-name)
E: 19,19: Class 'GOD' has no 'objects' member (no-member)
C: 20, 8: Invalid variable name "primaryKey" (invalid-name)
C: 25, 4: Invalid method name "test_GODPort_view_set" (invalid-name)
C: 25, 4: Missing method docstring (missing-docstring)
C: 27, 8: Invalid variable name "GODPort_detail" (invalid-name)
E: 28,15: Class 'GODPortConnectionType' has no 'objects' member (no-member)
C: 29, 8: Invalid variable name "GODtest" (invalid-name)
E: 29,18: Class 'GOD' has no 'objects' member (no-member)
C: 30, 8: Invalid variable name "GODPorttest" (invalid-name)
E: 30,22: Class 'GODPort' has no 'objects' member (no-member)
W: 30, 8: Unused variable 'GODPorttest' (unused-variable)
C: 34, 4: Invalid method name "test_wrong_GODPort_view_set" (invalid-name)
C: 34, 4: Missing method docstring (missing-docstring)
C: 36, 8: Invalid variable name "GODPort_detail" (invalid-name)
E: 37,15: Class 'GODPortConnectionType' has no 'objects' member (no-member)
E: 38,14: Class 'GOD' has no 'objects' member (no-member)
C: 39, 8: Invalid variable name "GODPorttest2" (invalid-name)
E: 39,23: Class 'GODPort' has no 'objects' member (no-member)
C: 44, 4: Invalid method name "test_GODPortConnectionType" (invalid-name)
C: 44, 4: Missing method docstring (missing-docstring)
C: 46, 8: Invalid variable name "GODPortConnectionType_detail" (invalid-name)
C: 47, 8: Invalid variable name "GODPortConnectionTypetest" (invalid-name)
E: 47,36: Class 'GODPortConnectionType' has no 'objects' member (no-member)
C: 51, 4: Invalid method name "test_wrong_GODPortConnectionType" (invalid-name)
C: 51, 4: Missing method docstring (missing-docstring)
C: 53, 8: Invalid variable name "GODPortConnectionType_detail" (invalid-name)
C: 54, 8: Invalid variable name "GODPortConnectionTypetest2" (invalid-name)
E: 54,37: Class 'GODPortConnectionType' has no 'objects' member (no-member)
C:  4, 0: external import "from rest_framework.test import APIRequestFactory" should be placed before "from .models import GOD, GODPort, GODPortConnectionType" (wrong-import-order)
************* Module dgo.apps
C:  1, 0: Missing module docstring (missing-docstring)
C:  4, 0: Missing class docstring (missing-docstring)
************* Module dgo.migrations.0002_auto_20171011_1944
C: 19, 0: Line too long (114/100) (line-too-long)
C: 26, 0: Line too long (114/100) (line-too-long)
C: 33, 0: Line too long (113/100) (line-too-long)
C:  1, 0: Invalid module name "0002_auto_20171011_1944" (invalid-name)
C:  1, 0: Missing module docstring (missing-docstring)
C:  9, 0: Missing class docstring (missing-docstring)
************* Module dgo.migrations.0001_initial
C:  1, 0: Invalid module name "0001_initial" (invalid-name)
C:  1, 0: Missing module docstring (missing-docstring)
C:  8, 0: Missing class docstring (missing-docstring)
************* Module sigi_op.serializers
C:  1, 0: Missing module docstring (missing-docstring)
C:  6, 0: Missing class docstring (missing-docstring)
C:  7, 4: Missing class docstring (missing-docstring)
R:  7, 4: Too few public methods (0/2) (too-few-public-methods)
C: 15, 0: Missing class docstring (missing-docstring)
C: 16, 4: Missing class docstring (missing-docstring)
R: 16, 4: Too few public methods (0/2) (too-few-public-methods)
C: 30, 0: Missing class docstring (missing-docstring)
C: 31, 4: Missing class docstring (missing-docstring)
R: 31, 4: Too few public methods (0/2) (too-few-public-methods)
************* Module sigi_op.settings
C:119, 0: Import "import dj_database_url" should be placed at the top of the module (wrong-import-position)
C:121, 0: Invalid constant name "db_from_env" (invalid-name)
************* Module sigi_op.urls
C: 35, 0: Invalid constant name "router" (invalid-name)
C: 61, 0: Invalid constant name "urlpatterns" (invalid-name)
************* Module sigi_op.views
C: 18, 0: Wrong continued indentation (remove 1 space).
                                 )
                                |^ (bad-continuation)
C: 20, 0: Wrong continued indentation (add 1 space).
                        'email': serialized.data['email']},
                        ^| (bad-continuation)
C:  1, 0: Missing module docstring (missing-docstring)
C: 11, 0: Missing function docstring (missing-docstring)
R: 14, 4: Unnecessary "else" after "return" (no-else-return)
W: 23,24: Access to a protected member _errors of a client class (protected-access)
C: 27, 0: Missing function docstring (missing-docstring)
E: 37,15: Class 'Token' has no 'objects' member (no-member)
C:  7, 0: external import "from django.contrib.auth.models import User" should be placed before "from .serializers import UserSerializer" (wrong-import-order)
C:  7, 0: Imports from package django are not grouped (ungrouped-imports)
************* Module sigi_op.wsgi
C: 16, 0: Invalid constant name "application" (invalid-name)
************* Module technical_reserve.serializers
C:  1, 0: Missing module docstring (missing-docstring)
C:  5, 0: Missing class docstring (missing-docstring)
C:  6, 4: Missing class docstring (missing-docstring)
R:  6, 4: Too few public methods (0/2) (too-few-public-methods)
C:  2, 0: external import "from rest_framework import serializers" should be placed before "from .models import TechnicalReserve" (wrong-import-order)
************* Module technical_reserve.models
C:  1, 0: Missing module docstring (missing-docstring)
C:  7, 0: Missing class docstring (missing-docstring)
************* Module technical_reserve.admin
C:  1, 0: Missing module docstring (missing-docstring)
************* Module technical_reserve.views
C:  1, 0: Missing module docstring (missing-docstring)
C:  9, 0: Missing class docstring (missing-docstring)
R:  9, 0: Too many ancestors (12/7) (too-many-ancestors)
E: 10,15: Class 'TechnicalReserve' has no 'objects' member (no-member)
************* Module technical_reserve.tests
C:  1, 0: Missing module docstring (missing-docstring)
************* Module technical_reserve.apps
C:  1, 0: Missing module docstring (missing-docstring)
C:  7, 0: Missing class docstring (missing-docstring)
************* Module technical_reserve.migrations.0001_initial
C: 19, 0: Line too long (114/100) (line-too-long)
C:  1, 0: Invalid module name "0001_initial" (invalid-name)
C:  1, 0: Missing module docstring (missing-docstring)
C:  8, 0: Missing class docstring (missing-docstring)
************* Module underground_box.serializers
C: 19, 0: Wrong hanging indentation (remove 4 spaces).
                'id',
            |   ^ (bad-continuation)
C: 20, 0: Wrong hanging indentation (remove 4 spaces).
                'box_type',
            |   ^ (bad-continuation)
C: 21, 0: Wrong hanging indentation (remove 4 spaces).
                'latitude',
            |   ^ (bad-continuation)
C: 22, 0: Wrong hanging indentation (remove 4 spaces).
                'cover_type',
            |   ^ (bad-continuation)
C: 23, 0: Wrong hanging indentation (remove 4 spaces).
                'longitude',
            |   ^ (bad-continuation)
C: 24, 0: Wrong hanging indentation (remove 4 spaces).
                'created_at',
            |   ^ (bad-continuation)
C: 25, 0: Wrong hanging indentation (remove 4 spaces).
                'removed_at',
            |   ^ (bad-continuation)
C: 26, 0: Wrong hanging indentation (remove 4 spaces).
                'draw_number',
            |   ^ (bad-continuation)
C:  1, 0: Missing module docstring (missing-docstring)
C:  5, 0: Missing class docstring (missing-docstring)
C:  6, 4: Missing class docstring (missing-docstring)
R:  6, 4: Too few public methods (0/2) (too-few-public-methods)
C: 14, 0: Missing class docstring (missing-docstring)
C: 15, 4: Missing class docstring (missing-docstring)
R: 15, 4: Too few public methods (0/2) (too-few-public-methods)
************* Module underground_box.urls
C:  1, 0: Missing module docstring (missing-docstring)
C:  4, 0: Invalid constant name "undergroundboxlist" (invalid-name)
C:  8, 0: Invalid constant name "undergroundboxdetail" (invalid-name)
C: 15, 0: Invalid constant name "undergroundboxtype" (invalid-name)
************* Module underground_box.models
C:  1, 0: Missing module docstring (missing-docstring)
C:  5, 0: Missing class docstring (missing-docstring)
C:  9, 0: Missing class docstring (missing-docstring)
************* Module underground_box.views
C:  1, 0: Missing module docstring (missing-docstring)
C:  7, 0: Missing class docstring (missing-docstring)
R:  7, 0: Too many ancestors (12/7) (too-many-ancestors)
E:  8,15: Class 'UndergroundBoxType' has no 'objects' member (no-member)
C: 12, 0: Missing class docstring (missing-docstring)
R: 12, 0: Too many ancestors (12/7) (too-many-ancestors)
E: 13,15: Class 'UndergroundBox' has no 'objects' member (no-member)
************* Module underground_box.tests
C: 12, 0: Trailing whitespace (trailing-whitespace)
C: 20, 0: Trailing whitespace (trailing-whitespace)
C: 21, 0: Wrong continued indentation (add 39 spaces).
                latitude=123,cover_type="Cover type",longitude=321,draw_number=10101)
                ^                                      | (bad-continuation)
C: 21, 0: Exactly one space required after comma
                latitude=123,cover_type="Cover type",longitude=321,draw_number=10101)
                            ^ (bad-whitespace)
C: 21, 0: Exactly one space required after comma
                latitude=123,cover_type="Cover type",longitude=321,draw_number=10101)
                                                    ^ (bad-whitespace)
C: 21, 0: Exactly one space required after comma
                latitude=123,cover_type="Cover type",longitude=321,draw_number=10101)
                                                                  ^ (bad-whitespace)
C: 28, 0: Trailing whitespace (trailing-whitespace)
C: 39, 0: Wrong continued indentation (add 39 spaces).
                latitude=123,cover_type="Cover type",longitude=321,draw_number=10101)
                ^                                      | (bad-continuation)
C: 39, 0: Exactly one space required after comma
                latitude=123,cover_type="Cover type",longitude=321,draw_number=10101)
                            ^ (bad-whitespace)
C: 39, 0: Exactly one space required after comma
                latitude=123,cover_type="Cover type",longitude=321,draw_number=10101)
                                                    ^ (bad-whitespace)
C: 39, 0: Exactly one space required after comma
                latitude=123,cover_type="Cover type",longitude=321,draw_number=10101)
                                                                  ^ (bad-whitespace)
C: 42, 0: Exactly one space required after comma
        response = undergroundbox_detail(request,pk=primaryKey)
                                                ^ (bad-whitespace)
C: 43, 0: Exactly one space required after comma
        self.assertEqual(response.status_code,404)
                                             ^ (bad-whitespace)
C:  1, 0: Missing module docstring (missing-docstring)
C:  8, 0: Missing class docstring (missing-docstring)
C:  9, 4: Invalid method name "test_undergroundbox_type_view_set" (invalid-name)
C:  9, 4: Missing method docstring (missing-docstring)
E: 12,30: Class 'UndergroundBoxType' has no 'objects' member (no-member)
C: 16, 4: Missing method docstring (missing-docstring)
E: 19,30: Class 'UndergroundBoxType' has no 'objects' member (no-member)
E: 20,25: Class 'UndergroundBox' has no 'objects' member (no-member)
C: 25, 4: Invalid method name "test_wrong_undergroundbox_type_view_set" (invalid-name)
C: 25, 4: Missing method docstring (missing-docstring)
E: 28,30: Class 'UndergroundBoxType' has no 'objects' member (no-member)
C: 29, 8: Invalid variable name "primaryKey" (invalid-name)
C: 34, 4: Invalid method name "test_wrong_undergroundbox_view_set" (invalid-name)
C: 34, 4: Missing method docstring (missing-docstring)
E: 37,30: Class 'UndergroundBoxType' has no 'objects' member (no-member)
E: 38,25: Class 'UndergroundBox' has no 'objects' member (no-member)
C: 40, 8: Invalid variable name "primaryKey" (invalid-name)
C:  3, 0: external import "from rest_framework.test import APIRequestFactory" should be placed before "from .models import UndergroundBox" (wrong-import-order)
************* Module underground_box.apps
C:  1, 0: Missing module docstring (missing-docstring)
C:  4, 0: Missing class docstring (missing-docstring)
************* Module underground_box.migrations.0002_auto_20170922_0028
C:  1, 0: Invalid module name "0002_auto_20170922_0028" (invalid-name)
C:  1, 0: Missing module docstring (missing-docstring)
C:  9, 0: Missing class docstring (missing-docstring)
************* Module underground_box.migrations.0001_initial
C:  1, 0: Invalid module name "0001_initial" (invalid-name)
C:  1, 0: Missing module docstring (missing-docstring)
C:  9, 0: Missing class docstring (missing-docstring)
************* Module uplink.serializers
C:  1, 0: Missing module docstring (missing-docstring)
C:  5, 0: Missing class docstring (missing-docstring)
C:  6, 4: Missing class docstring (missing-docstring)
R:  6, 4: Too few public methods (0/2) (too-few-public-methods)
************* Module uplink.urls
C:  1, 0: Missing module docstring (missing-docstring)
C:  3, 0: Invalid constant name "uplinklist" (invalid-name)
C:  8, 0: Invalid constant name "uplinkdetail" (invalid-name)
************* Module uplink.models
C:  1, 0: Missing module docstring (missing-docstring)
C:  6, 0: Missing class docstring (missing-docstring)
************* Module uplink.views
C:  1, 0: Missing module docstring (missing-docstring)
C:  8, 0: Missing class docstring (missing-docstring)
R:  8, 0: Too many ancestors (12/7) (too-many-ancestors)
E:  9,15: Class 'Uplink' has no 'objects' member (no-member)
************* Module uplink.tests
C:  1, 0: Missing module docstring (missing-docstring)
W:  1, 0: Unused TestCase imported from django.test (unused-import)
************* Module uplink.apps
C:  1, 0: Missing module docstring (missing-docstring)
C:  4, 0: Missing class docstring (missing-docstring)
************* Module uplink.migrations.0003_auto_20170923_2138
C:  1, 0: Invalid module name "0003_auto_20170923_2138" (invalid-name)
C:  1, 0: Missing module docstring (missing-docstring)
C:  9, 0: Missing class docstring (missing-docstring)
************* Module uplink.migrations.0004_auto_20170923_2140
C:  1, 0: Invalid module name "0004_auto_20170923_2140" (invalid-name)
C:  1, 0: Missing module docstring (missing-docstring)
C:  8, 0: Missing class docstring (missing-docstring)
************* Module uplink.migrations.0002_auto_20170923_2134
C:  1, 0: Invalid module name "0002_auto_20170923_2134" (invalid-name)
C:  1, 0: Missing module docstring (missing-docstring)
C:  9, 0: Missing class docstring (missing-docstring)
************* Module uplink.migrations.0005_auto_20170923_2141
C:  1, 0: Invalid module name "0005_auto_20170923_2141" (invalid-name)
C:  1, 0: Missing module docstring (missing-docstring)
C:  9, 0: Missing class docstring (missing-docstring)
************* Module uplink.migrations.0001_initial
C: 19, 0: Line too long (114/100) (line-too-long)
C:  1, 0: Invalid module name "0001_initial" (invalid-name)
C:  1, 0: Missing module docstring (missing-docstring)
C:  8, 0: Missing class docstring (missing-docstring)
R:  1, 0: Similar lines in 3 files
==dgo.migrations.0001_initial:2
==technical_reserve.migrations.0001_initial:2
==uplink.migrations.0001_initial:2
from __future__ import unicode_literals

from django.db import migrations, models


class Migration(migrations.Migration):

    initial = True

    dependencies = [
    ]

    operations = [
        migrations.CreateModel( (duplicate-code)
R:  1, 0: Similar lines in 2 files
==emendation_box.migrations.0001_initial:4
==ipa.migrations.0001_initial:5
from django.db import migrations, models
import django.db.models.deletion


class Migration(migrations.Migration):

    initial = True

    dependencies = [
    ]

    operations = [
        migrations.CreateModel( (duplicate-code)
R:  1, 0: Similar lines in 2 files
==uplink.migrations.0003_auto_20170923_2138:12
==uplink.migrations.0005_auto_20170923_2141:12
    ]

    operations = [
        migrations.AlterField(
            model_name='uplink',
            name='code',
            field=models.IntegerField(validators=[django.core.validators.MinValueValidator(0)]),
        ),
    ] (duplicate-code)
R:  1, 0: Similar lines in 3 files
==uplink.migrations.0002_auto_20170923_2134:2
==uplink.migrations.0003_auto_20170923_2138:2
==uplink.migrations.0005_auto_20170923_2141:2
from __future__ import unicode_literals

import django.core.validators
from django.db import migrations, models


class Migration(migrations.Migration):

    dependencies = [ (duplicate-code)
R:  1, 0: Similar lines in 2 files
==emendation_box.migrations.0002_auto_20170923_1658:11
==emendation_box.migrations.0004_auto_20170923_1715:11
    ]

    operations = [
        migrations.AlterField(
            model_name='emendationbox',
            name='extinction_date',
            field=models.DateField(blank=True),
        ),
    ] (duplicate-code)
R:  1, 0: Similar lines in 5 files
==dgo.migrations.0001_initial:7
==emendation_box.migrations.0001_initial:8
==ipa.migrations.0001_initial:9
==technical_reserve.migrations.0001_initial:7
==uplink.migrations.0001_initial:7
class Migration(migrations.Migration):

    initial = True

    dependencies = [
    ]

    operations = [
        migrations.CreateModel( (duplicate-code)
R:  1, 0: Similar lines in 2 files
==dgo.migrations.0002_auto_20171011_1944:2
==ipa.migrations.0002_generator_nobreak_switch:2
from __future__ import unicode_literals

from django.db import migrations, models
import django.db.models.deletion


class Migration(migrations.Migration):

    dependencies = [ (duplicate-code)No config file found, using default configuration

R:  1, 0: Similar lines in 4 files
==uplink.migrations.0002_auto_20170923_2134:12
==uplink.migrations.0003_auto_20170923_2138:12
==uplink.migrations.0004_auto_20170923_2140:11
==uplink.migrations.0005_auto_20170923_2141:12
    ]

    operations = [
        migrations.AlterField(
            model_name='uplink',
            name='code', (duplicate-code)
R:  1, 0: Similar lines in 4 files
==emendation_box.migrations.0002_auto_20170923_1658:11
==emendation_box.migrations.0003_auto_20170923_1705:11
==emendation_box.migrations.0004_auto_20170923_1715:11
==emendation_box.migrations.0005_auto_20170923_1821:11
    ]

    operations = [
        migrations.AlterField(
            model_name='emendationbox',
            name='extinction_date', (duplicate-code)
R:  1, 0: Similar lines in 5 files
==dgo.urls:9
==emendation_box.urls:12
==emendation_box.urls:19
==ipa.urls:11
==ipa.urls:18
    'get': 'list',
    'patch': 'partial_update',
    'put': 'update',
    'delete': 'destroy',
})
 (duplicate-code)
R:  1, 0: Similar lines in 2 files
==underground_box.urls:8
==uplink.urls:8
    'get': 'retrieve',
    'put': 'update',
    'patch': 'partial_update',
    'delete': 'destroy'
    }) (duplicate-code)
R:  1, 0: Similar lines in 7 files
==dgo.urls:16
==dgo.urls:9
==emendation_box.urls:12
==emendation_box.urls:19
==emendation_box.urls:26
==ipa.urls:11
==ipa.urls:18
    'get': 'list',
    'patch': 'partial_update',
    'put': 'update',
    'delete': 'destroy',
}) (duplicate-code)

------------------------------------
Your code has been rated at -0.23/10
```