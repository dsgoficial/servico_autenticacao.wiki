# Serviço de Autenticação

## Descrição

Serviço em Node.js e Cliente Web para autenticação de usuários. Sua utilização é necessária para executar os seguintes serviços da DSG:

- [Sistema de Apoio a Produção (SAP)](https://github.com/1cgeo/sap)
- [Gerenciador do FME](https://github.com/1cgeo/gerenciador_fme)

O Serviço de Autenticação somente gerencia a autenticação de usuários (verificação a identidade do usuário). Cada aplicação deve gerenciar a autorização dos usuários (privilégios que são concedidos a determinado usuário ao utilizar uma aplicação).

O Serviço de Autenticação tem as seguintes funcionalidades:
- Criação de usuário: cada usuário pode criar seu próprio acesso, dependendo da autorização de um administrador;
- Atualizar informações: cada usuário pode modificar sua própria informação;
- Modificar senha: cada usuário pode modificar a própria senha;
- Dashboard: acompanhamento gráfico de diversas estatísticas do serviço de autenticação, como usuários, logins por dia, logins por aplicação, usuários logados hoje. Somente usuário com nível de administrador;
- Gerência de usuários: permite o administrador criar usuários, deletar usuários, modificar informações dos usuários. Também permite exportar os dados de múltiplos usuários como CSV;
- Resetar senha e ativar usuários: permite o administrador resetar senhas de usuários (caso tenham esquecido) e ativar usuários que criaram seu próprio login; e
- Gerenciar aplicações: permite o administrador definir que aplicações podem utilizar o Serviço de Autenticação.

## Seções

[[Instalação|Instalação]]

[[Criação de Usuários|Criação de Usuários]]

[[Modificar senha|Modificar senha]]

[[Alterar dados do Usuário|Alterar dados do Usuário]]

[[Opções do Administrador|Opções do Administrador]]
