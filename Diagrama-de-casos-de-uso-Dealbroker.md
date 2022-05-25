![Caso de uso do dealbroker](https://media.discordapp.net/attachments/884563806250995720/979168532338184212/caso_de_uso_dealbroker.png)
***

# Processo dos atores
## Market
Envia cadastro do cliente para validação, fornece relatorio individual de posição, cria carteira de ações, cria conta corrente e fornece quantidade e duração das ações.

***

# Especificação SF001 | Criar cadastro
## Identificação
SF001
## Função
Criar cadastro no market
## Ator(es)
Cliente
## Pré-condição
1. Dados pessoais do cliente.
2. Não ter cadastro em outra plataforma de negociação.
## Pós-condição
Cadastro é realizado com sucesso.
## Fluxo principal
1. Sistema solicita dados pessoais do cliente.
2. Cliente informa os dados solicitados.
3. Sistema envia os dados ao dealbroker para verificar se já existe cadastro em outras plataformas.
4. Cadastro é realizado com sucesso.
## Fluxo secundário [ERR01]
1. Caso já exista outra conta interrompa cadastro.
## Extenções
Nenhuma
## Inclusão
Nenhuma