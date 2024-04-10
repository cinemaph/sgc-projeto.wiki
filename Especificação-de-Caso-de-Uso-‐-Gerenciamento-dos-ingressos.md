## Especificação de Caso de Uso - Gerenciamento dos ingressos

Descrição:
Este caso de uso descreve o processo do funcionários de venda de ingressos para os clientes, assegurando que apenas ingressos correspondentes à capacidade da sala sejam vendidos e que os clientes tenham acesso apenas a sessões com ingressos ainda não esgotados.

Cenários:

**1. Vender ingresso:**

Ator principal: Funcionário

Ator secundário: Cliente

Pré-condição: Devem haver assentos disponíveis da sessão e o funcionário deve estar autenticado no sistema.

Fluxo Principal:

- Funcionário seleciona a opção venda de ingresso;

- Sistema apresenta as sessões disponíveis;

- Funcionário seleciona a sessão escolhida pelo cliente;

- Sistema apresenta o layout da sala do cinema, indicando os assentos disponíveis e indisponíveis;

- Funcionário seleciona o(s) assento(s) indicando o tipo de ingresso (meia entrada/inteira);

- O funcionário finaliza a venda;

- Sistema processa o pagamento e atualiza a disponibilidade de ingressos para a sessão em caso de pagamento aprovado.

**2. Cancelar ingresso:**

Ator principal: Funcionário

Ator secundário: Cliente

Pré-condição: O funcionário deve estar autenticado no sistema.

Fluxo Principal:

- Funcionário seleciona a opção de cancelar uma venda de ingresso;

- Sistema exibe um registro das vendas recentes para o atendente selecionar;

- Funcionário seleciona a venda a ser cancelada;

- Sistema confirma o cancelamento da venda e atualiza a disponibilidade de ingressos da sessão;