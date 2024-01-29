# Relatório Firebird 5.0

Buscando verificar o Firebird 5.0 e suas interações com o Delphi 10.4 e projeto `Sol.NET`

## Problemas iniciais

### Float overflow

Funções agregadoras de dados como o `SUM()` retornam sempre o maior tipo de dados possível para aquela operação. Sendo assim a soma de dois valores `DECIMAL` ou `NUMERIC` retornarão um `DECIMAL(MAX,MAX)` ou `NUMERIC(MAX,MAX)`. Em versões anteriores do Firebird o numero máximo retornado por esse tipo de operação era um `DECIMAL(18,5)` e na nova versão o valor retornado é um `NUMERIC(38,5)`

#### Retorno SQL Server

```sql
SELECT SUM(PRECO_VENDA_1) SOMA FROM PRODUTOS;
```

Resultado:  
|  SOMA (DECIMAL(38,5))  |
|:----------------------:|
|    21347806.81340      |

#### Retorno Firebird 3.0

```sql
SELECT SUM(PRECO_VENDA_1) SOMA FROM PRODUTOS 
```

Resultado:
|   SOMA (NUMERIC(18,5))  |
|:-----------------------:|
|     21347806.81340      |


#### Retorno do Firebird 5.0

```sql
SELECT SUM(PRECO_VENDA_1) SOMA FROM PRODUTOS 
```

Resultado: 
|   SOMA (NUMERIC(38,5))  |
|:-----------------------:|
|     21347806.81340      |


Essa situação não é problemática por si só, no entanto o adaptador Firebird da biblioteca `Firedac` do Delphi 10.4 não está preparada para lidar com o tipo de dados retorno, sendo assim uma exceção é lançada sempre que o Firebird 5.0 retorna uma soma ou algum resultado de função agregadora que retorne de maneira similar (ex: `AVG()`)
  ```
 [FireDAC][Phys][FB]Data type unknown
  ```
O problema parece não ocorrer com o adaptador de SQL Server, uma vez que pontos flutuantes com precisão maior são esperados do SQL Server a mais tempo

### Possível solução

1.  Identificar pontos no código onde seria necessário retornar do banco tipos de ponto flutuante sem precisão pré-definida (Como no caso de funções agregadoras) e realizar um `CAST` explicito para `DECIMAL(15,X)` ou `NUMERIC(15,X)`, garantindo que o banco retorne um tipo de dados que possa ser manejado pelo adaptador Firebird atual
2.  Verificar a possibilidade de fazer o Upgrade para uma versão mais nova do Delphi

### Locais onde o problema foi identificado

#### `Sol.NET`

1.  Relatórios gerados pelo ReportBuilder

-   Ex: Relatório de Curva A/B


#### `Sol.NET_PDV`

1)  `function TDalPDV.SqlBuscarFormPagtoValoresPDV: OleVariant`
    -   Na query realizadas pela função é utilizada um `SUM()` de um campo `NUMERIC` sem o `CAST` explicito

        ```sql
         SELECT 
           SUM(CF.VALOR) AS VALOR -- <-- SUM() sem CAST()
         FROM 
           CONTROLE_FINANCEIRO CF 
         LEFT JOIN FORMAS_PAGAMENTO FP ON 
             (CF.ID_FORMA_PAGAMENTO = FP.ID_FORMA_PAGAMENTO)
         WHERE 
           (FP.TP_PDV_FORMAPAG = 1) 
           AND (FP.TIPO IN (0, 1)) 
           AND ((FP.TIPO_CONTASPR = 0)
           OR (FP.TIPO_CONTASPR IS NULL )
           OR (FP.TIPO_CONTASPR = 2)) 
           AND ((FP.TP_PDV_CONVENIO = 0) 
           OR (FP.TP_PDV_CONVENIO IS NULL)) 
           AND (CF.ID_EMPRESA = :EMPRESA_PDV) 
           AND (CF.ID_CAIXA_GERAL = :CAIXA_GERAL_PADRAO) 
           AND (CF.FECHAMENTO = :COD_FECHAMENTO)
        ```
