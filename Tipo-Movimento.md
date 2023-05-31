EMISSAO_PROPRIA - Define o Campo Movimento.EMISSAO_PROPRIA

TP_SERIE - Define a possibilidade de edição do campo Movimento.ID_SERIE
> 0. Bloqueia
> 1. Permite

TP_NUMERACAO_GERADA - Define a possibilidade de edição do campo Movimento.NUMERO_DOCUMENTO
> 0. Bloqueia
> 1. Permite

TP_SEQUENCIA - Define o modo de preenchimento do campo Movimento.NUMERO_DOCUMENTO
> 0. Automático: Gera automaticamente o número baseado na tabela ID_GERAL ao salvar o movimento.
> 1. Manual: Definido pelo Usuário.

TP_JUSTIFICATIVA - Define a regra de Justificativa ao excluir o movimento, 
> 1. Solicita um texto livre como justificativa da exclusão
> 2. Solicita escolher um motivo pré-definido da tabela MOTIVOS_CANCELAMENTO (Where TP_CUPOM_ITEM in (0,1))

NAO_EDITAR - Define o que é **BLOQUEADO** para edição após o movimento ser salvo
> 0. Nada é bloqueado
> 1. Tudo
> 2. Produtos
> 3. Pessoas
> 4. Produtos + Pessoas

TP_NAO_EDITAR_TIPOMOV - Define a possibilidade de edição do tipo de movimento.
> 0. Permite
> 1. Bloqueia

FINALIZAR_AOSALVAR - Define a finalização automática do Movimento após Salvar
> 1. Dispara o Método Finalizar automaticamente após salvar

NAO_FINALIZAR - Define a possibilidade de Finalizar o Movimento.
> 0. Permite
> 1. Bloqueia

NAO_PERM_CONSUMIDOR_P - Define a possibilidade de Salvar o Movimento **COM** Consumidor Padrão
> 0. Permite
> 1. Bloqueia

NAO_PERM_SEMCPF_CNPJ - Define a possibilidade de Salvar o Movimento com uma pessoa **SEM** CPF/NAO_PERM_SEMCPF_CNPJ
> 0. Permite
> 1. Bloqueia

NAO_PERM_PES_COM_IE - Define a possibilidade de Salvar o Movimento com Pessoa **COM** IE
> 0. Permite
> 1. Bloqueia

NAO_PERM_PES_DIF_UF - Define a possibilidade de Salvar o Movimento com Pessoa **COM** a UF diferente a UF da Empresa do Movimento
> 0. Permite
> 1. Bloqueia

ID_EMPRESA_ORIG_PDR - Define o campo Movimento.ID_EMPRESA ao Definir o Tipo de Movimento

TP_EMPRESA_ORIG_DET - Define a visibilidade/disponibilidade do campo Movimento.ID_EMPRESA
> 0. Mostra
> 1. Edita
> 2. Invisível

TP_EMPRESA_DEST - Define o tipo do destinatário do movimento
> 0. Empresa
> 1. Pessoa

ID_EMPRESA_DEST_PDR - Define o campo Movimento.ID_EMPRESA_DEST ao Definir o tipo de movimento

TP_EMPRESA_DEST_DET - Define a visibilidade/disponibilidade do campo Movimento.ID_EMPRESA_DEST
> 0. Mostra
> 1. Edita
> 2. Invisível

ID_PESSOA_PDR - Define o campo Movimento.ID_PESSOA ao Definir o tipo de movimento

TP_PESSOA_DET - Define a visibilidade/disponibilidade do campo Movimento.ID_PESSOA
> 0. Mostra
> 1. Edita
> 2. Invisível

EMPRESA_XEMPRESA - Define regra de validação se TP_EMPRESA_DEST = 0
> 0. Empresa Destino deve ser Igual à Empresa Origem
> 1. Empresa Destino deve ser Diferente da Empresa Origem

TP_DT_EMISSAO - Define a visibilidade/disponibilidade do campo Movimento.DT_EMISSAO
> 0. Mostra
> 1. Edita
> 2. Invisível

TP_DT_EMI_EXCEDE_HOJE - Define a possibilidade do campo Movimento.DT_EMISSAO ser superior à Data Atual (Validação acontece ao editar)
> 0. Bloqueia
> 1. Permite

TP_DT_ES - Define a visibilidade/disponibilidade do campo Movimento.DT_ES
> 0. Mostra
> 1. Edita
> 2. Invisível

DT_ES_LEGENDA - Define o label/caption do campo Movimento.DT_ES

