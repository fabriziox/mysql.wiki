# LIMIT

O comando LIMIT é utilizado para recuperar registros de uma ou mais tabelas e limitar a quantidade de registros exibidos de acordo com o limite aplicado.

O comando LIMIT não faz nenhum tipo de restrição nos registros, ele apenas limita a quantidade exibida. Não confunda o LIMIT com comandos restritivos.

O LIMIT é muito utilizado para criar uma lista ordenada e exibir uma quantidade deles. Por exemplo: você poderá criar uma lista de registros ordenados dos 10 primeiros alunos da sala baseados por suas notas, nomes e etc.. Mas para isso você deverá utilizar o comando ORDER BY em conjunto.

**Consulta:**

```sql
SELECT campo1, campo2, campoN
FROM tabelas
LIMIT 5;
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

Independente da ordem dos registros, vamos supor que você queira apresentar apenas 3 registros no retorno da sua consulta. 

**Consulta:**

```sql
SELECT codigo, nome, data_nascimento, salario
FROM cadastro_pessoas
LIMIT 3;
```

**Resultado:**
> TABELA: **cadastro_pessoas**

|codigo  |nome               |data_nascimento|salario   |
|:------:|:------------------|:-------------:|:--------:|
| 1      |Pedrinho           |1991-12-25     |1234.56   |
| 2      |Joãozinho 30       |1999-06-13     |4563.84   |
| 3      |Josef Stalin       |1927-12-12     |6521.98   |

E se você limitar os registros e ainda ordená-los por salário, o resultado será o seguinte:

**Consulta:**

```sql
SELECT codigo, nome, data_nascimento, salario
FROM cadastro_pessoas
ORDR BY salario DESC
LIMIT 3;
```

**Resultado:**
> TABELA: **cadastro_pessoas**

|codigo  |nome               |data_nascimento|salario   |
|:------:|:------------------|:-------------:|:--------:|
| 5      |Cinderela          |1977-06-06     |12341.55  |
| 3      |Josef Stalin       |1927-12-12     |6521.98   |
| 2      |Joãozinho 30       |1999-06-13     |4563.84   |

Observe que os registro apresentados foram ordenados pelo campo 'salario' e somente o três primeiros registros foram apresentados.