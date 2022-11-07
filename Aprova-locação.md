# Aprova locação

# Caso aprova locação
<table border="1" cellpadding="1">
<tr><th>Identificador</th><th>UC002</th>
<tr><th>Nome</th><td>Aprova locação</td>
<tr><th>Atores</th><td>Funcionário, Sistema e Cliente</td>
<tr><th>Sumário</th><td>Recebe a verificação dos dados para fazer a aprovação.</td>
<tr><th>Pré-condição</th><td>Solicitação do cliente para locação.</td>
<tr><th>Pós-condição</th><td>Aprova a locação e entrega o veículo para o cliente</td>
</table>


# Fluxo principal EXEMPLOS EXEMPLOS EXEMPLOS EXEMPLOS
<table border="1" cellpadding="1">

<tr><th>Cliente</th><th>Mão no volante</th>
<tr><th></th><th>1. Recebe os dados do cliente e a solicitação da locação do veículo. </th>
<tr><th></th><th>2. Verifica se o cliente está apto para efetuar a locação.</th></tr>
</table>

##  Fluxo alternativo - Passo 2 - locação negada
<table border="1" cellpadding="1">
<tr><th>Funcionário</th><th>Sistema</th></tr>
<tr><th>1. Verifica no sistema a próxima locação aprovada a ser feita.</th><th></th>
<tr><th>2. Funcionário reserva o veículo.</th><th></th>
<tr><th></th><th>3. Bloqueia o veículo no sistema.</th>
<tr><th>4. Verfica no sistema o número do cartão de crédito do cliente.</th><th></th>
<tr><th></th><th>5. O sistema fornece o número do cartão de crédito.</th>
<tr><th>6. Faz a pré-autorização do valor da locação e do seguro.</th><th></th> <!--Faz seguro para cobrir eventuais danos no carro. -->
<tr><th></th><th>7. Contabiliza no sistema a pré-autorização.</th>
<tr><th>8. Aprova a retirada do veículo.</th><th></th>

</table>