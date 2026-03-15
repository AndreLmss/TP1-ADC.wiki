# Estrutura de Dados

## Cliente
- id (inteiro)
- nome (texto)
- email (texto)
- telefone (texto)

## Produto
- id (inteiro)
- nome (texto)
- categoria (texto)
- preco (decimal)
- stock (inteiro)

## Venda
- id (inteiro)
- id_cliente (inteiro)
- id_produto (inteiro)
- quantidade (inteiro)
- data (texto)
- total (decimal)

## Ticket de Suporte
- id (inteiro)
- id_cliente (inteiro)
- descricao (texto)
- estado (aberto/em análise/resolvido)
- data (texto)

## Utilizador
- id (inteiro)
- username (texto)
- password (texto)
- papel (admin/vendedor/técnico)