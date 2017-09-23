# Documento de Especificação de Casos de Uso

## Histórico de Revisões
|Data|Versão|Descrição|Autor|
|:-:|:-:|:-:|:-:|
|03/09/2017|0.1|Iniciação do documento|Lucas Vitor|
|04/09/2017|0.2|UC02 e UC03|Andrew Lucas|
|08/09/2017|0.3|UC04, UC05, UC06, UC07, UC08, UC09, UC10 e UC11|Filipe Toyoshima|
|09/09/2017|0.4|UC12|William Almeida|
|11/09/2017|0.5|UC13, UC14, UC15, UC16, UC17, UC18, UC19, UC20, UC21, UC22, UC23 e UC24|Andrew Lucas|
|11/09/2017|0.6|UC25, UC26, UC27 | Eduardo Lima |
|11/09/2017|0.6|UC28 e UC29 | William Almeida |
|21/09/2017|0.7|Atualização do UC02 | Andrew Lucas |
|21/09/2017|0.8|Remoção do caso Manter Cabo de Segmentos, Alteração do caso UC14 e renumeração dos casos | Andrew Lucas |
|21/09/2017|0.9|Correção do caso Manter Reserva Técnica | William Almeida |



## Introdução
<div align="justify">Este documento tem como finalidade demonstrar as ações e especificações referentes a implementação dos casos de uso do projeto SiGI-Op, mostrando seu fluxo principal, alternativo e de exceção. O sistema aqui descrito foi desenvolvido nas matérias de Métodos de Desenvolvimento de Software e Gestão de Portifólios e Projetos, e que possui a GigaCandanga como cliente. </div>

***
[UC01 - Manter IPas](https://github.com/fga-gpp-mds/2017.2-SiGI-Op_API/wiki/UC01---Manter-IPas)  
[UC02 - Manter Contatos](https://github.com/fga-gpp-mds/2017.2-SiGI-Op_API/wiki/UC02-Manter-Contatos)  
[UC03 - Manter Sites](https://github.com/fga-gpp-mds/2017.2-SiGI-Op_API/wiki/UC03-Manter-Sites)  
[UC04 - Manter Nobreaks](https://github.com/fga-gpp-mds/2017.2-SiGI-Op_API/wiki/UC04---Manter-Nobreaks)   
[UC05 - Manter Geradores](https://github.com/fga-gpp-mds/2017.2-SiGI-Op_API/wiki/UC05---Manter-Geradores)  
[UC06 - Manter Switches](https://github.com/fga-gpp-mds/2017.2-SiGI-Op_API/wiki/UC06---Manter-Switches)   
[UC07 - Manter Slots dos Switches](https://github.com/fga-gpp-mds/2017.2-SiGI-Op_API/wiki/UC07-Manter-Slots-dos-Switches)  
[UC08 - Manter Portas dos Slots](https://github.com/fga-gpp-mds/2017.2-SiGI-Op_API/wiki/UC08-Manter-Portas-dos-Slots)   
[UC09 - Manter Conversores de Interface Gigabit](https://github.com/fga-gpp-mds/2017.2-SiGI-Op_API/wiki/UC09---Manter-Conversores-de-Interface-Gigabit)  
[UC10 - Manter Distribuidores Gerais Ópticos](https://github.com/fga-gpp-mds/2017.2-SiGI-Op_API/wiki/UC10---Manter-Distribuidores-Gerais-%C3%93pticos)  
[UC11 - Manter Portas dos DGOs](https://github.com/fga-gpp-mds/2017.2-SiGI-Op_API/wiki/UC11---Manter-Portas-dos-DGOs)  
[UC12 - Manter Fibras Ópticas](https://github.com/fga-gpp-mds/2017.2-SiGI-Op_API/wiki/UC12-Manter-Fibras-%C3%93pticas)   
[UC13 - Manter Segmentos](https://github.com/fga-gpp-mds/2017.2-SiGI-Op_API/wiki/UC13-Manter-Segmentos)  
[UC14 - Manter Uplink](https://github.com/fga-gpp-mds/2017.2-SiGI-Op_API/wiki/UC14-Manter-Uplink)  
[UC15 - Manter Reservas Técnicas](https://github.com/fga-gpp-mds/2017.2-SiGI-Op_API/wiki/UC15-Manter-Reservas-Técnicas)  
[UC16 - Manter Caixa Subterrânea](https://github.com/fga-gpp-mds/2017.2-SiGI-Op_API/wiki/UC16-Manter-Caixa-Subterrânea)  
[UC17 - Manter Caixa de Emenda](https://github.com/fga-gpp-mds/2017.2-SiGI-Op_API/wiki/UC17-Manter-Caixa-de-Emenda)  
[UC18 - Manter Postes](https://github.com/fga-gpp-mds/2017.2-SiGI-Op_API/wiki/UC18-Manter-Postes)  
[UC19 - Manter Trechos de Cabo](https://github.com/fga-gpp-mds/2017.2-SiGI-Op_API/wiki/UC19-Manter-Trechos-de-Cabo)  
[UC20 - Manter Cabos de Acesso](https://github.com/fga-gpp-mds/2017.2-SiGI-Op_API/wiki/UC20-Manter-Cabos-de-Acesso)  
[UC21 - Manter Incidentes](https://github.com/fga-gpp-mds/2017.2-SiGI-Op_API/wiki/UC22-Manter-Incidentes)  
[UC22 - Manter Tubelooses](https://github.com/fga-gpp-mds/2017.2-SiGI-Op_API/wiki/UC23-Manter-Tubelooses)  
[UC23 - Manter Jumpers](https://github.com/fga-gpp-mds/2017.2-SiGI-Op_API/wiki/UC24-Manter-Jumpers)  
[UC24 - Identificar defeitos por queda de concentrador](https://github.com/fga-gpp-mds/2017.2-SiGI-Op_API/wiki/UC-25---Identificar-defeitos-por-queda-de-concentrador)  
[UC25 - Identificar fibras fundidas](https://github.com/fga-gpp-mds/2017.2-SiGI-Op_API/wiki/UC-26---Identificar-fibras-fundidas#3-fluxo-de-eventos)  
[UC26 - Detalhas cabos de segmentos](https://github.com/fga-gpp-mds/2017.2-SiGI-Op_API/wiki/UC27---Detalhar-Cabos-de-Segmentos)  
[UC27 - Apontar destinos de conexões entre fibras](https://github.com/fga-gpp-mds/2017.2-SiGI-Op_API/wiki/UC28-Apontar-destinos-de-conex%C3%B5es-entre-fibras#3-fluxo-de-eventos)  
[UC28 - Identificar defeitos por rompimento de trecho de cabo](https://github.com/fga-gpp-mds/2017.2-SiGI-Op_API/wiki/UC29-Identificar-defeitos-por-rompimento-de-trecho-de-cabo)  