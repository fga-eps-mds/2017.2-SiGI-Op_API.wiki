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
************* Module dgo.serializers
C:  1, 0: Missing module docstring (missing-docstring)
C:  5, 0: Missing class docstring (missing-docstring)
C: 15, 0: Missing class docstring (missing-docstring)
C: 26, 0: Missing class docstring (missing-docstring)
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
R: 12, 0: Too many ancestors (13/7) (too-many-ancestors)
C: 17, 0: Missing class docstring (missing-docstring)
R: 17, 0: Too many ancestors (13/7) (too-many-ancestors)
C: 22, 0: Missing class docstring (missing-docstring)
R: 22, 0: Too many ancestors (13/7) (too-many-ancestors)
************* Module dgo.tests
C: 23, 0: Exactly one space required after comma
        response = GOD_detail(request,pk=primaryKey)
                                     ^ (bad-whitespace)
C: 24, 0: Exactly one space required after comma
        self.assertEqual(response.status_code,404)
                                             ^ (bad-whitespace)
C: 29, 0: No space allowed around keyword argument assignment
        tipo = GODPortConnectionType.objects.create(code = "abcd")
                                                         ^ (bad-whitespace)
C: 30, 0: No space allowed around keyword argument assignment
        gbictipo = GBIC_Type.objects.create(description = "testechato")
                                                        ^ (bad-whitespace)
C: 31, 0: Line too long (101/100) (line-too-long)
C: 31, 0: No space allowed around keyword argument assignment
        gbic = GBIC.objects.create(serial = "huehue", patrimony_number = "123", gbic_type = gbictipo)
                                          ^ (bad-whitespace)
C: 31, 0: No space allowed around keyword argument assignment
        gbic = GBIC.objects.create(serial = "huehue", patrimony_number = "123", gbic_type = gbictipo)
                                                                       ^ (bad-whitespace)
C: 31, 0: No space allowed around keyword argument assignment
        gbic = GBIC.objects.create(serial = "huehue", patrimony_number = "123", gbic_type = gbictipo)
                                                                                          ^ (bad-whitespace)
C: 33, 0: Line too long (107/100) (line-too-long)
C: 33, 0: No space allowed after keyword argument assignment
        GODPorttest = GODPort.objects.create(code=1, connection_type= tipo, god_id=GODtest, gbic_id = gbic)
                                                                    ^ (bad-whitespace)
C: 33, 0: No space allowed around keyword argument assignment
        GODPorttest = GODPort.objects.create(code=1, connection_type= tipo, god_id=GODtest, gbic_id = gbic)
                                                                                                    ^ (bad-whitespace)
C: 40, 0: No space allowed around keyword argument assignment
        tipo = GODPortConnectionType.objects.create(code = "abcd")
                                                         ^ (bad-whitespace)
C: 41, 0: No space allowed around keyword argument assignment
        gbictipo = GBIC_Type.objects.create(description = "testechato")
                                                        ^ (bad-whitespace)
C: 42, 0: Line too long (101/100) (line-too-long)
C: 42, 0: No space allowed around keyword argument assignment
        gbic = GBIC.objects.create(serial = "huehue", patrimony_number = "123", gbic_type = gbictipo)
                                          ^ (bad-whitespace)
C: 42, 0: No space allowed around keyword argument assignment
        gbic = GBIC.objects.create(serial = "huehue", patrimony_number = "123", gbic_type = gbictipo)
                                                                       ^ (bad-whitespace)
C: 42, 0: No space allowed around keyword argument assignment
        gbic = GBIC.objects.create(serial = "huehue", patrimony_number = "123", gbic_type = gbictipo)
                                                                                          ^ (bad-whitespace)
C: 43, 0: No space allowed around keyword argument assignment
        dgo = GOD.objects.create(code = 198, fabricant="HotAntardida", port_quantity=42)
                                      ^ (bad-whitespace)
