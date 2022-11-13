# Aprova locação

# Caso aprova locação
<table border="1" cellpadding="1">
<tr><th>Identificador</th><th>UC002</th>
<tr><th>Nome</th><td>Aprova locação</td>
<tr><th>Atores</th><td>Funcionário, Sistema.</td>
<tr><th>Sumário</th><td>Recebe a verificação dos dados para fazer a aprovação.</td>
<tr><th>Pré-condição</th><td>Solicitação do cliente para locação.</td>
<tr><th>Pós-condição</th><td>Aprova a locação e entrega o veículo para o cliente</td>
</table>


# Fluxo principal
<table border="1" cellpadding="1">

<tr><th>Funcionário</th><th>Sistema</th></tr>
<tr><th></th><th>1. Sistema mostra a relação das locações.</th>
<tr><th>2. Funcionário escolhe a locação a ser avaliada.</th><th></th>
<tr><th></th><th>3. Sistema mostra os detalhes da reserva e das opções de veículos.</th>
<tr><th>4. Funcionário escolhe o carro e aprova a reserva. </th><th></th>
<tr><th></th><th>5. Sistema manda informações ao cliente.</th>

</table>

# Fluxo alternativo
## Passo 4 - Reprovação por multas acima de duas e/ou dois anos de CNH.
<table border="1" cellpadding="1">
<tr><th>Funcionário</th><th>Sistema</th></tr>
<tr><th></th><th>4.1. Sistema informa o que há de problemas na reserva do veículo</th>
<tr><th>4.2.  Funcionário recusa a locação e informa o cliente. </th><th></th>
</table>

# Fluxo alternativo
## Passo 4 - Se houver alguma avaria com o modelo.
<table border="1" cellpadding="1">
<tr><th>Funcionário</th><th>Sistema</th></tr>
<tr><th></th><th>1. Sistema informa que não há tal modelo do veículo.</th>
<tr><th>2. Funcionário manda email para o cliente informando que não há mais o modelo disponível e oferece um modelo com aluguel superior. </th><th></th>
</table>

# Protótipos
![image](https://user-images.githubusercontent.com/83346303/200745961-54751c00-ec11-4bf9-b652-030863e20f83.png)
<p>1. Funcionário clica em alguma solicitação de locação na relação.</p>

![image](https://user-images.githubusercontent.com/83346303/200746274-e42f1a9f-3d1b-4d55-b0e4-0eff69cede1a.png)
<p>2. Sistema mostra os detalhes do solicitação.</p>
<p>3. Funcionário seleciona o veículo e depois clica em aprovar locação.</p>

![image](https://user-images.githubusercontent.com/83346303/200748029-cd44eb1e-67b0-4e8a-b3b2-b549a9f5e543.png)
<p>4. Locação aprovada.</p>
