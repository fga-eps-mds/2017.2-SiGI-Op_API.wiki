# UC 25 - Detalhar Cabos de Segmentos
## Sumário
1. [Descrição](#1-descrição)
2. [Atores](#2-atores)
3. [Fluxo de Eventos](#3-fluxo-de-eventos)
4. [Condições](4#-condições)


### UC 25 - Detalhar Cabos de Segmentos
### 1. Descrição
Esta funcionalidade permite que o sistema exiba informações sobras as fibras, seus estados e sobre as caixas de emenda de um cabo de segmento.

### 2. Atores
Técnico.

### 3. Fluxo de Eventos
#### 3.1 Fluxo Básico
1 - O técnico seleciona o cabo de segmento desejado num menu.
2 - O sistema abre uma página com os dados referentes ao estado do cabo de segmento, suas caixas de emenda e fibras associadas.
#### 3.2 Fluxo de Exceção
#### [FE01] - Cabo não selecionado
Caso o técnico não selecione nenhum cabo de segmento, o sistema irá mostrar um mensagem alertando o usuário para selecionar um cabo de segmento.

### 4. Condições
#### 4.1 Pré-condições
Para visualizar os dados referentes ao cabo de segmento, o técnico deverá estar logado.