TP_DT_ES_PDR - Define a origem da data do campo Movimento.DT_ES ao iniciar o Movimento.
> 1. Emissão
> 2. Sistema

DATA1_DIAS - Acrescenta dias ao campo Movimento.DT_ES após o mesmo ser inicializado com a data padrão
 
TP_DT_ES_EXCEDE_HOJE - Define a possibilidade do campo Movimento.DT_ES ser superior à Data Atual (Validação acontece ao editar)
> 0. Bloqueia
> 1. Permite 

TP_DT_OPC1 - Define a visibilidade/disponibilidade do campo Movimento.DT_OPC1
> 0. Mostra
> 1. Edita
> 2. Invisível

DT_OPC1_LEGENDA - Define o label/caption do campo Movimento.DT_OPC1

TP_DT_OPC1_PDR - Define a origem da data do campo Movimento.DT_OPC1 ao iniciar o Movimento.
> 1. Emissão
> 2. Sistema

DATA2_DIAS - Acrescenta dias ao campo Movimento.DT_OPC1 após o mesmo ser inicializado com a data padrão
 
VALIDAR_DIAS_OP1 - Define a possibilidade de finalizar o movimento se o campo Movimento.DT_OPC1 for maior que a data atual
> 0. Permite
> 1. Bloqueia

TP_DT_OPC2 - Define a visibilidade/disponibilidade do campo Movimento.DT_OPC2
> 0. Mostra
> 1. Edita
> 2. Invisível

DT_OPC2_LEGENDA - Define o label/caption do campo Movimento.DT_OPC2

TP_DT_OPC2_PDR - Define a origem da data do campo Movimento.DT_OPC2 ao iniciar o Movimento.
> 1. Emissão
> 2. Sistema

DATA3_DIAS - Acrescenta dias ao campo Movimento.DT_OPC2 após o mesmo ser inicializado com a data padrão 
 
VALIDAR_DIAS_OP2 - Define a possibilidade de finalizar o movimento se o campo Movimento.DT_OPC2 for maior que a data atual
> 0. Permite
> 1. Bloqueia

LG_FUNC1 - Define o label/caption do campo Movimento.ID_FUNCIONARIO_1

TP_PESSOA1 - Define o Tipo Pessoa que poderá ser atribuído ao campo Movimento.ID_FUNCIONARIO_1
> -1. Todos
> 0. Cliente
> 1. Fornecedor
> 2. Fabricante
> 3. Funcionário
> 4. Transportadora
> 5. Contador

ID_FUNC1_PDR - Define o valor padrão do campo Movimento.ID_FUNCIONARIO_1 ao Definir o Tipo de Movimento

TP_FUNC1_DET - Define a visibilidade/disponibilidade do campo Movimento.ID_FUNCIONARIO_1
> 0. Mostra
> 1. Edita (Obrigatório)
> 2. Invisível
> 3. Livre (Editável, mas não obrigatório)

USUARIO_EMPESSOAS1 - Atribui o Vendedor vinculado ao Usuário do movimento ao campo Movimento.ID_FUNCIONARIO_1 (sobrepõe valor prévio)

TP_VENDEDOR_MEMORIZAR - 
> 1. Se TP_FUNC1_DET <> 2 AND ID_FUNC1_PDR não definido AND USUARIO_EMPESSOAS1 não definido, Aplicação deve ao salvar o movimento, armazenar o Movimento.ID_FUNCIONARIO_1 em uma Configuração Geral do Tipo **Usuário** para que seja recuperado na próxima vez que o movimento seja inicializado com o mesmo Tipo de Movimento

PEDIR_PESSOA1_SALVAR -
> 1. Na validação para Salvar, a Aplicação deve validar: SE TP_FUNC1_DET in (1, 3) AND Movimento.ID_FUNCIONARIO_1 = 0 ENTÃO deve abrir automaticamente a consulta para localizar a pessoa.

TP_VENDEDOR_COMSENHA - 
> 1. Ao definir manualmente Movimento.ID_FUNCIONARIO_1, a Aplicação deve validar: SE TP_PESSOA1 = 3 ENTÃO solicitar senha e validar com a senha do funcionário selecionado. SE a senha for válida ENTÃO atribuir valor ao Movimento.ID_FUNCIONARIO_1

LG_FUNC2 - Define o label/caption do campo Movimento.ID_FUNCIONARIO_2

TP_PESSOA2 - Define o Tipo Pessoa que poderá ser atribuído ao campo Movimento.ID_FUNCIONARIO_2
> 0. Todos
> 1. Cliente
> 2. Fornecedor
> 3. Fabricante
> 4. Funcionário
> 5. Transportadora
> 6. Contador

