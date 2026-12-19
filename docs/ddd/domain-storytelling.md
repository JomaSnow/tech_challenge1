# Domain Storytelling do fluxo de criação da Ordem de Serviço (OS)

### Elementos:

- Atores: Cliente, Gerente, Técnico, Sistema
- Objetos de trabalho: Cliente, Veículo, Ordem de Serviço, Técnico, Serviço, Material, Orçamento
- Estados da OS: Recebida, Em diagnóstico, Aguardando aprovação, Aprovada, Em execução, Finalizada, Entregue e Cancelada

### Ações

Gerente consulta o cadastro do Cliente e o cadastro do Veículo.

Se o Cliente ainda não estiver cadastrado, Gerente cadastra um novo Cliente no Sistema. O Sistema valida o CPF/CNPJ antes de concluir o cadastro.

Se o Veículo ainda não estiver cadastrado, Gerente cadastra um novo Veículo no Sistema. O Sistema valida a placa antes de concluir o cadastro.

Gerente cria uma nova Ordem de Serviço e vincula o Cliente e o Veículo a ela. O Sistema registra a OS com o status `Recebida`.

Gerente consulta a lista de Técnicos e verifica quantas OS não concluídas cada Técnico possui. Gerente vincula um Técnico à OS.

Técnico consulta a lista de OS vinculadas a ele e inicia o diagnóstico do veículo. O Sistema altera o status da OS para `Em diagnóstico`.

Durante o diagnóstico, Técnico consulta a lista de Serviços e Materiais cadastrados. Técnico inclui na OS os Serviços e Materiais que julgar necessários.

Para cada Material incluído, o Sistema verifica a disponibilidade. Se houver quantidade suficiente, o Sistema reserva o Material para a OS. Se não houver quantidade suficiente, o Sistema não permite a inclusão e informa o motivo.

Quando o Técnico conclui o diagnóstico, ele envia a OS para aprovação do Cliente. O Sistema gera o Orçamento com base nos Serviços e Materiais incluídos, registra os itens do orçamento e altera o status da OS para `Aguardando aprovação`.

Cliente consulta o Orçamento, os Serviços e os Materiais incluídos na OS e decide se aprova ou rejeita.

Se o Cliente aprova, o Sistema altera o status da OS para `Aprovada`. Nesse estado, o Técnico pode identificar que a OS está liberada para execução e pode puxá-la para o seu trabalho.

Técnico inicia a execução dos Serviços da OS. O Sistema altera o status da OS para `Em execução`.

Cada Serviço vinculado à OS possui seu próprio status de execução: `Pendente`, `Iniciado` ou `Concluído`.

Quando o Técnico inicia um Serviço, o Sistema registra a data e hora de início e altera o status daquele Serviço para `Iniciado`.

Quando o Técnico conclui um Serviço, o Sistema registra a data e hora de conclusão, calcula o tempo decorrido, altera o status daquele Serviço para `Concluído` e baixa do estoque os Materiais reservados e utilizados naquele Serviço.

Ao concluir o último Serviço da OS, o Sistema altera o status da OS para `Finalizada`.

Gerente recebe o pagamento do Cliente pelo valor do Orçamento e entrega o veículo. O Sistema altera o status da OS para `Entregue`.

#### Fluxo opcional: necessidade de peças ou insumos durante a execução

Durante a execução, Técnico identifica que a OS necessita de novos Serviços ou Materiais.

Técnico solicita a reabertura do diagnóstico. O Sistema altera o status da OS de `Em execução` para `Em diagnóstico` e impede a continuidade da execução até que a alteração seja analisada.

Técnico consulta os Serviços e Materiais já vinculados à OS e a lista completa de Serviços e Materiais cadastrados. Técnico pode incluir ou remover Serviços e Materiais.

Para os novos Materiais, o Sistema verifica a disponibilidade e cria novas reservas. Para os Materiais removidos, o Sistema libera as reservas que ainda não foram utilizadas.

Quando o Técnico encerra o novo diagnóstico, o Sistema gera um Orçamento revisado e altera o status da OS para `Aguardando aprovação`.

Cliente consulta o Orçamento revisado e decide se aprova ou rejeita.

Se o Cliente aprova o Orçamento revisado, o Sistema altera o status da OS para `Aprovada`. Técnico retoma a execução e o Sistema altera o status da OS para `Em execução`.

Se o Cliente rejeita o Orçamento revisado, o Sistema libera as reservas dos Materiais que foram incluídos apenas nessa revisão e mantém a OS no estado anterior à reabertura do diagnóstico. Nesse caso, a OS retorna para `Em execução` e o Técnico continua somente com os Serviços e Materiais anteriormente aprovados.

#### Fluxo opcional: rejeição do Orçamento inicial

Se o Cliente rejeita o Orçamento inicial, o Sistema libera todas as reservas de Materiais da OS e altera o status da OS para `Cancelada`.

Uma OS cancelada não segue para execução, finalização ou entrega.

#### Pontos de atenção para o Event Storming

