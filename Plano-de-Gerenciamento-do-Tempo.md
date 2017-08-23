#### Histórico de Versão
| Data | Versão | Descrição da alteração | Autor |
|------|--------|------------------------|-------|
|20/08/2017|0.1| Criando documento | Guilherme Sant'Ana |
|21/08/2017|0.2|Estipular duração das atividades| Guilherme Sant'Ana|
|21/08/2017|0.3|Desenvolver Cronograma| Guilherme Sant'Ana|
|22/08/2017|0.4|Controlar Cronograma| Guilherme Sant'Ana|
|22/08/2017|0.5|Controlar Cronograma| Guilherme Sant'Ana|
## Sumário

1. [Objetivo](https://github.com/fga-gpp-mds/2017.2-Grupo9/wiki/Plano-de-Gerenciamento-do-Tempo#1-objetivo)

2. [Processo de Gerenciamento de Tempo](#2-processo-de-gerenciamento-de-tempo)  
  2.1 [Planejar o Gerenciamento do Cronograma](#21-planejar-o-gerenciamento-do-cronograma)  
  2.2 [Definir as Atividades](#22-definir-as-atividades)  
  2.3 [Sequenciar as Atividades](#23-sequenciar-as-atividades)  
  2.4 [Estimar os Recursos das Atividades](#24-estimar-os-recursos-das-atividades)  
  2.5 [Estimar as Durações das Atividades](#25-estimar-as-dura%C3%A7%C3%B5es-das-atividades)  
  2.6 [Desenvolver Cronograma](#26-desenvolver-cronograma)  
  2.7 [Controlar o Cronograma](#27-controlar-o-cronograma)  

3. [Cronograma](https://github.com/fga-gpp-mds/2017.2-Grupo9/wiki/Plano-de-Gerenciamento-do-Tempo#3-cronograma)  
4. [Gráfico Gantter](#4-gráfico-gantter)  
5. [Referência Bibliográfica](#5-refer%C3%AAncia-bibliogr%C3%A1fica)  


# 1. Objetivo
O objetivo desse documento é planejar o tempo dedicado para as atividades que serão executadas pelos integrantes do time, tais como treinamentos, produção de documentos, reuniões com o cliente e com a equipe, ao decorrer da disciplina.

# 2. Processo de Gerenciamento de Tempo

## 2.1 Planejar o Gerenciamento do Cronograma
O gerenciamento do cronograma nada mais é do que estabelecer as diretrizes e documentos necessários para gerenciar as etapas de desenvolvimento do cronograma do projeto. Esta atividade é de extrema importância pois sem ela não a uma forma de gerenciamento do cronograma estabelecida entre os integrantes da equipe, o que impossibilita que atividades sejam futuramente remanejadas, caso necessário, com segurança.

## 2.2 Definir as Atividades
Essa etapa corresponde as atividades necessárias para produzir entregas incrementais do produto, para tal, os principais documentos de entrada necessário para essa atividade são o cronograma e a estrutura analítica do projeto. Para alcançar esse objetivo as atividades são divididas em pequenas iterações de trabalho, que são estimadas, programadas e monitoradas, isso permite que o desenvolvimento do produto seja controlado e não apresente um alto nível de risco.

## 2.3 Sequenciar as Atividades
Na etapa anterior as atividades necessárias para execução do projeto foram separadas em pequenas partes. O objetivo dessa etapa é priorizar essas atividades. Para isso é utilizado o método de diagrama de precedência (MDP) que é responsável por encontrar relacionamentos entre as atividades e construir uma sequência de execução das mesmas.

## 2.4 Estimar os Recursos das Atividades
Essa atividade é responsável por alocar recursos como tempo, pessoas e material que serão necessários para a execução de cada atividade dentro de cada pacote de trabalho. Ao final dessa etapa além da expecificação de recursos para cada atividade também será produzido uma estrutura analítica dos recursos, que é uma estrutura hierárquica dos mesmos, organizados por categoria ou tipo.

## 2.5 Estimar as Durações das Atividades
Essa etapa do processo consiste na estipulação de tempo para conclusão das atividades anteriormente organizadas levando em consideração a quantidade de recursos alocados para as mesmas. Além disso, esta etapa é realizada progressivamente conforme os dados sobre as atividades se tornam mais detalhados. Para produção de tais estimativas uma das técnicas que pode ser usada e a estimativa análoga. Essa técnica consiste na comparação do tempo de duração de um projeto anterior semelhante ao analisado.

Outra técnica que pode ser utilizada é a estimativa de três pontos. Nesta técnica são levados em consideração o grau de incerteza e risco de uma estimativa. As três estimativas consideradas por essa técnica são o **mais provável(tM)**, que leva em consideração os recursos prováveis, a produtividade etc, o **otimista (tO)**, que leva em consideração o melhor cenário da atividade, e o **pessimista (tP)**, que leva em consideração o pior cenário da atividade. Por meio desse método a **duração esperada (tE)** pode ser calculada por meio da equação de distribuição beta:

    tE = (tO+ 4tM + tP)/6

## 2.6 Desenvolver Cronograma
Essa etapa visa a construção do cronograma detalhado do projeto analisando todos os artefatos produzidos nas atividades anteriormente descritas. O artefato produzido por essa atividade é um modelo de cronograma que expõe as relações existentes entre as atividades bem como datas, durações e recursos planejados. Outro artefato produzido por essa etapa que pode ser citado aqui são os calendários do projeto. Esse artefato é responsável por expor as datas das atividades planejadas e apresenta a diferença dos dias disponíveis para completar atividades planejadas, dos dias não disponíveis.  

## 2.7 Controlar o Cronograma
Essa etapa é responsável por monitorar o execução das atividades previstas no cronograma. O objetivo dessa etapa é promover uma forma de verificar se as atividades estão sendo executado como planejado e, caso não estejam, propor medidas corretivas e de redução de riscos.  
Uma técnica que pode ser usada para o controle do cronograma é a **otimização de recursos**, que leva em consideração a disponibilidade dos mesmo com o tempo do projeto. Outras técnicas que podem ser utilizadas são as análises de desempenho, algumas dessas técnicas são:  
* Análise de Tendência: Verifica se o desempenho do cronograma está melhorando ou piorando. 
* Método do caminho crítico: Avalia o desempenho da equipe o longo do caminho crítico, ajuda a prever a data de término do projeto.
* Método da corrente crítica: Avalia o espaço de tempo restante com o espaço de tempo necessário para que a data de entrega esteja a uma distância segura do tempo de finalização do projeto.  

Ao final dessa etapa serão produzidos alguns artefatos, dentre eles as **informações sobre desempenho do trabalho**, que aplica os indicadores, variação de prazo e índice de desempenho de prazos, aos pacotes de trabalho da EAP, e as **previsões de cronograma**, que indicam eventos futuros do projeto com base nas informações atuais, dessa forma essas previsões são refinadas a cada novas informações de desempenho disponíveis.  

# 3. Cronograma
O cronograma utilizado pelos times GPP e MDS será feito na ferramenta [Gantter](https://gantter.com/) . Nesse documento deverão estar contidas todas as atividades que serão executadas por ambas as equipes bem como os integrantes de cada atividade

# 4. Gráfico Gantter
No gráfico da ferramente gantter será possível observar a ordem de execução de cada atividade, a dependência de cada atividade,sua hora de início e término.

# 5. Referência Bibliográfica
* PMI. Um guia do conhecimento em gerenciamento de projetos. Guia PMBOK® 5a. ed. - EUA: Project Management Institute, 2013