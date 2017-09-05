### Histórico de Versão

| Data | Versão | Descrição | Autor(es) |
| :---: | :---: | --- | :---: |
| 23/08/2017 | 0.1| Elaboração Inicial | Guilherme Sant'Ana|
| 31/08/2017 | 0.2| Análise SWOT e Registro de Riscos  | Guilherme Sant'Ana|
| 01/09/2017 | 0.3| Registro de Riscos e Resposta aos Riscos | Guilherme Sant'Ana|  
| 02/09/2017 | 0.4| Estrutura Analítica dos Riscos  | Guilherme Sant'Ana|  
| 03/09/2017 | 0.4| EAR e Análise quantitativa | Guilherme Sant'Ana|  

# Sumário
1. [Identificação dos Riscos](#1-identificação-dos-riscos)  
2. [Estrutura Analítica dos Riscos](#2-estrutura-analítica-dos-riscos)  
3. [Registro dos Riscos](#3-registro-dos-riscos)  
4. [Respostas aos Riscos](#4-respostas-aos-riscos)  
5. [Análise quantitativa](#5-análise-quantitativa)

# 1. Identificação dos Riscos  
## 1.2 Análise SWOT
[comment]: # (PQP, Isso está uma merda)
![SWOTV1.0](https://github.com/GPP-MDS-2016/ImagensDaWiki/blob/master/swot.png)
# 2. Estrutura Analítica dos Riscos  
![EARV0.2](https://github.com/GPP-MDS-2016/ImagensDaWiki/blob/master/EAR.png)  
[EARV0.1](https://github.com/GPP-MDS-2016/ImagensDaWiki/blob/master/ear.png)  
## 2.1 Decrição da EAR   
### 2.1.1 Técnico
| **Atividade** | **Descrição** |
| :---: | :---: |
| Tecnologia | Relacionado aos riscos impostos pela escolha da tecnologia para desenvolvimento do projeto |
| Requisitos | Riscos relacionados ao entendimento do problema exposto pelo cliente |
| Complexidade | Referente a complexidade do escopo do projeto |
| Complexidade da interface | Referente a complexidade de disposição das informações da rede para o cliente de forma simples e intuitiva|
| Qualidade | Refere-se ao nível de dificuldade para utilização das funcionalidades do produto |  
### 2.1.2 Externo
| **Atividade** | **Descrição** |
| :---: | :---: |
| Funcionários Terceirizados | Funcionários responsáveis por realizar a manutenção na rede |  
| Condições externas | Relacionado a todos os tipos de agentes externos que possam vir a degradar a estrutura física da rede como funcionários, mundanças climáticas etc. |
### 2.1.3 Organizacional
| **Atividade** | **Descrição** |
| :---: | :---: |
| Dependências do Projeto | Refere-se a ordem que cada atividade de ser executada e aos funcíonario técnicos responsáveis por manter os dados da rede atualizados |  
| Recursos | Relacionado ao tempo e aos integrantes do grupo disponíveis para executar cada atividade do projeto |  
| Cliente | Aceitação do cliente sobre as atividades e decisões da equipe |  
### 2.1.4 Gerenciamento de Projetos
| **Atividade** | **Descrição** |
| :---: | :---: |
| Estimativas | Previsões de custo e tempo necessários para o desenvolvimento do projeto |  
| Planejamento | Criação do cronograma contendo as atividades necessárias para conclusão do projeto, bem como os recursos de cada atividade e as datas que devem ser executadas |  
| Comunicação | Estabelecer meios de comunicações entre a equipe de desenvolvimento e o cliente por meio de um plano de comunicações |  
| Dedicação | Tempo dedicado de cada integrante ao projeto |  

# 3. Registro dos Riscos  
## 3.1 Riscos Negativos  
| **ID** | **Risco** | **Descrição** | **Impacto** | **Nível** |
| :---: | :---: | --- | :---: | :---:|
| R01 | Configuração de ambiente | Ambiente de desenvolvimento não é o mesmo para os integrantes do time | Atraso para o desenvolvimento de funcionalidades | Alto|
| R02 | Equipe Grande | Equipe possui membros em excesso | Atrapalha o planejamento ocasionando atrasos no projeto | Alto|
| R03 | Nova tecnologia | Equipe não possui conhecimentos necessários para execução do projeto  | Atrasos na entrega, não desenvolvimento de algumas funcionalidades | Alto|
| R04 | Falha na execução de tarefas | Sistema não opera de acordo com as especificações do cliente | Cliente insatisfeito com o trabalho entregue | Alto |    
| R05 | Falha na aplicação dos testes | Dificuldade de aplicar testes no front-end do projeto | Não possuir 90% de cobertura de código ao final da disciplina | Alto |    
| R06 | Equipamentos | Um membro da equipe perder ou possuir o equipamento utilizado na disciplina furtado ou inviabilizado de alguma forma | Indisponibilidade do membro trabalhar e estudar assuntos relacionados ao projeto | Alto |    
| R07 | Desistência | Um membro da equipe trancar a matéria | Os outros membros podem se sentir desanimados | Alto |    
| R08 | Elicitar erroneamente os requisitos | Os requisitos não foram entendidos corretamente pela equipe de desenvolvimento | Produção de um projeto que não atende as necessidades dos clientes | Alto |    
| R09 | Tamanho do escopo | O escopo do projeto é extenso | Não desenvolvimento de todas as funcionalidades do sistema | Médio |    
| R10 | Recuso da tecnologia | Cliente pode não gostar da tecnologia utilizada para construção do projeto | Cliente insatisfeito com a equipe de desenvolvimento | Alto |    
| R11 | Complexidade dos dados | Grande número de dados serão modelados no sistema e estes possuem muitas dependências entre si | Não desenvolvimento da estrutura de dados do sistema | Baixo |    

## 3.2 Riscos Positivos  
| **ID** | **Risco** | **Descrição** | **Impacto** | **Nível** |
| :---: | :---: | --- | :---: | :---:|
| R01 | Contratação | Possível contratação de alguns membros da equipe para prosseguir com o desenvolvimento do projeto | Aumento da motivação dos integrantes | Baixo |
# 4. Respostas aos riscos  
## 4.1 Riscos Negativos  
| **ID** | **Descrição** | **Impacto** | **Ação** |
| :---: | :---: | --- | :---: |
| R01 | Ambiente de desenvolvimento não é o mesmo para os integrantes do time | Alto | Utilização do Docker para configuração de ambiente|
| R02 | Equipe possui membros em excesso | Alto | Aumentar a comunicação entre os membros da equipe, incentivar que todos os membros se ajudem |
| R03 | Equipe não possui conhecimentos necessários para execução do projeto  | Alto | Realizar diversos dojos para garantir que os integrantes possuam um conhecimento aceitavel sobre a tecnologia|
| R04 | Sistema não opera de acordo com as especificações do cliente | Alto | Validar constantemente com o cliente as funcionalidades já implementadas|    
| R05 | Dificuldade de aplicar testes no front-end do projeto | Alto | Realizar dojos de testes da tecnologia |    
| R06 | Um membro da equipe perder ou possuir o equipamento utilizado na disciplina furtado ou inviabilizado de alguma forma | Alto | Realização intensiva de pareamento até o integrante recurperar o equipemento |    
| R07 | Um membro da equipe trancar a matéria | Alto | Mostrar aos integrates da equipe a importância do projeto para seus currículos |    
| R08 | Os requisitos não foram entendidos corretamente pela equipe de desenvolvimento | Alto | Validar constantemente os requisitos elicitados com o cliente |    
| R09 | O escopo do projeto é extenso | Médio | Seguir o cronograma planejado |    
| R10 | Cliente pode não gostar da tecnologia utilizada para construção do projeto | Alto | Apresentar para o cliente os motivos pelo qual a tecnologia foi escolhida |    
| R11 | Grande número de dados serão modelados no sistema e estes possuem muitas dependências entre si | Baixo | Todos os integrantes devem possuir o conhecimento total das estruturas armazenadas e participar dos dojos da tecnologia |    
# 5. Análise quantitativa
## 5.1 Matriz de Probabilidade   
| **Impacto** | **probabilidade** |
| :---: | :---: |
| Muito Baixo | Menor que 20% |
| Baixo | 21% a 40% |
| Médio | 41% a 60% |
| Alto | 61% a 80% |
| Muito Alto | Acima de 80% |
## 5.2 Matriz de Impacto  
| **Impacto** | **Descrição** |
| :---: | :---: |
| Muito Baixo | Não afeta significativamente o projeto |
| Baixo | Afeta o projeto mas é facilmente contornado |
| Médio | Pode causar atrasos ao projeto mas não são tão signifivativos |
| Alto | Pode causar significativos atrasos no projeto |
| Muito Alto | Pode impedir o projeto de ser concluído |