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
<tr><th>Cliente</th><th>Mão no volante</th></tr>
<tr><th></th><th>1.1.  Sistema muda status do usuário para bloqueado.</th>
<tr><th></th><th>1.2.  Sistema envia uma mensagem informando a negação da locação e o encerramento do processo.</th>
</table>