### Gustavo Saad - 32173091
# Caso de uso da Solicitação da Locação
<table border="1" cellpadding="1">
<tr><th>Identificador</th><th>UC001</th>
<tr><th>Nome</th><td>Solicitação da locação.</td>
<tr><th>Atores</th><td>Cliente e Sistema.</td>
<tr><th>Sumário</th><td>Cliente solicita a locação do veículo, Sistema encaminha solicitação para aprovação.</td>
<tr><th>Pré-condição</th><td>Cliente ter cadastro no sistema.</td>
<tr><th>Pós-condição</th><td>Dados enviados para aprovação.</td>
</table>


# Fluxo principal
<table border="1" cellpadding="1">

<tr><th>Cliente</th><th>Sistema</th>
<tr><th>1. Cliente informa que quer realizar uma locação de um veículo.</th>
<tr><th></th><th>2. Sistema disponibiliza tela com opções para log in ou cadastro.</th>
<tr><th>3. Cliente informa CPF e senha e informa que deseja fazer log in.</th>
<tr><th></th><th>4. Sistema verifica dados de login e disponibiliza tela inicial para solicitação da locação.</th>
<tr><th>5. Cliente informa que deseja escolher o veículo.</th>
<tr><th></th><th>6. Sistema mostra modelos de veículos disponíveis.</th>
<tr><th>7. Cliente seleciona o modelo de veículo desejado.</th><th></th>
<tr><th></th><th>8. Sistema volta para a tela de preenchimento dos dados, com a escolha do veículo registrada.</th>
<tr><th>9. Cliente aceita os termos de uso da locação do veículo.</th><th></th>
<tr><th>10. Cliente informa que quer enviar seus dados para análise e aprovação.</th><th></th>
<tr><th></th><th>11. Sistema realiza verificação dos dados e mostra o progresso em tempo real da análise.</th>
</table>

# Fluxo alternativo
## Passo 4 - Informações de log in inválidas.
<table border="1" cellpadding="1">

<tr><th>Cliente</th><th>Sistema</th>
<tr><th></th><th>4.1. Sistema não identifica dados de log in como válidos.</th>
<tr><th></th><th>4.2. Sistema continua na tela de log in e disponibiliza mensagem de erro, indicando que as informações de log in não são válidas.</th>
</table>

# Protótipos
<p> 1. Cliente informa que quer realizar uma locação de um veículo.

![image](https://user-images.githubusercontent.com/99964266/201800677-864f9faf-33a5-407f-8b32-998208a9fd03.png)

<p> 2. Sistema disponibiliza tela com opções para log in ou cadastro.
<p> 3. Cliente informa CPF e senha e informa que deseja fazer log in. 

![image](https://user-images.githubusercontent.com/99964266/201801174-7eb3d129-fb39-4555-9491-b3ae40e6a314.png)
![image](https://user-images.githubusercontent.com/99964266/201801221-359ce181-73e8-4092-84a8-b68e9db69ad4.png)

<p> 4. Sistema verifica dados de login e disponibiliza tela inicial para solicitação da locação.
<p> 5. Cliente informa que deseja escolher o veículo.

![image](https://user-images.githubusercontent.com/99964266/201801486-85abc6e3-1dd6-4d23-ac2e-81746857fef3.png)

<p> 6. Sistema mostra modelos de veículos disponíveis.
<p> 7. Cliente seleciona o modelo de veículo desejado.

![image](https://user-images.githubusercontent.com/99964266/201801677-8c709865-385b-4f04-a491-da508cb4e401.png)

<p> 8. Sistema volta para a tela de preenchimento dos dados, com a escolha do veículo registrada.
<p> 9. Cliente aceita os termos de uso da locação do veículo.
<p> 10. Cliente informa que quer enviar seus dados para análise e aprovação.

![image](https://user-images.githubusercontent.com/99964266/201801862-c5902392-6c5f-4a12-a72f-5ed129bd9c68.png)

<p> 11. Sistema realiza verificação dos dados e mostra o progresso em tempo real da análise.

![image](https://user-images.githubusercontent.com/99964266/201801960-18d51306-8dd1-4cfe-a6a1-a3e61159355f.png)