ID_FUNC2_PDR - Define o valor padrão do campo Movimento.ID_FUNCIONARIO_2 ao Definir o Tipo de Movimento

TP_FUNC2_DET - Define a visibilidade/disponibilidade do campo Movimento.ID_FUNCIONARIO_2
> 0. Mostra
> 1. Edita (Obrigatório)
> 2. Invisível
> 3. Livre (Editável, mas não obrigatório)

LG_FUNC3 - Define o label/caption do campo Movimento.ID_FUNCIONARIO_3

TP_PESSOA3 - Define o Tipo Pessoa que poderá ser atribuído ao campo Movimento.ID_FUNCIONARIO_3
> 0. Todos
> 1. Cliente
> 2. Fornecedor
> 3. Fabricante
> 4. Funcionário
> 5. Transportadora
> 6. Contador

ID_FUNC3_PDR - Define o valor padrão do campo Movimento.ID_FUNCIONARIO_3 ao Definir o Tipo de Movimento

TP_FUNC3_DET - Define a visibilidade/disponibilidade do campo Movimento.ID_FUNCIONARIO_3
> 0. Mostra
> 1. Edita (Obrigatório)
> 2. Invisível
> 3. Livre (Editável, mas não obrigatório)

TP_VL_PROD_DESCONTO - Define a disponibilidade dos campos Movimento.VL_PROD_DESCONTO e Movimento.PC_PROD_DESCONTO
> 0. Ambos Desabilitados
> 1. Ambos Habilitados
> 2. Apenas Valor Habilitado
> 3. Apenas % Habilitado

TP_VL_PROD_ACRESCIMO - Define a disponibilidade dos campos Movimento.VL_PROD_ACRESCIMO e Movimento.PC_PROD_ACRESCIMO
> 0. Ambos Desabilitados
> 1. Ambos Habilitados
> 2. Apenas Valor Habilitado
> 3. Apenas % Habilitado

TP_VL_PROD_SEGURO - Define a disponibilidade dos campos Movimento.VL_PROD_SEGURO e Movimento.PC_PROD_SEGURO
> 0. Ambos Desabilitados
> 1. Ambos Habilitados
> 2. Apenas Valor Habilitado
> 3. Apenas % Habilitado

TP_VL_PROD_FRETE - Define o valor padrão para o campo Movimento.PAGAMENTO_FRETE
> -1.
> 0. Emitente
> 1. Destinatário
> 2. Terceiros
> 4. Próprio Emit.
> 5. Próprio Dest.
> 3. Sem frete

TP_FRETE_VIS - Define a visibilidade/disponibilidade do campo Movimento.PAGAMENTO_FRETE
> 0. Mostra
> 1. Edita
> 2. Invisível

TP_VEICULO_TRANSP_VIS  - Define a visibilidade/disponibilidade do campo Movimento.PAGAMENTO_FRETE
> 0. Edita
> 1. Invisível

TP_FRETE_FORA_MOV - Define a regra para levar em consideração o campo Movimento.VL_FRETE para a geração do financeiro do movimento (caso haja).
> 0. Soma
> 1. Ignora

VALIDAR_VOLUME_FRETE - Define regra de validação ao finalizar movimento
> 1. SE Movimento.PAGAMENTO_FRETE in (0, 1, 2, 4, 5) ENTÃO 
>    - OBRIGA informar MOVIMENTOS_TRANSP_VOL
>    - ALERTA possíveis itens com o campo Produto.VL_PESO_BRUTO = 0

TP_FRETE_OPCOES - Define valores automáticos para o campo Movimento.VL_FRETE
> 0. Valor Percentual sobre Movimento.VL_TOTAL_PROD
> 1. Valor multiplicado pela soma do campo Produto.VL_PESO_BRUTO dos Itens do Movimento
> 2. Valor Fixo (Sem validações do movimento)
> 3. Valor Fixo (Só aplicado se o Movimento não atingir um valor mínimo)

VL_FRETE_MENOR_QUE - SE TP_FRETE_OPCOES = 3 ENTÃO Usa o valor como parametro da validação de Valor Mínimo

VL_FRETE_OPCAO - Usa o campo como para parametro de valor para cálculo do frente automático. 
> SE TP_FRETE_OPCOES = 0 ENTÃO Usa o campo como PERCENTUAL; SENÃO usa como VALOR absoluto.

TP_USAR_PRE_CARGA - Define se o movimento pode ser adicionado à lista de de Movimentos à serem enviados para carga (Movimento.STATUS_PRE_CARGA)
> 0. Bloqueado
> 1. Permitido