C: 44, 0: Line too long (109/100) (line-too-long)
C: 44, 0: No space allowed before keyword argument assignment
        GODPorttest2 = GODPort.objects.create(code =999, connection_type= tipo, god_id = dgo, gbic_id = gbic)
                                                   ^ (bad-whitespace)
C: 44, 0: No space allowed after keyword argument assignment
        GODPorttest2 = GODPort.objects.create(code =999, connection_type= tipo, god_id = dgo, gbic_id = gbic)
                                                                        ^ (bad-whitespace)
C: 44, 0: No space allowed around keyword argument assignment
        GODPorttest2 = GODPort.objects.create(code =999, connection_type= tipo, god_id = dgo, gbic_id = gbic)
                                                                                       ^ (bad-whitespace)
C: 44, 0: No space allowed around keyword argument assignment
        GODPorttest2 = GODPort.objects.create(code =999, connection_type= tipo, god_id = dgo, gbic_id = gbic)
                                                                                                      ^ (bad-whitespace)
C: 51, 0: Line too long (107/100) (line-too-long)
C: 52, 0: No space allowed around keyword argument assignment
        GODPortConnectionTypetest = GODPortConnectionType.objects.create(code = 100)
                                                                              ^ (bad-whitespace)
C: 53, 0: No space allowed around keyword argument assignment
        response = GODPortConnectionType_detail(request, pk = GODPortConnectionTypetest.pk)
                                                            ^ (bad-whitespace)
C: 58, 0: Line too long (107/100) (line-too-long)
C: 59, 0: No space allowed around keyword argument assignment
        GODPortConnectionTypetest2 = GODPortConnectionType.objects.create(code = 100)
                                                                               ^ (bad-whitespace)
C: 61, 0: No space allowed around keyword argument assignment
        response = GODPortConnectionType_detail(request, pk = GODPortConnectionTypetest2.pk)
                                                            ^ (bad-whitespace)
