**Histórico de Revisão**

**Data** | **Versão** | **Descrição** | **Autor(es)**
---------|------------|---------------|---------------
8/11/2017 | 0.1      | Dia 1 | Filipe Toyoshima
9/11/2017 | 0.2      | Dia 2 | Filipe Toyoshima
10/11/2017| 0.3      | Dia 3 | Filipe Toyoshima
14/11/2017| 0.4      | Dias 4, 5 e 6 | Filipe Toyoshima
23/11/2017| 1.0      | Dia 7 e Finalização | Filipe Toyoshima
# Resultados da Sprint 6

## Quadro de afazeres diários

**Integrante / Dia** | **7~8/11** | **8~9/10** | **9~10/10** | **10~11/10** | **11~12/10** | **12~13/10** | **13~14/10**
---------|---|---|---|---|---|---|---
**Gustavo Lopes** | :exclamation: Nada | Tentou realizar paginação, mas sem sucesso |  Aplicou novas estratégias à paginação | Estudou sobre paginação | Arrumou Deploy do backend, implementou método na view de IPAS | Testar solução de paginação | Fez a classe Liga/Desliga da paginação |
**Harrison Pedro** | Pesquisa sobre teste em Model | Concluiu que testes de model não são o ideal para o nosso projeto | Pesquisou sobre inserção de conjunto de dados no BD | Reunião com o cliente | :exclamation: Nada | Quase finalizou a história, falta tapar buraco | Trabalhou na fron de trecho de cabo |
**Guilherme Sant'Ana** | :exclamation: Nada | :exclamation: Escolheu a US | Pesquisou sobre a história | Notou que não há automatização | Fez o Front de Slot de Switch | :exclamation: Nada | :exclamation: Nada |
**Felipe Osório** | :exclamation: Nada | Arrumou PRs | Ajustou a parte da história com a dupla | :exclamation: Nada | Arrumou Axios e etc para Deploy | Trabalhou no deploy | Corrigiu merges na master |
**Mateus Andrade** | :x: Ausente | Relatório de planejamento e resultados, review, tirou as mátricas e subiu tags | Aplicou métricas de código | :exclamation: Nada | :x: Ausente | Terminou os resultados da Sprint 5 | Trabalhou no Deploy |
**Filipe Toyoshima** | :exclamation: Nada | Pesquisou sobre teste em Model | Pesquisou sobre inserção de conjunto de dados no BD | Testes manuais de implementação | :exclamation: Nada | Pareou e realizou frontend dos trechos de cabo | Pesquisou sobre o timezone no Django |
**Gabriel Alves** | :exclamation: Nada | Estudou paginação em Vue | Pesquisou sobre a história | :x: Ausente | Pesquisou | :x: Ausente | :x: Ausente |
**Lucas Vitor** | :exclamation: Nada | :exclamation: Nada | Estudou automatização | Tentou implementar a automatização | Implementou o back da porta slot | Terminou o back de porta slot | :exclamation: Nada |
**Andrew Lucas** | Melhorou Layout do Mapa e corrigiu erro no back | Teste de Backend do mapa, estudo de teste de aceitação Nightwatch | Teste do Nightwatch | Tentou implementar teste de aceitação | Tentou resolver problemas | :exclamation: Nada | :exclamation: Nada |
**Eduardo Lima** | :exclamation: Nada | Pesquisou sobre filtros de pesquisa | Terminou de implementar barra de pesquisa | Mesmo de ontem | :x: Ausente | :exclamation: Nada | :exclamation: Nada |
**João Pedro** | :exclamation: Nada | Pesquisou sobre filtros de pesquisa | Terminou de implementar barra de pesquisa | Iniciou outra história | :x: Ausente | :x: Ausente | Estudou |
**William Almeida** | :exclamation: Escolheu US | Estudou sobre testes de aceitação | Começou com testes de aceitação | :x: Ausente | Pesquisou | Tentou realizar os testes | :exclamation: Nada |

## Histórico de Problemas
### 8/11
* :exclamation: Há dificuldade em encontrar material sobre paginação que caiba na implementação do projeto
* :exclamation: A dupla responsável ainda não sabe realizar testes de aceitação
### 9/11
* :white_check_mark: Testes de aceitação em andamento
* :exclamation: Persitência do problema com paginação
* :exclamation: Falta de documentação sobre *filtering* aplicável à arquitetura do projeto
### 10/11
* :white_check_mark: *filtering* concluído
* :exclamation: João não teve seu nome aparecendo no commit
* :exclamation: Os PRs estão demorando a ser aceitos
* :exclamation: Há problemas de sobrescrita de métodos relacionados à paginação
### 11/11
* :white_check_mark: Paginação em andamento
* :white_check_mark: PRs fechados
* :exclamation: Testes de aceitação não estão respondendo como esperado
* :exclamation: Especificação da US de automatizar Slot de Switch estava errada.
* :exclamation: Há dificuldade de pareamento entre Felipe Osório e Mateus Andrade
### 12/11
* :exclamation: Persistem os problemas sobre testes de aceitação
### 13/11
* :exclamation: Problemas com o método GET com as datas cadastradas no banco
* :exclamation: Persistem os problemas sobre testes de aceitação
### 14/11
* :exclamation: Problemas com serviço de Deploy contínuo
* :exclamation: Novamente demora para aceitação de PRs

