# DELETE

A instrução DELETE é usada para apagar um único registro ou vários registros de uma tabela no MySQL.

**Consulta:**

```sql
DELETE FROM tabela
[WHERE condições de restrição];
```

**Atenção para o comando DELETE**

Da mesma forma que o comando UPDATE, se você escrever um comando DELETE sem utilizar a condição de restrição WHERE, você estará excluindo **TODOS** os registros da tabela com o comando SQL DELETE executado. Portanto, para evitar a exclusão de todos os registros, é extremamente recomendável a utilização da restrição WHERE utilizando preferencialmente o campo que é a chave primária da tabela executada pelo comando.

**Considere a tabela abaixo:**

> TABELA: **cadastro_pessoas**

|codigo  |nome               |data_nascimento|salario   |
|:------:|:------------------|:-------------:|:--------:|
| 1      |Pedrinho           |1991-12-25     |1234.56   |
| 2      |Joãozinho 30       |1999-06-13     |4563.84   |
| 3      |Josef Stalin       |1927-12-12     |6521.98   |
| 4      |Zé Colmeia         |2000-04-05     |1259.66   |
| 5      |Cinderela          |1977-06-06     |12341.55  |

**Consulta:**

> ATENÇÃO: O comando DELETE abaixo não possui a restrição WHERE!

```sql
DELETE FROM cadastro_pessoas;
```

**Resultado:**

|codigo  |nome               |data_nascimento|salario   |
|:------:|:------------------|:-------------:|:--------:|

Todos os registros foram excluídos pelo comando DELETE sem a utilização da restrição WHERE.

> Para o próximo exemplo considere a tabela que contém 5 registros!


**Consulta:**

```sql
DELETE FROM cadastro_pessoas
WHERE codigo = 1;
```

**Resultado:**

|codigo  |nome               |data_nascimento|salario   |
|:------:|:------------------|:-------------:|:--------:|
| 2      |Joana Darc         |1687-04-21     |500.00    |
| 3      |Joana Darc         |1687-04-21     |500.00    |
| 4      |Joana Darc         |1687-04-21     |500.00    |
| 5      |Joana Darc         |1687-04-21     |500.00    |

Agora com a utilização da restrição WHERE, perceba que somente o registro cujo campo codigo igual a 1 teve os dados removidos conforme o comando DELETE executado.


