# Especificação dos Casos de Teste

# UC 29 - Manter Usuário
## TC 01 - Cadastrar Usuário com sucesso  
|||
|:-|:-|
|**Descrição**|Este caso verificará se o Usuário foi cadastrado corretamente.|
|**Pré-Condição**|O técnico deve estar logado no sistema, selecionar a opção Usuários, selecionar a opção cadastrar novo Usuário, e prencher os campos requeridos de forma válida.|
|**Pós-Condição**|O Usuário cadastrado deve ser mostrado na lista de Usuários cadastrados.|
|**Dados Necessários**|Nome de usuário, senha|
|||
## TC 02 -Falha ao cadastrar Usuário
|||
|:-|:-|
|**Descrição**|Este caso verificará se não foi possível cadastrar Usuário.|
|**Pré-Condição**|O técnico deve estar logado no sistema, selecionar a opção Usuários, selecionar a opção cadastrar novo Usuário, e prencher os campos requeridos de forma inválida.|
|**Pós-Condição**|O sistema indicará o(s) campo(s) inválido(s), mantendo o técnico na tela de cadastro de Usuário.|
|**Dados Necessários**|Nome de usuário, senha|
|||
## TC 03 - Editar Usuário com sucesso  
|||
|:-|:-|
|**Descrição**|Este caso verificará se o Usuário foi editado corretamente.|
|**Pré-Condição**|O técnico deve estar logado no sistema, selecionar a opção Usuários, selecionar a opção editar Usuário, e alterar os campos requeridos de forma válida.|
|**Pós-Condição**|o Usuário editada deve ser mostrada na lista de Usuários cadastradas com os novos dados atualizados.|
|**Dados Necessários**|Nome de usuário, senha|
|||
## TC 04 -Falha ao editar Usuário
|||
|:-|:-|
|**Descrição**|Este caso verificará se não foi possível editar Usuário.|
|**Pré-Condição**|O técnico deve estar logado no sistema, selecionar a opção Usuários, selecionar a opção editar Usuário, e alterar os campos requeridos de forma válida.|
|**Pós-Condição**|O sistema indicará o(s) campo(s) inválido(s), mantendo o técnico na tela de edição de Usuário.|
|**Dados Necessários**|Nome de usuário, senha|
|||
## TC 05 - Excluir Usuário com sucesso  
|||
|:-|:-|
|**Descrição**|Este caso verificará se o Usuário foi excluído corretamente.|
|**Pré-Condição**|O técnico deve estar logado no sistema, selecionar a opção Usuários, selecionar a opção excluir Usuário, e confirmar a exclusão.|
|**Pós-Condição**|O sistema informará o sucesso na exclusão, e o Usuário excluído, não será exibido na lista de Usuários|
|**Dados Necessários**|ID|
|||
## TC 06 -Falha ao excluir Usuário
|||
|:-|:-|
|**Descrição**|Este caso verificará se não foi possível excluir Usuário.|
|**Pré-Condição**|O técnico deve estar logado no sistema, selecionar a opção Usuários, selecionar a opção excluir Usuário, e confirmar a exclusão.|
|**Pós-Condição**|O sistema informará a falha ao exluir, e o Usuário, será exibido na lista de Usuários|
|**Dados Necessários**|ID|
|||
