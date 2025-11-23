# Base de Dados

A base de dados desenvolvida para este projeto tem como objetivo gerir de forma organizada todas as informações relacionadas com o sistema de **aluguer de carros**, incluindo utilizadores, veículos, reservas, pagamentos e manutenções.  
Foi implementada em **SQLite**, por ser leve, integrada e ideal para aplicações de pequena a média escala.

<img src="image-3.png" width="250">

---

## Estrutura Geral

A base de dados é composta por **cinco tabelas principais**:

### 1. `Users`
Armazena os dados dos utilizadores do sistema.  
Campos principais:
- `id` – identificador único do utilizador.  
- `nome` – nome do utilizador.  
- `email` – endereço de e-mail (único).  
- `password` – palavra-passe do utilizador.  
- `is_admin` – define se o utilizador é administrador (`1`) ou cliente (`0`).

---

### 2. `Carros`
Contém os veículos disponíveis para aluguer.  
Campos principais:
- `id` – identificador único do carro.  
- `marca` – fabricante (ex.: Volkswagen, Honda).  
- `modelo` – modelo do carro.  
- `matricula` – matrícula (única).  
- `user_id` – gestor responsável (opcional).  
- `preco_dia` – valor diário de aluguer.  
- `estado` – estado atual do carro (`Alugado`, `Em manutenção`, `Disponível`).  
- `data_inicio`, `data_fim` – datas associadas ao aluguer ou manutenção.

---

### 3. `Reservas`
Regista todas as reservas efetuadas pelos utilizadores.  
Campos principais:
- `id` – identificador da reserva.  
- `user_id` – referência ao utilizador que fez a reserva.  
- `carro_id` – carro reservado.  
- `data_inicio`, `data_fim` – período da reserva.  
- `preco_total` – custo total do aluguer.  
- `estado` – estado da reserva (`pendente`, `confirmada`, `cancelada`).

---

### 4. `Pagamentos`
Guarda os pagamentos associados às reservas.  
Campos principais:
- `id` – identificador do pagamento.  
- `reserva_id` – ligação à reserva correspondente.  
- `valor` – valor pago.  
- `metodo` – forma de pagamento (`cartão`, `mbway`, `dinheiro`).  
- `data_pagamento` – data e hora do pagamento.

---

### 5. `Manutencao`
Regista as intervenções de manutenção efetuadas nos carros.  
Campos principais:
- `id` – identificador da manutenção.  
- `carro_id` – carro associado.  
- `descricao` – descrição do serviço (ex.: troca de óleo, travões).  
- `data` – data da manutenção.

---

## Relacionamentos

Os relacionamentos entre as tabelas são os seguintes:

| _Relação_ | _Descrição_ |
|----------|------------|
| `users` <>`reservas` | Um utilizador pode ter várias reservas. |
| `carros` <> `reservas` | Um carro pode estar associado a várias reservas. |
| `carros` <> `manutencao` | Um carro pode ter vários registos de manutenção. |
| `reservas` <> `pagamentos` | Cada reserva pode ter um ou mais pagamentos. |

Estas relações garantem integridade e permitem consultas cruzadas, como:
- Ver todas as reservas de um cliente específico.  
- Consultar o histórico de manutenção de um carro.  
- Calcular o total faturado num determinado período.

---

## Coerência e Integridade

- Todas as tabelas utilizam **chaves primárias automáticas** (`PRIMARY KEY AUTOINCREMENT`).  
- As **chaves estrangeiras (`FOREIGN KEY`)** asseguram consistência entre utilizadores, carros e reservas.  
- Campos críticos têm **restrições `NOT NULL` e `CHECK`** para impedir inserções inválidas.  
- Datas de início e fim garantem coerência de períodos (`data_fim >= data_inicio`).

---

## Exemplo de Fluxo de Dados

1. Um **utilizador** cria uma reserva (`reservas`) para um **carro**.  
2. Após a confirmação, é registado um **pagamento** (`pagamentos`) com o valor e método utilizados.  
3. O carro muda o seu `estado` para “Alugado” durante o período da reserva.  
4. Quando o carro precisa de revisão, é adicionado um registo em **`manutencao`** e o estado passa para “Em manutenção”.

---

> [!NOTE] 
> A estrutura apresentada corresponde à base de dados final utilizada no projeto.  
> A tabela `sqlite_sequence` é gerada automaticamente pelo SQLite para gerir o valor dos IDs autoincrementados e não é relevante para o modelo lógico do sistema.

---

> [Voltar à página inicial](/PedrooAm/RentACar/wiki#rent-a-car--wiki)