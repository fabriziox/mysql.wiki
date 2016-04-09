# COUNT

O comando COUNT faz a contagem da quantidade de registros resultantes de uma consulta baseadas por um campo qualquer da tabela.

**Consulta:**

```sql
SELECT COUNT(campo1)
FROM tabelas;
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

Pelo tamanho da tabela acima, é fácil observar que existem apenas 5 registros nessa tabela mas vamos imaginar que houvessem 12753 registros! Acredito que em uma breve olhada como você acabou de fazer a pouco, dificilmente você conseguiria contar a quantidade de registros de forma tão rápida assim não é!

Para facilitar as coisas e deixa que o MySQL faça essa contagem pra você e de forma muito mais rápido, execute o comando abaixo.

**Consulta:**

```sql
SELECT COUNT(nome)
FROM cadastro_pessoas;
```

**Resultado:**
> TABELA: **cadastro_pessoas**

|COUNT(nome)|
|:-------:|
|5|

Rápido não foi? A contagem feita pelo MySQL é infinitas vezes mais rápida do que você possa imaginar e tentar. 

No entanto o nome do campo apresentado parece ser um pouco estranho e eu gostaria de poder colocar um nome melhor apropriado para aquele retorno. As invés de exibir COUNT(nome) eu gostaria de exibir algo com mais sentido como QUANTIDADE_TOTAL_DE_REGISTROS. Não ficaria melhor? Mas como fazê-lo?

Nesse caso podemos apelidar o campo de retorno colocando um nome temporário pra ele ou simplesmente um ALIAS.

**Consulta:**

```sql
SELECT COUNT(nome) QUANTIDADE_TOTAL_DE_REGISTROS
FROM cadastro_pessoas;
```

**Resultado:**
> TABELA: **cadastro_pessoas**

|QUANTIDADE_TOTAL_DE_REGISTROS|
|:-------:|
|5|

Ah bem melhor! Agora tem mais sentido exibir um nome que faça sentido para o propósito do retorno exibido pelo banco. Sem mais aqueles nomes esquisitos que somente "OS ESTUDANTES DE MYSQL ENTENDEM".

Perceba como foi fácil apelidar o campo colocando um apelido após o nome do campo. Mas lembre-se das regras de nomes do MySQL como não iniciar nomes com números, nomes com espaços, caracteres especiais e preferencialmente não utilizar acentuações nos nomes de qualquer coisa dentro do MySQL!