TP_PERMITIR_CARGA - Define se o movimento pode ser enviados para carga
> 0. Bloqueado
> 1. Permitido

TP_CARGA_SO_CONFERIDO - Define a obrigatoriedade do campo Movimento.STATUS_CONFERENCIA_ITENS = 2
> 0. Não Obriga
> 1. Obriga

ESPECIE_TRANSP - Define valor padrão ao campo MOVIMENTOS_TRANSP_VOL.ESPECIE_TRANSP ao inserir um novo registro

TP_VL_SERV_DESCONTO - Define a disponibilidade dos campos Movimento.VL_SERV_DESCONTO e Movimento.VL_SERV_DESCONTO
> 0. Ambos Desabilitados
> 1. Ambos Habilitados
> 2. Apenas Valor Habilitado
> 3. Apenas % Habilitado

TP_VL_SERV_ACRESCIMO - Define a disponibilidade dos campos Movimento.VL_SERV_ACRESCIMO e Movimento.VL_SERV_ACRESCIMO
> 0. Ambos Desabilitados
> 1. Ambos Habilitados
> 2. Apenas Valor Habilitado
> 3. Apenas % Habilitado

TP_ATUALIZAR_CUSTO - Define a visibilidade dos campos Movimento.PC_PROD_CUSTO_DESC, Movimento.VL_PROD_CUSTO_DESC, Movimento.PC_PROD_CUSTO_ACRE, Movimento.VL_PROD_CUSTO_ACRE, Movimento.VL_PROD_CUSTO_SEG, Movimento.VL_PROD_CUSTO_FRETE, Movimento.TP_CUSTO_SEM_DES
> 0. Oculta
> 1. Exibe

TP_PRECIFICACAO - Define a visibilidade da aba Precificação no Movimento
> 0. Oculta
> 1. Exibe

ATUALIZAR_CUSTO_AUTO - Define o comportamento de atualização automática do custo dos produtos ao Finalizar um Movimento do tipo Compra ou Outros
> 1. Abre o cadastro do produto de cada item do movimento. Quando o usuário Salva o Produto a tela é fechada automaticamente, segue para o próximo item.
> 2. Abre o cadastro do produto de cada item do movimento. A tela deve ser fechada manualmente pelo usuário para seguir para o próximo item.
> 3. Atualiza o custo sem abrir a tela de produtos ou aguardar confirmação do usuário.
> 4. Realiza o procedimento 3, e após concluído, abre o cadastro de cada produto.

TP_SOABACUSTOS_PROD - Define comportamentos de Atualização de Custos.
> 1. Não atualiza os campos de custos da Tabela PRODUTOS, apenas da Tabela PRODUTO_CUSTOS
> 2. Utiliza o estoque apenas da Empresa do Movimento para calcular a Média Ponderada (Qualquer valor diferente de 2, usa o Estoque Geral)

TP_ITEM - Define o tipo de item a ser aceito no Movimento
> 0. Somente Produto
> 1. Somente Serviço
> 2. Ambos

TP_ITEM_BUSCA_PRECO - Define uma Base de Cálculo fixa para ser usada no campo MovItem.VL_UNITARIO do Item
> Se algum valor for informado, ID_TABELA_PRECO não pode ser atribuído

TP_ITEM_PROD_DET - Define a visibilidade/disponibilidade do campo MovItem.VL_UNITARIO se MovItem.TIPO = 0
> 0. Mostra
> 1. Edita
> 2. Invisível

TP_ITEM_SERV_DET- Define a visibilidade/disponibilidade do campo MovItem.VL_UNITARIO se MovItem.TIPO = 1
> 0. Mostra
> 1. Edita
> 2. Invisível

TP_DESCONTO_GERAL - Define a visibilidade de um campo Genérico para "% Desconto Geral" e outro para "Valor Desconto Geral"
> 0. Oculta
> 1. Mostra

TP_ITEM_PROD_DESCONTO - Define a disponibilidade dos campos MovItem.VL_DESCONTO e MovItem.PC_DESCONTO se MovItem.TIPO = 0
> 0. Ambos Desabilitados
> 1. Ambos Habilitados
> 2. Apenas Valor Habilitado
> 3. Apenas % Habilitado

TP_ITEM_PROD_ACRESCIMO - Define a disponibilidade dos campos MovItem.VL_DESCONTO e MovItem.PC_DESCONTO se MovItem.TIPO = 0
> 0. Ambos Desabilitados
> 1. Ambos Habilitados
> 2. Apenas Valor Habilitado
> 3. Apenas % Habilitado

