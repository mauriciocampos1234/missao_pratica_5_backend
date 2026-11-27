### `missao_pratica_5_backend`

```md
# Cadastro de Estoque — arquitetura cliente-servidor

## Visão geral

Sistema Java acadêmico para autenticação de operadores, consulta de produtos e registro de movimentos de estoque. O repositório organiza o backend, um cliente de terminal e uma segunda versão de cliente com componentes Swing. A camada servidor usa sockets TCP e persiste dados relacionais via JPA/EclipseLink em SQL Server.

## Componentes e domínio

```text
CadastroClient ou CadastroClientV2
        │ TCP / socket, porta 4321
        ▼
CadastroServer ── uma thread de atendimento por conexão
        │ valida operador e interpreta comandos
        ▼
Controllers JPA ── EntityManager / transações locais
        ▼
Pessoa / PessoaFisica / PessoaJuridica / Produto / Usuario
Compra / Venda ── histórico de movimentos
        │
        ▼
SQL Server (unidade CadastroServerPU)
Pessoa agrega dados cadastrais e se relaciona com um subtipo físico ou jurídico. Produto armazena nome, quantidade e preço de venda. Compra vincula produto, usuário e pessoa jurídica, representando entrada; Venda vincula produto, usuário e pessoa física, representando saída. Os controllers isolam consultas e persistência das entidades.

Protocolo e fluxos
A versão V2 (CadastroThreadV2 e CadastroClientV2) abre uma sessão TCP e autentica o operador consultando login e senha. Após confirmação, aceita L para listar produtos, E para registrar entrada, S para registrar saída e X para encerrar. As movimentações levam IDs de pessoa/produto, quantidade e preço unitário; o servidor verifica existência, tipo de pessoa compatível e, em saídas, estoque suficiente, atualiza a quantidade e persiste uma Compra ou Venda. A lista é enviada como coleção de objetos serializados; uma thread cliente recebe mensagens/listas e as apresenta na área de texto Swing.

Há também um cliente e uma thread legados baseados em linhas de texto (CadastroClient/CadastroThread), cujo fluxo é diferente e não deve ser considerado intercambiável com o protocolo V2. Os pares cliente/servidor precisam corresponder à mesma versão do protocolo.

Tecnologias
Java, TCP/IP com ServerSocket, Socket e uma thread de atendimento por conexão.
ObjectInputStream/ObjectOutputStream na versão V2; streams de texto na implementação anterior.
Swing para janela de mensagens na versão V2; comandos fornecidos pelo console.
JPA 2.2 com EclipseLink, EntityManager e unidade de persistência local.
SQL Server via driver JDBC Microsoft, configurado em CadastroServer/src/META-INF/persistence.xml.
Projetos NetBeans/Ant separados: CadastroClient, CadastroClientV2 e CadastroServer.
Estrutura
CadastroClient/src: cliente de terminal com protocolo textual legado.
CadastroClientV2/src: cliente V2 e recepção assíncrona de respostas.
CadastroServer/src/cadastroserver: servidor TCP e threads de protocolo.
CadastroServer/src/controller: controllers de produto, pessoa, usuário, compra e venda.
CadastroServer/src/model: entidades JPA e relacionamentos.
CadastroServer/src/META-INF/persistence.xml: mapeamento da unidade e conexão.
Relatório Procedimentos 1 e 2.pdf: registro documental dos procedimentos.
Limites de implementação
A conexão ao banco é configurada estaticamente e deve ser externalizada em implantação real. O socket e a serialização de objetos não fornecem, por si, criptografia ou compatibilidade de protocolo. No fluxo de movimentação, a alteração do estoque e a persistência da compra/venda são operações separadas; não há uma transação única de negócio demonstrada para ambas. O desenho demonstra comunicação, camadas JPA e regras básicas de estoque, mas não declara controles operacionais de produção, escalabilidade ou segurança de transporte.
