# OR

A condição OR é usado para testar uma ou mais condições mas retornará qualquer registro que atender a pelo menos uma delas. A condição OR poderá ser utilizado com os comandos SELECT, INSERT, UPDATE e DELETE.

O operador OR é considerado um operador de disjunção.

**Consulta:**

```sql
SELECT campo1, campo2, campoN
FROM tabelas
WHERE condição1
OR condição2
...
OR condiçãoY;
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

Gostaria de retornar as pessoas que nasceram antes de '1980-01-01' ou que ganham mais de 2000.

**Consulta:**

```sql
SELECT salario, nome, data_nascimento
FROM cadastro_pessoas
WHERE data_nascimento < '1980-01-01' 
OR salario > 2000;
```

**Resultado:**
> TABELA: **cadastro_pessoas**

|salario  |nome               |data_nascimento|
|:-------:|:-----------------:|:--------------|
|4563.84  |Joãozinho 30       |1999-06-13     |
|6521.98  |Josef Stalin       |1927-12-12     |
|12341.55 |Cinderela          |1977-06-06     |

Observe que o cidadão Joãozinho 30 nasceu após '1980-01-01' porém, ele atendeu a outra condição que é ganhar um salário maior que 2000. Os demais registros que não foram apresentados, não atenderam a nenhumas das condições estabelecidas. 

Perceba que a condicional OR é um pouco menos restritiva que a sua prima AND. No entanto as duas condicionais podem ser utilizadas juntas em uma mesma consulta.

