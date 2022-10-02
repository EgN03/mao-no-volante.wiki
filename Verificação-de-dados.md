### Enrique Granado Novaes - 32107803
# Casos de recebimento da locação
<table border="1" cellpadding="1">
<tr><th>Identificador</th><th>UC002</th>
<tr><th>Nome</th><td>Verifica dados</td>
<tr><th>Atores</th><td>Mão no volante</td>
<tr><th>Sumário</th><td>Recebe a locação do cliente  e verifica os dados.</td>
<tr><th>Pré-condição</th><td>Solicitação do cliente para locação.</td>
<tr><th>Pós-condição</th><td>Solicitação pré aceita e verifica os dados.</td>
</table>


# Fluxo principal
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

# PROTÓTIPO
![image](https://user-images.githubusercontent.com/83346303/193441474-b1e3d1c6-2b1a-4e6d-9b38-0dd1ec4e1d17.png)

