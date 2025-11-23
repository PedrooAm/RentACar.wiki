# Estrutura do Projeto

Esta secção explica a organização das pastas e ficheiros do Rent A Car.

<img src="image-2.png" width="250">


---

## Bd/

Contém a base de dados principal (`RentACar.db`) e as tabelas necessárias ao sistema.

---

## Services/

Módulos de lógica interna e funcionalidades avançadas.

### GerirReserva.py
- Listar todas as reservas  
- Alterar datas e recalcular preços  
- Cancelar reservas  
- Apenas utilizadores **admin** têm acesso

### adicionar_carros.py
- Permite adicionar novos carros à base de dados   
- Regista marca, modelo, ano, preço/dia e estado  
- Apenas utilizadores **admin** têm acesso

### ver_historico.py
- Consulta o histórico de alugueres  
- Listagem filtrada por utilizador, datas ou carro    

### Carros.py
- Módulo principal do aluguer  
- Funções de:
  - listar carros disponíveis  
  - verificar disponibilidade  
  - criar uma reserva  
  - calcular preço total  
  - alterar estado do veículo  

---

## User/

Módulos responsáveis por toda a interação do utilizador:

### CriarConta.py
- Criação de novos utilizadores  
- Validação de dados  
- Inserção na base de dados  

### LogIn.py
- Autenticação por nome ou email  
- Gestão da sessão ativa  
- Reconhecimento de administradores (is_admin)
---

## AlugarVeiculo.py

Interface/menu do cliente para o processo de aluguer.

Este ficheiro:
- apresenta o menu ao utilizador  
- chama funções do módulo `services/Carros.py`  
- nunca interage diretamente com a BD (tudo é feito pelos services)

---

## rent_a_car.py

O ficheiro principal do sistema.

Responsável por:
- construir o menu principal  
- navegar entre módulos  
- detetar se o user está logado  
- mostrar menus específicos para o admin  
- chamar menus de:
  - criar conta  
  - iniciar sessão  
  - alugar veículo  
  - gestor de reservas (admin)

É o ficheiro que deves executar para iniciar a aplicação.
---

> [Página Seguinte](Base-de-Dados#base-de-dados)

> [Voltar à página inicial](/PedrooAm/RentACar/wiki#rent-a-car--wiki)