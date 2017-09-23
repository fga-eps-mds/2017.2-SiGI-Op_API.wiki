# Especificação dos Casos de Teste

# UC 14 - Manter Uplink
## TC 01 - Cadastrar Uplink com sucesso  
|||
|:-|:-|
|**Descrição**|Este caso verificará se a Uplink foi cadastrada corretamente.|
|**Pré-Condição**|O técnico deve estar logado no sistema, selecionar a opção Uplinks, selecionar a opção cadastrar nova Uplink, e prencher os campos requeridos de forma válida.|
|**Pós-Condição**|A Uplink cadastrada deve ser mostrada na lista de Uplinks cadastradas.|
|**Dados Necessários**|VLan, Banda, Trecho, Fibras|
|||
## TC 02 -Falha ao cadastrar Uplink
|||
|:-|:-|
|**Descrição**|Este caso verificará se não foi possível cadastrar Uplink.|
|**Pré-Condição**|O técnico deve estar logado no sistema, selecionar a opção Uplinks, selecionar a opção cadastrar nova Uplink, e prencher os campos requeridos de forma inválida.|
|**Pós-Condição**|O sistema indicará o(s) campo(s) inválido(s), mantendo o técnico na tela de cadastro de Uplink.|
|**Dados Necessários**|VLan, Banda, Trecho, Fibras|
|||
## TC 03 - Editar Uplink com sucesso  
|||
|:-|:-|
|**Descrição**|Este caso verificará se a Uplink foi editada corretamente.|
|**Pré-Condição**|O técnico deve estar logado no sistema, selecionar a opção Uplinks, selecionar a opção editar Uplink, e alterar os campos requeridos de forma válida.|
|**Pós-Condição**|A Uplink editada deve ser mostrada na lista de Uplinks cadastradas com os novos dados atualizados.|
|**Dados Necessários**|VLan, Banda, Trecho, Fibras|
|||
## TC 04 -Falha ao editar Uplink
|||
|:-|:-|
|**Descrição**|Este caso verificará se não foi possível editar Uplink.|
|**Pré-Condição**|O técnico deve estar logado no sistema, selecionar a opção Uplinks, selecionar a opção editar Uplink, e alterar os campos requeridos de forma válida.|
|**Pós-Condição**|O sistema indicará o(s) campo(s) inválido(s), mantendo o técnico na tela de edição de Uplink.|
|**Dados Necessários**|VLan, Banda, Trecho, Fibras|
|||
## TC 05 - Excluir Uplink com sucesso  
|||
|:-|:-|
|**Descrição**|Este caso verificará se a Uplink foi excluída corretamente.|
|**Pré-Condição**|O técnico deve estar logado no sistema, selecionar a opção Uplinks, selecionar a opção excluir Uplink, e confirmar a exclusão.|
|**Pós-Condição**|O sistema informará a exclusão, e a Uplink excluída, não será exibida na lista de Uplinks|
|**Dados Necessários**|ID|
|||
## TC 06 -Falha ao excluir Uplink
|||
|:-|:-|
|**Descrição**|Este caso verificará se não foi possível excluir Uplink.|
|**Pré-Condição**|O técnico deve estar logado no sistema, selecionar a opção Uplinks, selecionar a opção excluir Uplink, e confirmar a exclusão.|
|**Pós-Condição**|O sistema informará a falha ao exluir, e a Uplink, será exibida na lista de Uplinks|
|**Dados Necessários**|ID|
|||
