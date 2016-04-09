# NOT

O operador lógico NOT é responsável por negar a condição aplicada em uma consulta. O operador NOT poderá ser utilizado com os comandos SELECT, INSERT, UPDATE e DELETE em suas condições de restrição como IN, BETWEEN, EXISTS e LIKE.


**Consulta:**

```sql
SELECT campo1, campo2, campoN
FROM tabelas
WHERE condição1 NOT IN (valor1, valor2);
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

Vamos retornar todos os registros que **não** estejam contidos no grupo a seguir.

**Consulta:**

```sql
SELECT codigo, nome, data_nascimeno, salario
FROM cadastro_pessoas
WHERE data_nascimento NOT IN('25-12-1991', '1999-06-13');
```

**Resultado:**
> TABELA: **cadastro_pessoas**

|codigo  |nome               |data_nascimento|salario   |
|:------:|:------------------|:-------------:|:--------:|
| 3      |Josef Stalin       |1927-12-12     |6521.98   |
| 4      |Zé Colmeia         |2000-04-05     |1259.66   |
| 5      |Cinderela          |1977-06-06     |12341.55  |

Observe que os registros retornados, não possuem o campo 'data_nascimento' com um valor contido na lista negada pela consulta. o resultado foram todos esses registro menos todos aqueles rejeitados pela condição.