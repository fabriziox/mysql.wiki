# INSERT

A declaração INSERT é utilizado para inserir um único registro ou vários registros em uma tabela no MySQL.

**Consulta:**

```sql
INSERT INTO tabela
(coluna1, coluna2, colunaN)
VALUES
(valor1, valor2, valorN);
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

> ATENÇÃO: Considere que o campo "codigo" da tabela acima seja PRIMARY KEY e AUTO INCREMENT.

**Exemplo:**

```sql
INSERT INTO cadastro_pessoas
(nome, data_nascimento, salario)
VALUES
('Eustáquio da Silva', '2000-12-25', 7894.56);
```

> ATENÇÃO: A formatação padrão do MySQL para data é 'AAAA-MM-DD'.

**Resultado:**

|codigo  |nome               |data_nascimento|salario   |
|:------:|:------------------|:-------------:|:--------:|
| 1      |Pedrinho           |1991-12-25     |1234.56   |
| 2      |Joãozinho 30       |1999-06-13     |4563.84   |
| 3      |Josef Stalin       |1927-12-12     |6521.98   |
| 4      |Zé Colmeia         |2000-04-05     |1259.66   |
| 5      |Cinderela          |1977-06-06     |12341.55  |
| 6      |Eustáquio da Silva |2000-12-25     |7894.56   |

Após realizar uma consulta novamente na tabela **cadastro_pessoas**, perceba que um novo registro foi adicionado. Nesse caso o registro cujo o campo **codigo** é igual a 6.
