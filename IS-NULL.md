# IS NULL

O comando IS NULL serve para testar o campo e verificar se este possui algum valor ou é nulo (NULL). O comando IS NULL realiza o teste e se o campo do registro em questão for NULL ele será retornado senão estará foro do retorna da consulta.

**Consulta:**

```sql
SELECT campo1, campo2, campoN
FROM tabelas
WHERE campo1 IS NULL
```

**Considere a tabela abaixo:**

> TABELA: **cadastro_pessoas**

|codigo  |nome               |data_nascimento|salario   |
|:------:|:------------------|:-------------:|:--------:|
| 1      |Pedrinho           |1991-12-25     |1234.56   |
| 2      |Joãozinho 30       |NULL           |4563.84   |
| 3      |Josef Stalin       |1927-12-12     |NULL      |
| 4      |Zé Colmeia         |NULL           |1259.66   |
| 5      |Cinderela          |1977-06-06     |12341.55  |

Vamos trazer todos os registros cujo o campo 'data_nascimento' sejam nulos.

**Consulta:**

```sql
SELECT codigo, nome, data_nascimento, salario
FROM cadastro_pessoas
WHERE data_nascimento IS NULL;
```

**Resultado:**
> TABELA: **cadastro_pessoas**

|codigo  |nome               |data_nascimento|salario   |
|:------:|:------------------|:-------------:|:--------:|
| 2      |Joãozinho 30       |NULL           |4563.84   |
| 4      |Zé Colmeia         |NULL           |1259.66   |

Atenção para o significado de NULL nos registros! Ele representa que esse registro e nesse campo **nunca** recebeu valor algum desde a sua criação. Nesse caso presumimos que a tabela em questão aceita registros nulos nos campos 'data_nascimento' e 'salario'. Caso contrário a tabela nunca aceitaria esse tipo de situação em seus registros e obviamente não teríamos registros nulos.