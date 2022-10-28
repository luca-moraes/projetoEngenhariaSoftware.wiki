### Especificação dos Casos de Uso: Vendedor
<sup>Desenvolvido por Karen Moraes</sup>


* ### Especificação e fluxo CSU07: Visualizar todas as vendas
	| Identificação | CSU07       |
	| ------------- | ------------- |
	| Nome          | Visualizar todas as vendas  |
	| Sumário       | O vendedor pode acessar uma aba onde existe a relação de todos os produtos anunciados (vendidos, em processo de venda, cancelados, anunciados, reembolsados), caso queira ver mais detalhes sobre um item específico basta clicar no produto. |  
	| Complexidade  | Baixa	  |
	| Prioridade	| Média	  |
	| Regras de negócio	|	-	|
	| Pré-condição		| Anunciar algum produto |
	| Pós-condição		| Nenhuma pós-condição	|
	| Pontos de inclusão	|	-	|
	| Pontos de extensão	|	-	|
	
	| Ator Vendedor | Sistema 	| 
	|---------------|---------------|
	| 1 - O vendedor consulta em seu perfil todas as vendas realizadas | |
	|  | 2 - Sistema retorna lista de ofertas relacionadas a vendedor. |
	| 3 - Visualiza todas as vendas retornadas pelo sistema e clica em um produto para ver mais detalhes. | |
	| | 4- Sistema retorna detalhes da oferta.|
	| 5 - Visualiza detalhes sobre o produto tais como se ainda está ativa, valor, descrição, se possui avaliação e localização atual. | |

* ### Especificação e fluxo CSU04: Postar oferta
	| Identificação | CSU04         |
	| ------------- | ------------- |
	| Nome          | Postar oferta  |
	| Sumário       | O vendedor abre um pedido de postagem de produto, preenche as informações do formulário, o pedido será avaliado pela empresa, caso deseje o vendedor pode solicitar uma avaliação prévia, caso se adeque às normas da empresa a avaliação libera a postagem do anúncio. |  
	| Complexidade  | Alta	  |
	| Prioridade	| Alta	  |
	| Regras de negócio	|	-	|
	| Pré-condição		| Nenhuma pré-condição  |
	| Pós-condição		| Nenhuma pós-condição	|
	| Pontos de inclusão	|	-	|
	| Pontos de extensão	|	-	|
	
	| Ator Vendedor | Sistema 	| 
	|---------------|---------------|
	| 1 - O vendedor abre uma nova postagem para um produto, cadastrando os dados e criando uma nova postagem na plataforma. | |
	| | 2 - O sistema visualiza se o produto atende as normas legais, caso positivo posta o novo anúncio na plataforma, caso negativo rejeita o anúncio.  	 |
	| 3 - Caso desejado, o vendedor pode solicitar que um especialista avalie o seu produto antes que seja vendido. |  |
	| 4 - O vendedor envia seu produto para avaliação | |
	|  | 5 - A plataforma recebe uma solicitação de avaliação, gerando uma proposta de avaliação que pode ser aceita por algum especialista cadastrado.  |				     
	| | 6 - A plataforma recebe um retorno do especialista e direciona a avaliacao para o vendedor |
	| 7 -  Caso o vendedor aceite a avaliação, se encerra o processo, caso contrário, ele pode voltar a etapa 3.  | |

* ### Especificação e fluxo CSU05: Responder perguntas
	| Identificação | CSU05        |
	| ------------- | ------------- |
	| Nome          | Responder perguntas  |
	| Sumário       | O vendedor pode responder questionamentos dos clientes interessados em comprar algum produto anunciado. |  
	| Complexidade  | Baixa	  |
	| Prioridade	| Média	  |
	| Regras de negócio	|	-	|
	| Pré-condição		| Ter algum produto anunciado e alguma pergunta para ser respondida.  |
	| Pós-condição		| Nenhuma pós-condição	|
	| Pontos de inclusão	|	-	|
	| Pontos de extensão	|	-	|
	
	| Ator Vendedor | Sistema 	| 
	|---------------|---------------|
	| 1 - O vendedor recebe um alerta da plataforma informando que ele tem alguma pergunta sobre um produto anunciado. | |
	| 2 - Abrindo a aba onde está localizada a pergunta, o vendedor pode responder o questionamento do cliente. | |
	|  | 3 - salva a resposta do vendedor, e alerta o cliente de que seu questionamento teve um retorno. |

* ### Especificação e fluxo CSU06: Retirada de saldo
	| Identificação | CSU06       |
	| ------------- | ------------- |
	| Nome          | Retirada de saldo  |
	| Sumário       | Após finalizar a venda, o vendedor tem o direito de transferir seu saldo para alguma conta. |  
	| Complexidade  | Baixa	  |
	| Prioridade	| Baixa	  |
	| Regras de negócio	|	-	|
	| Pré-condição		| Finalizar a venda de algum produto  |
	| Pós-condição		| Nenhuma pós-condição	|
	| Pontos de inclusão	|	-	|
	| Pontos de extensão	|	-	|
	
	| Ator Vendedor | Sistema 	| 
	|---------------|---------------|
	| 1 - O vendedor consulta em seu perfil se existe algum valor disponível para ser sacado da plataforma. | |
	|  | 2 - Consulta em seu banco de dados o valor disponível para saque do vendedor. |
	| 3 - Caso possua saldo, o vendedor solicita uma transferência do valor para uma conta informada. | |
	| | 4 - Processa solicitação de transferencia, e caso o valor seja menor ou igual ao valor disponível para saque, libera a transação |
	| 5 - Recebe valor solicitado na conta informada | |

* ### Especificação e fluxo CSU08: Enviar Produto

* ### Regras de negocio
	|Regras de negócio | Especificação  |
	| ------------- | ------------- |
	|RNO01 | O prazo é de 7 dias uteis  |
	|RNO02 | A avaliação deve ser feita no prazo de 3 dias uteis | 	

<sub>Desenvolvido por Karen Moraes</sub>