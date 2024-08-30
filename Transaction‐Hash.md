[Documentação da API Matera](https://doc-api.matera.com/mp_server.html#operation/getBalanceByAccountIdV2)

# Transaction-Hash

Para aumentar a segurança da API, a Matera pede no cabeçalho de cada requisição uma Transaction-Hash, calculada com base em certos parâmetros que variam de acordo com o endpoint e requisição a eles feita. A hash é calculada com o algorítimo HMACSHA256 utilizando como secret-key um valor fornecido somente ao cliente para assinar a hash.

O mesmo conceito foi aplicado a alguns endpoints do `SolNET_Pagamentos`.


## Matera

### Accounts (`ContaController`)

- GetAccountById (*"/v1/accounts/{accountId}"*)
  
  A Hash é calculada com base no id da conta a ser consultada

- CreateAccount (*"/v1/accounts"*)
  
  A Hash é calulada com base na concatenação do `AccountRequest.ExternalIdentifier`com `AccountRequest.Client.TaxIdentifier.TaxId`

- InactivateAccount (*"/v1/accounts/{accountId}"*)
  
  A Hash é calculada com base no accountId

### AccountSummary (`GerencialController`)

- GetAcccountStatement (*"/v1/accounts/{accountId}/statement"*)

  A Hash é calculada com base no accountId

- GetAccountBalance (*"/v2/accounts/{accountId}/balance"*)

  A Hash é calculada com base no accountId

### Aliases (`ChavesPixController`)

- GetAccountAliases (*"/v1/accounts/{accountId}/aliases"*)
 
  Não requer o cálculo da Transaction-Hash

- QueryAssociatedDataByAlias (*"/v2/accounts/{accountId}/aliases/{country}/{alias}"*)

  Não requer o cálculo da Transaction-Hash

- CreateAccountAlias (*"/v1/accounts/{accountId}/aliases"*)

  O cálculo da Hash dessa transação é feita com base na concatenação do método http em letra minúscula, seguido do endpoint da requisição e o alias(chave pix), utilizando dois pontos (:) como separador.
  
  Ex: `post:/v1/accounts/1CDD2D73-E641-8CF6-51AC-065F01CD7422/aliases:email@example.com`

- DeleteAccountAlias
(*"/v1/accounts/{accountId}/aliases/{aliasName}"*)

  O cálculo da Hash dessa transação é feita com base na concatenação do método http em letra minúscula, seguido do endpoint da requisição, utilizando dois pontos (:) como separador.
  
  Ex: `delete:/v1/accounts/1CDD2D73-E641-8CF6-51AC-065F01CD7422/email@example.com`

### Payment (`PagamentoController`)

- GetPaymentResponse (*"/v1/payments/{transactionId}"*)

   O cálculo da Hash dessa transação é feita com base na concatenação do método http em letra minúscula, seguido do endpoint da requisição, utilizando dois pontos (:) como separador.

  Ex: `get:/v1/payments/{transactionId}`


- InsertPayment (*"/v1/payments"*)

  O cálculo da Hash é efetuado pela concatenação dos seguintes campos
  
  1. `PaymentRequest.Sender.Account.Branch` **E** `PaymentRequest.Sender.Account.Account **OU** PaymentRequest.Sender.Account.AccountId **OU**;
  2. `PaymentRequest.Sender.Account.Client.TaxIdentifier.TaxId` **OU**;
  3. 
    
    **Se for um tipo de transação MobilePhone**: `PaymentRequest.PaymentInfo.MobilePayment.MobilePhone.PhoneNumber` **E** `PaymentRequest.PaymentInfo.MobilePayment.TaxIdentifier.TaxId`.

    **Se for um tipo de transação CreditCard**: `PaymentRequest.PaymentInfo.CreditCard.CreditCardToken`.

    **Se for um tipo de transação InstantPayment**: `PaymentRequest.PaymentInfo.InstantPayment.Alias`.
  
  4. **E** valor inteiro do `PaymentRequest.TotalAmount`
  5. **E** `PaymentRequest.Recipients.Account.Branch` **E** `PaymentRequest.Recipients.Account.Account` **OU** `PaymentRequest.Recipients.Account.AccountId` **OU** `PaymentRequest.Recipients.Account.MobilePhone.PhoneNumber`.
  6. **E** o valor inteiro do  `PaymentRequest.Recipients.Amount`.

  Como só trabalhamos com pagamento via pix, a nossa hash é calculada com base nos seguintes parâmetros:

  1. `PaymentRequest.PaymentInfo.InstantPayment.Alias`
  2. O valor inteiro de `PaymentRequest.TotalAmount`
  3. `PaymentRequest.Recipients[0].Account.AccountId` 
  4. O valor inteiro de `PaymentRequest.Recipients[0].Account.Amount`


- RefundTransaction (*"/v1/accounts/{accountId}/instant-payments/{transactionId}/returns"*)

  O cálculo da Hash é efetuado pela concatenação dos seguintes valores: valor inteiro do `PaymentRefundRequest.Amount` + accountId + transactionid + `PaymentRefundRequest.ReturnReasonCode`

### Withdraw (`CashoutController`)

- QueryWithdrawTransactio ("/v1/accounts/withdraw/{transactionId}")
  
  
  O cálculo da Hash é feita com base na concatenação do método http em letra minúscula, seguido do endpoint da requisição, utilizando dois pontos (:) como separador.

  Ex: `get:/v1/accounts/withdraw/{transactionId}`

- RequestWithdraw (*"/v1/accounts/{accountId}/withdraw"*)

  O cálculo da Hash é baseado na concatenação dos seguintes campos:

  1. O valor inteiro do `WithdrawRequest.TotalAmount` **E** `{accountId}`, **E**
  2. E se for `BankTransfer`, 

    `WithdrawRequest.BankTransfer.BankDestination` **E**  `WithdrawRequest.BankTransfer.BranchDestination` **E** `WithdrawRequest.BankTransfer.AccountDestination` **OU**
  
  3. Se for `Boleto`
 
    `WithdrawRequest.Boleto.Barcode` **OU** `WithdrawRequest.TypeableLine`

  4. Se for `InstantPayment`, deverá incluir `WithdrawRequest.WithdrawInfo.InstantPayment.Recipient.PspId` **E** `WithdrawRequest.WithdrawInfo.InstantPayment.Recipient.TaxIdentifier.TaxId`

  Como só trabalhamos com o Cashout via pix, a nossa hash é calculada com base nos seguintes parâmetros:

  1. O valor inteiro do `WithdrawRequest.TotalAmount`
  2. O `{accountId}`
  3. `WithdrawRequest.WithdrawInfo.InstantPayment.Recipient.PspId`
  4. `WithdrawRequest.WithdrawInfo.InstantPayment.Recipient.TaxIdentifier.TaxId`

----------------------------------------------------------------------

## Hetosoft

### PagamentoController

- GetDetalhesPagamento  (*"api/Pagamento/{transactionId}"*)

  O cálculo da Hash é feito com base na concatenação do método http em letra minúscula, seguido do endpoint da requisição, utilizando dois pontos (:) como separador.

- GerarPagamento (*"api/Pagamento"*)

   O cálculo da Hash é feito com base na concatenação do valor inteiro de `HetoGerarQRcode.ValorPix` com `HetoGerarQRCode.IdPessoa`

- EstornarTransacao (*"api/Pagamento/Estornar"*)

  O cálculo da Hash é feita com base na concatenação do método http em letra minúscula, seguido do endpoint da requisição, utilizando dois pontos (:) como separador.

### TransacoesController

- Get (*"api/Transacoes/{clienteId}"*)

    O cálculo da Hash é feita com base na concatenação da datafim  + {accountId} + dataInicio. As datas são fornecidas como parâmetros de Query 

- GetTransactionById (*"api/Transacoes/{clienteId}/GetTransactionById/{transactionId}"*)

    O cálculo da Hash é feita com base na concatenação do método http em letra minúscula, seguido do endpoint da requisição, utilizando dois pontos (:) como separador.

### ClienteController

- Update (*"api/Cliente"*)
  
   O cálculo da Hash é feita com base na concatenação do método http em letra minúscula, dois pontos (:) como separador , seguido do endpoint da requisição, arroba (@) como separador, `Clientes.Taxa` e o resultado da multiplicação do `Clientes.ValorMaximo` com `Clientes.ValorMinimo`.

- AtualizarSenha (*"api/Cliente/AtualizarSenha?cnpj={cnpj}&senha={senha}"*)

    O cálculo da Hash é feita com base na concatenação do método http em letra minúscula, seguido do endpoint da requisição, utilizando dois pontos (:) como separador.

    Ex: `put:/api/Cliente/AtualizarSenha?cnpj={cnpj}&senha={senha}`
