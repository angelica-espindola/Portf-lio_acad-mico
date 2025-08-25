# Modelo Entidade-Relacionamento (MER) - Rede de Hotéis

## Descrição do Projeto

Este projeto consiste na elaboração do Modelo Entidade-Relacionamento (MER) para uma Rede de Hotéis, baseado nas regras de negócio fornecidas. O objetivo é modelar o banco de dados que armazenará informações sobre funcionários, unidades, quartos, hóspedes, reservas e pagamentos.

## Regras de Negócio

- **Funcionário**: CPF, nome, telefone, e-mail, login e senha.
- **Hotel**: identificação, nome, categoria, telefone, e-mail e endereço (rua, número, complemento, bairro, CEP, cidade e estado).
- **Quarto**: identificação, número de leitos, tipo (standard, luxo ou suíte), preço da diária e status (disponível, ocupado ou manutenção).
- **Hóspede**: CPF, nome, telefone, e-mail e endereço (rua, número, complemento, bairro, CEP, cidade e estado).
- **Reserva**: identificação, data de entrada, data de saída e status (ativa, cancelada ou concluída).
- **Pagamento**: identificação, forma de pagamento (cartão, pix ou dinheiro), data, valor total e status (pago ou pendente).

## Relacionamentos

- Um hotel possui um ou vários quartos.
- Um ou vários funcionários trabalham em um hotel.
- Um funcionário realiza uma ou várias reservas.
- Um ou vários quartos fazem parte de uma ou várias reservas.
- Um hóspede pode fazer uma ou várias reservas.
- Uma reserva gera um pagamento.

## Itens contemplados no MER

- Entidades
- Atributos
- Relacionamentos
- Cardinalidades
- Chaves primárias
- Chaves estrangeiras