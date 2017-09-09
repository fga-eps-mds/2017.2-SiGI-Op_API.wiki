# UC03 - Manter Sites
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
  1. [Criar Site](#1-rn01-criar-site)     
***
## UC03 - Manter Sites
### 1. Descrição 
<div align="justify">Esta funcionalidade possibilita ao usuário realizar as quatro operações básicas de manipulação de dados de um sistema, ou seja, cadastrar, atualizar e excluir dados sobre as fibras ópticas.</div>

### 2. Atores 
<div align="justify">Técnico.</div>

### 3. Fluxo de Eventos

#### 3.1. Fluxo Básico
<div align="justify">
    
**Início do fluxo**: técnico pretende cadastrar um novo site de uma instituição participante, então seleciona a opção "Fibras Ópticas".
 
1 - O técnico seleciona a opção "Cadastrar Fibras Ópticas". [FA01, FA02]  
2 - O sistema apresenta uma página com informações referentes a Fibras Ópticas.  
3 - O técnico preenche os dados sobre a fibra óptica a ser cadastrada. [RN01] 
4 - O técnico seleciona a opção para salvar as informações, clicando no botão 'Salvar'. 
5 - O sistema valida as informações inseridas. [FE01, FE02] 
6 - O sistema salva as novas informações. 
7 - O caso de uso é encerrado. 
</div>

#### 3.2. Fluxos Alternativos
<div align="justify">
    
**[FA01] - Editar Fibra Óptica:** são listadas todas as fibras ópticas anteriormente cadastradas.

1 - O técnico escolhe a fibra óptica.  
2 - O sistema abre uma página com os campos referentes à fibras ópticas anteriormente preenchidas.  
3 - O técnico altera os dados da fibra óptica. [RN01]  
4 - O técnico seleciona a opção para salvar as informações, clicando no botão 'Salvar'.  
5 - O sistema valida as informações inseridas. [FE01, FE02]  
6 - O sistema salva as novas informações.  
7 - O caso de uso é encerrado.  

**[FA02] - Excluir Fibra Óptica:**  são listadas todas as fibras ópticas anteriormente cadastradas.  

1 - O técnico escolhe a fibra óptica.  
2 - O técnico seleciona a opção "Excluir".  
3 - O técnico pode confirmar a exclusão, clicando no botão 'Sim' ou cancelar a exclusão clicando no botão 'Não'.  
4 - Caso o técnico confirme a exclusão, o cadastro da fibra óptica é excluído com sucesso. Caso cancele, o técnico volta para a lista de fibras ópticas.  
5 - O caso de uso é encerrado.  
</div>

#### 3.3. Fluxo de Exceção
<div align="justify">

**[FE01] - Campo em branco**  
Caso o técnico deixe em branco um dos campos durante preenchimento de cadastro ou atualização, o sistema exibe uma mensagem de erro e retorna ao passo de prenchimento de dados.  
</div>
<div align="justify">
    
**[FE02] - Dado inválido**  
Caso o técnico preencha algum dado inválido em um dos campos de preenchimento, o sistema exibe uma mensagem de erro e retorna ao passo de prenchimento de dados.
</div>

### 4. Condições

#### 4.1 - Pré-condições
<div align="justify">
    Para atualizar, adicionar ou excluir uma fibra óptica, o técnico deve estar logado.</div>

#### 4.2 - Pós-condições
<div align="justify">
    Ao final desse caso de uso, a fibra óptica deverá ser devidamente inserida, atualizada ou deletada.</div>

## Regras de Negócio

### 1. [RN01] Criar Site

|Nome do Campo|Formato|Obrigatoriedade|
|:-:|:-:|:-:|
|Código(id)|Numérico|Sim|
|Código do trecho de cabo|Numérico|Sim|
|Código (id) do tubeloose|Numérico| Sim|
|Proprietário|| Sim|
|Situação|Texto de até 50 caracteres| Sim|
|Informação|Texto de até 50 caracteres| Sim|
|Porta DGO|Selecionar entre um dos DGOs cadastrados no sistema| Sim|
|Caixa de Emenda|Selecionar entre uma das Caixas de Emendas cadastradas no sistema| Sim|
|Trecho|Selecionar entre um dos Trechos cadastrados no sistema| Sim|
|Tubeloose|Selecionar entre um dos Tubelooses cadastrados no sistema| Sim|
|Fibras de Uplink|Selecionar entre uma das Fibras de Uplink cadastradas no sistema| Sim|
|Fibras Óptica|Selecionar entre uma das Fibras Ópticas cadastradas no sistema| Sim|


|Nome do Campo    |Formato                          |Obrigatoriedade||:-:              |:-:                              |:-:            |:-:                 |
|Código(id)            |Texto de até 100 caracteres      |Sim            |                    |
|Código do trecho de cabo         |Decimal de até 6 digitos decimais|Sim            |                    |
|Código (id) do tubeloose        |Decimal de até 6 digitos decimais|Sim            |                    |
|Proprietário |Decimal                          |Sim            |                    |
|Situação:            |Texto de até 50 caracteres       |Sim|
|Informação:            |Texto de até 50 caracteres       ||
|Informação:            |Texto de até 50 caracteres       ||
|Informação:            |Texto de até 50 caracteres       |Sim|
|Informação:            |Texto de até 50 caracteres       |Sim|
|Informação:            |Texto de até 50 caracteres       |Sim|
|Informação:            |Texto de até 50 caracteres       |Sim|
|Informação:            |Texto de até 50 caracteres       |Sim|