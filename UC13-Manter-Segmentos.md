# UC13 - Manter Segmentos
## Sumário
1. [Descrição](#1-descri%C3%A7%C3%A3o)
2. [Atores](#2-atores)
3. [Fluxo de Eventos](#3-fluxo-de-eventos)  
   3.1. [Fluxo Básico](#31-fluxo-básico)  
   3.2. [Fluxos Alternativos](#32-fluxos-alternativos)  
   3.3. [Fluxo de Exceção](#33-fluxo-de-exceção)  
4. [Condições](#4-condições)  
   4.1. [Pré-condições](#41-pré-condições)  
   4.2. [Pós-condições](#42-pós-condições)  

[Regras de Negócios](#regras-de-negócio)
***
## UC13 - Manter Segmentos
### 1. Descrição
<div align="justify">Esta funcionalidade possibilita ao usuário realizar as quatro operações básicas de manipulação de dados de um sistema, ou seja, cadastrar, atualizar e excluir informações sobre Segmentos.</div>

### 2. Atores
<div align="justify">Técnico.</div>

### 3. Fluxo de Eventos

#### 3.1. Fluxo Básico
<div align="justify">

**Início do fluxo**: técnico pretende atualizar ou consultar os dados a respeito de um Segmento, então seleciona a opção "Segmentos".

1 - O técnico escolhe a opção "Cadastrar Segmento" [FA01, FA02]. <br>
2 - O sistema abre uma página com os campos referentes ao Segmento. <br>
3 - O técnico preenche os dados sobre o Segmento a ser cadastrado. [RN01] <br>
4 - O técnico seleciona a opção para salvar as informações, clicando no botão 'Salvar'. <br>
5 - O sistema valida as informações inseridas. [FE01, FE02] <br>
6 - O sistema salva as novas informações. <br>
7 - O caso de uso é encerrado. <br>

</div>

#### 3.2. Fluxos Alternativos
<div align="justify">

**[FA01] - Editar Segmento:** são listados os dados dos Segmentos já cadastrados.  
1 - O técnico seleciona um Segmento. <br>
2 - O sistema abre uma página com os campos referentes ao Segmento já preenchido. <br>
3 - O técnico altera os dados do Segmento. [RN01] <br>
4 - O técnico seleciona a opção para salvar as alterações, clicando no botão 'Salvar' <br>
5 - O sistema valida as informações inseridas. [FE01, FE02] <br>
6 - O sistema salva as novas informações. <br>
7 - O caso de uso é encerrado. <br>

**[FA02] - Excluir Segmento:**  são listados os dados dos Segmentos já cadastrados.

1 - O técnico escolhe um Segmento. <br>
2 - O técnico seleciona a opção "Excluir". <br>
3 - O sistema alerta sobre a perda dos dados e pede confirmação da ação. <br>
4 - O técnico pode confirmar a exclusão, clicando no botão 'Sim' ou cancelar a exclusão clicando em 'Não'. [FA02] <br>
5 - Caso o técnico confirme a exclusão, o cadastro é excluído com sucesso. <br>
6 - O caso de uso é encerrado.
</div>

#### 3.3. Fluxo de Exceção
<div align="justify">

**[FE01] - Campo em branco**
Caso o técnico deixe em branco um dos campos durante preenchimento de cadastro ou atualização, o sistema exibe uma mensagem de erro e retorna ao passo de prenchimento de dados.

**[FE02] - Dado inválido**
Caso o técnico preencha algum dado inválido em um dos campos de preenchimento, o sistema exibe uma mensagem de erro e retorna ao passo de prenchimento de dados.
</div>

### 4. Condições

#### 4.1 - Pré-condições
<div align="justify">
    Para atualizar, adicionar ou excluir um Segmento, o técnico deve estar logado.</div>

#### 4.2 - Pós-condições
<div align="justify">
    Ao final desse caso de uso, a tabela de Segmentos deverá ser atualizado no banco de dados.</div>

## Regras de Negócio

### 1. [RN01] Dados dos Segmentos

|Nome do Campo|Formato|Obrigatoriedade|
|:-:|:-:|:-:|
|Identificador|Numérico|Sim|
|Comprimento do cabo|Ponto Flutuante|Sim|
|Trecho|Selecionar entre um dos Trechos de cabo cadastrados no sistema| Sim|
|Caixa de Emenda|Selecionar entre um das Caixas de emenda cadastradas no sistema| Sim|
|DGO|Selecionar entre um dos DGO's cadastrados no sistema| Sim|
