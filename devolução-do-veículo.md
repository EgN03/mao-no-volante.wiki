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
<tr><th>1. Informa a placa do veículo ao sistema</th><th></th></tr>
<tr><th></th>  <th>2. Informa as informações da locação</th></tr>
<tr><th>3. Verifica as informações da locação e Realiza a <br>inspeção do veiculo, salvando avarias no sistema</th>  <th></th></tr>
<tr><th></th>  <th>4. Realiza a cobrança do cartão cadastrado e informa o usuário</th></tr>

</table>

##  Fluxo alternativo - Passo 2 - Danos encontrados durante a inspeção ou atraso da devolução
<table border="1" cellpadding="1">
<tr><th>Funcionario</th><th>Sistema</th></tr>
<tr><th>1.1. Calcula o valor da multa a ser aplicada e salva no sistema</th><th></th>
<tr><th></th><th>1.2.  Informa valor final e continua do passo #4.</th>
</table>


## Protótipo

![image](https://user-images.githubusercontent.com/79601694/193480896-f49ccd7c-2c25-42ac-a81f-9a3b8c415e9e.png)

