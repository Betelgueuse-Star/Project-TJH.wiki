[Youtube](https://youtu.be/y7NkcdCneCQ)

Ele é quem gerencia os pedidos. No momento, escolhe aleatoriamente pedidos do array AvailableOrders, que contém OrderDataSO, evitando adicionar um pedido que já esteja ativo. Cada pedido ativo possui seu próprio progresso de entrega, armazenando quais itens já foram entregues e suas respectivas quantidades.

O OrderManager também controla qual pedido está ativo através do ActiveOrderIndex. O método SwitchActiveOrder troca para o próximo pedido ativo e, caso chegue ao último, volta para o primeiro, criando um loop entre os pedidos. Os pedidos não mudam de posição na lista, apenas o pedido ativo é alterado.

Delivery Area, ao colidir com um objeto que possui a interface IDeliverable, chama o método TryDelivery de OrderManager. TryDelivery verifica se esse objeto pertence ao pedido ativo e se a quantidade daquele item ainda não foi completada. Caso esteja correto, adiciona uma unidade à quantidade entregue e destrói o objeto entregue.

Quando todos os requisitos do pedido ativo são completados, o pedido é concluído, o jogador recebe a recompensa em dinheiro e o pedido é removido da lista de pedidos ativos. O próximo pedido é então definido de acordo com o índice ativo, mantendo a lista sem pedidos duplicados.

OrderDataSO

ScriptableObject que possui um array de OrderRequirement, que define o ItemTypeSO (data do item) e a quantidade necessária. No Inspector, é facilmente configurável para adicionar quantos requisitos forem necessários na lista, permitindo que um pedido peça vários tipos de itens e quantidades diferentes. Também possui um pequeno aviso caso seja colocado um ItemTypeSO que não contenha a interface IDeliverable.

TerminalOrderUI

Responsável por atualizar o visual dos pedidos no terminal. Toda vez que ele é desativado ou ativado, por conta do TerminalNavigationController, ele atualiza suas informações. Ele também é atualizado através dos eventos do OrderManager quando um pedido é criado, alterado ou quando o progresso de entrega é atualizado.

No método Refresh, ele limpa os pedidos exibidos anteriormente e cria um OrderPrefab para cada pedido ativo. Cada OrderPrefab possui um OrderUI, que contém diretamente as referências para o ActiveIndicator, RewardText e RequirementsContainer.

O ActiveIndicator é ativado apenas no pedido que corresponde ao ActiveOrderIndex, mostrando visualmente qual pedido está ativo. Os pedidos permanecem sempre na mesma posição, sendo alterado apenas qual deles está marcado como ativo.

Dentro de cada OrderPrefab, o TerminalOrderUI cria os OrderRequirementPrefab de acordo com a quantidade de OrderRequirement existentes no pedido. Cada OrderRequirementPrefab possui dois textos, um para o nome do item e outro para a quantidade entregue e necessária. No Inspector, o container que armazena os OrderRequirementPrefabs possui um componente que alinha os elementos para que eles não fiquem um em cima do outro.