# Especificação dos Casos de Teste

# UC 16 - Manter Caixa Subterrânea
## TC 01 - Cadastrar Caixa Subterrânea com sucesso  
|||
|:-|:-|
|**Descrição**|Este caso verificará se a Caixa Subterrânea foi cadastrada corretamente.|
|**Pré-Condição**|O técnico deve estar logado no sistema, selecionar a opção Caixas Subterrâneas, selecionar a opção cadastrar nova Caixa Subterrânea, e prencher os campos requeridos de forma válida.|
|**Pós-Condição**|A Caixa Subterrânea cadastrada deve ser mostrada na lista de Caixas Subterrâneas cadastradas.|
|**Dados Necessários**|Tipo, Infraestrutura, Latitude, Longitude, Tipo de tampa, Número do desenho|
|||
## TC 02 -Falha ao cadastrar Caixa Subterrânea
|||
|:-|:-|
|**Descrição**|Este caso verificará se não foi possível cadastrar Caixa Subterrânea.|
|**Pré-Condição**|O técnico deve estar logado no sistema, selecionar a opção Caixas Subterrâneas, selecionar a opção cadastrar nova Caixa Subterrânea, e prencher os campos requeridos de forma inválida.|
|**Pós-Condição**|O sistema indicará o(s) campo(s) inválido(s), mantendo o técnico na tela de cadastro de Caixa Subterrânea.|
|**Dados Necessários**|Tipo, Infraestrutura, Latitude, Longitude, Tipo de tampa, Número do desenho|
|||
## TC 03 - Editar Caixa Subterrânea com sucesso  
|||
|:-|:-|
|**Descrição**|Este caso verificará se a Caixa Subterrânea foi editada corretamente.|
|**Pré-Condição**|O técnico deve estar logado no sistema, selecionar a opção Caixas Subterrâneas, selecionar a opção editar Caixa Subterrânea, e alterar os campos requeridos de forma válida.|
|**Pós-Condição**|A Caixa Subterrânea editada deve ser mostrada na lista de Caixas Subterrâneas cadastradas com os novos dados atualizados.|
|**Dados Necessários**|Tipo, Infraestrutura, Latitude, Longitude, Tipo de tampa, Número do desenho|
|||
## TC 04 -Falha ao editar Caixa Subterrânea
|||
|:-|:-|
|**Descrição**|Este caso verificará se não foi possível editar Caixa Subterrânea.|
|**Pré-Condição**|O técnico deve estar logado no sistema, selecionar a opção Caixas Subterrâneas, selecionar a opção editar Caixa Subterrânea, e alterar os campos requeridos de forma válida.|
|**Pós-Condição**|O sistema indicará o(s) campo(s) inválido(s), mantendo o técnico na tela de edição de Caixa Subterrânea.|
|**Dados Necessários**|Tipo, Infraestrutura, Latitude, Longitude, Tipo de tampa, Número do desenho|
|||
## TC 05 - Excluir Caixa Subterrânea com sucesso  
|||
|:-|:-|
|**Descrição**|Este caso verificará se a Caixa Subterrânea foi excluída corretamente.|
|**Pré-Condição**|O técnico deve estar logado no sistema, selecionar a opção Caixas Subterrâneas, selecionar a opção excluir Caixa Subterrânea, e confirmar a exclusão.|
|**Pós-Condição**|O sistema informará a exclusão, e a Caixa Subterrânea excluída, não será exibida na lista de Caixas Subterrâneas|
|**Dados Necessários**|ID|
|||
## TC 06 -Falha ao excluir Caixa Subterrânea
|||
|:-|:-|
|**Descrição**|Este caso verificará se não foi possível excluir Caixa Subterrânea.|
|**Pré-Condição**|O técnico deve estar logado no sistema, selecionar a opção Caixas Subterrâneas, selecionar a opção excluir Caixa Subterrânea, e confirmar a exclusão.|
|**Pós-Condição**|O sistema informará a falha ao exluir, e a Caixa Subterrânea, será exibida na lista de Caixas Subterrâneas|
|**Dados Necessários**|ID|
|||