- CPF/CNPJ inválido: o cadastro do Cliente não deve ser concluído.
- Placa inválida: o cadastro do Veículo não deve ser concluído.
- Estoque insuficiente: o Material não deve ser incluído nem reservado.
- Orçamento rejeitado: as reservas devem ser liberadas.
- Orçamento revisado rejeitado: a OS deve voltar ao estado anterior, sem cancelar toda a execução.
- Alteração de status fora da sequência permitida: o Sistema deve impedir a transição.
- Dados obrigatórios ausentes: o Sistema deve impedir a criação da OS, do Orçamento ou da vinculação do Técnico.

# Domain Storytelling do acompanhamento da Ordem de Serviço (OS)

### Elementos:

- Atores: Cliente, Técnico, Gerente, Sistema
- Objetos de trabalho: Ordem de Serviço, Orçamento, Serviço, Material, Status

### Ações

Cliente consulta a lista de Ordens de Serviço vinculadas a ele por meio da API.

O Sistema apresenta, para cada OS, o status atual, a data de criação e um resumo do andamento.

Cliente seleciona uma OS e consulta os detalhes. O Sistema apresenta o status atual, os Serviços, os Materiais, o Orçamento e o progresso dos Serviços.

Quando a OS está com o status `Aguardando aprovação`, Cliente consulta o Orçamento, os Serviços e os Materiais incluídos.

Cliente aprova o Orçamento. O Sistema altera o status da OS para `Aprovada`.

Cliente rejeita o Orçamento. Se for o Orçamento inicial, o Sistema libera todas as reservas de Materiais e altera o status da OS para `Cancelada`.

Enquanto a OS está em execução, Cliente pode consultar o progresso dos Serviços e o status atual da OS.

Quando o Técnico identifica a necessidade de novos Serviços ou Materiais, o Sistema altera o status da OS para `Em diagnóstico` e disponibiliza um Orçamento revisado para o Cliente após o novo diagnóstico.

Cliente consulta o Orçamento revisado e decide se aprova ou rejeita.

Se o Cliente aprova o Orçamento revisado, o Sistema altera o status da OS para `Aprovada`; depois, o Técnico retoma a execução e o Sistema altera o status para `Em execução`.

Se o Cliente rejeita o Orçamento revisado, o Sistema libera as reservas dos novos Materiais e mantém a OS em `Em execução`, seguindo somente com os Serviços e Materiais anteriormente aprovados.

Quando todos os Serviços forem concluídos, o Sistema altera o status da OS para `Finalizada`.

Após o pagamento e a entrega do veículo, Gerente altera o status da OS para `Entregue`.

#### Pontos de atenção para o Event Storming

- A consulta deve apresentar apenas OS vinculadas ao Cliente autenticado.
- A aprovação ou rejeição deve ser registrada apenas para uma OS que esteja em `Aguardando aprovação`.
- O Cliente não deve alterar diretamente os Serviços, Materiais ou status da OS.
- A alteração de status deve ser feita pelo Sistema a partir das ações realizadas por Técnico, Gerente ou Cliente.

# Domain Storytelling da gestão de Serviços e Materiais

### Elementos:

- Atores: Gerente, Sistema
- Objetos de trabalho: Serviço, Material, Estoque, Ordem de Serviço

### Ações

Gerente consulta a lista de Materiais cadastrados.

Gerente cria um novo Material informando seu tipo, custo, quantidade disponível e unidade de medida.

Gerente consulta os detalhes de um Material e atualiza suas informações, incluindo a quantidade disponível. Quando o Material não for mais utilizado, Gerente pode desativá-lo.

Gerente consulta a lista de Serviços cadastrados.

Gerente cria um novo Serviço informando seu nome, valor da mão de obra e tempo estimado de conclusão.

Gerente consulta os detalhes de um Serviço e atualiza suas informações. Quando o Serviço não for mais utilizado, Gerente pode desativá-lo.

Quando um Técnico inclui um Material em uma OS, o Sistema verifica se há quantidade disponível suficiente.

O Sistema considera a quantidade disponível como a quantidade atual menos as reservas já feitas para outras OS.

Se houver disponibilidade, o Sistema reserva a quantidade solicitada para a OS. A quantidade física disponível não é reduzida nesse momento.

Quando o Técnico conclui um Serviço da OS, o Sistema baixa do estoque os Materiais reservados e utilizados naquele Serviço.

Quando uma OS é cancelada ou quando um Orçamento é rejeitado, o Sistema libera as reservas dos Materiais daquela OS.

Quando um Orçamento é revisado, o Sistema libera as reservas dos Materiais que foram removidos pela nova versão do Orçamento.

Gerente consulta a lista de Serviços com o tempo médio de execução calculado a partir dos Serviços concluídos.

O tempo médio considera a diferença entre o início e a conclusão de cada Serviço realizado na OS.

#### Pontos de atenção para o Event Storming

- A quantidade disponível deve ser calculada considerando reservas existentes.
- A reserva deve ser liberada ao rejeitar o Orçamento ou ao remover o Material em uma revisão.
- A baixa do estoque deve ocorrer apenas ao concluir a execução do Serviço que utilizou o Material.
- Ajustes manuales de estoque feitos pelo Gerente devem atualizar a quantidade disponível.
- O histórico detalhado de movimentações de estoque não é necessário para este MVP.
