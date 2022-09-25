### Enrique Granado Novaes - 32107803
# Casos de recebimento da locação
<table border="1" cellpadding="1">
<tr><th>Identificador</th><th>UC002</th>
<tr><th>Nome</th><td>Verificar os dados</td>
<tr><th>Atores</th><td>Mão no volante</td>
<tr><th>Sumário</th><td>Verifica os dados enviado pelo cliente.</td>
<tr><th>Regras de negócio</th><td></td>
<tr><th>Pré-condição</th><td>Recebe os dados do cliente depois do pré-cadastrado.</td>
<tr><th>Pós-condição</th><td>Aceita a locação e envia um pop-up para o cliente.</td>
</table>

# Fluxo principal
<table border="1" cellpadding="1">
<tr><th>Cliente</th><th>Mão no volante</th></tr>
<tr><th></th><th>1. Verifica se o cliente está apto para efetuar a locação.</th></tr>
</table>


# Fluxo alternativo
<table border="1" cellpadding="1">
<tr><th>Cliente</th><th>Mão no volante</th></tr>
<tr><th></th><th>1.1 Sistema muda status do usuário para bloqueado.</th>
<tr><th></th><th>1.2.	Sistema envia uma mensagem informando a negação da locação e o encerramento do processo.</th>
</table>
