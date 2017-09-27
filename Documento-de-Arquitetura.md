# Documento de Arquitetura

## Histórico de Revisões
|Data|Versão|Descrição|Autor|
|:-:|:-:|:-:|:-:|
|28/08/2017|0.1|Iniciação do documento|Andrew Lucas, Lucas Vitor, Filipe Toyoshima, Gabriel Alves, William Almeida, João Pedro Martins|
|31/08/2017|0.1.1|Correção de erros ortográficos e de formatação| Lucas Vitor, Filipe Toyoshima, William Almeida, João Pedro Martins, Andrew Lucas|
|31/08/2017|0.2|Representação da Arquitetura| Eduardo Lima|
|03/09/2017|0.2.1|Correção de erros ortográficos e de formatação|Lucas Vitor|
|04/09/2017|0.3|Atualização da descrição dos casos de uso|Andrew Lucas|
|13/09/2017|0.4|Correção do documento e atualização do diagrama de casos de uso|Andrew Lucas|
|20/09/2017|0.5|Alteração do tópico 2. Representação da Arquitetura|Andrew Lucas|
|21/09/2017|0.6|Adição do caso de uso Manter Usuário|Andrew Lucas|
|23/09/2017|0.7|Atualização do diagrama de casos de uso|Andrew Lucas|
|25/09/2017|0.8|Descrições do banco de dados|Filipe Toyoshima|
|27/09/2017|0.9|Atualização da visão Lógica|Filipe Toyoshima|



