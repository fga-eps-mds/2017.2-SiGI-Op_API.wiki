# Especificação dos Casos de Teste

# UC 17 - Manter Caixa de Emenda
## TC 01 - Cadastrar Caixa de Emenda com sucesso  
|||
|:-|:-|
|**Descrição**|Este caso verificará se a Caixa de Emenda foi cadastrada corretamente.|
|**Pré-Condição**|O técnico deve estar logado no sistema, selecionar a opção Caixas de Emenda, selecionar a opção cadastrar nova Caixa de Emenda, e prencher os campos requeridos de forma válida.|
|**Pós-Condição**|A Caixa de Emenda cadastrada deve ser mostrada na lista de Caixas de Emenda cadastradas.|
|**Dados Necessários**|Tipo, Infraestrutura, Latitude, Longitude, Tipo de tampa, Número do desenho|
|||
## TC 02 -Falha ao cadastrar Caixa de Emenda
|||
|:-|:-|
|**Descrição**|Este caso verificará se não foi possível cadastrar Caixa de Emenda.|
|**Pré-Condição**|O técnico deve estar logado no sistema, selecionar a opção Caixas de Emenda, selecionar a opção cadastrar nova Caixa de Emenda, e prencher os campos requeridos de forma inválida.|
|**Pós-Condição**|O sistema indicará o(s) campo(s) inválido(s), mantendo o técnico na tela de cadastro de Caixa de Emenda.|
|**Dados Necessários**|Tipo, Infraestrutura, Latitude, Longitude, Tipo de tampa, Número do desenho|
|||
## TC 03 - Editar Caixa de Emenda com sucesso  
|||
|:-|:-|
|**Descrição**|Este caso verificará se a Caixa de Emenda foi editada corretamente.|
|**Pré-Condição**|O técnico deve estar logado no sistema, selecionar a opção Caixas de Emenda, selecionar a opção editar Caixa de Emenda, e alterar os campos requeridos de forma válida.|
|**Pós-Condição**|A Caixa de Emenda editada deve ser mostrada na lista de Caixas de Emenda cadastradas com os novos dados atualizados.|
|**Dados Necessários**|Tipo, Infraestrutura, Latitude, Longitude, Tipo de tampa, Número do desenho|
|||
## TC 04 -Falha ao editar Caixa de Emenda
|||
|:-|:-|
|**Descrição**|Este caso verificará se não foi possível editar Caixa de Emenda.|
|**Pré-Condição**|O técnico deve estar logado no sistema, selecionar a opção Caixas de Emenda, selecionar a opção editar Caixa de Emenda, e alterar os campos requeridos de forma válida.|
|**Pós-Condição**|O sistema indicará o(s) campo(s) inválido(s), mantendo o técnico na tela de edição de Caixa de Emenda.|
|**Dados Necessários**|Tipo, Infraestrutura, Latitude, Longitude, Tipo de tampa, Número do desenho|
|||
## TC 05 - Excluir Caixa de Emenda com sucesso  
|||
|:-|:-|
|**Descrição**|Este caso verificará se a Caixa de Emenda foi excluída corretamente.|
|**Pré-Condição**|O técnico deve estar logado no sistema, selecionar a opção Caixas de Emenda, selecionar a opção excluir Caixa de Emenda, e confirmar a exclusão.|
|**Pós-Condição**|O sistema informará a exclusão, e a Caixa de Emenda excluída, não será exibida na lista de Caixas de Emenda|
|**Dados Necessários**|ID|
|||
## TC 06 -Falha ao excluir Caixa de Emenda
|||
|:-|:-|
|**Descrição**|Este caso verificará se não foi possível excluir Caixa de Emenda.|
|**Pré-Condição**|O técnico deve estar logado no sistema, selecionar a opção Caixas de Emenda, selecionar a opção excluir Caixa de Emenda, e confirmar a exclusão.|
|**Pós-Condição**|O sistema informará a falha ao exluir, e a Caixa de Emenda, será exibida na lista de Caixas de Emenda|
|**Dados Necessários**|ID|
|||
