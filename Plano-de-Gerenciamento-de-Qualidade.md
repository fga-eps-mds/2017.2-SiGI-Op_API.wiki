**Histórico de Revisão**

**Data** | **Versão** | **Descrição** | **Autor(es)**
---------|------------|---------------|---------------
08/09/2017 | 0.1      | Início do documento, Introdução, Processos | Harrison Pedro
10/09/2017 | 0.2      | Planejamento, Garantia de Qualidade, Controle de Qualidade | Harrison Pedro


## Sumário

1. [Introdução](https://github.com/fga-gpp-mds/2017.2-SiGI-Op_API/wiki/Plano-de-Gerenciamento-de-Qualidade#1-introdu%C3%A7%C3%A3o)
2. [Processos](https://github.com/fga-gpp-mds/2017.2-SiGI-Op_API/wiki/Plano-de-Gerenciamento-de-Qualidade#2-processos)
3. [Planejamento](https://github.com/fga-gpp-mds/2017.2-SiGI-Op_API/wiki/Plano-de-Gerenciamento-de-Qualidade#3-planejamento)
4. [Garantia de Qualidade](https://github.com/fga-gpp-mds/2017.2-SiGI-Op_API/wiki/Plano-de-Gerenciamento-de-Qualidade#4-garantia-de-qualidade)
5. [Controle de Qualidade](https://github.com/fga-gpp-mds/2017.2-SiGI-Op_API/wiki/Plano-de-Gerenciamento-de-Qualidade#5-controle-de-qualidade)
6. [Referências Bibliográficas](https://github.com/fga-gpp-mds/2017.2-SiGI-Op_API/wiki/Plano-de-Gerenciamento-de-Qualidade#6-referências-bibliográficas)

# 1. Introdução
<p align = "justify"> Esse documento visa identificar indicadores relevantes ao projeto e como obtê-los garantindo conformidade com os requisítos levantados. E também determinar como a política de qualidade será implementada pela equipe do projeto no decorrer das atividades.

# 2. Processos
<p align = "justify"> O PMBOK fornece uma visão de três principais processos de gerenciamento de qualidade.

* <b>Planejamento da Qualidade</b>: Identificar requisitos e padrões da qualidade do projeto e do produto e documentar como o projeto demonstrará a conformidade.
* <b>Garantia da Qualidade</b>: Avaliar periodicamente o desempenho geral do projeto buscando assegurar a satisfação dos padrões relevantes de qualidade.
* <b>Controle da Qualidade</b>: Monitorar e registrar os resultados das coletas para avaliar a performance e recomendar mudanças necessárias.

# 3. Planejamento
<p align = "justify"> O processo de medição e análise adotado será o <i>Pratical Software and Systems Measurement</i> (PSM), na qual se dará as identificações e definições das métricas.

### 3.1 PSM
<p align = "justify">É um modelo para mensuração de projetos de software. O PSM utiliza dois modelos integrados, <b>Modelo de processo</b> e o <b>Modelo de informação</b>.

#### 3.1.1 Modelo de Processo
<p align = "justify">Esse modelo serve de guia para condução das atividades de medição em um projeto de software. Abaixo está ilustrado o processo básico desse modelo.
<br>
<img src="https://i.imgur.com/tesdlEN.png" width="700" align="center">

##### 3.1.1.1 Estabelecer e sustentar comprometimento
<p align = "justify">Inclui atividades comuns a qualquer projeto, como obter comprometimento organizacional, definir responsabilidades, prover recursos e rever o progresso da mensuração.

##### 3.1.1.2 Planejar medição
<p align = "justify">Inclui atividades como identificar e priorizar necessidades de informação, selecionar e especificar as medidas a serem utilizadas no projeto e integrar mensuração aos processos do projeto.

##### 3.1.1.3 Executar medição
<p align = "justify">Inclui atividades como coletar e processar dados, analisar dados e produzir recomendações para a equipe.

##### 3.1.1.4 Avaliar medição
<p align = "justify">Inclui atividades como avaliar as medidas, avaliar o processo de mensuração e identificar e implementar melhorias.

#### 3.1.2 Modelo de Informação
<p align = "justify">Define uma estrutura de como definir as medidas que irão ser utilizadas no projeto. Abaixo está ilustrado como esse modelo é estruturado.

<br>
<img src="https://i.imgur.com/fyCEOts.png" width="700" align="center">

##### 3.1.1 Construção Mensurável
<p align = "justify">Essa etapa consiste na definição das seguintes entidades:

* **Medida básica**: Medida que inclui um único atributo, ou seja, inclui um atributo mensurável de uma entidade, um método para quantificação do atributo e um valor resultante da aplicação do método. E devem ser documentadas da seguinte forma:

| Campo                       | Descrição                      |
| --------------------------- | ------------------------------ |
| **Nome**                    | Nome da medida básica coletada |
| **Descrição**                    | Descreve brevemente a medida|
| **Categoria**                    | Categoria ao qual se encaixa a medida|
| **Atributos**                    | Indicar quais são os atributos associados|
| **Tipo de obtenção**                    | Subjetiva | Objetiva|
| **Tipo de escala**                    | Nominal | Ordinal | Intervalo | Razão|
| **Valores limites**                    | Indicar os possíveis valores aceitáveis|
| **Unidade**                    | Unidade de medida da métrica|
| **Método ou procedimento para coleta**                    | Procedimentos coleta dos dados|
| **Local de armazenamento**                    | Local de armazenamento das medidas|

* **Medida derivada**: Medida que incorpora observações de um atributo, ou informação de 2 ou mais atributos. Inclui 2 ou mais valores de medidas básicas ou derivadas, uma função matemática de combinação de valores e um valor resultante da função. E devem ser documentadas da seguinte maneira:

| Campo                       | Descrição                      |
| --------------------------- | ------------------------------ |
| **Nome**                    | Nome da medida derivada coletada |
| **Descrição**                    | Descreve brevemente a medida|
| **Categoria**                    | Categoria ao qual se encaixa a medida|
| **Atributos**                    | Indicar quais são os atributos associados|
| **Medidas básicas relacionadas**                    | Indicar quais são as medidas básicas associadas|
| **Fórmula de obtenção**                    | Indicar como pode ser calculada ou obtida|
| **Tipo de escala**                    | Nominal | Ordinal | Intervalo | Razão|
| **Valores limites**                    | Indicar os possíveis valores aceitáveis|
| **Unidade**                    | Unidade de medida da métrica|
| **Método ou procedimento para coleta**                    | Procedimentos coleta dos dados|
| **Local de armazenamento**                    | Local de armazenamento das medidas|

* **Indicadores**: Fornece uma estimativa ou avaliação de atributos em relação com as Necessidades de Informação definidas. Inclui valores de medidas básicas ou derivadas, um modelo de análise combinando os valores, um valor resultante da aplicação do modelo e um critério de decisão utilizado para avaliar o valor do indicador. E devem ser documentados da seguinte forma:

| Campo                       | Descrição                      |
| --------------------------- | ------------------------------ |
| **Nome**                    | Nome do indicador |
| **Descrição**                    | Descreve brevemente o indicador|
| **Categoria**                    | Categoria ao qual se encaixa o indicador|
| **Categorização**                    | Indicar quais são as medidas associadas|
| **Local de armazenamento**                    | Local de acesso ao indicador|
| **Análise do indicador**                    | Indicar quais são os valores aceitáveis|
| **Ações recomendadas**                    | Descreve quais ações são recomendáveis para a análise do indicador|

# 4. Garantia de Qualidade

<p align = "justify">A garantia de qualidade será alcançada através da aplicação dos processos do <b>PSM</b>, logo ela será alcançada por meio da verificação da qualidade dos resultados obtidos através das medições realizadas.

# 5. Controle de Qualidade

<p align = "justify">Controle de qualidade é definido como um processo e métodos usados para monitorar o trabalho e os resultados das atividades de qualidade, para então executarem as recomendações necessárias. 
Após as métricas serem coletadas, a técnica de <b>Inspeção</b> deve ser utilizada para o controle de qualidade. Buscando verificar se a qualidade que as métricas indicam realmente são verificadas.

## 5.1 Inspeção

A inspeção consiste no exame do produto para determinar sua conformidade com os padrões definidos. O exame deve ser a verificação das métricas e qualidades esperadas e já definidas.

As inspeções deve ser divida em <b>Documentos</b>, <b>Código<b/> e <b>Recursos Humanos</b>.

# 6. Referências Bibliográficas

PMI. Um guia do conhecimento em gerenciamento de projetos. Guia PMBOK 5a. ed. - EUA: Project Management Institute, 2013.

PSM. Measures for Success: Lessons Learned from Applying PSM. EUA: Department of Defense US Army, 2004.

Aguiar, Maurício. Pratical Software Measurement: O CMM da Mensuração?. Disponível em:
 <http://www.metricas.com.br/downloads/PSM_CMM_Mensuracao_Software.pdf>

Ferreira, Marcelo e Temporim, Arthur. 2017.1-PlataformaJogosUnB. Disponível em: <https://github.com/fga-gpp-mds/2017.1-PlataformaJogosUnB/wiki/Plano-de-Gerenciamento-de-Qualidade>

Aguiar, Maurício. Gerenciamento Objetivo de Projetos com PSM. Disponível em: <http://www.bfpug.com.br/Exame%20CSMS/PSM/Apresentacao_PSM_BFPUG_2009-04-27.pdf>