## Sumário
1. [Introdução](#1-introdu%C3%A7%C3%A3o)   
  1.1. [Propósito](#11-prop%C3%B3sito)     
  1.2. [Escopo](#12-escopo)    
  1.3. [Definições, acrônimos e abreviações](#13-defini%C3%A7%C3%B5es-acr%C3%B4nimos-e-abrevia%C3%A7%C3%B5es)         
  1.4. [Visão geral](#15-vis%C3%A3o-geral)      
2. [Representação da Arquitetura](#2-representa%C3%A7%C3%A3o-da-arquitetura)   
3. [Metas e Restrições da Arquitetura](#3-metas-e-restri%C3%A7%C3%B5es-da-arquitetura)   
    3.1 [Metas](#31-metas)      
    3.2 [Restrições da Arquitetura](#32-restri%C3%A7%C3%B5es-da-arquitetura)
4. [Visão dos Casos de Uso](#4-vis%C3%A3o-dos-casos-de-uso)     
  4.1. [Atores de Caso de Uso](#41-atores-de-caso-de-uso)   
  4.2. [Descrições de Casos de Uso](#42-descri%C3%A7%C3%B5es-de-casos-de-uso)     
5. [Visão Lógica](#5-vis%C3%A3o-l%C3%B3gica)     
6. [Visão de Implementação](#6-vis%C3%A3o-de-implementa%C3%A7%C3%A3o)    
7. [Visão de Dados](#7-descrição-do-banco-de-dados)   
  7.1. [MER - Modelo Entidade Relação](#71-mer-modelo-entidade-rela%C3%A7%C3%A3o)   
  7.2. [DER - Diagrama Entidade Relação](#72-der-diagrama-entidade-rela%C3%A7%C3%A3o)
***
## 1. Introdução
### 1.1. Propósito
<div align="justify">Este documento fornece uma visão arquitetural abrangente do projeto SiGI-Op, usando diversas visões de arquitetura para representar diferentes características do sistema. Assim como define e registra as decisões arquiteturais significativas tomadas em relação ao sistema.</div>

### 1.2. Escopo
<div align="justify">Este documento abrange assuntos relacionados as metas e restrições da arquitetura, fornece uma visão dos casos de uso, uma visão lógica, descreve a estrutura geral do modelo de implementação, fornece uma perspectiva de armazenamento de dados persistentes do sistema, e por fim  descreve características de dimensionamento do software que têm um impacto na arquitetura.</div>

### 1.3. Definições, acrônimos e abreviações
<div align="justify">

**IPas -** Instituição Participante, Qualquer instituição conectada à GigaCandanga.<br>
**DGO -** Distribuidores Gerais Ópticos, Equipamento utilizado para acomodar e proteger as conexões ópticas.<br>
**Gbic -** Conversores de Interface Gigabit, Transceptor óptico interno usado em switches nas conexões de cabeamento estruturado.<br>
**Site -** local onde os equipamentos de conexão com a GigaCandanga se encontram em uma IPa.</div>


### 1.4. Visão geral
<div align="justify">
    Este artefato apresenta uma visão geral e detalhada da arquitetura do software que será desenvolvido. Para isso apresenta 4 visões diferentes, são elas: de casos de uso, lógica, de implementação e de dados, além de descrever os requisitos e objetivos do software que têm algum impacto sobre a arquitetura;</div>

## 2. Representação da Arquitetura
<div align="justify">  

Para desenvolver o projeto serão utilizados dois modelos de aquitetura, um no desenvlvimento da API REST e outro no desenvolvimento da aplicação front-end.  <br>  
Para o desenvlvimento do front-end será utilizado o VueJs, que é um framework java script, que utiliza a metodologia **MVVM (Model-View-ViewModel)**. A Model representa os dados que estamos lidando, na camada View contém comportamentos, eventos, e ligaçãos com os dados, e por fim a ViewModel, é a camada responsável pela ligação entre a Model e a View, contendo os métodos, comandos e outros pontos que ajudem a manter o estado da View e manipular a Model a partir de ações na View.  <br>
Resumidamente no MVVM, a Model contém os dados, a View contém os dados formatados para visualização e a ViewModel atua como ligação entre as duas camadas.<br>

No desenvolvimento da API REST será utilizado o framework Django em conjunto com o Django REST framework. O Django é um framework que utiliza da arquitetura **MTV (Model-Template-View)**, que comparado a estrutura **MVC (Model-View-Controller)**, a View é a camada chamada de Templates. O Controller, do MVC, está na View do MTV e parte embutida dentro do próprio Django e a model continua sendo a model mesmo. Porém, no projeto não utilizaremos a camada template do Django, pois o VueJs fará esse papel. Essa ligação entre o VueJs e a API REST, será feita através de métodos do protocolo HTTP através da URL.<br>

Segue ilustração da arquitetura utilizada no projeto:<br>

![](https://image.ibb.co/dZxU9Q/Arquitura_FINAL.png)

## 3. Metas e Restrições da Arquitetura
### 3.1 Metas
<div align="justify">
    O sistema que irá ser desenvolvido tem como meta arquitetural, ser suportado pelos navegadores web, como Google Chrome 60 ou superior, Mozilla Firefox 55 ou superior, Microsoft Edge 15 ou superior, Safari 8 ou superior, Internet Explorer 9 ou superior entre outros, com rapidez e agilidade. Além de entregar um sistema funcional ao usuário, o software tem como meta também a organização e estruturação de todo o código para a fácil manutenção e atualização de todo o sistema.</div>

### 3.2 Restrições da Arquitetura
<div align="justify">
    As tecnologias escolhidas são Python3 com framework Django REST API, VueJS e PostgreSQL. Como back-end será utilizado o Django, para cálculos, consultas no banco de dados, etc. Para a parte de interface o VueJS será a tecnologia a ser utilizada e o PostgreSQL será o banco de dados.
    Para ter acesso ao sistema o usuário necessitará de ter acesso a Internet. </div>

## 4. Visão dos Casos de Uso
![](https://image.ibb.co/fHWgtk/Use_Case_Diagram2.png)
[Clique aqui para ver a imagem maior](https://image.ibb.co/fHWgtk/Use_Case_Diagram2.png)

### 4.1. Atores de Caso de Uso

|  **Ator**  | **Descrição** |
|-:|:-|
| Técnico | Profissional responsável por administrar os dados |
### 4.2. Descrições de Casos de Uso

|  **Caso de Uso**  |  **Descrição**  |
|-:|:-|
|UC01: Manter IPA's| Cria, edita e exclui dados sobre IPA's|  
|UC02: Manter Contatoss|Cria, edita e exclui dados sobre Contatos|  
|UC03: Manter Sites|Cria, edita e exclui dados sobre Sites|  
|UC04: Manter Nobreaks| Cria, edita e exclui dados sobre Nobreaks|
|UC05: Manter Geradores|Cria, edita e exclui dados sobre Geradores|  
|UC06: Manter Switches| Cria, edita e exclui dados sobre Switches|
|UC07: Manter Slots dos Switches| Cria, edita e exclui dados sobre Slots dos Switches|
|UC08: Manter Portas dos slots|Cria, edita e exclui dados sobre Portas dos Slots|  
|UC09: Manter GBIC's|  Cria, edita e exclui dados sobre GBIC's|
|UC10: Manter DGO| Cria, edita e exclui dados sobre DGO|
|UC11: Manter Portas dos DGO's| Cria, edita e exclui dados sobre Portas dos DGO's|
|UC12: Manter Fibras Ópticas|  Cria, edita e exclui dados sobre Fibras Ópticas|
|UC13: Manter Segmentos|  Cria, edita e exclui dados sobre Segmentos|
|UC14: Manter Fibras de Uplink| Cria, edita e exclui dados sobre Fibras de Uplink|
|UC15: Manter Reservas Técnicas|Cria, edita e exclui dados sobre Reservas Técnicas|
|UC16: Manter Caixa Subterrânea| Cria, edita e exclui dados sobre Caixa Subterrânea|
|UC17: Manter Caixa de Emenda|Cria, edita e exclui dados sobre Caixa de Emenda|
|UC18: Manter Postes|Cria, edita e exclui dados sobre Postes|
|UC19: Manter Trechos de Cabo|Cria, edita e exclui dados sobre Trechos de Cabo|
|UC20: Manter Cabos de Acesso|Cria, edita e exclui dados sobre Cabos de Acesso|
|UC21: Manter Incidentes|Cria, edita e exclui dados sobre Incidentes|
|UC22: Manter Tubelooses|Cria, edita e exclui dados sobre Tubelooses|
|UC23: Manter Jumpers|Cria, edita e exclui dados sobre Jumpers|
|UC24: Identificar defeitos por queda de concentrador|Identifica defeitos causados pela queda de um concentrador|
|UC25: Identificar fibras fundidas|Mostra a numeração das fibras fundidas|
|UC26: Detalhar cabos de segmentos|Exibe informações sobre as fibras, seus estados e sobre as caixas de emenda de um cabo de segmento.|
|UC27: Apontar destinos de conexões entre fibras|Exibe informações sobre as fibras conectadas às portas dos switches e o destino final da conexão.|
|UC28: Identificar defeitos por rompimento de trecho de cabo|Identifica rompimentos nos trechos de cabos que estão causando defeito na rede|
|UC29: Manter Usuário|Cria, edita e exclui usuários do sistema, e manter sessão|


## 5. Visão Lógica

<a href="https://image.ibb.co/iX0kr5/Class_Diagram.png"><img src="https://image.ibb.co/iX0kr5/Class_Diagram.png" alt="classes" border="0"></a>
Clique na imagem para visualizar

## 6. Visão de Implementação

<div align="justify">
    O sistema adotado será o MTV (Model, Template, View), característico do framework da linguagem Django, sendo semelhante ao MVC, mais comum em outros frameworks. Na camada "Model", serão feitas as alterações relacionadas as informações, à "data" do sistema, incluindo validações, comportamentos e relacionamentos com outras informações. A camada "Template" é responsável pela forma da apresentação na página Web, fazendo o papel que a "View" faria em outros frameworks. Enquanto isso, a "View" da MTV fica responsável pela "ponte" entre a "Model" e a "Template", é uma função de retorno para uma URL específica, por que esta função de retorno descreve qual informação é apresentada.</div>

## 7. Descrição do Banco de dados

<div align="justify">
  A implementação fará uso do Sistema de Banco de Dados PostgreSQL, que é um sistema relacional open source. A escolha de um banco de dados relacional se deu através do escopo do problema, que exige um grande volume de informações e de relacionametos entre essas informações. Atualmente, o sistema PostgreSQL não tem um limite para o tamanho da base de dados, e suporta até até 32 TB por tabela. Inclui a maior parte dos tipos SQL:2008, incluindo INTEGER, NUMERIC, BOOLEAN, CHAR, VARCHAR, DATE, INTERVAL e TIMESTAMP. </div>

### 7.1. Digrama de Entidade relacional

<a href="https://image.ibb.co/gB7MuQ/MER_SIGI_OP_v6_0.png"><img src="https://preview.ibb.co/dMNAok/MER_SIGI_OP_v6_0.png" alt="MER SIGI OP v6 0" border="0" /></a><br>
Clique na imagem para vê-la em tamanho máximo

### 7.2. Diagrama Lógico

<a href="https://image.ibb.co/djz6Tk/Sigi_op_v9_0_architect_1.png"><img src="https://image.ibb.co/djz6Tk/Sigi_op_v9_0_architect_1.png" alt="Sigi_op_v9_0_architect_1" border="0"></a>
Clique na imagem para vê-la em tamanho máximo
