# IS NOT NULL

Ao contrário do **IS NULL** o comando **IS NOT NULL** retornará apenas os registros que possuem um valor qualquer em seus campos analisados.


**Consulta:**

```sql
SELECT campo1, campo2, campoN
FROM tabelas
WHERE campo1 IS NOT NULL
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

Vamos retornar todos os registros cujo campo 'data_nascimento' possua algum valor qualquer, ou seja não é nulo.

**Consulta:**

```sql
SELECT codigo, nome, data_nascimento, salario
FROM cadastro_pessoas
WHERE data_nascimento IS NOT NULL;
```

**Resultado:**
> TABELA: **cadastro_pessoas**

|codigo  |nome               |data_nascimento|salario   |
|:------:|:------------------|:-------------:|:--------:|
| 1      |Pedrinho           |1991-12-25     |1234.56   |
| 3      |Josef Stalin       |1927-12-12     |NULL      |
| 5      |Cinderela          |1977-06-06     |12341.55  |