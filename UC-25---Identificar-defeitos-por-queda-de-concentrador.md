# UC 25 - Identificar defeitos por queda de concentrador
## Sumário
1. [Descrição](#1-descrição)
2. [Atores](#2-atores)
3. [Fluxo de Eventos](#3-fluxo-de-eventos)
4. [Condições](4#-condições)


### UC 25 - Identificar defeitos por queda de concentrador
### 1. Descrição
Esta funcionalidade permite que o sistema identifique quais segmentos, acessos e concentradores serão afetados quando um determinado concentrador cai.

### 2. Atores
Técnico.

### 3. Fluxo de Eventos
#### 3.1 Fluxo Básico
1 - O técnico seleciona um concentrador na opção "Escolher Concentrador". [FA01], [FE01]
2 - O técnico clica no botão "Identificar Defeitos"
3 - O sistema retorna uma lista com quais componentes serão afetados caso determinado concentrador caia. [FE02]
#### 3.2 Fluxos Alternativos
#### [FA01] - Listar Concentradores
1 - É aberta uma lista com todos os concentradores ligados ao sistema.
2 - O técnico seleciona o concentrador desejado.
3 - O programa retorna o concentrador selecionado à página principal do caso de uso.
#### 3.3 Fluxo de Exceção
#### [FE01] - Concentrador não informado
Caso o técnico não selecione o concentrador a ser testado, o sistema exibe uma mensagem de erro e retorna à página anterior para o preenchimento dos dados novamente.
#### [FE02] - Não há sistemas afetados
Caso não sejam encontrados nenhum subsistema afetado pela queda do concentrador, é mostrada a mensagem "Não há componentes afetados pela queda deste concentrador."

### 4. Condições
#### 4.1 Pré-condições
Para identificar o defeito de um concentrador, o técnico deverá estar logado.
Para consultar as relações de um concentrador, este deve estar cadastrado no sistema.