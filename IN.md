# IN

O comando IN é uma lista ou grupo de valores descontínuos que são utilizados para retornar dados de uma consulta. Ela funciona de forma muito semelhante a condicional OR porém reduz significativamente o tamanho da consulta se houvesse a necessidade de utilizar muitas vezes o comando OR em uma mesma consulta.

**Consulta:**

```sql
SELECT campo1, campo2, campoN
FROM tabelas
WHERE campoZ IN (valor1, valor2, valor3, valorN);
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

Vamos retornar todas as pessoas qua nasceram nas datas: '1991-12-25', '1927-12-12', '1984-03-06' e '1977-06-06'.

**Consulta:**

```sql
SELECT codigo, nome, data_nascimento, salario
FROM cadastro_pessoas
WHERE data_nascimento IN('1991-12-25', '1927-12-12', '1984-03-06', '1977-06-06');
```

**Resultado:**
> TABELA: **cadastro_pessoas**

|codigo  |nome               |data_nascimento|salario   |
|:------:|:------------------|:-------------:|:--------:|
| 1      |Pedrinho           |1991-12-25     |1234.56   |
| 3      |Josef Stalin       |1927-12-12     |6521.98   |
| 5      |Cinderela          |1977-06-06     |12341.55  |

Observe que das quatro datas informadas no conjunto, ninguém nasceu na data '1984-03-06' e por razões óbvias nenhum registro será apresentado com essa condição no entanto, nenhum erro ocorrerá na consulta.