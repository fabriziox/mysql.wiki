# SELECT

Este é o comando mais utilizado no banco de dados, pois ele possibilita o resgate dos dados anteriormente inseridos em alguma tabela do banco.

### Sintaxe

```sql
SELECT campo1, campo2, campoN
FROM tabelas
WHERE condições;
```

### Considere a tabela abaixo:


> TABELA: **cadastro_pessoas**

|codigo  |nome               |data_nascimento|salario   |
|:------:|:------------------|:-------------:|:--------:|
| 1      |Pedrinho           |1991-12-25     |1234.56   |
| 2      |Joãozinho 30       |1999-06-13     |4563.84   |
| 3      |Josef Stalin       |1927-12-12     |6521.98   |
| 4      |Zé Colmeia         |2000-04-05     |1259.66   |
| 5      |Cinderela          |1977-06-06     |12341.55  |

Para realizar seleção de dados da tabela acima, precisamos definir quais campos gostaríamos consultar pois devemos informar ao banco quais campos e de quais tabelas esses dados deverão ser consultados.

```sql
SELECT salario, nome
FROM cadastro_pessoas;
```

**Resultado:**
> TABELA: **cadastro_pessoas**

|salario  |nome               |
|:-------:|:------------------|
|1234.56  |Pedrinho           |
|4563.84  |Joãozinho 30       |
|6521.98  |Josef Stalin       |
|1259.66  |Zé Colmeia         |
| 12341.55|Cinderela          |

Perceba que todos os registros da tabela foram retornados, pois não foi utilizado o comando **WHERE** para restrição de registros e também, os dados apresentados estão na mesma ordem solicitada pelo comando sql executado.

* **SELECT com restrição WHERE**

