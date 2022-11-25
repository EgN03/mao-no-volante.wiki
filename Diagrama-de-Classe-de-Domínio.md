# Diagrama de Classe de Domínio

<!-- ![image](https://user-images.githubusercontent.com/83346303/201569791-6b4768ea-123b-4b27-b9e1-6584443aee80.png)-->
![image](https://user-images.githubusercontent.com/99964266/203879299-4868a143-5d7f-448e-8d3c-a18a2ebcd3fb.png)
<!-- ![image](https://user-images.githubusercontent.com/83346303/202870022-b3cb9e1d-151e-4e94-9e97-d9dcfbe5fcad.png) -->


## Dicionário de dados: 

<table border="1" cellpadding="1">
<tr><th>Classe</th><th>Descrição</th></tr>
<tr><th>Locação</th><th>Alugar o veículo solicitado pelo Cliente. Essa classe tem como atributos, DataRetirada, DataDevolucao, CPFCliente, PlacaCarro, Devolvido e Atraso. Métodos: RealizaLocacao(DataRetirada, CPF, Placa), FinalizaLocacao(DataDevolucao) e AdicionarPagamento().
 </th>
<tr><th>Clientes</th><th>Usuário que deseja fazer a locação do veículo ou **Cliente solicita a locação.** Seus atributos são CPF,senha, nome, CNH, telefone, email e cartão. Métodos: CriaCliente(), ValidaCliente() e Logar(CPF, senha)</th>
<tr><th>Reserva</th><th>Reserva do pedido para aprovação. Seus atrbituos são DataReserva, DiasReservados, CPFCliente e modeloVeiculo. Métodos: registraReserva(CPF, Modelo), ConsultaModelo() e RemoveReserva().</th>
<tr><th>Modelo</th><th>Modelo do veículo escolhido pelo cliente. Os atributos são NomeModeloe PrecoDiaria e os métodos de ConsultaCarro() e RegistraModelo().</th>
<tr><th>Estacionamento</th><th>Classe que representa o estoque de todos os veículos. Não tem atributos. Métodos: ModelosDisponiveis().</th>
<tr><th>Carro</th><th>Carro referente ao modelo escolhido pelo cliente. Os atributos são Placa e Nome. Métodos: ConsultaEstado() e AtualizaEstado().</th>
<tr><th>Estado</th><th>Estado é o status do carro, disponível, ocupado ou em manutenção. Seus atributos são DataDia, Preco e Estado. Não possui métodos.</th>
<tr><th>Pagamento</th><th>Cliente vai realizar o pagamento depois da locação ser finalizada. Seus atributos são CPF, FormaPagamento, DataPagamento, valorLocacao e valorMulta. Métodos: ConsultaLocacao() e CalculaAtraso().</th>

</table> 


## Multiplicidade: <p>Multiplicidade: Associação de Locação 0..* para 1 Veículo, para locação ser realizada, precisa de exatamente 1 veículo e o veículo pode ser alugado nenhuma, uma ou várias vezes. E associação de 0..* para 1 cliente, a locação é realizada por um único cliente e o cliente realiza nenhuma, uma ou várias locações.  (edit estacionamento, relação entre reserva e locação) </p>