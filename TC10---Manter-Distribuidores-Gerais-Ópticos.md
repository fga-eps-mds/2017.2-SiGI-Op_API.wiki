# Especificação dos Casos de Teste

# UC 10 - Manter DGO
## TC 01 - Cadastrar DGO com sucesso  
|||
|:-|:-|
|**Descrição**|Este caso verificará se o DGO foi cadastrado corretamente.|
|**Pré-Condição**|O técnico deve estar logado no sistema, selecionar a opção DGOs, selecionar a opção cadastrar novo DGO, e prencher os campos requeridos de forma válida.|
|**Pós-Condição**|O DGO cadastrado deve ser mostrado na lista de DGOs cadastrados.|
|**Dados Necessários**|Código do DGO, Fabricante, Quantidade de Portas|
|||
## TC 02 -Falha ao cadastrar DGO
|||
|:-|:-|
|**Descrição**|Este caso verificará se não foi possível cadastrar DGO.|
|**Pré-Condição**|O técnico deve estar logado no sistema, selecionar a opção DGOs, selecionar a opção cadastrar novo DGO, e prencher os campos requeridos de forma inválida.|
|**Pós-Condição**|O sistema indicará o(s) campo(s) inválido(s), mantendo o técnico na tela de cadastro de DGO.|
|**Dados Necessários**|Código do DGO, Fabricante, Quantidade de Portas|
|||
## TC 03 - Editar DGO com sucesso  
|||
|:-|:-|
|**Descrição**|Este caso verificará se o DGO foi editado corretamente.|
|**Pré-Condição**|O técnico deve estar logado no sistema, selecionar a opção DGOs, selecionar a opção editar DGO, e alterar os campos requeridos de forma válida.|
|**Pós-Condição**|o DGO editada deve ser mostrada na lista de DGO's cadastradas com os novos dados atualizados.|
|**Dados Necessários**|Código do DGO, Fabricante, Quantidade de Portas|
|||
## TC 04 -Falha ao editar DGO
|||
|:-|:-|
|**Descrição**|Este caso verificará se não foi possível editar DGO.|
|**Pré-Condição**|O técnico deve estar logado no sistema, selecionar a opção DGOs, selecionar a opção editar DGO, e alterar os campos requeridos de forma válida.|
|**Pós-Condição**|O sistema indicará o(s) campo(s) inválido(s), mantendo o técnico na tela de edição de DGO.|
|**Dados Necessários**|Código do DGO, Fabricante, Quantidade de Portas|
|||
## TC 05 - Excluir DGO com sucesso  
|||
|:-|:-|
|**Descrição**|Este caso verificará se o DGO foi excluído corretamente.|
|**Pré-Condição**|O técnico deve estar logado no sistema, selecionar a opção DGOs, selecionar a opção excluir DGO, e confirmar a exclusão.|
|**Pós-Condição**|O sistema informará o sucesso na exclusão, e o DGO excluído, não será exibido na lista de DGOs|
|**Dados Necessários**|ID|
|||
## TC 06 -Falha ao excluir DGO
|||
|:-|:-|
|**Descrição**|Este caso verificará se não foi possível excluir DGO.|
|**Pré-Condição**|O técnico deve estar logado no sistema, selecionar a opção DGOs, selecionar a opção excluir DGO, e confirmar a exclusão.|
|**Pós-Condição**|O sistema informará a falha ao exluir, e o DGO, será exibido na lista de DGOs|
|**Dados Necessários**|ID|
|||
