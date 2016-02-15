# CREATE

O comando CREATE TABLE permite criar e definir as características de uma nova tabela.

**Comando:**

```sql
CREATE TABLE cadastro_receita_federal
(
    campo1 TIPO [NULL|NOT NULL|AUTO_INCREMENT|PRIMARY KEY],
    campo2 TIPO [NULL|NOT NULL|AUTO_INCREMENT|PRIMARY KEY],
    campoN TIPO [NULL|NOT NULL|AUTO_INCREMENT|PRIMARY KEY]
);
```

> Lembre-se sempre que você só poderá ter uma PRIMARY KEY por tabela.

**Criando uma nova tabela:**

```sql
CREATE TABLE cadastro_pessoas
(
    codigo INTEGER NOT NULL AUTO_INCREMENT PRIMARY KEY,
    nome VARCHAR(200) NOT NULL,
    data_nascimento DATE NOT NULL,
    salario DECIMAL(10, 2) NULL
);
```

**Resultado:**

|codigo  |nome               |data_nascimento|salario   |
|:------:|:------------------|:-------------:|:--------:|
|        |                   |               |          |

Como você acaba de criar uma nova tabela, é certo que ela não possua registro algum ainda. Pois a partir de agora é que você poderá inserir e manipular os dados contidos nesta tabela.