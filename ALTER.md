# ALTER TABLE

O comando ALTER TABLE é usado para adicionar, modificar ou excluir colunas de uma tabela. O ALTER TABLE também é usado para renomear uma tabela.

> Considere a tabela cujo o nome é **cadastro_pessoas** e suas colunas são codigo, nome, data_nascimento e salario. É a mesma tabela utilizada para demonstração no CREATE TABLE. 

**Adicionar uma coluna na tabela:**

```sql
ALTER TABLE tabela_teste
  ADD nome_coluna tipo_coluna
    [FIRST | AFTER nome_coluna];
```