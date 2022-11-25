# Diagrama de Classe de Domínio

<!-- ![image](https://user-images.githubusercontent.com/83346303/201569791-6b4768ea-123b-4b27-b9e1-6584443aee80.png)-->
![image](https://user-images.githubusercontent.com/99964266/204040920-3e079c4a-1cec-435a-9a02-25f181b857e5.png)
<!-- ![image](https://user-images.githubusercontent.com/83346303/202870022-b3cb9e1d-151e-4e94-9e97-d9dcfbe5fcad.png) -->


## Dicionário de dados: 

<table border="1" cellpadding="1">
<tr><th>Classe</th><th>Descrição</th></tr>
<tr><th>Locação</th><th>Alugar o veículo solicitado pelo Cliente. Essa classe tem como atributos, DataRetirada, DataDevolucao, CPFCliente, PlacaCarro, Devolvido e Atraso. Métodos: RealizaLocacao(DataRetirada, CPF, Placa), FinalizaLocacao(DataDevolucao) e AdicionarPagamento().
 </th>
<tr><th>Clientes</th><th>Usuário que deseja fazer a locação do veículo. Seus atributos são CPF,senha, nome, CNH, telefone, email e cartão. Métodos: CriaCliente(), ValidaCliente() e Logar(CPF, senha)</th>
<tr><th>Reserva</th><th>Reserva do pedido para aprovação. Seus atrbituos são DataReserva, DiasReservados, CPFCliente e modeloVeiculo. Métodos: registraReserva(CPF, Modelo), ConsultaModelo() e RemoveReserva().</th>
<tr><th>Modelo</th><th>Modelo do veículo escolhido pelo cliente. Os atributos são NomeModeloe PrecoDiaria e os métodos de ConsultaCarro() e RegistraModelo().</th>
<tr><th>Estacionamento</th><th>Classe que representa o estoque de todos os veículos. Não tem atributos. Métodos: ModelosDisponiveis().</th>
<tr><th>Carro</th><th>Carro referente ao modelo escolhido pelo cliente. Os atributos são Placa e Nome. Métodos: ConsultaEstado() e AtualizaEstado().</th>
<tr><th>Estado</th><th>Estado é o status do carro, disponível, ocupado ou em manutenção. Seus atributos são DataDia, Preco e Estado. Não possui métodos.</th>
<tr><th>Pagamento</th><th>Cliente vai realizar o pagamento depois da locação ser finalizada. Seus atributos são CPF, FormaPagamento, DataPagamento, valorLocacao e valorMulta. Métodos: ConsultaLocacao() e CalculaAtraso().</th>

</table> 


## Multiplicidade: 
<table border="1" cellpadding="1">
<tr><th>Classe</th><th>Multiplicidade</th>
<tr><th>Locação</th><th>Associação para 1 Carro, 1 Cliente e 1 Reserva. Cada locação, para ser realizada, precisa estar associada a um veículo, cliente e reserva. Associação para 0..1 Pagamento, O pagamento é realizado no final do processo de locação, ou seja, há um momento no tempo de vida da classe em que a locação não possui pagamento.</th>
<tr><th>Cliente</th><th>Associação de 0..* Reservas e 0..* Locações, o cliente cadastrado no sistema é permitido ter divérsas reservas e locações ou até nenhuma.</th>
<tr><th>Reserva</th><th>Associado a 1 Cliente e a 1 Modelo, ou seja, além de não ser permitido haver mais de um por classe, no momento de criação da reserva, tais dados são dados como parâmetro, ou seja, são necessários no momento de criação da reserva.</th>
<tr><th>Modelo</th><th>Associado a 1 Estacionamento, a 0..* Reservas e a 1..* Carros, Para o modelo existir no sistema, é necessário haver pelo menos um carro e que tal veículo(s) esteja no estacionamento. Além disso, tal modelo pode estar ter sido reservado diversas ou nenhuma vez.</th>
<tr><th>Estacionamento</th><th>Associado a 0..* Modelos, para a existência de um modelo de veículo no sistema, é necessário antes a existência do estacionamento, ou seja, pode estar assiciado, em algum momento, a zero modelos.</th>
<tr><th>Carro</th><th>Associado a 1..* Estados, 0..* Locações e a 1 Modelo, cada veículo pode estar associado a apenas um modelo, quando adicionado no sistema possui apenas um estado e pode estar associado a muitas ou zero locações.</th>
<tr><th>Estado</th><th>Associado a 1 carro, cada estado pertence a somente um carro.</th>
<tr><th>Pagamento</th><th>Associado a 1 locação, para haver pagamento é necessário o registro de uma locação.</th>