TP_ITEM_SERV_DESCONTO - Define a disponibilidade dos campos MovItem.VL_DESCONTO e MovItem.PC_DESCONTO se MovItem.TIPO = 1
> 0. Ambos Desabilitados
> 1. Ambos Habilitados
> 2. Apenas Valor Habilitado
> 3. Apenas % Habilitado

TP_ITEM_SERV_ACRESCIMO - Define a disponibilidade dos campos MovItem.VL_DESCONTO e MovItem.PC_DESCONTO se MovItem.TIPO = 1
> 0. Ambos Desabilitados
> 1. Ambos Habilitados
> 2. Apenas Valor Habilitado
> 3. Apenas % Habilitado

ID_TABELA_PRECO  - Define uma Tabela de Preço para ser usada no campo MovItem.VL_UNITARIO do Item
> Se algum valor for informado, TP_ITEM_BUSCA_PRECO não pode ser atribuído

TABELA_PRECO_OPCOES- Define a visibilidade/disponibilidade dos campos Movimento.ID_TABELA_PRECO
> 0. Mostra
> 1. Edita
> 2. Invisível

TP_CALCULAR_TABELA_PRECO - Define o comportamento do Cálculo das regras da Tabela de Preço em Movimento do Tipo Compra ou Outros
> 0. Não aplica regras
> 1. Aplica regras

TP_AGRUPAR_NAOCALCULARPRECO - Define o comportamento do Cálculo das regras da Tabela de Preço se o Movimento for Agrupado
> 0. Calcula
> 1. Não Calcula

TP_CLONAR_NAOCALCULARPRECO - Define o comportamento do Cálculo das regras da Tabela de Preço no momento que o movimento é Clonado
> 0. Calcula
> 1. Não Calcula

TP_RECALCULAR_PRECO_MANUAL - Define o comportamento do Recálculo da Tabela de Preço se o campo MovItem.PRECO_VENDA_MANUAL > 0
> 0. Não Recalcula
> 1. Recalcula

TP_RECALC_MANUAL_SO_PESSOA -  Define regras adicionais para o comportamento do Recálculo da Tabela de Preço, levando em consideração (TP_RECALCULAR_PRECO_MANUAL = 1 e o campo MovItem.PRECO_VENDA_MANUAL > 0 )
> 0. Qualquer evento que disparar o Recálculo da Tabela de Preço irá Recalcular Itens com MovItem.PRECO_VENDA_MANUAL > 0
> 1. Apenas o evento de alteração da Pessoa do Movimento, irá Recalcular Itens com MovItem.PRECO_VENDA_MANUAL > 0

MUDAR_RECALC_TAB_PREC - Define o comportamento do Recálculo do Valor Unitário dos Itens no processo de MUDAR do Movimento
> 0. Não Recalcula
> 1. Recalcula

TP_CALCULAR_TP_FUNCOES - Define o comportamento do Cálculo das regras da Tabela de Preço no momento em que Itens são inseridos via Função "Incluir Itens"
> 0. Não Calcula
> 1. Calcula

TABELA_PRECO_POR_ITEM - Define a possibilidade do usuário selecionar uma Tabela de Preço de preço diferente para cada Item do Movimento
> 0. Não Permite
> 1. Permite

RETIRADA_ITENS_USAR - Define a disponibilidade da Função de Retirar Itens que altera o campo MovItem.QUANT_RETIRADA
> 0. Não Permite
> 1. Permite

VENCIMENTO_PRODUTO - Define a visibilidade a Aba Vencimentos
> 0. Oculta
> 1. Exibe

LIMPARITENS_IMPORTAR - Define a limpeza dos valores de Atualização de Custo, Conferencia e Retirada no momento em que Itens são inseridos via Função "Incluir Itens"
> 0. Não Limpa
> 1. Limpa

COLOCA_VLR_ITEM_ZERADO - Define a possiblidade de atribuir valor manualmente ao campo MovItem.VL_UNITARIO se o preço Calculado do Produto for ZERO
> 0. Não Permite
> 1. Permite

PERM_SALVA_MOV_SEM_ITEM - Define a possibilidade de Salvar o Movimento sem Itens Movimento.QT_ITENS = 0
> 0. Não Permite
> 1. Permite

PERM_MOV_ITEM_ZERADO - Define a possibilidade de Salvar o Movimento sem valor Movimento.VL_TOTAL_NOTA = 0, bem como o Item MovItem.VL_TOTAL_LIQUIDO = 0
> 0. Não Permite
> 1. Permite

TP_DIMINUIR_DESC_VL_ITEM - Define regra de "Omitir Desconto", liquidando os valores de Desconto dos Itens diretamente no Valor Unitário ao Finalizar o Movimento
> 0. Não Omite
> 1. Omite

