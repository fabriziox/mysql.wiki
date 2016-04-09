# AND

A condicional AND é utilizada para testar duas ou mais condições em comandos SELECT, INSERT, UPDATE e DELETE.

O comando AND é um operador de conjunção.

**Consulta:**

```sql
SELECT campo1, campo2, campoN
FROM tabelas
WHERE condição1
AND condição2
...
AND condiçãoX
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
| 6      |Rainha Elizabeth   |1977-06-06     |30000.00  |

Vamos começar por uma simples consulta onde o meu objetivo e trazer alguém que nasceu na data '1977-06-06'. Pois eu pretendo descobrir dos nascidos nesse ano possui o maior salário.

**Consulta:**

```sql
SELECT salario, nome
FROM cadastro_pessoas
WHERE data_nascimento = '1977-06-06'
```

**Resultado:**
> TABELA: **cadastro_pessoas**

|salario  |nome               |
|:-------:|:------------------|
|12341.55 |Cinderela          |
|30000.00 |Rainha Elizabeth   |

Beleza! Eu já tenho as pessoas que nasceram nessa data, mas agora eu quero que o registro contemple ao mesmo tempo a data fornecida e o maior salário.

**Consulta:**

```sql
SELECT salario, nome
FROM cadastro_pessoas
WHERE data_nascimento = '1977-06-06'
AND salario = 30000.00;
```

**Resultado:**
> TABELA: **cadastro_pessoas**

|salario  |nome               |
|:-------:|:------------------|
|30000.00 |Rainha Elizabeth   |

Agora sim! Perceba que a cada condição adicionada a consulta, menor tende ser a quantidade de registros retornados pois os quesitos são maiores e nem todos os registros conseguem atender a todos eles simultaneamente.