# MIN

A função MIN retornará o valor mínimo de um campo do tipo numérico.

**Consulta:**

```sql
SELECT MIN(campo1)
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

Qual será o menor salário recebido por alguém nessa tabela?

**Consulta:**

```sql
SELECT MIN(salario) MENOR_SALARIO
FROM cadastro_pessoas;
```

**Resultado:**
> TABELA: **cadastro_pessoas**

|MENOR_SALARIO|
|:-------:|
|1234.56|

Se por acaso mais de um registro possuir o mesmo valor mínimo, ainda assim essa função retornará apenas um único valor.