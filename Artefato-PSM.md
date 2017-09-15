**Histórico de Revisão**

**Data** | **Versão** | **Descrição** | **Autor(es)**
---------|------------|---------------|---------------
13/09/2017 | 0.1      | Início do documento | Guilherme Sant'Ana
14/09/2017 | 0.2      | Indicadores | Guilherme Sant'Ana

# 1. Introdução
O objetivo desse documento é relatar os objetivos e as métricas que serão coletadas durante o período da disciplina, visando auxiliar na concretização das expectativas dos integrantes e para assegurar a entrega no prazo e de um produto de qualidade para o cliente final.
# 2. Necessidades de informação
## 2.1 Objetivos
  * Qualidade do Produto  
      * O software será o principal responsável por gerenciar uma importante rede de comunicações mantida por 
funcionários técnicos e professores da universidade de brasília, dessa forma a alta qualidade do produto é uma caracteristica indispensável para a solução do problema enfrentado pela equipe de gestão da rede.  
  * Dedicação da Equipe
     * Por se tratar de nenhum integrante da equipe ja possuir experiência com a maioria das tecnologias trabalhadas no projeto e por ser tratar de um software que será responsável por gerenciar uma importante estrutura para universidade a dedicação de cada membro da equipe é vital para que o projeto seja concluído dentro do prazo da discliplina.
## 2.2 Necessidades de Informação  
  * Qualidade do Código 
    * As caracteristicas do código do produto como complexidade, testes e folha de estilo mostram a robustez do software produzido.
  * Dedicação da equipe
    * Avaliação das horas trabalhadas por cada integrante e os artefatos produzidos pelos mesmos.
# 3.Medidas
## 3.1 Medida básica
### 3.1.1 Folha de estilo  
|||
| :----- | :----- |
| **Nome**                    | Folha de estilo |
| **Descrição**               | Somatório dos erros encontrados referentes a folha de estilo padrão da linguagem utilizada |
| **Categoria**               | Qualidade do Produto |
| **Atributos**               | Código |
| **Tipo de obtenção**        | Objetiva |
| **Tipo de escala**          | Nominal |
| **Valores limites**         | Max: 0 Min: todas as linhas do projeto|
| **Unidade**                 | pep8 erro |
| **Método ou procedimento para coleta**                    | Executar a ferrementa pylint em seus devidos arquivos no projeto e seguindo os padrões estabelecidos nas folhas de estilo pip8, airbnb,airbnb css e Google HTML Style Guide |
| **Local de armazenamento**   | Serão armazenadas na ferramenta stylesheets do Google|
### 3.1.2 Testes
|||
| :----- | :----- |
| **Nome**                    | Testes |
| **Descrição**               | quantidade  de linhea onde foram realizados testes no código |
| **Categoria**               | Qualidade do Produto |
| **Atributos**               | Código |
| **Tipo de obtenção**        | Objetiva |
| **Tipo de escala**          | Nominal |
| **Valores limites**         | Max: somatório de todas as linhas do código Min: 0 |
| **Unidade**                 | linhas testadas |
| **Método ou procedimento para coleta**                    | Execução do coveralls |
| **Local de armazenamento**   | Armazenado no coveralls|
### 3.1.3 Complexidade Ciclomática
|||
| :----- | :----- |
| **Nome**                    | Complexidade ciclomática |
| **Descrição**               | Avalia a complexidade ciclomática das funções do código |
| **Categoria**               | Qualidade do Produto |
| **Atributos**               | Código |
| **Tipo de obtenção**        | Objetiva |
| **Tipo de escala**          | Nominal |
| **Valores limites**         | Max:  Min:  |
| **Unidade**                 | -- |
| **Método ou procedimento para coleta**  | -- |
| **Local de armazenamento**  | Serão armazenadas na ferramenta stylesheets do Google |
### 3.1.3 Total de linhas
|||
| :----- | :----- |
| **Nome**                    | Total de linhas |
| **Descrição**               | Somatório das linhas inseridas |
| **Categoria**               | Qualidade do Produto |
| **Atributos**               | Código |
| **Tipo de obtenção**        | Objetiva |
| **Tipo de escala**          | Razão |
| **Valores limites**         | Max: total de linhas do projeto Min: 0 |
| **Unidade**                 | número de linhas de código |
| **Método ou procedimento para coleta**  | Utilizando a ferramento Coveralls |
| **Local de armazenamento**  | Serão armazenadas na ferramenta Coveralls |
### 3.1.4 Horas Trabalhadas
|||
| :----- | :----- |
| **Nome**                    | Horas Trabalhadas |
| **Descrição**               | Somatório de horas de trabalho de cada integrante do time|
| **Categoria**               | Dedicação da equipe |
| **Atributos**               | Horas |
| **Tipo de obtenção**        | Objetiva |
| **Tipo de escala**          | Razão |
| **Valores limites**         | Max: Não possui  Min: 0|
| **Unidade**                 | horas |
| **Método ou procedimento para coleta**                    | Será utilizada a ferramenta Wakatime e a planilha de horas disponível para todos os integrante no Google drive |
| **Local de armazenamento**   | Serão armazenadas na ferramenta stylesheets do Google|

