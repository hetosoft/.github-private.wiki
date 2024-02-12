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