TP_OBRIGATORIO_COMPLEMENTAR - Define a obrigatoriedade de inserir Descrição Complementar no campo MovItem.OBS_COMPLEMENTAR
> 0. Não Obriga
> 1. Obriga

TP_NCM_TODOS_ITENS - Define a visibilidade de um campo para Inserir um valor de NCM e aplicar à todos os itens do Movimento
> 0. Oculta
> 1. Exibe

TP_ABA_FORNECEDOR - Define a visibilidade da Aba "Fornecedor" na tela de Inserção/Edição do Item
> 0. Oculta
> 1. Exibe

TP_ITEM_ORDEM_ALFABETICA - Define regra de Reordenar MovItem.NUM_SEQUENCIAL dos itens de acordo com a ordem Alfabética do MovItem.DESCRICAO ao Salvar
> 0. Não reordena
> 1. Reordena

TP_ZERAR_ESTOQUE - Define Regra Específica para o Evento de Salvar o Movimento
> 0. Ignora
> 1. Aplica a regra

CADASTRO_VOLUMES - Define a visibilidade da Aba "Volumes" no Movimento
> 0. Oculta
> 1. Exibe

TP_USA_FLEX - Define a utilização da Regra Flex de Vendedor para Desconto 
> 0. Não Utiliza
> 1. Utiliza

TP_SO_FIN_XML - Define a utilização da Regra de Financeiro de Documento Fiscal Independente
> 0. Não Utiliza
> 1. Utiliza

TP_ITEM_COD_BUSCA - Define qual o código deve ser usado para buscar o produto na Venda Direta
> 0. Código Interno
> 1. Código de Barras
> 2. Código do Fabricante
> 3. Código do Fornecedor
> 4. Código do Produto

TP_DESAGREGACAO - Define utilização da Regra de Desagregação de Produtos
> 0. Não Utiliza
> 1. Utiliza

TP_PONTOS - Define comportamento da Utilização de Pontos no Movimento
> 0. Não Utiliza
> 1. Movimento Gera Pontos
> 2. Movimento Permite Utilizar Pontos

TP_OBRIG_RASTRO - Define a obrigatoriedade de rastro para Itens de Tipos Especificos de Produtos
> 0. Nenhum tipo é obrigado
> 1. Produto do tipo Medicamento é obrigado.

TP_AGRUPAR_IMPOSTO_ITEM - Define regra de manipulação de ICMS_ST e IPI ao Duplicar ou Clonar um Movimento
> 1. Soma o valor dos impostos, Insere junto do MovItem.VL_UNITARIO e ***REMOVE*** ST e IPI (MovItem.VL_TOTAL_BRUTO permanece inalterado)
> 2. Remove ST e IPI, alterando MovItem.VL_TOTAL_BRUTO

CONFERENCIA_ITENS_USAR - Define o comportamento de conferência de produtos
> 0. Não utiliza
> 1. Utiliza

CONF_ITENS_QUANT - Define a utilização do campo Quantidade Conferência
> 0. Não Utiliza
> 1. Utiliza

CONF_ITENS_OCULTA_QUANT - Define a visibilidade da quantidade do produto na conferência
> 0. Exibe
> 1. Oculta

CONF_ITENS_OCULTA_COD - Define a visibilidade do código do produto na conferência
> 0. Exibe
> 1. Oculta 

CONF_ITENS_NAOMUDAR - Define a atualização do produto somente se conferido
> 0. Comportamento normal
> 1. Atualiza somente se conferido

TP_MUDAR_APOS_CONFERIDO - Define a atualização do produto após a conferência
> 0. Comportamento normal
> 1. Atualiza após conferir

CONFERENCIA_ITENS_USAR_OP - Define o comportamento da seleção de usuário após conferência
> 0. Com senha
> 1. Sem senha

CONF_ITENS_ENDERECO - Define a visibilidade da Localização e Lote Padrão do Produto
> 0. Oculta
> 1. Exibe

CONF_ITENS_VENCIMENTO - Define o comportamento de validação de controle de vencimento
> 0. Não Valida
> 1. Valida

ID_TRANSACAO_ESTOQUE - Define id da transação do estoque a ser executada

ID_LOCAL_ESTOQUE_ORIG_PDR - Define o id do local de estoque de Origem padrão

BAIXAR_SEM_ESTOQUE - Define o comportamento de baixa de estoque sem saldo na finalização do movimento
> 0. Permite
> 1. Bloqueia
> 2. Permite somente com liberação

