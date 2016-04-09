# BETWEEN

O comando BETWEEN retorna uma quantidade de registros baseados em um período contínuo nos comandos SELECT, INSERT, UPDATE, DELETE.

**Consulta:**

```sql
SELECT campo1, campo2, campoN
FROM tabelas
WHERE campo1 BETWEEN condição_inicial AND condição_final;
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

Vamos trazer todas as pessoas que recebem um salário entre 1000 e 2000.

**Consulta:**

```sql
SELECT salario, nome
FROM cadastro_pessoas
WHERE salario BETWEEN 1000 AND 2000;
```

**Resultado:**
> TABELA: **cadastro_pessoas**

|salario  |nome               |
|:-------:|:------------------|
|1234.56  |Pedrinho           |
|1259.66  |Zé Colmeia         |
|12341.55 |Cinderela          |

Todas as pessoas que ganham menos de 1000 e mais de 2000 não serão apresentadas nesse retorno da consulta. Pois não estão dentro do período continuo utilizado com o BETWEEN. 

Lembre-se que o BETWEEN é considerado como maior ou igual e menor ou igual. Então as pessoas que ganham exatamente 1000 e 2000 também serão retornadas.