2)  `TDalPDV.SqlBuscarContasPRCliAbertasEVencidasSRV(const FormSelf: TForm): OleVariant`
    -   Em uma das querys utilizadas para buscar no servidor há um `SUM()` de um campo `NUEMRIC` sem o `CAST` explicito

        ```sql
        SELECT DISTINCT                                          
          PES.ID_PESSOA,
          PES.PERMITIR_PORTADOR,
          SUM(CPR.VL_PARCELA) AS VL_DEBITO_EM_ABERTO, -- <--- SUM() sem CAST()
          PES.VL_LIMITE_CREDITO
        FROM
          PESSOAS PES
        LEFT JOIN CONTAS_PR CPR ON
          (CPR.ID_PESSOA = PES.ID_PESSOA
          AND CPR.TP_STATUS = 0
          AND CPR.TP_ENTRADA_SAIDA = 0)
        WHERE
          PES.PERMITIR_PORTADOR = 1
          AND PES.TPCLIENTE = 1
          AND (CPR.VL_PARCELA > 0)
        GROUP BY
          PES.ID_PESSOA,
          PES.PERMITIR_PORTADOR,
          PES.VL_LIMITE_CREDITO
        ```

3)  `TDalPDV.SqlBuscarContasPRPesAbertasEVencidasSRV(const FormSelf: TForm; IdPessoa: Double): OleVariant`

        ```sql
        SELECT DISTINCT                             
          PES.ID_PESSOA,                             
          PES.PERMITIR_PORTADOR,                     
          SUM(CPR.VL_PARCELA) AS VL_DEBITO_EM_ABERTO, -- <--- SUM() sem CAST()
          CPR.ID_CONTA_PR,                           
          CPR.TP_ENTRADA_SAIDA,                      
          CPR.TP_STATUS,                             
          CPR.TP_STATUS_SPC,                         
          CPR.PORTADOR_IMPRESSO,
          -- [...]
        ```
4)  `TDalPDV.SqlBuscarContasPRNaoRecebidas(const FormSelf: TForm; IdPessoas: Double; IdMovimento: Double): OleVariant;`
    -   Em uma das querys Utilizadas há um `SUM()` de um campo `NUMERIC` sem `CAST` explicito

    ```sql
     SELECT
       SUM(CPR.VL_PARCELA) AS TOTAL <-- SUM() sem CAST()
     FROM
       CONTAS_PR CPR
     WHERE
       (CPR.TP_STATUS = 0)
       AND (CPR.TP_ENTRADA_SAIDA = 0)
       AND (CPR.TP_CREDITO = 0
       OR CPR.TP_CREDITO = -1
       OR CPR.TP_CREDITO IS NULL)
       AND (CPR.ID_PESSOA = :ID_PESSOA)
    ```
5)  `SqlBuscarContasPRNaoRecebidasVencidas(const FormSelf: TForm; IdPessoas: Double): OleVariant`

- Em em um fluxo `if/else` duas das querys utilizadas há um `SUM()` de um campo `NUMERIC` sem `CAST` explicito
    -   `if (varUsarCarenciaVenda) then`
        ```sql
        SELECT
            SUM(CPR.VL_PARCELA) AS TOTAL -- <--- SUM() SEM CAST()
        FROM
            CONTAS_PR CPR
        WHERE
            (CPR.TP_STATUS = 0)
            AND 
              (CPR.TP_ENTRADA_SAIDA = 0)
              AND (CPR.TP_CREDITO = 0
              OR CPR.TP_CREDITO = -1
              OR CPR.TP_CREDITO IS NULL)
        ```
    -   `else`:
        ```sql
        SELECT
            SUM(CPR.VL_PARCELA) AS TOTAL
        FROM
            CONTAS_PR CPR
        WHERE
            (CPR.TP_STATUS = 0)
            AND (CPR.TP_ENTRADA_SAIDA = 0)
            AND (CPR.TP_CREDITO = 0
                OR CPR.TP_CREDITO = -1
                OR CPR.TP_CREDITO IS NULL)
            AND (CPR.DT_VENCIMENTO < :DATA_SERVIDOR)
        ```
6) `TDalPDV.SqlBuscarFormPagtoValoresPDV: OleVariant`
  - Uma das querys realiza um `SUM()` em um campo `NUMERIC` sem `CAST` explicito
    ```sql
    SELECT                                           
      FP.TIPO,                         
      FP.NUMERO,                                       
      FP.DESCRICAO,                                    
      (FP.NUMERO||' - '||FP.DESCRICAO) AS DESC_FPAGTO, 
      (SELECT SUM(CF.VALOR) FROM CONTROLE_FINANCEIRO CF)         
    WHERE 
      (CF.ID_FORMA_PAGAMENTO = FP.ID_FORMA_PAGAMENTO)       
      dAND (CF.ID_EMPRESA = :ID_EMRPSA)      
      AND (CF.ID_CAIXA_GERAL = :ID_CAIXA_GERAL) 
      AND (CF.FECHAMENTO = :COD_FECHAMENTO)        
    ```