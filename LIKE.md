# LIKE

O comando LIKE é utilizado para realizar buscas baseadas em partes de textos dos campos (colunas) do tipo texto como o VARCHAR.

Você poderá realizar buscas por textos que iniciam com um texto qualquer, que terminam ou que contenham um pedaço de texto.

**Consulta:**

```sql
SELECT campo1, campo2, campo_de_texto
FROM tabelas
WHERE campo_de_texto LIKE 'algum texto qualquer';
```

Diferente do WHERE que exige igualdade ou desigualdade total em relação a um campo de texto por meio dos operadores = e <>, o comando LIKE poderá fazer a consulta utilizando apenas trechos e um texto como parâmetro de busca.

O comando LIKE utiliza de curingas como % e _

O curinga % serve para representar qualquer texto e qualquer quantidade.

Já o curinga _ representará apenas a substituição de um único caractere.

**Considere a tabela abaixo:**

> TABELA: **cadastro_pessoas**

|codigo  |nome               |data_nascimento|salario   |
|:------:|:------------------|:-------------:|:--------:|
| 1      |Pedrinho           |1991-12-25     |1234.56   |
| 2      |Joãozinho 30       |1999-06-13     |4563.84   |
| 3      |Josef Stalin       |1927-12-12     |6521.98   |
| 4      |Zé Colmeia         |2000-04-05     |1259.66   |
| 5      |Cinderela          |1977-06-06     |12341.55  |
| 6      |Joãozinho 90       |1999-06-26     |4000.84   |

Gostaria de retornar todas as pessoa todas as pessoas cujo o nome inicie com 'Jo'.

**Consulta:**

```sql
SELECT salario, nome
FROM cadastro_pessoas
WHERE nome LIKE 'Jo%';
```

**Resultado:**
> TABELA: **cadastro_pessoas**

|salario  |nome               |
|:-------:|:------------------|
|4563.84  |Joãozinho 30       |
|6521.98  |Josef Stalin       |
|4000.84  |Joãozinho 90       |

A construção do LIKE com 'Jo%' significa para retornar todos os registros cujo o nome se inicie com 'Jo' ignorando o que vier posterior a isso.

Agora vamos retornar todas as pessoas cujo o nome termine com 'a'.

**Consulta:**

```sql
SELECT salario, nome
FROM cadastro_pessoas
WHERE nome LIKE '%a';
```

**Resultado:**
> TABELA: **cadastro_pessoas**

|salario  |nome               |
|:-------:|:------------------|
|1259.66  |Zé Colmeia         |
|12341.55 |Cinderela          |

Agora observe a diferença desta construção do LIKE. Nesse caso utilizamos LIKE '%a'. Veja que o curinga % no início ignorará qualquer tipo de caractere desde o início até o momento em que esse nome termine com a letra 'a'. 

Agora vamos realizar a busca por um trecho de texto presente em qualquer lugar do nome.

**Consulta:**

```sql
SELECT salario, nome
FROM cadastro_pessoas
WHERE nome LIKE '%in%';
```

**Resultado:**
> TABELA: **cadastro_pessoas**

|salario  |nome               |
|:-------:|:------------------|
|1234.56  |Pedrinho           |
|4563.84  |Joãozinho 30       |
|6521.98  |Josef Stalin       |
|12341.55 |Cinderela          |
|4000.84  |Joãozinho 90       |

Agora preste muita atenção e observe que todos os registros retornados possuem em algum lugar do texto o conjunto de caracteres 'in'. Quando utilizamos o curinga no início e no fim da busca com o LIKE, queremos dizer que não importa onde esse texto esteja, se no início, no fim ou ainda em qualquer lugar dentro do texto. 

Agora vamos utilizar o LIKE ignorando apenas uma letra.

**Consulta:**

```sql
SELECT salario, nome
FROM cadastro_pessoas
WHERE nome LIKE 'Joãozinho _0';
```

**Resultado:**
> TABELA: **cadastro_pessoas**
|salario  |nome               |
|:-------:|:------------------|
|4563.84  |Joãozinho 30       |
|4000.84  |Joãozinho 90       |

Nesse caso somente o caractere que na busca foi substituído por '_' foi ignorado retornando dois registros muito semelhantes. Você poderá utilizar vários curingas '_' em um mesmo comando LIKE.