C:  1, 0: Missing module docstring (missing-docstring)
C:  8, 0: Missing class docstring (missing-docstring)
C: 10, 4: Invalid method name "test_GOD_view_set" (invalid-name)
C: 10, 4: Missing method docstring (missing-docstring)
C: 12, 8: Invalid variable name "GOD_detail" (invalid-name)
C: 13, 8: Invalid variable name "GODtest" (invalid-name)
C: 17, 4: Invalid method name "test_wrong_GOD_view_set" (invalid-name)
C: 17, 4: Missing method docstring (missing-docstring)
C: 19, 8: Invalid variable name "GOD_detail" (invalid-name)
C: 20, 8: Invalid variable name "GODtest2" (invalid-name)
C: 21, 8: Invalid variable name "primaryKey" (invalid-name)
C: 26, 4: Invalid method name "test_GODPort_view_set" (invalid-name)
C: 26, 4: Missing method docstring (missing-docstring)
C: 28, 8: Invalid variable name "GODPort_detail" (invalid-name)
C: 32, 8: Invalid variable name "GODtest" (invalid-name)
C: 33, 8: Invalid variable name "GODPorttest" (invalid-name)
W: 33, 8: Unused variable 'GODPorttest' (unused-variable)
C: 37, 4: Invalid method name "test_wrong_GODPort_view_set" (invalid-name)
C: 37, 4: Missing method docstring (missing-docstring)
C: 39, 8: Invalid variable name "GODPort_detail" (invalid-name)
C: 44, 8: Invalid variable name "GODPorttest2" (invalid-name)
C: 49, 4: Invalid method name "test_GODPortConnectionType" (invalid-name)
C: 49, 4: Missing method docstring (missing-docstring)
C: 51, 8: Invalid variable name "GODPortConnectionType_detail" (invalid-name)
C: 52, 8: Invalid variable name "GODPortConnectionTypetest" (invalid-name)
C: 56, 4: Invalid method name "test_wrong_GODPortConnectionType" (invalid-name)
C: 56, 4: Missing method docstring (missing-docstring)
C: 58, 8: Invalid variable name "GODPortConnectionType_detail" (invalid-name)
C: 59, 8: Invalid variable name "GODPortConnectionTypetest2" (invalid-name)
C:  4, 0: external import "from rest_framework.test import APIRequestFactory" should be placed before "from .models import GOD, GODPort, GODPortConnectionType" (wrong-import-order)
C:  5, 0: external import "from gbic.models import GBIC, GBIC_Type" should be placed before "from .models import GOD, GODPort, GODPortConnectionType" (wrong-import-order)
************* Module dgo.apps
C:  1, 0: Missing module docstring (missing-docstring)
C:  4, 0: Missing class docstring (missing-docstring)
************* Module emendation_box.serializers
C:  1, 0: Missing module docstring (missing-docstring)
C:  5, 0: Missing class docstring (missing-docstring)
C: 14, 0: Missing class docstring (missing-docstring)
C: 23, 0: Missing class docstring (missing-docstring)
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
R:  9, 0: Too many ancestors (13/7) (too-many-ancestors)
C: 14, 0: Missing class docstring (missing-docstring)
R: 14, 0: Too many ancestors (13/7) (too-many-ancestors)
C: 19, 0: Missing class docstring (missing-docstring)
R: 19, 0: Too many ancestors (13/7) (too-many-ancestors)
************* Module emendation_box.tests
C:  1, 0: Missing module docstring (missing-docstring)
C: 12, 0: Missing class docstring (missing-docstring)
C: 14, 4: Invalid method name "test_emendationbox_type_view_set" (invalid-name)
C: 14, 4: Missing method docstring (missing-docstring)
C: 23, 4: Invalid method name "test_emendationbox_structure_view_set" (invalid-name)
C: 23, 4: Missing method docstring (missing-docstring)
W:  4, 0: Unused EmendationBox imported from models (unused-import)
W:  8, 0: Unused EmendationBoxListViewSet imported from views (unused-import)
C:  7, 0: external import "from rest_framework.test import APIRequestFactory" should be placed before "from .models import EmendationBox" (wrong-import-order)
************* Module emendation_box.apps
C:  1, 0: Missing module docstring (missing-docstring)
C:  4, 0: Missing class docstring (missing-docstring)
************* Module gbic.serializers
C:  1, 0: Missing module docstring (missing-docstring)
C:  5, 0: Invalid class name "GBIC_TypeSerializer" (invalid-name)
C:  5, 0: Missing class docstring (missing-docstring)
C: 14, 0: Missing class docstring (missing-docstring)
C:  2, 0: external import "from rest_framework import serializers" should be placed before "from .models import GBIC, GBIC_Type" (wrong-import-order)
************* Module gbic.models
C:  1, 0: Missing module docstring (missing-docstring)
C:  7, 0: Invalid class name "GBIC_Type" (invalid-name)
C:  7, 0: Missing class docstring (missing-docstring)
C: 11, 0: Missing class docstring (missing-docstring)
************* Module gbic.views
C:  1, 0: Missing module docstring (missing-docstring)
C:  7, 0: Missing class docstring (missing-docstring)
R:  7, 0: Too many ancestors (13/7) (too-many-ancestors)
C: 12, 0: Invalid class name "GBIC_TypeListViewSet" (invalid-name)
C: 12, 0: Missing class docstring (missing-docstring)
R: 12, 0: Too many ancestors (13/7) (too-many-ancestors)
************* Module gbic.tests
C: 17, 0: No space allowed around keyword argument assignment
            gbic_type = GbicTypeTest
                      ^ (bad-whitespace)
C: 30, 0: No space allowed around keyword argument assignment
            gbic_type = GbicTypeTest
                      ^ (bad-whitespace)
