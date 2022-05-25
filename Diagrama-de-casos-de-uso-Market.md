![Caso de uso do market](https://media.discordapp.net/attachments/884563806250995720/979162271492214824/caso_uso_market.png)
***

# Processo dos atores
## Dealbroker
Disponibiliza ações, preço de abertura das ações.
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
***

# Especificação SF002 | Criar conta corrente
## Identificação
SF002
## Função
Criar conta corrente do cliente no sistema
## Ator(es)
Nenhum
## Pré-condição
1. Cadastro ter sido realizado.
2. Não possuir outra conta corrente.
## Pós-condição
Conta corrente criada com sucesso.
## Fluxo principal
1. Sistema verifica se existe alguma conta vinculada ao cadastro.
2. Sistema cria uma conta corrente vinculada ao cadastro do cliente.
3. Cliente recebe os dados.
4. Conta corrente é criada.
## Fluxo secundário [ERR02]
1. Caso já exista outra conta interrompa.
## Extenções
Nenhuma
## Inclusão
Nenhuma
***

# Especificação SF003 | Validar cadastro
## Identificação
SF003
## Função
Validar se cadastro do cliente esta correto.
## Ator(es)
Nenhum
## Pré-condição
1. Cadastro ter sido realizado.
## Pós-condição
Cadastro validado.
## Fluxo principal
1. Sistema verifica cadastro.
2. Sistema valida.
## Fluxo secundário [ERR02]
1. Caso cadastro com campos errados, retorne ao cadastro.
## Extenções
Nenhuma
## Inclusão
Nenhuma
***

# Especificação SF004 | Criar ordem de compra
## Identificação
SF004
## Função
Criar ordem de compra e enviar ao dealbroker.
## Ator(es)
1. Cliente
2. Dealbroker
## Pré-condição
1. Cadastro verificado e conta corrente criada.
## Pós-condição
Ordem criada e enviada ao dealbroker.
## Fluxo principal
1. Cliente cria ordem de compra da ação.
2. Market recebe ordem de compra.
3. Market envia a ordem ao dealbroker
## Fluxo secundário [ERR04]
1. Cliente cancela ordem de compra.
## Extenções
Nenhuma
## Inclusão
Nenhuma
***

# Especificação SF005 | Criar ordem de venda
## Identificação
SF005
## Função
Criar ordem de venda e enviar ao dealbroker.
## Ator(es)
1. Cliente
2. Dealbroker
## Pré-condição
1. Cadastro verificado e conta corrente criada.
## Pós-condição
Ordem criada e enviada ao dealbroker.
## Fluxo principal
1. Cliente cria ordem de venda da ação.
2. Market recebe ordem de venda.
3. Market envia a ordem ao dealbroker
## Fluxo secundário [ERR05]
1. Cliente cancela ordem de venda.
## Extenções
Nenhuma
## Inclusão
Nenhuma
***

# Especificação SF006 | Criar carteira de ações
## Identificação
SF006
## Função
Criar carteira de ações do cliente.
## Ator(es)
Nenhum
## Pré-condição
1. Cadastro verificado e conta corrente criada.
## Pós-condição
Carteira de ações criada.
## Fluxo principal
1. Sistema utiliza os dados do cadastro para criar carteira de ações.
2. Sistema cria a carteira de ações.
## Fluxo secundário [ERR06]
Nenhum
## Extenções
Nenhuma
## Inclusão
Nenhuma
***

# Especificação SF007 | Disponibilizar ações
## Identificação
SF007
## Função
Informar ações disponiveis para negociação.
## Ator(es)
Dealbroker
## Pré-condição
1. Ação existe no dealbroker.
## Pós-condição
Ação existe no market.
## Fluxo principal
1. Sistema recebe ações disponiveis no dealbroker.
2. Sistema distribui no market.
## Fluxo secundário [ERR07]
Nenhum
## Extenções
Nenhuma
## Inclusão
Nenhuma
***

# Especificação SF008 | Disponibilizar preço de abertura da ação
## Identificação
SF008
## Função
Informar preço inicial daquela ação.
## Ator(es)
Dealbroker
## Pré-condição
1. Ação existe no dealbroker.
2. Valor inicial já ter sido definido no dealbroker.
## Pós-condição
Valor inicial é definido no market.
## Fluxo principal
1. Sistema recebe valor inicial da determinada ação no dealbroker.
2. Sistema define valor inicial no market.
## Fluxo secundário [ERR08]
Nenhum
## Extenções
Nenhuma
## Inclusão
Nenhuma
***

# Especificação SF009 | Relatorio de posição do cliente
## Identificação
SF009
## Função
Informar ao cliente situação da sua carteira de ações.
## Ator(es)
Nenhum
## Pré-condição
Nenhuma
## Pós-condição
Relatorio é gerado informando situação das carteiras de ações.
## Fluxo principal
1. Sistema cria relatorio com todas as informações da carteira de ações do cliente.
2. Sistema envia relatorio ao cliente.
## Fluxo secundário [ERR09]
Nenhum
## Extenções
Nenhuma
## Inclusão
Nenhuma
***