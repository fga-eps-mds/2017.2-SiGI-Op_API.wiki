# Especificação dos Casos de Teste

# UC 13 - Manter Segmento
## TC 01 - Cadastrar Segmento com sucesso  
|||
|:-|:-|
|**Descrição**|Este caso verificará se o Segmento foi cadastrado corretamente.|
|**Pré-Condição**|O técnico deve estar logado no sistema, selecionar a opção Segmentos, selecionar a opção cadastrar novo Segmento, e prencher os campos requeridos de forma válida.|
|**Pós-Condição**|O Segmento cadastrado deve ser mostrado na lista de Segmentos cadastrados.|
|**Dados Necessários**|Comprimento de cabo, Trecho, Caixa de Emenda, DGO|
|||
## TC 02 -Falha ao cadastrar Segmento
|||
|:-|:-|
|**Descrição**|Este caso verificará se não foi possível cadastrar Segmento.|
|**Pré-Condição**|O técnico deve estar logado no sistema, selecionar a opção Segmentos, selecionar a opção cadastrar novo Segmento, e prencher os campos requeridos de forma inválida.|
|**Pós-Condição**|O sistema indicará o(s) campo(s) inválido(s), mantendo o técnico na tela de cadastro de Segmento.|
|**Dados Necessários**|Comprimento de cabo, Trecho, Caixa de Emenda, DGO|
|||
## TC 03 - Editar Segmento com sucesso  
|||
|:-|:-|
|**Descrição**|Este caso verificará se o Segmento foi editado corretamente.|
|**Pré-Condição**|O técnico deve estar logado no sistema, selecionar a opção Segmentos, selecionar a opção editar Segmento, e alterar os campos requeridos de forma válida.|
|**Pós-Condição**|o Segmento editada deve ser mostrada na lista de Segmento's cadastradas com os novos dados atualizados.|
|**Dados Necessários**|Comprimento de cabo, Trecho, Caixa de Emenda, DGO|
|||
## TC 04 -Falha ao editar Segmento
|||
|:-|:-|
|**Descrição**|Este caso verificará se não foi possível editar Segmento.|
|**Pré-Condição**|O técnico deve estar logado no sistema, selecionar a opção Segmentos, selecionar a opção editar Segmento, e alterar os campos requeridos de forma válida.|
|**Pós-Condição**|O sistema indicará o(s) campo(s) inválido(s), mantendo o técnico na tela de edição de Segmento.|
|**Dados Necessários**|Comprimento de cabo, Trecho, Caixa de Emenda, DGO|
|||
## TC 05 - Excluir Segmento com sucesso  
|||
|:-|:-|
|**Descrição**|Este caso verificará se o Segmento foi excluído corretamente.|
|**Pré-Condição**|O técnico deve estar logado no sistema, selecionar a opção Segmentos, selecionar a opção excluir Segmento, e confirmar a exclusão.|
|**Pós-Condição**|O sistema informará o sucesso na exclusão, e o Segmento excluído, não será exibido na lista de Segmentos|
|**Dados Necessários**|ID|
|||
## TC 06 -Falha ao excluir Segmento
|||
|:-|:-|
|**Descrição**|Este caso verificará se não foi possível excluir Segmento.|
|**Pré-Condição**|O técnico deve estar logado no sistema, selecionar a opção Segmentos, selecionar a opção excluir Segmento, e confirmar a exclusão.|
|**Pós-Condição**|O sistema informará a falha ao exluir, e o Segmento, será exibido na lista de Segmentos|
|**Dados Necessários**|ID|
|||