C:  1, 0: Missing module docstring (missing-docstring)
C:  8, 0: Missing class docstring (missing-docstring)
C: 10, 4: Invalid method name "test_GBIC_view_set" (invalid-name)
C: 10, 4: Missing method docstring (missing-docstring)
C: 12, 8: Invalid variable name "GBIC_detail" (invalid-name)
C: 13, 8: Invalid variable name "GbicTypeTest" (invalid-name)
C: 14, 8: Invalid variable name "GBICtest" (invalid-name)
C: 23, 4: Invalid method name "test_deleted_GBIC_view_set" (invalid-name)
C: 23, 4: Missing method docstring (missing-docstring)
C: 25, 8: Invalid variable name "GBIC_detail" (invalid-name)
C: 26, 8: Invalid variable name "GbicTypeTest" (invalid-name)
C: 27, 8: Invalid variable name "GBICtest" (invalid-name)
W:  4, 0: Unused GBIC_TypeListViewSet imported from views (unused-import)
C:  3, 0: external import "from rest_framework.test import APIRequestFactory" should be placed before "from .models import GBIC, GBIC_Type" (wrong-import-order)
************* Module gbic.apps
C:  1, 0: Missing module docstring (missing-docstring)
C:  4, 0: Missing class docstring (missing-docstring)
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
C: 19, 0: Missing class docstring (missing-docstring)
C: 31, 0: Missing class docstring (missing-docstring)
C: 37, 0: Missing class docstring (missing-docstring)
C: 54, 0: Missing class docstring (missing-docstring)
C: 68, 0: Missing class docstring (missing-docstring)
C: 81, 0: Missing class docstring (missing-docstring)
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
R: 17, 0: Too many ancestors (13/7) (too-many-ancestors)
C: 22, 0: Missing class docstring (missing-docstring)
R: 22, 0: Too many ancestors (13/7) (too-many-ancestors)
C: 27, 0: Missing class docstring (missing-docstring)
R: 27, 0: Too many ancestors (13/7) (too-many-ancestors)
C: 32, 0: Missing class docstring (missing-docstring)
R: 32, 0: Too many ancestors (13/7) (too-many-ancestors)
C: 37, 0: Missing class docstring (missing-docstring)
R: 37, 0: Too many ancestors (13/7) (too-many-ancestors)
C: 42, 0: Missing class docstring (missing-docstring)
R: 42, 0: Too many ancestors (13/7) (too-many-ancestors)
C: 47, 0: Missing class docstring (missing-docstring)
R: 47, 0: Too many ancestors (13/7) (too-many-ancestors)
C: 52, 0: Missing class docstring (missing-docstring)
R: 52, 0: Too many ancestors (13/7) (too-many-ancestors)
C: 57, 0: Missing class docstring (missing-docstring)
R: 57, 0: Too many ancestors (13/7) (too-many-ancestors)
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
C: 36, 4: Missing method docstring (missing-docstring)
C: 47, 4: Missing method docstring (missing-docstring)
C: 54, 4: Missing method docstring (missing-docstring)
C: 62, 4: Missing method docstring (missing-docstring)
C: 74, 4: Missing method docstring (missing-docstring)
C: 82, 4: Missing method docstring (missing-docstring)
C: 93, 4: Missing method docstring (missing-docstring)
C:104, 4: Missing method docstring (missing-docstring)
C:116, 4: Missing method docstring (missing-docstring)
W: 16, 0: Unused SiteListViewSet imported from views (unused-import)
C: 11, 0: external import "from technical_reserve.models import TechnicalReserve" should be placed before "from .models import InstitutionType, Generator" (wrong-import-order)
C: 12, 0: external import "from technical_reserve.views import TechnicalReserveListViewSet" should be placed before "from .models import InstitutionType, Generator" (wrong-import-order)
************* Module ipa.apps
C:  1, 0: Missing module docstring (missing-docstring)
C:  4, 0: Missing class docstring (missing-docstring)
************* Module sigi_op.serializers
C:  1, 0: Missing module docstring (missing-docstring)
C:  6, 0: Missing class docstring (missing-docstring)
C: 15, 0: Missing class docstring (missing-docstring)
C: 30, 0: Missing class docstring (missing-docstring)
************* Module sigi_op.settings
C:116, 0: Import "import dj_database_url" should be placed at the top of the module (wrong-import-position)
C:118, 0: Invalid constant name "db_from_env" (invalid-name)
************* Module sigi_op.urls
C: 36, 0: Invalid constant name "router" (invalid-name)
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
C:  7, 0: external import "from django.contrib.auth.models import User" should be placed before "from .serializers import UserSerializer" (wrong-import-order)
C:  7, 0: Imports from package django are not grouped (ungrouped-imports)
************* Module sigi_op.wsgi
C: 16, 0: Invalid constant name "application" (invalid-name)
************* Module technical_reserve.serializers
C:  1, 0: Missing module docstring (missing-docstring)
C:  5, 0: Missing class docstring (missing-docstring)
C:  2, 0: external import "from rest_framework import serializers" should be placed before "from .models import TechnicalReserve" (wrong-import-order)
************* Module technical_reserve.models
C:  1, 0: Missing module docstring (missing-docstring)
C:  7, 0: Missing class docstring (missing-docstring)
************* Module technical_reserve.admin
C:  1, 0: Missing module docstring (missing-docstring)
************* Module technical_reserve.views
C:  1, 0: Missing module docstring (missing-docstring)
C:  9, 0: Missing class docstring (missing-docstring)
R:  9, 0: Too many ancestors (13/7) (too-many-ancestors)No config file found, using default configuration

