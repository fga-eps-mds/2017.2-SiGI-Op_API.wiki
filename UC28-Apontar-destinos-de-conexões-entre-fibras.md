# UC28 - Apontar destinos de conexões entre fibras
## Sumário
1. [Descrição](#1-descrição)
2. [Atores](#2-atores)
3. [Fluxo de Eventos](#3-fluxo-de-eventos)
4. [Condições](4#-condições)


### UC28 - Apontar destinos de conexões entre fibras
### 1. Descrição
Esta funcionalidade permite que o sistema exiba informações sobre as rotas das fibras, basicamente seu inicio e seu fim.
### 2. Atores
Técnico.

### 3. Fluxo de Eventos
#### 3.1 Fluxo Básico
<div align="justify">
    
**Início do fluxo**: técnico pretende cadastrar uma nova fibra óptica, então seleciona a opção "Fibras Ópticas".
 
1 - O técnico seleciona a opção "Cadastrar Fibras Ópticas". [FA01, FA02]  
2 - O sistema apresenta uma página com informações referentes a Fibras Ópticas.  
3 - O técnico preenche os dados sobre a fibra óptica a ser cadastrada. [RN01] 
4 - O técnico seleciona a opção para salvar as informações, clicando no botão 'Salvar'. 
5 - O sistema valida as informações inseridas. [FE01, FE02] 
6 - O sistema salva as novas informações. 
7 - O caso de uso é encerrado. 
</div>
#### 3.2 Fluxo de Exceção
#### [FE01] - Cabo não selecionado
Caso o técnico não selecione nenhum cabo de segmento, o sistema irá mostrar um mensagem alertando o usuário para selecionar um cabo de segmento.

### 4. Condições
#### 4.1 Pré-condições
Para visualizar os dados referentes ao cabo de segmento, o técnico deverá estar logado.