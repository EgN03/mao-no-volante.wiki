### Enzo Damato - 32125992
# Caso de devolução do veículo
<table border="1" cellpadding="1">
<tr><th>Identificador</th><th>UC005</th>
<tr><th>Nome</th><td>Devolução do veículo </td>
<tr><th>Atores</th><td>Mão no volante</td>
<tr><th>Sumário</th><td>Realiza recebimento e inspeção do veículo.</td>
<tr><th>Pré-condição</th><td>Solicitação do cliente para locação.</td>
<tr><th>Pós-condição</th><td>Pagamento da locação.</td>
</table>


# Fluxo principal
<table border="1" cellpadding="1">

<tr><th>Cliente</th><th>Mão no volante</th>
<tr><th>1. Retorna o veículo</th><th>2. Realiza a inspeção do veiculo. </th>
<tr><th></th><th>3. Solicita o pagamento.</th></tr>
</table>

##  Fluxo alternativo - Passo 2 - locação negada
<table border="1" cellpadding="1">
<tr><th>Cliente</th><th>Mão no volante</th></tr>
<tr><th></th><th>1.1.  Salva avarías do veiculo no sistema.</th>
<tr><th></th><th>1.2.  Informa valor da multa e continua do passo #3.</th>
</table>


## Protótipo

![image](https://user-images.githubusercontent.com/79601694/193480281-aa0d3fbd-780b-411c-b5dc-6199e031a7e2.png)