************* Module technical_reserve.tests
C:  1, 0: Missing module docstring (missing-docstring)
************* Module technical_reserve.apps
C:  1, 0: Missing module docstring (missing-docstring)
C:  7, 0: Missing class docstring (missing-docstring)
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
C: 14, 0: Missing class docstring (missing-docstring)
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
R:  7, 0: Too many ancestors (13/7) (too-many-ancestors)
C: 12, 0: Missing class docstring (missing-docstring)
R: 12, 0: Too many ancestors (13/7) (too-many-ancestors)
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
C: 16, 4: Missing method docstring (missing-docstring)
C: 25, 4: Invalid method name "test_wrong_undergroundbox_type_view_set" (invalid-name)
C: 25, 4: Missing method docstring (missing-docstring)
C: 29, 8: Invalid variable name "primaryKey" (invalid-name)
C: 34, 4: Invalid method name "test_wrong_undergroundbox_view_set" (invalid-name)
C: 34, 4: Missing method docstring (missing-docstring)
C: 40, 8: Invalid variable name "primaryKey" (invalid-name)
C:  3, 0: external import "from rest_framework.test import APIRequestFactory" should be placed before "from .models import UndergroundBox" (wrong-import-order)
************* Module underground_box.apps
C:  1, 0: Missing module docstring (missing-docstring)
C:  4, 0: Missing class docstring (missing-docstring)
************* Module uplink.serializers
C:  1, 0: Missing module docstring (missing-docstring)
C:  5, 0: Missing class docstring (missing-docstring)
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
R:  8, 0: Too many ancestors (13/7) (too-many-ancestors)
************* Module uplink.tests
C:  1, 0: Missing module docstring (missing-docstring)
W:  1, 0: Unused TestCase imported from django.test (unused-import)
************* Module uplink.apps
C:  1, 0: Missing module docstring (missing-docstring)
C:  4, 0: Missing class docstring (missing-docstring)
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
R:  1, 0: Similar lines in 3 files
==dgo.urls:16
==emendation_box.urls:12
==emendation_box.urls:19
    'get': 'list',
    'patch': 'partial_update',
    'put': 'update',
    'delete': 'destroy',
}) (duplicate-code)
R:  1, 0: Similar lines in 5 files
==dgo.urls:16
==dgo.urls:9
==emendation_box.urls:26
==ipa.urls:11
==ipa.urls:18
    'get': 'list',
    'patch': 'partial_update',
    'put': 'update',
    'delete': 'destroy',
}) (duplicate-code)

------------------------------------------------------------------
Your code has been rated at 5.12/10 (previous run: 5.12/10, +0.00)
```
