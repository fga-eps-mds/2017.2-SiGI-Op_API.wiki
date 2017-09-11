# UC20 - Manter Cabos de Acesso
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
  1. [Dados dos Cabos de Acesso](#1-rn01-dados-dos-cabos-de-acesso)
***
## UC20 - Manter Cabos de Acesso
### 1. Descrição
<div align="justify">Esta funcionalidade possibilita ao usuário realizar as quatro operações básicas de manipulação de dados de um sistema, ou seja, cadastrar, atualizar e excluir informações sobre Cabos de Acesso.</div>

### 2. Atores
<div align="justify">Técnico.</div>

### 3. Fluxo de Eventos

#### 3.1. Fluxo Básico
<div align="justify">

**Início do fluxo**: técnico pretende atualizar ou consultar os dados a respeito de um Cabo de Acesso, então seleciona a opção "Cabos de Acesso".

1 - O técnico escolhe a opção "Cadastrar Cabo de Acesso" [FA01, FA02]. <br>
2 - O sistema abre uma página com os campos referentes ao Cabo de Acesso. <br>
3 - O técnico preenche os dados sobre o Cabo de Acesso a ser cadastrado. [RN01] <br>
4 - O técnico seleciona a opção para salvar as informações, clicando no botão 'Salvar'. <br>
5 - O sistema valida as informações inseridas. [FE01, FE02] <br>
6 - O sistema salva as novas informações. <br>
7 - O caso de uso é encerrado. <br>

</div>

#### 3.2. Fluxos Alternativos
<div align="justify">

**[FA01] - Editar Cabo de Acesso:** são listados os dados dos Cabos de Acesso já cadastrados.  
1 - O técnico seleciona um Cabo de Acesso. <br>
2 - O sistema abre uma página com os campos referentes ao Cabo de Acesso já preenchido. <br>
3 - O técnico altera os dados do Cabo de Acesso. [RN01] <br>
4 - O técnico seleciona a opção para salvar as alterações, clicando no botão 'Salvar' <br>
5 - O sistema valida as informações inseridas. [FE01, FE02] <br>
6 - O sistema salva as novas informações. <br>
7 - O caso de uso é encerrado. <br>

**[FA02] - Excluir Cabo de Acesso:**  são listados os dados dos Cabos de Acesso já cadastrados.  

1 - O técnico escolhe um Cabo de Acesso. <br>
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
    Para atualizar, adicionar ou excluir um Cabo de Acesso, o técnico deve estar logado.</div>

#### 4.2 - Pós-condições
<div align="justify">
    Ao final desse caso de uso, a tabela de Cabos de Acesso deverá ser atualizado no banco de dados.</div>

## Regras de Negócio

### 1. [RN01] Dados dos Cabos de Acesso

|Nome do Campo|Formato|Obrigatoriedade|
|:-:|:-:|:-:|
|Id|Inteiro|Sim|
|Quantidade de fibras|Inteiro|Sim|
|Comprimento|Ponto Flutuante|Sim|
|Código da IPa|Inteiro|Sim|
|Código do Segmento|Inteiro|Sim|
