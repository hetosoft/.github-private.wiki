# Transaction-Hash

Para aumentar a segurança da API, a Matera pede no cabeçalho de cada requisição uma Transaction-Hash, calculada com base em certos parâmetros que variam de acordo com o endpoint e requisição a eles feita. A hash é calculada com o algorítimo HMACSHA256 utilizando como secret-key um valor fornecido somente ao cliente para assinar a hash.

O mesmo conceito foi aplicado a alguns endpoints do `SolNET_Pagamentos`.


## Matera

### Accounts

- GetAccountById (*"/v1/accounts/{accountId}"*)
  
  A Hash é calculada com base no id da conta a ser consultada

- CreateAccount (*"/v1/accounts"*)
  
  A Hash é calulada com base na concatenação do `AccountRequest.ExternalIdentifier`com `AccountRequest.Client.TaxIdentifier.TaxId`

- InactivateAccount (*"/v1/accounts/{accountId}"*)
  
  A Hash é calculada com base no accountId