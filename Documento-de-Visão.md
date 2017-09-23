# Documento de Visão

## Histórico de Recisões
| Data | Versão | Descrição | Autor |
|  :-: |   :-:  |    :-:    |  :-:  |
|21/08/2017| 0.1 | Criação do Documento| Andrew Lucas|
|22/08/2017| 0.2 | Elaboração do Documento| Andrew Lucas, Filipe Toyoshima, João Pedro, Lucas Vitor, Eduardo Lima, William Almeida, Gabriel Alves|
|26/08/2017| 0.2.1 | Correção de erros ortográficos | Filipe Toyoshima |
|29/08/2017|0.3|Adição do tópico 5 e correção do 3.7| Filipe Toyoshima |
|29/08/2017|0.4|Adição do tópico 6|Filipe Toyoshima|
|31/08/2017|0.4.1|Correção de formatação|Filipe Toyoshima|
|31/08/2017|0.5|Adição dos requisitos|Filipe Toyoshima|
|13/09/2017|0.6|Atualização do tópico 2.3 e correção de formatação|Andrew Lucas|
|23/09/2017|0.7|Atualização do tópico 3.7 e 5|Andrew Lucas|
|23/09/2017|0.8|Atualização do tópico 5|Filipe Toyoshima|


# Sumário
1. [Introdução](#1-introdu%C3%A7%C3%A3o) <br>
1.1. [Objetivo](#11-objetivo)  
1.2. [Escopo](#12-escopo)  
1.3. [Visão Geral](#13-vis%C3%A3o-geral)
2. [Posicionamento](#2-posicionamento)  
2.1. [Oportunidade de Negócio](#21-oportunidade-de-neg%C3%B3cio)  
2.2. [Descrição do problema](#22-descri%C3%A7%C3%A3o-do-problema)  
2.3. [Descrição da posição do produto](#23-descri%C3%A7%C3%A3o-da-posi%C3%A7%C3%A3o-do-produto)  
3. [Descrição das partes associadas e dos usuários](#3-descri%C3%A7%C3%A3o-das-partes-associadas-e-dos-usu%C3%A1rios)  
3.1. [Demográficos de mercado](#31-demogr%C3%A1ficos-de-mercado)  
3.2. [Resumo das partes associadas](#32-resumo-das-partes-associadas)  
3.3. [Resumo dos usuários](#33-resumo-dos-usu%C3%A1rios)  
3.4. [Ambiente de usuário](#34-ambiente-de-usu%C3%A1rios)  
3.5. [Perfis das partes associadas](#35-perfis-das-partes-associadas)  
3.6. [Perfis dos usuários](#36-perfis-dos-usu%C3%A1rios)  
3.7. [Necessidades principais das partes associadas ou dos usuários](#37-necessidades-principais-das-partes-associadas-ou-dos-usu%C3%A1rios)  
3.8. [Alternativas e Competição](#38-alternativas-e-competi%C3%A7%C3%A3o)  
4. [Visão geral do produto](#4-vis%C3%A3o-geral-do-produto)  
4.1. [Perspectiva do produto](#41-perspectiva-do-produto)  
4.2. [Resumo de recursos](#42-resumo-de-recursos)  
5. [Recursos do produto](#5-recursos-do-produto)  
6. [Restrições](#6-restri%C3%A7%C3%B5es)  
6.1. [Restrições de Implementação](#61-restri%C3%A7%C3%B5es-de-implementa%C3%A7%C3%A3o)<br>
6.2. [Restrições de Tempo](#62-restri%C3%A7%C3%B5es-de-tempo)<br>
6.3. [Restrições de Escopo](#63-restri%C3%A7%C3%A3o-do-escopo)
7. [Outros requisitos do produto](#7-outros-requisitos-do-produto)    
7.1. [Requisitos de usuabilidade](#71-requisitos-de-usuabilidade)  
7.2. [Requisitos do sistema](#72-requisitos-de-sistema)  
7.3. [Requisitos de desempenho](#73-requisitos-de-desempenho)  
7.4. [Requisitos de confiabilidade](#74-requisitos-de-confiabilidade)  
8. [Referências Bibliográficas](#8-refer%C3%AAncias-bibliogr%C3%A1ficas)

# 1. Introdução
## 1.1. Objetivo
<div align="justify"> O objetivo deste documento é coletar, analisar e definir necessidades e recursos de alto-nível acerca do projeto do Sistema de Gerênciamento de Infraestrutura - Operativo (SiGI-OP).</div>

## 1.2. Escopo
<div align="justify">
A GigaCandanga oferece uma infraestrutura avançada de conexão de dados ao longo de todo o Distrito Federal, dando suporte a instituições ligadas ao ensino superior e pesquisa, além de parcerias com as redes do Governo do Distrito Federal e do Ministério do Planejamento. A rede possibilita a transferência de dados entre as instituições participantes. A capacidade de transferência atual de dados varia entre 1Gbps e 40Gbps, podendo ser expandida de acordo com o local e os equipamentos da instituição.<br>
A equipe técnica da GigaCandanga faz uso de várias planilhas e sistemas de informação baseados em banco de dados para realizar o gerenciamento dos dados relacionados à rede GigaCandanga. Estes dados estão organizados de maneira a subsidiar a operação da rede, mas, de modo geral, seu estado original dificulta sua utilização como recurso estratégico, em decorrência da falta de integração entre as diversas fontes de dados da GigaCandanga.<br>
Assim o Projeto SiGI-Op visa o desenvolvimento de um sistema de informação computadorizado a ser implantado em ambiente Web composto por uma base de dados relacional, para manipular e armazenar os dados relativos à estrutura da rede GigaCandanga. Assim como, para dar suporte aos seus decisores estratégicos, proporcionando a melhoria, de forma contínua, para a gestão da infraestrutura da rede GigaCandanga.</div>

## 1.3. Visão Geral
<div align="justify">
Este documento contém as características e objetivos do software a ser construído, registrando as informações e resultados esperados acerca do produto final.<br>
Assim este documento introduz qual é a posição da solução frente ao problema, ao mercado e ao cliente, descreve de forma detalhada como ocorre a participação dos envolvidos no projeto e, por fim, fornece uma visão geral do produto, descrevendo os requisitos, as restrições e os recursos do produto.</div>

# 2. Posicionamento

## 2.1. Oportunidade de Negócio
<div align="justify">
A forma como é realizada a gestão de dados da estrutura da rede GigaCandanga não é a mais adequada à quantidade de dados com o qual devem lidar. Isso se deve ao fato de ser feita através de planilhas eletrônicas. Dessa forma, o sistema SiGI-Op visa auxiliar os administradores da rede no controle dos dados relativos à sua estrutura de sua rede através da informatização.</div>

## 2.2. Declaração do problema
|||
|-:|:-|
|  **O problema de** | Atualmente o gerenciamento dos dados relativos à estrutura da rede GigaCandanga é feito por meio de planilhas eletrônicas dificultando a integração, o entendimento e  posterior reuso desses dados em outros sistemas de informação.|
| **que afeta** |Todos os membros da GigaCandanga.|
| **com impacto no**|Controle e gestão da rede.|
| **uma solução bem-sucedida seria** | A disponibilização de um sistema de informação computadorizado em ambiente Web para subsidiar o controle dos dados relativos à estrutura da rede GigaCandanga|
## 2.3. Descrição da posição do produto
|||
|-:|:-|
|  **Para** | os membros da GigaCandanga|
| **que** |necessitam de um sistema de informação computadorizado que gerencie dados relativos à estrutura de sua rede|
| **o**|SiGI-Op é um sistema web|
| **que** |gerencia os dados da estrutura da rede GigaCandanga|
| **diferente**|de planilha, da Google Cloud Platform e do HPE OneView|
| **nosso produto** |permitirá uma melhor gerência dos dados da rede, e por consequência, uma melhor integração, entendimento e reuso dos dados|
# 3. Descrição das partes associadas e dos usuários

## 3.1. Demográficos de mercado
<div align="justify">Manter uma extensa rede de qualquer tipo pode trazer um alto custo, principalmente no que diz respeito a saber em tempo real o que está acontecendo em cada ponto dessa rede, pois a falha em um ponto dela pode causar prejuízos de magnitude potencialmente alta. Para auxiliar nesta manutenção, cria-se o SiGI-OP, disponibilizando ao técnico o acesso e controle a um Sistema Gerenciador de Banco de Dados para manter as informações organizadas e seguras, e um sistema de monitoramento para agilizar consertos quando necessários.</div>

## 3.2. Resumo das partes associadas
| Parte | Quem são | Responsabilidade |
|  :-: |   :-:  |    :-:    |
|Equipe de Desenvolvimento | Estudantes da disciplina de Métodos de Desenvolvimento de Software da Universidade de Brasília |Desenvolver, testar e implementar as soluções para o cliente|
|Equipe de Gestão do Projeto|Estudantes da disciplina de Gestão de Projeto e Portifólio da Universidade de Brasília|Além das tarefas da equipe de desenvolvimento, gerenciar o andamento do projeto, bem como garantir agilidade e qualidade do resultado final|
|Avaliador|Professora Doutora Carla Rocha|Avaliar o processo de desenvolvimento e resultado final gerado pelo trabalho em conjunto pelas Equipes de Desenvolvimento e de Gestão|
|Suporte|Coaches|Auxiliar em questões referentes às disciplinas das equipes de desenvolvimento e de gestão que dificultem o andamento do projeto|
|Cliente|Giga Candanga / Professor Lazarte|Prover as informações necessárias sobre os requisitos de software para que o resultado final atenda suficientemente o usuário final|

## 3.3. Resumo dos usuários
<div align="justify"> Os <b>usuários</b> são apenas os técnicos de da Giga Candanga.</div>

## 3.4. Ambiente de usuário
<div align="justify"> O usuário terá acesso à aplicação através de um navegador web. Isso possibilita o acesso da maioria dos computadores, evitando a necessidade da instalação de recursos muito específicos.</div>

## 3.5. Perfis das partes associadas
### 3.5.1 Equipe de Desenvolvimento
|||
|:-:|:-:|
|**Representantes**| Andrew Lucas, Eduardo Lima Ribeiro, Felipe Toyoshima Silva, Gabriel Alves S. de Souza, João Pedro de Aquino Corrêa Martins e Lucas Vitor de Paula.|
|**Descrição**| Desenvolvimento do Projeto.|
|**Tipo**|Estudantes da matéria Métodos de Desenvolvimento de _Software_ na Faculdade do Gama da Universidade de Brasília.|
|**Responsabilidades**|Confeccionar, testar e implementar o _software_.|
|**Critérios de Sucesso**|Entregar o produto de _software_ de forma funcional dentro do prazo estipulado.|
|**Envolvimento**|Alto.|
|**Problemas/Comentários**|Desenvolver projeto dentro do tempo estipulado/Pouca experiência prévia em desenvolvimento de projetos.|
|||

### 3.5.2 Equipe de Gestão de Projetos

|||
|:-:|:-:|
|**Representantes**|Felipe Osório, Harrison Pedro, Gustavo Lopes, Guilherme Sant'Ana e Mateus Andrade.|
|**Descrição**| Gestão do Projeto.|
|**Tipo**|Estudantes da matéria Gestão de Projetos e Portfólios na Faculdade do Gama da Universidade de Brasília.|
|**Responsabilidades**|Monitorar, orientar e treinar a equipe de Desenvolvimento de Software. Estipular prazos de entrega e metas para as atividades propostas.|
|**Critérios de Sucesso**|Gerenciar de forma eficaz a fim de manter o projeto sem atrasos, monitorar a qualidade do _software_ e auxiliar no término do projeto.|
|**Envolvimento**|Alto.|
|**Problemas/Comentários**|Alocar tempo eficientemente para que não hajam atrasos.|
|||

### 3.5.3 Orientadores
|||
|:-:|:-:|
|**Representantes**|Professora Carla Silva Rocha Aguiar|
|**Descrição**| Orientação e avaliação do projeto.|
|**Tipo**|Atual professora da matéria Gestão de Projetos e Portfólios e Métodos de Desenvolvimento de _Software_ na Faculdade do Gama da Universidade de Brasília.|
|**Responsabilidades**|Orientação e avaliação de ambas partes do grupo perante o projeto proposto.|
|**Critérios de Sucesso**|Avaliação do projeto ao final do curso.|
|**Envolvimento**|Médio.|
|**Problemas/Comentários**|- -|
|||

## 3.6. Perfis dos usuário
<div align="justify">  São profissionais capacitados e capazes de entender os termos técnicos da área de manutenção das redes.</div>

## 3.7. Necessidades principais dos usuários
<div align="justify">Os técnicos da Giga Candanga precisam ter acesso às informações referentes à rede, bem como a possibilidade de atualizar essas informações.
    É necessário um mecanismo de criação, revisão e atualização dos seguintes objetos:</div>

* Instituições Participantes
* Contatos das Instituições
* Sites
* Nobreaks
* Geradores
* Switches
* Slots dos switches
* Portas dos slots
* Conversores de Interface Gigabit
* Distribuidores Gerais Ópticos
* Portas dos DGOs
* Fibras Ópticas
* Cabos de Fibras Ópticas
* Segmentos
* Uplink
* Reservas Técnicas
* Caixas de Emenda
* Caixas Subterrâneas
* Postes

Além disso, é necessário que a aplicação mantenha a integridade com a realidade entre os objetos relacionados, não permitindo a criação de um objeto dependente de outro.

## 3.8. Alternativas e Concorrência
### 3.8.1 Planilhas
<div align="justify">Antes da execução deste projeto, a gerência era feita através do preenchimento de planilhas. Não se trata de um bom mecanismo de gerenciamento por não se tratar de um Sistema Gerenciador de Banco de Dados (SGBD) adequado, o que pode gerar alguns problemas como redundância de dado e, por consequência, inconsistência entre duplicatas, além de não prover segurança no acesso e edição de dados para o usuário. Este sistema também dificulta uma série de atividades que poderiam ser automatizadas se numa aplicação desenvolvida para tal, como checar correlacionamento entre objetos.
</div>

## 3.8.2 HPE OneView
<div align="justify"> O HPE OneView permite que você use um enfoque inovador para o gerenciamento de infraestrutura, com base em inteligência definida por software. Sua infraestrutura é moldada a partir das necessidades do cliente, assim o preço do pdroduto acompanha a complexidade do projeto.

<b>[Link para referência](https://www.hpe.com/br/pt/integrated-systems/software.html)</b>
</div>

## 3.8.3 Google Cloud Platform
<div align="justify">O Google Cloud Platform é um banco de dados em nuvem de grande capacidade que atende grandes clientes como, Coca-Cola, Spotify entre outros. Sua vantagem está ligada ao preço, já que o preço depende do uso do cliente, além de desconto por tempo de permanência.

<b>[Link para referência](https://cloud.google.com/customers/?hl=pt-br)</b>
</div>

# 4. Visão geral do produto
## 4.1. Perspectiva do produto
<div align="justify"> A aplicação web proporcionará, de uma maneira organizada e inteligente, os dados relativos à infraestrutura de redes GigaCandanga. Os usuários poderão fazer a gestão dos dados de forma automatizada, tornando o processo mais rápido e efetivo. </div>

## 4.2. Resumo de recursos
|Benefício para o cliente| Recursos de Suporte|
|:-:|:-:|
|Possuir um controle sobre as conexões entre as várias entidades físicas (componentes em campo) do sistema|As conexões serão apresentadas de forma gráfica para o usuário que tiver a permissão|
|Permitir ao administrador/técnico do sistema sempre estar informado sobre o status das conexões entre todas as entidades|Envio de alertas quando houver queda de conexões entre 2 ou mais pontos da rede|
|Análise sobre a disponibilidade de construção de novas conexões| Apresentação em mapa dinâmico da viabilidade de construção de uma conexão entre novas entidades|
# 5. Recursos do produto
Para atender a demanda do usuário final, o produto deverá dispor dos seguintes recursos sobre os objetos descritos:

|Objeto| Ações manuais| Ações automatizadas|
|:-:|:-:|:-:|
|Intituições Participantes (IPas)|Criar, visualizar, editar e deletar|-|
|Contato das Instituições|Criar, visualizar, editar e deletar|Checar correlação com as IPas|
|Sites|Criar, visualizar, editar e deletar|Checar correlação com IPas|
|Nobreaks|Criar, visualizar, editar e deletar|Checar se está relacionado com um Site válido|
|Geradores|Criar, visualizar, editar e deletar|Checar se está relacionado com um Site válido|
|Switches|Criar, visualizar, editar e deletar. A visualização deve dispor de portas conectas, fibras conectadas e destino|Checar se está relacionado com um Site válido|
|Slots dos Switches|Criar, visualizar, editar e deletar|Checar se está relacionado com um Switch válido|
|Porta dos Slots Switches|Criar, visualizar, editar e deletar. Exibir destino dos cabos conectados|Checar se está relacionado com um Slot de Switch válido|
|Conversores de Interface Gigabit|Criar, visualizar, editar e deletar|Checar se está relacionado com uma PortaSlot e com duas Portas DGOs.
|Distribuidores Gerais Ópticos (DGO's)|Criar, visualizar, editar e deletar|-|
|Portas dos DGOs|Criar, visualizar, editar e deletar|Verificar se está relacionado a um DGO válido|
|Fibras Ópticas|Criar, visualizar, editar e deletar. Checar numeração que recebe em todo o "trajeto"|Verificar se está relacionado a um cabo válido|
|Cabos de Fibras Ópticas|Criar, visualizar, editar e deletar|Identificar rompimento nos trechos. Identificar fibras fundidas|
|Segmentos|Criar, visualizar, editar e deletar. A visualização deve dispor de fibra, estados dos fibras e caixas de emenda do segmento visualizado|Alertar possibilidade de falha com base em Machine Learning|
|Uplink|Criar, visualizar, editar e deletar|-|
|Reservas Técnicas|Criar, visualizar, editar e deletar|-|
|Caixas de Emenda|Criar, visualizar, editar e deletar|Verificar se está relacionado a um cabo válido|
|Caixas Subterrâneas|Criar, visualizar, editar e deletar|Verificar se está relacionado a um cabo válido|
|Postes|Criar, visualizar, editar e deletar|-|
|Trechos de Cabos|Criar, visualizar, editar e deletar|-|
|Cabos de acesso|Criar, visualizar, editar e deletar|-|
|Incidentes|Criar, visualizar, editar e deletar|-|
|Jumpers|Criar, visualizar, editar e deletar|-|
|Usuário|Criar, visualizar, editar, deletar e manter sessão|-|


# 6. Restrições

## 6.1 Restrições de Implementação
<div align="justify">A implementação ocorrerá em aplicação web, utilizando apenas ferramentas de acesso gratuito para o desenvolvimento da aplicação.</div>

## 6.2 Restrições de Tempo
<div align="justify">O projeto se encontra no tempo hábil de aproximadamente 3 meses de desenvolvimento, tendo entrega marcada para o dia 14 de Dezembro de 2017.</div>

## 6.3 Restrição do Escopo
<div align="justify">O escopo da equipe de desenvolvimento se restringe apenas ao que ocorre dentro da aplicação, não sendo responsável pela atualização dos dados da rede ou a qualquer atividade que se refira a algo fora do funcionamento pré-determinado da aplicação.</div>

# 7. Outros requisitos do produto
## 7.1. Requisitos de usuabilidade
<div align="justify"> Deve  ser  disponibilizado  um  manual  do  sistema  com  as  informações  necessárias para  configuração  dos  servidores,  instalação  e  operação  do  sistema.  Deverão  constar também deste manual um plano de contingência e um plano de backup. O objetivo dessa iniciativa  é  proporcionar  o  uso  do  sistema  por  outras  redes  da  RNP  (Rede  Nacional  de Ensino e Pesquisa).<br>
    As  interfaces  gráficas  do  sistema  devem  possuir  o  logo  da  GigaCandanga  para realçar o nome da rede.<br></div>


## 7.2. Requisitos do sistema
<div align="justify">O ambiente de desenvolvimento da aplicação deve ser composto por softwares livres. <br>
O  sistema  deverá  apresentar  o  desenho  das  caixas  de  emendas. Para  facilitar  o  uso  desse recurso pelo usuário, pretende-se que esse desenho possa ser gerado automaticamente na interface do usuário, quando esse acessar os dados de uma caixa de emenda.<br>
O  sistema  deverá  apresentar  o  desenho  das  caixas  subterrâneas.  Para facilitar o uso   desse   recurso   pelo   usuário,   pretende-se   que   esse   desenho   possa   ser   gerado automaticamente  na  interface  do  usuário,  quando  esse  acessar  os  dados  de  uma  caixa subterrânea.
</div>

## 7.3. Requisitos de desempenho
<div align="justify">A aplicação deve poder ser executada em um navegador de internet livre, como o Firefox.<br>
Para fins de praticidade de trabalho, as telas não devem demorar mais que alguns segundos para serem carregadas.</div>

## 7.4. Requisitos de confiabilidade
<div align="justify">O banco de dados deve ser consistente para manter a integridade das informações nele inseridas.</div>

# 8. Referências Bibliográficas

- GigaCandanga. Disponível em:  <https://gigacandanga.net.br/> Acessado em: 22/08/2017.
- Estória do Usuário
- Plano Operativo 1.3
