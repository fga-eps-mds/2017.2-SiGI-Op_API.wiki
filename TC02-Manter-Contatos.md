# Especificação dos Casos de Teste

# UC 02 - Manter Contato
## TC 01 - Cadastrar Contato com sucesso  
|||
|:-|:-|
|**Descrição**|Este caso verificará se o Contato foi cadastrado corretamente.|
|**Pré-Condição**|O técnico deve estar logado no sistema, selecionar a opção Contatos, selecionar a opção cadastrar novo Contato, e prencher os campos requeridos de forma válida.|
|**Pós-Condição**|O Contato cadastrado deve ser mostrado na lista de Contatos cadastrados.|
|**Dados Necessários**|Nome, Telefone, Email, Tipo, Prioridade, IPa|
|||
## TC 02 -Falha ao cadastrar Contato
|||
|:-|:-|
|**Descrição**|Este caso verificará se não foi possível cadastrar Contato.|
|**Pré-Condição**|O técnico deve estar logado no sistema, selecionar a opção Contatos, selecionar a opção cadastrar novo Contato, e prencher os campos requeridos de forma inválida.|
|**Pós-Condição**|O sistema indicará o(s) campo(s) inválido(s), mantendo o técnico na tela de cadastro de Contato.|
|**Dados Necessários**|Nome, Telefone, Email, Tipo, Prioridade, IPa|
|||
## TC 03 - Editar Contato com sucesso  
|||
|:-|:-|
|**Descrição**|Este caso verificará se o Contato foi editado corretamente.|
|**Pré-Condição**|O técnico deve estar logado no sistema, selecionar a opção Contatos, selecionar a opção editar Contato, e alterar os campos requeridos de forma válida.|
|**Pós-Condição**|o Contato editada deve ser mostrada na lista de Contato's cadastradas com os novos dados atualizados.|
|**Dados Necessários**|Nome, Telefone, Email, Tipo, Prioridade, IPa|
|||
## TC 04 -Falha ao editar Contato
|||
|:-|:-|
|**Descrição**|Este caso verificará se não foi possível editar Contato.|
|**Pré-Condição**|O técnico deve estar logado no sistema, selecionar a opção Contatos, selecionar a opção editar Contato, e alterar os campos requeridos de forma válida.|
|**Pós-Condição**|O sistema indicará o(s) campo(s) inválido(s), mantendo o técnico na tela de edição de Contato.|
|**Dados Necessários**|Nome, Telefone, Email, Tipo, Prioridade, IPa|
|||
## TC 05 - Excluir Contato com sucesso  
|||
|:-|:-|
|**Descrição**|Este caso verificará se o Contato foi excluído corretamente.|
|**Pré-Condição**|O técnico deve estar logado no sistema, selecionar a opção Contatos, selecionar a opção excluir Contato, e confirmar a exclusão.|
|**Pós-Condição**|O sistema informará o sucesso na exclusão, e o Contato excluído, não será exibido na lista de Contatos|
|**Dados Necessários**|ID|
|||
## TC 06 -Falha ao excluir Contato
|||
|:-|:-|
|**Descrição**|Este caso verificará se não foi possível excluir Contato.|
|**Pré-Condição**|O técnico deve estar logado no sistema, selecionar a opção Contatos, selecionar a opção excluir Contato, e confirmar a exclusão.|
|**Pós-Condição**|O sistema informará a falha ao exluir, e o Contato, será exibido na lista de Contatos|
|**Dados Necessários**|ID|
|||
