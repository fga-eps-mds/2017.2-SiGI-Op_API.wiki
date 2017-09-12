# UC 25 - Identificar fibras fundidas
## Sumário
1. [Descrição](#1-descrição)
2. [Atores](#2-atores)
3. [Fluxo de Eventos](#3-fluxo-de-eventos)
4. [Condições](4#-condições)


### UC 25 - Identificar fibras fundidas
### 1. Descrição
Esta funcionalidade permite que o sistema identifique qual a numeração de fibras que se fundem e não possuem o mesmo número.

### 2. Atores
Técnico.

### 3. Fluxo de Eventos
#### 3.1 Fluxo Básico
1 - O sistema retorna a numeração de cada uma das fibras cadastradas que se fundem e as relações entre si. [FE01]

#### 3.2 Fluxo de Exceção
#### [FE01] - Não há fibras fundidas
Caso não sejam encontradas nenhum grupo de fibras fundidas, será mostrada a mensagem "Não foram encontradas fibras fundidas no sistema que não possuem o mesmo número."


### 4. Condições
#### 4.1 Pré-condições
Para visualizar a numeração das fibras fundidas e que não possuem o mesmo número, o técnico deverá estar logado.