# Documento de Arquitetura

## Histórico de Recisões
|Data|Versão|Descrição|Autor|
|:-:|:-:|:-:|:-:|
|28/08/2017|0.1|Iniciação do documento|Andrew Lucas, Lucas Vitor, Filipe Toyoshima, Gabriel Alves|
## Sumário
1. [Introdução](#1-introdu%C3%A7%C3%A3o)   
  1.1. [Propósito](#11-prop%C3%B3sito)     
  1.2. [Escopo](#12-escopo)    
  1.3. [Definições, acrônimos e abreviações](#13-defini%C3%A7%C3%B5es-acr%C3%B4nimos-e-abrevia%C3%A7%C3%B5es)     
  1.4. [Referências](#14-refer%C3%AAncias)    
  1.5. [Visão geral](#15-vis%C3%A3o-geral)      
2. [Representação da Arquitetura]()   
3. [Metas e Restrições da Arquitetura](#3-metas-e-restri%C3%A7%C3%B5es-da-arquitetura)   
    3.1 [Metas](#31-metas)
    3.2 [Restrições da Arquitetura](#32-restri%C3%A7%C3%B5es-da-arquitetura)
4. [Visão dos Casos de Uso](#4-vis%C3%A3o-dos-casos-de-uso)     
  4.1. [Atores de Caso de Uso](#41-atores-de-caso-de-uso)   
  4.2. [Descrições de Casos de Uso](#42-descri%C3%A7%C3%B5es-de-casos-de-uso)     
5. [Visão Lógica](#5-vis%C3%A3o-l%C3%B3gica)     
  5.1. [Pacotes de Design Significativos do Ponto de Vista da Arquitetura](#51-pacotes-de-design-significativos-do-ponto-de-vista-da-arquitetura)   
  5.1.1. [Classe](#511-classe)  
  5.1.2. [Pacotes](#512-pacotes)  
6. [Visão de Implementação](#6-vis%C3%A3o-de-implementa%C3%A7%C3%A3o)    
7. [Visão de Dados](#7-vis%C3%A3o-de-dados)   
  7.1. [MER - Modelo Entidade Relação](#71-mer-modelo-entidade-rela%C3%A7%C3%A3o)   
  7.2. [DER - Diagrama Entidade Relação](#72-der-diagrama-entidade-rela%C3%A7%C3%A3o)
8. [Tamanho e Desempenho](#8-tamanho-e-desempenho)
***
## 1. Introdução
### 1.1. Propósito 
<p style="text-align: justify;">Este documento fornece uma visão arquitetural abrangente do projeto SiGI-Op, usando diversas visões de arquitetura para representar diferentes características do sistema. Assim como define e registra as decisões arquiteturais significativas tomadas em relação ao sistema.

### 1.2. Escopo
<p style="text-align: justify;">Este documento abrange assuntos relacionados as metas e restrições da aquitetura, fornece uma visão dos casos de uso, uma visão lógica, descreve a estrutura geral do modelo de implementação, fornece uma perspectiva de armazenamento de dados persistentes do sistema, e por fim  descreve características de dimensionamento do software que têm um impacto na arquitetura.

### 1.3. Definições, acrônimos e abreviações]
<p style="text-align: justify;">

**IPas -** Instituição Participante, Qualquer instituição conectada à GigaCandanga.  
**DGO -** Distribuidores Gerais Ópticos, Equipamento utilizado para acomodar e proteger as conexões ópticas.  
**Gbic -** Conversores de Interface Gigabit, Transceptor óptico interno usado em switches nas conexões de cabeamento estruturado.  

### 1.4. Referências
<p style="text-align: justify;">

### 1.5. Visão geral
<p style="text-align: justify;">
Este artefato apresenta uma visão geral e detalhada da arquitetura do software que será desenvolvido. Para isso apresenta 4 visões diferentes, são elas: de casos de uso, lógica, de implementação e de dados, além de descrever os requisitos e objetivos do software que têm algum impacto sobre a arquitetura;

## 3. Metas e Restrições da Arquitetura
### 3.1 Metas
<p style="text-align: justify;">O sistema que irá ser desenvolvido tem como meta, ser soportado pelos navegadores web, como Google Chrome, Mozila Firefox, Microsoft Edge entre outros, com rapidez e agilidade. Além de entregar um sistema funcional ao usuário, o software tem como meta também a organização e estruturação de todo o código para a fácil manutenção e atualição de todo o sistema.</p>

### 3.2 Restrições da Arquitetura
<p style="text-align: justify;">A pilha do sistema será Python3 com framework Django REST API, VueJS e PostgreSQL. Como back-end será utilizado o Django, para cálculos, consultas no banco de dados, etc. Para a parte de interface o VueJS será a tecnologia a ser utilizada e o PostgreSQL será o banco de dados.

Para ter acesso ao sistema o usuário necessitará de ter acesso a Internet. </p>
## 4. Visão dos Casos de Uso
![](https://i.imgur.com/PWRDXEI.png)

### 4.1. Atores de Caso de Uso
|  **Ator**  | **Descrição** |
|-:|:-|
| Técnico | Profissional responsável por administrar os dados |
### 4.2. Descrições de Casos de Uso

|  **Caso de Uso**  |  **Descrição**  |
|-:|:-|
| UC01: Manter IPas |Cria, edita e exclui IPas|
| UC02: Manter Contatos |Cria, edita e exclui Contatos|
| UC03: Manter Sites |Cria, edita e exclui Sites|
| UC04: Manter Nobreaks |Cria, edita e exclui Nobreaks|
| UC05: Manter Geradores |Cria, edita e exclui Geradores|
| UC06: Manter Switches |Cria, edita e exclui Switches|
| UC07: Manter portaSlot |Cria, edita e exclui PortaSlot|
| UC.08: Manter Gbic |Cria, edita e exclui Gbic|
| UC09: Manter DGO |Cria, edita e exclui DGO|
| UC010: Manter Porta DGO |Cria, edita e exclui Porta DGO|
| UC011: Manter Fibras Óticas |Cria, edita e exclui Fibras Óticas|
| UC012: Manter Segmentos |Cria, edita e exclui Segmentos|
| UC013: Manter Fibras Uplink |Cria, edita e exclui Fibras Uplink|
| UC014: Manter Reserva Técnica |Cria, edita e exclui Reserva Técnica|
| UC015: Manter Caixa Subterrânea |Cria, edita e exclui Caixa Subterrânea|
| UC016: Manter Caixa de Emenda |Cria, edita e exclui Caixa de Emenda|
| UC017: Manter Postes |Cria, edita e exclui Postes|
| UC018: Manter Slots Switches |Cria, edita e exclui Slots Switches|

## 5. Visão Lógica

![](https://image.ibb.co/dyy7HQ/classes.png)