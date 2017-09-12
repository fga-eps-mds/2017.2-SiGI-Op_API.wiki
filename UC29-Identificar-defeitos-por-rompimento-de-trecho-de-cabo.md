# UC29 - Identificar defeitos por rompimento de trecho de cabo
## Sumário
1. [Descrição](#1-descrição)
2. [Atores](#2-atores)
3. [Fluxo de Eventos](#3-fluxo-de-eventos)  
   3.1. [Fluxo Básico](#31-fluxo-b%C3%A1sico)  
   3.2. [Fluxo de Exceção](#32-fluxo-de-exce%C3%A7%C3%A3o)   
4. [Condições](4#-condições)  
  4.1. [Pré-condições](#41-pr%C3%A9-condi%C3%A7%C3%B5es)

### UC29 - Identificar defeitos por rompimento de trecho de cabo
### 1. Descrição
Esta funcionalidade permite que o sistema identifique quais trechos de cabo que foram rompidos.
### 2. Atores
Técnico.

### 3. Fluxo de Eventos
#### 3.1 Fluxo Básico
1 - O sistema retorna a numeração de cada um dos trechos de cabos cadastrados que se rompem e as relações entre si. [FE01]

#### 3.2 Fluxo de Exceção
**[FE01] - Não há trechos de cabos rompidos**  
Caso não sejam encontrados nenhum grupo de cabos rompidos, será mostrado a mensagem "Não foram encontrados trechos de cabos rompidos."


### 4. Condições
#### 4.1 Pré-condições
Para visualizar a numeração dos trechos de cabos, o técnico deverá estar logado.