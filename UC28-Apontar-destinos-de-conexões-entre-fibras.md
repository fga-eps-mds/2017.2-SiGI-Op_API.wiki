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
### 3.1. Fluxo Básico
<div align="justify">
    
**Início do fluxo**: técnico pretende checar a rota de uma fibra, então seleciona a opção "Fibras Ópticas" ou "Fibras de Uplink".
 
1 - O técnico seleciona a opção "Rotas das Fibras".  
2 - O sistema apresenta uma página listando as fibras.  
3 - O técnico seleciona a fibra que deseja saber a rota.
4 - O sistema apresenta uma página detalhando as ligações da fibra selecionada. 
5 - O caso de uso é encerrado. 
</div>
#### 3.2 Fluxo de Exceção

#### 3.3. Fluxo de Exceção
<div align="justify">
**[FE01] - Fibra não selecionada
Caso o técnico não selecione nenhuma fibra, o sistema irá mostrar um mensagem alertando o usuário para selecionar uma fibra.  
</div>


### 4. Condições
#### 4.1 Pré-condições
Para visualizar os dados referentes às fibras, o técnico deverá estar logado.