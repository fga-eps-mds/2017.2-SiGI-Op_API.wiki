# UC02 - Manter Contatos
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
  1. [Criar Contato](#1-rn01-criar-contato)  
***
## UC02 - Manter Contatos
### 1. Descrição
<div align="justify">Esta funcionalidade possibilita ao usuário realizar as quatro operações básicas de manipulação de dados de um sistema, ou seja, cadastrar, selecionar, atualizar e excluir dados sobre os Contatos  das IPas.</div>

### 2. Atores
<div align="justify">Técnico.</div>

### 3. Fluxo de Eventos

#### 3.1. Fluxo Básico
<div align="justify">

**Início do fluxo**: técnico pretende cadastrar um novo contato de uma instituição participante, então seleciona a opção "IPa" e então "Contatos".  

1 - O técnico seleciona a opção "cadastrar Contato". [FA01, FA02]  
2 - O técnico preenche os campos. [RN01]  
3 - O técnico clica em "criar".  
4 - O sistema valida os campos. [FE01, FE02]  
5 - O caso de uso se encerra.  
</div>

#### 3.2. Fluxos Alternativos
<div align="justify">

**[FA01] - Editar Contato:** são listados todos contatos cadastrados para IPa.

1 - O técnico escolhe o contato.  
2 - O sistema abre uma página com os campos referentes ao contato preenchidos.  
3 - O técnico altera os dados do contato. [RN01]  
4 - O técnico seleciona a opção para salvar as informações, clicando no botão 'Salvar'.  
5 - O sistema valida as informações inseridas. [FE01, FE02]  
6 - O sistema salva as novas informações.  
7 - O caso de uso é encerrado.  

**[FA02] - Excluir IPa:**  são listados todos contatos cadastrados para IPa.  

1 - O técnico escolhe o contato.  
2 - O técnico seleciona a opção "Excluir".  
3 - O técnico pode confirmar a exclusão, clicando no botão 'Sim' ou cancelar a exclusão clicando no botão 'Não'.  
4 - Caso o técnico confirme a exclusão, o cadastro do contato para IPa é excluído com sucesso. Caso cancele, o técnico volta para a lista de contatos da IPa.  
5 - O caso de uso é encerrado.  
</div>

#### 3.3. Fluxo de Exceção
<div align="justify">

**[FE01] - Campo em branco**
No passo 3 do fluxo básico ou no 5 do [FA01], caso o técnico deixe em branco um dos campos de preenchimento, o sistema exibe uma mensagem de erro e retorna ao passo de prenchimento de dados.  
</div>
<div align="justify">

**[FE02] - Dado inválido**
No passo 3 do fluxo básico ou no 5 do [FA01], caso o técnico preencha algum dado inválido em um dos campos de preenchimento, o sistema exibe uma mensagem de erro e retorna ao passo de prenchimento de dados.  
</div>

### 4. Condições

#### 4.1 - Pré-condições
<div align="justify">
    Para atualizar, adicionar ou excluir um contato da IPa, o técnico deve estar logado.</div>

#### 4.2 - Pós-condições
<div align="justify">
    Ao final desse caso de uso, a IPa deverá ser devidamente inserida, atualizada ou deletada.</div>

## Regras de Negócio

### 1. [RN01] Criar Contato

|Nome do Campo    |Formato                      |Obrigatoriedade|Valores           |
|:-:              |:-:                          |:-:            |:-:               |
|Nome             |Texto de até 100 caracteres  |Sim            |                  |
|Telefone         |Inteiro                      |Sim            |61999999999       |
|Email            |Texto de até 100 caracteres  |Sim            |                  |
|Tipo             |Texto                        |Sim            |Gestor, Técnico   |
|Prioridade       |Inteiro                      |Sim            |                  |
|IPa              |Chave estrangeira de IPa     |Sim            |                  |

[Voltar para índice](https://github.com/fga-gpp-mds/2017.2-SiGI-Op_API/wiki/Especifica%C3%A7%C3%A3o-Casos-Uso)    