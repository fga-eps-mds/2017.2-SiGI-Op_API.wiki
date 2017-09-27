**Histórico de Revisão**

**Data** | **Versão** | **Descrição** | **Autor(es)**
---------|------------|---------------|---------------
31/08/2017 | 0.1      | Início do documento | Gustavo Lopes
03/09/2017 | 0.2     | Adição dos requisitos funcionais | Gustavo Lopes
03/09/2017 | 0.3     | Finalização da matriz | Gustavo Lopes
27/09/2017 | 0.3     | Atualização da matriz | Gustavo Lopes


## Sumário


1. [Introdução](https://github.com/fga-gpp-mds/2017.2-SiGi-Op_API/wiki/Matriz-de-Rastreabilidade-dos-Requisitos#1-introdução)

2. [Siglas e definições](https://github.com/fga-gpp-mds/2017.2-SiGi-Op_API/wiki/Matriz-de-Rastreabilidade-dos-Requisitos#2-siglas-e-definições)

3. [Definição do problema](https://github.com/fga-gpp-mds/2017.2-SiGi-Op_API/wiki/Matriz-de-Rastreabilidade-dos-Requisitos#3-definição-do-problema)

4. [Definição das necessidades](https://github.com/fga-gpp-mds/2017.2-SiGi-Op_API/wiki/Matriz-de-Rastreabilidade-dos-Requisitos#4-definição-das-necessidades)

5. [Definição dos requisitos funcionais](https://github.com/fga-gpp-mds/2017.2-SiGi-Op_API/wiki/Matriz-de-Rastreabilidade-dos-Requisitos#5-definição-dos-requisitos-funcionais)

6. [Definição dos casos de uso](https://github.com/fga-gpp-mds/2017.2-SiGi-Op_API/wiki/Matriz-de-Rastreabilidade-dos-Requisitos#6-definição-dos-casos-de-uso)

7. [Visão da matriz Necessidade x Requisitos](https://github.com/fga-gpp-mds/2017.2-SiGi-Op_API/wiki/Matriz-de-Rastreabilidade-dos-Requisitos#7-visão-da-matriz-necessidade-x-requisitos)

8. [Visão da matriz Requisitos x Casos de Uso](https://github.com/fga-gpp-mds/2017.2-SiGi-Op_API/wiki/Matriz-de-Rastreabilidade-dos-Requisitos#8-visão-da-matriz-requisitos-x-casos-de-uso)

9. [Representação visual da matriz](https://github.com/fga-gpp-mds/2017.2-SiGi-Op_API/wiki/Matriz-de-Rastreabilidade-dos-Requisitos#9-representação-visual-da-matriz)

# 1. Introdução

Este documento tem o objetivo de exibir a matriz de rastreabilidade dos requisitos, a fim de identificar as origens e dependências dos mesmos, desde a origem do problema até a geração dos casos de uso. Vários termos técnicos da área do cliente são citados nesse documento, para eventuais dúvidas consultar o [Glossário](https://github.com/fga-gpp-mds/2017.2-SiGI-Op_API/wiki/Gloss%C3%A1rio).

# 2. Siglas e definições

* __PR__: problema

* __NE__: necessidade

* __RF__ : requisito funcional

* __UC__: caso de uso

# 3. Definição do problema


|ID|O Problema|Afeta|Cujo Impacto|Uma boa Solução seria|
|-------------|----------|-----|------------|---------------------|
|PR01|O problema de se gerenciar a estrutura de rede de fibras ópticas providas pela GigaCandanga através de planilhas|Todas equipes constituintes do projeto, principalmente a equipe técnica.|Afeta o controle e gestão da rede, já que a forma adotada não é eficiente já que deve-se achar a planilha almejada para mudanças e procurar os dados a serem alterados|O desenvolvimento de uma plataforma web que auxilie a equipe a realizar essas alterações nos dados da rede de uma forma mais objetiva e fácil de visualizar.|

# 4. Definição das necessidades

|ID| Necessidade | Solução Atual| Solução Proposta |
|--|-------------|--------------|------------------|
|NE01| Controle da infraestrutura de rede| Tudo está registrado em planilhas Excel | Criação de uma aplicação web para facilitar a visualização desses dados, além de facilitar o registro dos mesmos|
|NE02| Controle sobre manutenções na rede| Tudo está registrado em planilhas Excel | A aplicação web permitiria que essas manutenções ficassem registradas no sistema de forma que a equipe técnica note a existência de requisições de manutenção de forma mais prática |
|NE03| Controlar funcionamento da rede| Tudo está registrado em planilhas Excel e anotações da equipe técnica | A aplicação web permitiria monitorar o funcionamento dessa rede de forma dinâmica e eficiente |
|NE04| Gerência de usuários | Qualquer integrande da equipe pode atualizar as planilhas | A aplicação web permitiria controlar a equipe através de diferentes perfis. |


# 5. Definição dos requisitos funcionais

|ID| Descrição do requisito | 
|--|-------------|
|RF01| O sistema permitirá ao usuário cadastrar, selecionar, atualizar e excluir dados sobre cada Instituição  Participante (IPa). |
|RF02| O sistema permitirá ao usuário cadastrar, selecionar, atualizar e excluir dados sobre os Contatos das Instituições Participantes.|
|RF03| O sistema permitirá ao usuário cadastrar, selecionar, atualizar e excluir dados sobre os Sites.  |
|RF04| O sistema permitirá ao usuário Cadastrar, selecionar, atualizar e excluir dados sobre os Nobreaks|
|RF05| O sistema permitirá ao usuário cadastrar, selecionar, atualizar e excluir dados sobre Geradores |
|RF06| O sistema permitirá ao usuário cadastrar, selecionar, atualizar e excluir dados sobre Switchs. |
|RF07| O sistema permitirá ao usuário cadastrar, selecionar, atualizar e excluir dados sobre Slots dos switches. |
|RF08| O sistema permitirá ao usuário cadastrar, selecionar, atualizar e excluir dados sobre Portas dos Slots. |
|RF09| O sistema permitirá ao usuário cadastrar, selecionar, atualizar e excluir dados sobre Conversores de Interface Gigabit(GBIC). |
|RF10| O sistema permitirá ao usuário cadastrar, selecionar, atualizar e excluir dados sobre Distribuidores Gerais Ópticos(DGO's). |
|RF11| O sistema permitirá ao usuário cadastrar, selecionar, atualizar e excluir dados sobre Portas dos DGO's. |
|RF12| O sistema permitirá ao usuário cadastrar, selecionar, atualizar e excluir dados sobre as Fibras Ópticas. |
|RF13| O sistema permitirá ao usuário cadastrar, selecionar, atualizar e excluir dados sobre Trechos de Cabo. |
|RF14| O sistema permitirá ao usuário cadastrar, selecionar, atualizar e excluir dados sobre Cabos de Segmentos. |
|RF15| O sistema permitirá ao usuário cadastrar, selecionar, atualizar e excluir dados sobre as Fibras de Uplink. |
|RF16| O sistema permitirá ao usuário cadastrar, selecionar, atualizar e excluir dados sobre Reservas Técnicas. |
|RF17| O sistema permitirá ao usuário cadastrar, selecionar, atualizar e excluir dados sobre Caixas de Emendas. |
|RF18| O sistema permitirá ao usuário cadastrar, selecionar, atualizar e excluir dados sobre Caixas Subterrâneas. |
|RF19| O sistema permitirá ao usuário cadastrar, selecionar, atualizar e excluir dados sobre Postes. |
|RF20| O sistema permitirá ao usuário cadastrar, selecionar, atualizar e excluir dados sobre Cabos de Acesso. |
|RF21| O sistema permitirá ao usuário cadastrar, selecionar, atualizar e excluir dados sobre Incidentes. |
|RF22| O sistema permitirá ao usuário cadastrar, selecionar, atualizar e excluir dados sobre Jumpers. |
|RF23| O sistema permitirá ao usuário cadastrar, selecionar, atualizar e excluir dados sobre Tubelooses. |
|RF24| O sistema permitirá identificar quais segmentos, acessos e concentradores são afetados quando um concentrador determinado cai. |
|RF25| O sistema permitirá identificar quais segmentos, acessos e concentradores são afetados a partir do rompimento de um trecho de cabo dado as coordenadas  geográficas do mesmo|
|RF26| O sistema permitirá visualizar as numerações das fibras que se fundem e não possuem o mesmo número.  |
|RF27| O sistema permitirá visualizar informações sobre as fibras, seus estados e sobre as caixas de emenda de um cabo de segmento. |
|RF28|  O sistema permitirá visualizar informações sobre as fibras conectadas às portas dos switches e o destino final da conexão. |
|RF29| O sistema permitirá ao usuário cadastrar, selecionar, atualizar e excluir dados sobre Segmentos. |
|RF30| O sistema permitirá a gerência de equipes e seus papés. |


# 6. Definição dos casos de uso

|ID| Casos de Uso | 
|--|-------------|
|UC01| Manter IPA's|
|UC02| Manter Contatoss|
|UC03| Manter Sites|
|UC04| Manter Nobreaks|
|UC05| Manter Geradores|
|UC06| Manter Switches|
|UC07| Manter Slots dos Switches|
|UC08| Manter Portas dos slots|
|UC09| Manter GBIC's|
|UC10| Manter DGO|
|UC11| Manter Portas dos DGO's|
|UC12| Manter Fibras Ópticas|
|UC13| Manter Segmentos|
|UC14| Manter Fibras de Uplink|
|UC15| Manter Reservas Técnicas|
|UC16| Manter Caixa Subterrânea|
|UC17| Manter Caixa de Emenda|
|UC18| Manter Postes|
|UC19| Manter Trechos de Cabo|
|UC20| Manter Cabos de Acesso|
|UC21| Manter Cabos de Segmento|
|UC22| Manter Incidentes|
|UC23| Manter Tubelooses|
|UC24| Manter Jumpers|
|UC25| Identificar defeitos por queda de concentrador|
|UC26| Identificar fibras fundidas|
|UC27| Detalhar cabos de segmentos|
|UC28| Apontar destinos de conexões entre fibras|
|UC29| Identificar defeitos por rompimento de trecho de cabo|
|UC30| Manter Usuários|

# 7. Visão da matriz Necessidade x Requisitos


|        |RF01|RF02|RF03|RF04|RF05|RF06|RF07|RF08|RF09|RF10|RF11|RF12|RF13|RF14|RF15|RF16|RF17|RF18|RF19|RF20|RF21|RF22|RF23|RF24|RF25|RF26|RF27|RF28|RF29|RF30|
|--------|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
|**NE01**| X   |  X  |  X  |  X  |  X  |  X  |  X  |   X |  X  | X   |  X  |  X |  X  |  X  |  X  |    |  X |  X | X  | X  | X  | X  | X  |   |   |   |   |   | X| |
|**NE02**|    |    |    |    |    |    |    |    |    |    |    |   |    |    |    |  X   |   |   |   |   |   |   |   |   |   |   |   |   | | |
|**NE03**|    |    |    |    |    |    |    |    |    |    |    |   |    |    |    |    |   |   |   |   |   |   |   | X  | X  | X  | X  |  X | | |
|**NE04**|    |    |    |    |    |    |    |    |    |    |    |   |    |    |    |    |   |   |   |   |   |   |   |   |   |   |   |   | | X |

# 8. Visão da matriz Requisitos x Casos de Uso
       
|
|UC01|UC02|UC03|UC04|UC05|UC06|UC07|UC08|UC09|UC10|UC11|UC12|UC13|UC14|UC15|UC16|UC17|UC18|UC19|UC20|UC21|UC22|UC23|UC24|UC25|UC26|UC27|UC28|UC29| UC30|
|--------|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
|**RF01**|  X  |    |    |    |    |    |    |    |    |    |    |   |    |    |    |    |   |   |   |   |   |   |   |   |   |   |   |   |  | |
|**RF02**|    |  X  |    |    |    |    |    |    |    |    |    |   |    |    |    |     |   |   |   |   |   |   |   |   |   |   |   |   |   | |
|**RF03**|    |    |  X  |    |    |    |    |    |    |    |    |   |    |    |    |    |   |   |   |   |   |   |   |   |   |   |   |   |   | |
|**RF04**|    |    |    |  X  |    |    |    |    |    |    |    |   |    |    |    |    |   |   |   |   |   |   |   |   |   |   |   |   |   | |
|**RF05**|    |    |    |    |  X  |    |    |    |    |    |    |   |    |    |    |     |   |   |   |   |   |   |   |   |   |   |   |   |   | |
|**RF06**|    |    |    |    |    |  X  |    |    |    |    |    |   |    |    |    |    |   |   |   |   |   |   |   |   |   |   |   |   |   | |
|**RF07**|    |    |    |    |    |    |  X  |    |    |    |    |   |    |    |    |    |   |   |   |   |   |   |   |   |   |   |   |   |   | |
|**RF08**|    |    |    |    |    |    |    |  X  |    |    |    |   |    |    |    |     |   |   |   |   |   |   |   |   |   |   |   |   |   | |
|**RF09**|    |    |    |    |    |    |    |    |  X  |    |    |   |    |    |    |    |   |   |   |   |   |   |   |   |   |   |   |   |   | |
|**RF10**|    |    |    |    |    |    |    |    |    |   X |    |   |    |    |    |    |   |   |   |   |   |   |   |   |   |   |   |   |   | |
|**RF11**|    |    |    |    |    |    |    |    |    |    |  X  |   |    |    |    |     |   |   |   |   |   |   |   |   |   |   |   |   |   | |
|**RF12**|    |    |    |    |    |    |    |    |    |    |    | X  |    |    |    |    |   |   |   |   |   |   |   |   |   |   |   |   |   | |
|**RF13**|    |    |    |    |    |    |    |    |    |    |    |   |    |    |    |    |   |   | X  |   |   |   |   |   |   |   |   |   |   | |
|**RF14**|    |    |    |    |    |    |    |    |    |    |    |   |    |    |    |     |   |   |   |   | X  |   |   |   |   |   |   |   |   | |
|**RF15**|    |    |    |    |    |    |    |    |    |    |    |   |    |  X  |    |    |   |   |   |   |   |   |   |   |   |   |   |   |   | |
|**RF16**|    |    |    |    |    |    |    |    |    |    |    |   |    |    |  X  |    |   |   |   |   |   |   |   |   |   |   |   |   |   | |
|**RF17**|    |    |    |    |    |    |    |    |    |    |    |   |    |    |    |     | X  |   |   |   |   |   |   |   |   |   |   |   |   | |
|**RF18**|    |    |    |    |    |    |    |    |    |    |    |   |    |    |    |  X  |   |   |   |   |   |   |   |   |   |   |   |   | | |
|**RF19**|    |    |    |    |    |    |    |    |    |    |    |   |    |    |    |    |   | X  |   |   |   |   |   |   |   |   |   |   | | |
|**RF20**|    |    |    |    |    |    |    |    |    |    |    |   |    |    |    |     |   |   |   | X  |   |   |   |   |   |   |   |   | | |
|**RF21**|    |    |    |    |    |    |    |    |    |    |    |   |    |    |    |    |   |   |   |   |   |  X |   |   |   |   |   |   | | |
|**RF22**|    |    |    |    |    |    |    |    |    |    |    |   |    |    |    |    |   |   |   |   |   |   |   |   X |   |   |   |   | | |
|**RF23**|    |    |    |    |    |    |    |    |    |    |    |   |    |    |    |     |   |   |   |   |   |   | X  |   |   |   |   |   | | |
|**RF24**|    |    |    |    |    |    |    |    |    |    |    |   |    |    |    |    |   |   |   |   |   |   |   |   |  X |   |   |   | | |
|**RF25**|    |    |    |    |    |    |    |    |    |    |    |   |    |    |    |    |   |   |   |   |   |   |   |   |   |   |   |   | X | |
|**RF26**|    |    |    |    |    |    |    |    |    |    |    |   |    |    |    |     |   |   |   |   |   |   |   |   |   | X  |   |   | | |
|**RF27**|    |    |    |    |    |    |    |    |    |    |    |   |    |    |    |    |   |   |   |   |   |   |   |   |   |   |  X |   | | |
|**RF28**|    |    |    |    |    |    |    |    |    |    |    |   |    |    |    |    |   |   |   |   |   |   |   |   |   |   |   |  X | | |
|**RF29**|    |    |    |    |    |    |    |    |    |    |    |   |  X  |    |    |    |   |   |   |   |   |   |   |   |   |   |   |   | | |
|**RF30**|    |    |    |    |    |    |    |    |    |    |    |   |    |    |    |    |   |   |   |   |   |   |   |   |   |   |   |   | | X |