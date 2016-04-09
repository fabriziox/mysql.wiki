# SUM

O comando SUM realiza a soma de todos os registros de um determinado campo (ou coluna) escolhido. 

**Consulta:**

```sql
SELECT SUM(campo1)
FROM tabelas;
```

**Considere a tabela abaixo:**

> TABELA: **cadastro_pessoas**

|codigo  |nome               |data_nascimento|salario   |
|:------:|:------------------|:-------------:|:--------:|
| 1      |Pedrinho           |1991-12-25     |1234.56   |
| 2      |Joãozinho 30       |1999-06-13     |4563.84   |
| 3      |Josef Stalin       |1927-12-12     |6521.98   |
| 4      |Zé Colmeia         |2000-04-05     |1259.66   |
| 5      |Cinderela          |1977-06-06     |12341.55  |

Vamos realizar a soma de todos os salários das pessoas presentes nessa tabela.

**Consulta:**

```sql
SELECT SUM(salario) SOMA_TODOS_SALARIOS
FROM cadastro_pessoas;
```

**Resultado:**
> TABELA: **cadastro_pessoas**

|SOMA_TODOS_SALARIOS|
|:-------:|
|25921.59|

Simples não foi? Ainda possui dúvidas? Pegue um papel e aponte um lápis, faça a conta e descubra você mesmo!