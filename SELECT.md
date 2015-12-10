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
|12341.55 |Cinderela          |

Perceba que todos os registros da tabela foram retornados, pois não foi utilizado o comando **WHERE** para restrição de registros e também, os dados apresentados estão na mesma ordem solicitada pelo comando sql executado.

* **SELECT com restrição WHERE**

O comando **WHERE** pode ser utilizado junto do comando **SELECT** possibilitando o refinamento dos dados retornados.
Antes de tudo, gostaria de mencionar que o comando **WHERE** deve ser escrito após as menções sobre as tabelas desejadas (após o comando **FROM**). E também que o comando **WHERE** aceita operadores relacionais para comparar e filtrar os dados.

|Operador relacional|Significado|
|:-------:|:------------------|
|= |Igual a|
|<>|Diferente de|
|> |Maior que       |
|< |Menor que        |
|>=|Maior ou igual a|
|<=|Menor ou igual a|

Ao mesmo tempo é possível adicionar várias condições em uma consulta utilizando os operadores lógicos **AND** e **OR** do MySQL.
Dessa forma podemos criar uma única consulta com mais de uma restrição nos possibilitando ainda mais refino dos dados retornados!

**Consulta:**

```sql
SELECT codigo, nome, data_nascimanto, salario
FROM cadastro_pessoas
WHERE salario >= 1259.66;
```

**Resultado:**

|codigo  |nome               |data_nascimento|salario   |
|:------:|:------------------|:-------------:|:--------:|
| 2      |Joãozinho 30       |1999-06-13     |4563.84   |
| 3      |Josef Stalin       |1927-12-12     |6521.98   |
| 4      |Zé Colmeia         |2000-04-05     |1259.66   |
| 5      |Cinderela          |1977-06-06     |12341.55  |

Perceba que o primeiro registro cujo o "codigo" é igual a 1 foi ignorado, isso porque o campo de "salario" que foi comparado na consulta acima possui um valor inferior a 1259.66 (o valor do campo "salario" deste registro ignorado é 1234.56). Logo esse registro e tantos outros serão ignorados pela consulta por não estarem em conformidade com o comando **WHERE** empregado.

Agora se eu modificar apenas um sinal da consulta acima poderei alterar o resultado obtido.
Observe.

**Consulta:**

```sql
SELECT codigo, nome, data_nascimanto, salario
FROM cadastro_pessoas
WHERE salario > 1259.66;
```

**Resultado:**

|codigo  |nome               |data_nascimento|salario   |
|:------:|:------------------|:-------------:|:--------:|
| 2      |Joãozinho 30       |1999-06-13     |4563.84   |
| 3      |Josef Stalin       |1927-12-12     |6521.98   |
| 5      |Cinderela          |1977-06-06     |12341.55  |

A única modificação feita foi o operador relacional que antes era >= (maior ou igual a) para > (maior que). Repare que a consulta retornou menos dados ainda pois neste caso foi solicitado para retornar apenas os registros cujo o salario seja **maior** que 1259.66. nessa situação nem o registro que possui o campo "salario" igual a 1259.66 sera retornado na consulta justamente por ele **não ser maior que 1259.66**.

Esse é um erro muito comum por falta de observação dos operadores relacionais! Então o sinal > (**maior e apenas valores maiores que o comparado**) não é a mesma coisa que >= (**maior ou igual que considera tanto valores superiores ao comparado como um valor igual ao comparado ao mesmo tempo**).