## Entregas

**Histórias de Usuário** | **Status** |
---------|------------|
US32 Trecho de cabo | <ul> <li> __Concluído__ </li> </ul> |
TS07 Testes de aceitação | <ul> <li> __Não Concluído__ </li> </ul> |
US36 Paginação | <ul> <li> __Não Concluído__ </li> </ul> |
US26 Administrador<br>cadastrar perfis de usuário| <ul> <li> __Concluído__ </li> </ul> |
US04 Manter Slots dos Switches | <ul> <li> __Não Concluído__ </li> </ul> |
TS02 Realizar Deploy do FrontEnd | <ul> <li> __Concluído__ </li> </ul> |

Nenhuma das histórias teve PR aceito antes do término da Sprint, ocasionando em um Burndown que não caiu. Mas sabe-se que todas as histórias entregues foram enviadas entre o penúltimo e o último dia da Sprint.

## Velocity
<img src="https://i.imgur.com/FPt18zI.png" alt="Velocity Sprint 6">

## Retrospectiva
### Pontos negativos:
* Baixa produtividade
* Atraso do Deploy
* Dificuldade com automatização no Front
* Falta de busca de ajuda de outras pessoas
* Problemas com a Migration

### Pontos Positivos:
* Histórias estão saindo
* A maiorias das issues remanscentes são bem simples
* Relatórios das Dailys estão saindo

### Melhorias
* Melhorar o design do site
* Repensar o backlog
* Melhorar comunicação com o técnico
* Procurar ajuda de outros grupos
* Aumentar número de commits

## Cobertura de Testes
### Back
```
Name                                           Stmts   Miss  Cover
------------------------------------------------------------------
dgo/__init__.py                                    0      0   100%
dgo/admin.py                                       0      0   100%
dgo/migrations/0001_initial.py                     7      0   100%
dgo/migrations/__init__.py                         0      0   100%
dgo/models.py                                     24     24     0%
dgo/serializers.py                                25      0   100%
dgo/views.py                                      29      0   100%
gbic/__init__.py                                   0      0   100%
gbic/admin.py                                      0      0   100%
gbic/migrations/0001_initial.py                    7      0   100%
gbic/migrations/__init__.py                        0      0   100%
gbic/models.py                                     7      7     0%
gbic/serializers.py                               10      0   100%
gbic/views.py                                     13      0   100%
ipa/__init__.py                                    0      0   100%
ipa/admin.py                                       0      0   100%
ipa/migrations/0001_initial.py                     8      0   100%
ipa/migrations/__init__.py                         0      0   100%
ipa/models.py                                     58     54     7%
ipa/serializers.py                                61      0   100%
ipa/views.py                                      89      0   100%
sigi_op/__init__.py                                0      0   100%
sigi_op/serializers.py                            16      0   100%
sigi_op/settings.py                               28     28     0%
sigi_op/views.py                                  69     46    33%
technical_reserve/__init__.py                      0      0   100%
technical_reserve/admin.py                         1      1     0%
technical_reserve/migrations/0001_initial.py       6      0   100%
technical_reserve/migrations/__init__.py           0      0   100%
technical_reserve/models.py                        7      7     0%
technical_reserve/serializers.py                   6      0   100%
technical_reserve/views.py                         9      0   100%
underground_box/__init__.py                        0      0   100%
underground_box/admin.py                           0      0   100%
underground_box/migrations/0001_initial.py         7      0   100%
underground_box/migrations/__init__.py             0      0   100%
underground_box/models.py                         13     13     0%
underground_box/serializers.py                    15      0   100%
underground_box/views.py                          14      0   100%
------------------------------------------------------------------
TOTAL                                            529    180    66%
----------------------------------------------------------------------
Ran 38 tests in 0.151s

OK
Destroying test database for alias 'default'...
```
### Front
```
=============== Coverage summary ===============
Statements   : 42.47% ( 110/259 )
Branches     : 18.18% ( 4/22 )
Functions    : 38.46% ( 10/26 )
Lines        : 42.47% ( 110/259 )
================================================

```

## Métricas

Nesta Sprint foram coletadas as métricas de acordo com o fechamento da tag `v1.6` da API com a ferramenta [Pylint](https://www.pylint.org/), a ferramenta gera métricas de acordo com o PEP8 e outras métricas relacionadas. O projeto do front-end não foram geradas métricas devido as regras serem definidas no momento da compilação se não estiver de acordo o projeto não é compilado e não foram geradas métricas relevantes de acordo com a ferramenta `eslint-metrics`, então será desconsiderada a partir desta sprint a parte do front-end uma vez que o projeto está totalmente de acordo com as regras definidas.

Métricas da API geradas de acordo com a tag `v1.6`

```
Your code has been rated at 5.53/10
```