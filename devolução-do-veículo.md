### Enzo Damato - 32125992
# Caso de devolução do veículo
<table border="1" cellpadding="1">
<tr><th>Identificador</th><th>UC005</th>
<tr><th>Nome</th><td>Devolução do veículo </td>
<tr><th>Atores</th><td>Funcionario</td>
<tr><th>Sumário</th><td>Realiza recebimento e inspeção do veículo.</td>
<tr><th>Pré-condição</th><td>Aprovação da locação.</td>
<tr><th>Pós-condição</th><td>N/A</td>
</table>


# Fluxo principal
<table border="1" cellpadding="1">

<tr><th>Funcionario</th><th>Sistema</th>
<tr><th>1. Informa a placa do veículo</th><th></th></tr>
<tr><th></th>  <th>2. Informa as informações da locação</th></tr>
<tr><th>3. Verifica as informações da locação</th>  <th></th></tr>
<tr><th></th>  <th>4. Realiza a cobrança do cartão cadastrado e informa o usuário</th></tr>

</table>

##  Fluxo alternativo - Passo 3 - Danos encontrados durante a inspeção
<table border="1" cellpadding="1">
<tr><th>Funcionario</th><th>Sistema</th></tr>
<tr><th>1.1. Recebe o valor dos danos e informa</th><th></th>
<tr><th></th><th>1.2.  Retorna o valor final e continua do passo #4.</th>
</table>

##  Fluxo alternativo - Passo 3 - Entrega feita com atraso
<table border="1" cellpadding="1">
<tr><th>Funcionario</th><th>Sistema</th></tr>
<tr><th>1.1. Informa o tempo de atraso</th><th></th>
<tr><th></th><th>1.2.  Calcula o valor da multa, retorna o valor final e continua do passo #4.</th>
</table>

## Protótipo


![WhatsApp Image 2022-11-13 at 23 25 19](https://user-images.githubusercontent.com/79601694/201719958-0f579d38-c26f-49d1-8720-26b29a93a0c3.jpeg)
