### Especificação dos Casos de Uso: Especialista
<sup>Desenvolvido por Vitor Augusto</sup>


* ### Especificação e fluxo CSU08: Aceitar proposta
	| Identificação | CSU08         |
	| ------------- | ------------- |
	| Nome          | Aceitar proposta  |
	| Sumário       | O especialista recebe uma proposta para avaliar algum produto, podendo aceitar ou não. |  
	| Complexidade  | Média	  |
	| Prioridade	| Alta		|
	| Regras de negócio	|	-	|
	| Pré-condição		| Um produto estar na etapa de avaliação. |
	| Pós-condição		| Nenhuma pós-condição	|
	| Pontos de inclusão	|	-	|
	| Pontos de extensão	|	-	|
	
	| Ator Especialista | Sistema 	| 
	|---------------|---------------|
	| 1 - Após visualizar na plataforma alguma avaliação que lhe interessa, o especialista aceita uma proposta de avaliação | |
	| | 2 - Envia uma notificação ao vendedor e ao cliente (caso o produto ja tenha sido comprado) informando que o produto entrou em processo de avaliação. |

* ### Especificação e fluxo CSU09: Avaliar produto
	| Identificação | CSU09         |
	| ------------- | ------------- |
	| Nome          | Avaliar produto  |
	| Sumário       | O especialista realiza uma avaliação para validar as especificações técnicas do produto. Depois de concluir, envia de volta o produto e responde a avaliação na plataforma |  
	| Complexidade  | Alta          |
	| Prioridade	| Alta		|
	| Regras de negócio	| RN02	|
	| Pré-condição		| Aceitar a proposta e receber o produto. |
	| Pós-condição		| Nenhuma pós-condição	|
	| Pontos de inclusão	|	-	|
	| Pontos de extensão	|	-	|


	| Ator Especialista | Sistema 	| 
	|---------------|---------------|
	| 1 - Recebe a entrega do produto | |
	| 2 - Avalia tecnicamente o produto | |
	| 3 - Na plataforma, descreve a avaliação do produto dentro da solicitação de avaliação | |
	| | 4 - Adiciona a avaliação realizada ao anúncio do produto |
	| | 5 - Libera o pagamento pela avaliação ao especialista |
	| 6 - Recebe notificação da plataforma informando que recebeu a remuneração pela avaliação | |
	| 7 - Retorna produto ao solicitante | |

* ### Especificação e fluxo CSU010: Retirar saldo
	| Identificação | CSU10         |
	| ------------- | ------------- |
	| Nome          | Retirar saldo  |
	| Sumário       | Após o término de uma avaliação, quando for confirmado o retorno da peça para o comprador, a plataforma libera o valor pago pela avaliação e o especialista pode solicitar a retirada do valor para sua conta pessoal. |  
	| Complexidade  | Alta          |
	| Prioridade	| Alta		|
	| Regras de negócio	| 	-	|
	| Pré-condição		| Ter realizado alguma avaliação |
	| Pós-condição		| Nenhuma pós-condição	|
	| Pontos de inclusão	|	-	|
	| Pontos de extensão	|	-	|

	| Ator Especialista | Sistema 	| 
	|---------------|---------------|
	| 1 - Consulta na plataforma se existe algum saldo disponivel para saque. | |
	| | 2 - consulta no banco de dados se determinado vendedor possui valor disponível para saque. |
	| 3 - Visualiza valor disponível para saque | |
	| 4 - Solicita saque de determinado valor, igual ou abaixo do valor disponível para saque, para uma conta informada. | |
	| | 5 - Processa solicitação de saque, e caso o valor seja menor ou igual ao valor disponivel para saque, libera a transação|
	| 6 - Recebe valor solicitado | |

* ### Regras de negocio
REGRAS DE NEGOCIO:
	|Regras de negócio | Especificacao  |
	| ------------- | ------------- |
	|RN01 | O prazo é de 7 dias uteis  |
	|RNO02 | A avaliacao deve ser feita no prazo de 3 dias uteis | 	


<sub>Desenvolvido por Vitor Augusto</sub>