# Diagrama de Classe de Domínio

![image](https://user-images.githubusercontent.com/83346303/201569791-6b4768ea-123b-4b27-b9e1-6584443aee80.png)

## Dicionário de dados: 

<table border="1" cellpadding="1">
<tr><th>Classe</th><th>Descrição</th></tr>
<tr><th>Locação</th><th>Alugar um veículo solicitado pelo Cliente. Essa classe tens como atributos, data da locação, data da devolução, valor e status, se está aprovado ou negado.
Multiplicidade: Composição de 1..* para 1 cliente, classe locação depende da classe Cliente e associação de 0..* para 1 veículo. </th>
<tr><th>Veículo</th><th>Veículo que o cliente deseja fazer a locação. Teus atributos são placa, modelo, renavam, valor da locação, ano, cor e quilometragem. Associação de 1 veículo para 0..* locações. </th>
<tr><th>Cliente</th><th>Cliente solicita a locação. Teus atributos são CPF, nome, CNH, telefone, email e cartão.</th>
</table>