BAIXAR_SEM_ESTOQUE_ITEM - Define o comportamento de baixa de estoque sem saldo na inserção do produto no movimento
> 0. Permite
> 1. Bloqueia
> 2. Permite somente com liberação

BAIXAR_QUANT_PROMOCAO - Define o comportamento de baixa de estoque para produtos em promoção de d
> 0. Baixa apenas o saldo
> 1. Baixa o saldo e a quantidade em promoção

TP_LOCAL_ESTOQUE_ORIG_DET - Define o comportamento do campo Local de estoque de origem padrão
> 0. Mostra
> 1. Edita
> 2. Invisível

ESTOQUE_PREVISAO - Define o comportamento de previsão do estoque, não baixa o estoque apenas valida a regra de baixa de estoque
> 0. Não Utiliza
> 1. Utiliza

ID_LOCAL_ESTOQUE_DEST_PDR - Define o local de estoque de destino padrão para a transferência

TP_LOCAL_ESTOQUE_DEST_DET - Define o comportamento para o campo local de estoque de destino padrão
> 0. Mostra
> 1. Edita
> 2. Invisível

TP_PERMITIR_MESMA_EMP_EST - Define a possibilidade de utilizar a mesma empresa se locais de estoque forem diferentes
> 0. Bloqueia
> 1. Permite

CAMPO_CONVERSAO_QUANT - Define a visibilidade do campo Conversão Quant.
> 0. Oculta
> 1. Exibe

CAMPO_QUANT_CONVERSAO_VALORCX - Define a visibilidade do campo Vl. Unitário Cx.
> 0. Oculta
> 1. Exibe

CAMPO_UNIDADE_EXTRA - Define a visibilidade do campo Unidade Extra (Apenas internamente)
> 0. Oculta
> 1. Exibe

CAMPO_UNIDADE_NFE - Define a visibilidade do campo Unidade NF-e na NF-e se preenchido
> 0. Oculta
> 1. Exibe

TP_DIMENSOES_UNIDADE - Habilita campos para fazer o cálculo de volume
> 0. Mostra
> 1. Edita
> 2. Obrigatório

TP_NAO_AGRUPAR_ITEM - Define o comportamento de separar os itens do movimento individualmente 
> 0. Agrupa
> 1. Separa

TP_GERARCOMISSAO - Define o comportamento de gerar comissão (Pessoa 1)
> 0. Não utiliza
> 1. Utiliza

TP_USAR_REPASSE - Define o comportamento de inserir mais de um vendedor na venda e dividir a comissão
> 0. Não utiliza
> 1. Utiliza

TP_COMISSAO_ITEM - Define o tipo de item
> 0. Produto
> 1. Serviço 
> 2. Ambos

TP_COMISSAO_ABA - Define a visibilidade da aba comissão
> 0. Mostra
> 1. Invisível

PES_PROD_OPCAO1 - Define a visibilidade do campo Funcionário 1
> 0. Edita
> 1. Invisível

PES_PROD_PADRAOV1 - Define a pessoa(vendedor) 1 padrão para o produto
> 0. Não utiliza
> 1. Utiliza

PES_PROD_DESC1 - Define a descrição da pessoa(vendedor) 1 vinculado ao produto

PES_PROD_OBRIG1 - Define como obrigatório o vinculo 1
> 0. Opcional
> 1. Obrigatório

PES_PROD_OPCAO2 - Define a visibilidade do campo Funcionário 2
> 0. Edita
> 1. Invisível

PES_PROD_PADRAOV2 - Define a pessoa(vendedor) 2 padrão para o produto
> 0. Não utiliza
> 1. Utiliza

PES_PROD_DESC2 - Define a descrição da pessoa(vendedor) 2 vinculado ao produto

PES_PROD_OBRIG2 - Define como obrigatório o vinculo 2
> 0. Opcional
> 1. Obrigatório

PES_SERV_OPCAO1 - Define a visibilidade do campo Funcionário 1
> 0. Edita
> 1. Invisível

PES_SERV_PADRAOV1 - Define a pessoa(vendedor) 1 padrão para o serviço
> 0. Não utiliza
> 1. Utiliza

PES_SERV_DESC1 - Define a descrição da pessoa(vendedor) 1 vinculado ao serviço

PES_SERV_OBRIG1 - Define como obrigatório o vinculo 1
> 0. Opcional
> 1. Obrigatório

PES_SERV_OPCAO2 - Define a visibilidade do campo Funcionário 2
> 0. Edita
> 1. Invisível

PES_SERV_PADRAOV2 - Define a pessoa(vendedor) 2 padrão para o serviço
> 0. Não utiliza
> 1. Utiliza

