### Especificação dos Casos de Uso: Comprador
<sup>Desenvolvido por Lucas Moraes</sup>


* ### Especificação e fluxo CSU01: Comprar item
	| Identificação | CSU01         |
	| ------------- | ------------- |
	| Nome          | Comprar item  |
	| Sumário       | O comprador busca um produto, caso a descrição não seja suficiente, ele pode fazer uma pergunta para o vendedor, pode solicitar um avaliador para o produto, caso deseje continuar, preenche informações de endereço e de pagamento, após confirmar a compra, o produto será enviado até o comprador |  
	| Complexidade  | Alta	  |
	| Prioridade	| Alta		|
	| Regras de negócio	|	-	|
	| Pré-condição		| Ele só precisa ter um cadastro |
	| Pós-condição		| Nenhuma pós-condição	|
	| Pontos de inclusão	|	-	|
	| Pontos de extensão	|	-	|
	
	| Ator Comprador | Sistema 	| 
	|---------------|---------------|
	| 1 - O comprador busca um produto na plataforma | 					     	 |
	| 						 | 2 - O sistema retorna a lista de produtos 	 |
	| 1 - O comprador busca um produto na plataforma | 					     	 |
	| 3 - O comprador seleciona um produto           | 					     	 |
	| 					         | 4 - O sistema mostra os detalhes do produto   |				     
	| 5 - O comprador escolhe um produto             | 					    	 |
	| 6 - O comprador preenche as informações de pagamento e de endereço para entrega | 	         |
	|                                                | 7 - O sistema confirma o pagamento e notifica o ator vendedor para realizar o envio do produto |
	| 8 - O comprador após receber o produto confirma a entrega na plataforma | |
	| 9 - Atribui uma nota de avaliação para os atores vendedor e especialista | |
	| 10 - A plataforma encerra a compra com sucesso  |  |	


* ### Especificação e fluxo CSU02: Visualizar histórico
	| Identificação | CSU02		|
	| ------------- | ------------- | 
	| Nome          | Visualizar histórico  |
	| Sumário       | O comprador entra na plataforma em uma aba específica que lista todas as suas atividades de compra, caso ele não tenha comprado nada ainda, não haverá informação |  
	| Complexidade  | Baixa	  |
	| Prioridade	| Média		|
	| Regras de negócio	|	-	|
	| Pré-condição		| Nenhuma pré-condição |
	| Pós-condição		| Nenhuma pós-condição	|
	| Pontos de inclusão	|	-	|
	| Pontos de extensão	|	-	|


	| Ator Comprador | Sistema 	| 
	|---------------|---------------|
	| 1 - O comprador consulta na plataforma seu histórico de compras | 					     	 |
	| 						 | 2 - Consulta no banco de dados todas as compras realizadas pelo cliente	 |
	| 3 - O comprador visualiza as compras realizadas (realizadas, reembolsadas, canceladas). | 	

* ### Especificação e fluxo CSU03: Realizar reembolso
	| Identificação | CSU03   	|
	| ------------- | ------------- | 
	| Nome          | Realizar reembolso  |
	| Sumário       | O comprador no caso de um cancelamento da compra ou deseje devolver o produto por algum motivo, solicita um reembolso, a empresa avalia o pedido em até 2 úteis, caso o pedido seja aceito, o produto é devolvido para o vendedor, o comprador recebe o estorno do valor em até 5 dias úteis. |  
	| Complexidade  | Alta  |
	| Prioridade	| Alta		|
	| Regras de negócio	| RN01	|
	| Pré-condição		| Ele precisa ter realizado um pagamento comprovado |
	| Pós-condição		| Nenhuma pós-condição|
	| Pontos de inclusão	|	-	|
	| Pontos de extensão	|	-	|

	| Ator Comprador | Sistema 	| 
	|---------------|---------------|
	| 1 - Entrando na plataforma, ele realiza uma solicitação de reembolso. | |
	| 						 | 2 - O sistema recebe a solicitação.	 |
	|  | 3 - Após avaliação do reembolso, o sistema envia uma notificação ao cliente e ao vendedor informando a resposta da solicitação. 					     	 |
	|  | 4 - O sistema processa a transação de reembolso. |
	| 5 -  Recebe retorno sobre a solicitação. |  |				     
	| 6 - Caso retorno seja positivo, recebe reembolso do valor do produto comprado. |  |

* ### Regras de negocio
	|Regras de negócio | Especificação  |
	| ------------- | ------------- |
	|RNO01 | O prazo é de 7 dias uteis  |
	|RNO02 | A avaliação deve ser feita no prazo de 3 dias uteis | 	

<sub>Desenvolvido por Lucas Moraes</sub>