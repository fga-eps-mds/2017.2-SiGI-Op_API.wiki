# Especificação dos Casos de Teste

# UC 03 - Manter site
## TC 01 - Cadastrar site com sucesso  
|||
|:-|:-|
|**Descrição**|Este caso verificará se o site foi cadastrado corretamente.|
|**Pré-Condição**|O técnico deve estar logado no sistema, selecionar a opção sites, selecionar a opção cadastrar novo site, e prencher os campos requeridos de forma válida.|
|**Pós-Condição**|O site cadastrado deve ser mostrado na lista de sites cadastrados.|
|**Dados Necessários**|Nome, Latitude, Longitude, Largura de banda, Tipo, IPa|
|||
## TC 02 -Falha ao cadastrar site
|||
|:-|:-|
|**Descrição**|Este caso verificará se não foi possível cadastrar site.|
|**Pré-Condição**|O técnico deve estar logado no sistema, selecionar a opção sites, selecionar a opção cadastrar novo site, e prencher os campos requeridos de forma inválida.|
|**Pós-Condição**|O sistema indicará o(s) campo(s) inválido(s), mantendo o técnico na tela de cadastro de site.|
|**Dados Necessários**|Nome, Latitude, Longitude, Largura de banda, Tipo, IPa|
|||
## TC 03 - Editar site com sucesso  
|||
|:-|:-|
|**Descrição**|Este caso verificará se o site foi editado corretamente.|
|**Pré-Condição**|O técnico deve estar logado no sistema, selecionar a opção sites, selecionar a opção editar site, e alterar os campos requeridos de forma válida.|
|**Pós-Condição**|o site editada deve ser mostrada na lista de site's cadastradas com os novos dados atualizados.|
|**Dados Necessários**|Nome, Latitude, Longitude, Largura de banda, Tipo, IPa|
|||
## TC 04 -Falha ao editar site
|||
|:-|:-|
|**Descrição**|Este caso verificará se não foi possível editar site.|
|**Pré-Condição**|O técnico deve estar logado no sistema, selecionar a opção sites, selecionar a opção editar site, e alterar os campos requeridos de forma válida.|
|**Pós-Condição**|O sistema indicará o(s) campo(s) inválido(s), mantendo o técnico na tela de edição de site.|
|**Dados Necessários**|Nome, Latitude, Longitude, Largura de banda, Tipo, IPa|
|||
## TC 05 - Excluir site com sucesso  
|||
|:-|:-|
|**Descrição**|Este caso verificará se o site foi excluído corretamente.|
|**Pré-Condição**|O técnico deve estar logado no sistema, selecionar a opção sites, selecionar a opção excluir site, e confirmar a exclusão.|
|**Pós-Condição**|O sistema informará o sucesso na exclusão, e o site excluído, não será exibido na lista de sites|
|**Dados Necessários**|ID|
|||
## TC 06 -Falha ao excluir site
|||
|:-|:-|
|**Descrição**|Este caso verificará se não foi possível excluir site.|
|**Pré-Condição**|O técnico deve estar logado no sistema, selecionar a opção sites, selecionar a opção excluir site, e confirmar a exclusão.|
|**Pós-Condição**|O sistema informará a falha ao exluir, e o site, será exibido na lista de sites|
|**Dados Necessários**|ID|
|||
