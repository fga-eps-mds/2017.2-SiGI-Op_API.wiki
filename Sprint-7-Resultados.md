**Histórico de Revisão**

**Data** | **Versão** | **Descrição** | **Autor(es)**
---------|------------|---------------|---------------
29/11/2017 | 0.1      | Inicio do documento | Andrew Lucas

# Resultados da Sprint 7

## Quadro de presença das Dailies  


**Integrante / Dia** | **15/10** | **16/11** | **17/11** | **18/11** | **19/11** | **20/11** | **21/11**
---|---|---|---|---|---|---|---|  
Gustavo Lopes | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
Harrison Pedro | :x:  |:white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark:| :x: | :white_check_mark: |
Guilherme Sant'Ana | :white_check_mark: | :white_check_mark: | :x: |:white_check_mark:| :white_check_mark:|:white_check_mark: | :white_check_mark: |
Felipe Osório | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :x: |
Mateus Andrade | :white_check_mark: | :x: | :white_check_mark: | :x: | :x: | :white_check_mark: | :white_check_mark: |
Filipe Toyoshima | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :x: | :x: |
Gabriel Alves | :x: | :x: | :x: | :white_check_mark: | :x: | :white_check_mark: | :x: |
Lucas Vitor | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
Andrew Lucas | :x: | :white_check_mark: | :x: | :white_check_mark: | :white_check_mark: | :x: | :white_check_mark: |
Eduardo Lima | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :x: | :white_check_mark: | :white_check_mark: |
João Pedro | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
William Almeida | :x: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :x: | :white_check_mark: | :x: |

## Status das Histórias de usuário planejadas

A seguir estão descritos os quadros em relação as histórias planejadas para a Sprint.

**Issue** | **História** | **Pontuação** | **Status** |
:--|---|:-:|:-:|
\#122 |[Mostrar as conexões entre os componentes do mapa](https://github.com/fga-gpp-mds/2017.2-sigi-op_api/issues/122)| 8 | __Não Concluído__ |
\#134 |[Realizar processos de criação de site](https://github.com/fga-gpp-mds/2017.2-SiGI-Op_API/issues/134)| 8 | __Não Concluído__ |
\#135 |[Refatorar necessidade de alguns atributos.](https://github.com/fga-gpp-mds/2017.2-SiGI-Op_API/issues/135)| 3 | __Não Concluído__ |
\#137 |[Criar barra superior](https://github.com/fga-gpp-mds/2017.2-SiGI-Op_API/issues/137)| 1 | __Concluído__ |
\#138 |[Página de perfil do usuário](https://github.com/fga-gpp-mds/2017.2-SiGI-Op_API/issues/138)| 2 | __Não Concluído__ |
\#139 |[Deploy Contínuo](https://github.com/fga-gpp-mds/2017.2-SiGI-Op_API/issues/139)| 3 | __Concluído__ |
\#140 |[Iniciar sessão deslogado](https://github.com/fga-gpp-mds/2017.2-SiGI-Op_API/issues/140)|2| __Concluído__ |
\#141 |[Corrigir Erros acusados pelo Pylint ](https://github.com/fga-gpp-mds/2017.2-SiGI-Op_API/issues/141)| 3 | __Concluído__ |
|||**Pontos entregues**|**9/30**|


## [Burndown](https://github.com/fga-gpp-mds/2017.2-SiGI-Op_API/pulls#reports?report=burndown&milestoneId=2923156&showPRs=false)

## Velocity

![Velocity](https://i.imgur.com/NOmDeB2.png)

## Retrospectiva

### Pontos positivos:
- Realização de muitas histórias
- Deploy continuo

### Pontos negativos:
- Falta de comunicação.
- Falta de feedback do cliente, por não ter reunião;
- Dificuldade na TS, falta de colaboracao dos outros membros
- Falta de tempo, devia ter feito mais histórias
- Demora na Refatoração da paginação afetou outra história
- Muito tempo gasto fora da história escolhida.

### Pontos a melhorar:
- Comunicação
- Criar o hábito de olhar o Slack. Fechar as issues quando aceitar PR.
- Maior comprometimento do integrantes da equipe.
- Melhorar planejamento, para que uma história não atrapalhar outra.
- Realizar a história de uma forma que não afete futuras histórias

## Cobertura de testes

No repositório de back-end: 66% de cobertura.
```
------------------------------------------------------------------
TOTAL                                            384    129    66%
----------------------------------------------------------------------
```

No repsitório de front-end: 40% de cobertura.

```
=============================== Coverage summary ===============================
Statements   : 40.48% ( 117/289 )
Branches     : 25% ( 10/40 )
Functions    : 28.57% ( 8/28 )
Lines        : 40.48% ( 117/289 )
================================================================================
```


## Métricas

Nesta Sprint foram coletadas as métricas de acordo com o fechamento da tag `v1.7` da API com a ferramenta [Pylint](https://www.pylint.org/), a ferramenta gera métricas de acordo com o PEP8 e outras métricas relacionadas. O projeto do front-end não foram geradas métricas devido as regras serem definidas no momento da compilação se não estiver de acordo o projeto não é compilado e não foram geradas métricas relevantes de acordo com a ferramenta `eslint-metrics`, então será desconsiderada a partir desta sprint a parte do front-end uma vez que o projeto está totalmente de acordo com as regras definidas.

Métricas da API geradas de acordo com a tag `v1.7`

```
Your code has been rated at 9.63/10 (previous run: 5.53/10, +4.10)
```