![](https://cdn.discordapp.com/attachments/884563806250995720/978460709681786890/caso_uso_market.drawio.png)
***

# Processo dos atores
## Dealbroker
Disponibiliza ações, preço de abertura, gera relatorio de negocios e relatorio para auditoria, verifica contas abertas em outras plataformas abre e fecha o pregão.
## Market
Valida cadastro do cliente, fornece relatorio individual de posição, cria carteira de ações, cria conta corrente.
## Cliente
Realiza cadastro e cria ordem de compra e venda.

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