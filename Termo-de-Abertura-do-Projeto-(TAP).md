**Histórico de Revisão**

**Data** | **Versão** | **Descrição** | **Autor(es)**
---------|------------|---------------|---------------
19/08/2017 | 0.1      | Início do documento e Introdução | Harrison Pedro
19/08/2017 | 0.2      | Projeto e Justificativa | Harrison Pedro
19/08/2017 | 0.3      | Revisão dos tópicos Introdução, Projeto e Justificativa | Mateus Andrade
20/08/2017 | 0.4      | Objetivo do projeto, restrições e riscos | Harrison Pedro
20/08/2017 | 0.5      | Resumo do cronograma e marcos | Mateus Andrade
21/08/2017 | 0.6      | Tópico de definição dos Stakeholders| Gustavo Lopes e Guilherme Sant'Ana
21/08/2017 | 0.7      | Tópico de orçamento | Gustavo Lopes e Guilherme Sant'Ana
23/08/2017 | 0.8      | Produto do Projeto | Harrison Pedro

## Sumário

1. [Introdução](https://github.com/fga-gpp-mds/2017.2-Grupo9/wiki/Termo-de-Abertura-do-Projeto-(TAP)#1-introdu%C3%A7%C3%A3o)
2. [Projeto](https://github.com/fga-gpp-mds/2017.2-Grupo9/wiki/Termo-de-Abertura-do-Projeto-(TAP)#2-projeto)
3. [Justificativa](https://github.com/fga-gpp-mds/2017.2-Grupo9/wiki/Termo-de-Abertura-do-Projeto-(TAP)#3-justificativa)
4. [Objetivo do Projeto](https://github.com/fga-gpp-mds/2017.2-Grupo9/wiki/Termo-de-Abertura-do-Projeto-(TAP)#4-objetivo-do-projeto)
5. [Produto do Projeto](https://github.com/fga-gpp-mds/2017.2-Grupo9/wiki/Termo-de-Abertura-do-Projeto-(TAP)#5-produto-do-projeto)
6. [Restrições](https://github.com/fga-gpp-mds/2017.2-Grupo9/wiki/Termo-de-Abertura-do-Projeto-(TAP)#6-restrições)
7. [Riscos de alto nível](https://github.com/fga-gpp-mds/2017.2-Grupo9/wiki/Termo-de-Abertura-do-Projeto-(TAP)#7-riscos-de-alto-nível)
8. [Resumo do cronograma e marcos](https://github.com/fga-gpp-mds/2017.2-Grupo9/wiki/Termo-de-Abertura-do-Projeto-(TAP)#8-resumo-do-cronograma-e-marcos)
9. [Custos estimados do projeto](https://github.com/fga-gpp-mds/2017.2-Grupo9/wiki/Termo-de-Abertura-do-Projeto-(TAP)#10-custos-estimados-do-projeto)
10. [Stakeholders](https://github.com/fga-gpp-mds/2017.2-Grupo9/wiki/Termo-de-Abertura-do-Projeto-(TAP)#10-Stakeholders)
11. [Referências Biblográficas](https://github.com/fga-gpp-mds/2017.2-Grupo9/wiki/Termo-de-Abertura-do-Projeto-(TAP)#11-Referências-Bibliográficas)


# 1. Introdução
<p align = "justify"> O TAP visa autorizar formalmente o início do projeto Sistema de Gerênciamento de Infraestrutura -
 Operativo (SiGI-OP). Esse documento possibilita o gerente de projeto utilizar os recursos organizacionais que foram planejados para as atividades do projeto, contendo informações resumidas porém o suficiente para aprovação ou não do projeto. Algumas dessas informações constará o estudo de riscos, objetivos e justificativa do projeto, custos e entre outras.

# 2. Projeto
<p align = "justify"> O projeto Sistema de Gerênciamento de Infraestrutura -
 Operativo (SiGI-OP) consiste em criar um website com intuito de ajudar no monitoramento e visualização da rede de fibras óticas GigaCandanga e informar de forma automatizada o que é afetado na rede. Com esse projeto web, a equipe GigaCandanga conseguirá realizar diversas atividades que vai desde a realização de cadastramentos, exclusões, leitura dos itens que fazem parte do seu escopo, até a visualização de toda sua rede.

# 3. Justificativa
<p align = "justify"> A rede chamada de Rede comunitária de Ensino e Pesquisa do Distrito Federal (Redecomep-DF), também conhecida como GigaCandanga, foi um dos projetos implantados pelo Ministério da Ciência e Tecnologia, que teve como objetivo disponibilizar recursos a implantação de redes de alta capacidade, integrando instituições de pesquisa e de ensino superior.  
<p align = "justify"> Atualmente, o gerenciamento dos dados em relação a estrutura da rede GigaCandanga é feito por meio de planilhas eletrônicas baseados em banco de dados, na qual dificulta a integração e reuso desses dados em outros sistemas de informação. E um outro problema é o que é afetado na rede e o que deverá ser feito fica a cargo da mente do técnico e as planilhas não são muito eficientes, pois contém apenas informação bruta.

# 4. Objetivo do Projeto
<p align = "justify"> O objetivo do projeto é criar uma aplicação web com intuito de ajudar no monitoramento e visualização da rede de fibras óticas GigaCandanga e informar de forma automatizada o que é afetado na rede, com entrega final até o dia 08/12/2017. Como critério o sistema deverá atender os requisitos levantados e o sistema estar 90% testado.

# 5. Produto do Projeto
<p align = "justify"> A aplicação Web a que irá ser construída tem como público alvo a própria equipe técnica da rede GigaCandanga, que irá gerir e monitorará a rede de fibras óticas através da aplicação. A seguir, os requisitos de alto nível até então coletados:

* CRUDs de diversas entidades do contexto da rede (IPAs, Sites, Switches, Fibras);
* Identificação e visualização dos concentradores, segmentos, acessos e fibras.

# 6. Restrições

- O projeto deve ser construído utilizando tecnologia Python junto à Django Web;
- O projeto deve ser realizado apenas por membros das disciplinas de MDS e GPP;
- O projeto deve ser realizado durante o período de 4 meses;

# 7. Riscos de alto nível

**Nível** | **Descrição** | **Plano de Ação** 
----------|-------------------|-------------------|
Alto      |Quantidade de membros que pode dificultar uma comunicação/gerência eficaz | Sempre manter um bom relacionamento entre os membros junto a reuniões semanais
Alto      |Falta de conhecimento da tecnologia escolhida da maioria dos membros | Realizar dojos e treinamentos semanais sobre a tecnologia escolhida e sempre estar disponível para sanar dúvidas
Alto      |Problema com os equipamentos necessários | Emprestar um notebook secundário em horas marcadas para que o membro que possui o equipamento defeituoso não fique todo o tempo sem desenvolver.

# 8. Resumo do cronograma e marcos

O cronograma é baseado nas datas previstas nos planos de ensino das disciplinas Gestão de Portifólio e Projeto e Métodos de Desenvolvimento de Software as quais tevem seu início no dia 08/08/2017. No dercorrer do semestre letivo ocorrerão duas entregas sendo a primeira parcial a qual será adotado o RUP como metodologia de desenvolvimento e o projeto deverá contar com ao menos 30% de cobertura de testes nesta primeira etapa e a segunda será uma entrega final adotando-se métodos ágeis como metodologia com aspectos do Scrum e do XP (Extreme Programming), deverá contar com o mínimo 90% de cobertura de testes juntamente com testes de aceitação.

| **Pontos de controle** | **Data** | **Descrição** |
| ------- | ---- | --- |
| Release 01            | 16/09  | Entrega dos documentos previstos e entrega parcial do sistema |
| Release 02            | 14/12  | Entrega total da aplicação |

# 9. Custos estimados do projeto

## 9.1. Recursos Humanos

|            | **Quantidade de Pessoas** | **Horas Por Semana** | **Semanas** | Preço da hora por pessoa | Custo Final     |
|---|:---:|:---:|:---:|:---:|-----------------|
Membro (Metodologia Tradicional)|   12    |          10          |     6      |      R$ 15,30    |   R$ 11.016,00  |
Membro (Metodologia Ágil)|       12       |         10          |      17     |      R$ 15,30    |   R$ 31.212,00  | 
Coach         |            1              |          2           |      23 |      R$ 15,30    |   R$ 703,80  |
Custo Estimado|                           |                      |             |                  |   R$ 42.950,80  |

## 9.2. Equipamentos e Serviços

 **Descrição**| **Preço Unitários** | **Quantidade** | **Preço Final** |  
--------------|---------------------|----------------|-----------------|
Notebook Dell Inspiron 15 | R$ 4.000,00  |          12 |    R$ 48.000,00 |      
Banda Larga 25 MB       | R$ 70,00     | 4 meses | R$ 280,00  |      
Transporte       | R$ 10,00 (Ida e volta)   | 12 pessoas * 4 meses(26 dias úteis) | R$ 12480,00   | 
Custo Estimado          |              |                | R$ 60.760,00 |

## 9.3. Custo Total

 **Custo de Recursos Humanos**| **Custo de Equipamentos e Serviços** | **Custo Total Estimado** |  
------------------------------|--------------------------------------|--------------------------|
R$ 42.950,80                   |              R$ 60.760,00            |       R$ 103.710,80       |

# 10. Stakeholders

## 10.1. Cliente

Rede Comunitária de Ensino e Pesquisa – (Redecomep-DF) GigaCandanga, Leonardo Lazarte, Presidente do Comitê Gestor.

## 10.2. Equipe de Gerência

Os alunos de Gestão de Projetos e Portifólio de Software(GPP) atuarão como equipe de gerência do projeto, a fim de planejar, monitorar e realizar as decisões relacionadas ao produto a ser desenvolvido.


| Nome               | Email                          | Github    |
| ------------------ | ------------------------------ | --------- |
| Felipe Osório      | felipe.osorio72@outlook.com.br | [@felipe72](https://github.com/felipe72)             |
| Harrison Pedro     | hpedro1195@gmail.com           | [@peddrro](https://github.com/peddrro)               |
| Gustavo Lopes      | gustavo.ldbrito@gmail.com      | [@lopes05](https://github.com/lopes05)               |
| Guilherme Sant'Ana | guilherme.sant_ana@outlook.com | [@GDSRS](https://github.com/GDSRS)                   |
| Mateus Andrade     | mateusandrade080@gmail.com     | [@mateus-andrade](https://github.com/mateus-andrade) |

## 10.3. Equipe de Desenvolvimento

Os alunos da disciplina de Metodologias de Desenvolvimento de Software(MDS) atuarão como os desenvolvedores do produto, isso quer dizer, devem documentar os artefatos relacionados ao escopo do produto e produzir o que foi proposto pelo cliente.

| Nome               | Email                          | Github    |
| ------------------ | ------------------------------ | --------- |
| Andrew Lucas       | anlugueso@gmail.com            |[@andrewlucasgs](https://github.com/andrewlucasgs)    |
| João Pedro de Aquino Corrêa Martins | connorclone201@gmail.com |[@jpmartins201](https://github.com/jpmartins201)|
| Lucas Vitor de Paula | lucasvitorifg@gmail.com |[@Lucas362](https://github.com/Lucas362)|
| William Silva de Almeida | will.allmeida@gmail.com | [@WillAllmeida](https://github.com/WillAllmeida)|
| Filipe Toyoshima Silva | filipetoyoshima@gmail.com |[@filipetoyoshima](https://github.com/filipetoyoshima)|
| Eduardo Lima Ribeiro | eduardolimrib@gmail.com |[@Eduardolimr](https://github.com/Eduardolimr)|
| Gabriel Alves S. de Souza | gabrielsoares.prog@gmail.com |[@gitgabiru](https://github.com/gitgabiru)|

# 11. Referências Bibliográficas

* PMI. Um guia do conhecimento em gerenciamento de projetos. Guia PMBOK® 5a. ed. - EUA: Project Management Institute, 2013