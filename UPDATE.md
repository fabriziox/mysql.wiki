# UPDATE

A instrução UPDATE é usada para atualizar registros existentes em uma tabela em um banco de dados MySQL.

**Consulta:**

```sql
UPDATE tabela
SET coluna1 = valor1,
    coluna2 = valor2,
    colunaN = valorN
[WHERE condições de restrição];
```

**Atenção para o comando UPDATE**

Se você escrever um comando UPDATE sem utilizar a condição de restrição WHERE, você estará atualizando **TODOS** os registros da tabela para o comando SQL UPDATE executado. Portanto, para evitar a atualização de todos os registros, é extremamente recomendável a utilização da restrição WHERE utilizando preferencialmente o campo que é a chave primária da tabela executada pelo comando.

**Considere a tabela abaixo:**

> TABELA: **cadastro_pessoas**

|codigo  |nome               |data_nascimento|salario   |
|:------:|:------------------|:-------------:|:--------:|
| 1      |Pedrinho           |1991-12-25     |1234.56   |
| 2      |Joãozinho 30       |1999-06-13     |4563.84   |
| 3      |Josef Stalin       |1927-12-12     |6521.98   |
| 4      |Zé Colmeia         |2000-04-05     |1259.66   |
| 5      |Cinderela          |1977-06-06     |12341.55  |

> ATENÇÃO: Considere que o campo "codigo" da tabela acima seja PRIMARY KEY e AUTO INCREMENT. E nesse caso ela não poderá ser atualizada pelo comando UPDATE.

**Consulta:**

> ATENÇÃO: O comando UPDATE abaixo não possui a restrição WHERE!

```sql
UPDATE cadastro_pessoas
SET nome = "Joana Darc",
    data_nascimento = "1687-04-21",
    salario = 500.00;
```

**Resultado:**

|codigo  |nome               |data_nascimento|salario   |
|:------:|:------------------|:-------------:|:--------:|
| 1      |Joana Darc         |1687-04-21     |500.00    |
| 2      |Joana Darc         |1687-04-21     |500.00    |
| 3      |Joana Darc         |1687-04-21     |500.00    |
| 4      |Joana Darc         |1687-04-21     |500.00    |
| 5      |Joana Darc         |1687-04-21     |500.00    |

Perceba que a ausência do comando de restrição WHERE em um comando UPDATE modificou todos os registros da tabela para os mesmos dados contidos no comando. Dependendo das ferramentas e comandos executados, essa execução se torna irreversível! Muita atenção ao executar o comando UPDATE sem a restrição WHERE!

**Consulta:**

```sql
UPDATE cadastro_pessoas
SET nome = "Pedrinho",
    data_nascimento = "1991-12-25",
    salario = 1234.56
WHERE codigo = 1;
```

**Resultado:**

|codigo  |nome               |data_nascimento|salario   |
|:------:|:------------------|:-------------:|:--------:|
| 1      |Pedrinho           |1991-12-25     |1234.56   |
| 2      |Joana Darc         |1687-04-21     |500.00    |
| 3      |Joana Darc         |1687-04-21     |500.00    |
| 4      |Joana Darc         |1687-04-21     |500.00    |
| 5      |Joana Darc         |1687-04-21     |500.00    |

Agora com a utilização da restrição WHERE, perceba que somente o registro cujo campo codigo igual a 1 teve os dados atualizados conforme o comando UPDATE executado.