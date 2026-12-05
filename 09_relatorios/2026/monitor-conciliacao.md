# Monitor de conciliacao JJL

> Gerado automaticamente. Itens sem vinculo sao **candidatos a revisao**, nao comprovacao de falha de processamento.

## Servicos
- erp-email-collector.service: Result=exit-code; ExecMainStatus=1
- erp-oc-ingestion.service: Result=exit-code; ExecMainStatus=1
- erp-supplier-ingestion.service: Result=success; ExecMainStatus=0
- erp-push-notifier.service: Result=success; ExecMainStatus=0

## Situacao da coleta
- BAIXADO: 4132
- DUPLICADO: 55576
- ERRO: 3
- INVALID_XML: 1

## OCs recebidas nos ultimos 7 dias sem vinculo por SHA256 (revisar PDF)

| email_id | arquivo | recebido | erro |
| --- | --- | --- | --- |
| Nenhum |  |  |  |

## Erros de coleta

| email_id | arquivo | status | erro |
| --- | --- | --- | --- |
| 41820 | image001.jpg | ERRO | <HttpError 403 when requesting https://gmail.googleapis.com/gmail/v1/users/me/messages/1a1ab9796a3e2 |
| 36876 | JJL- OC - 109152.PDF | ERRO | <HttpError 400 when requesting https://gmail.googleapis.com/gmail/v1/users/me/messages/1a18822d099e0 |
| 35312 | 5198928406403266534_NFe33260908969770000159550010054945381952145127.pdf | ERRO | <HttpError 403 when requesting https://gmail.googleapis.com/gmail/v1/users/me/messages/1a0cbda5a0165 |
| 869 | 33260517162778000108550010003361301260003366-nfe.xml | INVALID_XML | XML malformado: invalid token line 1 column 4193 |

## OCs registradas nos ultimos 7 dias

| OC | unidade | entrega | validacao |
| --- | --- | --- | --- |
| 110691 | CENTRO | 2026-12-08 | PARSED_PDF |
| 110745 | CENTRO | 2026-12-08 | PARSED_PDF |
| 110732 | BARRA | 2026-12-08 | PARSED_PDF |

## NFs registradas nos ultimos 7 dias

| NF | fornecedor | valor | tipo |
| --- | --- | --- | --- |
| 2512873 | NUTRYMAX COMERCIO DE PRODUTOS ALIMENTICIOS LTDA | 961.79 | COMPRA |
| 356876 | CANTAGALO2012 COMERCIO DE CARNES LTDA  ME | 14383.60 | COMPRA |
| 356877 | CANTAGALO2012 COMERCIO DE CARNES LTDA  ME | 9549.84 | COMPRA |
| 2506881 | NUTRYMAX COMERCIO DE PRODUTOS ALIMENTICIOS LTDA | 380.00 | COMPRA |
| 3690960 | JBS S/A | 7167.27 | COMPRA |
| 5630382 | RIO QUALITY COMERCIO DE ALIMENTOS S/A | 191.52 | COMPRA |
| 5630383 | RIO QUALITY COMERCIO DE ALIMENTOS S/A | 2502.71 | COMPRA |

## Limitacoes
- NFs XML sem vinculo direto nao sao automaticamente erros: podem ser XMLs de terceiros, duplicatas ou devolucoes.
- A verificacao nao altera pedidos, notas ou contas a pagar.
- Conferir Gmail e PostgreSQL para qualquer excecao antes de corrigir dados.
