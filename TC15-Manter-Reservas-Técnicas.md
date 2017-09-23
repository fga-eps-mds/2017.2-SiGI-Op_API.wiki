# Especificação dos Casos de Teste

# UC 15 - Manter Reserva Técnica
## TC 01 - Cadastrar Reserva Técnica com sucesso  
|||
|:-|:-|
|**Descrição**|Este caso verificará se a Reserva Técnica foi cadastrada corretamente.|
|**Pré-Condição**|O técnico deve estar logado no sistema, selecionar a opção Reservas Técnicas, selecionar a opção cadastrar nova Reserva Técnica, e prencher os campos requeridos de forma válida.|
|**Pós-Condição**|A Reserva Técnica cadastrada deve ser mostrada na lista de Reservas Técnicas cadastradas.|
|**Dados Necessários**|Comprimento, Infraestrutura, Latitude, Longitude|
|||
## TC 02 -Falha ao cadastrar Reserva Técnica
|||
|:-|:-|
|**Descrição**|Este caso verificará se não foi possível cadastrar Reserva Técnica.|
|**Pré-Condição**|O técnico deve estar logado no sistema, selecionar a opção Reservas Técnicas, selecionar a opção cadastrar nova Reserva Técnica, e prencher os campos requeridos de forma inválida.|
|**Pós-Condição**|O sistema indicará o(s) campo(s) inválido(s), mantendo o técnico na tela de cadastro de Reserva Técnica.|
|**Dados Necessários**|Comprimento, Infraestrutura, Latitude, Longitude|
|||
## TC 03 - Editar Reserva Técnica com sucesso  
|||
|:-|:-|
|**Descrição**|Este caso verificará se a Reserva Técnica foi editada corretamente.|
|**Pré-Condição**|O técnico deve estar logado no sistema, selecionar a opção Reservas Técnicas, selecionar a opção editar Reserva Técnica, e alterar os campos requeridos de forma válida.|
|**Pós-Condição**|A Reserva Técnica editada deve ser mostrada na lista de Reservas Técnicas cadastradas com os novos dados atualizados.|
|**Dados Necessários**|Comprimento, Infraestrutura, Latitude, Longitude|
|||
## TC 04 -Falha ao editar Reserva Técnica
|||
|:-|:-|
|**Descrição**|Este caso verificará se não foi possível editar Reserva Técnica.|
|**Pré-Condição**|O técnico deve estar logado no sistema, selecionar a opção Reservas Técnicas, selecionar a opção editar Reserva Técnica, e alterar os campos requeridos de forma válida.|
|**Pós-Condição**|O sistema indicará o(s) campo(s) inválido(s), mantendo o técnico na tela de edição de Reserva Técnica.|
|**Dados Necessários**|Comprimento, Infraestrutura, Latitude, Longitude|
|||
## TC 05 - Excluir Reserva Técnica com sucesso  
|||
|:-|:-|
|**Descrição**|Este caso verificará se a Reserva Técnica foi excluída corretamente.|
|**Pré-Condição**|O técnico deve estar logado no sistema, selecionar a opção Reservas Técnicas, selecionar a opção excluir Reserva Técnica, e confirmar a exclusão.|
|**Pós-Condição**|O sistema informará a exclusão, e a Reserva Técnica excluída, não será exibida na lista de Reservas Técnicas|
|**Dados Necessários**|ID|
|||
## TC 06 -Falha ao excluir Reserva Técnica
|||
|:-|:-|
|**Descrição**|Este caso verificará se não foi possível excluir Reserva Técnica.|
|**Pré-Condição**|O técnico deve estar logado no sistema, selecionar a opção Reservas Técnicas, selecionar a opção excluir Reserva Técnica, e confirmar a exclusão.|
|**Pós-Condição**|O sistema informará a falha ao exluir, e a Reserva Técnica, será exibida na lista de Reservas Técnicas|
|**Dados Necessários**|ID|
|||
