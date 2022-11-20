# Diagrama de Classe de Domínio

<!-- ![image](https://user-images.githubusercontent.com/83346303/201569791-6b4768ea-123b-4b27-b9e1-6584443aee80.png)-->
![image](https://user-images.githubusercontent.com/83346303/201730381-7d1359ca-a943-4c73-bf93-438a556bf00a.png)
<!-- ![image](https://user-images.githubusercontent.com/83346303/202870022-b3cb9e1d-151e-4e94-9e97-d9dcfbe5fcad.png) -->


## Dicionário de dados: 

<!-- <table border="1" cellpadding="1">
<tr><th>Classe</th><th>Descrição</th></tr>
<tr><th>Locação</th><th>Alugar um veículo solicitado pelo Cliente. Essa classe tens como atributos, data da locação, data da devolução, valor e status, se está aprovado ou negado.
Multiplicidade: Composição de 1..* para 1 cliente, classe locação depende da classe Cliente e associação de 0..* para 1 veículo. </th>
<tr><th>Veículo</th><th>Veículo que o cliente deseja fazer a locação. Teus atributos são placa, modelo, renavam, valor da locação, ano, cor e quilometragem. Associação de 1 veículo para 0..* locações. </th>
<tr><th>Cliente</th><th>Cliente solicita a locação. Teus atributos são CPF, nome, CNH, telefone, email e cartão.</th>
<tr><th>Modelo</th><th>Modelo do veículo escolhido pelo cliente. O atributo é a descrição.</th>
 O Veículo tem 1..* modelos.
</table> -->


<table border="1" cellpadding="1">
<tr><th>Classe</th><th>Descrição</th></tr>
<tr><th>Locação</th><th>Alugar o veículo solicitado pelo Cliente. Essa classe tem como atributos, data da locação, data da devolução, valor e status, se está aprovado ou negado.
 </th>
<tr><th>Veículo</th><th>Veículo que o cliente deseja fazer a locação. Seus atributos são placa, modelo, renavam, valor da locação, ano, cor e quilometragem. </th>
<tr><th>Cliente</th><th>Cliente solicita a locação. Seus atributos são CPF, nome, CNH, telefone, email e cartão.</th>

</table> 


## Multiplicidade: <p>Multiplicidade: Associação de Locação 0..* para 1 Veículo, para locação ser realizada, precisa de no máximo 1 veículo e o veículo pode ser alugado nenhuma, uma ou várias vezes. E associação de 1..* para 1 cliente, a locação é realizada por um único cliente e o cliente realiza nenhuma, uma ou várias locações.  </p>