PES_SERV_DESC2 - Define a descrição da pessoa(vendedor) 2 vinculado ao serviço

PES_SERV_OBRIG2 - Define como obrigatório o vinculo 2
> 0. Opcional
> 1. Obrigatório

FIN_TP_LANCAMENTO_DET - Define o tipo de lançamento a ser gerado
> 0. Contas a Receber
> 1. Contas a Pagar
> 2. Nenhum

FIN_TP_PARC_GERADAS_DET - Define se as parcelas geradas podem ser editadas
> 0. Mostra
> 1. Edita

FINANCEIRO_PREVISAO - Define se o movimento vai ser do tipo previsão
> 0. Normal
> 1. Previsão

FIN_TP_DT_EMISSAO - Define o comportamento da data de emissão a ser utilizada no lançamento
> 0. Nada
> 1. Emissão
> 2. E/S
> 3. Opcional 1
> 4. Opcional 2
> 5. Sistema

FIN_TP_DT_VENCIMENTO - Define o comportamento da data de vencimento a ser utilizada no lançamento
> 0. Nada
> 1. Emissão
> 2. E/S
> 3. Opcional 1
> 4. Opcional 2
> 5. Sistema

PREVIA_QUITACAO - Habilita uma aba para preencher a forma de pagamento à ser usada na quitação
> 0. Nada
> 1. Obrigatório
> 2. Opcional

FIN_TP_PARCELA_MANUAL - Habilita a aba manual na aba financeiro para fazer parcela manual
> 0. Oculta
> 1. Exibe

FIN_TP_SEMPORTADOR - Valida débitos mesmo se o movimento não gera financeiro com portador
> 0. Não valida
> 1. Valida

FIN_NAO_ESTORNA_FINANC - Permite estornar movimento com financeiro executado, sem precisar estonar o financeiro (somente compras/outros)
> 0. Bloqueia
> 1. Permite

CONTASPR_EMPRESA_PESSOA - Coloca a empresa emissora como "cliente", e a empresa destino como responsável pela ContaPR (apenas para movimentos que o destino seja empresa ou pessoa vinculada à empresa)
> 0. Não inverte
> 1. Inverte

FIN_NAOVALIDATOTAL - Permite Finalizar o Movimento com um Valor do Financeiro diferente do Total do Movimento e mostra uma mensagem de confirmação
> 0. Bloqueia
> 1. Permite

TP_MOSTRAR_LIMITE - Mostra o limite, valor usado e saldo disponível abaixo do nome da pessoa no cabeçalho do movimento
> 0. Oculta
> 1. Exibe

ID_COND_PAG_PDR - Define a condição de pagamento padrão

TP_COND_PAG_DET - Define o comportamento do campo condição de pagamento 
> 0. Mostra
> 1. Edita
> 2. Invisível

ID_PORTADOR_PDR - Define o id do portador padrão

TP_PORTADOR_DET - Define o comportamento do campo portador 
> 0. Mostra
> 1. Edita
> 2. Invisível

FIN_ID_TIPO_DOCUMENTO_PDR - Define o tipo de documento padrão

ID_TIPO_CONTAS_PR - Define o tipo de conta padrão

FIN_TP_RATEIO - Define a visibilidade do rateio
> 0. Mostra
> 1. Edita
> 2. Invisível

FIN_ID_PLANO_CONTA_PDR - Define um plano de contas padrão para o rateio

FIN_ID_CENTRO_CUSTO_PDR - Define um centro de custo padrão para o rateio

TP_NAOPADRAOPESSOA_POR_COND - Não busca o padrão de pessoa para o movimento
> 0. Buscar
> 1. Não Busca

TP_AGRUPAR_POR_COND - Agrupa o financeiro pelo padrão do tipo de movimento 
> 0. Não Agrupa
> 1. Agrupa

TP_AGRUPAR_CONTASPR_ORIGINAL - Agrupa o financeiro pela condição de pagamento/portador e ContasPR original
> 0. Não Agrupa
> 1. Agrupa

CANCELAR_CONTASPR_AGRUPADOS - Define o comportamento de cancelar as ContasPR dos movimentos agrupados
> 0. Não cancela
> 1. Cancela

NAO_AGRUPAR_MOV_FIN_EXE - Define o comportamento de não agrupa se o movimento teve o financeiro executado
> 0. Agrupa
> 1. Não Agrupa

NAO_AGRUPAR_MOV_CON_QUI - Define o comportamento de não agrupa se o movimento teve conta quitada
> 0. Agrupa
> 1. Não Agrupa
