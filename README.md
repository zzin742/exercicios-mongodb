# Exercício MongoDB - Catálogo de E-commerce

**Disciplina:** Banco de Dados  
**Curso:** ADS - 2º Semestre  
**Instituição:** UNIFAAT  
**Aluno:** José Henrique Teixeira Luiz  
**RA:** 3225002  

## Objetivo

Compreender a flexibilidade do modelo de documentos e praticar operações CRUD essenciais utilizando o mongosh.

## Cenário

Sistema simplificado de Catálogo de E-commerce com produtos de diferentes categorias.

## Estrutura do Projeto

- `exercicios_mongodb.js` — Todos os comandos CRUD comentados e organizados

## Exercícios

### Exercício 1 — CREATE (Criação e Coleções)
- Criação do banco de dados `loja_virtual`
- Criação da coleção `produtos`
- Inserção de 1 produto com `insertOne()`
- Inserção de múltiplos produtos com `insertMany()`

### Exercício 2 — READ (Consultas e Filtros)
- Listagem de todos os produtos (`find()`)
- Filtro por preço (`$gt: 100`)
- Filtro por categoria (`categoria: "Eletronicos"`)
- Projeção de campos (nome e preço)

### Exercício 3 — UPDATE (Atualização Dinâmica)
- Atualização de preço com `$set` e `updateOne()`
- Adição de campo `estoque` com `updateMany()`
- Marcação de promoção por categoria

### Exercício 4 — DELETE (Exclusão de Dados)
- Remoção de produto específico com `deleteOne()`
- Remoção por categoria com `deleteMany()`

## Como Executar

```bash
mongosh
load("exercicios_mongodb.js")
```