### 3.1.4 Duplicação de código
|||
| :----- | :----- |
| **Nome**                    | Duplicação de Código |
| **Descrição**               | Somatório do número de linhas de código duplicadas|
| **Categoria**               | Qualidade do Produto |
| **Atributos**               | Código |
| **Tipo de obtenção**        | Objetiva |
| **Tipo de escala**          | Razão |
| **Valores limites**         | Max: Todas as linhas do código  Min: 0|
| **Unidade**                 | código duplicado |
| **Método ou procedimento para coleta**                    | -- |
| **Local de armazenamento**   | Serão armazenadas na ferramenta stylesheets do Google|

[//]: # (pandas ??)

## 3.2 Medida derivada
### 3.2.1 Cobertura de Testes
|||
| :----| :----|
| **Nome**                    | Cobertura de testes |
| **Descrição**                    | Medir a porcentagem de testes realizados no código|
| **Categoria**                    | Qualidade do Produto|
| **Atributos**                    | Código|
| **Medidas básicas relacionadas**                    | Linhas testadas e total de linhas|
| **Fórmula de obtenção**                    | linhas testadas/total de linhas|
| **Tipo de escala**                    | Razão|
| **Valores limites**                    | Max: 100% Min: 0%|
| **Unidade**                    | Porcentagem do código testado|
| **Método ou procedimento para coleta**          | Execução do coveralls|
| **Local de armazenamento**                    | Será armazenado na ferramenta coveralls|



## 3.3 Indicador
### 3.3.1 Segurança do Produto
|||
| :----| :----|
|**Nome**|garante o produto em funcionamento|
|**Descrição**|As funcionalidades dos software são avaliadas quanto ao funcionamento esperado|
|**Categoria**|Qualidade do produto|
|**Categorização**|Cobertura de código|
|**Local de armazenamento**|ferramenta coveralls|
|**Análise do indicador**|A cobertura final do produto deve ser de 90%|
|**Ações recomendadas**|Para realizar a build é necessário atingir a porcentagem de teste especificada|
### 3.3.2 Manutenibilidade
|||
| :----| :----|
|**Nome**|garante a evolução do produto|
|**Descrição**|O estilo de código é avaliado|
|**Categoria**|Qualidade do produto|
|**Categorização**|Duplicação do código, Folha de estilo e Complexidade ciclomática|
|**Local de armazenamento**|pylint|
|**Análise do indicador**|A duplicação de código não deve ultrapassar 30% do total de linhas e o código deve seguir o estilo proposto pela equipe|
|**Ações recomendadas**|Análise das métricas ao final de toda iteração|
### 3.3.3 Dedicação 
|||
| :----| :----|
|**Nome**|garante que os integrantes do time se comprometerão com o desenvolvimento do produto|
|**Descrição**|As horas de cada integrante são monitoradas|
|**Categoria**|Dedicação|
|**Categorização**|Coleta de horas trabalhadas|
|**Local de armazenamento**|Será armazenada na ferramenta stylesheets do Google|
|**Análise do indicador**|Cada integrante deverá possuir mais de 10 horas de trabalho por semana|
|**Ações recomendadas**|Monitoramento das atividades dos integrantes durante a iteração|