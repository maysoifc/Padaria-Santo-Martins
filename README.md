# PADARIA MARTINS

**Documentação do Projeto Integrador**

**Curso:** Técnico em Desenvolvimento de Sistemas para a Internet
Integrado ao Ensino Médio\
**Instituição:** IFC --- Campus Araquari\
**Turma:** 3INFO1-2026\
**Professor:** Marco André Mendes\
**Equipe:**
- [Bruno Martins](github.com/martinsbruno2008)
- [Jeana Carla Rodrigues](github.com/)
- [Jeovana Roberta Rodrigues](github.com/Jeovanagvf)
- [Mayara da Silva Oliveira](github.com/maysoifc)

**Links do projeto:**
-   [Documentação (esse documento)](https://github.com/maysoifc/Padaria-Santo-Martins.git)
-   Backend: [Repositório](https://github.com/maysoifc/padaria-bancodados.git) e [Publicação](https://backend-padaria.class.fabricadesoftware.ifc.edu.br/admin/)
-   Frontend: [Repositório](https://github.com/maysoifc/padaria-martins.git) e [Publicação](https://frontend-padaria.class.fabricadesoftware.ifc.edu.br/)
- Frontend admin:[Publicação](https://frontend-padaria.class.fabricadesoftware.ifc.edu.br/admin/login)
- Usuário admin: admin@admin.com
- Senha: admin123
- Usuaário cliente: ed8@gmail.com
- Senha: !Ed123
**Planilha de acompanhamento:** [Acessar
planilha](https://docs.google.com/spreadsheets/d/1bSb1-S9qOf46fNH8quyoFpcjcTuBMj_EdSPchOuFULY/edit?usp=sharing)

------------------------------------------------------------------------

## 1. Desenvolvimento

### 1.1 Modelo de sistema escolhido: Ponto de Vendas (PDV)

O sistema da Padaria Martins foi concebido com referência ao modelo de
Ponto de Vendas (PDV), uma solução utilizada para registrar operações
comerciais, organizar informações de produtos e apoiar o acompanhamento
das atividades de um estabelecimento.

No contexto deste projeto, a aplicação web reúne uma área destinada aos
clientes e uma área administrativa. A proposta contempla a apresentação
da padaria, a consulta de produtos, o relacionamento com os clientes, o
registro de compras e encomendas e o gerenciamento de informações do
estabelecimento.

Entre as funcionalidades previstas e documentadas estão:

-   Cadastro e gerenciamento de produtos e categorias.
-   Consulta de cardápio e detalhes dos produtos.
-   Registro e acompanhamento de compras e encomendas.
-   Gerenciamento de usuários e autenticação.
-   Consulta de avaliações e produtos favoritos.
-   Recursos de fidelidade, como selos, cupons e prêmios.
-   Gerenciamento administrativo de produtos, compras, usuários e
    cupons.
-   Indicadores e informações administrativas disponibilizados pelo
    backend.

**Motivo da escolha:** o modelo PDV foi escolhido por estar relacionado
às necessidades de um comércio fictício, que precisa organizar produtos,
vendas e relacionamento com clientes. A aplicação busca centralizar
essas informações e oferecer interfaces distintas para clientes e
administradores.

**Exemplo de aplicação:** o cliente consulta o cardápio, escolhe
produtos, realiza uma compra ou monta uma encomenda e acompanha as
informações disponíveis em sua conta. O administrador utiliza o painel
para consultar e gerenciar os dados que as funcionalidades
administrativas disponibilizam.

## 2. Situação-problema

### 2.1 Introdução

A Padaria Martins é apresentada como um estabelecimento de bairro que
atende clientes com produtos de panificação, confeitaria, salgados e
bebidas. Com o crescimento das atividades, torna-se importante organizar
as informações dos produtos, os pedidos, os clientes e as operações
administrativas.

### 2.2 Problema identificado

A ausência de um sistema centralizado pode dificultar a consulta de
produtos, a atualização das informações do cardápio, o registro de
compras e encomendas e o acompanhamento do relacionamento com os
clientes.

Quando essas atividades são realizadas por anotações ou controles
separados, podem ocorrer divergências de informações, retrabalho,
dificuldade para localizar pedidos e falta de visão consolidada sobre os
produtos e as operações.

Também é importante que as informações apresentadas ao cliente estejam
alinhadas aos dados utilizados pela administração, evitando diferenças
entre o catálogo público, os pedidos registrados e os dados mantidos no
sistema.

### 2.3 Consequências

Entre as dificuldades que a aplicação pretende reduzir estão:

-   Dificuldade de consultar produtos, categorias, preços e avaliações
    em um único local.
-   Dependência de atendimento manual para conhecer o cardápio e iniciar
    pedidos.
-   Dificuldade de organizar os dados de compras e encomendas.
-   Falta de centralização dos dados cadastrais dos clientes.
-   Dificuldade de acompanhar benefícios, cupons e selos de fidelidade.
-   Necessidade de separar o acesso dos clientes das operações
    administrativas.

### 2.4 Conclusão

A aplicação web da Padaria Martins busca informatizar parte desses
processos, oferecendo uma interface de consulta e compra aos clientes e
ferramentas administrativas para gerenciamento das informações. A
solução deve reduzir tarefas manuais, melhorar a organização dos dados e
facilitar o acesso às funcionalidades conforme o perfil de utilização.

## 3. Descrição da proposta

O projeto consiste no desenvolvimento de uma aplicação web para a
Padaria Martins, composta por uma interface destinada aos clientes e por
uma área administrativa.

Na área do cliente, a aplicação disponibiliza página inicial,
apresentação institucional, cardápio, categorias, detalhes de produtos,
avaliações, favoritos, carrinho, checkout, encomendas e recursos de
fidelidade. Também contempla áreas de perfil, histórico e carteira,
conforme as funcionalidades documentadas nos componentes enviados.

Na área administrativa, o sistema apresenta um painel separado, com
autenticação e recursos de gerenciamento. Os arquivos enviados
documentam funcionalidades relacionadas a produtos, compras, usuários e
cupons, além de elementos de navegação e indicadores administrativos.

A solução utiliza Vue.js no frontend e Django com Django REST Framework
no backend, conforme os códigos-fonte documentados. A comunicação entre
as partes ocorre por meio de requisições à API.

### 3.1 Perfis e contextos de utilização

-   **Usuário comum (cliente):** pessoa que utiliza as funcionalidades
    destinadas aos clientes, como consultar produtos, realizar compras,
    acompanhar pedidos e acessar os recursos vinculados à própria conta.
-   **Administrador:** usuário autorizado a acessar a área
    administrativa. No backend, esse acesso é verificado por `is_staff`
    ou `is_superuser`.

Não implementamos um perfil específico de visitante; desenvolvemos o
sistema com usuários comuns e administradores.

### 3.2 Objetivos da aplicação

-   Disponibilizar informações da padaria e de seus produtos.
-   Facilitar a navegação e a consulta do cardápio.
-   Permitir o registro e a consulta de compras e encomendas.
-   Oferecer uma área de conta para o cliente.
-   Disponibilizar recursos de avaliação e fidelidade.
-   Separar as funcionalidades administrativas das funcionalidades do
    cliente.
-   Manter os dados da aplicação centralizados no backend.

### 3.3 Interface e identidade visual

A interface utiliza uma identidade visual artesanal e acolhedora, com
tons de marrom, dourado, creme e bege, tipografia serifada em títulos,
elementos arredondados e imagens relacionadas à panificação e
confeitaria.

As telas de login, cadastro, página inicial, cardápio, produto,
carrinho, checkout, encomendas e perfil seguem essa identidade. A
navegação deve se adaptar a diferentes tamanhos de tela, com atenção à
utilização em dispositivos móveis.

Os detalhes de cada tela e componente estão descritos na **PARTE I ---
ÁREA DO CLIENTE** e na **PARTE II --- ÁREA ADMINISTRATIVA**.

## 4. Modelagem de dados

A modelagem de dados representa as informações necessárias para
organizar usuários, produtos, compras e recursos relacionados ao
funcionamento da Padaria Martins.

### 4.1 Diagrama Entidade-Relacionamento (DER)

O DER deve representar as entidades do sistema, suas chaves primárias
(PK), chaves estrangeiras (FK) e cardinalidades.

![Diagrama Entidade-Relacionamento (DER) da Padaria Martins](imagens/der-padaria-martins.png)


O modelo conceitual inicialmente apresentado no projeto inclui Perfil,
Usuario, Venda_Encomenda, Produto, Item_venda, Insumo e Ficha_Tecnica. O
backend Django documentado posteriormente apresenta modelos efetivamente
implementados, como Categoria, Produto, Avaliacao, Compra, ItemCompra,
CarteiraFidelidade e CupomFidelidade, além do modelo personalizado
Usuario.

A equipe deve manter o diagrama atualizado de acordo com os modelos
realmente utilizados no banco de dados. Não se deve apresentar como
implementada uma entidade que ainda exista apenas na proposta inicial.

### 4.2 Descrição das entidades

**Perfil:** entidade prevista no modelo inicial para representar níveis
de acesso. A implementação enviada utiliza os atributos de autorização
do Django (`is_staff`, `is_superuser` e `is_active`); não foi
apresentado um model `Perfil` independente.

**Usuario:** armazena os dados da conta. O model personalizado enviado
estende `AbstractUser`, utiliza e-mail único como identificador de
autenticação e permite armazenar foto de perfil no Cloudinary.

**Categoria:** organiza os produtos em grupos para facilitar a consulta
do cardápio.

**Produto:** representa os itens comercializados, com informações como
nome, descrição, preço, categoria, imagem e demais campos definidos no
model.

**Avaliacao:** registra avaliações associadas a produtos e usuários.

**Compra:** representa o registro principal de uma compra, relacionando
o usuário aos dados da transação.

**ItemCompra:** registra os produtos e quantidades que compõem uma
compra, preservando os dados pertinentes ao item.

**CarteiraFidelidade:** reúne informações da carteira de fidelidade do
usuário.

**CupomFidelidade:** representa cupons associados às regras do programa
de fidelidade.

**Insumo e Ficha_Tecnica:** entidades previstas no modelo conceitual
inicial para controle de matéria-prima e composição dos produtos. A
implementação dessas entidades não foi comprovada pelos arquivos de
backend fornecidos.

### 4.3 Principais relacionamentos

-   **Usuario x Compra:** um usuário pode possuir várias compras; cada
    compra está associada ao usuário correspondente.
-   **Compra x ItemCompra:** uma compra pode possuir vários itens; cada
    item pertence a uma compra.
-   **Produto x ItemCompra:** um produto pode aparecer em diferentes
    itens de compra.
-   **Produto x Categoria:** os produtos são organizados por categorias
    conforme a estrutura definida no model e serializer.
-   **Usuario x Avaliacao:** as avaliações são associadas ao usuário que
    as registrou.
-   **Produto x Avaliacao:** um produto pode receber avaliações de
    usuários.
-   **Usuario x CarteiraFidelidade:** a carteira está associada ao
    usuário.
-   **CarteiraFidelidade x CupomFidelidade:** os cupons são relacionados
    à carteira e às regras de fidelidade implementadas.

As cardinalidades exatas devem ser conferidas no DER e nos campos
`ForeignKey`, `OneToOneField` ou `ManyToManyField` dos models. A
descrição textual não substitui a conferência do código e do diagrama.

## 5. Regras de negócio

As regras de negócio estão organizadas por fluxo e funcionalidade. A
numeração original foi preservada.

**RN10 --- Quantidade de produtos:** A quantidade de um produto
adicionada ao carrinho deve ser maior que zero. **RN11 --- Cálculo do
subtotal:** O subtotal de cada item deve corresponder ao preço unitário
aplicado à compra multiplicado pela quantidade selecionada. **RN12 ---
Cálculo do total:** O total da compra deve considerar somente os itens
selecionados no carrinho e os descontos válidos aplicados ao pedido.
**RN13 --- Seleção de itens:** Somente os produtos marcados para compra
devem ser encaminhados para a finalização do pedido. **RN14 ---
Validação de cupom:** Um cupom somente poderá reduzir o valor do pedido
quando estiver válido e atender às condições de utilização cadastradas.
**RN15 --- Forma de pagamento:** O cliente deverá selecionar uma forma
de pagamento antes de avançar para a confirmação do pedido. **RN16 ---
Confirmação de pagamento:** A geração de um código PIX não significa,
por si só, que o pagamento foi efetuado. A confirmação deverá ocorrer a
partir do retorno do serviço de pagamento integrado. **RN17 --- Dados do
pedido:** Antes da confirmação, o cliente deverá poder revisar os dados,
os produtos, os valores e a modalidade de recebimento. **RN18 ---
Atualização dos valores:** Qualquer alteração na quantidade, seleção de
produtos ou aplicação de desconto deverá atualizar os valores
apresentados no carrinho e no resumo do pedido. **RN19 --- Carrinho sem
seleção:** O cliente somente poderá avançar para a finalização quando
houver pelo menos um produto selecionado. Se nenhum produto estiver
selecionado, o total considerado deverá permanecer em R\$ 0,00 e o botão
"Continuar" deverá ficar desabilitado. **RN20 --- Carrinho vazio:**
Quando não houver produtos adicionados, o sistema deverá apresentar o
estado vazio do carrinho e oferecer um acesso para explorar o cardápio.
**RN21 --- Seleção de produtos:** Somente os produtos selecionados pelo
cliente devem compor o resumo da encomenda. **RN22 --- Atualização do
resumo:** Sempre que um produto for selecionado ou desmarcado, a
quantidade de itens e o valor total apresentados no resumo devem ser
atualizados. **RN23 --- Cálculo do valor da seleção:** O valor
apresentado no resumo deve corresponder à soma dos valores dos produtos
selecionados, considerando as quantidades e os preços aplicáveis. **RN24
--- Continuidade da montagem:** O cliente somente poderá avançar quando
existir ao menos um produto selecionado para a encomenda. Caso não haja
itens selecionados, o sistema deverá impedir o avanço e orientar o
cliente a escolher produtos. **RN25 --- Busca e categorias:** A pesquisa
e o filtro por categoria devem atualizar a listagem sem alterar
indevidamente os produtos que já foram selecionados para a encomenda.
**RN26 --- Conferência da encomenda:** Antes de preencher os dados de
retirada, o sistema deverá apresentar os produtos selecionados, suas
quantidades, subtotais e o total calculado. **RN27 --- Dados para
retirada:** Para registrar a encomenda, deverão ser informados os dados
solicitados para identificação e agendamento da retirada: nome,
telefone, data e horário. **RN28 --- Horário de funcionamento para
retirada:** A interface informa que a retirada na loja funciona todos os
dias, das 06h às 22h. A seleção de horário deverá respeitar o período de
atendimento configurado pela padaria. **RN29 --- Forma de pagamento
obrigatória:** O cliente deverá selecionar PIX ou cartão antes de
avançar para a revisão final. **RN30 --- Persistência dos dados entre
etapas:** Os produtos selecionados, os dados para retirada e a forma de
pagamento deverão ser preservados durante a navegação entre as etapas,
inclusive quando o cliente retornar para editar informações. **RN31 ---
Revisão antes da confirmação:** O sistema deverá disponibilizar uma
etapa para conferência dos dados e permitir a edição das informações
antes do registro da encomenda. **RN32 --- Registro da encomenda:** A
encomenda somente deverá ser registrada após a ação de confirmação do
cliente na etapa final. **RN33 --- Situação inicial da encomenda:** Após
o registro, a interface deverá informar que a encomenda foi registrada e
apresentar sua situação. O registro não poderá ser interpretado
automaticamente como confirmação do pagamento ou conclusão da
preparação. **RN34 --- Exibição dos dados confirmados:** A tela de
sucesso deverá apresentar os dados principais que foram informados e
confirmados pelo cliente, incluindo retirada, pagamento e valor total.
**RN35 --- Retorno ao início:** A tela de sucesso deverá oferecer uma
opção para retornar à página inicial da aplicação. **RN36 --- Acesso aos
dados da conta:** O cliente deverá visualizar apenas os dados de perfil
associados à própria conta autenticada. **RN37 --- Atualização da
foto:** A foto de perfil deverá ser atualizada somente após a seleção
válida de uma nova imagem e a confirmação de seu armazenamento. **RN38
--- Favoritos por usuário:** Cada lista de favoritos deverá estar
vinculada ao usuário correspondente, impedindo que alterações de um
cliente modifiquem a lista de outro. **RN39 --- Recompra com preço
vigente:** A ação "Comprar novamente" deverá adicionar o produto ao
carrinho considerando o preço e a disponibilidade atuais, e não
necessariamente os valores da compra anterior. **RN40 --- Elegibilidade
para avaliação:** A avaliação deverá estar vinculada a um produto
efetivamente comprado pelo cliente, conforme as regras de negócio da
aplicação. **RN41 --- Uma avaliação editável por registro de compra e
produto:** Quando a aplicação permitir apenas uma avaliação por produto
em cada compra, uma nova avaliação deverá ser bloqueada caso já exista
registro correspondente; nesse caso, deverá ser oferecida a edição.
**RN42 --- Histórico individual:** O cliente deverá consultar somente os
pedidos associados à sua própria conta. **RN43 --- Separação das
situações de cupom:** Os cupons deverão ser classificados de acordo com
sua situação, distinguindo prêmios disponíveis de prêmios já utilizados.
**RN44 --- Uso único do prêmio:** Um cupom marcado como utilizado não
poderá ser resgatado novamente, salvo se uma regra promocional
específica determinar outra condição. **RN45 --- Validade do cupom:**
Quando houver data de validade cadastrada, o sistema deverá impedir o
resgate após o vencimento. Quando não houver validade informada, a
interface deverá apresentar essa ausência sem inventar uma data. **RN46
--- Integridade do código:** Cada código de prêmio deverá identificar o
cupom correspondente e ser validado antes de registrar o resgate. **RN47
--- Cópia de código disponível:** A ação de copiar deverá ser
disponibilizada para códigos que possam ser utilizados e não deverá
alterar a situação do cupom. **RN48 --- Contadores dinâmicos:** Os
números exibidos nos cartões e atalhos do perfil deverão refletir os
dados associados ao cliente e ser atualizados após alterações
relevantes. **RN49 --- Avaliações especiais:** Somente avaliações
autorizadas para exibição pública deverão aparecer na área de avaliações
especiais. **RN50 --- Valor mínimo para selo:** Cada compra válida com
valor igual ou superior a R\$ 20,00 concede 1 selo ao cliente. **RN51
--- Confirmação do pagamento:** O selo somente será concedido após a
confirmação do pagamento da compra. Pedidos pendentes, cancelados ou não
pagos não geram selo. **RN52 --- Meta da cartela:** A cartela é
concluída ao atingir 10 selos válidos. O sistema deverá atualizar o
contador e o progresso conforme os selos forem concedidos. **RN53 ---
Recompensa aleatória:** Ao completar a cartela, o cliente receberá uma
recompensa escolhida aleatoriamente entre as recompensas elegíveis e
ativas. Não deverá ser permitido ao cliente escolher ou trocar o prêmio,
salvo se houver campanha específica configurada. **RN54 --- Código
individual do prêmio:** Cada recompensa gerada deverá possuir código
único, vinculado ao cliente e ao benefício correspondente. **RN55 ---
Resgate de produto gratuito na loja:** Cupons que concedem comida ou
produto grátis deverão ser resgatados presencialmente. O cliente deverá
apresentar o código na loja e o atendente deverá validá-lo antes de
entregar o produto. **RN56 --- Aplicação de cupons de desconto:** Cupons
que concedem desconto em dinheiro ou percentual poderão ser utilizados
em compras na loja física e no aplicativo, desde que estejam válidos e
atendam às condições cadastradas. **RN57 --- Cupons não aplicáveis a
encomendas:** Nenhum cupom de desconto deverá ser aplicado a pedidos
classificados como encomenda. A validação deverá bloquear a aplicação e
informar que o benefício não é válido para encomendas. **RN58 ---
Separação por tipo de recompensa:** O sistema deverá distinguir cupom de
produto grátis de cupom de desconto, exibindo instruções de uso
específicas para cada tipo. **RN59 --- Uso único:** Um cupom resgatado
deverá ser marcado como utilizado e não poderá ser reutilizado. **RN60
--- Validação antes do benefício:** A apresentação ou cópia do código
não garante o benefício. A concessão do produto ou aplicação do desconto
dependerá da validação do código e de suas condições no momento do
resgate. **RN61 --- Cartão principal:** O cliente poderá definir um dos
cartões cadastrados como principal. Essa escolha deverá ser refletida na
interface e considerada como opção padrão nas próximas compras com
cartão, sem impedir a seleção de outro cartão. **RN62 --- Dados
mascarados do cartão:** A consulta da carteira deverá exibir somente os
dados necessários à identificação do cartão, incluindo bandeira, últimos
quatro dígitos, titular e validade. O número completo e o CVV não
deverão ser apresentados após o cadastro. **RN63 --- Não armazenamento
do CVV:** O CVV não deverá ser armazenado pelo sistema. Em ambiente
real, os dados do cartão deverão ser tratados por provedor de pagamento
compatível com os requisitos de segurança aplicáveis. **RN64 --- Remoção
de cartão:** A remoção deverá desvincular o cartão da carteira do
cliente. Caso seja o cartão principal, o sistema deverá solicitar ou
aplicar a definição de outro cartão principal, quando houver. **RN65 ---
PIX demonstrativo:** QR Code e código identificados como demonstração
não poderão gerar cobrança nem movimentar dinheiro. O valor editável na
tela demonstrativa é apenas ilustrativo. **RN66 --- Confirmação de PIX
real:** Em produção, um pedido somente poderá ser marcado como pago após
confirmação do provedor ou instituição responsável pela cobrança, e não
pela simples cópia ou leitura do código. **RN67 --- Navegação para o
carrinho:** O atalho de carrinho presente no cabeçalho deverá direcionar
o usuário à rota `/carrinho`. **RN68 --- Destinos da navegação
inferior:** Cada opção da barra inferior deverá direcionar para a rota
correspondente à sua funcionalidade: Home, Cardápio, Perfil, Carrinho ou
Encomenda. **RN69 --- Exibição condicional dos cartões:** O carrossel de
cartões salvos deverá ser apresentado quando houver cartões cadastrados
e o formulário de novo cartão não estiver aberto. **RN70 ---
Mascaramento do número:** A interface deverá exibir somente os quatro
últimos dígitos do cartão, mantendo ocultos os demais números. **RN71
--- Seleção de cartão:** O cartão selecionado deverá receber indicação
visual e ser identificado como escolhido para o pagamento. Um cartão não
selecionado deverá apresentar orientação para que o cliente o selecione.
**RN72 --- Cartão principal:** Quando o cartão exibido estiver marcado
como principal, a interface deverá apresentar o selo correspondente. A
definição ou alteração dessa condição depende da lógica responsável pelo
gerenciamento da carteira. **RN73 --- Navegação condicional do
carrossel:** Os controles de anterior, próximo e os indicadores
individuais deverão ser apresentados quando houver mais de um cartão
salvo. **RN74 --- Inclusão de cartão:** A ação "Novo cartão" deverá
iniciar a abertura do fluxo de cadastro, controlado pelo estado recebido
pelo componente. **RN75 --- Categoria padrão:** Na ausência de seleção
específica, o filtro deverá considerar "Todos os produtos" como opção
selecionada. **RN76 --- Sincronização do filtro:** A escolha de uma
categoria deverá emitir `update:modelValue` com o nome da categoria e
fechar o menu. **RN77 --- Falha ao carregar categorias:** Se a
requisição de categorias falhar, o erro deverá ser registrado no
console; o trecho não implementa uma mensagem de erro visual. **RN78 ---
Identificação do produto para recompra:** A operação deverá utilizar
`idProduto` ou, alternativamente, `id`. Sem identificador, a operação
será interrompida. **RN79 --- Quantidade na recompra:** Se o produto já
estiver no carrinho, sua quantidade deverá aumentar em uma unidade; caso
contrário, deverá ser incluído com quantidade 1. **RN80 --- Persistência
local do carrinho:** O carrinho atualizado deverá ser salvo na chave
`carrinho` do `localStorage` antes da navegação para a página do
carrinho. **RN81 --- Atualização da carteira:** A carteira deverá
atualizar os dados diante dos eventos de foco, armazenamento e evento
personalizado definidos no componente, removendo os listeners quando for
desmontada. **RN82 --- Feedback de cópia:** A interface deverá informar
se o código foi copiado ou se a cópia falhou, limpando o feedback
temporário após 2,5 segundos. **RN83 --- Exibição condicional do
formulário:** O formulário de novo cartão deverá ser exibido somente
quando o estado `mostrarNovoCartao` estiver ativo. **RN84 --- Validação
delegada:** A validação dos dados do cartão é responsabilidade das
funções recebidas pelo componente; o formulário apenas apresenta os
erros fornecidos. **RN85 --- Autenticação do perfil:** as operações de
perfil deverão utilizar o token armazenado na chave `token` do
`localStorage`. **RN86 --- Limite de foto:** o componente deverá
rejeitar arquivos que não sejam reconhecidos como imagem pelo MIME type
ou que ultrapassem 5 MB. **RN87 --- Atualização de cache da foto:** após
upload bem-sucedido e retorno de URL válida, a interface deverá
acrescentar um parâmetro temporal à URL para solicitar a versão
atualizada da imagem. **RN88 --- Resposta esperada do perfil:** a
interface depende dos campos `username`, `email` e `foto_perfil` na
resposta da API. **RN89 --- Alvo de rolagem do banner:** a seção de
produtos deverá possuir o identificador `produtos` para que o botão do
banner encontre o destino. **RN90 --- Cartão inicial:** se houver cartão
marcado como principal, ele será selecionado inicialmente; caso
contrário, será selecionado o primeiro cartão disponível. **RN91 ---
Faixas de parcelamento:** compras abaixo de R\$ 100 ficam limitadas a
1x; compras de R\$ 100 até R\$ 149,99 ficam limitadas a 2x; compras de
R\$ 150 podem ser parceladas em até 3x sem juros. **RN92 --- Juros do
parcelamento:** opções acima de 3 parcelas, quando disponíveis, utilizam
taxa mensal de 2% com cálculo composto no código apresentado. **RN93 ---
Sincronização com o componente pai:** alterações de cartão e
parcelamento deverão emitir `update:modelValue`; o estado de validação
deverá ser comunicado pelo evento `validado`. **RN94 --- Autenticação de
favoritos:** as alterações de favorito utilizam o token armazenado em
`localStorage.token`. **RN95 --- Redirecionamento sem autenticação:**
quando uma ação de favorito exige login e não há token, o frontend
encaminha o usuário para `/` e informa a rota de retorno pela query
`redirect`. **RN96 --- Faixa do desconto:** o percentual de desconto
calculado no cartão é limitado entre 0% e 100%. **RN97 --- Exibição da
avaliação no cartão:** a avaliação só aparece quando há quantidade de
avaliações e nota média positiva. **RN98 --- Preço de detalhes:**
`preco_com_desconto` tem prioridade sobre `preco` quando está
disponível. **RN99 --- Quantidade para o carrinho:** a quantidade
selecionável na página de detalhes deve permanecer entre 1 e 99. **RN100
--- Reutilização do carrinho:** a página de detalhes deve utilizar
`useCartStore`, mantendo a mesma estrutura de carrinho usada pelas
demais páginas. **RN101 --- Atualização de avaliações:** a rotação
automática das avaliações ocorre a cada cinco segundos e deve ser
interrompida quando o componente é desmontado. **RN102 --- Promoções por
categoria:** cada cartão de promoção direciona para a categoria
correspondente no cardápio; o componente não aplica desconto por conta
própria. **RN103 --- Cupons como fonte de verdade:** a lista de cupons
disponíveis e utilizados é obtida pelo composable `useFidelidade`; o
componente não cria cupons localmente. **RN104 --- Visualização não
consome cupom:** selecionar ou visualizar um cupom não altera seu status
de utilização. **RN105 --- Utilização controlada pelo backend:** o
status de utilização do cupom deve ser validado e persistido pelo
Django, não apenas pelo frontend. **RN106 --- Código do prêmio:** o
código exibido é o código recebido no objeto do cupom; o componente
apenas permite copiá-lo. **RN107 --- Meta de fidelidade:** a interface
apresenta a meta de 10 selos, utilizando `TOTAL_SELOS` como referência
para a quantidade total. **RN108 --- Concessão de selo:** a interface
informa a regra de uma compra de R\$ 20,00 ou mais para receber um selo,
após confirmação do pagamento. A aplicação efetiva da regra pertence ao
fluxo de compra e ao backend. **RN109 --- Prêmio liberado:** o estado de
cartão completo é determinado por `cartaoCompleto`, disponibilizado pelo
composable. **RN110 --- Atualização entre telas:** os eventos
personalizados `cupons-atualizados` e `selos-atualizados` são utilizados
para solicitar atualização dos dados nas telas correspondentes. **RN111
--- História institucional:** os números, datas e textos apresentados
são estáticos no componente e precisam de revisão manual ou integração
caso devam refletir dados atualizados. **RN116 --- Identificação de
produto no carrinho:** a propriedade `idProduto` é utilizada para
reconhecer se um produto já existe no carrinho. **RN117 --- Quantidade
mínima no carrinho:** ao diminuir a quantidade de um item que já possui
uma unidade, o item deverá ser removido do carrinho. **RN118 ---
Persistência local:** os dados do carrinho são mantidos no armazenamento
local do navegador; o código recebido não comprova persistência no
servidor. **RN119 --- Cartão de fidelidade:** o cartão é composto por
dez selos e a função de elegibilidade considera compra mínima de R\$ 20.
**RN120 --- Crédito de selo:** a confirmação do pagamento no servidor é
responsável pelo crédito do selo; a função do frontend apenas solicita a
sincronização da carteira. **RN121 --- Geração de cupons:** a geração é
responsabilidade exclusiva do Django, não do frontend. **RN122 ---
Estado de utilização de cupom:** a identificação de cupom utilizado
considera o status e/ou a data de utilização retornados pela API.
**RN123 --- Consulta de produtos:** os registros são deduplicados pelo
`idProduto`, e os campos de avaliação são convertidos para números antes
de disponibilizar a lista aos componentes. **RN167 --- Campos
obrigatórios:** nome, e-mail e senha devem estar preenchidos para
iniciar o cadastro. **RN168 --- Normalização textual:** espaços nas
extremidades do nome e do e-mail são removidos antes do envio. **RN169
--- Comprimento mínimo da senha:** o frontend bloqueia senhas com menos
de seis caracteres. **RN170 --- Força informativa:** o indicador
considera comprimento, maiúscula, número e caractere especial, mas não
transforma os quatro critérios em exigências de envio. **RN171 ---
Endpoint de cadastro:** a criação da conta utiliza `POST /cadastro/` com
`username`, `email` e `password`. **RN172 --- Destino após cadastro:**
em caso de sucesso, o cliente é encaminhado para
`/login?cadastro=sucesso`. **RN173 --- Tratamento de falhas:** erros
retornados pela API e falhas de conexão são apresentados na própria
tela. **RN174 --- Carregamento:** ao montar a tela, o componente
solicita ao composable que carregue o carrinho. **RN175 --- Seleção
independente:** o cliente pode selecionar individualmente os produtos ou
marcar/desmarcar todos. **RN176 --- Persistência da seleção:** os IDs
selecionados são armazenados em `localStorage` na chave
`itensSelecionados`. **RN177 --- Recuperação filtrada:** ao recuperar a
seleção, são mantidos apenas IDs ainda presentes no carrinho. **RN178
--- Limite inferior da quantidade:** o botão de diminuir remove o
produto quando sua quantidade é um; acima de um, apenas decrementa a
quantidade. **RN179 --- Total apenas dos selecionados:** somente
produtos selecionados entram no valor total e na quantidade total de
unidades. **RN180 --- Checkout com seleção obrigatória:** a navegação
para o checkout é impedida quando nenhum produto está selecionado.
**RN181 --- Preparação do checkout:** os produtos selecionados são
gravados em `localStorage` na chave `itensCheckout` antes da navegação
para `CheckoutCarrinho`. **RN182 --- Escopo da tela:** o componente
gerencia a revisão e a seleção dos itens, mas não executa pagamento nem
confirma a compra. **RN183 --- Persistência local:** os cartões
resumidos são armazenados no `localStorage` sob a chave
`cartoesPagamento`. **RN184 --- Dados fictícios:** a própria interface
informa que os cartões servem apenas para simulação e que não há
cobrança real. **RN185 --- Minimização dos dados persistidos:** o objeto
salvo contém somente bandeira, quatro últimos algarismos, titular,
validade, ID e indicador de principal; número completo e CVV não são
gravados por este componente. **RN186 --- Primeiro cartão principal:** o
primeiro cartão incluído recebe inicialmente o indicador `principal`
verdadeiro. **RN187 --- Alternância não exclusiva:** a ação "Tirar de
principal/Usar como principal" altera somente o cartão acionado, não
garantindo um único cartão principal. **RN188 --- Remoção local:**
remover um cartão altera a lista local e atualiza o armazenamento do
navegador; não há chamada ao backend. **RN189 --- Checkout em quatro
etapas:** o fluxo separa revisão da encomenda, retirada, pagamento e
confirmação. **RN190 --- Encomenda obrigatória:** não permite avançar
nem finalizar com a lista de itens vazia. **RN191 --- Retirada
limitada:** exige nome, telefone com DDD, data entre hoje e 30 dias e
horário entre 06:00 e 22:00. **RN192 --- Cartão obrigatório quando
selecionado:** a etapa de pagamento e a finalização exigem um cartão
retornado por `PagamentoCartao.vue` quando a forma escolhida é cartão.
**RN193 --- Autenticação para registrar:** o checkout exige o token do
cliente e envia a compra com autenticação Bearer. **RN194 --- Dados
enviados à API:** o payload contém nome, telefone, forma de pagamento e
itens com ID e quantidade; não envia os dados do cartão, retirada,
parcelas ou juros neste componente. **RN195 --- Identificador
obrigatório na resposta:** o checkout só considera o registro confirmado
quando a resposta contém `idCompra`. **RN196 --- Histórico sem
duplicação:** a inclusão local verifica se o mesmo identificador de
compra já existe no histórico. **RN197 --- Limpeza após confirmação:** a
chave `encomenda` só é removida depois de a API confirmar o registro e
retornar o identificador. **RN198 --- Pagamento ainda pendente:** o
registro local é criado com `pagamentoConfirmado: false`; a tela de
sucesso informa que a compra aguarda confirmação do pagamento. **RN199
--- Falha local não cancela registro remoto:** uma falha ao gravar
`historicoEncomendas` não apaga a compra já registrada no Django.
**RN200 --- Etapas do checkout:** a compra é organizada em pedido, dados
do cliente, pagamento e revisão/finalização. **RN201 --- Itens
obrigatórios:** não é permitido avançar da primeira etapa ou finalizar
sem itens no checkout. **RN202 --- Identificação dos produtos:** cada
item deve possuir um identificador numérico inteiro positivo reconhecido
pelo frontend antes do envio à API. **RN203 --- Quantidade válida:**
cada item enviado deve possuir quantidade inteira positiva. **RN204 ---
Dados do cliente:** nome é obrigatório e telefone deve conter pelo menos
10 algarismos, limitado a 11. **RN205 --- Cupom único no checkout:** não
é permitido aplicar outro cupom enquanto houver um cupom aplicado; para
trocar, o atual deve ser removido. **RN206 --- Tipo de cupom aceito:**
somente cupom do tipo `desconto` é aceito nesta compra; cupom de resgate
de produto é recusado. **RN207 --- Cálculo do desconto:** o desconto é
extraído do texto de título/descrição, limitado ao subtotal e não pode
reduzir o total abaixo de zero. **RN208 --- Cartão obrigatório:** quando
cartão é a forma selecionada, é necessário possuir um cartão selecionado
para avançar e finalizar. **RN209 --- PIX demonstrativo:** o código
gerado é identificado como demonstração, tem validade local de três
horas e não realiza pagamento real. **RN210 --- Registro autenticado:**
a compra é enviada a `POST /compras/` com token Bearer. **RN211 ---
Resposta com identificador:** a compra só é considerada registrada
quando a resposta contém `idCompra`. **RN212 --- Conteúdo do payload:**
o frontend envia nome, telefone, forma de pagamento e itens com ID e
quantidade; não envia cupom, valores, cartão, parcelas, juros ou
confirmação do pagamento. **RN213 --- Histórico local:** o pedido é
armazenado em `historicoCompras` e a inclusão local verifica o
identificador para evitar duplicidade. **RN214 --- Limpeza após
registro:** itens do checkout e seleção do carrinho são removidos
somente depois de a API confirmar o registro e retornar `idCompra`.
**RN215 --- Pagamento pendente:** o histórico local é criado com
`pagamentoConfirmado: false`, e a tela de sucesso informa que o
pagamento ainda aguarda confirmação. **RN216 --- Crédito de selos:** o
frontend não credita selo nesta rotina; apenas recarrega os dados de
fidelidade. O comentário atribui o crédito ao Django após confirmação
real do pagamento. **RN217 --- Total de cupons:** a quantidade
apresentada no resumo corresponde à soma dos cupons disponíveis e
utilizados fornecidos pelo composable. **RN218 --- Atualização
inicial:** ao montar a página dedicada, o componente solicita a
atualização da carteira por meio de `recarregar()`. **RN219 ---
Atualização manual:** o cliente pode solicitar nova consulta pelo botão
de atualização, que fica bloqueado durante o carregamento. **RN220 ---
Separação por situação:** os cupons recebidos em `cuponsDisponiveis` são
apresentados como disponíveis, enquanto os recebidos em
`cuponsUtilizados` são apresentados como utilizados. **RN221 --- Cópia
do código:** somente é oferecida a ação de cópia quando o cupom possui a
propriedade `codigo`. **RN222 --- Orientação de resgate:** a tela
orienta que o código de um prêmio disponível seja apresentado no
atendimento presencial da padaria. **RN223 --- Histórico sem
reutilização:** os cupons classificados como utilizados são exibidos
como prêmios já resgatados, sem ação de nova utilização nesta tela.
**RN224 --- Navegação para selos:** quando não existem cupons
disponíveis, o atalho "Ver meus selos" direciona para
`/detalhes/carteira/selos`. **RN225 --- Grupo padrão:** quando o
parâmetro de grupo da rota não corresponde a `pedidos` ou `carteira`, o
componente utiliza `pedidos` como grupo padrão. **RN226 --- Aba
padrão:** quando o tipo da rota não corresponde a uma aba do grupo
selecionado, a primeira aba configurada para o grupo é utilizada.
**RN227 --- Atualização condicionada à aba:** a consulta de cupons
somente é executada quando a combinação de rota representa
`carteira/cupons`. **RN228 --- Atualização por eventos:** enquanto o
componente estiver montado, os eventos `focus`, `storage` e
`cupons-atualizados` solicitam atualização dos cupons quando a aba
correspondente estiver ativa. **RN229 --- Navegação especial para
selos:** a aba Selos da carteira direciona para `/carteira/selos`; as
demais abas usam o padrão `/detalhes/{grupo}/{id}`. **RN230 --- Cópia
com fallback:** a cópia utiliza a API Clipboard em contexto seguro e
tenta `document.execCommand('copy')` como alternativa. **RN231 ---
Confirmação temporária de cópia:** após copiar com sucesso, o botão
indica "Copiado!" por dois segundos. **RN232 --- Limpeza de recursos:**
os ouvintes de janela e o temporizador de cópia são removidos no ciclo
de desmontagem do componente. **RN233 --- Abas ainda não
implementadas:** Favoritos, Avaliados, Preparados, Selos e Cartões são
configurados na navegação, mas, neste componente, somente a aba Cupons
possui conteúdo específico; as demais exibem uma mensagem genérica ou
encaminham para a rota própria de Selos. **RN234 --- Carrinho separado
de compra comum:** a seleção da encomenda é armazenada na chave
`encomenda`, distinta de outras chaves de carrinho que possam existir no
projeto. **RN235 --- Quantidade mínima recuperada:** ao carregar dados
salvos, cada item recebe quantidade mínima igual a uma unidade. **RN236
--- Identificação de produto:** a correspondência de itens no carrinho é
feita pelo campo `idProduto`, comparado como string. **RN237 --- Remoção
por quantidade:** reduzir a quantidade a zero ou menos remove o produto
do carrinho temporário. **RN238 --- Persistência após ajuste:** toda
inclusão, alteração ou remoção de quantidade aciona a gravação do
carrinho no `localStorage`. **RN239 --- Busca local por nome:** o campo
de pesquisa filtra os produtos já carregados e considera somente o nome,
sem pesquisar no servidor. **RN240 --- Checkout exige itens:** a
navegação para `CheckoutEncomenda` é bloqueada quando não há produtos
selecionados. **RN241 --- Valor calculado no frontend:** o resumo é
calculado a partir dos preços e quantidades presentes na lista local; o
código apresentado não comprova que esses valores sejam validados pelo
backend no checkout. **RN242 --- Entrada do fluxo:** os botões de ação
da landing page direcionam para `/encomenda-opcoes`. **RN243 --- Página
de apresentação:** a landing page não adiciona produtos nem cria uma
encomenda; essas operações pertencem à página de opções e ao checkout.
**RN244 --- Carregamento da página inicial:** a lista de produtos é
solicitada ao montar o componente. **RN245 --- Prioridade de vendas:**
produtos com quantidade comprada maior que zero têm prioridade na
seleção de destaques. **RN246 --- Desempate dos mais vendidos:** em
igualdade de vendas, a ordenação considera nota média e quantidade de
avaliações, ambas em ordem decrescente. **RN247 --- Alternativa por
avaliações:** sem produtos com compras registradas, são priorizados
produtos com nota maior que zero e até cinco. **RN248 --- Limite de
destaques:** cada estratégia retorna no máximo sete produtos. **RN249
--- Catálogo como fallback:** sem dados de vendas ou avaliações válidos,
são exibidos os primeiros sete produtos recebidos. **RN250 ---
Categorias encaminham filtro:** o atalho de categoria envia seu nome por
query string para `/menu`. **RN251 --- Campos obrigatórios:** o envio é
bloqueado quando o e-mail normalizado ou a senha estão vazios. **RN252
--- E-mail normalizado:** espaços no início e no fim do e-mail são
removidos antes do envio. **RN253 --- Proteção contra envio duplicado:**
uma nova tentativa é ignorada enquanto `carregando` estiver ativo.
**RN254 --- Contrato de autenticação:** o frontend envia `email` e
`password` por `POST` para `/login/`. **RN255 --- Formatos de token
aceitos:** o componente reconhece `access` ou `token` na resposta JSON.
**RN256 --- Persistência do token:** o token é armazenado em
`localStorage` com a chave `token`. **RN257 --- Destino após
autenticação:** após receber um token, o componente direciona para
`/menu`. **RN258 --- Falha sem token:** uma resposta bem-sucedida sem
`access` ou `token` não é considerada suficiente para continuar a
navegação. **RN259 --- Categoria padrão:** o estado inicial da categoria
é `"Todos os produtos"`. **RN260 --- Categoria via URL:** um parâmetro
`categoria` textual e não vazio na query da rota é utilizado como
categoria inicial. **RN261 --- Carregamento por categoria:** alterações
de `categoriaSelecionada` provocam uma chamada a
`carregarProdutos(categoria)`. **RN262 --- Pesquisa local:** a busca
considera o nome do produto, sem executar uma nova requisição por texto.
**RN263 --- Filtro combinado:** a pesquisa textual atua sobre a lista já
carregada para a categoria atual. **RN264 --- Limpeza da pesquisa:** a
ação de limpar remove o termo digitado, mas preserva a categoria
selecionada. **RN265 --- PIX apenas demonstrativo:** o código e o QR
Code exibidos não constituem cobrança real e não movimentam dinheiro.
**RN266 --- Código fixo de demonstração:** o conteúdo copiável é uma
constante textual definida no frontend. **RN267 --- Cópia
temporariamente confirmada:** após a cópia bem-sucedida, a interface
exibe confirmação por 2.500 milissegundos. **RN268 --- Valor sem
cobrança:** o valor pode ser editado na tela, mas não é enviado a
qualquer serviço de pagamento. **RN269 --- Retorno ao perfil:** o botão
de retorno navega para `/perfil`. **RN270 --- Histórico local:** a
página lê o histórico de compras da chave `historicoCompras` no
`localStorage`. **RN271 --- Histórico em lista:** dados que não sejam
uma lista são tratados como histórico vazio. **RN272 --- Produtos
originados dos pedidos:** somente itens contidos em `pedido.itens` são
considerados. **RN273 --- Identificador para deduplicação:** a chave é
definida por `idProduto`, `id` ou, como alternativa, `nome`. **RN274 ---
Primeira ocorrência preservada:** produtos com identificadores repetidos
não são duplicados na lista final; a primeira ocorrência é mantida.
**RN275 --- Tentativa sequencial de imagens:** se uma fonte de imagem
falhar, a tela avança para a próxima fonte normalizada. **RN276 ---
Recompra delegada:** a ação de comprar novamente é delegada ao
componente `ComprarNovamente`, cujo comportamento interno não está
demonstrado neste arquivo. **RN277 --- Retorno contextual:** a página
volta pelo histórico do navegador quando disponível e, caso contrário,
retorna ao perfil. **RN278 --- Organização dos atalhos:** as opções do
perfil são separadas em dois grupos fixos: Pedidos e Carteira. **RN279
--- Atalhos de pedidos:** as rotas de recompra, favoritos, avaliados e
preparados são definidas estaticamente no componente. **RN280 ---
Atalhos de carteira:** as rotas de cupons gratuitos, cupons, selos,
cartões e PIX são definidas estaticamente no componente. **RN281 ---
Destaque de cupons gratuitos:** o item "Cupons Grátis" recebe destaque
visual e selo "GRÁTIS". **RN282 --- Navegação dos cards:** cada cartão
executa `router.push()` para a rota configurada em seu objeto. **RN283
--- Ação de saída limitada à navegação:** o botão "Sair da conta"
direciona para `/`, sem demonstrar limpeza de token ou encerramento de
sessão. **RN284 --- Delegação da carteira:** a tela utiliza
`SelosCarteira` como componente responsável pelo conteúdo e
comportamento da carteira de selos. **RN285 --- Contêiner de página:** o
wrapper garante altura mínima equivalente à altura da janela e aplica o
fundo visual definido localmente. **RN286 --- Abas por parâmetro de
rota:** a área é determinada por `route.params.tipo`, com os
identificadores `favoritos`, `avaliados` e `preparados`. **RN287 ---
Autenticação por token:** os carregamentos e as alterações dependem do
token `localStorage.token`; sem ele, as listas são esvaziadas. **RN288
--- Favoritos do usuário:** a listagem considera somente produtos cujo
campo `favorito` seja estritamente `true`. **RN289 --- Remoção após
confirmação do servidor:** o favorito só é removido da lista local
depois de uma resposta bem-sucedida do `PATCH`. **RN290 --- Avaliação
vinculada à compra:** a criação de uma avaliação exige que o produto
esteja presente entre os produtos comprados carregados pelo componente.
**RN291 --- Edição de avaliação existente:** uma avaliação já
identificada pode ser editada mesmo que o produto não esteja na lista
local de compras daquela consulta. **RN292 --- Nota obrigatória:** o
envio exige nota inteira/numérica dentro do intervalo de 1 a 5 conforme
os controles e validações do frontend. **RN293 --- Limite do
comentário:** o campo de comentário limita a entrada a 500 caracteres no
elemento `textarea`. **RN294 --- Atualização das listas após
avaliação:** após criar ou editar, avaliações e pedidos são carregados
novamente. **RN295 --- Produtos únicos na área de compras:** a
consolidação usa o identificador do produto como chave, evitando
repetições na lista de produtos experimentados. **RN296 --- Rotação de
depoimentos:** depoimentos com comentário alternam automaticamente em
intervalos de cinco segundos quando há mais de um. **RN297 --- Total do
pedido:** o total informado pela API tem prioridade; o cálculo local é
alternativa quando o campo não existe. **RN298 --- Renderização da
página atual:** o conteúdo central é determinado pelo componente
associado à rota ativa no Vue Router. **RN299 --- Navegação inferior
condicional:** `BottomNav` fica oculto quando `route.meta.hideNav` é
verdadeiro. **RN300 --- Reserva de espaço inferior:** a área de conteúdo
recebe 70 pixels de padding inferior por padrão. **RN301 --- Remoção do
espaçamento em páginas especiais:** quando `hideNav` é verdadeiro, a
classe `no-padding` zera o padding inferior. **RN112 --- Acesso às rotas
administrativas:** o componente organiza a navegação administrativa, mas
o código recebido não comprova a proteção das rotas no Vue Router nem a
validação de permissões no backend. Essas verificações devem ser
realizadas nas configurações de rota e no servidor. **RN113 --- Nome
administrativo padrão:** quando `adminUsername` não estiver definido no
`localStorage`, a interface deverá apresentar "Administrador". **RN114
--- Encerramento local da sessão:** ao acionar a saída, o frontend
deverá remover as três chaves administrativas informadas e encaminhar o
usuário à rota de login. **RN115 --- Fechamento do menu móvel:** ao
navegar para uma opção ou acionar os controles de fechamento, o estado
`menuAberto` deverá voltar para `false`. **RN124 --- Token
administrativo no navegador:** o guard utiliza a chave `adminToken` do
`localStorage` como indicador de sessão administrativa. **RN125 ---
Acesso ao painel:** as rotas filhas de `/admin` herdam a exigência de
acesso administrativo por estarem aninhadas sob a rota pai com
`requiresAdmin: true`. **RN126 --- Login administrativo:** usuários que
já possuem `adminToken` não permanecem na tela de login administrativo;
são encaminhados ao dashboard. **RN127 --- Rotas antigas da carteira:**
os endereços antigos de detalhes de selos e cartões são mantidos como
aliases de redirecionamento. **RN128 --- Navegação administrativa e
menu:** a declaração de uma rota no Vue Router não garante que exista um
item correspondente no menu lateral. **RN129 --- Acesso administrativo
às encomendas:** a listagem e a atualização utilizam o token
`adminToken` armazenado no `localStorage`. **RN130 --- Consulta
administrativa:** a listagem é solicitada por `GET /compras/admin/`.
**RN131 --- Atualização administrativa:** a alteração de status é
enviada por `PATCH /compras/admin/{id}/`. **RN132 --- Status da
interface:** são apresentados os estados pendente, em preparação, pronto
para retirada, finalizado e cancelado. **RN133 --- Normalização:**
nomenclaturas alternativas são convertidas para os cinco estados da
interface. **RN134 --- Confirmação associada ao andamento:** ao
selecionar preparando, pronto ou finalizado, o frontend envia
`pagamento_confirmado: true`. **RN135 --- Alerta de cancelamento:** uma
encomenda com pagamento confirmado exige confirmação explícita antes de
ser cancelada. **RN136 --- Estorno de selo:** o aviso informa que o selo
creditado não será estornado automaticamente; o componente não
implementa o estorno. **RN137 --- Indicador monetário:** o valor exibido
soma pedidos não cancelados, independentemente de estarem finalizados ou
pagos. **RN138 --- Sincronização após falha:** quando a atualização
falha, a tela tenta recarregar as encomendas. **RN139 --- Validação dos
campos:** o envio é interrompido quando e-mail ou senha não são
informados. **RN140 --- Bloqueio de requisições simultâneas:** enquanto
`carregando` estiver ativo, novos envios são ignorados. **RN141 ---
Confirmação administrativa:** uma resposta de sucesso HTTP não é
suficiente; o frontend exige `access` e `is_admin === true`. **RN142 ---
Persistência da sessão administrativa:** o token de acesso é gravado em
`adminToken`; o token de atualização é gravado em `adminRefresh` somente
quando fornecido. **RN143 --- Identificação exibida:** o nome
administrativo armazenado utiliza `data.username` ou o texto padrão
`Administrador`. **RN144 --- Separação dos acessos:** o botão de retorno
navega para `/`, sem executar autenticação de cliente. **RN145 ---
Carregamento inicial:** a listagem é solicitada automaticamente ao
montar o componente. **RN146 --- Autorização na consulta:** quando
disponível, `adminToken` é enviado como token Bearer no cabeçalho da
requisição. **RN147 --- Formatos de listagem:** o frontend aceita array
direto ou lista em `results` ou `usuarios`. **RN148 --- Critério de
conta ativa:** a conta é considerada inativa se `is_active` ou `ativo`
for exatamente `false`; na ausência desses valores, é considerada ativa.
**RN149 --- Busca:** a pesquisa compara o termo com nome e e-mail, sem
diferenciar maiúsculas e minúsculas conforme a localidade `pt-BR`.
**RN150 --- Filtro de situação:** a listagem pode exibir todas as
contas, apenas ativas ou apenas inativas. **RN151 --- Tipo de conta
exibido:** a identificação visual como administrador depende de
`is_superuser`; os demais registros são apresentados como clientes.
**RN152 --- Consulta sem alteração:** o componente permite visualizar
detalhes, mas não altera os dados nem o estado das contas. **RN153 ---
Atualização manual:** o botão de atualização repete a consulta à API.
**RN154 --- Carregamento inicial:** produtos e categorias são
solicitados em paralelo quando o componente é montado. **RN155 ---
Autenticação da API:** o token `adminToken`, quando existente, é enviado
como Bearer nas requisições. **RN156 --- Busca por nome:** a pesquisa
considera o nome do produto e ignora diferenças de maiúsculas/minúsculas
conforme `pt-BR`. **RN157 --- Filtro por categoria:** um produto é
exibido quando possui ao menos uma categoria com o identificador
selecionado. **RN158 --- Indicadores gerais:** totais de produtos,
favoritos e promoções são calculados sobre a lista completa carregada.
**RN159 --- Desconto válido:** o frontend aceita desconto numérico de 0%
a 100%, inclusive. **RN160 --- Preço válido:** o preço é obrigatório,
deve ser numérico e não pode ser negativo. O código não impõe preço
estritamente maior que zero. **RN161 --- Cadastro e edição:** cadastro
utiliza `POST /produtos/`; edição utiliza `PATCH /produtos/{id}/`.
**RN162 --- Categorias no envio:** os identificadores selecionados são
convertidos para números no payload. **RN163 --- Favorito:** a alteração
é enviada ao endpoint específico de favorito e o estado local só muda
após sucesso. **RN164 --- Exclusão confirmada:** a exclusão depende de
confirmação explícita no modal. **RN165 --- Proteção contra exclusão
durante operação:** o botão de exclusão e o fechamento do modal de
confirmação são bloqueados enquanto a exclusão está em andamento.
**RN166 --- Imagens:** o campo aceita caminhos ou URLs, mas o componente
não implementa seleção nem upload de arquivos. **RN302 --- Categoria
obrigatória no catálogo:** cada produto se relaciona com categorias por
meio de muitos-para-muitos; a escrita do serializer recebe uma lista de
IDs. **RN303 --- Faixa de desconto:** o desconto do produto deve estar
entre 0% e 100%. **RN304 --- Preço não negativo:** o preço e o preço
unitário de item de compra possuem validadores de valor mínimo zero.
**RN305 --- Preço histórico:** cada item armazena o preço unitário
calculado no momento da compra, incluindo o desconto vigente. **RN306
--- Proteção do histórico:** produto referenciado por item de compra não
pode ser excluído; a API responde 409 nesse caso. **RN307 --- Favorito
global:** o campo `favorito` pertence ao produto, portanto não
representa uma lista individual de favoritos por usuário. **RN308 ---
Avaliação única:** o banco impede mais de uma avaliação do mesmo usuário
para o mesmo produto. **RN309 --- Avaliação de compra válida:** só pode
ser criada avaliação para produto comprado pelo usuário em compra paga e
não cancelada. **RN310 --- Nota:** a avaliação aceita nota inteira de 1
a 5. **RN311 --- Compra autenticada:** a consulta e a criação de compras
exigem usuário autenticado; a compra é associada ao usuário da sessão,
não a um ID informado pelo cliente. **RN312 --- Formas de pagamento
aceitas:** a criação da compra aceita `pix` e `cartao` após normalização
para minúsculas. **RN313 --- Quantidade mínima:** cada item da compra
deve ter quantidade inteira maior ou igual a um. **RN314 --- Preço
calculado no servidor:** a API ignora preço informado pelo cliente e
calcula o preço final a partir do cadastro do produto. **RN315 ---
Confirmação administrativa:** somente administrador pode
consultar/alterar compras administrativas e confirmar o pagamento pelo
endpoint apresentado. **RN316 --- Crédito mínimo de selo:** compra de
pelo menos R\$ 20,00 recebe um selo quando o pagamento é confirmado e a
compra ainda não foi processada. **RN317 --- Idempotência do crédito:**
`selo_creditado` impede que a mesma compra credite selo mais de uma vez.
**RN318 --- Cartão de fidelidade:** dez selos completam o cartão, geram
um cupom aleatório e reiniciam a contagem em zero. **RN319 --- Cupom
pessoal:** listagem e validação do cupom do cliente filtram pelo usuário
autenticado. **RN320 --- Validação não é utilização:** o endpoint do
cliente verifica disponibilidade do cupom, mas não altera seu status.
**RN321 --- Uso administrativo do cupom:** administrador pode marcar
cupom disponível como utilizado, registrando data/hora. **RN322 ---
Dashboard por período:** o gráfico cobre os seis meses incluindo o
atual. **RN323 --- Critérios de faturamento:** faturamento mensal e
produtos mais vendidos consideram compras pagas e não canceladas;
contagem mensal de encomendas inclui todos os status. **RN324 ---
Permissão administrativa:** as views administrativas verificam
`is_staff` ou `is_superuser`, além de autenticação. **RN325 --- E-mail
único:** cada usuário deve possuir e-mail único no banco. **RN326 ---
Login por e-mail:** o campo principal de autenticação do model é
`email`, embora `username` continue existindo. **RN327 --- Senha
protegida:** a criação e a alteração de senha utilizam `set_password`,
evitando salvar a senha em texto puro por essas operações. **RN328 ---
Senha obrigatória no cadastro:** `UsuarioSerializer.create` recusa
cadastro sem senha. **RN329 --- Foto opcional:** a foto de perfil pode
estar ausente ou ser nula; quando disponível, sua URL é retornada pela
API. **RN330 --- Perfil autenticado:** consultar ou atualizar o perfil
exige autenticação. **RN331 --- Atualização parcial:** o PATCH do perfil
altera apenas os campos enviados, incluindo foto e senha quando
fornecidas. **RN332 --- Login administrativo restrito:** somente
usuários com `is_staff` ou `is_superuser` podem concluir o login
administrativo. **RN333 --- Listagem administrativa restrita:** a
listagem de usuários exige autenticação e privilégio administrativo.
**RN334 --- Dados administrativos de leitura:** a listagem apresenta
estado da conta e dados cadastrais, mas não disponibiliza alteração
desses dados. **RN335 --- Usuário personalizado compartilhado:** os
demais aplicativos devem referenciar o usuário por
`settings.AUTH_USER_MODEL`, e o projeto deve configurar esse model como
`AUTH_USER_MODEL`.

## 6. Requisitos do sistema

#### Requisitos funcionais

### 6.1 Entradas

**R.F. 01 --- Cadastro de usuários:** permite cadastrar pessoas que
utilizarão os recursos autenticados do sistema.

**Dados necessários:** nome ou username, e-mail e senha. Foto de perfil
é opcional.

**Usuários:** Cliente.

**R.F. 02 --- Cadastro de produtos:** permite incluir produtos no
catálogo da padaria.

**Dados necessários:** nome, descrição, preço, categoria, imagem e
demais campos definidos pelo cadastro.

**Usuários:** Administrador.

**R.F. 03 --- Cadastro de categorias:** permite organizar os produtos em
categorias.

**Dados necessários:** identificação e nome da categoria.

**Usuários:** Administrador.

**R.F. 04 --- Registro de avaliações:** permite registrar uma avaliação
de produto pelo cliente, conforme as condições definidas pelo sistema.

**Dados necessários:** usuário, produto, nota e comentário, quando
aplicável.

**Usuários:** Cliente autenticado.

### 6.2 Processamento

**R.F. 05 --- Autenticação de usuário:** valida e-mail e senha para
permitir o acesso à conta.

**Dados necessários:** e-mail e senha.

**Usuários:** Cliente e administrador, respeitando os respectivos fluxos
de acesso.

**R.F. 06 --- Registro de compras:** registra uma compra com os dados do
usuário e os itens selecionados.

**Dados necessários:** usuário, produtos, quantidades, valores e dados
necessários à operação.

**Usuários:** Cliente.

**R.F. 07 --- Gerenciamento de encomendas:** permite montar e registrar
uma encomenda, incluindo os produtos selecionados e os dados para
retirada.

**Dados necessários:** produtos, quantidades, nome para retirada,
telefone, data, horário e forma de pagamento.

**Usuários:** Cliente.

**R.F. 08 --- Gerenciamento de favoritos:** permite marcar e desmarcar
produtos como favoritos.

**Dados necessários:** usuário e produto.

**Usuários:** Cliente autenticado.

### 6.3 Saídas

**R.F. 09 --- Visualização do cardápio:** apresenta produtos,
categorias, imagens, preços e informações disponíveis.

**Dados necessários:** produtos e categorias cadastrados.

**Usuários:** Usuário não autenticado e cliente.

**R.F. 10 --- Consulta de compras e encomendas:** apresenta os registros
relacionados ao cliente, conforme os dados disponíveis.

**Dados necessários:** identificação do usuário e registros de compras.

**Usuários:** Cliente autenticado.

**R.F. 11 --- Consulta de avaliações:** apresenta as avaliações
registradas para os produtos.

**Dados necessários:** produto, nota, comentário e identificação pública
do autor, conforme a interface.

**Usuários:** Usuário não autenticado e cliente.

**R.F. 12 --- Consulta da carteira de fidelidade:** apresenta
informações de selos, cupons e benefícios vinculados ao usuário.

**Dados necessários:** usuário, carteira, selos e cupons.

**Usuários:** Cliente autenticado.

### 6.4 Requisitos funcionais complementares

-   Busca e filtros de produtos.
-   Visualização de detalhes dos produtos.
-   Carrinho e finalização de compras.
-   Pagamento por PIX e cartão.
-   Cadastro e seleção de cartões.
-   Consulta e utilização de cupons.
-   Montagem e finalização de encomendas.
-   Perfil e dados da conta.
-   Favoritos, avaliações e histórico.
-   Selos e recursos de fidelidade.
-   Autenticação e rotas protegidas.
-   Painel e gerenciamento administrativo.
-   Gerenciamento de usuários, produtos, compras e cupons.

Os requisitos complementares estão detalhados nos capítulos técnicos,
com a numeração preservada.

#### Requisitos não funcionais

### 7.1 Requisitos identificados na implementação

**R.N.F. 01 --- Arquitetura da aplicação:** o projeto utiliza frontend
em Vue.js e backend em Python com Django e Django REST Framework,
comunicando-se por uma API.

**R.N.F. 02 --- Interface responsiva:** as telas devem se adaptar a
diferentes tamanhos de tela, permitindo a utilização em computadores e
dispositivos móveis.

**R.N.F. 03 --- Autenticação:** os endpoints protegidos devem exigir
autenticação conforme a configuração do backend. O código enviado
utiliza SimpleJWT para emissão de tokens.

**R.N.F. 04 --- Controle de acesso administrativo:** as operações
administrativas devem verificar a condição de usuário autorizado,
incluindo os atributos `is_staff` ou `is_superuser` nas views
documentadas.

**R.N.F. 05 --- Proteção de senhas:** as senhas devem ser processadas
pelos mecanismos seguros do Django. O serializer enviado utiliza
`set_password` ao criar ou atualizar a senha.

**R.N.F. 06 --- Armazenamento de imagens de perfil:** o model de usuário
utiliza `CloudinaryField` para armazenar a foto de perfil. A
disponibilidade depende da configuração correta do serviço.

**R.N.F. 07 --- Manutenibilidade:** a separação entre componentes de
interface, composables, rotas, serializers, models e views deve
facilitar a manutenção e a evolução do sistema.

**R.N.F. 08 --- Integridade dos dados:** as operações devem respeitar as
relações e validações definidas nos models e serializers, evitando
registros inconsistentes.

### 7.2 Requisitos que precisam de confirmação

-   Navegadores oficialmente homologados.
-   Requisitos mínimos de processador e memória RAM.
-   Banco de dados utilizado no ambiente de produção.
-   Servidor web e infraestrutura de hospedagem.
-   Percentual de disponibilidade do serviço.
-   Metas mensuráveis de desempenho e tempo de resposta.
-   Política de backup e recuperação.
-   Política de retenção e exclusão de dados.
-   Configuração completa de segurança, HTTPS e variáveis de ambiente.
-   Conformidade e procedimentos efetivos relacionados à LGPD.

## 7. Diagramas e especificação funcional e técnica

#### Diagrama de caso de uso

O diagrama de caso de uso deve representar as interações entre os atores
externos e as funcionalidades oferecidas pela aplicação Padaria Martins.
Ele descreve o que cada tipo de usuário pode realizar, sem detalhar a
implementação interna.

### 8.1 Atores

**Cliente (usuário comum):** pessoa que utiliza as funcionalidades
destinadas aos clientes, como consultar produtos, realizar compras,
acompanhar pedidos, avaliar produtos e acessar a carteira de fidelidade.

**Administrador:** usuário autorizado a acessar o painel administrativo
e as operações de gerenciamento. No backend, essa autorização é
verificada por `is_staff` ou `is_superuser`.

### 8.2 Casos de uso

Entre os casos de uso identificados estão:

-   Consultar página inicial.
-   Consultar informações da padaria.
-   Visualizar cardápio.
-   Pesquisar e filtrar produtos.
-   Visualizar detalhes de produto.
-   Criar conta.
-   Autenticar-se.
-   Gerenciar perfil.
-   Gerenciar favoritos.
-   Consultar e registrar avaliações.
-   Adicionar produtos ao carrinho.
-   Finalizar compra.
-   Montar e registrar encomenda.
-   Consultar compras e encomendas.
-   Consultar carteira de fidelidade.
-   Consultar e utilizar cupons.
-   Acessar painel administrativo.
-   Gerenciar produtos.
-   Consultar usuários.
-   Gerenciar cupons.
-   Consultar informações administrativas de compras.

### 8.3 Relacionamentos

**Associação:** representa a participação de um ator em um caso de uso.
Por exemplo, o cliente se associa a "Visualizar cardápio", "Finalizar
compra" e "Consultar carteira".

**Generalização:** poderá ser utilizada quando atores especializados
compartilharem os casos de uso de um ator mais geral. A adoção dessa
relação deve corresponder aos papéis realmente definidos no sistema.

**Inclusão (`<<include>>`):** poderá representar um comportamento
obrigatório compartilhado, como autenticar-se antes de executar
determinadas operações privadas.

**Extensão (`<<extend>>`):** poderá representar um comportamento
opcional condicionado, como aplicar um cupom durante a finalização de
uma compra, caso esse fluxo esteja representado no diagrama.

### 8.4 Fronteira do sistema

A fronteira deve delimitar a aplicação "Sistema Web Padaria Martins". Os
atores Cliente e Administrador ficam fora do limite; os casos de uso
ficam dentro dele.

![Diagrama de Caso de Uso da Padaria Martins](imagens/diagrama-casos-de-uso.png)

------------------------------------------------------------------------

### 9.3 Interface: cardápio, carrinho e fluxo de compras

Esta seção complementa a descrição da interface e dos requisitos do
sistema com as funcionalidades demonstradas nas telas de cardápio,
visualização de produto, carrinho e finalização de compra. As
informações e os valores exibidos nas imagens são exemplos da
demonstração e não devem ser considerados dados definitivos de produção.

### 9.1 Cardápio e navegação dos produtos

A tela de cardápio permite que o cliente consulte os produtos
disponíveis na Padaria Martins. A interface apresenta:

-   Campo de busca para localizar produtos pelo nome.
-   Botão de filtros que abre uma lista de categorias.
-   Opção para visualizar todos os produtos.
-   Categorias demonstradas: Assados, Bebidas, Bolos, Doces, Pães e
    Salgados.
-   Identificação da quantidade de produtos encontrados.
-   Produtos organizados em cards com fotografia, nome, avaliação quando
    disponível, preço original, preço promocional e botão para abrir os
    detalhes.
-   Selo de desconto nos produtos que estão em promoção.
-   Botão de favorito em cada card, representado por um ícone de
    coração.
-   Barra de navegação inferior com atalhos para Home, Cardápio, Perfil,
    Carrinho e Encomenda.

A busca e a seleção de categoria devem atualizar a listagem apresentada.
Quando não houver produtos correspondentes, a interface deverá informar
que nenhum produto foi encontrado.

Nas telas adicionais, foi demonstrado o seguinte comportamento:

-   Ao selecionar a categoria **Bebidas**, o título da listagem passa a
    indicar a categoria ativa e um contador mostra a quantidade de
    produtos encontrados (na captura, 6).
-   Ao digitar um termo no campo de busca, a listagem é filtrada pelo
    texto informado. No exemplo, a pesquisa por "suco" retorna somente o
    produto "Suco de laranja", e o contador é atualizado para 1.
-   O card do produto pode apresentar a avaliação média e a quantidade
    de avaliações. No exemplo do suco, aparece a nota 1,0 com uma
    avaliação.
-   Os cards mantêm o botão de favorito e o botão "Ver produto". Quando
    houver preço promocional, o card pode exibir o preço anterior
    riscado e um selo com o percentual de desconto.
-   O campo de busca também apresenta um controle para limpar o texto
    digitado, permitindo retornar à listagem da categoria.

O contador representa a quantidade de produtos encontrados na listagem,
e não a quantidade total de unidades que o cliente pretende comprar.

### 9.2 Detalhes do produto

Ao selecionar um produto no cardápio, o cliente acessa uma tela com
informações mais completas. A tela demonstrada contém:

-   Fotografia principal do produto.
-   Botão para voltar ao cardápio.
-   Botão para marcar ou desmarcar o produto como favorito.
-   Avaliação média e quantidade de avaliações, quando existirem.
-   Identificação do tipo de produto, nome e preço.
-   Seção de ingredientes, organizada por grupos, como base e cobertura.
-   Área de destaque com a mensagem "Feito com carinho".
-   Seção de avaliações dos clientes, com nota, comentário e
    identificação do autor.
-   Área fixa na parte inferior com o total e o botão "Adicionar ao
    carrinho".

As informações de ingredientes e cobertura devem corresponder ao
cadastro de cada produto. A avaliação deve ser apresentada somente
quando houver avaliações registradas.

### 9.3 Inclusão de produtos no carrinho

Ao pressionar "Adicionar ao carrinho", o sistema apresenta uma janela de
confirmação do item. Nela, o cliente pode:

-   Conferir o nome e o preço unitário do produto.
-   Aumentar ou diminuir a quantidade desejada.
-   Visualizar o total calculado de acordo com a quantidade.
-   Confirmar a inclusão no carrinho.
-   Escolher a opção "Comprar agora" para avançar diretamente no fluxo
    de compra.
-   Fechar a janela sem adicionar o item.

A quantidade deve ser positiva. O valor total do item deve ser calculado
multiplicando o preço unitário pela quantidade selecionada.

### 9.4 Tela do carrinho

A tela "Meu carrinho" reúne os produtos escolhidos pelo cliente antes da
finalização da compra. A interface demonstrada apresenta:

-   Título e identificação da área do pedido.
-   Quantidade de produtos no carrinho.
-   Opção para selecionar ou desmarcar todos os itens.
-   Indicação da quantidade de itens selecionados.
-   Card individual para cada produto, contendo imagem, nome, preço
    unitário e subtotal.
-   Controle para aumentar ou diminuir a quantidade de cada produto.
-   Opção para selecionar ou retirar um produto da compra.
-   Resumo inferior com a quantidade de itens selecionados e o valor
    total.
-   Botão "Continuar" para iniciar a finalização da compra.

A tela do carrinho possui dois estados principais demonstrados nas
capturas:

**Carrinho vazio:** quando ainda não há produtos adicionados, a tela
apresenta uma mensagem de incentivo ("Que tal escolher algo
delicioso?"), um texto orientando o cliente a explorar o cardápio e o
botão "Explorar cardápio". Esse botão deve levar o cliente de volta à
área de produtos. A apresentação mantém o título "Meu carrinho" e o
atalho para retornar à tela anterior.

**Carrinho com produtos:** quando existem itens adicionados, a tela
apresenta a quantidade de produtos distintos no carrinho e os cards
correspondentes. Cada card contém uma caixa de seleção, imagem,
identificação do tipo e nome do produto, preço unitário, controle de
quantidade com botões de diminuir e aumentar e subtotal daquele produto.
A tela também apresenta a opção "Selecionar todos", acompanhada da
quantidade de itens selecionados.

Na parte inferior, há uma barra fixa de resumo com a quantidade de
itens, a quantidade de itens selecionados, o total calculado e o botão
"Continuar". O botão deve permanecer desabilitado quando nenhum item
estiver selecionado. Ao selecionar um ou mais produtos, o resumo deve
considerar apenas os itens selecionados.

O sistema deve atualizar os subtotais e o total geral sempre que a
quantidade ou a seleção dos itens for alterada. Somente os itens
selecionados devem compor o valor encaminhado para a próxima etapa. Caso
o carrinho esteja vazio ou nenhum item esteja selecionado, a
continuidade da compra deve ser impedida e a interface deve orientar o
cliente.

Na captura de exemplo, há **1 produto distinto** no carrinho, com
quantidade **3**. O preço unitário é R\$ 5,00 e o subtotal exibido é R\$
15,00. Como a caixa de seleção do produto está desmarcada, a barra
inferior indica 0 itens selecionados, total de R\$ 0,00 e o botão
"Continuar" desabilitado. Esses valores são apenas ilustrativos.

### 9.5 Finalização da compra

A finalização é apresentada em etapas, com uma indicação visual do
progresso do pedido. Nas telas enviadas, o fluxo está organizado em
quatro etapas:

1.  **Pedido:** apresenta os produtos escolhidos, suas quantidades e
    valores. Também disponibiliza um campo para inserir cupom de
    desconto e um resumo com subtotal e total.
2.  **Dados:** etapa destinada ao preenchimento ou à confirmação dos
    dados do cliente.
3.  **Pagamento:** permite escolher a forma de pagamento.
4.  **Finalizar:** apresenta a conferência das informações do pedido
    antes da confirmação.

O indicador de progresso deve mostrar a etapa atual e as etapas
concluídas. O cliente deve conseguir retornar às etapas anteriores para
revisar ou corrigir informações antes de confirmar o pedido.

#### 9.5.1 Cupons de desconto

Na etapa do pedido, há uma área para informar um código de cupom e
solicitar sua aplicação. O sistema deve validar o código e, quando ele
for válido e estiver dentro das condições de uso, atualizar o resumo do
pedido. Quando o cupom não puder ser utilizado, a interface deverá
informar o motivo sem aplicar o desconto.

#### 9.5.2 Formas de pagamento

A tela de pagamento demonstrada oferece duas opções:

-   **PIX:** pagamento instantâneo.
-   **Cartão:** utilização de um cartão salvo ou cadastro de um novo
    cartão.

Quando a opção de cartão é escolhida, a interface apresenta a área "Seus
cartões salvos", com navegação entre cartões cadastrados e opção para
adicionar um novo cartão. Os dados sensíveis do cartão não devem ser
exibidos integralmente; a tela de demonstração apresenta apenas parte do
número.

A seleção da forma de pagamento deve ficar visível e ser mantida durante
a navegação entre as etapas, até que o pedido seja confirmado ou
cancelado.

#### 9.5.3 Revisão e confirmação do pedido

Na última etapa, a interface apresenta um resumo para conferência,
contendo:

-   Dados do cliente, como nome e telefone.
-   Forma de pagamento selecionada.
-   Produtos, quantidades e valores.
-   Forma de entrega ou retirada.
-   Valor total do pedido.
-   Botão para gerar o PIX, quando essa for a forma de pagamento
    escolhida.

A tela demonstrada apresenta a opção "Retirada na loja". A modalidade
escolhida deve aparecer no resumo para que o cliente possa conferir como
receberá o pedido.

#### 9.5.4 Tela de pagamento por PIX

Após a solicitação de geração do PIX, o sistema apresenta uma tela com:

-   Confirmação visual de que o PIX foi gerado.
-   Valor do pedido.
-   Tempo restante para a demonstração.
-   Código PIX para copiar e colar.
-   Botão para copiar o código.

O código exibido nas imagens está identificado como demonstração e não
representa uma cobrança real. Em ambiente de produção, a geração e a
confirmação do pagamento deverão depender da integração com o serviço de
pagamento utilizado. A tela deve informar claramente o estado do
pagamento, sem indicar que ele foi aprovado antes da confirmação do
serviço responsável.

### 9.6 Requisitos funcionais complementares

Os requisitos abaixo complementam os requisitos funcionais já descritos
na seção 5.

**R.F. 13 --- Busca e filtro de produtos:** Permite que o cliente
pesquise produtos pelo nome e filtre a listagem por categoria.

**Dados necessários:** termo de busca, categoria selecionada e dados dos
produtos.

**Usuários:** Todos os níveis de usuário, incluindo clientes não
autenticados quando o cardápio estiver público.

**R.F. 14 --- Visualização dos detalhes do produto:** Apresenta
informações detalhadas do produto selecionado, incluindo imagem, preço,
ingredientes, cobertura e avaliações disponíveis.

**Dados necessários:** idProduto, nome, descrição, imagem, preço,
ingredientes, cobertura e avaliações.

**Usuários:** Todos os níveis de usuário, incluindo clientes não
autenticados quando o cardápio estiver público.

**R.F. 15 --- Gerenciamento de favoritos:** Permite que o cliente marque
e desmarque produtos como favoritos.

**Dados necessários:** idUsuario e idProduto.

**Usuários:** Cliente autenticado.

**R.F. 16 --- Adição de produtos ao carrinho:** Permite incluir produtos
no carrinho, definir a quantidade e consultar o subtotal do item.

**Dados necessários:** idUsuario ou identificador de sessão, idProduto,
quantidade e preço unitário vigente.

**Usuários:** Cliente.

**R.F. 17 --- Gerenciamento do carrinho:** Permite alterar quantidades,
selecionar ou desmarcar itens e remover produtos do carrinho,
atualizando os valores correspondentes.

**Dados necessários:** identificador do carrinho, itens, quantidades,
preços unitários, seleção dos itens e subtotais.

**Usuários:** Cliente.

**R.F. 18 --- Aplicação de cupom de desconto:** Permite informar e
validar um código promocional e recalcular o valor do pedido quando o
cupom for aplicável.

**Dados necessários:** código do cupom, regras de validade, condições de
uso, desconto e identificador do pedido.

**Usuários:** Cliente.

**R.F. 19 --- Identificação dos dados do pedido:** Permite preencher ou
confirmar os dados necessários para a compra antes da seleção do
pagamento.

**Dados necessários:** idUsuario, nome, telefone e demais dados
solicitados pelo formulário de compra.

**Usuários:** Cliente.

**R.F. 20 --- Seleção da forma de pagamento:** Permite selecionar PIX ou
cartão para pagar o pedido.

**Dados necessários:** idPedido, forma de pagamento e dados de
referência do meio de pagamento selecionado.

**Usuários:** Cliente.

**R.F. 21 --- Gerenciamento de cartões salvos:** Permite consultar
cartões previamente cadastrados e selecionar um cartão para o pagamento,
além de iniciar o cadastro de um novo cartão.

**Dados necessários:** idUsuario, identificador do cartão e informações
tokenizadas fornecidas pelo serviço de pagamento.

**Usuários:** Cliente autenticado.

**R.F. 22 --- Revisão e confirmação do pedido:** Apresenta os dados do
cliente, itens, quantidades, valores, forma de pagamento e modalidade de
entrega ou retirada para conferência antes da confirmação.

**Dados necessários:** idPedido, dados do cliente, itens do pedido,
quantidades, valores, forma de pagamento e modalidade de recebimento.

**Usuários:** Cliente.

**R.F. 23 --- Geração de cobrança PIX:** Solicita a geração de uma
cobrança PIX e apresenta o código para copiar e colar, juntamente com o
valor e o estado da cobrança.

**Dados necessários:** idPedido, valor, código PIX, identificador da
cobrança, validade e situação do pagamento retornada pelo serviço
integrado.

**Usuários:** Cliente.

**R.F. 24 --- Apresentação dos estados do carrinho:** Exibe uma
orientação para explorar o cardápio quando o carrinho estiver vazio e,
quando houver produtos, apresenta os itens adicionados, suas
quantidades, seleções e valores.

**Dados necessários:** identificador do carrinho, lista de produtos,
imagens, preços unitários, quantidades, subtotais e situação de seleção
dos itens.

**Usuários:** Cliente.

### 9.7 Regras de negócio complementares

**RN10 --- Quantidade de produtos:** A quantidade de um produto
adicionada ao carrinho deve ser maior que zero.

**RN11 --- Cálculo do subtotal:** O subtotal de cada item deve
corresponder ao preço unitário aplicado à compra multiplicado pela
quantidade selecionada.

**RN12 --- Cálculo do total:** O total da compra deve considerar somente
os itens selecionados no carrinho e os descontos válidos aplicados ao
pedido.

**RN13 --- Seleção de itens:** Somente os produtos marcados para compra
devem ser encaminhados para a finalização do pedido.

**RN14 --- Validação de cupom:** Um cupom somente poderá reduzir o valor
do pedido quando estiver válido e atender às condições de utilização
cadastradas.

**RN15 --- Forma de pagamento:** O cliente deverá selecionar uma forma
de pagamento antes de avançar para a confirmação do pedido.

**RN16 --- Confirmação de pagamento:** A geração de um código PIX não
significa, por si só, que o pagamento foi efetuado. A confirmação deverá
ocorrer a partir do retorno do serviço de pagamento integrado.

**RN17 --- Dados do pedido:** Antes da confirmação, o cliente deverá
poder revisar os dados, os produtos, os valores e a modalidade de
recebimento.

**RN18 --- Atualização dos valores:** Qualquer alteração na quantidade,
seleção de produtos ou aplicação de desconto deverá atualizar os valores
apresentados no carrinho e no resumo do pedido.

**RN19 --- Carrinho sem seleção:** O cliente somente poderá avançar para
a finalização quando houver pelo menos um produto selecionado. Se nenhum
produto estiver selecionado, o total considerado deverá permanecer em
R\$ 0,00 e o botão "Continuar" deverá ficar desabilitado.

**RN20 --- Carrinho vazio:** Quando não houver produtos adicionados, o
sistema deverá apresentar o estado vazio do carrinho e oferecer um
acesso para explorar o cardápio.

### 9.8 Observações sobre a demonstração

As imagens enviadas mostram o fluxo de compra em uma interface mobile.
Alguns dados apresentados --- como nomes de clientes, telefones,
valores, avaliações, cartões e código PIX --- são exemplos visuais da
demonstração. Eles não devem ser tratados como dados reais ou regras
definitivas do sistema.

No cardápio, o contador informa quantos produtos correspondem à
categoria e à busca atual. No carrinho, a indicação de produtos
distintos não deve ser confundida com a soma das unidades: um produto
pode estar no carrinho com quantidade maior que 1. Da mesma forma, o
total do carrinho considera somente os produtos selecionados para
compra.

------------------------------------------------------------------------

### ## 10.[3:] Interface: área de encomendas

Esta seção documenta a área de encomendas apresentada nas novas imagens.
A funcionalidade permite que o cliente conheça a proposta de encomendas
da padaria, consulte as opções do cardápio, pesquise produtos, filtre
categorias e selecione os itens que deseja incluir em sua encomenda. As
telas disponíveis mostram a entrada da área e a seleção de produtos; as
etapas posteriores serão documentadas quando forem enviadas.

### 10.1 Página inicial de encomendas

A página inicial apresenta uma identidade visual própria para a área de
encomendas, com a marca "SABOR --- Confeitaria Artesanal", utilizando
tons claros, verde-escuro e dourado, além de tipografia serifada nos
títulos e elementos decorativos.

A tela contém:

-   Identificação da marca e da proposta de confeitaria artesanal.
-   Chamada principal: "Uma experiência para saborear".
-   Título de destaque: "Pequenos momentos. Grandes sabores."
-   Texto de apresentação: "Porque algumas ocasiões merecem mais do que
    um doce. Merecem uma experiência preparada especialmente para você."
-   Botão principal "Montar minha encomenda", que direciona o cliente
    para a escolha dos produtos.
-   Texto auxiliar indicando que cada detalhe do pedido pode ser
    escolhido pelo cliente.
-   Apresentação de três características da experiência: "Artesanal ---
    Produção cuidadosa", "Especial --- Feito para você" e "Seleção ---
    Ingredientes escolhidos".
-   Fotografia ilustrativa de um bolo decorado, acompanhada da mensagem
    "O seu momento começa aqui" e do selo "Feito com carinho".
-   Barra de navegação inferior com acesso a Home, Cardápio, Perfil,
    Carrinho e Encomenda, com a opção Encomenda destacada como seção
    ativa.

### 10.2 Catálogo para montar a encomenda

Ao selecionar "Montar minha encomenda", o cliente acessa a tela de
escolha dos produtos. A interface apresenta:

-   Botão "Voltar", para retornar à tela anterior.
-   Indicador de carrinho na parte superior, com ícone e quantidade de
    itens adicionados à seleção.
-   Identificação da seção "Encomendas".
-   Título "O que vamos preparar?", acompanhado de texto que convida o
    cliente a escolher seus favoritos e montar a encomenda.
-   Campo de pesquisa com o texto "O que você está procurando?",
    destinado a localizar produtos.
-   Área "Categorias", com um botão de filtro para abrir as opções de
    categorias.
-   Seção "Nosso cardápio", com o subtítulo "Escolha seus favoritos".
-   Contador da quantidade de opções disponíveis. Na imagem enviada, são
    exibidas 33 opções.
-   Listagem de produtos em cards, com fotografia e nome do produto,
    além dos controles de seleção apresentados na interface.

A busca deve permitir localizar produtos pelo nome. O filtro de
categorias deve permitir restringir a listagem às opções
correspondentes. O contador deve refletir a quantidade de opções
exibidas após a aplicação da busca e dos filtros.

### 10.3 Seleção de produtos da encomenda

A tela de catálogo permite selecionar os produtos que farão parte da
encomenda. A seleção é acompanhada por um resumo fixo na parte inferior
da tela, que apresenta:

-   Quantidade de itens selecionados.
-   Valor total correspondente aos itens selecionados.
-   Botão "Continuar", para avançar no processo de montagem da
    encomenda.

Na demonstração enviada, o resumo apresenta 2 itens selecionados e o
valor de R\$ 14,00. Esses valores são exemplos visuais e não representam
preços ou quantidades fixas do sistema.

O indicador de quantidade no topo da tela também apresenta a quantidade
de itens no carrinho da encomenda. A interface deve manter os
indicadores e o resumo atualizados conforme o cliente seleciona ou
desmarca produtos.

### 10.4 Requisitos funcionais complementares de encomendas

Os requisitos abaixo complementam os requisitos funcionais já descritos
neste documento.

**R.F. 25 --- Apresentação da área de encomendas:** Apresenta uma página
inicial específica para encomendas, com informações sobre a proposta da
confeitaria artesanal e acesso para iniciar a montagem do pedido.

**Dados necessários:** conteúdo institucional, imagens, textos de
apresentação e identificação da seção.

**Usuários:** Todos os níveis de usuário, incluindo clientes não
autenticados quando a página estiver pública.

**R.F. 26 --- Consulta do catálogo de encomendas:** Exibe os produtos
disponíveis para compor uma encomenda, organizados em cards com
informações visuais e identificação dos produtos.

**Dados necessários:** idProduto, nome, imagem, preço, categoria e
disponibilidade.

**Usuários:** Cliente.

**R.F. 27 --- Busca de produtos para encomenda:** Permite pesquisar
produtos pelo nome no catálogo de encomendas.

**Dados necessários:** termo de pesquisa e dados dos produtos
disponíveis.

**Usuários:** Cliente.

**R.F. 28 --- Filtro por categoria na área de encomendas:** Permite
filtrar os produtos apresentados de acordo com a categoria selecionada.

**Dados necessários:** idCategoria ou identificação da categoria e
produtos relacionados.

**Usuários:** Cliente.

**R.F. 29 --- Seleção de produtos para encomenda:** Permite selecionar e
desmarcar os produtos que farão parte da encomenda, atualizando a
quantidade de itens e o valor apresentado no resumo.

**Dados necessários:** identificador da seleção ou carrinho de
encomenda, idProduto, preço vigente, situação de seleção e quantidade de
itens selecionados.

**Usuários:** Cliente.

**R.F. 30 --- Resumo da seleção da encomenda:** Apresenta a quantidade
de itens selecionados e o valor total parcial, disponibilizando o botão
"Continuar" para avançar no fluxo.

**Dados necessários:** produtos selecionados, preços aplicados,
quantidade de itens e total calculado.

**Usuários:** Cliente.

### 10.5 Regras de negócio complementares de encomendas

**RN21 --- Seleção de produtos:** Somente os produtos selecionados pelo
cliente devem compor o resumo da encomenda.

**RN22 --- Atualização do resumo:** Sempre que um produto for
selecionado ou desmarcado, a quantidade de itens e o valor total
apresentados no resumo devem ser atualizados.

**RN23 --- Cálculo do valor da seleção:** O valor apresentado no resumo
deve corresponder à soma dos valores dos produtos selecionados,
considerando as quantidades e os preços aplicáveis.

**RN24 --- Continuidade da montagem:** O cliente somente poderá avançar
quando existir ao menos um produto selecionado para a encomenda. Caso
não haja itens selecionados, o sistema deverá impedir o avanço e
orientar o cliente a escolher produtos.

**RN25 --- Busca e categorias:** A pesquisa e o filtro por categoria
devem atualizar a listagem sem alterar indevidamente os produtos que já
foram selecionados para a encomenda.

### 10.6 Observações sobre as telas de encomendas

As telas recebidas documentam a página de apresentação da área de
encomendas e a etapa de seleção dos produtos. A imagem do catálogo
mostra parcialmente os cards, portanto não permite confirmar todos os
campos, opções ou controles existentes em cada produto.

Os textos, a quantidade de 33 opções, os 2 itens selecionados e o valor
de R\$ 14,00 correspondem ao conteúdo visível na demonstração. Esses
dados devem ser tratados como exemplos da interface, e não como
informações fixas ou definitivas.

As novas telas recebidas em 27/11/2026 complementam esta etapa e
documentam a sequência posterior ao botão "Continuar": conferência dos
produtos, preenchimento dos dados para retirada, escolha da forma de
pagamento, revisão e confirmação da encomenda. Essas etapas estão
descritas nas subseções seguintes.

### 10.7 Etapa 1 --- Conferência da encomenda

Após selecionar os produtos e pressionar "Continuar", o cliente acessa a
tela "Finalizar encomenda". O fluxo apresenta um indicador de progresso
com quatro etapas: **Encomenda**, **Retirada**, **Pagamento** e
**Finalizar**. A etapa atual fica destacada, as etapas concluídas são
identificadas visualmente e o percentual de progresso é atualizado
conforme a navegação.

Na primeira etapa, a seção "Confira sua encomenda" apresenta:

-   Quantidade total de unidades selecionadas;
-   Relação dos produtos escolhidos;
-   Quantidade e preço unitário de cada produto;
-   Subtotal correspondente a cada produto;
-   Total da encomenda;
-   Botão "Continuar" para avançar.

Na demonstração, foram apresentados 2 produtos distintos: **Vitamina de
abacate**, com 2 unidades a R\$ 7,00 (subtotal de R\$ 14,00), e
**Abacaxi com hortelã**, com 5 unidades a R\$ 8,00 (subtotal de R\$
40,00). O total demonstrado é de R\$ 54,00, correspondente a 7 unidades.
Os valores são ilustrativos.

A tela também apresenta um painel de resumo com a mensagem "Um momento
feito para você" e o total da encomenda. Esse painel permanece como
referência visual durante as etapas seguintes.

### 10.8 Etapa 2 --- Dados para retirada

A segunda etapa pergunta "Como vamos preparar sua retirada?" e solicita
os dados necessários para organizar a entrega presencial da encomenda. O
formulário demonstrado contém:

-   **Nome para retirada:** identificação da pessoa que buscará a
    encomenda;
-   **Telefone:** campo para DDD e número, com orientação para informar
    somente números;
-   **Data da retirada:** campo de seleção de data;
-   **Horário:** campo de seleção de horário.

A tela apresenta ainda um aviso informativo de "Retirada na loja",
indicando funcionamento todos os dias, das 06h às 22h, e orientando o
cliente a escolher o melhor horário. Na parte inferior há os botões
"Continuar" e "Voltar".

Os dados informados nesta etapa devem ser mantidos ao avançar e ao
retornar entre as etapas, permitindo que o cliente revise ou corrija as
informações antes da confirmação.

### 10.9 Etapa 3 --- Escolha da forma de pagamento

Na terceira etapa, intitulada "Escolha como pagar", o cliente seleciona
uma das formas de pagamento apresentadas:

-   **PIX:** identificado como uma opção prática, rápida e segura;
-   **Cartão:** identificado como opção de crédito ou débito.

A opção selecionada recebe um destaque visual e um indicador de seleção.
A tela também apresenta uma mensagem de "Pagamento seguro", informando
que os dados são tratados com segurança. Os botões disponíveis são
"Revisar pedido", para avançar à conferência final, e "Voltar", para
retornar à etapa anterior.

A forma de pagamento escolhida deve ser mantida no pedido e apresentada
na etapa de revisão. Quando o pagamento por cartão for utilizado, a
interface de revisão pode apresentar somente informações parciais do
cartão, como os últimos quatro dígitos, sem expor integralmente os dados
sensíveis.

### 10.10 Etapa 4 --- Revisão e confirmação

A quarta etapa apresenta a tela "Está tudo certo?", destinada à
conferência das informações antes do registro definitivo da encomenda. O
conteúdo é organizado em blocos:

-   **Identificação:** nome para retirada e telefone, com opção
    "Editar";
-   **Retirada:** data e horário escolhidos, com opção "Editar";
-   **Pagamento:** forma selecionada, com opção "Editar";
-   **Resumo financeiro:** parcelamento, juros e total da encomenda.

Na demonstração de pagamento por cartão, o resumo apresenta cartão
identificado pelos quatro últimos dígitos, pagamento em 1 parcela, juros
de R\$ 0,00 e total de R\$ 54,00. Esses dados são exemplos de
preenchimento e não definem uma condição obrigatória para todos os
pedidos.

A tela apresenta também um quadro destacado com o total da encomenda e a
quantidade de itens selecionados, seguido de um resumo do pagamento. O
botão "Confirmar encomenda" conclui o fluxo de registro, enquanto
"Voltar" permite retornar à etapa anterior. Os comandos "Editar" devem
permitir corrigir diretamente os dados da seção correspondente.

### 10.11 Confirmação de encomenda registrada

Após a confirmação, o sistema apresenta uma tela de sucesso com um ícone
de confirmação e a mensagem **"Encomenda registrada!"**, acompanhada da
identificação "Padaria Martins". O texto informa que a encomenda foi
registrada com sucesso e que está aguardando a confirmação do pagamento
e o início da preparação.

A tela reúne os principais dados do pedido:

-   Nome para retirada;
-   Data da retirada;
-   Horário da retirada;
-   Forma de pagamento;
-   Total da encomenda.

Também apresenta uma mensagem de agradecimento pela escolha da Padaria
Martins e o botão "Voltar ao início". Esse botão deve direcionar o
cliente para a página inicial da aplicação.

O estado "Encomenda registrada" não deve ser confundido com "Pagamento
aprovado" ou "Encomenda pronta". A própria mensagem da tela informa que
ainda são aguardadas a confirmação do pagamento e o início da
preparação. A situação efetiva do pagamento deve ser atualizada conforme
o retorno do meio ou serviço de pagamento utilizado.

### 10.12 Requisitos funcionais complementares --- finalização de encomendas

Os requisitos abaixo dão continuidade aos requisitos R.F. 25 a R.F. 30,
documentados anteriormente.

**R.F. 31 --- Conferência dos itens da encomenda:** Permite visualizar
os produtos selecionados, suas quantidades, preços unitários, subtotais
e o total antes de informar os dados de retirada.

**Dados necessários:** identificador da encomenda, produtos
selecionados, quantidades, preços unitários, subtotais e valor total.

**Usuários:** Cliente.

**R.F. 32 --- Registro dos dados para retirada:** Permite informar o
nome da pessoa responsável pela retirada, telefone, data e horário
desejados.

**Dados necessários:** nome para retirada, telefone com DDD, data da
retirada e horário da retirada.

**Usuários:** Cliente.

**R.F. 33 --- Seleção da forma de pagamento da encomenda:** Permite
escolher entre PIX e cartão e manter a opção escolhida durante a
navegação pelas etapas de finalização.

**Dados necessários:** identificador da encomenda, forma de pagamento
selecionada e referência do meio de pagamento, quando aplicável.

**Usuários:** Cliente.

**R.F. 34 --- Revisão dos dados da encomenda:** Apresenta os dados de
identificação, retirada, pagamento e valores para conferência antes da
confirmação, permitindo acessar a edição das informações.

**Dados necessários:** nome para retirada, telefone, data e horário,
forma de pagamento, itens, quantidades, valores, parcelamento e juros,
quando aplicáveis.

**Usuários:** Cliente.

**R.F. 35 --- Confirmação e registro da encomenda:** Registra a
encomenda após a confirmação do cliente e apresenta uma tela de sucesso
com os principais dados do pedido e sua situação inicial.

**Dados necessários:** identificador da encomenda, dados para retirada,
itens, quantidades, valor total, forma de pagamento e situação do
pedido.

**Usuários:** Cliente.

**R.F. 36 --- Consulta do resumo da encomenda registrada:** Apresenta ao
cliente os dados essenciais da encomenda registrada, incluindo nome para
retirada, data, horário, forma de pagamento e total.

**Dados necessários:** identificador da encomenda, nome para retirada,
data, horário, forma de pagamento e valor total.

**Usuários:** Cliente.

### 10.13 Regras de negócio complementares --- finalização de encomendas

**RN26 --- Conferência da encomenda:** Antes de preencher os dados de
retirada, o sistema deverá apresentar os produtos selecionados, suas
quantidades, subtotais e o total calculado.

**RN27 --- Dados para retirada:** Para registrar a encomenda, deverão
ser informados os dados solicitados para identificação e agendamento da
retirada: nome, telefone, data e horário.

**RN28 --- Horário de funcionamento para retirada:** A interface informa
que a retirada na loja funciona todos os dias, das 06h às 22h. A seleção
de horário deverá respeitar o período de atendimento configurado pela
padaria.

**RN29 --- Forma de pagamento obrigatória:** O cliente deverá selecionar
PIX ou cartão antes de avançar para a revisão final.

**RN30 --- Persistência dos dados entre etapas:** Os produtos
selecionados, os dados para retirada e a forma de pagamento deverão ser
preservados durante a navegação entre as etapas, inclusive quando o
cliente retornar para editar informações.

**RN31 --- Revisão antes da confirmação:** O sistema deverá
disponibilizar uma etapa para conferência dos dados e permitir a edição
das informações antes do registro da encomenda.

**RN32 --- Registro da encomenda:** A encomenda somente deverá ser
registrada após a ação de confirmação do cliente na etapa final.

**RN33 --- Situação inicial da encomenda:** Após o registro, a interface
deverá informar que a encomenda foi registrada e apresentar sua
situação. O registro não poderá ser interpretado automaticamente como
confirmação do pagamento ou conclusão da preparação.

**RN34 --- Exibição dos dados confirmados:** A tela de sucesso deverá
apresentar os dados principais que foram informados e confirmados pelo
cliente, incluindo retirada, pagamento e valor total.

**RN35 --- Retorno ao início:** A tela de sucesso deverá oferecer uma
opção para retornar à página inicial da aplicação.

### 10.14 Observações sobre as novas telas

As novas imagens documentam o fluxo completo de montagem e registro de
uma encomenda, desde a conferência dos produtos até a apresentação da
confirmação. Os valores, nomes, telefones, datas, horários e dados de
cartão visíveis nas capturas são exemplos utilizados na demonstração e
não devem ser tratados como informações reais ou fixas.

As telas mostram retirada na loja, com indicação de funcionamento das
06h às 22h. Não há, nas imagens recebidas, demonstração de entrega em
endereço, cálculo de frete, integração efetiva com operadora de cartão
ou confirmação real de pagamento. Esses recursos não devem ser
considerados implementados apenas com base nas telas.

A tela final informa que a encomenda está aguardando a confirmação do
pagamento e o início da preparação. Portanto, o sistema deverá
distinguir o registro da encomenda dos estados posteriores de pagamento
e produção.

### ## 11.[3:] Interface: perfil, favoritos, avaliações, compras anteriores, preparados e cupons

Esta seção documenta as funcionalidades apresentadas na área de perfil
do cliente e nas páginas acessadas por ela. As telas demonstram recursos
de consulta e gerenciamento da conta, recuperação de compras anteriores,
produtos favoritos, avaliações, acompanhamento de produtos preparados e
programa de fidelidade com cupons. Os dados pessoais, quantidades,
datas, preços, códigos e pedidos exibidos nas capturas são exemplos da
demonstração e não devem ser considerados dados fixos ou registros reais
de produção.

### 11.1 Página inicial do perfil e dados da conta

A página "Meu Perfil" reúne os dados da conta do usuário e atalhos para
as funcionalidades de relacionamento e benefícios. A interface mantém a
identidade visual da Padaria Martins, com fundo em tons claros, cartões
arredondados, detalhes em marrom e dourado, títulos serifados e
navegação inferior.

Na parte superior, a tela apresenta o título "Meu Perfil" e um texto de
apoio informando que aquele é o espaço para acompanhar pedidos,
favoritos e benefícios. O cartão "Seu perfil" destaca a foto, o nome de
usuário e o e-mail da conta. Um botão com ícone de câmera permite
selecionar uma nova imagem para a foto de perfil.

A seção expansível "Minha conta" apresenta os dados cadastrados em
formato de leitura:

-   Nome de usuário;
-   E-mail;
-   Foto de perfil, indicando se é uma imagem personalizada.

A captura de demonstração mostra o usuário "admin", o e-mail
"admin@admin.com" e a indicação "Foto personalizada". Esses dados servem
apenas para documentar os campos exibidos na interface.

A página também apresenta a seção "Pedidos", com atalhos para "Comprar
novamente", "Favoritos", "Avaliados" e "Preparados". Em seguida, a seção
"Benefícios e pagamentos", identificada como "Carteira", disponibiliza
atalhos para "Cupons Grátis", "Meus Cupons", "Meus Selos", "Meus
Cartões" e "Meu PIX". Ao final, há a opção "Sair da conta".

### 11.2 Comprar novamente --- histórico de produtos comprados

A opção "Comprar novamente" direciona o cliente para uma página
intitulada "Seus favoritos de sempre". A tela apresenta um bloco
introdutório com o texto "Seus pedidos de sempre" e explica que o
cliente pode encontrar produtos já comprados e pedir novamente com
facilidade.

Os produtos anteriormente comprados são apresentados em cartões com
fotografia, nome e preço. Cada cartão oferece uma ação "Comprar
novamente", acompanhada de texto auxiliar para adicionar o produto ao
carrinho. A interface demonstra, entre outros, os seguintes itens:

-   Suco de laranja --- R\$ 5,00;
-   Bolo de cenoura --- R\$ 17,00;
-   Abacaxi com hortelã --- R\$ 8,00.

A ação de recompra deve adicionar o produto correspondente ao carrinho
atual, respeitando a disponibilidade e o preço vigente no momento da
nova compra. A tela não deve reutilizar automaticamente preços antigos
quando houver alteração no cadastro do produto.

### 11.3 Favoritos

A página "Favoritos" permite consultar os produtos que o cliente marcou
para encontrar com facilidade posteriormente. A interface apresenta o
título "Favoritos", o subtítulo "Seus queridinhos" e três abas de
navegação: "Favoritos", "Avaliados" e "Preparados".

Na seção de favoritos, um cartão reúne o ícone de coração, a
identificação "Seus queridinhos", o título "Favoritos" e um contador da
quantidade de itens. Cada produto é apresentado com imagem, indicação
"Favorito", nome, preço e botão "Ver produto". Um botão de coração
permite retirar o item da lista de favoritos.

A demonstração apresenta um item salvo:

-   Brigadeiro --- R\$ 6,00.

O sistema deverá manter os favoritos associados ao usuário autenticado.
Ao marcar ou desmarcar um produto, a lista e seu contador deverão ser
atualizados.

### 11.4 Avaliados --- produtos aguardando avaliação e avaliações realizadas

A aba "Avaliados" reúne as experiências do cliente com os produtos
comprados. A página apresenta o título "Avaliados", o subtítulo "Suas
avaliações" e um cartão-resumo identificado como "Suas experiências",
com contador de itens.

A primeira parte da tela apresenta a seção "Sua opinião importa" e o
título "Produtos para avaliar", acompanhados de uma mensagem convidando
o cliente a contar como foi sua experiência. Os produtos já comprados
que ainda podem receber avaliação aparecem em cartões com imagem,
indicação "Já comprou", nome, preço e botão "Avaliar produto".

Entre os exemplos visíveis nas telas estão:

-   Vitamina de abacate --- R\$ 7,00;
-   Abacaxi com hortelã --- R\$ 8,00;
-   Coxinha de frango --- R\$ 5,50.

Após a avaliação, o produto passa a integrar a área "Minhas avaliações".
Cada registro apresenta imagem, indicação "Avaliado", nome do produto,
nota em estrelas, comentário escrito pelo cliente e botão "Editar
avaliação". As telas demonstram exemplos como Café Mocha, Coxinha de
frango e Suco de laranja. Os comentários e as notas exibidos são dados
ilustrativos da interface.

A documentação também registra uma área de "Avaliações especiais", que
apresenta avaliações de clientes em formato de destaque, com produto,
nota e comentário. A interface utiliza um carrossel com indicadores de
navegação para percorrer as avaliações apresentadas.

O sistema deverá distinguir produtos comprados ainda não avaliados
daqueles que já possuem avaliação. A edição deve permitir alterar a nota
e o comentário de uma avaliação existente, sem criar registros
duplicados.

### 11.5 Preparados --- produtos comprados e histórico de pedidos

A aba "Preparados" apresenta os produtos relacionados aos pedidos do
cliente e o histórico de suas compras. A tela utiliza o título
"Preparados", o subtítulo "Seus pedidos" e as mesmas abas de navegação
para "Favoritos", "Avaliados" e "Preparados".

Na seção "Produtos", o título "O que você já experimentou" antecede uma
lista de produtos comprados. Os cartões apresentam imagem, indicação "Já
comprou", nome, preço e ação para avaliar o produto. A demonstração
exibe, por exemplo, Vitamina de abacate (R\$ 7,00), Abacaxi com hortelã
(R\$ 8,00), Suco de laranja e Coxinha de frango (R\$ 5,50).

A seção "Histórico" apresenta os pedidos anteriores em cartões
individuais, com número do pedido, data, produtos, quantidades, valores
e total. Nas capturas, são exibidos os seguintes exemplos:

-   **Pedido #24 --- 27/11/2026:** 2 unidades de Vitamina de abacate
    (R\$ 14,00) e 5 unidades de Abacaxi com hortelã (R\$ 37,20), total
    de R\$ 51,20.
-   **Pedido #23 --- 27/11/2026:** 3 unidades de Suco de laranja (R\$
    15,00), total de R\$ 15,00.
-   **Pedido #22 --- 25/11/2026:** aparece parcialmente na captura, sem
    informações suficientes para registrar todos os itens e o total.

A quantidade "24" exibida no contador da aba é um dado de demonstração
da interface e não deve ser interpretada como quantidade fixa de
pedidos. O histórico deverá ser carregado a partir dos pedidos
associados ao usuário e apresentar os valores efetivamente registrados
em cada compra.

### 11.6 Carteira --- benefícios e formas de pagamento

A seção "Carteira" reúne recursos de fidelidade e pagamento. Na página
inicial do perfil, os atalhos apresentados são:

-   **Cupons Grátis:** acesso aos prêmios disponíveis para retirada na
    loja;
-   **Meus Cupons:** consulta dos descontos disponíveis ao cliente;
-   **Meus Selos:** acompanhamento das recompensas acumuladas;
-   **Meus Cartões:** consulta das formas de pagamento cadastradas;
-   **Meu PIX:** acesso à funcionalidade de pagamento via PIX.

Cada atalho é apresentado em um cartão com ícone, título, texto
explicativo e seta de acesso. O cartão "Cupons Grátis" possui destaque
visual e selo "Grátis".

### 11.7 Cupons grátis --- programa de fidelidade

A página "Cupons Grátis" apresenta o programa de fidelidade da Padaria
Martins. O cabeçalho informa "Programa de fidelidade" e explica que os
cupons são presentes por fazer parte da história da padaria. Um bloco de
destaque apresenta a mensagem "Seu esforço virou recompensa" e explica
que completar a cartela de selos permite conquistar recompensas
especiais.

Um cartão-resumo exibe a quantidade de cupons conquistados. Na
demonstração, o contador apresenta 2 prêmios registrados na carteira,
acompanhado de um botão para atualizar ou recarregar as informações.

A página divide os prêmios em duas categorias:

**Disponíveis:** apresenta os cupons que ainda podem ser utilizados.
Cada cartão identifica a Padaria Martins, informa a situação
"Disponível", descreve o benefício, mostra o código do prêmio, a
validade quando informada, a data de conquista e as instruções para
retirada na loja. A captura demonstra um prêmio de **25% de desconto**,
com o código **MARTINS-350BBA**, conquistado em **25/11/2026**. A
validade aparece como "Não informada". A orientação é apresentar o
código no atendimento da Padaria Martins para retirar o prêmio.

**Já utilizados:** apresenta os cupons resgatados, com a situação
"Utilizado", descrição do benefício, código e data de utilização. A
captura demonstra o prêmio **Café grátis**, código **MARTINS-843438**,
utilizado em **25/11/2026**. O cartão informa que o prêmio já foi
utilizado e não está mais disponível para uma nova retirada.

A interface diferencia visualmente cupons disponíveis e utilizados. O
código do cupom disponível possui um botão para copiar, facilitando sua
apresentação no estabelecimento.

### 11.8 Requisitos funcionais complementares --- perfil e relacionamento com o cliente

Os requisitos abaixo complementam os requisitos funcionais documentados
nas seções anteriores.

**R.F. 37 --- Consulta do perfil:** Permite ao cliente visualizar os
dados básicos de sua conta, incluindo nome de usuário, e-mail e foto de
perfil.

**Dados necessários:** idUsuario, nome de usuário, e-mail e referência
da imagem de perfil.

**Usuários:** Cliente autenticado.

**R.F. 38 --- Alteração da foto de perfil:** Permite selecionar e
atualizar a imagem utilizada na identificação da conta.

**Dados necessários:** idUsuario, arquivo ou endereço da imagem e
informações de armazenamento da foto.

**Usuários:** Cliente autenticado.

**R.F. 39 --- Acesso aos atalhos do perfil:** Disponibiliza, a partir da
página de perfil, acesso às áreas de recompra, favoritos, avaliações,
produtos preparados, cupons, selos e formas de pagamento.

**Dados necessários:** idUsuario, rotas das funcionalidades e
indicadores de quantidade quando aplicáveis.

**Usuários:** Cliente autenticado.

**R.F. 40 --- Consulta de compras anteriores para recompra:** Lista
produtos presentes em compras anteriores e disponibiliza uma ação para
adicioná-los novamente ao carrinho.

**Dados necessários:** idUsuario, idPedido, idProduto, nome, imagem,
preço vigente e disponibilidade.

**Usuários:** Cliente autenticado.

**R.F. 41 --- Gerenciamento de favoritos:** Permite consultar, adicionar
e remover produtos da lista de favoritos do cliente.

**Dados necessários:** idUsuario, idProduto e data de inclusão, quando
registrada.

**Usuários:** Cliente autenticado.

**Dados necessários:** idUsuario, idProduto, idPedido, nome, imagem,
preço e situação da avaliação.

**Usuários:** Cliente autenticado.

**R.F. 43 --- Registro de avaliação de produto:** Permite registrar uma
nota em estrelas e um comentário sobre um produto comprado.

**Dados necessários:** idUsuario, idProduto, idPedido, nota, comentário
e data da avaliação.

**Usuários:** Cliente autenticado.

**R.F. 44 --- Edição de avaliação:** Permite alterar a nota e o
comentário de uma avaliação já registrada pelo próprio cliente.

**Dados necessários:** idAvaliacao, idUsuario, nota atualizada,
comentário atualizado e data da alteração.

**Usuários:** Cliente autenticado.

**R.F. 45 --- Consulta de produtos preparados e pedidos anteriores:**
Apresenta os produtos comprados e o histórico de pedidos do cliente,
incluindo itens, quantidades, valores e totais.

**Dados necessários:** idUsuario, idPedido, data, itens do pedido,
quantidades, preços unitários, subtotais e total.

**Usuários:** Cliente autenticado.

**R.F. 46 --- Consulta da carteira de benefícios:** Apresenta os atalhos
e informações dos recursos de cupons grátis, cupons de desconto, selos e
formas de pagamento.

**Dados necessários:** idUsuario, saldos ou contadores, cupons, selos e
referências das formas de pagamento.

**Usuários:** Cliente autenticado.

**R.F. 47 --- Consulta de cupons grátis:** Lista os prêmios conquistados
pelo cliente, separando os disponíveis dos já utilizados.

**Dados necessários:** idUsuario, idCupom, descrição do prêmio, código,
situação, data de conquista, validade e data de utilização.

**Usuários:** Cliente autenticado.

**R.F. 48 --- Cópia do código de cupom:** Permite copiar o código de um
prêmio disponível para facilitar sua apresentação no estabelecimento.

**Dados necessários:** código do cupom e situação de disponibilidade.

**Usuários:** Cliente autenticado.

**R.F. 49 --- Consulta de avaliações especiais:** Apresenta avaliações
selecionadas para destaque, contendo produto, nota e comentário, com
navegação entre os registros disponíveis.

**Dados necessários:** idAvaliacao, produto, imagem, nota, comentário e
indicador de publicação ou destaque.

**Usuários:** Usuário não autenticado e cliente, quando a seção estiver
pública.

### 11.9 Regras de negócio complementares --- perfil e relacionamento

**RN36 --- Acesso aos dados da conta:** O cliente deverá visualizar
apenas os dados de perfil associados à própria conta autenticada.

**RN37 --- Atualização da foto:** A foto de perfil deverá ser atualizada
somente após a seleção válida de uma nova imagem e a confirmação de seu
armazenamento.

**RN38 --- Favoritos por usuário:** Cada lista de favoritos deverá estar
vinculada ao usuário correspondente, impedindo que alterações de um
cliente modifiquem a lista de outro.

**RN39 --- Recompra com preço vigente:** A ação "Comprar novamente"
deverá adicionar o produto ao carrinho considerando o preço e a
disponibilidade atuais, e não necessariamente os valores da compra
anterior.

**RN40 --- Elegibilidade para avaliação:** A avaliação deverá estar
vinculada a um produto efetivamente comprado pelo cliente, conforme as
regras de negócio da aplicação.

**RN41 --- Uma avaliação editável por registro de compra e produto:**
Quando a aplicação permitir apenas uma avaliação por produto em cada
compra, uma nova avaliação deverá ser bloqueada caso já exista registro
correspondente; nesse caso, deverá ser oferecida a edição.

**RN42 --- Histórico individual:** O cliente deverá consultar somente os
pedidos associados à sua própria conta.

**RN43 --- Separação das situações de cupom:** Os cupons deverão ser
classificados de acordo com sua situação, distinguindo prêmios
disponíveis de prêmios já utilizados.

**RN44 --- Uso único do prêmio:** Um cupom marcado como utilizado não
poderá ser resgatado novamente, salvo se uma regra promocional
específica determinar outra condição.

**RN45 --- Validade do cupom:** Quando houver data de validade
cadastrada, o sistema deverá impedir o resgate após o vencimento. Quando
não houver validade informada, a interface deverá apresentar essa
ausência sem inventar uma data.

**RN46 --- Integridade do código:** Cada código de prêmio deverá
identificar o cupom correspondente e ser validado antes de registrar o
resgate.

**RN47 --- Cópia de código disponível:** A ação de copiar deverá ser
disponibilizada para códigos que possam ser utilizados e não deverá
alterar a situação do cupom.

**RN48 --- Contadores dinâmicos:** Os números exibidos nos cartões e
atalhos do perfil deverão refletir os dados associados ao cliente e ser
atualizados após alterações relevantes.

**RN49 --- Avaliações especiais:** Somente avaliações autorizadas para
exibição pública deverão aparecer na área de avaliações especiais.

### 11.10 Observações sobre as novas telas

Navegação entre o perfil, as compras anteriores, os favoritos, as
avaliações, os produtos preparados e a carteira de benefícios. Os
números exibidos nos contadores, os produtos, preços, pedidos, datas,
comentários e códigos de cupons são dados demonstrativos. Eles devem ser
substituídos pelos registros efetivos do banco de dados durante a
execução do sistema.

As telas de "Meus Selos", "Meus Cartões" e "Meu PIX" também apresentam o
conteúdo interno dessas páginas; em caso de divergência, devem
prevalecer as regras detalhadas nas subseções 10.11 a 10.13.

Da mesma forma, a interface de cupons apresenta a visualização e a cópia
do código, além das situações disponível e utilizado. A validação
efetiva do prêmio no atendimento da loja depende de uma operação de
resgate integrada ao sistema e não pode ser considerada comprovada
apenas pela captura de tela.

A navegação inferior mantém acesso às áreas principais da aplicação:
Home, Cardápio, Perfil, Carrinho e Encomenda. Nas páginas internas de
favoritos, avaliações e preparados, as abas permitem alternar entre
essas três áreas sem retornar obrigatoriamente à página inicial do
perfil.

### 11.11 Meus Selos --- cartela do programa de fidelidade

A página "Meus Selos" apresenta a cartela de fidelidade da Padaria
Martins. O cabeçalho informa que, **a cada compra de R\$ 20,00 ou mais,
o cliente ganha 1 selo**. Ao completar os 10 selos, o cliente
desbloqueia uma recompensa.

A seção "Sua coleção" exibe o cartão de fidelidade, o contador de selos
acumulados em relação à meta de 10 e uma barra de progresso percentual.
A cartela representa os dez espaços necessários para completar o ciclo,
com os espaços de selos e o espaço de prêmio. Quando nenhum selo foi
acumulado, o contador e o progresso aparecem zerados e a interface
informa quantos selos faltam.

A área "Como funciona?" apresenta três etapas:

1.  **Faça uma compra:** realize uma compra de R\$ 20,00 ou mais.
2.  **Ganhe um selo:** após a confirmação do pagamento de uma compra
    válida, receba 1 selo.
3.  **Resgate seu prêmio:** ao completar 10 selos, o sistema
    disponibiliza uma recompensa/cupom na carteira do cliente.

Os selos devem ser contabilizados por compras válidas, e não por
quantidade de produtos. Uma compra que atinja o valor mínimo gera um
selo, conforme a regra demonstrada. A interface não demonstra acúmulo de
vários selos em uma mesma compra acima do mínimo; portanto, não se deve
presumir essa conversão sem uma regra promocional adicional.

### 11.12 Meus Cartões --- cartões de pagamento cadastrados

A página "Meus cartões" permite consultar e gerenciar cartões de
pagamento associados à conta. A interface apresenta um carrossel de
cartões cadastrados, com identificação da bandeira, número mascarado,
nome do titular e validade. Há controles para navegar entre os cartões,
remover um cartão e definir um cartão como principal para as próximas
compras. A tela também apresenta a opção "Adicionar cartão".

O formulário de inclusão apresenta uma prévia visual do cartão e os
campos:

-   Nome do titular;
-   Número do cartão;
-   Validade;
-   CVV;
-   Bandeira (por exemplo, Visa ou Mastercard).

A tela identifica explicitamente o cartão como fictício e informa que os
dados são utilizados somente para simulação. Também informa que apenas a
bandeira, os últimos quatro números, o titular e a validade são
armazenados. O CVV não deve ser armazenado. A interface apresenta aviso
de que nenhuma cobrança real é realizada e que os cartões servem apenas
para testar a carteira e o checkout.

Em ambiente de produção, o armazenamento e o processamento de cartões
deverão utilizar uma solução de pagamento apropriada, com tokenização e
requisitos de segurança aplicáveis. Não se deve armazenar número
completo ou CVV em texto simples. A demonstração visual não comprova
integração com uma operadora ou realização de transações reais.

### 11.13 Meu PIX --- demonstração do pagamento por PIX

A página "Meu PIX" apresenta uma experiência demonstrativa de pagamento
da Padaria Martins. A tela contém identificação "Carteira Digital",
título "Meu PIX", um aviso de ambiente de demonstração e um cartão com
QR Code ilustrativo. Também disponibiliza o código PIX demonstrativo em
formato copiável, a identificação do beneficiário, o valor ilustrativo e
o status da operação.

Na captura, o beneficiário é "Padaria Martins", o valor ilustrativo é
R\$ 25,00 e o status aparece como "Demonstração". Há também um campo
para alterar o valor ilustrativo. A própria interface informa que o QR
Code e o código não representam uma cobrança PIX real e não movimentam
dinheiro; alterar o valor não gera cobrança.

Consequentemente, essa tela deve ser tratada como protótipo/simulação.
Uma cobrança real exigiria integração com um provedor ou instituição de
pagamento, geração de cobrança vinculada ao pedido, prazo de validade e
confirmação de pagamento recebida pelo serviço integrado. O sistema não
poderá marcar uma compra como paga apenas porque o cliente visualizou ou
copiou o código demonstrativo.

### 11.14 Regras de geração e utilização dos cupons de recompensa

As recompensas geradas pela conclusão da cartela de selos são
**aleatórias**. O cliente não escolhe previamente qual prêmio receberá.
Ao completar 10 selos, o sistema deverá sortear ou atribuir uma das
recompensas elegíveis configuradas pela padaria e registrar o resultado
na carteira do cliente. O catálogo de recompensas pode incluir produtos
gratuitos ou descontos em dinheiro/percentuais, conforme as opções
cadastradas pela administração.

A forma de utilização depende do tipo de prêmio:

**Prêmio de comida ou produto grátis:** o resgate é presencial. O
cliente deverá ir até a loja e apresentar o código do cupom ao atendente
para conferir e retirar o produto gratuito. Esse benefício não deve ser
tratado como desconto aplicável no aplicativo ou automaticamente abatido
de uma encomenda.

**Prêmio de desconto em dinheiro ou percentual:** pode ser utilizado
tanto nas compras realizadas presencialmente na loja quanto nas compras
feitas pelo aplicativo, desde que o cupom esteja válido e respeite suas
condições. No aplicativo, o cliente informa o código no campo de cupom
da etapa de compra para validação e aplicação do desconto. Na loja,
apresenta o código para que o atendente valide e aplique o benefício à
compra.

**Restrição para encomendas:** cupons de desconto não são aplicáveis a
encomendas. Mesmo quando o desconto for válido para compras presenciais
e pelo aplicativo, ele não deverá ser aplicado ao fluxo de encomendas. A
validação deve identificar o tipo de operação para impedir o uso
indevido.

A tela de cupons deverá informar claramente o tipo de benefício, as
instruções de resgate, o código, a situação e a validade, quando houver.
Após a confirmação do resgate, o cupom deverá mudar de "Disponível" para
"Utilizado", impedindo novo uso. A cópia do código é apenas uma
conveniência e não equivale ao resgate nem altera a situação do cupom.

### 11.15 Requisitos funcionais complementares --- selos, cartões, PIX e cupons

**R.F. 50 --- Consulta da cartela de selos:** Permite ao cliente
visualizar a quantidade de selos acumulados, a meta de 10, a barra de
progresso e a quantidade restante para completar a cartela.

**Dados necessários:** idUsuario, quantidade de selos válidos, meta da
cartela, progresso e histórico de compras elegíveis.

**Usuários:** Cliente autenticado.

**R.F. 51 --- Concessão de selo por compra válida:** Registra 1 selo
após a confirmação do pagamento de uma compra elegível de valor igual ou
superior a R\$ 20,00.

**Dados necessários:** idUsuario, idPedido, valor elegível da compra,
status do pagamento e data de concessão.

**Usuários:** Sistema, após confirmação do pagamento.

**R.F. 52 --- Geração aleatória de recompensa:** Ao completar 10 selos,
atribui aleatoriamente uma recompensa entre as opções ativas e elegíveis
configuradas pela padaria, gerando um cupom individual.

**Dados necessários:** idUsuario, cartela concluída, catálogo de
recompensas elegíveis, tipo de prêmio, código único, data de geração e
validade quando aplicável.

**Usuários:** Sistema.

**R.F. 53 --- Consulta e gerenciamento de cartões:** Permite listar
cartões cadastrados, navegar entre eles, remover um cartão e definir um
cartão principal.

**Dados necessários:** idUsuario, idCartao, bandeira, últimos quatro
dígitos, titular, validade, indicador de cartão principal e
referência/token do provedor quando aplicável.

**Usuários:** Cliente autenticado.

**R.F. 54 --- Cadastro de cartão:** Permite informar os dados
necessários para cadastrar um cartão, apresentando a prévia e as
orientações de segurança correspondentes ao ambiente de execução.

**Dados necessários:** titular, número do cartão, validade, CVV,
bandeira e token de pagamento quando houver integração.

**Usuários:** Cliente autenticado.

**R.F. 55 --- Consulta da interface PIX:** Apresenta QR Code, código
copiável, beneficiário, valor e situação da operação, distinguindo
claramente simulação de cobrança real.

**Dados necessários:** identificador da cobrança, beneficiário, valor,
código/QR Code, validade e status retornado pelo serviço de pagamento;
em demonstração, indicador explícito de simulação.

**Usuários:** Cliente.

**R.F. 56 --- Validação e aplicação de cupom de desconto:** Permite
validar o código de um cupom de desconto e aplicá-lo a uma compra
elegível realizada na loja ou no aplicativo, recalculando o total.

**Dados necessários:** código, tipo e valor do desconto, validade,
situação, condições de uso, canal da compra, tipo de operação e total
elegível.

**Usuários:** Cliente e funcionário/atendente, conforme o canal.

**R.F. 57 --- Resgate presencial de produto grátis:** Permite ao
atendente consultar e validar o código de um cupom de produto gratuito
apresentado pelo cliente na loja e registrar o resgate.

**Dados necessários:** código do cupom, id do prêmio, produto concedido,
situação, data, usuário/atendente responsável e estabelecimento.

**Usuários:** Cliente e funcionário/atendente.

**R.F. 58 --- Consulta do histórico de recompensas:** Permite visualizar
cupons disponíveis e utilizados, com identificação do benefício, código,
data de geração, validade e informações de resgate.

**Dados necessários:** idUsuario, idCupom, tipo de recompensa,
descrição, código, situação, data de geração, validade e data/canal de
utilização.

**Usuários:** Cliente autenticado.

### 11.16 Regras de negócio complementares --- selos, cartões, PIX e cupons

**RN50 --- Valor mínimo para selo:** Cada compra válida com valor igual
ou superior a R\$ 20,00 concede 1 selo ao cliente.

**RN52 --- Meta da cartela:** A cartela é concluída ao atingir 10 selos
válidos. O sistema deverá atualizar o contador e o progresso conforme os
selos forem concedidos.

**RN53 --- Recompensa aleatória:** Ao completar a cartela, o cliente
receberá uma recompensa escolhida aleatoriamente entre as recompensas
elegíveis e ativas. Não deverá ser permitido ao cliente escolher ou
trocar o prêmio, salvo se houver campanha específica configurada.

**RN54 --- Código individual do prêmio:** Cada recompensa gerada deverá
possuir código único, vinculado ao cliente e ao benefício
correspondente.

**RN55 --- Resgate de produto gratuito na loja:** Cupons que concedem
comida ou produto grátis deverão ser resgatados presencialmente. O
cliente deverá apresentar o código na loja e o atendente deverá
validá-lo antes de entregar o produto.

**RN56 --- Aplicação de cupons de desconto:** Cupons que concedem
desconto em dinheiro ou percentual poderão ser utilizados em compras na
loja física e no aplicativo, desde que estejam válidos e atendam às
condições cadastradas.

**RN57 --- Cupons não aplicáveis a encomendas:** Nenhum cupom de
desconto deverá ser aplicado a pedidos classificados como encomenda. A
validação deverá bloquear a aplicação e informar que o benefício não é
válido para encomendas.

**RN58 --- Separação por tipo de recompensa:** O sistema deverá
distinguir cupom de produto grátis de cupom de desconto, exibindo
instruções de uso específicas para cada tipo.

**RN59 --- Uso único:** Um cupom resgatado deverá ser marcado como
utilizado e não poderá ser reutilizado.

**RN60 --- Validação antes do benefício:** A apresentação ou cópia do
código não garante o benefício. A concessão do produto ou aplicação do
desconto dependerá da validação do código e de suas condições no momento
do resgate.

**RN61 --- Cartão principal:** O cliente poderá definir um dos cartões
cadastrados como principal. Essa escolha deverá ser refletida na
interface e considerada como opção padrão nas próximas compras com
cartão, sem impedir a seleção de outro cartão.

**RN62 --- Dados mascarados do cartão:** A consulta da carteira deverá
exibir somente os dados necessários à identificação do cartão, incluindo
bandeira, últimos quatro dígitos, titular e validade. O número completo
e o CVV não deverão ser apresentados após o cadastro.

**RN63 --- Não armazenamento do CVV:** O CVV não deverá ser armazenado
pelo sistema. Em ambiente real, os dados do cartão deverão ser tratados
por provedor de pagamento compatível com os requisitos de segurança
aplicáveis.

**RN64 --- Remoção de cartão:** A remoção deverá desvincular o cartão da
carteira do cliente. Caso seja o cartão principal, o sistema deverá
solicitar ou aplicar a definição de outro cartão principal, quando
houver.

**RN65 --- PIX demonstrativo:** QR Code e código identificados como
demonstração não poderão gerar cobrança nem movimentar dinheiro. O valor
editável na tela demonstrativa é apenas ilustrativo.

**RN66 --- Confirmação de PIX real:** Em produção, um pedido somente
poderá ser marcado como pago após confirmação do provedor ou instituição
responsável pela cobrança, e não pela simples cópia ou leitura do
código.

### 11.17 Observações sobre as telas complementares da carteira

As capturas recebidas em 27/11/2026 documentam o conteúdo interno de
"Meus Selos", "Meus Cartões" e "Meu PIX", além de novas informações
sobre os cupons e recompensas. Os números, nomes, códigos, valores,
cartões, QR Code e dados apresentados nas telas são exemplos de
demonstração, não devendo ser tratados como registros reais ou valores
fixos.

A interface de cartões é explicitamente identificada como simulação. A
interface PIX também informa que o QR Code e o código são ilustrativos e
não movimentam dinheiro. A documentação descreve o comportamento
esperado da funcionalidade, mas não presume que exista integração real
com instituições financeiras ou operadoras de cartão.

As regras de utilização de cupons são as seguintes: prêmios de comida
grátis são resgatados presencialmente na loja mediante apresentação e
validação do código; descontos em dinheiro ou percentuais podem ser
utilizados em compras na loja e no aplicativo, mas não em encomendas.

### 11.18 Componentes compartilhados: cabeçalho, navegação inferior e cartões salvos

Esta subseção registra comportamentos confirmados pelo código-fonte dos
componentes `AppHeader`, `BottomNav` e `CartoesSalvos`. A documentação
descreve somente o que está implementado nos trechos recebidos, sem
presumir integrações ou persistência que não aparecem nesses
componentes.

#### 11.18.1 Cabeçalho da aplicação --- AppHeader

O componente `AppHeader` apresenta um cabeçalho visual da Padaria
Martins. Sua estrutura contém:

-   Uma área de sobreposição (`banner-overlay`) para organizar o
    conteúdo do banner;
-   Um atalho com ícone de carrinho que direciona para a rota
    `/carrinho`;
-   A imagem da marca carregada do caminho `/img/banner/logo-paes.png`,
    com texto alternativo "Logo da Padaria Martins";
-   O título "Padaria Martins";
-   O slogan "O pão nosso".

O componente utiliza `RouterLink` para a navegação até o carrinho e
mantém a identificação da marca em um componente reutilizável. O trecho
enviado não contém a folha de estilos do cabeçalho, portanto dimensões,
posicionamento responsivo e efeitos visuais específicos dependem do CSS
correspondente.

#### 11.18.2 Navegação inferior --- BottomNav

O componente `BottomNav` implementa uma barra de navegação principal
destinada ao acesso às áreas centrais da aplicação. Os links são
definidos em uma lista e renderizados dinamicamente com `RouterLink`,
ícones do Font Awesome e seus respectivos rótulos.

As opções implementadas são:

  Destino        Ícone                 Rótulo
  -------------- --------------------- -----------
  `/home`        `fa-house`            Home
  `/menu`        `fa-utensils`         Cardápio
  `/perfil`      `fa-user`             Perfil
  `/carrinho`    `fa-bag-shopping`     Carrinho
  `/encomenda`   `fa-calendar-check`   Encomenda

A barra utiliza a classe `bottom-nav` como elemento principal,
`nav-inner` para agrupar os links e `nav-item` para cada opção. O
componente importa o arquivo de estilos `@/assets/css/bottomNav.css`. A
navegação é feita pelas rotas do Vue Router, permitindo que o usuário
acesse diretamente cada área.

O trecho enviado não configura explicitamente uma classe própria para o
estado ativo; a indicação visual da rota atual depende do comportamento
de classes do `RouterLink` e das regras presentes no CSS. A documentação
da interface deve considerar também a necessidade de reservar espaço
inferior nas páginas, para que a barra fixa não cubra conteúdo durante a
rolagem.

#### 11.18.3 Cartões salvos --- componente CartoesSalvos

O componente `CartoesSalvos` recebe por propriedades os cartões
formatados, o estado de exibição do formulário de novo cartão, o índice
do cartão atual, o cartão selecionado e o cartão em exibição. Também
recebe funções para identificar a bandeira, iniciar o cadastro de um
novo cartão, navegar entre os cartões, selecionar o cartão atual e
selecionar um cartão diretamente pelo indicador.

Quando existem cartões cadastrados e o formulário de novo cartão não
está aberto, o componente apresenta a área "Seus cartões", com a
quantidade de cartões salvos e o botão "Novo cartão".

O cartão exibido apresenta:

-   Identificação "PADARIA MARTINS";
-   Bandeira do cartão, obtida pela função `bandeiraCartao`;
-   Número mascarado, mostrando somente os quatro últimos dígitos;
-   Nome do titular;
-   Validade;
-   Selo "Principal", quando o cartão possui essa indicação;
-   Selo de seleção, quando o cartão exibido corresponde ao cartão
    selecionado.

A navegação entre cartões é realizada por botões de anterior e próximo,
apresentados quando existe mais de um cartão. Indicadores individuais
também são exibidos nessa condição, permitindo selecionar diretamente um
cartão pelo índice. A seleção visual é comparada pelo identificador
(`id`) do cartão atual e do cartão selecionado.

Abaixo do carrossel, o componente apresenta uma mensagem contextual:
quando o cartão atual está selecionado, informa que ele foi escolhido
para o pagamento; caso contrário, orienta o usuário a tocar no cartão
para selecioná-lo.

O componente recebe as ações por propriedades e não implementa, no
trecho enviado, chamadas diretas à API, armazenamento local, validação
dos dados do cartão ou processamento de pagamento. Essas
responsabilidades pertencem ao componente ou à lógica que utiliza
`CartoesSalvos`.

### 11.19 Requisitos funcionais complementares --- componentes compartilhados

**R.F. 59 --- Acesso ao carrinho pelo cabeçalho:** Disponibiliza no
cabeçalho da aplicação um atalho para abrir a rota do carrinho.

**Dados necessários:** rota `/carrinho` e identificação acessível do
controle.

**Usuários:** Usuário não autenticado e cliente, conforme as permissões
das rotas.

**R.F. 60 --- Navegação principal entre áreas:** Disponibiliza links
para Home, Cardápio, Perfil, Carrinho e Encomenda por meio de uma barra
de navegação inferior.

**Dados necessários:** destinos das rotas, rótulos e ícones de
navegação.

**Usuários:** Usuários da interface cliente.

**R.F. 61 --- Consulta visual dos cartões salvos:** Apresenta os cartões
cadastrados em formato de carrossel, com dados identificadores
parcialmente mascarados.

**Dados necessários:** id do cartão, bandeira, últimos quatro dígitos,
titular, validade e indicador de cartão principal.

**Usuários:** Cliente autenticado.

**R.F. 62 --- Navegação e seleção de cartão:** Permite navegar entre os
cartões salvos e selecionar o cartão que será utilizado no pagamento.

**Dados necessários:** lista de cartões, índice atual, identificador do
cartão selecionado e ações de navegação/seleção.

**Usuários:** Cliente autenticado.

**R.F. 63 --- Início do cadastro de cartão:** Disponibiliza uma ação
para abrir o fluxo de inclusão de um novo cartão a partir da área de
cartões salvos.

**Dados necessários:** estado de exibição do formulário de novo cartão e
ação de abertura.

**Usuários:** Cliente autenticado.

### 11.20 Regras de negócio complementares --- componentes compartilhados

**RN67 --- Navegação para o carrinho:** O atalho de carrinho presente no
cabeçalho deverá direcionar o usuário à rota `/carrinho`.

**RN68 --- Destinos da navegação inferior:** Cada opção da barra
inferior deverá direcionar para a rota correspondente à sua
funcionalidade: Home, Cardápio, Perfil, Carrinho ou Encomenda.

**RN69 --- Exibição condicional dos cartões:** O carrossel de cartões
salvos deverá ser apresentado quando houver cartões cadastrados e o
formulário de novo cartão não estiver aberto.

**RN70 --- Mascaramento do número:** A interface deverá exibir somente
os quatro últimos dígitos do cartão, mantendo ocultos os demais números.

**RN71 --- Seleção de cartão:** O cartão selecionado deverá receber
indicação visual e ser identificado como escolhido para o pagamento. Um
cartão não selecionado deverá apresentar orientação para que o cliente o
selecione.

**RN72 --- Cartão principal:** Quando o cartão exibido estiver marcado
como principal, a interface deverá apresentar o selo correspondente. A
definição ou alteração dessa condição depende da lógica responsável pelo
gerenciamento da carteira.

**RN73 --- Navegação condicional do carrossel:** Os controles de
anterior, próximo e os indicadores individuais deverão ser apresentados
quando houver mais de um cartão salvo.

**RN74 --- Inclusão de cartão:** A ação "Novo cartão" deverá iniciar a
abertura do fluxo de cadastro, controlado pelo estado recebido pelo
componente.

### 11.21 Observações sobre os componentes enviados

Os trechos recebidos confirmam a existência de componentes reutilizáveis
para o cabeçalho, a navegação inferior e a seleção visual de cartões
salvos. Eles demonstram a estrutura da interface e a comunicação entre
componentes por propriedades e funções. Não comprovam, isoladamente,
autenticação, gravação dos cartões no banco de dados, integração com
provedor de pagamento ou persistência da seleção após recarregar a
página.

O componente `CartoesSalvos` apresenta apenas os dados mascarados
necessários à identificação visual do cartão. A lógica de seleção,
remoção, definição de cartão principal e inclusão de novos cartões é
recebida por propriedades; para documentar seu funcionamento completo,
será necessário analisar também o componente pai e as funções que
implementam essas ações.

### ## 12.[3:] Componentes adicionais enviados --- filtros, recompra, fidelidade e cartões

### 12.1 `CategoryBar.vue` --- filtro de categorias

**Objetivo:** permitir que o cliente filtre os produtos do cardápio por
categoria, mantendo o valor selecionado sincronizado com o componente
pai por meio de `v-model`.

**Comportamentos identificados:** - Recebe `modelValue` como
propriedade, com valor padrão `Todos os produtos`. - Emite
`update:modelValue` quando o cliente seleciona uma opção. - Busca as
categorias na rota
`${VITE_API_BASE_URL || http://127.0.0.1:8000/api}/categorias/` quando o
componente é montado. - Exibe a opção geral "Todos os produtos" e as
categorias retornadas pela API. - Usa `idCategoria` como chave e
`nome_categoria` como texto/valor da categoria. - Abre e fecha o menu
por meio do estado reativo `aberto`. - Indica visualmente quando há uma
categoria específica selecionada e quando o menu está aberto. - Expõe o
método `abrirFiltro` por `defineExpose`, permitindo que o componente pai
controle a abertura. - Importa o estilo `filtroCategorias.css`. - Em
caso de falha na requisição, registra o erro no console; não há, neste
componente, mensagem visual específica para o usuário.

### 12.2 `ComprarNovamente.vue` --- recompra de produto

**Objetivo:** permitir que o cliente adicione novamente ao carrinho um
produto apresentado em um contexto de compras anteriores.

**Comportamentos identificados:** - Recebe o produto pela propriedade
obrigatória `produto`. - Identifica o produto por `idProduto` ou `id`. -
Impede novos cliques enquanto a operação está em andamento. - Lê a lista
`carrinho` do `localStorage`, tratando conteúdo inválido como lista
vazia. - Se o produto já existir no carrinho, incrementa sua quantidade
em uma unidade. - Se ainda não existir, adiciona os dados do produto com
identificador e quantidade inicial igual a 1. - Persiste o carrinho
atualizado no `localStorage`. - Após adicionar o item, navega para a
rota nomeada `carrinho`. - Exibe o estado "Adicionando..." durante a
operação. - Normaliza imagens recebidas em diferentes propriedades
(`imagem_url`, `foto_url`, `imagem`, `foto`, `image`, `image_url` e
`foto_produto`). - Procura primeiro arquivos locais em `../assets/img/`;
também trata URLs externas, caminhos absolutos e relativos da API. -
Para URLs locais com host `localhost` ou `127.0.0.1`, substitui a origem
pela origem da API configurada. - Se a imagem falhar, apresenta um
placeholder visual com identidade da Padaria Martins. - Importa
`comprarNovamente.css` e contém estilos locais para a miniatura e o
placeholder.

### 12.3 `CuponsCarteira.vue` --- carteira de cupons de fidelidade

**Objetivo:** apresentar ao cliente os cupons disponíveis e o histórico
de cupons utilizados.

**Integração identificada:** utiliza o composable `useFidelidade`,
consumindo `cuponsDisponiveis`, `cuponsUtilizados`, `carregando`, `erro`
e `recarregar`.

**Comportamentos identificados:** - Exibe o cabeçalho "Minha carteira" e
identifica a área como programa de fidelidade. - Calcula separadamente a
quantidade de cupons disponíveis e utilizados. - Solicita a atualização
dos cupons ao montar o componente. - Atualiza os dados quando a janela
recebe foco, quando ocorre o evento `storage` e quando é emitido o
evento personalizado `cupons-atualizados`. - Remove os listeners ao
desmontar o componente. - Apresenta estados distintos de carregamento,
erro e carteira carregada. - Oferece ação para tentar carregar novamente
em caso de erro. - Lista cupons disponíveis com título, descrição, ícone
e código, usando valores alternativos quando alguns campos não
existem. - Lista cupons utilizados e, quando disponível, apresenta a
data de utilização. - Permite copiar o código do cupom usando a
Clipboard API em contexto seguro ou uma alternativa baseada em
`document.execCommand("copy")`. - Apresenta feedback de sucesso ou falha
na cópia e limpa a mensagem após 2,5 segundos. - Importa o CSS
`cuponsCarteira.css`.

### 12.4 `FormularioNovoCartao.vue` --- formulário e pré-visualização de cartão

**Objetivo:** apresentar a interface para cadastrar um novo cartão e
permitir visualizar os dados formatados durante o preenchimento.

**Dados recebidos:** estado de exibição do formulário, cartões já
formatados, objeto `dados`, bandeira, número de exibição e formatado,
nome, validade, estados de visibilidade e mensagens de erro. Recebe
também funções responsáveis por formatar campos, limpar validação,
alternar visibilidade e retornar aos cartões salvos.

**Comportamentos identificados:** - Exibe o formulário somente quando
`mostrarNovoCartao` estiver ativo. - Apresenta botão para retornar aos
cartões salvos quando já houver cartões cadastrados. - Mostra uma
representação visual do cartão com marca Padaria Martins, bandeira,
número, titular e validade. - Oferece campos para número do cartão, nome
do titular, validade e CVV. - Usa atributos de autocomplete apropriados
(`cc-number`, `cc-name`, `cc-exp` e `cc-csc`) e `inputmode="numeric"`
nos campos numéricos. - Aplica limites de caracteres e recebe os eventos
de entrada por funções passadas pelo componente pai. - Apresenta
mensagens de validação específicas para número, nome, validade e CVV. -
Permite alternar a visibilidade do número e do CVV. - Importante: o
componente recebe os dados e as funções por props; a validação efetiva e
a persistência do cartão não são implementadas neste trecho.

**Segurança:** o trecho apresenta campos para dados de cartão, mas não
demonstra tokenização, armazenamento seguro, integração com gateway ou
política de retenção. Não se deve concluir que dados completos de cartão
são armazenados com segurança apenas com base neste componente. O fluxo
real de pagamento deve ser analisado antes de documentar essas
garantias.

### 12.5 Requisitos funcionais adicionais

**RF64 --- Filtrar produtos por categoria:** O sistema deverá permitir
selecionar "Todos os produtos" ou uma categoria carregada a partir da
API, atualizando o valor do filtro no componente pai.

**RF65 --- Carregar categorias disponíveis:** O componente de filtro
deverá consultar o endpoint `/categorias/` ao ser montado e apresentar
as categorias recebidas.

**RF66 --- Controlar abertura do filtro:** O menu de categorias deverá
abrir e fechar por interação do usuário, disponibilizando também o
método `abrirFiltro` ao componente pai.

**RF67 --- Comprar novamente:** O sistema deverá permitir adicionar ao
carrinho um produto recebido pelo componente, aumentando sua quantidade
quando já existir ou criando um novo item quando ainda não existir.

**RF68 --- Reutilizar imagem do produto:** A interface de recompra
deverá aceitar diferentes campos de imagem, resolver imagens locais e da
API e apresentar uma imagem alternativa quando não houver imagem válida.

**RF69 --- Consultar carteira de cupons:** O cliente deverá visualizar
cupons disponíveis e utilizados, com contagem separada para cada
situação.

**RF70 --- Atualizar carteira de cupons:** A carteira deverá solicitar
atualização ao ser aberta e reagir aos eventos de foco da janela,
`storage` e `cupons-atualizados`.

**RF71 --- Copiar código de cupom:** O cliente deverá conseguir copiar o
código de um cupom e receber retorno visual sobre o resultado da
operação.

**RF72 --- Cadastrar cartão:** O sistema deverá apresentar formulário de
cadastro de cartão com pré-visualização e campos de número, titular,
validade e CVV.

**RF73 --- Exibir validações de cartão:** O formulário deverá apresentar
mensagens de erro específicas para os campos que receberem erros do
componente responsável pela validação.

**RF74 --- Alternar visibilidade de dados do cartão:** O cliente deverá
poder alternar a visualização do número do cartão e do CVV durante o
preenchimento.

### 12.6 Regras de negócio adicionais

**RN75 --- Categoria padrão:** Na ausência de seleção específica, o
filtro deverá considerar "Todos os produtos" como opção selecionada.

**RN76 --- Sincronização do filtro:** A escolha de uma categoria deverá
emitir `update:modelValue` com o nome da categoria e fechar o menu.

**RN77 --- Falha ao carregar categorias:** Se a requisição de categorias
falhar, o erro deverá ser registrado no console; o trecho não implementa
uma mensagem de erro visual.

**RN78 --- Identificação do produto para recompra:** A operação deverá
utilizar `idProduto` ou, alternativamente, `id`. Sem identificador, a
operação será interrompida.

**RN79 --- Quantidade na recompra:** Se o produto já estiver no
carrinho, sua quantidade deverá aumentar em uma unidade; caso contrário,
deverá ser incluído com quantidade 1.

**RN80 --- Persistência local do carrinho:** O carrinho atualizado
deverá ser salvo na chave `carrinho` do `localStorage` antes da
navegação para a página do carrinho.

**RN81 --- Atualização da carteira:** A carteira deverá atualizar os
dados diante dos eventos de foco, armazenamento e evento personalizado
definidos no componente, removendo os listeners quando for desmontada.

**RN82 --- Feedback de cópia:** A interface deverá informar se o código
foi copiado ou se a cópia falhou, limpando o feedback temporário após
2,5 segundos.

**RN83 --- Exibição condicional do formulário:** O formulário de novo
cartão deverá ser exibido somente quando o estado `mostrarNovoCartao`
estiver ativo.

**RN84 --- Validação delegada:** A validação dos dados do cartão é
responsabilidade das funções recebidas pelo componente; o formulário
apenas apresenta os erros fornecidos.

Para documentar o fluxo completo sem presumir comportamentos não
demonstrados, ainda será necessário analisar: - `filtroCategorias.css` e
`comprarNovamente.css` (além dos estilos locais já enviados) para
registrar detalhes visuais e responsividade; - `useFidelidade.js` para
explicar geração, atualização, disponibilidade e utilização dos
cupons; - componente pai do formulário e dos cartões para registrar
validação, seleção e persistência;

### ## 13.[3:] Componentes de perfil, banner do cardápio e pagamento com cartão

Os registros abaixo descrevem somente os comportamentos comprovados
pelos códigos apresentados. Arquivos CSS externos, componentes pais e
integrações de servidor não foram presumidos.

### 13.1 Cartão de perfil e atualização da foto

**Arquivo:** componente de cartão de perfil (nome do arquivo não
informado no trecho).

**Endpoint:** `${API_URL}/perfil/`, em que `API_URL` utiliza
`VITE_API_BASE_URL` ou `http://127.0.0.1:8000/api` como padrão.

**Dados e estados:** o componente mantém `username`, `email` e
`foto_perfil` em `usuario`; controla a abertura de "Minha conta", a
referência ao seletor de arquivos, o estado de envio e a mensagem de
erro.

**Comportamentos identificados:** - Consulta o perfil por `GET /perfil/`
quando o componente é montado, enviando o token armazenado em
`localStorage` na chave `token` como `Authorization: Bearer ...`. -
Converte URLs absolutas de imagem sem modificá-las e transforma caminhos
relativos em endereços relativos à API. - Considera valores vazios,
`None` e `null` como ausência de foto e utiliza o avatar padrão. -
Permite abrir o seletor de imagens ao clicar no avatar ou usar
Enter/Espaço no elemento acessível por teclado. - Aceita arquivos cujo
MIME type começa com `image/` e limita o tamanho a 5 MB. - Envia a
imagem por `PATCH /perfil/` usando `FormData` e o campo `foto_perfil`;
não define manualmente o cabeçalho `Content-Type`, permitindo que o
navegador configure o multipart boundary. - Atualiza a imagem exibida
com um parâmetro de data/hora para evitar reaproveitamento de cache após
o upload. - Apresenta mensagens de erro para ausência de autenticação,
arquivo inválido, arquivo acima do limite, falha HTTP, resposta sem URL
válida e erro de conexão. - A seção "Minha conta" é expansível e
apresenta nome de usuário, e-mail e indicação de foto personalizada ou
padrão. - A interface informa que o usuário pode tocar na câmera para
escolher outra imagem e exibe estado de carregamento durante o envio.

**Regras e limites observados:** - Sem token, a consulta de perfil é
ignorada e a alteração da foto é bloqueada com mensagem para
autenticação. - A imagem padrão também é aplicada quando ocorre erro ao
carregar a imagem selecionada. - O componente espera que a API retorne
`username`, `email` e `foto_perfil`; a resposta de upload precisa conter
uma URL ou caminho de imagem válido. - O código não comprova as regras
de armazenamento da imagem, configuração do Cloudinary, permissões do
endpoint ou validação real do conteúdo do arquivo no servidor. Essas
garantias dependem do backend.

### 13.2 Banner do cardápio

**Arquivo:** componente de banner (nome do arquivo não informado no
trecho).

**Conteúdo apresentado:** - Chamada superior: "UMA PAUSA MERECE UM SABOR
ESPECIAL". - Título: "Tem sempre um bom motivo para passar aqui." -
Texto de apoio convidando o usuário a descobrir as opções do cardápio. -
Botão "Ver nosso cardápio", acompanhado de ícone de seta. - Elementos
decorativos em círculos, ícone de biscoito e texto "Feito com carinho".

**Interação:** ao acionar o botão, a função `irParaProdutos` procura o
elemento com `id="produtos"` e executa `scrollIntoView` com rolagem
suave e alinhamento no início da área.

**Regra de integração:** a navegação por rolagem depende de existir na
página um elemento com o identificador `produtos`. Se o elemento não
estiver presente, a função não executa outra ação e não apresenta erro
visual.

### 13.3 Componente principal de pagamento com cartão

**Arquivo:** `PagamentoCartao.vue`.

**Props:** `modelValue` (objeto ou `null`) e `valor` (número). **Eventos
emitidos:** `update:modelValue` e `validado`.

**Persistência consultada:** chave `cartoesPagamento` no `localStorage`.

**Comportamentos identificados:** - Carrega cartões salvos do
`localStorage`, aceitando somente um array JSON válido; em caso de
ausência ou erro de leitura, inicia com lista vazia. - Normaliza os
campos apresentados dos cartões, utilizando `final`, `titular` ou
`nome`, e `validade`. - Seleciona inicialmente o cartão principal
(`principal`) ou, se não houver, o primeiro cartão salvo. - Permite
percorrer os cartões anteriores e seguintes e selecionar um cartão pelo
índice. - Permite iniciar o cadastro de um novo cartão, limpando os
campos de entrada e emitindo `update:modelValue` com `null` e `validado`
com `false`. - Sincroniza o cartão selecionado e os dados de
parcelamento com o componente pai por meio de `update:modelValue`. -
Expõe pelo `defineExpose` os métodos/estados `validar`, `cartaoValido` e
`limparValidacao`. - Usa os componentes filhos para exibir cartões
salvos, formulário de novo cartão e opções de parcelamento.

#### 13.3.1 Validação e apresentação dos dados do cartão

-   O número é limitado a 16 dígitos, formatado em grupos de quatro e
    validado pelo algoritmo de Luhn, com comprimento aceito entre 13 e
    16 dígitos.
-   O nome remove caracteres que não sejam letras ou espaços e aceita
    pelo menos três caracteres após remoção de espaços nas extremidades.
-   A validade deve estar no formato `MM/AA`, ter mês entre 01 e 12 e
    não representar um mês anterior ao atual.
-   O CVV deve conter três ou quatro dígitos.
-   As mensagens de erro são apresentadas após uma tentativa de
    validação.
-   A bandeira é estimada pelo prefixo do número, com identificações
    para Visa, Mastercard, Amex e Elo; os demais casos são apresentados
    como `CARD`.
-   O número pode ser parcialmente mascarado ou exibido, conforme o
    estado `mostrarNumero`; o CVV também possui controle de
    visibilidade.
-   Ao validar um novo cartão, o componente emite os dados preenchidos,
    a bandeira estimada e os dados do parcelamento. A validação não
    realiza uma autorização financeira nem comprova que o cartão
    pertence ao titular.

### 13.4 Regras de parcelamento

**Arquivo:** `ParcelamentoCartao.vue`.

**Responsabilidade:** componente de apresentação das opções de
parcelamento e do resumo financeiro. Recebe por props os dados do
cartão, valor, opções disponíveis, parcela atual, valores calculados e
função de formatação monetária. Emite `update:parcelasSelecionadas`
quando o usuário altera a opção.

**Regras implementadas no componente principal
`PagamentoCartao.vue`:** - Valores menores que R\$ 100: somente 1
parcela, sem juros. - Valores de R\$ 100 até R\$ 149,99: até 2 parcelas,
sem juros. - Valores a partir de R\$ 150: até 3 parcelas, sem juros. -
Para valores acima de R\$ 150: são oferecidas também opções de 4 a 10
parcelas com juros mensais de 2%. - Para opções com juros, o total é
calculado por capitalização composta usando
`valor * (1 + 0,02) ** quantidade`; o valor de cada parcela é o total
dividido pela quantidade. - Para até 3 parcelas, o cálculo não
acrescenta juros. - Se a opção selecionada deixar de existir após
mudança no valor, o componente seleciona a primeira opção disponível.

**Informações apresentadas ao usuário:** valor por mês, juros (ou "Sem
juros"), total a pagar e uma explicação da regra aplicável à faixa de
valor.

**Observação de fronteira:** para exatamente R\$ 150, o código oferece
até 3 parcelas sem juros. Para valores superiores a R\$ 150, oferece até
10 parcelas, sendo as opções acima de 3x com juros.

### 13.5 Requisitos funcionais adicionais

**RF75 --- Consultar perfil:** o sistema deverá consultar os dados do
usuário autenticado por meio do endpoint `GET /perfil/`.

**RF76 --- Exibir foto padrão:** o sistema deverá apresentar um avatar
padrão quando não houver foto válida ou quando ocorrer falha no
carregamento da imagem.

**RF77 --- Selecionar foto de perfil:** o usuário deverá poder
selecionar uma imagem pelo avatar, inclusive por interação de teclado.

**RF78 --- Validar arquivo de foto no cliente:** antes do envio, o
componente deverá verificar o tipo de imagem e limitar o arquivo a 5 MB.

**RF79 --- Atualizar foto de perfil:** o sistema deverá enviar a imagem
selecionada por `PATCH /perfil/`, utilizando multipart/form-data e
autenticação Bearer.

**RF80 --- Exibir estado do upload:** a interface deverá informar o
processamento e apresentar mensagens de erro quando a atualização não
puder ser concluída.

**RF81 --- Expandir informações da conta:** o usuário deverá poder abrir
e fechar a seção "Minha conta" para consultar nome, e-mail e situação da
foto.

**RF82 --- Acessar produtos pelo banner:** o botão do banner deverá
rolar suavemente até a seção identificada por `produtos`.

**RF83 --- Selecionar cartão salvo:** o sistema deverá permitir escolher
cartões previamente registrados e navegar entre eles.

**RF84 --- Cadastrar novo cartão:** o sistema deverá disponibilizar
formulário de cartão com validações de número, titular, validade e CVV.

**RF85 --- Validar dados do cartão:** o componente deverá expor a
validação para que o componente pai possa impedir o avanço quando os
dados não forem válidos.

**RF86 --- Selecionar parcelamento:** o usuário deverá poder escolher
uma das opções de parcelamento disponibilizadas para o valor da compra.

**RF87 --- Exibir resumo do parcelamento:** a interface deverá
apresentar valor da parcela, juros e total calculado.

### 13.6 Regras de negócio adicionais

**RN85 --- Autenticação do perfil:** as operações de perfil deverão
utilizar o token armazenado na chave `token` do `localStorage`.

**RN86 --- Limite de foto:** o componente deverá rejeitar arquivos que
não sejam reconhecidos como imagem pelo MIME type ou que ultrapassem 5
MB.

**RN87 --- Atualização de cache da foto:** após upload bem-sucedido e
retorno de URL válida, a interface deverá acrescentar um parâmetro
temporal à URL para solicitar a versão atualizada da imagem.

**RN88 --- Resposta esperada do perfil:** a interface depende dos campos
`username`, `email` e `foto_perfil` na resposta da API.

**RN89 --- Alvo de rolagem do banner:** a seção de produtos deverá
possuir o identificador `produtos` para que o botão do banner encontre o
destino.

**RN90 --- Cartão inicial:** se houver cartão marcado como principal,
ele será selecionado inicialmente; caso contrário, será selecionado o
primeiro cartão disponível.

**RN91 --- Faixas de parcelamento:** compras abaixo de R\$ 100 ficam
limitadas a 1x; compras de R\$ 100 até R\$ 149,99 ficam limitadas a 2x;
compras de R\$ 150 podem ser parceladas em até 3x sem juros.

**RN92 --- Juros do parcelamento:** opções acima de 3 parcelas, quando
disponíveis, utilizam taxa mensal de 2% com cálculo composto no código
apresentado.

**RN93 --- Sincronização com o componente pai:** alterações de cartão e
parcelamento deverão emitir `update:modelValue`; o estado de validação
deverá ser comunicado pelo evento `validado`.

-   O componente de perfil envia a imagem ao endpoint, mas a validação
    definitiva, autorização, persistência e hospedagem da imagem
    precisam ser verificadas nas views, serializers e configurações do
    Django.
-   O componente de pagamento lê cartões da chave `cartoesPagamento`,
    mas o trecho não mostra como eles são cadastrados, removidos ou
    persistidos. Não se deve afirmar que os dados são armazenados de
    forma segura sem analisar esse fluxo.
-   O componente de pagamento emite os dados digitados do novo cartão,
    incluindo número e CVV, para o componente pai. O CVV não deve ser
    persistido; recomenda-se não armazenar dados completos do cartão no
    `localStorage` e utilizar um provedor de pagamento com tokenização.
    O código enviado, isoladamente, não demonstra integração com gateway
    ou tokenização.
-   A validação local de número, validade e CVV verifica formato e
    consistência básica; não confirma autorização, saldo, titularidade
    nem validade real junto à instituição financeira.
-   Para concluir a documentação visual e funcional, ainda são
    necessários `profileCard.css`, `bannerCardapio.css`,
    `pagamentoCartao.css`, `CartoesSalvos.vue`,
    `FormularioNovoCartao.vue`, o componente pai do checkout e os
    endpoints Django envolvidos.

------------------------------------------------------------------------

### ## 14.[3:] Componentes de produto: cartão, abas e detalhes

Esta seção documenta os componentes `ProdutoCard.vue`, `ProdutoTabs.vue`
e `ProdutoDetalhes.vue`.

### 14.1 Cartão de produto

**Arquivo:** `ProdutoCard.vue`.

**Responsabilidade:** apresentar um produto em formato de cartão,
incluindo imagem, nome, preço, desconto, avaliação quando disponível e
ações para favoritar ou abrir a página de detalhes.

**Props:** `produto` (objeto obrigatório).

**Evento emitido:** `favorito-atualizado`.

**Comportamentos identificados:** - Inicializa o estado de favorito a
partir de `produto.favorito` e acompanha alterações na prop. - Ao
favoritar ou desfavoritar, envia `PATCH /produtos/{id}/favorito/`, com o
token armazenado em `localStorage.token` no cabeçalho de autorização e o
corpo `{ favorito: novoStatus }`. - Emite `favorito-atualizado` com a
identificação do produto e o novo estado e também dispara o evento
global `favoritos-atualizados`. - Quando não existe token de
autenticação, direciona o usuário para a rota `/`, incluindo a rota de
retorno na query `redirect`. - Resolve imagens remotas, URLs absolutas,
imagens `data:`/`blob:` e arquivos locais encontrados por
`import.meta.glob("../assets/img/*", { eager: true, query: "?url", import: "default" })`;
utiliza imagem alternativa quando não encontra uma imagem válida. -
Calcula o percentual de desconto, limitando o resultado ao intervalo de
0 a 100, e apresenta o preço atual formatado para o padrão monetário
brasileiro. - Apresenta avaliação somente quando há quantidade de
avaliações e nota média positiva. O componente aceita diferentes nomes
de campos recebidos da API para esses dados. - Ao selecionar o cartão ou
a ação de detalhes, navega para `/produto/:id`.

**Apresentação:** imagem do produto, selo de desconto quando aplicável,
botão de favorito, nome, avaliação opcional, preço atual, preço anterior
quando há desconto, mensagem de erro quando necessário e ação "Ver
produto". O componente possui estilos escopados e regras responsivas,
incluindo tratamento para preferência por movimento reduzido.

### 14.2 Abas da área de conta

**Arquivo:** `ProdutoTabs.vue`.

**Folha de estilos:** `tabsMinhaConta.css`.

**Responsabilidade:** exibir a navegação por abas da área de conta.

**Evento emitido:** `tab-change`, com o nome da aba selecionada.

**Abas apresentadas:** - Favoritos. - Avaliados. - Selos.

**Comportamentos identificados:** - Inicia com a aba "Favoritos"
selecionada. - Ao selecionar outra aba, atualiza o estado visual e emite
`tab-change` com o nome correspondente. - Apresenta o texto "Explore
suas opções" e a indicação de quantidade "0 itens".

**Ponto de atenção:** a quantidade "0 itens" está fixa no componente
apresentado. Não há, nesse código, consulta ou vínculo com a quantidade
real de favoritos, avaliações ou selos. A integração depende do
componente pai ou de uma futura conexão com os dados correspondentes.

### 14.3 Página de detalhes do produto

**Arquivo:** `ProdutoDetalhes.vue`.

**Folha de estilos:** `detalhesProduto.css`.

**Responsabilidade:** consultar e apresentar os detalhes de um produto,
avaliações, estado de favorito e opções para adicionar o item ao
carrinho.

#### 14.3.1 Consulta e atualização do produto

-   Obtém o identificador do produto a partir dos parâmetros da rota.
-   Consulta `GET /produtos/{id}/`.
-   Inclui cabeçalhos de autenticação quando existe token disponível.
-   Utiliza um contador de sequência das requisições para evitar que uma
    resposta antiga substitua os dados de um produto solicitado
    posteriormente durante a mudança de rota.
-   Calcula o preço apresentado utilizando `preco_com_desconto` quando
    esse campo está disponível; caso contrário, utiliza `preco`.
-   Formata valores monetários para o padrão brasileiro.
-   Resolve imagens locais e remotas, incluindo URLs absolutas e
    caminhos relativos, com apoio de arquivos locais encontrados por
    glob.

#### 14.3.2 Favoritos

-   Permite favoritar e desfavoritar o produto por meio de
    `PATCH /produtos/{id}/favorito/`.
-   Utiliza o token de `localStorage.token` na autenticação.
-   Exige autenticação para a operação; sem token, encaminha o usuário à
    rota de entrada.
-   Após a atualização, dispara o evento global `favoritos-atualizados`
    para permitir que outras partes da interface atualizem seus estados.

#### 14.3.3 Consulta e apresentação das avaliações

O componente consulta duas rotas em paralelo: -
`GET /avaliacoes/?produto={id}` - `GET /produtos/{id}/avaliacoes/`

Os resultados são normalizados e deduplicados. O componente também
filtra registros pelo produto quando a resposta contém essa
identificação, calcula a média das notas, calcula a quantidade de
avaliações e ordena os registros do mais recente para o mais antigo.

Quando há avaliações para exibir, o componente alterna automaticamente a
avaliação apresentada em intervalos de cinco segundos. O intervalo é
limpo no ciclo de desmontagem do componente.

**Ponto de atenção:** a consulta em duas rotas é uma estratégia de
compatibilidade implementada no frontend. A documentação não presume que
ambas sejam necessárias em definitivo; a API Django deve ser verificada
para identificar a rota canônica e evitar consultas duplicadas.

#### 14.3.4 Adição ao carrinho e compra

-   Abre um modal para seleção da quantidade.
-   Restringe a quantidade selecionável ao intervalo de 1 a 99.
-   Ao confirmar, chama `cartStore.adicionarItem(produto)`
    repetidamente, conforme a quantidade escolhida.
-   A ação "Comprar agora" encaminha o usuário para `/carrinho`.

#### 14.3.5 Estrutura da interface

A página apresenta: - Estado de carregamento e mensagens de erro. -
Imagem principal do produto. - Ação para voltar e controle de
favorito. - Resumo da nota média e quantidade de avaliações. - Nome do
produto e informação de categoria. - Preço calculado. - Informações de
ingredientes, incluindo base e creme, quando fornecidas. - Mensagem
institucional de produto preparado com cuidado. - Área/carrossel de
avaliações. - Área de compra com ações de carrinho. - Modal de seleção
de quantidade.

### 14.4 Requisitos funcionais adicionais

**RF94 --- Exibir cartão de produto:** o sistema deverá apresentar
imagem, nome, preço e ações disponíveis para cada produto no componente
`ProdutoCard.vue`.

**RF95 --- Exibir desconto:** quando houver preço promocional válido, o
cartão deverá calcular e apresentar o desconto e os preços
correspondentes.

**RF96 --- Favoritar produto pelo cartão:** o usuário autenticado deverá
poder alterar o estado de favorito a partir do cartão de produto.

**RF97 --- Sincronizar favoritos:** após alteração de favorito, o
componente deverá emitir o evento local e o evento global utilizados
para atualizar outras partes da interface.

**RF98 --- Acessar detalhes:** o usuário deverá poder abrir a página
`/produto/:id` a partir do cartão de produto.

**RF99 --- Navegar pelas abas da conta:** o usuário deverá poder
alternar entre Favoritos, Avaliados e Selos, com emissão do evento
`tab-change`.

**RF100 --- Consultar detalhes do produto:** a página de detalhes deverá
consultar a API usando o identificador presente na rota.

**RF101 --- Evitar resposta obsoleta:** a página deverá impedir que
respostas de requisições anteriores sobrescrevam os dados do produto
atual após mudanças rápidas de rota.

**RF102 --- Exibir avaliações:** a página deverá consultar, normalizar e
apresentar avaliações associadas ao produto.

**RF103 --- Apresentar resumo das avaliações:** a página deverá calcular
e exibir média e quantidade de avaliações disponíveis.

**RF104 --- Alternar avaliações:** quando houver mais de uma avaliação
disponível, a interface poderá alternar automaticamente a avaliação em
destaque, limpando o temporizador ao desmontar o componente.

**RF105 --- Selecionar quantidade:** o usuário deverá poder selecionar
uma quantidade entre 1 e 99 antes de adicionar o produto ao carrinho.

**RF106 --- Adicionar ao carrinho:** a página deverá adicionar a
quantidade selecionada utilizando `useCartStore`.

**RF107 --- Comprar agora:** a ação de compra deverá encaminhar o
usuário à rota `/carrinho`.

### 14.5 Regras de negócio adicionais

**RN94 --- Autenticação de favoritos:** as alterações de favorito
utilizam o token armazenado em `localStorage.token`.

**RN95 --- Redirecionamento sem autenticação:** quando uma ação de
favorito exige login e não há token, o frontend encaminha o usuário para
`/` e informa a rota de retorno pela query `redirect`.

**RN96 --- Faixa do desconto:** o percentual de desconto calculado no
cartão é limitado entre 0% e 100%.

**RN97 --- Exibição da avaliação no cartão:** a avaliação só aparece
quando há quantidade de avaliações e nota média positiva.

**RN98 --- Preço de detalhes:** `preco_com_desconto` tem prioridade
sobre `preco` quando está disponível.

**RN99 --- Quantidade para o carrinho:** a quantidade selecionável na
página de detalhes deve permanecer entre 1 e 99.

**RN100 --- Reutilização do carrinho:** a página de detalhes deve
utilizar `useCartStore`, mantendo a mesma estrutura de carrinho usada
pelas demais páginas.

**RN101 --- Atualização de avaliações:** a rotação automática das
avaliações ocorre a cada cinco segundos e deve ser interrompida quando o
componente é desmontado.

-   `ProdutoCard.vue` e `ProdutoDetalhes.vue` dependem dos nomes e
    formatos dos campos retornados pela API. Embora o cartão aceite
    aliases para alguns campos, é recomendável padronizar os serializers
    do Django.
-   A documentação do trecho enviado não confirma as regras de permissão
    do backend para favoritar. O endpoint deve validar a identidade do
    usuário no servidor, sem confiar apenas no estado do frontend.
-   A rota de detalhes usa o identificador da rota e pressupõe que o
    endpoint `GET /produtos/{id}/` esteja disponível e retorne os campos
    utilizados pela interface.
-   A página consulta avaliações em duas rotas. É necessário conferir
    `urls.py`, views e serializers para determinar se ambas existem e
    qual deve ser mantida como endpoint oficial.
-   A quantidade "0 itens" de `ProdutoTabs.vue` ainda não está ligada
    aos dados reais. A integração deverá receber as contagens do
    componente pai ou consultar os dados correspondentes.
-   A inclusão de itens por repetição de `adicionarItem(produto)`
    depende de o método incrementar corretamente a quantidade de um
    produto já existente. Deve ser testada para evitar duplicações
    indevidas.
-   Não foram apresentados nesta etapa os arquivos de rotas, serializers
    e views do Django correspondentes a todos os endpoints descritos. A
    existência, formato de resposta, autorização e persistência devem
    ser confirmados no backend.

------------------------------------------------------------------------

### ## 15.[3:] Promoções, prêmios, carteira de selos e apresentação institucional

Esta seção documenta os componentes `Promocoes.vue`,
`ResgatePremio.vue`, `SelosCarteira.vue` e `SobreNos.vue`.

### 15.1 Promoções da semana

**Componente:** `Promocoes.vue` (nome inferido do título/identificação
enviado como "Promoções").

**Folha de estilos:** `promocoesSemana.css`.

**Responsabilidade:** apresentar uma grade de promoções organizadas por
dia da semana e direcionar o cliente ao cardápio já filtrado pela
categoria correspondente.

#### Promoções cadastradas no componente

  --------------------------------------------------------------------------
  Promoção          Dia informado     Categoria         Imagem
  ----------------- ----------------- ----------------- --------------------
  Promoção de       Todas as segundas Bebidas           `/img/bebidas.jpg`
  bebidas                                               

  Promoção de pães  Todas as quartas  Pães              `/img/paes.jpg`

  Promoção de doces Todas as quintas  Doces             `/img/doces.jpg`

  Promoção de       Todos os sábados  Salgados          `/img/assados.jpg`
  salgados                                              
  --------------------------------------------------------------------------

Cada registro também possui um texto de destaque: - Bebidas: "Comece a
semana refrescando". - Pães: "Pães fresquinhos para você". - Doces: "Um
docinho para deixar o dia melhor". - Salgados: "Seu sábado merece um
sabor especial".

#### Funcionamento

-   Os dados das quatro promoções são definidos em um array estático no
    próprio componente.
-   Cada cartão apresenta título, dia, categoria, texto de destaque e
    imagem.
-   As imagens são carregadas com `loading="lazy"`.
-   Cada cartão é um `RouterLink` para `/menu`, enviando a categoria
    pela query string: `?categoria={categoria}`.
-   O cabeçalho apresenta o título "Promoções da semana", o texto
    "APROVEITE" e um ícone de etiquetas.
-   Os cartões exibem selo "OFERTA", dia da promoção e ação "Ver
    ofertas".

**Ponto de atenção:** o componente apresenta as campanhas visualmente,
mas não consulta preços promocionais, estoque, vigência ou regras de
desconto na API. A palavra "OFERTA" e os textos são elementos de
apresentação; o código enviado não comprova que o backend aplica
automaticamente um desconto. As categorias utilizadas na query precisam
corresponder aos valores aceitos pelo filtro da página `/menu`.

### 15.2 Resgate e visualização de prêmio

**Arquivo:** `ResgatePremio.vue`.

**Folha de estilos:** `resgate-premio.css`.

**Evento emitido:** `resgatado`, contendo o objeto do cupom selecionado.

#### Dados de fidelidade utilizados

O componente consome do composable: - `cupons`. - `cuponsDisponiveis`. -
`cuponsUtilizados`. - `carregando`. - `erroCarteira`. - `recarregar`. -
`cupomFoiUtilizado`.

O código monta uma lista com cupons disponíveis e utilizados e localiza
o cupom selecionado pelo código.

#### Prêmios cadastrados para identificação

  ID local   Tipo       Prêmio
  ---------- ---------- --------------------
  1          Produto    Torta grátis
  2          Desconto   R\$ 10 de desconto
  3          Desconto   R\$ 25 de desconto
  4          Desconto   R\$ 50 de desconto
  5          Produto    Pão grátis
  6          Produto    Café grátis
  7          Produto    Doce grátis

Os prêmios possuem ícones e descrições definidos no frontend. Quando o
backend fornece um título que coincide com um prêmio cadastrado, o
componente utiliza o registro correspondente. Como alternativa, pode
montar uma representação com o título, tipo e descrição fornecidos pelo
cupom.

#### Funcionamento

-   Ao montar, chama `recarregar()` para atualizar a carteira.
-   Prioriza selecionar um cupom ainda não utilizado; se não houver,
    seleciona o primeiro da lista.
-   Mantém o cupom selecionado se ele continuar existindo após a
    atualização.
-   Identifica o prêmio pelo título e, em alternativa, pelos campos
    `tipo`, `titulo` e `descricao` do cupom.
-   Distingue cupom disponível de cupom utilizado por meio de
    `cupomFoiUtilizado`.
-   Permite copiar o código com `navigator.clipboard.writeText`.
-   Exibe confirmação temporária de cópia por três segundos; se a cópia
    falhar, apresenta uma orientação para copiar manualmente.
-   Emite `resgatado` com o cupom atual quando o usuário aciona o botão
    e o cupom existe e ainda não foi utilizado.
-   Atualiza a carteira ao receber os eventos `storage`, `focus` e
    `cupons-atualizados`.
-   Remove os listeners e o temporizador ao desmontar.

#### Estados da interface

-   Carregamento: "Carregando seus prêmios...".
-   Erro: mensagem recebida do composable ou mensagem alternativa, com
    opção de tentar novamente.
-   Sem prêmio: informa que não há prêmio disponível e explica a meta de
    completar 10 selos.
-   Disponível: apresenta prêmio, código, status, instruções e botão
    "Prêmio disponível".
-   Utilizado: apresenta o status de utilização e desabilita o botão.

**Regra importante:** apesar do nome `resgatar`, a função `resgatar()`
deste componente não cria cupom, não gera código, não consome selos e
não altera o status no backend. Ela apenas emite o evento `resgatado`. O
uso efetivo do cupom é controlado pelo backend Django, conforme
comentário explícito no código.

**Ponto de atenção:** a identificação do prêmio depende de
compatibilidade entre o título recebido do backend e os títulos
definidos no array local. Recomenda-se que o backend forneça um
identificador/tipo de prêmio estável, além do texto de exibição, para
evitar divergências por acentuação, grafia ou alteração de título.

### 15.3 Carteira de selos

**Arquivo:** `SelosCarteira.vue`.

**Folha de estilos:** `meusSelos.css`.

#### Dados consumidos

O componente utiliza: - `selos`. - `TOTAL_SELOS`. - `progresso`. -
`faltam`. - `cartaoCompleto`. - `carregando`. - `erro`. - `recarregar`.

A constante local `totalSelos` recebe `TOTAL_SELOS`, mantendo o total
centralizado no composable de fidelidade.

#### Regras e apresentação

-   A regra textual exibida é de um selo por compra de R\$ 20,00 ou
    mais.
-   O cartão possui meta de 10 selos.
-   A barra de progresso apresenta o percentual informado por
    `progresso`.
-   A grade apresenta um item por selo, com marcação visual para selos
    conquistados.
-   O décimo item é identificado como "Prêmio" e utiliza ícone de
    presente.
-   Quando `cartaoCompleto` é verdadeiro, a página informa que o prêmio
    foi desbloqueado e oferece navegação para
    `/detalhes/carteira/cupons`.
-   Quando o cartão não está completo, mostra quantos selos faltam.
-   A ação "Minha carteira" retorna para `/perfil`.

#### Atualização de dados

A função `atualizarSelos()` chama `recarregar()`. Ela é acionada ao
montar a página e quando ocorrem os eventos: - `focus`. - `storage`. -
`selos-atualizados`.

Os listeners são removidos no `onBeforeUnmount`.

#### Conteúdo "Como funciona?"

A página apresenta três passos: 1. Fazer uma compra de R\$ 20,00 ou
mais. 2. Receber um selo por compra válida, após confirmação do
pagamento. 3. Completar 10 selos e conferir os cupons.

**Ponto de atenção:** o componente exibe a regra e os dados retornados
por `useFidelidade`, mas não registra compras nem adiciona selos
diretamente. A concessão dos selos deve ocorrer no fluxo de
compra/backend, e o composable deve refletir o estado persistido no
servidor.

### 15.4 Sobre nós e história da Padaria Martins

**Componente:** `SobreNos.vue` (identificação enviada como "Sobre nos").

**Folha de estilos:** `historia.css`.

**Responsabilidade:** apresentar a história, os valores e informações
institucionais da Padaria Martins, com uma janela modal para leitura
ampliada.

#### Conteúdo apresentado

-   Selo institucional "DESDE 1987".
-   Título "Uma história feita de sabor".
-   Texto sobre tradição, carinho e receitas que atravessam gerações.
-   Imagem institucional `/img/historia.jpeg`.
-   Identificação visual "PADARIA MARTINS".
-   Texto sobre a origem familiar e a produção artesanal.
-   Bloco de números com "37 anos de história", "20+ receitas
    artesanais" e "1 família apaixonada".
-   Bloco institucional "Um lugar para criar memórias".

#### Modal da história

-   Abre pelo botão "Conheça nossa história".
-   Fecha pelo botão de fechar, pelo botão "Fechar história" ou ao
    clicar no fundo externo do modal.
-   Fecha também ao pressionar a tecla `Escape`.
-   Utiliza `Transition` com nome `modal`.
-   Declara `role="dialog"`, `aria-modal="true"` e associação do título
    por `aria-labelledby`.
-   O listener global de teclado é registrado no `onMounted` e removido
    no `onBeforeUnmount`.

#### Links externos

-   "Como chegar" abre uma URL do Google Maps com destino configurado
    como `IFC Araquari`.
-   "WhatsApp Comercial" abre `https://www.whatsapp.com/`.

**Pontos de atenção:** - O link do mapa está configurado para o IFC
Araquari, não para um endereço confirmado da Padaria Martins. Deve ser
substituído pelo endereço real do estabelecimento caso a intenção seja
orientar o cliente até a padaria. - O link de WhatsApp aponta para a
página geral do WhatsApp e não para uma conversa comercial específica.
Para contato direto, deve ser configurado com o link oficial de
atendimento da empresa. - A idade "37 anos" aparece em mais de um local
como valor fixo, enquanto o selo informa "DESDE 1987". O número não é
calculado automaticamente e pode ficar desatualizado; recomenda-se
calcular a idade a partir do ano de fundação ou revisar o texto
periodicamente. - Os textos históricos são conteúdo institucional
fornecido no componente. A documentação registra sua apresentação, mas
não confirma externamente datas, quantidade de receitas ou
acontecimentos históricos. - A imagem `/img/historia.jpeg` precisa
existir no diretório público servido pela aplicação.

### 15.5 Requisitos funcionais adicionais

**RF108 --- Exibir promoções semanais:** o sistema deverá apresentar os
cartões de promoção de bebidas, pães, doces e salgados com os dias,
imagens e textos cadastrados.

**RF109 --- Filtrar cardápio pela promoção:** ao selecionar uma
promoção, o sistema deverá navegar para `/menu` e enviar a categoria
correspondente pela query string.

**RF110 --- Exibir carteira de cupons:** o sistema deverá carregar e
apresentar os cupons disponíveis e utilizados do usuário por meio de
`useFidelidade`.

**RF111 --- Identificar prêmio:** o sistema deverá associar o cupom ao
prêmio correspondente usando os dados retornados pelo backend.

**RF112 --- Copiar código do cupom:** o usuário deverá poder copiar o
código do prêmio e receber retorno visual do resultado da operação.

**RF113 --- Atualizar carteira de cupons:** a interface deverá atualizar
os dados quando receber os eventos `storage`, `focus` e
`cupons-atualizados`.

**RF114 --- Visualizar status do cupom:** o sistema deverá distinguir
cupons disponíveis e utilizados e impedir a emissão da ação de resgate
para um cupom já utilizado.

**RF115 --- Consultar selos:** a página deverá carregar a quantidade de
selos e os indicadores de progresso por meio de `useFidelidade`.

**RF116 --- Exibir progresso de fidelidade:** o sistema deverá
apresentar o progresso em relação ao total definido por `TOTAL_SELOS`.

**RF117 --- Indicar prêmio desbloqueado:** ao completar o cartão, a
página deverá informar a liberação do prêmio e permitir acesso à
carteira de cupons.

**RF118 --- Atualizar selos:** a página deverá atualizar os dados ao
montar e ao receber eventos de foco, armazenamento ou
`selos-atualizados`.

**RF119 --- Apresentar história institucional:** a página deverá
apresentar os textos, imagens e indicadores institucionais da Padaria
Martins.

**RF120 --- Abrir detalhes da história:** o usuário deverá poder abrir e
fechar o modal de história por botão, clique fora do conteúdo ou tecla
`Escape`.

**RF121 --- Acessar informações externas:** a página deverá
disponibilizar links externos para localização e contato comercial.

### 15.6 Regras de negócio adicionais

**RN102 --- Promoções por categoria:** cada cartão de promoção direciona
para a categoria correspondente no cardápio; o componente não aplica
desconto por conta própria.

**RN103 --- Cupons como fonte de verdade:** a lista de cupons
disponíveis e utilizados é obtida pelo composable `useFidelidade`; o
componente não cria cupons localmente.

**RN104 --- Visualização não consome cupom:** selecionar ou visualizar
um cupom não altera seu status de utilização.

**RN105 --- Utilização controlada pelo backend:** o status de utilização
do cupom deve ser validado e persistido pelo Django, não apenas pelo
frontend.

**RN106 --- Código do prêmio:** o código exibido é o código recebido no
objeto do cupom; o componente apenas permite copiá-lo.

**RN107 --- Meta de fidelidade:** a interface apresenta a meta de 10
selos, utilizando `TOTAL_SELOS` como referência para a quantidade total.

**RN108 --- Concessão de selo:** a interface informa a regra de uma
compra de R\$ 20,00 ou mais para receber um selo, após confirmação do
pagamento. A aplicação efetiva da regra pertence ao fluxo de compra e ao
backend.

**RN109 --- Prêmio liberado:** o estado de cartão completo é determinado
por `cartaoCompleto`, disponibilizado pelo composable.

**RN110 --- Atualização entre telas:** os eventos personalizados
`cupons-atualizados` e `selos-atualizados` são utilizados para solicitar
atualização dos dados nas telas correspondentes.

**RN111 --- História institucional:** os números, datas e textos
apresentados são estáticos no componente e precisam de revisão manual ou
integração caso devam refletir dados atualizados.

-   Confirmar se os nomes de categorias `Bebidas`, `Pães`, `Doces` e
    `Salgados` correspondem exatamente aos valores esperados pelo filtro
    de `/menu`.
-   Confirmar que as quatro imagens promocionais e a imagem da história
    existem no diretório público (`/public/img`, conforme a convenção de
    publicação utilizada).
-   Verificar no composable `useFidelidade` o formato real dos objetos
    de cupom, os campos `codigo`, `titulo`, `tipo` e `descricao`, e a
    implementação de `cupomFoiUtilizado`.
-   Verificar se o backend retorna os cupons separados em disponíveis e
    utilizados e se a atualização reflete imediatamente a utilização.
-   Verificar se a API impede reutilização de cupom, inclusive em
    solicitações simultâneas ou repetidas.
-   Confirmar que a concessão de selos ocorre apenas após confirmação
    válida do pagamento e que a regra de valor mínimo é aplicada no
    backend.
-   Conferir se `TOTAL_SELOS`, `progresso`, `faltam` e `cartaoCompleto`
    são calculados de forma consistente no composable.
-   Revisar a comunicação entre os componentes e o composable para
    garantir que os eventos personalizados sejam emitidos após
    alterações reais de dados.
-   Substituir o destino do mapa pelo endereço correto da padaria e
    configurar um link de WhatsApp comercial específico, caso
    disponíveis.
-   Revisar os textos e números institucionais fixos, especialmente o
    valor "37 anos", para evitar informação desatualizada.

------------------------------------------------------------------------

------------------------------------------------------------------------

Esta parte descreve exclusivamente a experiência do cliente: navegação,
consulta de produtos, compras, encomendas, perfil, carteira e
benefícios.

### ## 16.[3:] Composables do cliente --- carrinho, fidelidade e produtos

Esta seção documenta os códigos fornecidos para `useCart.js`,
`useFidelidade.js` e `useProducts.js`. Eles centralizam estados e
operações reutilizados pelos componentes da interface. As informações
abaixo descrevem o comportamento demonstrado nos códigos; detalhes
internos do backend que não aparecem nos trechos permanecem como pontos
de verificação.

### 16.1 `useCart.js` --- gerenciamento do carrinho

O composable mantém uma lista reativa compartilhada chamada
`itensCarrinho`, criada com `ref([])`. Os dados do carrinho são
persistidos no `localStorage` sob a chave `carrinho`.

#### Persistência e recuperação

-   `salvarStorage()` serializa `itensCarrinho.value` com
    `JSON.stringify` e grava o resultado em `localStorage`.
-   `carregarCarrinho()` recupera a chave `carrinho` e converte o
    conteúdo com `JSON.parse`.
-   Se não houver conteúdo salvo, o carrinho é inicializado vazio.
-   Se o conteúdo recuperado não for um array, o carrinho também é
    inicializado vazio.
-   Se ocorrer erro ao interpretar o JSON, o estado é zerado e a chave
    inválida é removida do armazenamento.
-   `carregarCarrinho()` é executada quando `useCartStore()` é chamado.

#### Operações disponíveis

  -----------------------------------------------------------------------
  Função                              Comportamento
  ----------------------------------- -----------------------------------
  `adicionarItem(produto)`            Procura um item com o mesmo
                                      `idProduto`. Se já existir,
                                      incrementa sua quantidade em 1;
                                      caso contrário, adiciona uma cópia
                                      do produto com `quantidade: 1`.

  `aumentarQuantidade(idProduto)`     Incrementa em 1 a quantidade do
                                      produto encontrado.

  `diminuirQuantidade(idProduto)`     Reduz a quantidade em 1. Se ela for
                                      1 ou menor, remove o produto do
                                      carrinho.

  `removerItem(idProduto)`            Remove do carrinho o item com o
                                      identificador informado.

  `removerItens(idsProdutos)`         Remove todos os itens cujos
                                      `idProduto` estejam no array
                                      recebido. Se o argumento não for um
                                      array, não realiza a operação.

  `limparCarrinho()`                  Esvazia completamente o carrinho.

  `quantidadeTotal()`                 Soma as quantidades de todos os
                                      itens.

  `valorTotal()`                      Soma `preco × quantidade` de cada
                                      item, considerando zero quando o
                                      preço não estiver definido.

  `carregarCarrinho()`                Recarrega o estado a partir do
                                      armazenamento local.
  -----------------------------------------------------------------------

As operações que alteram os itens chamam `salvarStorage()` para
persistir o novo estado.

#### Retorno do composable

`useCartStore()` disponibiliza `itensCarrinho`, as funções de inclusão,
alteração e remoção, a função de recuperação do armazenamento e os
indicadores `quantidadeTotal()` e `valorTotal()`.

#### Regras e observações

-   O produto é identificado pela propriedade `idProduto`.
-   A quantidade padrão considerada nos cálculos é 1 quando o valor
    estiver ausente ou for avaliado como falso.
-   O carrinho é armazenado no navegador; o código fornecido não
    demonstra sincronização do carrinho com o backend ou com outros
    dispositivos.
-   A persistência depende de `localStorage`, portanto está vinculada ao
    navegador e à origem em que a aplicação é executada.

### 16.2 `useFidelidade.js` --- carteira de selos, prêmios e cupons

O composable centraliza o estado da fidelidade do cliente e sincroniza a
carteira e os cupons com a API Django.

#### Configurações e estado

-   `TOTAL_SELOS = 10`: quantidade de selos para completar o cartão.
-   `VALOR_MINIMO = 20`: valor mínimo de compra considerado pela função
    `adicionarSelo`.
-   A URL base utiliza `VITE_API_BASE_URL`; na ausência dessa variável,
    utiliza `http://127.0.0.1:8000/api`. Barras finais são removidas.
-   Estados reativos: `selos`, `cupons`, `carregando` e `erro`.
-   A lista `premios` contém sete opções: torta grátis, R\$ 10 de
    desconto, R\$ 25 de desconto, R\$ 50 de desconto, pão grátis, café
    grátis e doce grátis. Cada opção possui identificador, tipo, classe
    de ícone, título e descrição.

#### Autenticação e comunicação com a API

O token do cliente é lido da chave `token` do `localStorage`. As
requisições enviam `Content-Type: application/json` e, quando existe
token, o cabeçalho `Authorization: Bearer <token>`.

A função interna `requisicao(endpoint, options)` realiza chamadas
`fetch` para a API, tenta interpretar a resposta como JSON e trata erros
HTTP. Para status 401, apresenta a mensagem de sessão expirada. Nos
demais erros, prioriza as mensagens `erro`, `detail` ou `mensagem`
retornadas pelo servidor e utiliza uma mensagem genérica como
alternativa.

#### Normalização e identificação de cupons

`normalizarCupom(cupom)`:

-   normaliza o código removendo espaços externos e convertendo-o para
    letras maiúsculas;
-   aceita datas de criação nos campos `criadoEm` ou `criado_em`;
-   aceita datas de utilização nos campos `utilizadoEm` ou
    `utilizado_em`;
-   identifica cupons utilizados por status `utilizado`/`usado` ou pela
    presença da data de utilização;
-   aceita o vínculo com pedido nos campos `pedidoId`, `compra_id` ou
    `compra`;
-   devolve também o indicador `resgatado`.

`cupomFoiUtilizado(cupom)` verifica o status e os campos de data de
utilização. `buscarCupom(codigo)` procura o cupom pelo código
normalizado.

#### Sincronização da carteira

A função `recarregar()` consulta em paralelo os endpoints:

-   `GET /fidelidade/carteira/`
-   `GET /fidelidade/cupons/`

A carteira pode vir diretamente na resposta ou dentro da propriedade
`carteira`. A quantidade de selos é convertida para número e limitada ao
intervalo de 0 a 10.

A resposta de cupons aceita diferentes formatos: array direto,
propriedade `cupons`, ou listas separadas em `disponiveis` e
`utilizados`. Os registros são normalizados e armazenados em `cupons`.

Se não houver token, os selos e cupons locais são zerados, `erro` recebe
a orientação para fazer login e a função retorna `false`. Uma variável
`requisicaoAtual` evita chamadas simultâneas duplicadas: enquanto houver
uma sincronização em andamento, novas chamadas reutilizam a mesma
Promise. O estado `carregando` é encerrado no bloco `finally`.

#### Operações de fidelidade e cupons

  --------------------------------------------------------------------------------------
  Função                                  Comportamento demonstrado
  --------------------------------------- ----------------------------------------------
  `criarCupom()`                          Primeiro sincroniza a carteira e retorna
                                          `null`. O comentário do código informa que os
                                          cupons são gerados exclusivamente pelo Django.

  `adicionarSelo(valorCompra)`            Verifica se o valor é numérico e se atinge R\$
                                          20. Para valores inválidos ou abaixo do
                                          mínimo, retorna `ganhouSelo: false` e uma
                                          mensagem com o mínimo. Para valores elegíveis,
                                          sincroniza a carteira e informa que o selo é
                                          creditado pelo servidor após a confirmação do
                                          pagamento; não credita o selo diretamente no
                                          frontend.

  `validarCupom(codigo)`                  Normaliza o código e envia
                                          `POST /fidelidade/cupons/{codigo}/utilizar/`
                                          com corpo JSON vazio. Retorna os campos de
                                          validade, mensagem e cupom normalizado
                                          conforme a resposta. Em caso de erro, retorna
                                          `valido: false` e tenta localizar o cupom na
                                          carteira local.

  `confirmarUsoCupom(codigo, pedidoId)`   Atualiza a carteira, localiza o cupom e
                                          verifica se ele foi utilizado. Quando ambos os
                                          identificadores de pedido estão disponíveis,
                                          também compara seus valores como texto.

  `marcarCupomComoResgatado(codigo)`      Encaminha a verificação para
                                          `confirmarUsoCupom(codigo)`.

  `zerarSelos()`                          Sincroniza a carteira e retorna `true` somente
                                          se a quantidade atual de selos for zero. O
                                          frontend não zera os selos manualmente.
  --------------------------------------------------------------------------------------


#### Indicadores calculados

-   `progresso`: percentual de preenchimento do cartão, calculado por
    `selos / TOTAL_SELOS × 100`, limitado a 100%.
-   `faltam`: quantidade de selos que faltam para completar o cartão.
-   `cartaoCompleto`: verdadeiro quando `selos` é maior ou igual a 10.
-   `cuponsDisponiveis`: cupons que ainda não foram identificados como
    utilizados.
-   `cuponsUtilizados`: cupons identificados como utilizados.

O retorno de `useFidelidade()` disponibiliza os estados, a lista de
prêmios, as configurações, os indicadores, as operações de cupom e selo,
a sincronização e a função de verificação do status do cupom. Ao ser
chamado com token disponível, inicia uma sincronização da carteira.

### 16.3 `useProducts.js` --- consulta e carregamento de produtos

O composable `useProducts()` gerencia a listagem de produtos obtida pela
API.

#### Estado e configuração

-   `produtos`: array reativo com os produtos carregados.
-   `erro`: mensagem de erro ou `null`.
-   `carregando`: indicador reativo de carregamento.
-   A URL base utiliza `VITE_API_BASE_URL` ou, como padrão,
    `http://127.0.0.1:8000/api`, removendo barras finais.

#### Função `carregarProdutos(categoria, busca)`

A função recebe `categoria` e `busca`, ambos com valor padrão vazio.
Antes da requisição, ativa `carregando` e limpa o erro anterior.

-   Quando a categoria é `Todos os produtos`, envia o parâmetro
    `categoria` vazio.
-   Monta os parâmetros `categoria` e `busca` com `URLSearchParams`.
-   Consulta `GET /produtos/?categoria=<categoria>&busca=<busca>`.
-   Se a resposta HTTP não for bem-sucedida, lança erro com o código de
    status.
-   Aceita tanto uma lista direta quanto uma resposta paginada do Django
    REST Framework, usando `data.results`.
-   Mantém apenas registros que tenham `idProduto` definido e não nulo.
-   Remove duplicidades por `idProduto`, preservando a primeira
    ocorrência.
-   Mantém os demais campos originais do produto e normaliza `avaliacao`
    e `quantidade_avaliacoes` para números.
-   Em caso de falha, registra a mensagem em `erro`, limpa a lista de
    produtos e escreve o erro no console.
-   No bloco `finally`, desativa `carregando`.

O composable retorna `produtos`, `erro`, `carregando` e
`carregarProdutos`.

#### Regras e observações

-   A consulta de produtos é feita ao endpoint `/produtos/` da API
    configurada.
-   O código preserva campos adicionais recebidos do serializer,
    inclusive avaliação e quantidade de avaliações.
-   O tratamento contempla a paginação padrão do Django REST Framework
    (`results`) e uma resposta em formato de array.
-   O código fornecido não demonstra autenticação na consulta de
    produtos, paginação por parâmetros de página, ordenação ou
    carregamento incremental.

### 16.4 Requisitos funcionais adicionais

**RF129 --- Persistir carrinho:** o sistema deverá salvar o conteúdo do
carrinho no `localStorage` sob a chave `carrinho` sempre que houver
alteração.

**RF130 --- Recuperar carrinho:** o sistema deverá recuperar e validar o
conteúdo salvo, inicializando o carrinho vazio e removendo dados
inválidos quando necessário.

**RF131 --- Gerenciar itens do carrinho:** o cliente deverá poder
adicionar produtos, alterar quantidades, remover itens individualmente,
remover vários itens e limpar o carrinho.

**RF132 --- Calcular resumo do carrinho:** o sistema deverá
disponibilizar a quantidade total de unidades e o valor total dos itens.

**RF133 --- Sincronizar carteira de fidelidade:** o sistema deverá
consultar a carteira de selos e os cupons do cliente autenticado nos
endpoints de fidelidade.

**RF134 --- Exibir progresso do cartão:** o sistema deverá calcular o
progresso, a quantidade de selos restantes e a condição de cartão
completo considerando dez selos.

**RF135 --- Consultar cupons:** o sistema deverá normalizar os códigos e
os status dos cupons, separando os disponíveis dos utilizados.

**RF136 --- Respeitar a origem dos créditos de fidelidade:** o frontend
não deverá creditar selos diretamente; o crédito ocorre pelo servidor
após a confirmação do pagamento, conforme o comentário do código.

**RF137 --- Carregar produtos:** o sistema deverá consultar produtos por
categoria e termo de busca, tratando respostas em lista ou paginadas.

**RF138 --- Tratar falhas de carregamento:** o sistema deverá expor
estados de carregamento e mensagens de erro para produtos e carteira de
fidelidade.

### 16.5 Regras de negócio adicionais

**RN116 --- Identificação de produto no carrinho:** a propriedade
`idProduto` é utilizada para reconhecer se um produto já existe no
carrinho.

**RN117 --- Quantidade mínima no carrinho:** ao diminuir a quantidade de
um item que já possui uma unidade, o item deverá ser removido do
carrinho.

**RN118 --- Persistência local:** os dados do carrinho são mantidos no
armazenamento local do navegador; o código recebido não comprova
persistência no servidor.

**RN119 --- Cartão de fidelidade:** o cartão é composto por dez selos e
a função de elegibilidade considera compra mínima de R\$ 20.

**RN120 --- Crédito de selo:** a confirmação do pagamento no servidor é
responsável pelo crédito do selo; a função do frontend apenas solicita a
sincronização da carteira.

**RN121 --- Geração de cupons:** a geração é responsabilidade exclusiva
do Django, não do frontend.

**RN122 --- Estado de utilização de cupom:** a identificação de cupom
utilizado considera o status e/ou a data de utilização retornados pela
API.

**RN123 --- Consulta de produtos:** os registros são deduplicados pelo
`idProduto`, e os campos de avaliação são convertidos para números antes
de disponibilizar a lista aos componentes.

-   Confirmar no backend os formatos efetivos das respostas de
    `/fidelidade/carteira/`, `/fidelidade/cupons/` e `/produtos/`.
-   Verificar a semântica da rota
    `POST /fidelidade/cupons/{codigo}/utilizar/`, pois o comentário do
    frontend diz que a validação não consome o cupom, mas o nome da rota
    sugere uma operação de utilização.
-   Confirmar em que etapa do fluxo de pagamento o Django credita o selo
    e como impede créditos duplicados.
-   Verificar se a regra de compra mínima de R\$ 20 também é aplicada e
    validada no backend.
-   Confirmar se o carrinho deve permanecer exclusivamente no navegador
    ou se há requisito de sincronização com a conta do cliente.
-   Avaliar a validação dos dados recuperados do `localStorage`, além da
    validação atual de que o conteúdo seja um array.
-   Confirmar se os valores de `preco` recebidos para o carrinho sempre
    utilizam formato numérico compatível com `Number`.
-   Verificar se o endpoint de produtos exige autenticação ou possui
    parâmetros adicionais de paginação e ordenação.
-   O código apresentado não inclui componentes de interface que
    consomem esses composables; a aparência e o fluxo visual das telas
    não foram presumidos nesta seção.

------------------------------------------------------------------------

### ## 17.[3:] Rotas da área do cliente --- `index.js` (Vue Router)

Esta seção documenta a configuração do Vue Router fornecida. Ela
descreve as rotas de autenticação, páginas do cliente, carteira, cupons
e painel administrativo, além das regras de navegação implementadas no
guard global.

### 17.1 Configuração geral

O roteador é criado com `createRouter` e
`createWebHistory(import.meta.env.BASE_URL)`, utilizando o histórico
HTML5 do Vue Router.

O arquivo importa diretamente `CuponsGratisView.vue`. As demais telas
são carregadas, em sua maioria, por importação dinâmica
(`() => import(...)`), permitindo o carregamento sob demanda dos
componentes.

A propriedade `meta.hideNav` é utilizada em diversas rotas para
sinalizar que a navegação principal deve ficar oculta. A configuração
apresentada define esse metadado, mas o componente responsável por ler
`hideNav` não foi incluído neste trecho.

### 17.2 Rotas de autenticação do cliente

  Caminho       Nome da rota   Componente           Metadados
  ------------- -------------- -------------------- -----------------
  `/`           `login`        `LoginView.vue`      `hideNav: true`
  `/cadastro`   `cadastro`     `CadastroView.vue`   `hideNav: true`

Essas rotas apresentam as telas de login e cadastro do cliente.

### 17.3 Rotas principais do cliente

  --------------------------------------------------------------------------------------
  Caminho                Nome da rota         Componente               Observação
  ---------------------- -------------------- ------------------------ -----------------
  `/home`                `home`               `HomeView.vue`           Página inicial

  `/menu`                `menu`               `MenuView.vue`           Cardápio

  `/perfil`              `perfil`             `ProfileView.vue`        Perfil do cliente

  `/carrinho`            `carrinho`           `CarrinhoView.vue`       `hideNav: true`

  `/checkout-carrinho`   `CheckoutCarrinho`   `CheckoutCarrinho.vue`   `hideNav: true`
  --------------------------------------------------------------------------------------

### 17.4 Rotas de encomendas e pedidos

  -------------------------------------------------------------------------------------------
  Caminho                 Nome da rota          Componente                  Observação
  ----------------------- --------------------- --------------------------- -----------------
  `/encomenda`            `encomenda`           `EncomendaView.vue`         Área de
                                                                            encomendas

  `/encomenda-opcoes`     `encomenda-opcoes`    `EncomendaOpcoesView.vue`   `hideNav: true`

  `/checkout-encomenda`   `CheckoutEncomenda`   `CheckoutEncomenda.vue`     `hideNav: true`

  `/pedidos/:tipo`        `pedidos-detalhes`    `PedidosDetalhesView.vue`   Recebe `tipo`
                                                                            como prop

  `/novamente`            `novamente`           `NovamenteView.vue`         `hideNav: true`
  -------------------------------------------------------------------------------------------

A rota `/pedidos/:tipo` utiliza parâmetro dinâmico e `props: true`,
disponibilizando o valor de `tipo` como propriedade do componente.

### 17.5 Rotas de produtos

  ---------------------------------------------------------------------------------
  Caminho           Nome da rota         Componente               Observação
  ----------------- -------------------- ------------------------ -----------------
  `/produto/:id`    `produto-detalhes`   `ProdutosDetalhes.vue`   Recebe `id` como
                                                                  prop e oculta a
                                                                  navegação

  ---------------------------------------------------------------------------------

### 17.6 Rotas da carteira

As rotas antigas de detalhes da carteira são mantidas como
redirecionamentos para os caminhos atuais.

  ----------------------------------------------------------------------------------
  Caminho                        Nome da rota            Componente ou destino
  ------------------------------ ----------------------- ---------------------------
  `/detalhes/carteira/selos`     ---                     Redireciona para
                                                         `/carteira/selos`

  `/carteira/selos`              `carteira-selos`        `SelosCarteiraView.vue`

  `/detalhes/carteira/cartoes`   ---                     Redireciona para
                                                         `/carteira/cartoes`

  `/carteira/cartoes`            `carteira-cartoes`      `CartoesCarteiraView.vue`

  `/detalhes/carteira/pix`       `meu-pix`               `MeuPixView.vue`
  ----------------------------------------------------------------------------------

As três rotas de destino da carteira definem `hideNav: true`. A rota de
PIX está identificada no código como demonstração.

### 17.7 Detalhes gerais e cupons do cliente

  -----------------------------------------------------------------------------------------
  Caminho                    Nome da rota       Componente                Observação
  -------------------------- ------------------ ------------------------- -----------------
  `/detalhes/:grupo/:tipo`   `detalhes-geral`   `DetalhesGeralView.vue`   Recebe `grupo` e
                                                                          `tipo` como props

  `/pedidos/cupons`          `cupons-gratis`    `CuponsGratisView.vue`    Tela de cupons do
                                                                          cliente
  -----------------------------------------------------------------------------------------

A rota de cupons utiliza o componente importado diretamente no início do
arquivo, enquanto as demais telas são carregadas sob demanda.

### 17.8 Cadastro de clientes --- CadastroView.vue

Esta tela pertence exclusivamente à área do cliente e permite criar uma
conta na Padaria Martins. O componente utiliza Vue 3 com Composition
API, `computed`, `ref`, Vue Router e a folha de estilos
`@/assets/css/cadastro.css`.

#### 17.8.1 Campos e apresentação

O formulário contém três campos obrigatórios:

-   **Nome:** armazenado em `nome`, com `autocomplete="name"`;
-   **E-mail:** armazenado em `email`, com tipo `email` e
    `autocomplete="email"`;
-   **Senha:** armazenada em `senha`, com `autocomplete="new-password"`.

A senha pode ser exibida ou ocultada pelo botão de alternância
controlado por `mostrarSenha`. A página também apresenta a identidade
visual da Padaria Martins, a referência "Desde 1987", uma imagem
institucional carregada de `/img/historia.jpeg` e textos de
apresentação. O componente importa o CSS externo `cadastro.css`; os
detalhes visuais dependem também desse arquivo.

#### 17.8.2 Indicador de força da senha

1.  Pelo menos seis caracteres;
2.  Pelo menos uma letra maiúscula;
3.  Pelo menos um número;
4.  Pelo menos um caractere que não seja letra nem número.

Cada critério atendido acrescenta um ponto. A classificação exibida é:

    Pontuação Classificação
  ----------- ---------------
       0 ou 1 FRACA
            2 MÉDIA
            3 BOA
            4 FORTE

A classificação é apenas um indicador visual do frontend. A validação
obrigatória implementada antes do envio exige somente seis caracteres; o
código não exige que os outros três critérios sejam atendidos.

#### 17.8.3 Validação e envio do cadastro

Antes de enviar a solicitação, `registrarUsuario()` limpa a mensagem
anterior e verifica se nome, e-mail e senha foram preenchidos. O nome e
o e-mail são aparados com `trim()` para remover espaços nas
extremidades. Em seguida, verifica se a senha possui pelo menos seis
caracteres.

O endereço-base da API é obtido de `VITE_API_BASE_URL`; quando a
variável não está definida, utiliza `http://127.0.0.1:8000/api`. O
cadastro é enviado por:

-   **Método:** `POST`;
-   **Endpoint:** `/cadastro/`;
-   **Cabeçalho:** `Content-Type: application/json`;
-   **Corpo:** `username`, `email` e `password`.

O valor enviado em `username` corresponde ao nome informado pelo cliente
após `trim()`. O e-mail também é enviado após `trim()`, enquanto a senha
é enviada sem transformação.

#### 17.8.4 Respostas, navegação e erros

Enquanto a solicitação está em andamento, `carregando` é ativado, o
botão de envio fica desabilitado e seu rótulo muda para "Criando...". Ao
terminar, o estado é desativado no bloco `finally`.

Se a API responder com sucesso, o componente navega para `/login` e
acrescenta a query `cadastro=sucesso`. Se a resposta não for
bem-sucedida, tenta reunir as mensagens textuais dos valores retornados
pelo JSON; caso não encontre mensagens utilizáveis, exibe "Não foi
possível criar sua conta."

Falhas de conexão são registradas no console e apresentadas ao usuário
como "Não foi possível conectar ao servidor." O formulário também possui
uma área de erro com `role="alert"`. O botão "Voltar para o login"
executa `router.push("/")`; portanto, apesar do rótulo, o destino
configurado no código é a rota raiz `/`, não `/login`.

#### 17.8.5 Regras de negócio identificadas no frontend

**RN167 --- Campos obrigatórios:** nome, e-mail e senha devem estar
preenchidos para iniciar o cadastro.

**RN168 --- Normalização textual:** espaços nas extremidades do nome e
do e-mail são removidos antes do envio.

**RN169 --- Comprimento mínimo da senha:** o frontend bloqueia senhas
com menos de seis caracteres.

**RN170 --- Força informativa:** o indicador considera comprimento,
maiúscula, número e caractere especial, mas não transforma os quatro
critérios em exigências de envio.

**RN171 --- Endpoint de cadastro:** a criação da conta utiliza
`POST /cadastro/` com `username`, `email` e `password`.

**RN172 --- Destino após cadastro:** em caso de sucesso, o cliente é
encaminhado para `/login?cadastro=sucesso`.

**RN173 --- Tratamento de falhas:** erros retornados pela API e falhas
de conexão são apresentados na própria tela.

-   Confirmar se a rota `POST /cadastro/` existe e aceita os campos
    `username`, `email` e `password`.
-   Verificar se o backend valida formato e unicidade do e-mail e do
    nome de usuário.
-   Confirmar as regras reais de senha no servidor; a validação do
    frontend não substitui a validação do backend.
-   Conferir o formato das respostas de erro. O componente achata os
    valores de primeiro nível do JSON e considera apenas itens textuais.
-   Confirmar se a tela de login interpreta a query `cadastro=sucesso` e
    apresenta a mensagem correspondente.
-   Conferir se `/img/historia.jpeg` está disponível no caminho público
    esperado.

### 17.9 Carrinho de compras --- CarrinhoView.vue

Esta tela pertence exclusivamente à área do cliente e permite revisar os
produtos adicionados ao carrinho, selecionar quais serão encaminhados ao
checkout, alterar quantidades, remover itens e consultar os valores
correspondentes. O componente utiliza Vue 3 com Composition API, Vue
Router e o composable `useCartStore` de `@/composables/useCart`.

#### 17.9.1 Integração com o carrinho

O componente utiliza do `useCartStore` as seguintes referências e
operações:

-   `itensCarrinho`: lista de itens atualmente no carrinho;
-   `removerItem`: operação utilizada para remover um produto;
-   `carregarCarrinho`: operação chamada na montagem da tela.

Cada item é esperado com propriedades como `idProduto`, `nome`,
`imagem`, `preco` e `quantidade`. A lista é renderizada com `idProduto`
como chave de identificação.

#### 17.9.2 Seleção de produtos

A seleção dos produtos para a compra é controlada localmente por
`itensSelecionados`, uma lista de identificadores `idProduto`. O cliente
pode selecionar ou desmarcar cada produto individualmente ou utilizar a
opção "Selecionar todos".

A propriedade computada `todosSelecionados` considera a seleção
totalizada quando o carrinho possui ao menos um item e a quantidade de
IDs selecionados é igual à quantidade de itens do carrinho. O controle
`marcarTodos` seleciona os IDs de todos os itens ou limpa a seleção.

A seleção é salva no `localStorage` sob a chave `itensSelecionados`, em
formato JSON. Na montagem, o componente chama `carregarCarrinho()` e
tenta recuperar essa seleção. Os IDs recuperados são filtrados para
manter apenas os que correspondem a produtos presentes no carrinho. Se o
conteúdo salvo não puder ser interpretado como JSON, a seleção começa
vazia.

#### 17.9.3 Quantidades, remoção e subtotais

Cada cartão apresenta o preço unitário e o subtotal calculado por:

`subtotal do item = preço unitário × quantidade`

Os valores são convertidos para número e formatados com duas casas
decimais e vírgula decimal.

O botão de diminuir reduz a quantidade quando ela é maior que um. Quando
a quantidade chega a um, o mesmo botão executa `removerItem(idProduto)`
e retira o ID correspondente da seleção salva.

O botão de aumentar incrementa diretamente `item.quantidade`. No código
enviado, essa ação não chama explicitamente `salvarSelecaoStorage()`; a
persistência da quantidade depende do comportamento interno do
composable `useCartStore`, que deve ser conferido separadamente.

As imagens são resolvidas por `getImageUrl()`, que tenta criar uma URL
local a partir de `../assets/img/${nomeImagem}`. Se a resolução lançar
uma exceção, retorna uma string vazia.

#### 17.9.4 Totalização e resumo

O total monetário (`valorTotal`) soma os subtotais apenas dos produtos
selecionados. A quantidade total (`quantidadeTotalProdutos`) soma as
quantidades dos produtos selecionados, enquanto `quantidadeSelecionada`
conta quantos produtos distintos estão marcados.

A interface exibe, portanto, duas medidas diferentes: quantidade de
itens/unidades selecionadas e número de produtos distintos selecionados.
O resumo fixo na parte inferior apresenta a quantidade total calculada,
a contagem de produtos selecionados e o valor total.

#### 17.9.5 Continuidade para o checkout

Ao clicar em "Continuar", a função `irParaFinalizacao()` verifica se
existe ao menos um produto selecionado. Se não houver, apresenta um
alerta e interrompe a navegação.

Quando há seleção, filtra `itensCarrinho` pelos IDs selecionados, grava
os objetos correspondentes no `localStorage` sob a chave `itensCheckout`
e navega para a rota nomeada `CheckoutCarrinho`.

O componente não realiza a finalização do pagamento nesta etapa; ele
prepara os itens escolhidos e encaminha o cliente para o fluxo de
checkout.

#### 17.9.6 Estados da tela e navegação

**Carrinho vazio:** quando `itensCarrinho` não contém produtos, a tela
apresenta uma mensagem convidando o cliente a explorar o cardápio. O
botão "Explorar cardápio" navega para `/menu`.

**Carrinho com produtos:** quando há itens, a tela apresenta a opção de
selecionar todos, a quantidade de produtos selecionados e os cartões
individuais. Cada cartão contém seleção, imagem, nome, preço unitário,
controle de quantidade e subtotal.

O botão de retorno do cabeçalho navega para a rota nomeada `home`. O
resumo inferior só é exibido quando há produtos no carrinho, e o botão
"Continuar" fica desabilitado quando nenhum produto está selecionado.

#### 17.9.7 Regras de negócio identificadas no frontend

**RN174 --- Carregamento:** ao montar a tela, o componente solicita ao
composable que carregue o carrinho.

**RN176 --- Persistência da seleção:** os IDs selecionados são
armazenados em `localStorage` na chave `itensSelecionados`.

**RN177 --- Recuperação filtrada:** ao recuperar a seleção, são mantidos
apenas IDs ainda presentes no carrinho.

**RN178 --- Limite inferior da quantidade:** o botão de diminuir remove
o produto quando sua quantidade é um; acima de um, apenas decrementa a
quantidade.

**RN179 --- Total apenas dos selecionados:** somente produtos
selecionados entram no valor total e na quantidade total de unidades.

**RN180 --- Checkout com seleção obrigatória:** a navegação para o
checkout é impedida quando nenhum produto está selecionado.

**RN181 --- Preparação do checkout:** os produtos selecionados são
gravados em `localStorage` na chave `itensCheckout` antes da navegação
para `CheckoutCarrinho`.

**RN182 --- Escopo da tela:** o componente gerencia a revisão e a
seleção dos itens, mas não executa pagamento nem confirma a compra.

-   Conferir a implementação de `useCartStore`, especialmente se
    `carregarCarrinho()` é síncrono ou assíncrono e se as alterações de
    quantidade são persistidas automaticamente. O código apresentado lê
    `localStorage` logo após chamar `carregarCarrinho()`, sem aguardar
    uma Promise.
-   Verificar a consistência da seleção quando a lista do carrinho é
    carregada de forma assíncrona. Caso a lista ainda não esteja
    disponível no momento da filtragem inicial, IDs salvos podem ser
    descartados.
-   Confirmar se `idProduto` é único e consistente entre os itens do
    carrinho e os objetos esperados pelo checkout.
-   Confirmar se o checkout lê a chave `itensCheckout` e valida
    novamente preços, disponibilidade e quantidades no servidor. Dados
    do `localStorage` não devem ser tratados como fonte confiável para
    valores de compra.
-   Conferir se o composable persiste alterações de quantidade,
    sobretudo o incremento, que não chama diretamente
    `salvarSelecaoStorage()`.
-   Avaliar se a quantidade exibida no resumo deve representar unidades
    selecionadas (como implementado em `quantidadeTotalProdutos`) ou
    produtos distintos (contagem de IDs), mantendo os rótulos coerentes.
-   Conferir o comportamento quando a quantidade recebida for nula, zero
    ou inválida; o código apresentado usa valores padrão em alguns
    cálculos, mas não implementa validação explícita do dado original.
-   Verificar se os nomes das imagens correspondem a arquivos existentes
    em `src/assets/img`.

#### 17.10. Componente `CartoesCarteira` --- carteira de cartões do cliente

**Arquivo identificado pelo código:** componente de carteira de cartões,
com estilos importados de `@/assets/css/carteira.css`.

Esta tela permite ao cliente cadastrar, visualizar, alternar, definir
como principal e remover cartões fictícios. O componente não realiza
transações financeiras e não se comunica com a API: os dados resumidos
dos cartões são armazenados no `localStorage` do navegador.

##### 17.10.1. Estados e armazenamento

-   `cartoes`: lista de cartões cadastrados.
-   `cartaoAtual`: índice do cartão exibido no carrossel.
-   `mostrarFormulario`: controla a abertura do formulário de inclusão.
-   `erro`: mensagem de validação apresentada no formulário.
-   `novoCartao`: dados temporários do formulário (`titular`, `numero`,
    `validade`, `cvv` e `bandeira`).
-   Chave de persistência: `cartoesPagamento`.

Ao montar o componente, `carregarCartoes()` tenta interpretar o conteúdo
da chave `cartoesPagamento` como JSON. Se não houver conteúdo válido ou
ocorrer erro de leitura, a lista começa vazia. O índice exibido é
reiniciado para zero.

##### 17.10.2. Formatação e prévia

-   O número é reduzido a até 16 algarismos, removendo caracteres não
    numéricos.
-   A prévia insere espaços a cada quatro algarismos e usa zeros como
    representação inicial quando o campo está vazio.
-   O nome do titular é apresentado em maiúsculas; quando vazio, a
    prévia exibe um texto ilustrativo.
-   A validade aceita até quatro algarismos e insere a barra após o mês,
    no formato `MM/AA`.
-   O CVV aceita apenas algarismos e até quatro caracteres.
-   A prévia identifica o cartão como simulação.

A detecção automática da bandeira considera o primeiro algarismo: `4`
indica Visa, `5` Mastercard e `6` Elo. Para os demais prefixos,
permanece a bandeira escolhida no seletor. O formulário também oferece
Hipercard, mas não há regra automática de detecção específica para essa
bandeira.

##### 17.10.3. Validação e inclusão

Antes de incluir o cartão, o componente verifica:

1.  Nome do titular não vazio.
2.  Número com pelo menos oito algarismos. Apesar do limite de entrada
    de 16 algarismos, não é exigido que o número tenha exatamente 16.
3.  Validade no padrão de dois algarismos, barra e dois algarismos.
4.  Mês entre 1 e 12. O código não valida se o ano está no futuro nem se
    o cartão está vencido.
5.  CVV com pelo menos três algarismos.

Após a validação, o componente cria um objeto contendo `id` baseado em
`Date.now()`, `bandeira`, os quatro últimos algarismos (`final`),
titular em maiúsculas, validade e indicador `principal`. O primeiro
cartão cadastrado recebe `principal: true`; os demais recebem `false`.

O objeto persistido não inclui o número completo nem o CVV. Esses dados
permanecem apenas no estado temporário do formulário e são
reinicializados quando o formulário é fechado após o salvamento ou
cancelamento.

##### 17.10.4. Cartão principal, remoção e navegação

-   O botão de principal chama `alternarPrincipal`, que inverte o
    indicador do cartão clicado sem alterar os indicadores dos outros
    cartões. Portanto, o código permite que mais de um cartão fique
    marcado como principal ou que nenhum fique marcado.
-   Existe também a função `definirPrincipal`, que atribui `true`
    somente ao cartão indicado, mas ela não é chamada pelo template
    fornecido.
-   A remoção localiza o cartão pelo ID, remove-o e ajusta o índice do
    carrossel para evitar apontar para uma posição inexistente.
-   As alterações são persistidas novamente em `cartoesPagamento`.
-   As setas anterior/próximo percorrem os cartões circularmente. Os
    indicadores inferiores permitem ir diretamente a um cartão e o
    contador mostra a posição atual.
-   O botão de retorno utiliza `router.back()`.

##### 17.10.5. Elementos da interface e estados vazios

A interface contém cabeçalho "Meus cartões", introdução da carteira,
cartões visuais com bandeira, chip ilustrativo, número mascarado,
titular e validade, ações para remover e alternar o cartão principal,
carrossel com setas e indicadores, formulário de novo cartão, prévia,
avisos de simulação e segurança.

Quando a lista está vazia, apresenta o estado "Nenhum cartão cadastrado"
e orienta a adicionar um cartão fictício. O botão de inclusão abre o
formulário; os botões de cancelar e fechar reinicializam os dados
temporários e limpam a mensagem de erro.

##### 17.10.6. Regras de negócio identificadas no frontend

**RN183 --- Persistência local:** os cartões resumidos são armazenados
no `localStorage` sob a chave `cartoesPagamento`.

**RN184 --- Dados fictícios:** a própria interface informa que os
cartões servem apenas para simulação e que não há cobrança real.

**RN185 --- Minimização dos dados persistidos:** o objeto salvo contém
somente bandeira, quatro últimos algarismos, titular, validade, ID e
indicador de principal; número completo e CVV não são gravados por este
componente.

**RN186 --- Primeiro cartão principal:** o primeiro cartão incluído
recebe inicialmente o indicador `principal` verdadeiro.

**RN187 --- Alternância não exclusiva:** a ação "Tirar de principal/Usar
como principal" altera somente o cartão acionado, não garantindo um
único cartão principal.

**RN188 --- Remoção local:** remover um cartão altera a lista local e
atualiza o armazenamento do navegador; não há chamada ao backend.

-   A carteira usa `localStorage`, portanto os cartões não são
    sincronizados entre dispositivos nem vinculados à conta por uma API
    neste componente.
-   A mensagem informa que apenas dados resumidos são armazenados, o que
    corresponde ao objeto criado. Ainda assim, trata-se de armazenamento
    local no navegador, não de cofre de cartões ou tokenização de um
    provedor de pagamentos.
-   A validação de número é deliberadamente permissiva (mínimo de oito
    dígitos) e não implementa algoritmo de Luhn, validação de BIN ou
    verificação junto a uma instituição financeira.
-   A validade verifica o formato e o mês, mas não o vencimento efetivo.
-   A função `alternarPrincipal` não impõe exclusividade. Se a regra do
    produto exigir exatamente um cartão principal, deve-se usar uma
    atualização exclusiva, como a lógica já presente em
    `definirPrincipal`, e tratar o caso de remoção do cartão principal.
-   A chave `cartoesPagamento` é compartilhada no armazenamento do
    navegador. Confirmar se o comportamento desejado é manter a carteira
    apenas neste dispositivo e navegador.

**Limite da documentação:** o código fornecido demonstra uma carteira de
cartões fictícios, sem integração com gateway, tokenização, autorização,
cobrança ou persistência no Django.

------------------------------------------------------------------------

#### 17.11. Componente `CheckoutEncomenda` --- finalização de encomenda do cliente

**Arquivo identificado pelo código:** componente de checkout que importa
`PagamentoCartao.vue` e os estilos
`@/assets/css/encomenda-checkout.css`.

O checkout organiza a finalização em quatro etapas: revisão dos
produtos, dados de retirada, escolha do pagamento e confirmação. Ao
confirmar, envia a compra ao endpoint `POST /compras/` e, após resposta
válida, registra um resumo no histórico local e limpa a encomenda
armazenada.

##### 17.11.1. Configuração, autenticação e dados iniciais

A URL-base da API utiliza `VITE_API_BASE_URL`, com fallback para
`http://127.0.0.1:8000/api`, removendo barras finais.

A autenticação do cliente é obtida da chave `token` no `localStorage` e
enviada como `Authorization: Bearer <token>`.

Ao montar o componente, o checkout lê a chave `encomenda`, interpreta o
JSON e aceita somente um array. Em caso de erro ou conteúdo
incompatível, inicia com uma lista vazia.

O formulário contém nome, telefone, forma de pagamento (PIX por padrão),
data e horário de retirada. O cartão selecionado é mantido em estado
separado e é fornecido pelo componente `PagamentoCartao.vue` por meio de
`v-model`, somente quando a forma escolhida é cartão.

##### 17.11.2. Cálculos e apresentação de valores

-   O subtotal soma `preco × quantidade` de cada item.
-   A quantidade total soma as unidades de todos os itens.
-   A quantidade de cada item é obtida de `qtd` ou `quantidade`, com
    mínimo efetivo de uma unidade.
-   A identificação do produto considera, nesta ordem, `idProduto`,
    `produto.idProduto`, `produto.id`, `produto_id` ou `id`.
-   A moeda é formatada no padrão brasileiro com duas casas decimais.
-   O total com juros utiliza `totalComJuros` informado pelo componente
    de pagamento quando numérico e não inferior ao subtotal; caso
    contrário, calcula subtotal mais juros informados.
-   O número de parcelas é normalizado para inteiro positivo, usando uma
    parcela como padrão. O valor da parcela utiliza o valor informado
    pelo componente de pagamento quando positivo; caso contrário, divide
    o total com juros pelo número de parcelas.
-   O resumo identifica PIX ou cartão mascarado pelos quatro últimos
    algarismos e, quando aplicável, apresenta quantidade e valor das
    parcelas.

Os cálculos apresentados no navegador não substituem a validação de
preços, descontos, juros, disponibilidade e total pelo servidor.

##### 17.11.3. Etapas do checkout

**Etapa 1 --- Encomenda:** apresenta os produtos, quantidades, preços
unitários, subtotais por item, quantidade total e subtotal geral. Não
permite avançar se a lista estiver vazia.

**Etapa 2 --- Dados da retirada:** solicita nome, telefone, data e
horário. O telefone é limitado a 11 algarismos. A data permitida vai de
hoje até os próximos 30 dias, inclusive. O horário permitido vai de
06:00 a 22:00. A validação exige nome, telefone com 10 ou 11 algarismos,
data dentro do intervalo e horário dentro dos limites.

**Etapa 3 --- Pagamento:** oferece PIX e cartão. Quando cartão é
selecionado, renderiza `PagamentoCartao.vue`, vinculando o cartão
selecionado e passando o subtotal pela propriedade `valor`. Não permite
avançar para a revisão se cartão estiver selecionado e não houver uma
seleção/cadastro retornado pelo componente filho.

**Etapa 4 --- Confirmação:** apresenta identificação, retirada, forma de
pagamento, parcelamento, juros e total. Os botões "Editar" retornam à
etapa de retirada ou pagamento. A confirmação chama `finalizarCompra()`.

A barra de progresso é calculada pela etapa atual em relação às quatro
etapas. A navegação entre etapas rola a página para o topo com
comportamento suave.

##### 17.11.4. Validação dos dados de retirada

A função `validarRetirada()` verifica o preenchimento de nome, telefone,
data e horário. O telefone deve conter de 10 a 11 algarismos, incluindo
DDD. A data é comparada com a data local atual e com a data máxima
calculada para 30 dias à frente. O horário é convertido em minutos e
deve estar entre 360 e 1320, correspondendo a 06:00 e 22:00.

As mensagens de validação são apresentadas por `alert()`. A validação é
executada ao avançar da etapa de retirada e novamente antes da
finalização.

##### 17.11.5. Proteção dos dados de cartão

Antes de guardar o cartão no histórico local, `dadosSegurosCartao()`
seleciona somente os campos permitidos: `id`, `bandeira`, `final`,
`titular`, `parcelas`, `juros`, `totalComJuros` e `valorParcela`.

##### 17.11.6. Registro da compra na API

A função `registrarCompraNaAPI()` exige token do cliente e ao menos um
item. Para cada item, resolve o identificador do produto e monta um
objeto com `idProduto` e `quantidade`. Se não conseguir identificar o
produto, interrompe o processo com mensagem explicativa.

O corpo enviado é composto por:

-   `nome`: nome informado para retirada, sem espaços nas extremidades;
-   `telefone`: telefone informado;
-   `formaPagamento`: `pix` ou `cartao`;
-   `itens`: lista de identificadores de produtos e quantidades.

A requisição utiliza `POST ${API_URL}/compras/`, cabeçalhos
`Content-Type: application/json`, `Accept: application/json` e
autorização Bearer.

A resposta é interpretada como JSON quando possível. O componente trata
especialmente os códigos 401 (sessão expirada), 403 (sem permissão) e
404 (rota não encontrada). Para outros erros, tenta apresentar `detail`
ou concatenar os erros por campo. Mesmo com resposta HTTP de sucesso,
exige que a propriedade `idCompra` esteja presente; sem ela, interrompe
a conclusão para evitar tratar uma resposta sem identificador como
compra registrada.

##### 17.11.7. Histórico local e limpeza da encomenda

Depois que o Django confirma o registro e retorna `idCompra`,
`salvarEncomenda()` cria um resumo contendo identificador, data,
cliente, retirada, forma de pagamento formatada, dados seguros do
cartão, parcelas, valor da parcela, juros, total, quantidade de itens,
itens, status e `pagamentoConfirmado: false`.

O resumo é inserido no início do array `historicoEncomendas`, desde que
ainda não exista um registro com o mesmo `idCompra` ou `id`. A gravação
local é protegida por `try/catch`: uma falha no histórico gera aviso no
console, mas não desfaz o registro já realizado no Django.

A chave `encomenda` só é removida depois da confirmação do registro na
API. O objeto retornado pelo Django é mantido em `compraRegistrada`.

O histórico local inclui data e horário de retirada, dados de
parcelamento e valores calculados no frontend. Esses dados não fazem
parte do corpo enviado no `POST /compras/` mostrado neste componente;
portanto, sua persistência no servidor não pode ser presumida a partir
deste código.

##### 17.11.8. Processamento, sucesso e falha

Durante a finalização, `processando` impede chamadas simultâneas. O
componente muda o status para `processando`, limpa a mensagem anterior e
apresenta uma tela de processamento. Há uma espera artificial de 700
milissegundos antes da chamada à API; ela não representa confirmação
real do servidor.

Em caso de sucesso, após registrar a compra e tentar atualizar o
histórico local, apresenta a tela "Encomenda registrada!", com nome,
data, horário, forma de pagamento e total. A própria mensagem informa
que a encomenda aguarda confirmação do pagamento e início da preparação.

Em caso de falha, mantém a encomenda local, apresenta mensagem de erro e
retorna o status para o estado ocioso, permitindo nova tentativa. O
botão de confirmação e o botão de voltar ficam desabilitados durante o
processamento.

O botão "Voltar ao início" navega para `/home`; o cabeçalho utiliza o
histórico do roteador para voltar.

##### 17.11.9. Regras de negócio identificadas no frontend

**RN189 --- Checkout em quatro etapas:** o fluxo separa revisão da
encomenda, retirada, pagamento e confirmação.

**RN190 --- Encomenda obrigatória:** não permite avançar nem finalizar
com a lista de itens vazia.

**RN191 --- Retirada limitada:** exige nome, telefone com DDD, data
entre hoje e 30 dias e horário entre 06:00 e 22:00.

**RN192 --- Cartão obrigatório quando selecionado:** a etapa de
pagamento e a finalização exigem um cartão retornado por
`PagamentoCartao.vue` quando a forma escolhida é cartão.

**RN193 --- Autenticação para registrar:** o checkout exige o token do
cliente e envia a compra com autenticação Bearer.

**RN194 --- Dados enviados à API:** o payload contém nome, telefone,
forma de pagamento e itens com ID e quantidade; não envia os dados do
cartão, retirada, parcelas ou juros neste componente.

**RN195 --- Identificador obrigatório na resposta:** o checkout só
considera o registro confirmado quando a resposta contém `idCompra`.

**RN196 --- Histórico sem duplicação:** a inclusão local verifica se o
mesmo identificador de compra já existe no histórico.

**RN197 --- Limpeza após confirmação:** a chave `encomenda` só é
removida depois de a API confirmar o registro e retornar o
identificador.

**RN199 --- Falha local não cancela registro remoto:** uma falha ao
gravar `historicoEncomendas` não apaga a compra já registrada no Django.

-   Confirmar no Django a existência de `POST /compras/`, os campos
    aceitos, os tipos esperados, a autenticação e as permissões do
    cliente.
-   Confirmar se o backend identifica o cliente autenticado e se valida
    os IDs, quantidades, preços, disponibilidade e total diretamente no
    banco, sem confiar nos valores do navegador.
-   O payload mostrado não envia data nem horário de retirada. Se esses
    dados precisarem ser persistidos no servidor, será necessário
    verificar ou ajustar o contrato da API.
-   O payload não envia cartão, parcelas, juros ou total calculado pelo
    frontend. O fluxo mostrado registra a forma de pagamento, mas não
    demonstra uma autorização ou cobrança por cartão.
-   O componente filho `PagamentoCartao.vue` precisa ser analisado
    separadamente para documentar seleção, cadastro, regras de
    parcelamento, cálculo de juros e contrato do `v-model`.
-   Confirmar se o endpoint retorna `idCompra` e `criado_em`, além de
    `status`, e se os nomes são exatamente esses.
-   Avaliar a consistência entre a chave de origem `encomenda`, o
    histórico `historicoEncomendas` e as telas que consultam compras
    anteriores. A carteira de cartões utiliza `cartoesPagamento` em
    armazenamento local separado.
-   Verificar se o backend aplica limites de data e horário e se
    considera feriados, horários de funcionamento ou capacidade de
    produção. O frontend valida apenas a janela fixa descrita.
-   O total e os juros exibidos são derivados dos dados
    locais/componente filho; o valor final precisa ser recalculado e
    validado no servidor.
-   A espera de 700 ms é apenas visual. A confirmação efetiva depende da
    resposta da API.

#### 17.12. Checkout de compra do carrinho --- fluxo de compra do cliente

O nome físico do arquivo não foi informado. O componente documenta o
checkout de compra dos itens selecionados no carrinho, diferente do
fluxo de encomenda com agendamento de retirada descrito na subseção
16.11. O código não solicita data nem horário de retirada.

O componente organiza a compra em quatro etapas: **Seu pedido**, **Seus
dados**, **Pagamento** e **Finalizar**. A interface também possui
estados separados para processamento, PIX demonstrativo, PIX expirado e
pedido registrado.

##### 17.12.1. Configuração, autenticação e armazenamento inicial

A URL-base da API é obtida de `VITE_API_BASE_URL`, com fallback para
`http://127.0.0.1:8000/api`; barras finais são removidas. O token do
cliente é lido da chave `token` no `localStorage` e enviado como Bearer
na requisição de registro.

No carregamento do componente:

-   `itensCheckout` é lido e interpretado como array para compor os
    itens da compra;
-   `dadosCliente` é lido para restaurar nome e telefone;
-   `cartoesPagamento` é consultado quando o pagamento por cartão é
    selecionado, procurando o cartão com `principal === true`;

Os dados do cliente são salvos novamente em `dadosCliente`, com nome sem
espaços nas extremidades e telefone. A lista de itens é mantida em
`itensCheckout` até a conclusão confirmada do registro no servidor.

##### 17.12.2. Etapa 1 --- Seu pedido e cupom

A primeira etapa apresenta os itens recebidos em `itensCheckout`, com
imagem, nome, quantidade, preço unitário e subtotal por produto. A
quantidade total soma as unidades; o subtotal geral soma
`preco × quantidade` de cada item.

A função de identificação do produto considera, nesta ordem,
`idProduto`, `produto.idProduto`, `produto.id`, `produto_id` ou `id`. A
quantidade padrão é 1 quando o campo está ausente ou é falsy. Os valores
são formatados com duas casas decimais e vírgula como separador decimal.

A área de cupom utiliza `validarCupom`, fornecido por `useFidelidade`. O
componente:

-   exige que o campo de código esteja preenchido;
-   impede aplicar outro cupom enquanto já houver um aplicado;
-   aceita somente cupons cujo `tipo` seja `desconto`;
-   rejeita cupons de resgate de produto nesta compra;
-   identifica o desconto por meio de uma expressão regular aplicada ao
    texto combinado de `titulo` e `descricao`;
-   interpreta primeiro um percentual (`%`) e, se não encontrar, procura
    um valor monetário iniciado por `R$`;
-   limita o desconto ao subtotal, evitando desconto maior que o valor
    da compra;
-   permite remover o cupom e recalcula o total.

O desconto não é obtido de um campo numérico estruturado do cupom: é
extraído do texto de título/descrição no frontend. Se nenhum percentual
ou valor monetário positivo puder ser identificado, o cupom é removido
do estado e uma mensagem de erro é exibida. O total com desconto é
limitado a zero como mínimo.

##### 17.12.3. Etapa 2 --- Seus dados

A segunda etapa solicita nome completo e telefone. O nome é obrigatório.
O telefone é filtrado para conter somente algarismos e limitado a 11
dígitos; a validação exige pelo menos 10 dígitos. O exemplo apresentado
na interface utiliza DDD seguido do número.

Os dados são salvos em `dadosCliente` ao validar a etapa e durante a
digitação do telefone. O código não implementa nesta etapa endereço,
data ou horário de retirada.

##### 17.12.4. Etapa 3 --- Forma de pagamento e cartão

O checkout oferece duas opções:

-   **PIX:** selecionado por padrão no estado inicial;
-   **Cartão:** utiliza o componente filho `PagamentoCartao.vue`,
    vinculado por `v-model` à variável `cartaoSelecionado` e recebendo o
    total com desconto pela propriedade `valor`.

Ao selecionar cartão, o componente procura em `cartoesPagamento` o
registro marcado como principal. Se não houver cartão principal, a
seleção permanece vazia e o componente filho é apresentado para permitir
a seleção ou cadastro conforme sua implementação. A validação impede
avançar com cartão selecionado se `cartaoSelecionado` estiver vazio.

O número de parcelas é obtido de `parcelas`, `parcelamento` ou
`numeroParcelas`, com padrão de uma parcela. Os juros são lidos de
`cartaoSelecionado.juros`, tratados como valor numérico positivo. O
total com juros é calculado somando esse valor ao subtotal com desconto;
o valor da parcela divide o total pelo número de parcelas. O código não
interpreta o campo de juros como percentual: ele o adiciona diretamente
como quantia monetária.

O resumo do cartão utiliza bandeira, quatro últimos dígitos, titular,
parcelas, valor por parcela, juros e total com juros. O texto de
pagamento exibe PIX ou a bandeira acompanhada do cartão mascarado. O
componente filho `PagamentoCartao.vue` não foi incluído no material
desta atualização; suas validações internas, persistência e regras de
parcelamento não podem ser confirmadas somente pelo código pai.

##### 17.12.5. Etapa 4 --- Revisão e confirmação

A etapa final apresenta nome, telefone, forma de pagamento, produtos,
quantidades, subtotais e modalidade de recebimento indicada como
"Retirada na loja". Quando há cupom, o resumo mostra o código e o
desconto. Quando há cartão, também apresenta bandeira, final do cartão,
titular, parcelas, valor da parcela, juros e total com juros.

O botão principal apresenta "Gerar PIX" para PIX e "Confirmar pedido"
para cartão. Antes de executar a finalização, o componente valida
novamente nome, telefone, forma de pagamento, existência de cartão
quando aplicável e presença de itens.

##### 17.12.6. Geração e restauração do PIX demonstrativo

O PIX implementado é explicitamente demonstrativo. A função
`gerarPixDemonstracao()` cria um identificador local e monta um texto
com o prefixo
`DEMONSTRACAO-PIX-NAO-VALIDO-PARA-PAGAMENTO-PADARIA-MARTINS-`. O texto
não é um payload PIX bancário e não pode ser utilizado para transferir
dinheiro.

O botão de copiar utiliza `navigator.clipboard.writeText`. A interface
informa que a cópia é de um código de demonstração. O botão "Confirmar
pagamento de demonstração" muda o estado para processamento e aguarda
1,2 segundo antes de chamar a rotina de registro da compra; essa ação
não confirma uma transferência financeira.

##### 17.12.7. Registro da compra no Django

A função `registrarCompraNoServidor()` exige token. Para cada item,
converte o identificador do produto e a quantidade para número e exige
que ambos sejam inteiros positivos. O corpo enviado ao endpoint contém
somente:

-   `nome`: nome do cliente sem espaços nas extremidades;
-   `telefone`: telefone informado;
-   `formaPagamento`: `pix` ou `cartao`;
-   `itens`: array de objetos com `idProduto` e `quantidade`.

A requisição utiliza `POST ${API_URL}/compras/`,
`Content-Type: application/json` e `Authorization: Bearer <token>`. A
resposta é interpretada como JSON quando possível. Em caso de falha
HTTP, o frontend procura mensagem em `detail`, `erro`, `mensagem` ou nos
valores do objeto de resposta. Mesmo com resposta HTTP bem-sucedida,
exige a propriedade `idCompra`; se ela não existir, lança erro e não
considera a compra registrada.

**Dados que não são enviados neste payload:** preço unitário, subtotal,
total, desconto, código do cupom, dados do cartão, parcelas, juros,
código PIX, data de expiração e confirmação de pagamento. Portanto, o
código apresentado não demonstra que o Django recebe ou persiste esses
dados, nem que processa cobrança real. O valor calculado no navegador
não deve ser considerado fonte confiável para cobrança: o servidor
precisa recalcular e validar preços e condições.

##### 17.12.8. Histórico local, prevenção de duplicidade e limpeza

Depois que o servidor retorna `idCompra`, `salvarCompraNoHistorico()` lê
`historicoCompras` e verifica se já existe um pedido com o mesmo
`idPedido`. Se existir, não cria outro registro local. Caso contrário,
salva um resumo com identificador, data, cliente, forma de pagamento,
resumo do cartão (quando aplicável), cupom, subtotal, desconto, total,
total com juros, quantidade, status, indicador
`pagamentoConfirmado: false` e cópia dos itens.

A função mantém `compraRegistrada` em memória para não enviar novamente
a requisição se a rotina de conclusão for chamada outra vez depois de a
resposta já ter sido recebida. A prevenção local pelo ID do histórico
também evita duplicar o mesmo pedido no array, mas não substitui uma
chave de idempotência no backend.

##### 17.12.9. Processamento, sucesso e atualização da fidelidade

Para cartão, o botão de finalização muda o estado para `processando` e
aguarda 2,2 segundos antes de executar `concluirPedido()`. Para PIX, a
espera é de 1,2 segundo após a confirmação demonstrativa. Essas esperas
são temporizações visuais e não representam autorização bancária ou
confirmação de pagamento.

A tela de sucesso informa que o pedido foi registrado e está aguardando
confirmação do pagamento. O texto não afirma que o pagamento foi
aprovado. Após o registro, o componente chama `recarregar()` de
`useFidelidade` para atualizar a carteira. O comentário no código
esclarece que o selo deve ser creditado pelo Django quando o pagamento
for realmente confirmado; esta rotina apenas atualiza os dados exibidos.

Em caso de falha no registro, a mensagem do erro é apresentada, o estado
volta para `ocioso` e o checkout permanece na etapa 4 para permitir nova
tentativa. O botão de retorno ao início navega para a rota nomeada
`home`; o botão de retorno ao carrinho navega para a rota nomeada
`carrinho`.

##### 17.12.10. Regras de negócio identificadas no frontend

**RN200 --- Etapas do checkout:** a compra é organizada em pedido, dados
do cliente, pagamento e revisão/finalização.

**RN201 --- Itens obrigatórios:** não é permitido avançar da primeira
etapa ou finalizar sem itens no checkout.

**RN202 --- Identificação dos produtos:** cada item deve possuir um
identificador numérico inteiro positivo reconhecido pelo frontend antes
do envio à API.

**RN203 --- Quantidade válida:** cada item enviado deve possuir
quantidade inteira positiva.

**RN204 --- Dados do cliente:** nome é obrigatório e telefone deve
conter pelo menos 10 algarismos, limitado a 11.

**RN205 --- Cupom único no checkout:** não é permitido aplicar outro
cupom enquanto houver um cupom aplicado; para trocar, o atual deve ser
removido.

**RN206 --- Tipo de cupom aceito:** somente cupom do tipo `desconto` é
aceito nesta compra; cupom de resgate de produto é recusado.

**RN207 --- Cálculo do desconto:** o desconto é extraído do texto de
título/descrição, limitado ao subtotal e não pode reduzir o total abaixo
de zero.

**RN208 --- Cartão obrigatório:** quando cartão é a forma selecionada, é
necessário possuir um cartão selecionado para avançar e finalizar.

**RN209 --- PIX demonstrativo:** o código gerado é identificado como
demonstração, tem validade local de três horas e não realiza pagamento
real.

**RN210 --- Registro autenticado:** a compra é enviada a
`POST /compras/` com token Bearer.

**RN211 --- Resposta com identificador:** a compra só é considerada
registrada quando a resposta contém `idCompra`.

**RN212 --- Conteúdo do payload:** o frontend envia nome, telefone,
forma de pagamento e itens com ID e quantidade; não envia cupom,
valores, cartão, parcelas, juros ou confirmação do pagamento.

**RN213 --- Histórico local:** o pedido é armazenado em
`historicoCompras` e a inclusão local verifica o identificador para
evitar duplicidade.

**RN214 --- Limpeza após registro:** itens do checkout e seleção do
carrinho são removidos somente depois de a API confirmar o registro e
retornar `idCompra`.

**RN216 --- Crédito de selos:** o frontend não credita selo nesta
rotina; apenas recarrega os dados de fidelidade. O comentário atribui o
crédito ao Django após confirmação real do pagamento.

-   Confirmar a existência de `POST /compras/`, a autenticação exigida,
    as permissões e o formato exato de resposta, especialmente
    `idCompra`, `criado_em` e `status`.
-   Confirmar que o Django valida a existência dos produtos,
    quantidades, disponibilidade, preços atuais e total no servidor, sem
    confiar nos valores calculados no navegador.
-   Verificar como o cupom é associado à compra e consumido. O código
    valida o cupom pelo composable, mas não envia o código nem o valor
    do desconto no payload de compra apresentado.
-   Verificar se o endpoint registra a forma de pagamento e como o
    estado do pagamento é atualizado posteriormente. O código não
    integra gateway nem recebe confirmação bancária.
-   O PIX gerado é texto fictício local. Não há criação de cobrança PIX
    real, QR Code bancário, identificador de transação ou webhook neste
    componente.
-   O fluxo de cartão não demonstra autorização nem cobrança. O payload
    envia apenas `formaPagamento: 'cartao'`; dados resumidos do cartão,
    parcelas e juros permanecem no estado/histórico local.
-   Conferir a semântica de `juros` no contrato de
    `PagamentoCartao.vue`: neste componente, o valor é somado
    diretamente ao total como quantia, não como percentual.
-   Confirmar se o endpoint de validação de cupom devolve `tipo`,
    `codigo`, `titulo` e `descricao` e se a descrição segue o padrão
    textual que o parser do frontend reconhece.
-   Confirmar que a regra de crédito de selos ocorre no backend somente
    após pagamento confirmado, conforme comentário presente no
    componente.
-   Avaliar idempotência no servidor. A variável `compraRegistrada` e a
    verificação do histórico protegem o fluxo local após a resposta, mas
    não impedem duplicidade se a requisição chegar ao servidor e a
    resposta se perder antes de o navegador recebê-la.
-   Verificar se `removerItens(idsComprados)` remove apenas as
    unidades/linhas pretendidas e como trata produtos repetidos ou
    quantidades parciais.

### 17.13 Componente `CuponsGratisView.vue` --- carteira de cupons gratuitos

Este componente apresenta uma página dedicada aos cupons gratuitos
conquistados pelo cliente no programa de fidelidade da Padaria Martins.
Ele utiliza o composable `useFidelidade()` para obter as listas de
cupons disponíveis e utilizados, o estado de carregamento, possíveis
erros e a função de atualização.

#### 17.13.1 Integração com o composable de fidelidade

O componente desestrutura de `useFidelidade()` as propriedades
`cuponsDisponiveis`, `cuponsUtilizados`, `carregando`, `erro` e
`recarregar`.

A propriedade computada `totalCupons` soma o tamanho das listas de
cupons disponíveis e utilizados. Ao montar o componente, `onMounted()`
executa `recarregar()` para solicitar a atualização dos dados.

O botão de atualização do resumo também chama `recarregar()` e fica
desabilitado enquanto `carregando` estiver ativo. O ícone de atualização
recebe a classe `fa-spin` durante o carregamento.

#### 17.13.2 Cabeçalho, introdução e resumo

O cabeçalho apresenta um botão de retorno ao perfil, o identificador
"PROGRAMA DE FIDELIDADE", o título "Cupons Grátis", um texto de
apresentação e um ícone de presente. A função `voltar()` direciona o
usuário para `/perfil` por meio do Vue Router.

A seção introdutória explica que as recompensas são conquistadas ao
completar a cartela de selos. O resumo apresenta a quantidade total de
cupons registrados nas duas listas e oferece o controle para atualizar
os dados.

#### 17.13.3 Normalização de informações dos cupons

O componente utiliza funções auxiliares para aceitar diferentes nomes de
propriedades nos objetos recebidos:

-   **Título:** procura `titulo`, `nome`, `nome_premio` ou
    `premio.nome`; se nenhum estiver disponível, apresenta "Prêmio
    gratuito".
-   **Descrição:** procura `descricao`, `detalhes` ou
    `premio.descricao`; na ausência desses campos, apresenta uma
    mensagem padrão da Padaria Martins.
-   **Código:** utiliza `codigo` ou apresenta "Código não informado".
-   **Validade:** procura, nesta ordem, `validade`, `data_validade`,
    `validade_em`, `validadeAte`, `validade_ate`, `expires_at`,
    `expira_em`, `data_expiracao`, `dataExpiracao`, `valid_until` ou
    `expiracao`.
-   **Data de utilização:** procura `utilizadoEm`, `utilizado_em`,
    `data_utilizacao` ou `dataUtilizacao`.

A função `formatarData()` retorna "Não informada" quando não recebe um
valor, tenta converter o valor para `Date` e apresenta a data no padrão
brasileiro. Se a conversão não for válida, devolve o conteúdo original
convertido para texto.

#### 17.13.4 Cupons disponíveis

A seção "Disponíveis" apresenta a quantidade de cupons em aberto e, para
cada registro, um cartão com a identificação "PADARIA MARTINS", o estado
"Disponível", título, descrição, código, validade e, quando disponível,
data de criação (`criadoEm` ou `criado_em`).

Quando existe `cupom.codigo`, o cartão apresenta um botão para copiar o
código. A função `copiarCodigo()` utiliza
`navigator.clipboard.writeText()` e apresenta um alerta de sucesso. Se a
API de área de transferência falhar, apresenta um alerta contendo o
próprio código para que o usuário possa consultá-lo.

A orientação de retirada informa que o cliente deve apresentar o código
no atendimento da Padaria Martins para retirar o prêmio. Quando a lista
está vazia, a tela orienta o cliente a continuar juntando selos e
oferece um botão para acessar `/detalhes/carteira/selos`.

#### 17.13.5 Cupons utilizados

A seção "Já utilizados" apresenta a quantidade de registros e cartões
com estado "Utilizado", título, descrição, código e data de utilização.
Os cartões recebem uma apresentação visual diferenciada e informam que o
prêmio já foi resgatado e não está disponível para uma nova retirada.

Quando não há cupons utilizados, é apresentada uma mensagem informando
que o histórico ainda está vazio.

#### 17.13.6 Estados de carregamento e erro

-   Quando `carregando` está ativo e não há cupons registrados, a tela
    apresenta um indicador de carregamento e a mensagem "Buscando seus
    presentes...".
-   Quando existe `erro`, a tela apresenta uma mensagem de falha, o
    conteúdo do erro e o botão "Tentar novamente", que executa
    `recarregar()`.
-   Quando não há erro, a página apresenta normalmente as seções de
    cupons disponíveis e utilizados, inclusive seus estados vazios
    individuais.

A condição de carregamento considera a ausência de cupons totais. Assim,
uma atualização com registros já carregados pode manter os cartões
visíveis enquanto a solicitação está em andamento.

#### 17.13.7 Regras de negócio identificadas no componente

**RN217 --- Total de cupons:** a quantidade apresentada no resumo
corresponde à soma dos cupons disponíveis e utilizados fornecidos pelo
composable.

**RN218 --- Atualização inicial:** ao montar a página dedicada, o
componente solicita a atualização da carteira por meio de
`recarregar()`.

**RN219 --- Atualização manual:** o cliente pode solicitar nova consulta
pelo botão de atualização, que fica bloqueado durante o carregamento.

**RN220 --- Separação por situação:** os cupons recebidos em
`cuponsDisponiveis` são apresentados como disponíveis, enquanto os
recebidos em `cuponsUtilizados` são apresentados como utilizados.

**RN221 --- Cópia do código:** somente é oferecida a ação de cópia
quando o cupom possui a propriedade `codigo`.

**RN222 --- Orientação de resgate:** a tela orienta que o código de um
prêmio disponível seja apresentado no atendimento presencial da padaria.

**RN223 --- Histórico sem reutilização:** os cupons classificados como
utilizados são exibidos como prêmios já resgatados, sem ação de nova
utilização nesta tela.

**RN224 --- Navegação para selos:** quando não existem cupons
disponíveis, o atalho "Ver meus selos" direciona para
`/detalhes/carteira/selos`.

-   O componente não implementa a geração, concessão, validação ou
    utilização dos cupons; essas operações são delegadas ao composable e
    aos serviços que ele utiliza.
-   O código apresentado não comprova qual endpoint fornece as listas
    nem o formato definitivo dos objetos. Conferir a implementação de
    `useFidelidade()` e as respostas do backend.
-   A página dedicada não apresenta botão para consumir ou resgatar um
    cupom. O resgate presencial é descrito como orientação ao cliente,
    mas a validação operacional do código não está implementada neste
    componente.
-   A função de cópia utiliza diretamente `navigator.clipboard` e, em
    caso de falha, apresenta o código em um alerta. Diferentemente do
    componente genérico documentado a seguir, não há fallback com
    `document.execCommand('copy')` nem indicação visual temporária de
    "Copiado!".
-   O componente possui CSS próprio em `<style scoped>`, com adaptação
    para larguras de até 650 px e 360 px.
-   O código recebido não mostra a declaração da rota que renderiza este
    componente. Confirmar no Vue Router se ele é utilizado como página
    dedicada e como se relaciona com a aba de cupons de
    `DetalhesGeralView`.

**Limite da documentação:** esta subseção descreve o componente de
interface fornecido. O funcionamento interno do composable, as regras
efetivas de concessão e consumo, a persistência e as validações no
backend não são presumidos a partir desta tela.

### 17.14 Componente `DetalhesGeralView.vue` --- navegação geral de pedidos e carteira

Este componente implementa uma página genérica para as áreas "Meus
Pedidos" e "Minha Carteira". A categoria e a aba exibidas são
determinadas pelos parâmetros da rota, permitindo reutilizar a mesma
estrutura para diferentes seções do perfil do cliente.

#### 17.14.1 Configuração dos grupos e abas

O objeto `configuracoes` define dois grupos:

-   **`pedidos`:** apresenta o título "Meus Pedidos" e as abas
    Favoritos, Avaliados e Preparados.
-   **`carteira`:** apresenta o título "Minha Carteira" e as abas
    Cupons, Selos e Cartões.

Cada aba possui identificador, nome, descrição e classe de ícone. A
propriedade computada `grupo` verifica `route.params.grupo`; quando o
parâmetro não corresponde a um grupo configurado, utiliza `pedidos` como
padrão.

A propriedade `dadosAtuais` recupera as configurações do grupo ativo. A
propriedade `tipoAtual` verifica se `route.params.tipo` corresponde a
uma das abas do grupo e, caso contrário, seleciona a primeira aba.
`abaAtual` recupera os dados da aba selecionada.

A propriedade `ehCupons` identifica especificamente a combinação
`grupo === 'carteira'` e `tipoAtual === 'cupons'`. Somente nessa
condição a área de cupons é apresentada; as demais abas exibem o estado
genérico "Em breve".

#### 17.14.2 Navegação entre categorias

O cabeçalho apresenta um botão "Meu perfil", que direciona para
`/perfil`. A navegação das abas é construída com base no grupo atual.

A função `mudarAba(id)` trata a aba Selos de forma específica: quando o
grupo é `carteira` e o identificador é `selos`, direciona para
`/carteira/selos`. Para as demais abas, direciona para
`/detalhes/{grupo}/{id}`.

A interface indica a aba ativa por meio da classe `ativa` e do atributo
`aria-current="page"`. O cabeçalho e a identificação da seção são
atualizados conforme os dados do grupo e da aba selecionados.

#### 17.14.3 Integração com `useFidelidade()`

O componente utiliza `cupons`, `cuponsDisponiveis`, `cuponsUtilizados`,
`carregando`, `erro` e `recarregar` do composable `useFidelidade()`.

As propriedades computadas `quantidadeCupons`, `quantidadeDisponiveis` e
`quantidadeUtilizados` calculam, respectivamente, o total geral e as
quantidades de cada situação. A função `carregarCupons()` chama
`recarregar()` somente quando a aba atual corresponde a cupons.

A atualização é solicitada ao montar o componente. Além disso, são
registrados os eventos `focus`, `storage` e `cupons-atualizados` na
janela. Quando qualquer um deles ocorre, `atualizarCupons()` solicita
nova consulta, desde que a aba de cupons esteja ativa. No desmonte, os
três ouvintes são removidos.

#### 17.14.4 Apresentação de cupons disponíveis

Quando existem cupons disponíveis, a interface apresenta uma seção
"Prêmios disponíveis". Cada cartão pode exibir:

-   Ícone do cupom, utilizando `cupom.icone` ou o ícone padrão de
    ticket;
-   Situação "DISPONÍVEL";
-   Identificação "RECOMPENSA DOS SELOS";
-   Título e descrição, com textos alternativos quando os campos não
    existem;
-   Código do cupom;
-   Botão "Copiar código";
-   Data de recebimento, quando `cupom.criadoEm` estiver presente.

O botão de cópia fica desabilitado quando o cupom não possui código.
Quando o código corresponde a `copiadoCodigo`, o ícone e o texto do
botão mudam temporariamente para indicar "Copiado!".

#### 17.14.5 Apresentação de cupons utilizados

Quando existem cupons utilizados, a interface apresenta a seção "Cupons
utilizados", com cartões diferenciados visualmente. Cada cartão mostra o
estado "JÁ UTILIZADO", título, descrição, código e, quando disponível, a
data `utilizadoEm`.

A seção é apresentada somente quando a quantidade de cupons utilizados é
maior que zero. Portanto, se houver cupons no total, mas nenhum
utilizado, a área de histórico não é renderizada.

#### 17.14.6 Cópia do código e atualização visual

A função `copiarCodigo(codigo)` tenta primeiro utilizar
`navigator.clipboard.writeText()` quando a API existe e
`window.isSecureContext` é verdadeiro.

Se essas condições não forem atendidas, cria temporariamente um elemento
`textarea`, seleciona o conteúdo e executa
`document.execCommand('copy')`. Se a operação falhar, lança um erro e
apresenta uma mensagem solicitando que o usuário tente novamente.

#### 17.14.7 Estados de interface

Na aba de cupons, o componente apresenta os seguintes estados:

-   **Carregamento inicial:** quando `carregando` está ativo e não
    existem cupons, apresenta indicador de carregamento e mensagem de
    busca.
-   **Erro sem dados:** quando existe `erro` e não há cupons, apresenta
    mensagem de falha e botão para tentar novamente.
-   **Com cupons:** quando `quantidadeCupons` é maior que zero,
    apresenta as seções de cupons disponíveis e utilizados conforme suas
    respectivas quantidades.
-   **Carteira vazia:** quando não há cupons, não há carregamento e não
    há erro, apresenta orientação para completar a cartela de 10 selos e
    botão para acessar `/carteira/selos`.

Nas abas que não são cupons, apresenta uma mensagem informando que a
área está sendo preparada e um botão para retornar ao perfil. O código
recebido importa `@/assets/css/detalhesView.css`; portanto, a
apresentação visual detalhada depende também dessa folha de estilos
externa, cujo conteúdo não foi incluído neste envio.

#### 17.14.8 Regras de negócio identificadas no componente

**RN225 --- Grupo padrão:** quando o parâmetro de grupo da rota não
corresponde a `pedidos` ou `carteira`, o componente utiliza `pedidos`
como grupo padrão.

**RN226 --- Aba padrão:** quando o tipo da rota não corresponde a uma
aba do grupo selecionado, a primeira aba configurada para o grupo é
utilizada.

**RN227 --- Atualização condicionada à aba:** a consulta de cupons
somente é executada quando a combinação de rota representa
`carteira/cupons`.

**RN228 --- Atualização por eventos:** enquanto o componente estiver
montado, os eventos `focus`, `storage` e `cupons-atualizados` solicitam
atualização dos cupons quando a aba correspondente estiver ativa.

**RN229 --- Navegação especial para selos:** a aba Selos da carteira
direciona para `/carteira/selos`; as demais abas usam o padrão
`/detalhes/{grupo}/{id}`.

**RN230 --- Cópia com fallback:** a cópia utiliza a API Clipboard em
contexto seguro e tenta `document.execCommand('copy')` como alternativa.

**RN231 --- Confirmação temporária de cópia:** após copiar com sucesso,
o botão indica "Copiado!" por dois segundos.

**RN232 --- Limpeza de recursos:** os ouvintes de janela e o
temporizador de cópia são removidos no ciclo de desmontagem do
componente.

**RN233 --- Abas ainda não implementadas:** Favoritos, Avaliados,
Preparados, Selos e Cartões são configurados na navegação, mas, neste
componente, somente a aba Cupons possui conteúdo específico; as demais
exibem uma mensagem genérica ou encaminham para a rota própria de Selos.

-   Confirmar no Vue Router quais rotas utilizam `DetalhesGeralView` e
    quais utilizam a página dedicada `CuponsGratisView`. O código dos
    componentes, isoladamente, não comprova que ambos estejam ativos nem
    define qual deles é o destino oficial da navegação.
-   Verificar se `/detalhes/carteira/cupons` é a rota associada à aba
    genérica e se `/detalhes/carteira/selos` é um endereço válido, pois
    o componente também direciona Selos para `/carteira/selos` em outra
    ação.
-   Conferir a consistência dos nomes de propriedades de datas: este
    componente utiliza diretamente `criadoEm` e `utilizadoEm`, enquanto
    `CuponsGratisView` aceita vários aliases, inclusive `criado_em` e
    `utilizado_em`.
-   Conferir se `cupons` representa a união das listas disponíveis e
    utilizadas, pois o total é calculado pelo tamanho de `cupons` neste
    componente, enquanto a página dedicada soma diretamente os tamanhos
    das duas listas.
-   O evento `storage` não é disparado pelo navegador na mesma aba que
    realiza a alteração do armazenamento; a atualização na própria aba
    depende de `cupons-atualizados` ou de outra chamada explícita a
    `recarregar()`.
-   O componente importa uma folha de estilos externa que não foi
    fornecida. Não é possível documentar suas regras CSS específicas com
    base apenas no script e no template recebidos.
-   O código não mostra operações de concessão, validação ou consumo de
    cupons; essas responsabilidades permanecem fora do componente.

**Limite da documentação:** esta subseção descreve a lógica presente em
`DetalhesGeralView.vue`. A existência das rotas, o conteúdo da folha
`detalhesView.css`, as operações do composable e o comportamento do
backend precisam ser conferidos em seus respectivos arquivos.

------------------------------------------------------------------------

#### 17.15. Componente `EncomendaOpcoes.vue` --- seleção de produtos para encomenda

##### 17.15.1 Objetivo e escopo

O componente apresenta o catálogo de produtos destinado à montagem de
uma encomenda personalizada. O cliente pode pesquisar produtos pelo
nome, selecionar uma categoria, adicionar ou retirar unidades e
acompanhar a quantidade e o valor total do carrinho temporário. A
seleção é mantida no `localStorage` sob a chave `encomenda` e pode ser
encaminhada para a rota nomeada `CheckoutEncomenda`.

O componente utiliza `useProducts()` para obter a lista de produtos e
carregá-la conforme a categoria, `CategoryBar` para a navegação por
categorias e a folha de estilos `@/assets/css/encomendaOpcoes.css`.

##### 17.15.2 Estados e carregamento inicial

São mantidos os seguintes estados reativos:

-   `categoriaSelecionada`: começa como string vazia, representando a
    consulta sem filtro de categoria.
-   `termoBusca`: texto digitado no campo de pesquisa.
-   `carrinhoTemp`: lista local dos produtos selecionados e suas
    quantidades.

Ao montar, o componente executa `carregarCarrinho()` e
`carregarProdutos("")`. Assim, tenta recuperar a encomenda anteriormente
salva e solicita inicialmente todos os produtos.

Um `watch` observa `categoriaSelecionada` e chama
`carregarProdutos(categoria || "")` sempre que a categoria muda. A
pesquisa por texto não realiza uma nova requisição: ela filtra
localmente a lista que já está em `produtos.value`.

##### 17.15.3 Persistência e normalização do carrinho temporário

`carregarCarrinho()` lê `localStorage.getItem("encomenda")`. O conteúdo
é convertido de JSON e somente é aceito como lista quando
`Array.isArray(dados)` é verdadeiro. Cada item é copiado e recebe uma
quantidade normalizada por `Math.max(1, Number(item.qtd) || 1)`. JSON
inválido ou qualquer exceção faz o carrinho começar vazio.

`salvarCarrinho()` serializa `carrinhoTemp.value` e grava o resultado
novamente na chave `encomenda`. Se a gravação falhar, apresenta um
`alert` informando que não foi possível salvar a encomenda.

A persistência é local ao navegador. O componente não envia as seleções
ao servidor nesta etapa; o envio ou a validação posterior depende do
checkout.

##### 17.15.4 Inclusão, remoção e quantidade

A função `ajustarQtd(produto, delta)` localiza o produto no carrinho
comparando `idProduto` como string, o que permite comparar
identificadores com tipos diferentes.

-   Se o produto já estiver no carrinho, soma `delta` à quantidade
    atual.
-   Se a nova quantidade for menor ou igual a zero, remove o produto da
    lista.
-   Se a nova quantidade permanecer positiva, atualiza o campo `qtd`.
-   Se o produto ainda não estiver no carrinho, somente o adiciona
    quando `delta > 0`, copiando seus dados e definindo `qtd: 1`.

Depois da alteração, chama `salvarCarrinho()`. `getQtdNoCarrinho(id)`
retorna a quantidade encontrada ou zero e é utilizado para exibir o
seletor, destacar cartões já selecionados e desabilitar a ação de
diminuir quando a quantidade é zero.

##### 17.15.5 Pesquisa, imagens e apresentação de produtos

`produtosFiltrados` normaliza o termo digitado com `trim()` e
`toLocaleLowerCase("pt-BR")`, e compara o texto com o nome de cada
produto também em minúsculas. A busca considera somente `produto.nome`;
não pesquisa descrição, ingredientes ou categoria.

A função `getImageUrl(imagem)` aceita diretamente caminhos HTTP ou
HTTPS. Para nomes/caminhos locais, procura uma chave em
`import.meta.glob("@/assets/img/*", { eager: true, import: "default" })`
cujo nome de arquivo final corresponda ao valor recebido. Se não
encontrar imagem, o template apresenta um espaço reservado com ícone de
pão.

Cada cartão exibe nome, uma descrição textual fixa, preço formatado em
padrão brasileiro e controles de quantidade. O componente usa
`loading="lazy"` nas imagens de produtos.

##### 17.15.6 Totais e encaminhamento ao checkout

`totalItens` soma as quantidades de todos os itens. `valorTotal` soma
`preco * qtd` para cada produto. `formatarPreco()` utiliza
`toLocaleString("pt-BR")` com duas casas decimais.

O resumo do carrinho aparece no cabeçalho e em uma barra flutuante
quando `totalItens > 0`. `irParaCheckout()` impede a navegação quando a
lista está vazia, apresentando um alerta. Caso haja produtos, salva
novamente o carrinho e navega para `{ name: "CheckoutEncomenda" }`.

O botão "Voltar" utiliza `router.back()`. A barra flutuante e o botão do
cabeçalho levam ao mesmo checkout.

##### 17.15.7 Estados de interface e acessibilidade

Quando a busca não encontra produtos, o componente apresenta a mensagem
"Nenhum produto encontrado", orienta a tentar outro nome ou categoria e
oferece a ação "Limpar busca". O botão de limpar o campo também aparece
junto à pesquisa quando existe texto digitado.

Os controles de quantidade possuem rótulos acessíveis com o nome do
produto; o botão de diminuir é desabilitado quando não há unidades
selecionadas. O botão de checkout do cabeçalho possui `aria-label`, e o
selo visual indica que o produto já foi adicionado.

##### 17.15.8 Regras de negócio identificadas

**RN234 --- Carrinho separado de compra comum:** a seleção da encomenda
é armazenada na chave `encomenda`, distinta de outras chaves de carrinho
que possam existir no projeto.

**RN235 --- Quantidade mínima recuperada:** ao carregar dados salvos,
cada item recebe quantidade mínima igual a uma unidade.

**RN236 --- Identificação de produto:** a correspondência de itens no
carrinho é feita pelo campo `idProduto`, comparado como string.

**RN237 --- Remoção por quantidade:** reduzir a quantidade a zero ou
menos remove o produto do carrinho temporário.

**RN238 --- Persistência após ajuste:** toda inclusão, alteração ou
remoção de quantidade aciona a gravação do carrinho no `localStorage`.

**RN239 --- Busca local por nome:** o campo de pesquisa filtra os
produtos já carregados e considera somente o nome, sem pesquisar no
servidor.

**RN240 --- Checkout exige itens:** a navegação para `CheckoutEncomenda`
é bloqueada quando não há produtos selecionados.

**RN241 --- Valor calculado no frontend:** o resumo é calculado a partir
dos preços e quantidades presentes na lista local; o código apresentado
não comprova que esses valores sejam validados pelo backend no checkout.

-   Conferir `CategoryBar.vue` para identificar os valores exatos
    emitidos por `v-model` e sua correspondência com as categorias do
    backend.
-   Conferir `CheckoutEncomenda.vue` para verificar como a chave
    `encomenda` é lida, validada e enviada ao servidor.
-   Verificar se o checkout limpa a chave `encomenda` após a conclusão
    ou cancelamento do fluxo.
-   Confirmar se `preco` é sempre numérico e se o backend recalcula os
    valores, evitando confiar apenas no conteúdo do `localStorage`.
-   Verificar se nomes de imagens locais correspondem aos arquivos
    existentes em `@/assets/img/*`.
-   A descrição apresentada em cada cartão é fixa e não utiliza um campo
    descritivo do produto.
-   O código não apresenta tratamento visual próprio para falha no
    carregamento de produtos; esse comportamento pode estar implementado
    em `useProducts()` ou em componentes externos.

**Limite da documentação:** a seção descreve o componente e seu template
recebidos. O comportamento do composable, do componente de categorias,
das rotas e do checkout depende da inspeção dos respectivos arquivos.

#### 17.16. Componente `EncomendaView.vue` --- página de apresentação de encomendas

##### 17.16.1 Objetivo e escopo

Este componente funciona como uma landing page de apresentação do fluxo
de encomendas. Sua função principal é explicar a proposta visual da
experiência e oferecer chamadas para iniciar a montagem de uma
encomenda. Não carrega produtos nem mantém carrinho próprio.

A função `irParaEncomenda()` navega para o caminho `/encomenda-opcoes`.
O mesmo destino é utilizado pelo botão principal e pelo botão de ação no
rodapé.

##### 17.16.2 Estrutura visual

A página é composta por:

-   Cabeçalho com marca textual "SABOR --- CONFEITARIA ARTESANAL" e
    mensagens institucionais.
-   Área principal com título "Pequenos momentos. Grandes sabores.",
    texto de apresentação e chamada para montar a encomenda.
-   Blocos de benefícios que destacam produção artesanal, caráter
    especial e seleção de ingredientes.
-   Área visual com imagem remota de bolo artesanal, camada de
    sobreposição, etiqueta "FEITO À MÃO / COM CARINHO", cartão flutuante
    e elemento circular decorativo em SVG.
-   Rodapé com identificação da experiência e nova chamada para a área
    de encomendas.

A imagem principal é carregada de uma URL externa do Unsplash e recebe
`fetchpriority="high"`. Os elementos decorativos são marcados com
`aria-hidden="true"` quando não fornecem conteúdo funcional.

O componente depende de `useRouter()` do Vue Router e da folha
`@/assets/css/encomendaLanding.css`, importada como estilo scoped. O
código não contém integração com API, autenticação, validação de
formulário ou persistência.

##### 17.16.4 Regras de negócio identificadas

**RN242 --- Entrada do fluxo:** os botões de ação da landing page
direcionam para `/encomenda-opcoes`.

**RN243 --- Página de apresentação:** a landing page não adiciona
produtos nem cria uma encomenda; essas operações pertencem à página de
opções e ao checkout.

-   Confirmar no Vue Router se `/encomenda-opcoes` está registrado e
    associado ao componente de seleção de produtos.
-   Conferir `encomendaLanding.css` para documentar responsividade,
    animações e regras visuais específicas.
-   A marca exibida no cabeçalho desta página é "SABOR --- CONFEITARIA
    ARTESANAL", enquanto outras telas fornecidas identificam o projeto
    como Padaria Martins. Confirmar se essa diferença é intencional ou
    se o texto é provisório.
-   A imagem principal depende de um endereço externo; sua
    disponibilidade depende do serviço remoto e da conexão do usuário.


#### 17.17. Componente `HomeView.vue` --- página inicial e produtos em destaque

##### 17.17.1 Objetivo e escopo

A página inicial apresenta a identidade da padaria, atalhos para
categorias, uma seleção dinâmica de produtos em destaque, uma chamada
para realizar pedidos, a área de promoções e a apresentação
institucional. Os dados de produtos são obtidos por `useProducts()` e
carregados quando o componente é montado.

O componente utiliza `ProductCard`, `Promocoes`, `SobreNos` e os
componentes `Swiper` e `SwiperSlide` para montar o carrossel de
produtos.

##### 17.17.2 Categorias e navegação

A lista de atalhos é definida localmente com quatro categorias e seus
ícones:

-   Pães;
-   Doces;
-   Salgados;
-   Bebidas.

`irParaCategoria(categoria)` direciona para `/menu` com o parâmetro de
consulta `categoria`. `irParaMenu()` direciona para `/menu` sem
parâmetro. Os botões "Conheça nosso menu", "Ver todos" e "Fazer meu
pedido" utilizam a navegação geral para o menu; os cartões de categoria
usam a navegação com categoria.

##### 17.17.3 Conversão e preparação dos dados

`converterNumero(valor)` converte valores nulos, indefinidos ou vazios
em zero. Para os demais valores, substitui vírgula decimal por ponto e
utiliza `Number()`. Se o resultado não for finito, retorna zero.

A propriedade computada `produtosDestaques` primeiro verifica se
`produtos.value` é uma lista. Para cada produto, cria uma cópia e
normaliza três indicadores:

-   `quantidadeComprada`: busca o primeiro campo disponível entre
    `quantidade_vendida`, `total_vendido`, `quantidade_comprada`,
    `total_compras`, `numero_vendas`, `quantidade_vendas`, `vendas` e
    `compras`.
-   `notaOrdenacao`: busca a primeira informação disponível entre
    `avaliacao`, `media_avaliacoes`, `media_avaliacao` e `nota_media`.
-   `quantidadeAvaliacoes`: busca o primeiro campo disponível entre
    `quantidade_avaliacoes`, `total_avaliacoes` e `numero_avaliacoes`.

Os campos são tratados por encadeamento com `??`; portanto, um valor
zero existente é preservado e não faz a função avançar para o próximo
alias.

##### 17.17.4 Critérios de seleção e ordenação dos destaques

A seleção segue três níveis, nesta ordem:

1.  **Produtos com compras registradas:** filtra produtos com
    `quantidadeComprada > 0` e ordena por quantidade comprada
    decrescente. Em caso de empate, usa nota média decrescente e,
    depois, quantidade de avaliações decrescente. Retorna no máximo
    sete.
2.  **Produtos avaliados:** se não houver produtos com compras
    registradas, filtra notas maiores que zero e menores ou iguais a
    cinco. Ordena por nota decrescente e, em caso de empate, por
    quantidade de avaliações decrescente. Retorna no máximo sete.
3.  **Catálogo como alternativa:** se não houver compras nem avaliações
    válidas, retorna os primeiros sete produtos da lista original, sem
    ordenação adicional.

Assim, a área de destaques não representa necessariamente apenas os
produtos mais vendidos: ela pode apresentar os mais avaliados ou, na
ausência desses indicadores, os primeiros itens do catálogo.

##### 17.17.5 Carrossel e seções da página

Quando `produtosDestaques` possui itens, o Swiper apresenta o carrossel
com paginação clicável e reprodução automática a cada 3.500
milissegundos. A reprodução não é desativada após interação e pausa
quando o ponteiro está sobre o carrossel.

A quantidade de cartões visíveis varia por largura de tela: começa em
1,35 slides, aumenta em breakpoints a partir de 360, 480, 768 e 1100
pixels, chegando a quatro slides na maior faixa. O espaçamento entre
cartões também muda conforme o breakpoint.

Quando não existem produtos, a página apresenta uma mensagem de
preparação do catálogo. Abaixo do carrossel, o template inclui uma seção
de frase institucional, o componente `Promocoes` e o componente
`SobreNos`.

No `onMounted`, o componente aguarda `carregarProdutos()`. As categorias
são constantes locais; os produtos em destaque dependem dos dados
retornados pelo composable. Swiper utiliza os módulos `Pagination` e
`Autoplay`, com importação dos estilos-base e de paginação.

##### 17.17.7 Regras de negócio identificadas

**RN244 --- Carregamento da página inicial:** a lista de produtos é
solicitada ao montar o componente.

**RN245 --- Prioridade de vendas:** produtos com quantidade comprada
maior que zero têm prioridade na seleção de destaques.

**RN246 --- Desempate dos mais vendidos:** em igualdade de vendas, a
ordenação considera nota média e quantidade de avaliações, ambas em
ordem decrescente.

**RN247 --- Alternativa por avaliações:** sem produtos com compras
registradas, são priorizados produtos com nota maior que zero e até
cinco.

**RN248 --- Limite de destaques:** cada estratégia retorna no máximo
sete produtos.

**RN249 --- Catálogo como fallback:** sem dados de vendas ou avaliações
válidos, são exibidos os primeiros sete produtos recebidos.

**RN250 --- Categorias encaminham filtro:** o atalho de categoria envia
seu nome por query string para `/menu`.

-   Conferir `useProducts()` e o backend para identificar quais campos
    de vendas e avaliações são realmente retornados e qual deles é o
    campo oficial.
-   Verificar se os indicadores de vendas representam quantidades
    agregadas confiáveis e se são atualizados após compras.
-   Conferir se a nota média está em escala de zero a cinco, pois esse
    limite é utilizado para selecionar produtos avaliados.
-   Verificar a compatibilidade entre os nomes de categoria da página
    inicial e os valores aceitos por `CategoryBar` e pelo endpoint de
    produtos.
-   Conferir `ProductCard.vue`, `Promocoes.vue` e `SobreNos.vue` para
    documentar seus comportamentos internos.
-   Conferir `home-view.css` para regras de layout, responsividade e
    apresentação.
-   O código não implementa paginação ou carregamento incremental dos
    produtos para a seleção de destaques.

**Limite da documentação:** a lógica de seleção é comprovada pelo código
Vue fornecido. A origem e a semântica dos indicadores de vendas e
avaliações dependem do composable e do backend.

#### 17.18. Componente `LoginView.vue` --- autenticação do cliente

##### 17.18.1 Objetivo e escopo

O componente implementa o formulário de entrada da conta do cliente.
Solicita e-mail e senha, envia as credenciais ao endpoint de login da
API, armazena o token retornado e direciona o usuário para `/menu`.
Também oferece navegação para `/cadastro`.

A URL-base é obtida de `VITE_API_BASE_URL`; quando a variável não está
definida, utiliza `http://127.0.0.1:8000/api`. As barras finais são
removidas antes da montagem do endpoint.

##### 17.18.2 Estados do formulário

O componente mantém:

-   `email`: endereço informado pelo usuário;
-   `senha`: senha digitada;
-   `erro`: mensagem de validação ou falha;
-   `mostrarSenha`: controla se a senha é exibida como texto;
-   `carregando`: impede envios simultâneos e controla a apresentação do
    botão.

O campo de e-mail utiliza `type="email"`, `autocomplete="email"` e
`required`. A senha utiliza `autocomplete="current-password"` e alterna
entre `password` e `text`. Os dois campos ficam desabilitados durante a
requisição.

##### 17.18.3 Envio das credenciais

`fazerLogin()` limpa a mensagem de erro e normaliza o e-mail com
`trim()`. Se e-mail ou senha estiverem vazios, apresenta a mensagem
"Preencha seu email e sua senha.". Se já houver uma requisição em
andamento, a função retorna sem iniciar outra.

A requisição é feita por `fetch()` para `POST {baseUrl}/login/`, com
cabeçalho `Content-Type: application/json` e corpo JSON contendo `email`
e `password`.

A resposta é interpretada como JSON; se a conversão falhar, o componente
utiliza um objeto vazio. Quando `response.ok` é falso, mostra a primeira
mensagem disponível em `data.detail`, `data.message` ou a mensagem
genérica de credenciais incorretas.

##### 17.18.4 Token e navegação após sucesso

Em uma resposta HTTP bem-sucedida, o componente procura o token em
`data.access` ou, como alternativa, `data.token`. Se nenhum dos dois
existir, apresenta a mensagem "O servidor não retornou um token de
acesso." e não navega.

Quando existe token, grava seu valor em `localStorage` sob a chave
`token` e direciona para `/menu`.

Erros de conexão ou execução são registrados no console e apresentados
ao usuário como "Não foi possível conectar ao servidor.". O bloco
`finally` sempre redefine `carregando` para falso.

A função `irParaCadastro()` direciona para `/cadastro`.

##### 17.18.5 Interface e acessibilidade

A tela contém cabeçalho de marca, apresentação institucional, imagem
local `/img/historia.jpeg`, formulário de autenticação e rodapé. A
mensagem de erro é renderizada com `role="alert"`. O botão de exibição
da senha informa sua ação por `aria-label` e expõe o estado com
`aria-pressed`.

O botão de envio muda o texto para "Aguarde..." durante a requisição e
utiliza um ícone de carregamento. A folha `@/assets/css/loginView.css`
controla a apresentação visual.

##### 17.18.6 Regras de negócio identificadas

**RN251 --- Campos obrigatórios:** o envio é bloqueado quando o e-mail
normalizado ou a senha estão vazios.

**RN252 --- E-mail normalizado:** espaços no início e no fim do e-mail
são removidos antes do envio.

**RN253 --- Proteção contra envio duplicado:** uma nova tentativa é
ignorada enquanto `carregando` estiver ativo.

**RN254 --- Contrato de autenticação:** o frontend envia `email` e
`password` por `POST` para `/login/`.

**RN255 --- Formatos de token aceitos:** o componente reconhece `access`
ou `token` na resposta JSON.

**RN256 --- Persistência do token:** o token é armazenado em
`localStorage` com a chave `token`.

**RN257 --- Destino após autenticação:** após receber um token, o
componente direciona para `/menu`.

**RN258 --- Falha sem token:** uma resposta bem-sucedida sem `access` ou
`token` não é considerada suficiente para continuar a navegação.

-   Conferir o endpoint `/login/`, o formato de credenciais e a
    estrutura real da resposta no backend.
-   Confirmar se o servidor retorna `access`, `token` ou ambos e se
    existe também token de atualização.
-   Verificar onde o token armazenado em `localStorage` é lido, anexado
    às requisições e removido no logout.
-   Conferir se as rotas protegidas verificam a validade do token e se o
    backend impõe autenticação e autorização em cada endpoint.
-   A gravação em `localStorage` não comprova, por si só, que a sessão
    seja válida ou que o usuário possua permissões específicas.
-   Avaliar a estratégia de armazenamento de credenciais e tokens
    conforme os requisitos de segurança do projeto; o componente
    apresentado utiliza armazenamento acessível por JavaScript.
-   Conferir se `/cadastro` está registrado e se a imagem
    `/img/historia.jpeg` existe no diretório público.
-   A folha `loginView.css` não foi fornecida.

**Limite da documentação:** a seção descreve o fluxo implementado no
cliente. A validação das credenciais, a emissão e a expiração do token,
a autorização e a proteção efetiva das rotas dependem do backend e dos
demais mecanismos de autenticação.

#### 17.19. Componente `MenuView.vue` --- cardápio, categorias e pesquisa

##### 17.19.1 Objetivo e escopo

O componente apresenta o cardápio de produtos em uma grade, com
cabeçalho, filtro por categoria e pesquisa pelo nome do produto. Utiliza
`MenuHeader`, `CategoryBar`, `ProductCard` e o composable
`useProducts()`.

O estado inicial de `categoriaSelecionada` é `"Todos os produtos"`. O
termo de pesquisa começa vazio.

##### 17.19.2 Carregamento e categoria inicial por rota

Ao montar, o componente consulta `route.query.categoria`. Se o parâmetro
for uma string não vazia, atribui seu conteúdo a `categoriaSelecionada`;
caso contrário, chama `carregarProdutos()` sem categoria explícita.

Um `watch` acompanha `categoriaSelecionada` e chama
`atualizarCategoria(categoria)`, que aguarda
`carregarProdutos(categoria)`. Dessa forma, a categoria escolhida pelo
usuário ou recebida pela query string determina a consulta de produtos.

O código não observa alterações posteriores em `route.query.categoria`
enquanto o componente permanece montado; a leitura do parâmetro ocorre
no `onMounted`.

##### 17.19.3 Pesquisa e filtragem

`listaFiltrada` garante que a fonte seja uma lista e normaliza o termo
de busca com `trim()` e `toLocaleLowerCase("pt-BR")`. Para cada produto,
compara o texto com `produto.nome`, também convertido para minúsculas.

A pesquisa é local e não chama diretamente a API. Ela atua sobre os
produtos atualmente disponíveis em `produtos.value`, que já podem ter
sido limitados pelo filtro de categoria aplicado em
`carregarProdutos()`.

##### 17.19.4 Apresentação e estados vazios

A página exibe `MenuHeader`, área de pesquisa, `CategoryBar`,
identificação da categoria selecionada e quantidade de produtos
encontrados.

Quando existem resultados, cada produto é apresentado por `ProductCard`,
usando `idProduto` como chave e passando o objeto completo pela
propriedade `produto`.

Quando não há resultados, apresenta uma mensagem de ausência de produtos
e orientação para alterar a busca ou a categoria. O botão "Limpar busca"
é exibido somente quando há termo digitado e limpa apenas `termoBusca`;
não altera a categoria selecionada.

##### 17.19.5 Regras de negócio identificadas

**RN259 --- Categoria padrão:** o estado inicial da categoria é
`"Todos os produtos"`.

**RN260 --- Categoria via URL:** um parâmetro `categoria` textual e não
vazio na query da rota é utilizado como categoria inicial.

**RN261 --- Carregamento por categoria:** alterações de
`categoriaSelecionada` provocam uma chamada a
`carregarProdutos(categoria)`.

**RN262 --- Pesquisa local:** a busca considera o nome do produto, sem
executar uma nova requisição por texto.

**RN263 --- Filtro combinado:** a pesquisa textual atua sobre a lista já
carregada para a categoria atual.

**RN264 --- Limpeza da pesquisa:** a ação de limpar remove o termo
digitado, mas preserva a categoria selecionada.

-   Conferir `CategoryBar.vue` para verificar os valores emitidos e a
    compatibilidade com o parâmetro de query usado pela página inicial.
-   Verificar se a atribuição da categoria inicial via query aciona o
    `watch` como esperado e se não há chamadas duplicadas de
    carregamento.
-   Confirmar se o backend filtra por categoria ou se o composable
    realiza o filtro localmente.
-   Conferir `ProductCard.vue` e `MenuHeader.vue` para documentar as
    funcionalidades internas desses componentes.
-   A seção não apresenta um estado explícito de carregamento nem uma
    mensagem específica de falha da API; esses estados podem estar
    encapsulados em `useProducts()`.
-   Conferir `menuView.css` para registrar responsividade e detalhes
    visuais, pois o conteúdo da folha não foi incluído neste envio.

**Limite da documentação:** o comportamento descrito corresponde ao
script e ao template enviados. O contrato de categorias, a consulta de
produtos e o tratamento de erros dependem de `useProducts()` e do
backend.

------------------------------------------------------------------------

#### 17.20. Componente `MeuPixView.vue` --- tela demonstrativa de PIX

##### 17.20.1 Objetivo e escopo

O componente apresenta uma interface ilustrativa de pagamento via PIX,
identificada explicitamente como ambiente de demonstração. O próprio
texto da tela informa que o QR Code e o código exibidos não representam
uma cobrança PIX real e não movimentam dinheiro.

A página utiliza `useRouter()` para retornar ao perfil, importa
`@/assets/css/meu-pix-view.css` e mantém somente estados locais para o
indicador de cópia e o valor ilustrativo. Não há chamada à API, criação
de cobrança, consulta de transação ou confirmação de pagamento no código
fornecido.

##### 17.20.2 Código e QR Code ilustrativos

`codigoPix` é uma constante com o texto
`DEMONSTRACAO-PIX-NAO-VALIDO-PARA-PAGAMENTO-PADARIA-MARTINS`. O template
apresenta esse conteúdo em uma caixa de texto e oferece um botão para
copiá-lo.

O QR Code é desenhado diretamente em SVG, com padrões geométricos
decorativos. Seu atributo acessível `aria-label` esclarece que se trata
de ilustração decorativa não válida para pagamento. A interface também o
identifica visualmente como "QR CODE ILUSTRATIVO".

Portanto, não existe neste componente um payload PIX válido nem um QR
Code gerado por instituição financeira ou provedor de pagamento.

##### 17.20.3 Cópia do código

`copiarCodigo()` tenta executar
`navigator.clipboard.writeText(codigoPix)`. Quando a operação é
concluída, define `copiado` como verdadeiro e agenda sua redefinição
para falso após 2.500 milissegundos. Durante esse intervalo, o botão
altera o ícone e o texto para indicar que o código foi copiado.

Se a API de área de transferência falhar, o erro é registrado no console
e um `alert` informa que não foi possível copiar o código naquele
navegador. Não há fallback por seleção manual ou `document.execCommand`.

##### 17.20.4 Valor ilustrativo

`valorDemonstracao` começa com o texto `"25,00"`. `valorFormatado`
apenas concatena o prefixo `R$` ao conteúdo atual. O campo usa
`v-model`, `type="text"` e `inputmode="decimal"`.

A edição do campo altera somente o valor mostrado na interface. O
template reforça que modificar esse valor não gera uma cobrança. O
código não converte o valor para número, não valida formato decimal e
não o associa ao código demonstrativo.

##### 17.20.5 Navegação e informações apresentadas

A função `voltar()` direciona diretamente para `/perfil`. A tela
apresenta como beneficiário textual "Padaria Martins", o valor
ilustrativo editável e o status "Demonstração". Esses dados são
conteúdos estáticos ou locais, não informações obtidas de uma transação.

##### 17.20.6 Regras de negócio identificadas

**RN265 --- PIX apenas demonstrativo:** o código e o QR Code exibidos
não constituem cobrança real e não movimentam dinheiro.

**RN266 --- Código fixo de demonstração:** o conteúdo copiável é uma
constante textual definida no frontend.

**RN267 --- Cópia temporariamente confirmada:** após a cópia
bem-sucedida, a interface exibe confirmação por 2.500 milissegundos.

**RN268 --- Valor sem cobrança:** o valor pode ser editado na tela, mas
não é enviado a qualquer serviço de pagamento.

**RN269 --- Retorno ao perfil:** o botão de retorno navega para
`/perfil`.

-   Confirmar no Vue Router se `/detalhes/carteira/pix` está associado a
    este componente, pois esse é o caminho listado no menu de perfil
    fornecido.
-   Conferir `meu-pix-view.css` para registrar responsividade e detalhes
    visuais.
-   Se a tela vier a ser convertida em fluxo real, será necessário
    documentar separadamente a integração com um provedor de pagamento,
    geração de cobrança, QR Code dinâmico, identificador da transação,
    expiração e confirmação do pagamento. Nada disso está implementado
    no código apresentado.
-   O valor é texto livre e não possui validação; o formato pode ser
    alterado para conteúdos que não representem valores monetários.
-   A cópia depende de `navigator.clipboard`, cuja disponibilidade pode
    variar conforme navegador e contexto de segurança.

**Limite da documentação:** a implementação fornecida é explicitamente
demonstrativa. Não deve ser descrita como funcionalidade de pagamento
PIX real.

#### 17.21. Componente `NovamenteView.vue` --- produtos comprados anteriormente

##### 17.21.1 Objetivo e escopo

A página apresenta produtos encontrados no histórico local de compras
para facilitar uma nova compra. O histórico é lido da chave
`historicoCompras` no `localStorage`. Os produtos dos pedidos são
reunidos em uma lista sem duplicatas, e cada cartão oferece o componente
`ComprarNovamente` para executar a ação de recompra.

O componente também normaliza diferentes formatos de imagem, tenta
fontes alternativas quando uma imagem falha e oferece retorno ao
histórico anterior ou ao perfil.

##### 17.21.2 Carregamento do histórico

Os estados principais são `pedidos`, `carregando` e `tentativasImagem`.
`carregarPedidos()` ativa o estado de carregamento, lê
`historicoCompras`, interpreta o conteúdo como JSON e aceita os dados
somente quando são uma lista. Se não houver conteúdo, o valor padrão é
uma lista vazia.

Se ocorrer erro de leitura ou parse, registra a falha no console e
define `pedidos` como lista vazia. O bloco `finally` encerra o estado de
carregamento. A função é chamada no `onMounted`.

O código não faz uma requisição à API para obter o histórico: a fonte
utilizada diretamente nesta tela é o armazenamento local do navegador.

##### 17.21.3 Normalização de URLs de imagem

A URL-base da API vem de `VITE_API_BASE_URL`, com fallback para
`http://127.0.0.1:8000/api`. `API_ORIGIN` é derivada removendo o sufixo
`/api`.

O glob
`import.meta.glob("../assets/img/*", { eager: true, query: "?url", import: "default" })`
disponibiliza URLs de imagens locais. `normalizarUrl(imagem)` aceita
strings e objetos. Para objetos, procura nesta ordem os campos
`secure_url`, `url`, `imagem`, `foto`, `image` e `path`.

Depois de limpar espaços e rejeitar valores vazios, `"null"` ou
`"undefined"`, a função procura primeiro um arquivo local com o mesmo
nome final, ignorando diferenças entre maiúsculas e minúsculas e
removendo query string do nome usado na comparação.

Se não encontrar arquivo local: - URLs HTTP/HTTPS são analisadas com
`new URL()`. - Endereços cujo host seja `localhost` ou `127.0.0.1` são
reconstruídos usando `API_ORIGIN`, preservando caminho, query e hash. -
URLs externas com outros hosts são mantidas. - URLs iniciadas por `//`
recebem o protocolo `https:`. - Caminhos iniciados por `/` são
concatenados a `API_ORIGIN`. - Caminhos relativos são concatenados a
`API_ORIGIN` após remover barras iniciais.

Valores que não possam ser tratados como string ou URL válida retornam
`null`.

##### 17.21.4 Fontes alternativas e falha de imagem

`obterFontesImagem(produto)` consulta uma lista de possíveis campos de
imagem: `imagem_url`, `foto_url`, `image_url`, `url_imagem`, `imagem`,
`foto`, `image`, `foto_produto`, `url` e `secure_url`. Cada valor é
normalizado, valores inválidos são descartados e `Set` remove URLs
repetidas.

`obterImagemAtual(produto)` identifica o produto por `idProduto`, `id`
ou `nome` e usa o índice armazenado em `tentativasImagem` para
selecionar a fonte atual.

Quando uma imagem dispara `@error`, `esconderImagem(produto)` incrementa
o índice de tentativa daquele produto, fazendo a interface tentar a
próxima URL disponível. Quando todas as fontes acabam, o template exibe
uma imagem padrão com identidade visual da Padaria Martins.

##### 17.21.5 Deduplicação dos produtos

A propriedade computada `produtosUnicos` percorre os pedidos e ignora
pedidos cujo campo `itens` não seja uma lista. Para cada item, escolhe
como identificador `idProduto`, `id` ou `nome`. Itens sem identificador
utilizável são ignorados.

Um `Map` guarda a primeira ocorrência de cada identificador convertido
para string. Se a chave já existir, a ocorrência seguinte é descartada.
O objeto armazenado mantém os campos do item, normaliza `idProduto` e
adiciona `fontesImagem`.

A deduplicação considera somente o identificador escolhido; não soma
quantidades, não agrega datas de compra e não seleciona necessariamente
a versão mais recente do produto. A primeira ocorrência encontrada
durante a iteração é a que permanece.

##### 17.21.6 Preço, navegação e apresentação

`formatarPreco(valor)` converte o valor para número e, se não for
finito, utiliza zero. O resultado é apresentado no padrão brasileiro com
duas casas decimais.

A função `voltar()` verifica `window.history.state?.back`: quando existe
histórico anterior, executa `router.back()`; caso contrário, navega para
`/perfil`. `irParaMenu()` direciona para `/menu`.

A interface possui estado de carregamento, lista de produtos e estado
vazio. O estado vazio informa que ainda não há compras e oferece botão
para abrir o cardápio. Cada produto exibe nome, preço, imagem ou
fallback visual e o componente `ComprarNovamente`.

##### 17.21.7 Regras de negócio identificadas

**RN270 --- Histórico local:** a página lê o histórico de compras da
chave `historicoCompras` no `localStorage`.

**RN271 --- Histórico em lista:** dados que não sejam uma lista são
tratados como histórico vazio.

**RN272 --- Produtos originados dos pedidos:** somente itens contidos em
`pedido.itens` são considerados.

**RN273 --- Identificador para deduplicação:** a chave é definida por
`idProduto`, `id` ou, como alternativa, `nome`.

**RN274 --- Primeira ocorrência preservada:** produtos com
identificadores repetidos não são duplicados na lista final; a primeira
ocorrência é mantida.

**RN275 --- Tentativa sequencial de imagens:** se uma fonte de imagem
falhar, a tela avança para a próxima fonte normalizada.

**RN276 --- Recompra delegada:** a ação de comprar novamente é delegada
ao componente `ComprarNovamente`, cujo comportamento interno não está
demonstrado neste arquivo.

**RN277 --- Retorno contextual:** a página volta pelo histórico do
navegador quando disponível e, caso contrário, retorna ao perfil.

-   Conferir onde `historicoCompras` é criado e atualizado,
    especialmente após a confirmação de uma compra.
-   Verificar se o histórico local é sincronizado com a conta do cliente
    ou se existe apenas neste navegador.
-   Conferir o formato real dos objetos de pedido e item, incluindo
    identificadores, preços e campos de imagem.
-   Inspecionar `ComprarNovamente.vue` para documentar como o produto é
    adicionado ao carrinho, se a quantidade é restaurada e se o preço é
    atualizado.
-   Verificar se o componente filho valida a disponibilidade atual do
    produto antes de permitir a recompra.
-   Conferir se o fallback de imagem deve considerar também imagens
    hospedadas em outros domínios ou estruturas de objeto além dos
    campos listados.
-   A URL-base e a reconstrução de caminhos dependem da configuração
    correta de `VITE_API_BASE_URL`.
-   Conferir `comprarNovamenteView.css` para documentar o layout
    completo.


#### 17.22. Componente `ProfileView.vue` --- painel de navegação do perfil

##### 17.22.1 Objetivo e escopo

O componente apresenta a área "Meu Perfil" e organiza atalhos para
funcionalidades de pedidos e carteira do cliente. A seção superior
incorpora `InfoCard`, enquanto os atalhos são definidos em listas
estáticas no próprio componente.

A navegação é realizada por `router.push()` por meio da função
`navegarPara(rota)`. Não há, neste arquivo, carregamento de dados de
pedidos, benefícios ou pagamentos.

##### 17.22.2 Grupo Pedidos

O grupo "Pedidos", identificado pelo rótulo "SEUS PEDIDOS", possui
quatro atalhos:

-   "Comprar novamente" --- `/novamente`;
-   "Favoritos" --- `/pedidos/favoritos`;
-   "Avaliados" --- `/pedidos/avaliados`;
-   "Preparados" --- `/pedidos/preparados`.

Cada item possui ícone, título e descrição definidos localmente. O
componente apenas direciona para a rota correspondente; a implementação
das telas de destino não está contida neste arquivo.

##### 17.22.3 Grupo Carteira

O grupo "Carteira", identificado pelo rótulo "BENEFÍCIOS E PAGAMENTOS",
possui cinco atalhos:

-   "Cupons Grátis" --- `/pedidos/cupons`;
-   "Meus Cupons" --- `/detalhes/carteira/cupons`;
-   "Meus Selos" --- `/detalhes/carteira/selos`;
-   "Meus Cartões" --- `/detalhes/carteira/cartoes`;
-   "Meu PIX" --- `/detalhes/carteira/pix`.

O item "Cupons Grátis" recebe a propriedade `destaque: true`, que ativa
uma apresentação diferenciada e o selo textual "GRÁTIS". Os demais itens
não recebem esse destaque.

##### 17.22.4 Informações do perfil e saída

`InfoCard` é renderizado dentro do cartão de perfil. Seu conteúdo e suas
operações dependem do componente filho.

O botão "Sair da conta" chama `navegarPara("/")`. No código apresentado,
essa ação apenas navega para a rota raiz. Não há remoção explícita de
`token`, limpeza de `localStorage`, chamada de logout ao backend ou
invalidação de sessão neste componente.

##### 17.22.5 Regras de negócio identificadas

**RN278 --- Organização dos atalhos:** as opções do perfil são separadas
em dois grupos fixos: Pedidos e Carteira.

**RN279 --- Atalhos de pedidos:** as rotas de recompra, favoritos,
avaliados e preparados são definidas estaticamente no componente.

**RN280 --- Atalhos de carteira:** as rotas de cupons gratuitos, cupons,
selos, cartões e PIX são definidas estaticamente no componente.

**RN281 --- Destaque de cupons gratuitos:** o item "Cupons Grátis"
recebe destaque visual e selo "GRÁTIS".

**RN282 --- Navegação dos cards:** cada cartão executa `router.push()`
para a rota configurada em seu objeto.

**RN283 --- Ação de saída limitada à navegação:** o botão "Sair da
conta" direciona para `/`, sem demonstrar limpeza de token ou
encerramento de sessão.

-   Conferir o registro de todas as rotas listadas, em especial
    `/pedidos/favoritos`, `/pedidos/avaliados` e `/pedidos/preparados`.
-   Comparar os caminhos de cupons, selos, cartões e PIX com os
    registros efetivos do Vue Router e seus componentes associados.
-   Inspecionar `InfoCard.vue` para documentar os dados pessoais
    exibidos e as ações disponíveis.
-   Inspecionar `perfilView.css` e os estilos locais para registrar
    comportamento responsivo e apresentação.
-   Verificar o fluxo de logout em outro componente, guard de rota ou
    serviço de autenticação. Com base apenas neste arquivo, não é
    possível afirmar que a sessão seja encerrada ao clicar em "Sair da
    conta".
-   Confirmar se a rota raiz `/` é a tela de login, landing page ou
    outra página, pois o destino não é definido aqui.

**Limite da documentação:** este componente é um menu de navegação. A
existência e o funcionamento das páginas de destino dependem do roteador
e dos componentes correspondentes.

#### 17.23. Componente `SelosCarteiraView.vue` --- contêiner da carteira de selos

##### 17.23.1 Objetivo e escopo

O componente `SelosCarteiraView.vue` é um contêiner simples que importa
e renderiza `SelosCarteira` dentro de uma `div` com a classe
`selos-page`.

A implementação funcional da carteira de selos não está neste arquivo:
ela é delegada integralmente a `@/components/SelosCarteira.vue`.

##### 17.23.2 Apresentação e estilo

O contêiner define `min-height: 100vh` e fundo `#f8f4ed` em um bloco de
estilo scoped. Não possui estado reativo, chamadas à API, eventos,
lógica de navegação ou regras próprias de cálculo de selos.

##### 17.23.3 Regras de negócio identificadas

**RN284 --- Delegação da carteira:** a tela utiliza `SelosCarteira` como
componente responsável pelo conteúdo e comportamento da carteira de
selos.

**RN285 --- Contêiner de página:** o wrapper garante altura mínima
equivalente à altura da janela e aplica o fundo visual definido
localmente.

-   Inspecionar `SelosCarteira.vue` para documentar saldo de selos,
    regras de acúmulo, resgate, validade, comunicação com a API e
    estados da interface.
-   Confirmar no Vue Router se `/detalhes/carteira/selos` aponta para
    `SelosCarteiraView.vue` ou para outro componente.
-   Verificar se a classe `selos-page` conflita ou complementa os
    estilos internos de `SelosCarteira`.
-   O código recebido não permite concluir como os selos são calculados
    ou persistidos.

#### 17.24. Componente `PedidosDetalhesView.vue` --- favoritos, avaliações e histórico de pedidos

##### 17.24.1 Objetivo e organização

`PedidosDetalhesView.vue` concentra três áreas da conta do cliente,
selecionadas pelo parâmetro `tipo` da rota:

-   **Favoritos (`/pedidos/favoritos`):** lista produtos marcados como
    favoritos e permite removê-los.
-   **Avaliados (`/pedidos/avaliados`):** apresenta avaliações já
    enviadas, produtos comprados que ainda podem ser avaliados e
    depoimentos com comentários.
-   **Preparados (`/pedidos/preparados`):** apresenta produtos já
    comprados e o histórico dos pedidos.

O componente usa `useRoute()` para ler `route.params.tipo` e
`useRouter()` para navegar. A aba ativa é calculada por `computed`; se o
parâmetro não corresponder a uma aba conhecida, o cabeçalho assume os
dados da aba Preparados, enquanto o conteúdo exibe a mensagem de área
não encontrada.

A navegação disponível no componente direciona para `/perfil`, `/menu`,
`/pedidos/{id}` e `/produto/{id}`.

##### 17.24.2 Configuração da API e autenticação

A URL-base é obtida de `VITE_API_BASE_URL`, com fallback para
`http://127.0.0.1:8000/api`, removendo barras finais.

O token é lido de `localStorage` pela chave `token`. `obterHeaders()`
monta o cabeçalho `Authorization: Bearer <token>` quando há token e
adiciona `Content-Type: application/json` nas requisições que enviam
JSON.

O componente não implementa login nem renovação de token. Quando não há
token, as funções de carregamento limpam suas respectivas listas e não
fazem a requisição.

##### 17.24.3 Tratamento das respostas

`lerResposta()` lê o corpo como texto e tenta convertê-lo em JSON. Se o
corpo não for JSON, guarda o texto em `detail`. Para respostas HTTP não
bem-sucedidas, procura uma mensagem em `detail`, `erro`, `message` ou no
primeiro texto encontrado em `detalhes`; caso não encontre, utiliza uma
mensagem genérica e lança `Error`.

`extrairLista()` aceita uma lista diretamente ou listas contidas nas
propriedades `results`, `data`, `avaliacoes`, `compras` e `produtos`.
Outros formatos resultam em lista vazia.

##### 17.24.4 Estados reativos

Os principais estados são:

-   `pedidos`, `favoritos` e `avaliacoes`: dados carregados da API.
-   `carregando` e `carregandoFavoritos`: indicadores de carregamento.
-   `produtoAvaliando`: produto atualmente aberto no modal.
-   `notaSelecionada` e `comentarioAvaliacao`: conteúdo editável da
    avaliação.
-   `salvandoAvaliacao`: impede submissões e fechamento do modal durante
    o salvamento.
-   `avaliacaoAtual`: índice do depoimento atualmente exibido.

O temporizador `intervaloAvaliacoes` controla a rotação automática dos
depoimentos.

##### 17.24.5 Identificação e normalização de produtos e pedidos

`idProduto()` aceita identificadores primitivos ou procura diferentes
formatos de ID, incluindo `idProduto`, `produto_id`,
`produto.idProduto`, `produto.id`, `produto.pk`, `id` e `pk`.
`idProdutoAvaliacao()` resolve o produto associado a uma avaliação.
`idPedido()` aceita `idCompra`, `idPedido` ou `id`, usando o índice como
alternativa.

`normalizarItemCompra()` aceita produto aninhado em `produto`,
`produto_detalhe` ou `produto_info`, ou os próprios dados do item.
Normaliza identificador, nome, imagem, preço, quantidade, subtotal e
identificador do item. A quantidade inválida ou não positiva é
substituída por 1; preço inválido resulta em 0.

`normalizarPedido()` reconhece listas de itens em `itens`, `items` ou
`itens_compra`, normaliza a data a partir de `criado_em`, `data`,
`dataCompra` ou `created_at` e mantém apenas itens cujo produto tenha
identificador reconhecível.

##### 17.24.6 Carregamento dos dados e endpoints

  ------------------------------------------------------------------------------------
  Recurso                 Requisição                         Uso no componente
  ----------------------- ---------------------------------- -------------------------
  Pedidos/compras         `GET /compras/`                    Histórico e produtos
                                                             comprados

  Avaliações              `GET /avaliacoes/`                 Avaliações existentes do
                                                             usuário

  Catálogo                `GET /produtos/`                   Identificação dos
                                                             produtos favoritos

  Remover favorito        `PATCH /produtos/{id}/favorito/`   Envia
                                                             `{ "favorito": false }`

  Criar avaliação         `POST /avaliacoes/`                Envia produto, nota e
                                                             comentário

  Editar avaliação        `PATCH /avaliacoes/{id}/`          Atualiza nota e
                                                             comentário
  ------------------------------------------------------------------------------------

`carregarPedidos()` e `carregarAvaliacoes()` fazem requisições
autenticadas. Pedidos são normalizados; avaliações sem ID ou sem produto
identificável são descartadas. Erros no carregamento de pedidos limpam a
lista e exibem `alert`; erros de avaliações apenas limpam a lista e
registram erro no console.

`carregarFavoritos()` consulta o catálogo completo e filtra os objetos
com `favorito === true`. Erros limpam a lista e são registrados no
console. O estado de carregamento de favoritos é encerrado no bloco
`finally`.

Na montagem do componente, pedidos, avaliações e favoritos são
carregados em paralelo por `Promise.all()`.

##### 17.24.7 Exibição e remoção de favoritos

A aba Favoritos apresenta contador, estado de carregamento, estado vazio
com atalho para o cardápio e cartões com imagem, nome e preço. As
imagens podem vir de URL HTTP(S), `data:`, `blob:` ou de arquivos locais
resolvidos por `import.meta.glob('../assets/img/*')`.

O clique na imagem ou em "Ver produto" navega para `/produto/{id}`. A
ação de remover envia `PATCH` para o endpoint de favorito; somente após
resposta bem-sucedida o produto é retirado da lista local. Falhas são
comunicadas por `alert`.

##### 17.24.8 Associação entre compras e avaliações

`mapaAvaliacoes` cria um `Map` indexado pelo ID do produto convertido
para string. `produtosComprados` associa cada item dos pedidos à
avaliação correspondente, acrescentando dados do pedido e informações de
avaliação.

`produtosUnicos` consolida as compras por ID de produto, evitando
repetir o mesmo produto nas listas de produtos comprados.
`produtosAvaliados` monta a relação das avaliações do usuário,
complementando os dados com o produto comprado ou com os dados aninhados
da própria avaliação, e ordena os resultados por `criado_em` em ordem
decrescente.

##### 17.24.9 Aba Avaliados e depoimentos

A aba Avaliados exibe:

-   Produtos comprados que ainda não foram avaliados, com botão para
    abrir o modal.
-   Avaliações existentes, com nome, imagem, estrelas, comentário
    opcional e ação de edição.
-   Uma área de depoimentos que percorre avaliações com comentários.

Quando há mais de um depoimento, a rotação automática avança a cada
cinco segundos. Os indicadores permitem selecionar manualmente um
depoimento; após a seleção, a rotação é reiniciada. O `watch` observa a
quantidade de avaliações com comentário e reinicia a rotação quando essa
quantidade muda.

O temporizador é interrompido em `onBeforeUnmount()`, evitando que o
intervalo continue ativo após a saída da página.

##### 17.24.10 Modal e persistência de avaliações

`abrirAvaliacao()` identifica o produto e procura uma avaliação
existente. A criação de avaliação exige que o produto esteja entre os
produtos comprados; uma avaliação já existente pode ser aberta para
edição mesmo que o produto não esteja presente na lista de compras
retornada naquela consulta.

O modal permite selecionar de uma a cinco estrelas e escrever comentário
de até 500 caracteres. `fecharAvaliacao()` limpa o produto, a nota e o
comentário, mas impede o fechamento enquanto `salvandoAvaliacao` estiver
ativo.

`salvarAvaliacao()` valida a presença do produto, a nota entre 1 e 5, a
existência do token e o identificador do produto. Se houver avaliação
associada, envia `PATCH /avaliacoes/{id}/`; caso contrário, envia
`POST /avaliacoes/` com `produto`, `nota` e `comentario`. Na edição, o
campo `produto` não é incluído no corpo.

Após o salvamento, o componente recarrega avaliações e pedidos em
paralelo para sincronizar os dados, fecha o modal e informa o resultado
por `alert`. O estado de salvamento é encerrado em `finally`.

##### 17.24.11 Aba Preparados e histórico

A aba Preparados apresenta os produtos únicos já comprados e o histórico
de pedidos. Cada pedido mostra identificador, data, itens, quantidades,
valores por item e total.

`totalPedido()` prioriza o campo `total` retornado pela API. Se esse
campo não existir, calcula o total somando preço vezes quantidade dos
itens normalizados. As datas são exibidas no padrão `pt-BR`; preços usam
duas casas decimais e separadores locais.

##### 17.24.12 Regras de negócio identificadas no frontend

**RN286 --- Abas por parâmetro de rota:** a área é determinada por
`route.params.tipo`, com os identificadores `favoritos`, `avaliados` e
`preparados`.

**RN287 --- Autenticação por token:** os carregamentos e as alterações
dependem do token `localStorage.token`; sem ele, as listas são
esvaziadas.

**RN288 --- Favoritos do usuário:** a listagem considera somente
produtos cujo campo `favorito` seja estritamente `true`.

**RN289 --- Remoção após confirmação do servidor:** o favorito só é
removido da lista local depois de uma resposta bem-sucedida do `PATCH`.

**RN290 --- Avaliação vinculada à compra:** a criação de uma avaliação
exige que o produto esteja presente entre os produtos comprados
carregados pelo componente.

**RN291 --- Edição de avaliação existente:** uma avaliação já
identificada pode ser editada mesmo que o produto não esteja na lista
local de compras daquela consulta.

**RN292 --- Nota obrigatória:** o envio exige nota inteira/numérica
dentro do intervalo de 1 a 5 conforme os controles e validações do
frontend.

**RN293 --- Limite do comentário:** o campo de comentário limita a
entrada a 500 caracteres no elemento `textarea`.

**RN294 --- Atualização das listas após avaliação:** após criar ou
editar, avaliações e pedidos são carregados novamente.

**RN295 --- Produtos únicos na área de compras:** a consolidação usa o
identificador do produto como chave, evitando repetições na lista de
produtos experimentados.

**RN296 --- Rotação de depoimentos:** depoimentos com comentário
alternam automaticamente em intervalos de cinco segundos quando há mais
de um.

**RN297 --- Total do pedido:** o total informado pela API tem
prioridade; o cálculo local é alternativa quando o campo não existe.

-   Confirmar que `GET /compras/`, `GET /avaliacoes/` e `GET /produtos/`
    retornam os formatos contemplados por `extrairLista()`.
-   Confirmar os nomes dos campos dos itens de compra, especialmente
    identificador do produto, quantidade, preço unitário, subtotal e
    data.
-   Verificar se `GET /produtos/` retorna o catálogo completo do usuário
    ou se há endpoint específico de favoritos; o componente filtra
    localmente `favorito === true`.
-   Confirmar permissões para que o cliente consulte e altere somente
    seus próprios favoritos e avaliações.
-   Verificar se o backend impõe a regra de que apenas compradores podem
    criar avaliações. A validação do frontend não substitui a validação
    do servidor.
-   Confirmar os métodos e payloads aceitos pelos endpoints
    `PATCH /produtos/{id}/favorito/`, `POST /avaliacoes/` e
    `PATCH /avaliacoes/{id}/`.
-   Verificar se a API devolve `id`, `produto`, `nota`, `comentario` e
    `criado_em` nas avaliações.
-   Conferir se o campo `total` dos pedidos inclui frete, descontos ou
    outros valores, pois o cálculo alternativo considera apenas preço
    vezes quantidade.
-   Conferir as rotas `/pedidos/favoritos`, `/pedidos/avaliados`,
    `/pedidos/preparados` e `/produto/{id}` no arquivo do Vue Router.
-   Avaliar se a aba Preparados deve filtrar pedidos por status. O
    código recebido lista todos os registros retornados por `/compras/`,
    sem filtro explícito de status.
-   Considerar um estado visual específico para erro no carregamento de
    avaliações e favoritos; atualmente esses erros resultam em listas
    vazias sem mensagem visível, exceto logs no console.

#### 17.25. `App.vue` --- estrutura raiz e área de conteúdo

##### 17.25.1 Objetivo e estrutura

`App.vue` funciona como componente raiz da aplicação. O template
organiza a navegação inferior e a área principal na qual o Vue Router
renderiza a página atual.

A estrutura apresentada é composta por:

-   Um contêiner raiz com `id="app"`.
-   O componente `BottomNav`, exibido condicionalmente.
-   Um elemento `main.content` que recebe a página atual por meio de
    `<router-view />`.

##### 17.25.2 Exibição condicional da navegação

`BottomNav` é renderizado somente quando a rota atual não possui
`meta.hideNav` verdadeiro:

`v-if="!$route.meta.hideNav"`

A decisão é baseada nos metadados da rota. Assim, páginas que definirem
`hideNav: true` podem ocultar a navegação inferior. O código de
`App.vue`, isoladamente, não informa quais rotas utilizam esse metadado.

##### 17.25.3 Área principal e espaçamento

O elemento `main` possui a classe `content` e recebe também `no-padding`
quando `hideNav` é verdadeiro. O CSS scoped define
`padding-bottom: 70px` para `.content`, reservando espaço inferior para
a navegação. Quando a classe `no-padding` está presente, o espaçamento
inferior é zerado.

A página correspondente à rota ativa é inserida pelo `<router-view />`.

##### 17.25.4 Imports apresentados

O script importa `RouterLink`, `RouterView`, `HomeView`, `MenuView`,
`ProductDetail`, `ProfileView`, `AppHeader`, `BottomNav`, `CategoryBar`
e `ProductCard`.

No template fornecido, somente `BottomNav` é utilizado diretamente como
componente importado. A página de rota é renderizada pelo elemento
`<router-view />`. Os demais imports não aparecem no template
apresentado e, portanto, parecem não utilizados neste arquivo. A
resolução efetiva de `<router-view>` depende do registro global ou da
configuração do Vue Router no projeto.

##### 17.25.5 Regras de integração identificadas

**RN298 --- Renderização da página atual:** o conteúdo central é
determinado pelo componente associado à rota ativa no Vue Router.

**RN299 --- Navegação inferior condicional:** `BottomNav` fica oculto
quando `route.meta.hideNav` é verdadeiro.

**RN300 --- Reserva de espaço inferior:** a área de conteúdo recebe 70
pixels de padding inferior por padrão.

**RN301 --- Remoção do espaçamento em páginas especiais:** quando
`hideNav` é verdadeiro, a classe `no-padding` zera o padding inferior.

-   Conferir no arquivo de rotas quais páginas definem `meta.hideNav` e
    se a navegação deve ser ocultada em todas elas.
-   Inspecionar `BottomNav.vue` para documentar seus destinos, estado
    ativo e comportamento responsivo.
-   Confirmar se o padding de 70 pixels corresponde à altura real da
    navegação inferior em todos os tamanhos de tela.
-   Avaliar a remoção dos imports não utilizados (`RouterLink`,
    `RouterView`, `HomeView`, `MenuView`, `ProductDetail`,
    `ProfileView`, `AppHeader`, `CategoryBar` e `ProductCard`) ou
    confirmar se serão utilizados futuramente.
-   Verificar se `<router-view />` está disponível globalmente na
    configuração da aplicação; `RouterView` foi importado, mas o
    template utiliza a forma em kebab-case.
-   Conferir a existência de estilos globais para `#app` e `.content`,
    pois o bloco apresentado contém apenas as regras scoped descritas.


------------------------------------------------------------------------

### PARTE II --- ÁREA ADMINISTRATIVA

Esta parte descreve exclusivamente o acesso e a estrutura do painel
administrativo, incluindo layout, sessão, navegação e proteção das
rotas. Não representa telas ou recursos disponíveis na área do cliente.

### ## 18.[3:] Área administrativa --- componente AdminLayout

Esta seção documenta a estrutura compartilhada da área administrativa da
Padaria Martins. O componente organiza a navegação entre as páginas
administrativas, apresenta informações da sessão e disponibiliza a área
em que as páginas internas são renderizadas. A documentação descreve
apenas os comportamentos presentes no código recebido.

### 18.1 Estrutura geral

O `AdminLayout` utiliza Vue 3 com Composition API e Vue Router. Sua
estrutura principal é composta por:

-   **Barra lateral (`sidebar`):** reúne a identificação da padaria, o
    menu administrativo, uma mensagem institucional, os dados do
    administrador e a ação de saída.
-   **Cabeçalho superior (`topbar`):** apresenta o caminho de navegação,
    o título da página atual, a data e a identificação do perfil
    administrativo.
-   **Conteúdo principal (`page-content`):** utiliza `RouterView` para
    renderizar a página correspondente à rota acessada.
-   **Rodapé (`main-footer`):** exibe a identificação "PADARIA MARTINS"
    e "PAINEL ADMINISTRATIVO".

A identidade visual utiliza tons de marrom, dourado, creme e bege, em
continuidade com a apresentação visual da padaria.

### 18.2 Menu de navegação administrativa

O menu é definido em uma lista de objetos e renderizado dinamicamente
por meio de `RouterLink`. Cada opção possui nome, descrição, rota e
ícone.

  Opção        Descrição             Rota
  ------------ --------------------- ---------------------
  Dashboard    Visão geral           `/admin`
  Produtos     Cardápio da padaria   `/admin/produtos`
  Encomendas   Pedidos recebidos     `/admin/encomendas`
  Usuários     Contas cadastradas    `/admin/usuarios`

O componente identifica a página atual por meio de `useRoute()` e de uma
propriedade computada. Para as páginas internas, também reconhece rotas
descendentes, como caminhos iniciados pela rota principal de cada item.
A opção correspondente recebe a classe visual `ativo` e o atributo
`aria-current="page"`.


### 18.3 Identificação da sessão administrativa

O nome apresentado no painel é obtido da chave `adminUsername` do
`localStorage`. Quando não há valor armazenado, o componente utiliza o
texto padrão "Administrador".

A barra lateral apresenta:

-   Identificação "SESSÃO ADMINISTRATIVA";
-   Nome do administrador;
-   Função "Administrador";
-   Indicador visual de status da sessão.

O cabeçalho também exibe um selo com o texto "Administrador" e a
descrição "Acesso administrativo". O código recebido não mostra consulta
a uma API para buscar os dados do administrador; o nome é lido
diretamente do armazenamento local.

### 18.4 Encerramento da sessão

A ação "Sair do painel" executa a função `sair`, que:

1.  Remove do `localStorage` as chaves `adminToken`, `adminRefresh` e
    `adminUsername`;
2.  Redireciona o usuário para `/admin/login` por meio de
    `router.replace()`.

O trecho documenta a limpeza dessas chaves no navegador e o
redirecionamento. A invalidação dos tokens no servidor não está
demonstrada no código enviado.

### 18.5 Data e identificação da página

A data exibida no cabeçalho é calculada no momento da execução com
`new Date()` e formatada para o padrão brasileiro (`pt-BR`),
apresentando dia da semana, dia do mês e mês abreviado.

O breadcrumb mostra "Administração", seguido do nome da opção
identificada como página atual. O título principal do cabeçalho utiliza
o mesmo nome.

### 18.6 Menu responsivo e acessibilidade

Em telas com largura de até 760 pixels, a barra lateral passa a
funcionar como um menu lateral móvel:

-   O botão de menu abre e fecha a navegação;
-   Uma camada de sobreposição aparece enquanto o menu está aberto;
-   Clicar na sobreposição fecha o menu;
-   O botão "Fechar menu" também fecha a navegação;
-   Selecionar uma opção do menu fecha a barra lateral;
-   O botão de abertura informa seu estado por meio de `aria-expanded`.

Em telas maiores, a barra lateral permanece visível e posicionada ao
lado do conteúdo principal. O CSS também prevê ajustes para telas médias
e celulares pequenos, além de estilos de foco visível para botões e
links e respeito à preferência do usuário por movimento reduzido
(`prefers-reduced-motion`).

### 18.7 Requisitos funcionais adicionais

**RF122 --- Exibir estrutura administrativa:** o sistema deverá
apresentar a barra lateral, o cabeçalho, a área de conteúdo e o rodapé
da administração.

**RF123 --- Navegar entre páginas administrativas:** o administrador
deverá poder acessar Dashboard, Produtos, Encomendas e Usuários pelas
rotas configuradas no menu.

**RF124 --- Indicar página atual:** o sistema deverá identificar a rota
atual e destacar a opção correspondente no menu e no breadcrumb.

**RF125 --- Exibir identificação administrativa:** o sistema deverá
apresentar o nome armazenado em `adminUsername`, utilizando
"Administrador" como valor padrão quando não houver nome salvo.

**RF126 --- Encerrar sessão administrativa:** a ação de saída deverá
remover as chaves locais `adminToken`, `adminRefresh` e `adminUsername`
e redirecionar para `/admin/login`.

**RF127 --- Exibir data atual:** o cabeçalho deverá apresentar a data
corrente formatada para o idioma português do Brasil.

**RF128 --- Navegar em dispositivos móveis:** o menu administrativo
deverá permitir abertura e fechamento por controles próprios e por
seleção de uma opção.

### 18.8 Regras de negócio adicionais

**RN112 --- Acesso às rotas administrativas:** o componente organiza a
navegação administrativa, mas o código recebido não comprova a proteção
das rotas no Vue Router nem a validação de permissões no backend. Essas
verificações devem ser realizadas nas configurações de rota e no
servidor.

**RN113 --- Nome administrativo padrão:** quando `adminUsername` não
estiver definido no `localStorage`, a interface deverá apresentar
"Administrador".

**RN114 --- Encerramento local da sessão:** ao acionar a saída, o
frontend deverá remover as três chaves administrativas informadas e
encaminhar o usuário à rota de login.

**RN115 --- Fechamento do menu móvel:** ao navegar para uma opção ou
acionar os controles de fechamento, o estado `menuAberto` deverá voltar
para `false`.

-   Confirmar se as rotas `/admin`, `/admin/produtos`,
    `/admin/encomendas`, `/admin/usuarios` e `/admin/login` estão
    registradas e funcionais no Vue Router.
-   Verificar se existe um mecanismo de proteção das rotas
    administrativas que valide a autenticação antes de permitir o
    acesso.
-   Confirmar se o backend valida o perfil e as permissões do usuário em
    todas as operações administrativas, sem depender apenas da
    interface.
-   Verificar se o processo de login grava corretamente `adminToken`,
    `adminRefresh` e `adminUsername` no `localStorage`.
-   Confirmar se o encerramento da sessão também invalida ou revoga os
    tokens no backend, quando aplicável.
-   Caso a administração também deva gerenciar promoções, cupons, selos,
    cartões ou PIX, será necessário fornecer os componentes e as rotas
    administrativas correspondentes para documentar ou acrescentar essas
    opções ao menu. O `AdminLayout.vue` enviado não contém essas
    funcionalidades.
-   O CSS está incluído no próprio componente por meio de
    `<style scoped>`; não foi necessário presumir uma folha de estilos
    externa.

------------------------------------------------------------------------

### ## 19.[3:] Rotas da área administrativa --- `index.js` (Vue Router)

### 19.1 Login administrativo

  -------------------------------------------------------------------------------
  Caminho           Nome da rota      Componente             Metadados
  ----------------- ----------------- ---------------------- --------------------
  `/admin/login`    `AdminLogin`      `AdminLoginView.vue`   `hideNav: true`,
                                                             `guestAdmin: true`

  -------------------------------------------------------------------------------

O metadado `guestAdmin` identifica a tela de login administrativo como
uma rota destinada a usuários que ainda não estão autenticados no
painel.

### 19.2 Estrutura do painel administrativo

A rota `/admin` utiliza `AdminLayout.vue` como componente de layout e
possui `requiresAdmin: true` e `hideNav: true`. As páginas internas são
definidas como rotas filhas.

  Caminho completo      Nome da rota        Componente
  --------------------- ------------------- ---------------------------
  `/admin`              `AdminDashboard`    `AdminDashboardView.vue`
  `/admin/produtos`     `AdminProdutos`     `AdminProdutosView.vue`
  `/admin/encomendas`   `AdminEncomendas`   `AdminEncomendasView.vue`
  `/admin/compras`      `AdminCompras`      `AdminComprasView.vue`
  `/admin/usuarios`     `AdminUsuarios`     `AdminUsuariosView.vue`
  `/admin/cupons`       `AdminCupons`       `AdminCuponsView.vue`

A rota filha com `path: ""` corresponde ao endereço `/admin` e apresenta
o dashboard. As demais rotas filhas são relativas ao caminho pai
`/admin`.

#### Relação com o `AdminLayout.vue`

O `AdminLayout.vue` documentado na seção 15 apresenta links de navegação
para Dashboard, Produtos, Encomendas e Usuários. O roteador também
declara as rotas administrativas de Compras e Cupons, mas elas não
aparecem na lista de itens do menu do `AdminLayout.vue` fornecido
anteriormente.

Portanto, as páginas `/admin/compras` e `/admin/cupons` estão
registradas no roteador, mas a navegação por links no menu lateral ainda
precisa ser confirmada ou adicionada ao layout. A existência das rotas
não comprova, por si só, que estejam acessíveis por um link visível.

### 19.3 Proteção das rotas administrativas

O roteador implementa um guard global com `router.beforeEach`. Antes de
cada navegação, consulta a chave `adminToken` no `localStorage` e
verifica os metadados das rotas correspondentes.

**Regra de acesso ao painel (`requiresAdmin`):**

-   O guard verifica se alguma rota correspondente possui
    `meta.requiresAdmin`.
-   Se a rota exigir administrador e não existir `adminToken`, a
    navegação é redirecionada para a rota nomeada `AdminLogin`.
-   Se houver token, o guard permite a navegação.

**Regra de acesso ao login administrativo (`guestAdmin`):**

-   O guard verifica se alguma rota correspondente possui
    `meta.guestAdmin`.
-   Se a rota for destinada a usuários ainda não autenticados no painel,
    mas já existir `adminToken`, a navegação é redirecionada para
    `AdminDashboard`.
-   Sem token, o acesso à tela de login é permitido.

Quando nenhuma condição de redirecionamento é atendida, o guard retorna
`true` e permite a navegação.

#### Observações de segurança

-   A proteção demonstrada é uma verificação de presença do valor
    `adminToken` no armazenamento local do navegador.
-   O guard não valida, neste código, assinatura, validade, expiração ou
    permissões do token.
-   A proteção de rotas no frontend não substitui a autenticação e a
    autorização obrigatórias no backend. Os endpoints administrativos
    devem validar o token e as permissões do usuário no servidor.
-   O código não demonstra renovação do token, consulta de sessão ao
    backend ou limpeza automática de tokens expirados.
-   Como `localStorage` só existe no navegador, a configuração pressupõe
    execução do guard em ambiente client-side.

### 19.4 Rota não encontrada

A rota curinga `/:pathMatch(.*)*`, nomeada `not-found`, captura caminhos
que não correspondem às rotas cadastradas e redireciona o usuário para
`/` (login).

### 19.5 Requisitos funcionais adicionais

**RF139 --- Navegar entre páginas:** o sistema deverá disponibilizar
rotas para autenticação, página inicial, cardápio, perfil, carrinho,
checkout, encomendas, pedidos, produtos, carteira e cupons.

**RF140 --- Exibir detalhes por parâmetro:** o sistema deverá
disponibilizar parâmetros de rota para detalhes de produtos, pedidos e
informações gerais.

**RF141 --- Manter compatibilidade da carteira:** os caminhos antigos de
detalhes de selos e cartões deverão redirecionar para os caminhos atuais
da carteira.

**RF142 --- Separar área administrativa:** o painel administrativo
deverá utilizar um layout próprio e rotas filhas para dashboard,
produtos, encomendas, compras, usuários e cupons.

**RF143 --- Restringir navegação administrativa:** o frontend deverá
redirecionar para o login administrativo quando uma rota marcada com
`requiresAdmin` for acessada sem `adminToken`.

**RF144 --- Evitar retorno ao login com sessão presente:** o frontend
deverá redirecionar usuários com `adminToken` da tela marcada com
`guestAdmin` para o dashboard administrativo.

**RF145 --- Tratar caminhos desconhecidos:** caminhos não cadastrados
deverão redirecionar para a rota inicial.

### 19.6 Regras de negócio adicionais

**RN124 --- Token administrativo no navegador:** o guard utiliza a chave
`adminToken` do `localStorage` como indicador de sessão administrativa.

**RN125 --- Acesso ao painel:** as rotas filhas de `/admin` herdam a
exigência de acesso administrativo por estarem aninhadas sob a rota pai
com `requiresAdmin: true`.

**RN126 --- Login administrativo:** usuários que já possuem `adminToken`
não permanecem na tela de login administrativo; são encaminhados ao
dashboard.

**RN127 --- Rotas antigas da carteira:** os endereços antigos de
detalhes de selos e cartões são mantidos como aliases de
redirecionamento.

**RN128 --- Navegação administrativa e menu:** a declaração de uma rota
no Vue Router não garante que exista um item correspondente no menu
lateral.

-   Confirmar que o componente principal de navegação lê corretamente
    `route.meta.hideNav` e oculta a navegação nas telas indicadas.
-   Conferir se o `AdminLayout.vue` contém links para `/admin/compras` e
    `/admin/cupons`, pois essas rotas existem no roteador, mas não
    constavam no menu do código de layout enviado anteriormente.
-   Verificar se os componentes `AdminComprasView.vue` e
    `AdminCuponsView.vue` existem nos caminhos informados e se seus
    endpoints administrativos estão implementados.
-   Confirmar que o login administrativo grava `adminToken` com o mesmo
    nome de chave utilizado pelo guard.
-   Confirmar a validação de token, expiração, renovação e autorização
    no backend.
-   Verificar se o backend bloqueia acessos não autorizados mesmo quando
    uma pessoa tenta chamar os endpoints diretamente, sem passar pelo
    roteador Vue.
-   Avaliar se a rota curinga deve direcionar para uma página específica
    de não encontrado em vez de redirecionar para o login.
-   O código fornecido não permite concluir quais permissões cada
    administrador possui nem quais operações cada tela administrativa
    oferece.

------------------------------------------------------------------------

------------------------------------------------------------------------

### ## 20.[3:] COMPONENTE ADMINENCOMENDA.VUE --- GESTÃO DE ENCOMENDAS

> **Parte II --- Área Administrativa.** Este componente pertence
> exclusivamente ao painel administrativo. Suas funcionalidades não
> devem ser misturadas com as telas ou regras da área do cliente.

### 20.1 Objetivo

O `AdminEncomenda.vue` apresenta a central administrativa de encomendas.
Permite consultar pedidos registrados, acompanhar indicadores, pesquisar
e filtrar encomendas, abrir detalhes de cada pedido e atualizar seu
status.

O componente utiliza Vue 3 com `<script setup>`, Composition API (`ref`,
`computed` e `onMounted`) e requisições HTTP com `fetch`.

### 20.2 API e autenticação

A URL-base é obtida de `VITE_API_BASE_URL`. Se a variável não estiver
definida, utiliza `http://127.0.0.1:8000/api`. As barras finais são
removidas.

A autenticação utiliza o token salvo no `localStorage` com a chave
`adminToken`. A função `obterToken()` interrompe a operação quando não
encontra o token e informa que a sessão administrativa expirou.

  Operação                            Método   Endpoint
  ----------------------------------- -------- ------------------------
  Listar encomendas administrativas   GET      `/compras/admin/`
  Atualizar uma encomenda             PATCH    `/compras/admin/{id}/`

As requisições enviam `Authorization: Bearer <token>` e
`Accept: application/json`. A atualização também envia
`Content-Type: application/json`.

### 20.3 Estados reativos

  Estado                   Finalidade
  ------------------------ ---------------------------------------
  `encomendas`             Lista de encomendas recebidas da API
  `carregando`             Indica carregamento da listagem
  `erro`                   Armazena mensagem de erro
  `busca`                  Termo digitado na pesquisa
  `filtroStatus`           Status selecionado no filtro
  `encomendaSelecionada`   Pedido atualmente aberto no modal
  `atualizandoId`          Identifica a encomenda em atualização

A lista filtrada e a soma dos valores são calculadas com `computed()`.

### 20.4 Status disponíveis e normalização

A função `statusNormalizado()` converte o texto para minúsculas, remove
acentos e padroniza espaços e hífens. Também reconhece as equivalências
abaixo:

  Valor alternativo                      Valor normalizado
  -------------------------------------- -------------------
  `em_preparacao`, `em_preparo`          `preparando`
  `pronto_para_retirada`                 `pronto`
  `concluido`, `concluida`, `entregue`   `finalizado`
  `cancelada`                            `cancelado`

### 20.5 Compatibilidade com a resposta da API

O componente aceita diferentes nomes de propriedades:

-   Lista: array direto ou propriedades `results`, `encomendas` ou
    `pedidos`.
-   Identificador: `idCompra` ou `id`.
-   Nome do cliente: `nome`, `nome_cliente` ou `cliente.nome`.
-   Telefone: `telefone` ou `telefone_cliente`.
-   E-mail: `email` ou `cliente.email`.
-   Itens: `itens`, `produtos` ou `items`.
-   Data: `criado_em`, `dataCompra`, `data_encomenda` ou `data`.
-   Forma de pagamento: `forma_pagamento`, `formaPagamento` ou
    `pagamento`.
-   Total: prioriza `total` ou `valor_total`; se ausentes, soma preço
    unitário multiplicado pela quantidade dos itens.

Quando faltam dados, a tela usa valores substitutos, como "Cliente não
identificado", "Não informado" e "Não informada".

### 20.6 Indicadores do painel

A página apresenta quatro cartões:

1.  **Total de encomendas:** quantidade de registros carregados.
2.  **Em preparação:** quantidade com status normalizado `preparando`.
3.  **Prontos para retirada:** quantidade com status `pronto`.
4.  **Valor dos pedidos:** soma dos valores de todas as encomendas cujo
    status não seja `cancelado`.

Os valores são formatados em reais, no padrão `pt-BR`.

### 20.7 Pesquisa e filtros

A pesquisa considera identificador, nome, telefone e e-mail do cliente,
sem diferenciar maiúsculas e minúsculas. O filtro permite exibir todas
as encomendas ou somente as de um dos cinco status. Os dois critérios
são aplicados simultaneamente, e a quantidade de resultados aparece no
cabeçalho da central.

### 20.8 Carregamento e tratamento de erros

A função `carregarEncomendas()` ativa o indicador de carregamento, limpa
o erro anterior, obtém o token, solicita `GET /compras/admin/`,
interpreta a resposta e encerra o carregamento no bloco `finally`.

  -----------------------------------------------------------------------
  Código HTTP                         Tratamento na interface
  ----------------------------------- -----------------------------------
  `401`                               Informa que a sessão expirou e
                                      solicita novo login

  `403`                               Informa que o usuário não possui
                                      permissão administrativa

  `404`                               Informa que a rota não foi
                                      encontrada e orienta conferir as
                                      URLs do Django

  Outros                              Exibe o código HTTP na mensagem de
                                      falha
  -----------------------------------------------------------------------

A listagem é carregada automaticamente por
`onMounted(carregarEncomendas)`. Também pode ser atualizada pelo botão
"Atualizar lista" ou pela ação de tentar novamente no aviso de erro.

### 20.9 Atualização do status

A função `atualizarStatus(item, novoStatus)` obtém o identificador da
encomenda e impede a operação quando não há ID, quando outra atualização
está em andamento ou quando o status escolhido já é o atual.

O corpo básico enviado ao endpoint `PATCH /compras/admin/{id}/` é:

``` json
{
  "status": "novo_status"
}
```

Quando o novo status for `preparando`, `pronto` ou `finalizado`, o
frontend também envia `pagamento_confirmado: true`:

``` json
{
  "status": "preparando",
  "pagamento_confirmado": true
}
```

#### 20.9.1 Confirmação de pagamento e selo

O código comenta que o backend credita o selo quando recebe a
confirmação. Por isso, o frontend envia `pagamento_confirmado: true` ao
avançar a encomenda para `preparando`, `pronto` ou `finalizado`.

Essa é a informação que o frontend transmite. O trecho Vue, sozinho, não
comprova como o Django processa o pagamento, credita o selo ou evita
créditos duplicados. Essa lógica deve ser conferida no backend.

#### 20.9.2 Cancelamento com pagamento confirmado

Se a encomenda possui `pagamento_confirmado` e o administrador tenta
selecionar `cancelado`, o componente abre uma confirmação alertando que
o selo já creditado não será estornado automaticamente. Se a confirmação
for recusada, a lista é recarregada.

O componente não implementa o estorno do selo. A existência de uma
rotina de estorno deve ser verificada no backend.

#### 20.9.3 Resposta da atualização

Em caso de sucesso, se a API retornar `204`, o componente não tenta
interpretar um corpo JSON. Nas demais respostas de sucesso, incorpora os
dados JSON recebidos. Em seguida, atualiza a lista local e também o
pedido aberto no modal, se for o mesmo identificador.

Quando a resposta não é bem-sucedida, tenta extrair `detail` ou
mensagens por campo do JSON. Se isso falhar, mostra o código HTTP.
Depois, recarrega a listagem para sincronizar os dados com o servidor.

### 20.10 Modal de detalhes

O modal apresenta identificador, data e hora, status,
nome/telefone/e-mail do cliente, itens, quantidades, subtotais, forma de
pagamento e total. Se não houver subtotal do item, calcula preço
multiplicado pela quantidade. Também permite alterar o status e fechar o
modal.

O modal fecha pelo botão "X", pelo botão "Fechar" ou pelo clique na área
externa do cartão (`@click.self`). O código associa o evento Escape ao
fechamento no elemento de sobreposição. Se a API não retornar itens, é
exibida uma mensagem informativa.

### 20.11 Estados visuais e responsividade

A interface contempla carregamento, erro, lista com resultados e lista
vazia. A mensagem de lista vazia distingue ausência de pedidos de
ausência de resultados causada pelos filtros. Durante uma atualização,
os seletores de status ficam desabilitados.

A tabela exibe pedido, cliente, data, total, status e ação para
visualizar detalhes. Em telas estreitas, permite rolagem horizontal. O
estilo é local (`<style scoped>`) e utiliza tons de marrom, bege e
dourado. Há regras responsivas para larguras de até `1100px`, `760px` e
`390px`.

### 20.12 Formatação

-   Valores monetários usam
    `toLocaleString("pt-BR", { style: "currency", currency: "BRL" })`.
-   Datas são apresentadas no padrão brasileiro; valores ausentes ou
    inválidos aparecem como "Não informada".
-   A forma de pagamento PIX é exibida em maiúsculas; as demais são
    exibidas como recebidas, convertidas para texto.

### 20.13 Regras de negócio identificadas no frontend

**RN129 --- Acesso administrativo às encomendas:** a listagem e a
atualização utilizam o token `adminToken` armazenado no `localStorage`.

**RN130 --- Consulta administrativa:** a listagem é solicitada por
`GET /compras/admin/`.

**RN131 --- Atualização administrativa:** a alteração de status é
enviada por `PATCH /compras/admin/{id}/`.

**RN133 --- Normalização:** nomenclaturas alternativas são convertidas
para os cinco estados da interface.

**RN134 --- Confirmação associada ao andamento:** ao selecionar
preparando, pronto ou finalizado, o frontend envia
`pagamento_confirmado: true`.

**RN135 --- Alerta de cancelamento:** uma encomenda com pagamento
confirmado exige confirmação explícita antes de ser cancelada.

**RN136 --- Estorno de selo:** o aviso informa que o selo creditado não
será estornado automaticamente; o componente não implementa o estorno.

**RN138 --- Sincronização após falha:** quando a atualização falha, a
tela tenta recarregar as encomendas.

-   Se `GET /api/compras/admin/` retorna os dados de cliente, itens,
    preços, quantidades, forma de pagamento, status e
    `pagamento_confirmado` usados pela tela.
-   Se `PATCH /api/compras/admin/{id}/` aceita `status` e
    `pagamento_confirmado`.
-   Se a confirmação credita o selo uma única vez e evita duplicidade em
    atualizações posteriores.
-   Se a confirmação de pagamento deve ocorrer ao mudar para
    `preparando` ou em uma etapa financeira específica.
-   Se o cancelamento aplica as regras financeiras e de autorização
    necessárias.
-   Como ocorre o estorno de selos em cancelamentos, já que ele não é
    executado por este componente.
-   Se o backend valida transições permitidas entre status.

### ## 21.[3:] COMPONENTE ADMINLOGIN --- AUTENTICAÇÃO ADMINISTRATIVA

**Arquivo/componente identificado:** `adminLogin` **Área:** Parte II ---
Área Administrativa **Responsabilidade:** autenticar integrantes da
equipe administrativa e permitir o acesso ao painel de gestão.

### 21.1 Objetivo e escopo

O componente apresenta uma tela própria de entrada para a área
administrativa da Padaria Martins. Ele coleta e-mail e senha, envia as
credenciais à API, verifica se a resposta confirma o acesso
administrativo e, em caso de sucesso, armazena os dados de autenticação
no `localStorage` antes de navegar para `/admin`.

A tela também oferece um caminho para voltar à página inicial/login dos
clientes. Esse retorno não realiza login de cliente: apenas navega para
`/`.

### 21.2 Configuração da API

A URL-base é obtida da variável de ambiente `VITE_API_BASE_URL`. Quando
ela não está definida, o componente utiliza `http://127.0.0.1:8000/api`.

As barras finais são removidas com `.replace(/\/+$/, "")`, evitando
duplicação de barras ao montar a rota.

**Endpoint de autenticação utilizado:**

-   `POST /admin/login/`
-   URL completa no padrão local:
    `http://127.0.0.1:8000/api/admin/login/`
-   Cabeçalho: `Content-Type: application/json`
-   Corpo enviado: `email` e `password`, em JSON.

O e-mail é enviado com espaços externos removidos. A senha é enviada sem
transformação.

### 21.3 Estados reativos

  -----------------------------------------------------------------------
  Estado                              Finalidade
  ----------------------------------- -----------------------------------
  `email`                             Armazena o e-mail digitado.

  `senha`                             Armazena a senha digitada.

  `erro`                              Controla a mensagem de erro
                                      apresentada na tela.

  `mostrarSenha`                      Alterna a visualização entre texto
                                      e senha oculta.

  `carregando`                        Impede envios simultâneos e
                                      controla o estado visual do botão.
  -----------------------------------------------------------------------

### 21.4 Fluxo de autenticação

1.  A função `fazerLogin` limpa a mensagem de erro anterior.
2.  Verifica se o e-mail, após remoção de espaços, e a senha foram
    informados.
3.  Se algum campo estiver vazio, apresenta a mensagem solicitando
    e-mail e senha e interrompe o processo.
4.  Se já houver uma requisição em andamento, não inicia outra.
5.  Ativa o estado de carregamento.
6.  Envia uma requisição `POST` para `/admin/login/` com as credenciais.
7.  Tenta interpretar a resposta como JSON; se a leitura falhar, utiliza
    um objeto vazio.
8.  Se a resposta HTTP não for bem-sucedida, apresenta a mensagem
    retornada em `detail`, no primeiro item de `non_field_errors` ou uma
    mensagem genérica de credenciais inválidas/ausência de acesso
    administrativo.
9.  Mesmo com resposta HTTP bem-sucedida, exige que `data.access` exista
    e que `data.is_admin` seja exatamente `true`.
10. Armazena os dados de autenticação e navega para `/admin`.
11. Em caso de erro de conexão ou execução, registra o erro no console e
    apresenta uma mensagem informando que não foi possível conectar ao
    servidor.

### 21.5 Dados armazenados no navegador

Quando o servidor confirma o acesso administrativo, o componente grava:

  -----------------------------------------------------------------------
  Chave do `localStorage`             Valor armazenado
  ----------------------------------- -----------------------------------
  `adminToken`                        `data.access`, token de acesso
                                      obrigatório para prosseguir.

  `adminRefresh`                      `data.refresh`, quando fornecido.
                                      Se não vier na resposta, a chave
                                      anterior é removida.

  `adminUsername`                     `data.username` ou, como
                                      alternativa, `Administrador`.
  -----------------------------------------------------------------------

A navegação para `/admin` só é executada depois da validação de `access`
e `is_admin` e da gravação dos dados.

**Observação:** o componente armazena o token de atualização quando
recebido, mas o código apresentado não implementa renovação automática
do token. Também não mostra rotina de logout ou limpeza geral da sessão.

### 21.6 Mensagens e tratamento de erros

-   Campos ausentes: "Informe seu e-mail e sua senha."
-   Resposta HTTP de falha: utiliza `detail`, `non_field_errors[0]` ou
    mensagem genérica de credenciais inválidas/conta sem acesso
    administrativo.
-   Resposta sem token de acesso ou sem confirmação administrativa:
    informa que o servidor não confirmou as permissões administrativas.
-   Falha de conexão: informa que não foi possível conectar ao servidor
    e orienta verificar a API.
-   O elemento de erro usa `role="alert"` e `aria-live="polite"` para
    comunicar a mensagem.

### 21.7 Elementos da interface

A tela é dividida em duas áreas em telas maiores:

-   **Painel lateral:** identidade visual da Padaria Martins, etiqueta
    de espaço exclusivo, texto de apresentação, ilustração temática de
    pão e rodapé institucional.
-   **Painel principal:** identificação da área administrativa, título
    de boas-vindas, formulário de e-mail e senha, indicação de acesso
    protegido, mensagens de erro, botão de entrada, divisor visual,
    botão para voltar ao login dos clientes e aviso de acesso restrito à
    equipe.

O botão de senha alterna entre mostrar e ocultar o conteúdo e atualiza
os atributos `aria-label` e `aria-pressed`. Durante o envio, os campos e
o botão principal ficam desabilitados, e o texto do botão muda para
"Verificando acesso...", com ícone animado.

### 21.8 Responsividade e acessibilidade

-   Acima de 850 px, o layout utiliza duas colunas.
-   Até 850 px, o painel lateral é ocultado e o formulário passa a
    ocupar uma única coluna; um ícone compacto é exibido no painel
    principal.
-   Até 480 px, são reduzidos os espaçamentos, dimensões e tamanhos
    tipográficos.
-   Os campos possuem rótulos associados por `for` e `id`, tipos
    apropriados e atributos de autocomplete.
-   Os botões possuem estados de foco visível.
-   A preferência `prefers-reduced-motion: reduce` reduz animações e
    transições.

### 21.9 Regras de negócio identificadas no frontend

**RN139 --- Validação dos campos:** o envio é interrompido quando e-mail
ou senha não são informados.

**RN140 --- Bloqueio de requisições simultâneas:** enquanto `carregando`
estiver ativo, novos envios são ignorados.

**RN141 --- Confirmação administrativa:** uma resposta de sucesso HTTP
não é suficiente; o frontend exige `access` e `is_admin === true`.

**RN142 --- Persistência da sessão administrativa:** o token de acesso é
gravado em `adminToken`; o token de atualização é gravado em
`adminRefresh` somente quando fornecido.

**RN143 --- Identificação exibida:** o nome administrativo armazenado
utiliza `data.username` ou o texto padrão `Administrador`.

**RN144 --- Separação dos acessos:** o botão de retorno navega para `/`,
sem executar autenticação de cliente.

-   Se `POST /api/admin/login/` existe e aceita `email` e `password` no
    formato enviado.
-   Se a resposta retorna `access`, `is_admin` e, quando aplicável,
    `refresh` e `username`.
-   Se `is_admin` é calculado e validado com base nas permissões reais
    do usuário no servidor, e não apenas em um valor enviado pelo
    cliente.
-   Se o endpoint rejeita credenciais inválidas e contas sem permissão
    administrativa.
-   Se existe mecanismo de renovação para `adminRefresh`, já que este
    componente apenas o armazena.
-   Se o fluxo de logout remove os dados de sessão armazenados.
-   Se o uso de `localStorage` atende aos requisitos de segurança do
    projeto.

### ## 22.[3:] COMPONENTE ADMINUSUARIOSVIEW --- CONSULTA E DETALHES DE USUÁRIOS

**Arquivo/componente identificado:** `adminUsuariosView` **Área:** Parte
II --- Área Administrativa **Responsabilidade:** consultar as contas
cadastradas, apresentar indicadores de usuários ativos e inativos,
permitir busca e filtragem e abrir os detalhes de uma conta.

### 22.1 Objetivo e escopo

O componente apresenta uma área administrativa de consulta de usuários.
Ele carrega os registros da API, calcula indicadores no frontend,
permite pesquisar por nome ou e-mail, filtrar por situação da conta e
visualizar os dados de um usuário em uma janela modal.

**Importante:** o código fornecido é de consulta. Não há funções para
criar, editar, ativar, desativar ou excluir usuários.

### 22.2 Configuração e endpoint

A URL-base utiliza `VITE_API_BASE_URL` ou, na ausência dessa variável,
`http://127.0.0.1:8000/api`. O código remove uma barra final da
URL-base.

**Endpoint de listagem:**

-   `GET /usuarios/`
-   URL completa no padrão local: `http://127.0.0.1:8000/api/usuarios/`
-   Cabeçalho de autorização: `Authorization: Bearer <adminToken>`,
    quando o token está presente no `localStorage`.

Se não houver token no armazenamento, a requisição ainda é enviada, mas
sem o cabeçalho `Authorization`; a API poderá recusá-la.

### 22.3 Estados reativos

  -----------------------------------------------------------------------
  Estado                              Finalidade
  ----------------------------------- -----------------------------------
  `usuarios`                          Lista de contas recebida da API.

  `carregando`                        Indica o carregamento da listagem.

  `erro`                              Armazena e apresenta falhas de
                                      consulta.

  `busca`                             Texto utilizado na pesquisa por
                                      nome ou e-mail.

  `filtroStatus`                      Filtro `todos`, `ativos` ou
                                      `inativos`.

  `usuarioSelecionado`                Usuário cujos detalhes estão
                                      abertos no modal.
  -----------------------------------------------------------------------

A função `carregarUsuarios` é executada automaticamente por `onMounted`
quando o componente é montado.

### 22.4 Tratamento dos formatos de resposta

A função `obterLista` aceita dois formatos principais:

-   Uma resposta que já seja um array.
-   Um objeto paginado ou estruturado com a lista em `results` ou
    `usuarios`.

Se nenhum desses formatos for encontrado, o componente utiliza uma lista
vazia.

**Contrato esperado:** o frontend trabalha com objetos de usuário que
podem conter campos como `id`, `idUsuario`, `username`, `nome`,
`first_name`, `email`, `is_active`, `ativo`, `is_superuser`,
`date_joined`, `criado_em` e `foto_perfil`. A presença e o significado
desses campos dependem da resposta real da API.

### 22.5 Normalização de nome, iniciais, situação e data

-   **Nome:** `nomeUsuario` prioriza `username`, depois `nome`,
    `first_name`, a parte do e-mail anterior ao `@` e, por último,
    `Usuário`.
-   **Iniciais:** `iniciaisUsuario` utiliza até as duas primeiras
    palavras do nome escolhido e converte suas iniciais para maiúsculas.
-   **Situação:** `usuarioAtivo` considera a conta ativa quando
    `is_active` não é exatamente `false` e `ativo` também não é
    exatamente `false`. Se qualquer um desses campos for `false`, a
    conta é considerada inativa.
-   **Data:** `formatarData` tenta interpretar a data e a exibe no
    padrão brasileiro com dia, mês abreviado e ano. Se não houver data
    ou ela for inválida, mostra `Não informado`.
-   **Foto:** quando `foto_perfil` existe, a imagem é exibida; se
    ocorrer erro no carregamento, o elemento de imagem é ocultado e as
    iniciais permanecem como alternativa visual.

### 22.6 Indicadores apresentados

O resumo superior apresenta três cartões:

1.  **Total de usuários:** quantidade total de itens em `usuarios`.
2.  **Contas ativas:** quantidade de registros considerados ativos por
    `usuarioAtivo`.
3.  **Contas inativas:** quantidade de registros considerados inativos
    por `usuarioAtivo`.

Os totais são calculados no frontend a partir da lista carregada. Não
são consultados em endpoints separados.

### 22.7 Busca e filtros

A busca considera o nome calculado por `nomeUsuario` e o e-mail. O termo
digitado é removido de espaços externos e convertido para minúsculas com
a localidade `pt-BR`.

O filtro de situação oferece:

-   `todos`: não restringe por situação.
-   `ativos`: mantém apenas contas consideradas ativas.
-   `inativos`: mantém apenas contas consideradas inativas.

A lista final é calculada por `usuariosFiltrados`, combinando a busca
textual e o filtro selecionado. O contador do painel acompanha a
quantidade de resultados filtrados.

A tabela apresenta usuário, e-mail, data de cadastro, situação e ação
para abrir detalhes. A identificação visual do tipo de conta utiliza
`is_superuser`: quando verdadeiro, mostra `Administrador`; caso
contrário, mostra `Cliente`.

### 22.8 Modal de detalhes

Ao clicar no botão de visualização de uma linha, `abrirDetalhes` atribui
o registro a `usuarioSelecionado` e abre o modal.

O modal apresenta:

-   Foto do perfil ou iniciais.
-   Nome e e-mail.
-   Identificação, priorizando `id` e depois `idUsuario`.
-   Tipo de conta, com base em `is_superuser`.
-   Data de cadastro, priorizando `date_joined` e depois `criado_em`.
-   Situação da conta, calculada por `usuarioAtivo`.

O modal pode ser fechado pelo botão de fechar, pelo botão "Fechar
detalhes" ou pelo clique na área externa do cartão (`@click.self`). O
código também declara um manipulador para Escape no elemento de
sobreposição.

O diálogo utiliza `role="dialog"`, `aria-modal="true"` e
`aria-labelledby` para identificar sua finalidade.

### 22.9 Atualização e estados de tela

O botão "Atualizar lista" executa novamente `carregarUsuarios` e fica
desabilitado durante o carregamento. O estado de carregamento apresenta
indicador visual e mensagem própria.

Quando a API retorna erro:

-   `401` ou `403`: apresenta mensagem de falta de autorização
    administrativa.
-   `404`: informa que `/api/usuarios/` não foi encontrado e orienta
    conferir a rota no Django.
-   Outros códigos HTTP: apresenta uma mensagem com o código de
    resposta.
-   Falhas de rede ou execução: utiliza a mensagem da exceção ou uma
    mensagem genérica.

A tela oferece botão "Tentar novamente" quando há erro. Quando a
consulta termina sem erro e a lista filtrada está vazia, diferencia a
ausência total de usuários de uma busca/filtro sem resultados.

### 22.10 Responsividade e apresentação

-   O cabeçalho organiza título e botão de atualização; em telas
    menores, os elementos passam a ficar em coluna.
-   Os cartões de resumo utilizam três colunas em telas maiores e uma
    coluna em telas de até 900 px.
-   Os filtros ficam lado a lado em telas maiores e em coluna em telas
    de até 700 px.
-   A tabela possui contêiner com rolagem horizontal; em telas menores,
    recebe largura mínima para preservar a leitura das colunas.
-   O modal limita sua altura à área visível e permite rolagem interna.
-   A interface utiliza estados visuais distintos para contas ativas e
    inativas, carregamento, erro e lista vazia.

### 22.11 Regras de negócio identificadas no frontend

**RN145 --- Carregamento inicial:** a listagem é solicitada
automaticamente ao montar o componente.

**RN146 --- Autorização na consulta:** quando disponível, `adminToken` é
enviado como token Bearer no cabeçalho da requisição.

**RN147 --- Formatos de listagem:** o frontend aceita array direto ou
lista em `results` ou `usuarios`.

**RN148 --- Critério de conta ativa:** a conta é considerada inativa se
`is_active` ou `ativo` for exatamente `false`; na ausência desses
valores, é considerada ativa.

**RN149 --- Busca:** a pesquisa compara o termo com nome e e-mail, sem
diferenciar maiúsculas e minúsculas conforme a localidade `pt-BR`.

**RN150 --- Filtro de situação:** a listagem pode exibir todas as
contas, apenas ativas ou apenas inativas.

**RN151 --- Tipo de conta exibido:** a identificação visual como
administrador depende de `is_superuser`; os demais registros são
apresentados como clientes.

**RN152 --- Consulta sem alteração:** o componente permite visualizar
detalhes, mas não altera os dados nem o estado das contas.

**RN153 --- Atualização manual:** o botão de atualização repete a
consulta à API.

-   Se `GET /api/usuarios/` existe e retorna a estrutura aceita pelo
    componente.
-   Se o endpoint exige autenticação e permissão administrativa no
    servidor.
-   Se o token armazenado em `adminToken` é compatível com o esquema
    Bearer utilizado pela API.
-   Quais campos são efetivamente retornados para nome, e-mail,
    identificador, situação, tipo de conta, data de cadastro e foto de
    perfil.
-   Se a API utiliza paginação. O componente lê `results`, mas não
    implementa busca automática de páginas seguintes; assim, em uma
    resposta paginada, pode apresentar somente os registros da página
    recebida.
-   Se `is_active` e `ativo` podem coexistir e qual campo deve
    prevalecer caso tenham valores divergentes. No frontend atual,
    qualquer `false` torna a conta inativa.
-   Se `is_superuser` é o critério correto para identificar
    administradores na interface ou se o projeto utiliza outro campo de
    perfil/permissão.
-   Se os valores de `foto_perfil` são URLs acessíveis pelo navegador.
-   Se os formatos de data retornados pela API são interpretados
    corretamente pelo navegador e pelo fuso horário esperado.

### 23. `adminProdutosView` --- gerenciamento de produtos

**Arquivo/componente:** `adminProdutosView` (componente Vue da área
administrativa de produtos).

**Localização documental:** exclusivamente na Parte II --- Área
Administrativa.

#### 23.1 Objetivo e escopo

A tela permite consultar e administrar o catálogo de produtos da Padaria
Martins. Pelo frontend apresentado, o administrador pode:

-   visualizar os produtos cadastrados;
-   pesquisar produtos pelo nome;
-   filtrar produtos por categoria;
-   consultar indicadores de quantidade de produtos, favoritos e
    produtos com desconto;
-   cadastrar um produto;
-   editar os dados de um produto;
-   marcar ou desmarcar um produto como favorito;
-   excluir um produto, após confirmação.

O componente não apresenta funções de gerenciamento de estoque,
disponibilidade, variações, upload de imagem ou histórico de alterações.

#### 23.2 Configuração da API e autenticação

A URL base é obtida de `VITE_API_BASE_URL`, com fallback para
`http://127.0.0.1:8000/api`. As barras finais são removidas para montar
os endereços das requisições. O componente também calcula `API_ORIGIN`,
removendo o sufixo `/api`, para resolver caminhos de imagens servidas
pelo backend.

O token administrativo é lido de `localStorage` pela chave `adminToken`.
Quando existe, é enviado no cabeçalho:

`Authorization: Bearer <adminToken>`

O cabeçalho `Content-Type: application/json` é enviado nas requisições
que possuem corpo. O componente centraliza as chamadas na função
`requisicao`, que trata falhas de conexão, respostas HTTP e conversão de
respostas JSON ou texto. Respostas com status `204` são tratadas sem
conteúdo.

#### 23.3 Endpoints utilizados

  ----------------------------------------------------------------------------
  Método                  Endpoint relativo à API base Finalidade
  ----------------------- ---------------------------- -----------------------
  `GET`                   `/produtos/`                 Carregar a lista de
                                                       produtos.

  `GET`                   `/categorias/`               Carregar as categorias
                                                       disponíveis.

  `POST`                  `/produtos/`                 Cadastrar um novo
                                                       produto.

  `PATCH`                 `/produtos/{id}/`            Atualizar os dados de
                                                       um produto existente.

  `DELETE`                `/produtos/{id}/`            Excluir um produto.

  `PATCH`                 `/produtos/{id}/favorito/`   Alterar somente o
                                                       estado de favorito.
  ----------------------------------------------------------------------------

O identificador utilizado nas operações individuais é `idProduto`.

#### 23.4 Estados reativos

O componente mantém estados para:

-   `produtos` e `categorias`: dados carregados da API;
-   `busca` e `categoriaSelecionada`: critérios de pesquisa e filtragem;
-   `modalAberto`, `modoEdicao` e `produtoEditando`: controle do
    formulário de cadastro/edição;
-   `carregando`, `salvando` e `excluindo`: estados das operações;
-   `erro` e `mensagem`: retorno visual de falhas e sucessos;
-   `confirmacaoExclusao`: produto selecionado para confirmação de
    exclusão;
-   `formulario`: nome, preço, desconto, imagem, ingredientes da base e
    do creme, favorito e categorias selecionadas.

#### 23.5 Carregamento e formatos de resposta

Ao montar o componente, `onMounted` executa em paralelo o carregamento
de produtos e categorias, usando `Promise.all`.

A função `normalizarLista` aceita respostas no formato de array direto
ou listas contidas nas propriedades `results` ou `data`. Outros formatos
resultam em uma lista vazia.

Se a consulta de produtos falhar, a mensagem é apresentada na tela. Se a
consulta de categorias falhar, o erro é enviado ao console e a lista de
categorias é definida como vazia; a tela continua podendo exibir os
produtos.

#### 23.6 Categorias e filtros

As categorias disponíveis são construídas a partir da união entre:

1.  categorias retornadas pelo endpoint `/categorias/`;
2.  categorias representadas como objetos dentro dos produtos
    carregados.

A identificação aceita `idCategoria` ou `id`; o nome aceita
`nome_categoria` ou `nome`. O mapa interno evita duplicação pelo
identificador.

A busca compara o termo digitado com o campo `nome` do produto, sem
diferenciar maiúsculas e minúsculas conforme a localidade `pt-BR`. O
filtro de categoria verifica se ao menos uma categoria do produto possui
o identificador selecionado. A opção inicial é "todas".

A tela também permite limpar o texto de busca. Quando não há resultados,
a mensagem diferencia uma pesquisa sem correspondências de um catálogo
realmente vazio.

#### 23.7 Indicadores do catálogo

Três indicadores são calculados sobre a lista completa carregada, e não
apenas sobre os produtos filtrados:

-   **Produtos cadastrados:** quantidade total de itens em `produtos`;
-   **Favoritos:** quantidade de produtos cujo campo `favorito` é
    verdadeiro;
-   **Produtos em promoção:** quantidade de produtos cujo campo
    `desconto` é maior que zero.

O contador apresentado junto ao catálogo, por sua vez, utiliza a
quantidade de `produtosFiltrados`.

#### 23.8 Dados do produto e formulário

O formulário trabalha com os seguintes campos:

  -----------------------------------------------------------------------
  Campo                               Comportamento observado
  ----------------------------------- -----------------------------------
  `nome`                              Texto obrigatório, com limite de
                                      200 caracteres no input.

  `preco`                             Preço de venda obrigatório,
                                      informado como texto e convertido
                                      para número.

  `desconto`                          Percentual entre 0 e 100; começa em
                                      `0`.

  `imagem`                            Caminho ou URL em texto; pode ficar
                                      vazio.

  `ingredientes_base`                 Texto livre para os ingredientes da
                                      base.

  `ingredientes_creme`                Texto livre para os ingredientes do
                                      creme.

  `favorito`                          Valor booleano controlado por
                                      checkbox.

  `categorias`                        Lista de identificadores numéricos
                                      das categorias selecionadas.
  -----------------------------------------------------------------------

Na edição, os valores atuais do produto preenchem o formulário. Os
identificadores das categorias são normalizados para texto durante a
seleção e convertidos para números ao montar o objeto enviado à API.

O formulário é dividido visualmente em informações principais, imagem,
categorias e ingredientes. O modal usa `Teleport` para ser renderizado
no `body`, e `Transition` para a animação de abertura e fechamento.

#### 23.9 Conversão de preços e prévia de desconto

A função `converterPreco` aceita números em formato textual brasileiro,
removendo espaços e, quando há vírgula, removendo pontos de milhar e
substituindo a vírgula por ponto decimal.

Antes de salvar, o frontend verifica:

-   se o nome foi informado;
-   se o preço foi informado, é numérico e não é negativo;
-   se o desconto é numérico e está entre 0 e 100.

O preço e o desconto são enviados com duas casas decimais. A prévia do
preço final é calculada por:

`preço final = preço × (1 − desconto / 100)`

A listagem também exibe o preço original quando há desconto, o preço
calculado, o percentual de desconto e a economia correspondente. Os
valores são formatados como moeda brasileira (`BRL`).

#### 23.10 Resolução e apresentação de imagens

O componente não envia arquivos de imagem. O campo de imagem recebe um
caminho ou URL textual. A função `getImageUrl` resolve os seguintes
casos:

-   URLs `http`, `https`, `data` e `blob`: são utilizadas diretamente;
-   nome de arquivo encontrado em `../../assets/img/*`: utiliza o
    endereço local importado pelo `import.meta.glob`;
-   caminho iniciado por `/`: é combinado com `API_ORIGIN`;
-   caminho iniciado por `media/`: é combinado com a origem da API;
-   outros caminhos com `/`: são combinados com a origem da API;
-   nome simples de arquivo: é convertido em caminho sob `/media/`.

Em caso de falha no carregamento da imagem, o elemento `img` é ocultado
e o contêiner recebe a classe `sem-imagem`. No evento de carregamento
bem-sucedido, a imagem é exibida e essa classe é removida.

#### 23.11 Cadastro e edição

No cadastro, o formulário é limpo e o modal é aberto em modo de criação.
Ao salvar, o frontend monta um objeto com os campos do produto e envia
`POST /produtos/`.

Na edição, o produto selecionado é armazenado em `produtoEditando`, os
campos são preenchidos com os dados existentes e a operação envia
`PATCH /produtos/{id}/`. Se não houver `idProduto`, a operação é
interrompida com uma mensagem de erro.

Após uma operação bem-sucedida, o modal é fechado e a lista de produtos
é carregada novamente. O botão de salvar é bloqueado enquanto a operação
está em andamento. O fechamento do modal também é impedido durante o
salvamento.

#### 23.12 Favoritos

Cada cartão de produto apresenta um botão para alternar o favorito. A
ação envia `PATCH /produtos/{id}/favorito/` com o corpo JSON contendo o
novo booleano `favorito`.

Somente depois da resposta bem-sucedida o objeto do produto na lista
local é atualizado. A interface informa se o produto foi adicionado ou
removido dos favoritos.

#### 23.13 Exclusão e tratamento de conflitos

O botão de exclusão abre um modal de confirmação com o nome do produto.
A exclusão só é executada após a confirmação e envia
`DELETE /produtos/{id}/`.

Após sucesso, o produto é removido da lista local e a mensagem de
confirmação é apresentada. Se a API retornar `409`, o frontend exibe a
mensagem de `erro` ou `detail` retornada pelo servidor; na ausência
delas, informa que o produto está vinculado a compras anteriores e não
pode ser excluído.

O componente também trata respostas `401` (sessão administrativa
expirada ou token inválido), `403` (permissão insuficiente) e `404`
(endereço não encontrado), além de exibir detalhes de outros erros
retornados pela API.

#### 23.14 Elementos da interface e estados vazios

A interface contém cabeçalho com ação "Novo produto", cartões de
indicadores, campo de busca, seletor de categoria, grade de produtos,
mensagens de sucesso/erro e estados de carregamento e lista vazia.

Cada cartão pode apresentar imagem, número sequencial na lista filtrada,
selo percentual de desconto, botão de favorito, categorias, nome, preço
e ações de editar/excluir.

O estado vazio oferece uma ação para cadastrar o primeiro produto quando
o catálogo está realmente vazio. Quando a busca ou o filtro não encontra
correspondências, a tela orienta a alterar os critérios.

#### 23.15 Regras de negócio identificadas no frontend

**RN154 --- Carregamento inicial:** produtos e categorias são
solicitados em paralelo quando o componente é montado.

**RN155 --- Autenticação da API:** o token `adminToken`, quando
existente, é enviado como Bearer nas requisições.

**RN156 --- Busca por nome:** a pesquisa considera o nome do produto e
ignora diferenças de maiúsculas/minúsculas conforme `pt-BR`.

**RN157 --- Filtro por categoria:** um produto é exibido quando possui
ao menos uma categoria com o identificador selecionado.

**RN158 --- Indicadores gerais:** totais de produtos, favoritos e
promoções são calculados sobre a lista completa carregada.

**RN159 --- Desconto válido:** o frontend aceita desconto numérico de 0%
a 100%, inclusive.

**RN160 --- Preço válido:** o preço é obrigatório, deve ser numérico e
não pode ser negativo. O código não impõe preço estritamente maior que
zero.

**RN161 --- Cadastro e edição:** cadastro utiliza `POST /produtos/`;
edição utiliza `PATCH /produtos/{id}/`.

**RN162 --- Categorias no envio:** os identificadores selecionados são
convertidos para números no payload.

**RN163 --- Favorito:** a alteração é enviada ao endpoint específico de
favorito e o estado local só muda após sucesso.

**RN164 --- Exclusão confirmada:** a exclusão depende de confirmação
explícita no modal.

**RN165 --- Proteção contra exclusão durante operação:** o botão de
exclusão e o fechamento do modal de confirmação são bloqueados enquanto
a exclusão está em andamento.

**RN166 --- Imagens:** o campo aceita caminhos ou URLs, mas o componente
não implementa seleção nem upload de arquivos.


### PARTE III --- BACKEND E API

Esta parte documenta os arquivos Django e Django REST Framework
fornecidos. O código apresentado contém os modelos de dados,
serializers, rotas e views da aplicação. A configuração global do
projeto (por exemplo, `settings.py`, autenticação DRF, banco
efetivamente configurado, migrations e middlewares) não foi enviada; por
isso, não se presume qual SGBD está em uso nem se as migrations já foram
aplicadas.

### 24. Modelagem de dados --- `models.py`

#### 24.1 Categoria

O modelo `Categoria` representa as categorias do catálogo.

-   Chave primária explícita: `idCategoria` (`AutoField`).
-   Campo `nome_categoria`, texto de até 100 caracteres.
-   Ordenação padrão pelo nome da categoria.
-   Nome singular e plural configurados no Django Admin.
-   `__str__` retorna o nome da categoria.

#### 24.2 Produto

O modelo `Produto` armazena os dados comerciais e de apresentação de
cada item.

  -----------------------------------------------------------------------
  Campo                               Tipo e comportamento
  ----------------------------------- -----------------------------------
  `idProduto`                         Chave primária `AutoField`.

  `nome`                              Texto de até 200 caracteres.

  `preco`                             Decimal com até 10 dígitos e 2
                                      casas; padrão `0.00`; mínimo zero.

  `desconto`                          Decimal com 5 dígitos e 2 casas;
                                      padrão zero; validadores de 0 a
                                      100%.

  `favorito`                          Booleano, padrão falso.

  `imagem`                            Texto de até 255 caracteres,
                                      opcional e anulável.

  `ingredientes_base` e               Textos opcionais e anuláveis.
  `ingredientes_creme`                

  `avaliacao`                         Float de 0 a 5, padrão zero;
                                      comentário do código indica que
                                      deve refletir as avaliações.

  `categorias`                        Muitos-para-muitos com `Categoria`,
                                      relação reversa `produtos`.
  -----------------------------------------------------------------------

A propriedade `preco_com_desconto` calcula `preco × (1 − desconto/100)`.
O model não declara `save()` ou sinal para recalcular automaticamente
`avaliacao`; no serializer, a média apresentada é calculada a partir das
avaliações existentes. A ordenação padrão é pelo nome.

#### 24.3 Avaliacao

Cada avaliação pertence a um usuário e a um produto:

-   `usuario`: FK para `settings.AUTH_USER_MODEL`, exclusão em cascata e
    relação reversa `avaliacoes`.
-   `produto`: FK para `Produto`, exclusão em cascata e relação reversa
    `avaliacoes`.
-   `nota`: inteiro positivo com validadores de 1 a 5.
-   `comentario`: texto em branco permitido.
-   `criado_em`: preenchido automaticamente na criação.
-   Restrição única `uma_avaliacao_por_usuario_produto`: impede mais de
    uma avaliação do mesmo usuário para o mesmo produto.
-   Ordenação da mais recente para a mais antiga.

A restrição do banco complementa a validação feita no serializer,
protegendo também contra duplicidade em operações concorrentes.

#### 24.4 Compra

O modelo `Compra` registra o pedido do cliente.

-   `idCompra`: chave primária.
-   `usuario`: FK para o usuário autenticado, exclusão em cascata e
    relação reversa `compras`.
-   `nome`, `telefone` e `forma_pagamento`: dados de identificação e
    pagamento informados no pedido.
-   `pagamento_confirmado`: booleano padrão falso.
-   `pagamento_confirmado_em`: data/hora opcional da confirmação.
-   `selo_creditado`: booleano padrão falso, usado para impedir crédito
    repetido de fidelidade.
-   `criado_em`: preenchido automaticamente.
-   Ordenação decrescente por data de criação.

O model não define um campo total. O total é calculado a partir dos
itens relacionados.

#### 24.5 CarteiraFidelidade

A carteira possui relação um-para-um com o usuário
(`related_name="carteira_fidelidade"`).

-   `selos`: inteiro pequeno não negativo, limitado pelos validadores a
    `TOTAL_SELOS = 10`; padrão zero.
-   `criado_em` e `atualizado_em`: datas automáticas.
-   `progresso`: propriedade que calcula percentual de selos em relação
    a dez.
-   `faltam`: quantidade restante até dez.
-   `cartao_completo`: verdadeiro quando a quantidade é igual ou
    superior a dez.

A view expõe `progresso` como a quantidade de selos, não como
percentual; esse contrato é detalhado na seção 26.7.

#### 24.6 CupomFidelidade

O cupom pertence a um usuário e contém:

-   `codigo`: texto de até 30 caracteres, único globalmente.
-   `titulo` e `descricao`.
-   `tipo`: `produto` ou `desconto`.
-   `icone`: texto opcional.
-   `status`: `disponivel` ou `utilizado`, padrão disponível.
-   `criado_em` e `utilizado_em`.
-   `compra`: FK opcional para `Compra`, com `SET_NULL` quando a compra
    for excluída e relação reversa `cupons_utilizados`.

A ordenação é decrescente por criação. O model não contém campos
numéricos de percentual de desconto, produto premiado ou validade do
cupom; os prêmios são representados no código por título, descrição e
tipo.

#### 24.7 ItemCompra

`ItemCompra` associa uma compra a produtos e preserva os valores
históricos:

-   `idItemCompra`: chave primária.
-   `compra`: FK com exclusão em cascata e relação reversa `itens`.
-   `produto`: FK com `on_delete=PROTECT`; um produto utilizado em
    compra não pode ser excluído enquanto houver itens vinculados.
-   `quantidade`: inteiro positivo, padrão um e mínimo um.
-   `preco_unitario`: decimal com duas casas e mínimo zero.

O preço unitário é gravado no momento da compra, evitando que uma
alteração posterior no preço do catálogo modifique o histórico
financeiro.

#### 24.8 Relações principais

-   `Categoria` ↔ `Produto`: muitos-para-muitos.
-   `Produto` → `Avaliacao`: um produto pode possuir várias avaliações.
-   `Usuario` → `Avaliacao`: um usuário pode avaliar vários produtos,
    respeitando uma avaliação por produto.
-   `Usuario` → `Compra`: um usuário pode realizar várias compras.
-   `Compra` → `ItemCompra`: uma compra possui vários itens.
-   `Produto` → `ItemCompra`: um produto pode aparecer em vários itens
    de compra; a exclusão é protegida.
-   `Usuario` → `CarteiraFidelidade`: uma carteira por usuário.
-   `Usuario` → `CupomFidelidade`: um usuário pode possuir vários
    cupons.
-   `Compra` → `CupomFidelidade`: um cupom pode referenciar
    opcionalmente uma compra.

### 25. Serialização --- `serializers.py`

#### 25.1 CategoriaSerializer

Expõe `idCategoria` e `nome_categoria`.

#### 25.2 CategoriasProdutoField

Campo personalizado usado por `ProdutoSerializer`:

-   Na leitura, devolve a lista completa de categorias serializadas.
-   Na escrita, exige uma lista de identificadores.
-   Rejeita booleanos, valores não inteiros, IDs menores que um e
    categorias inexistentes.
-   Remove IDs repetidos sem duplicar a associação.
-   Cada ID válido é resolvido por consulta a `Categoria.idCategoria`.

Assim, a API recebe IDs na escrita, mas devolve objetos de categoria na
leitura.

#### 25.3 ProdutoSerializer

Expõe `idProduto`, nome, preço, desconto, preço com desconto, favorito,
imagem, categorias, ingredientes, avaliação e quantidade de avaliações.

`avaliacao` e `quantidade_avaliacoes` são somente leitura. O preço final
é calculado com `Decimal`, arredondamento `ROUND_HALF_UP` e duas casas
decimais. A quantidade vem da anotação `quantidade_avaliacoes`, quando
disponível, ou de uma contagem relacionada.

Na representação final, o serializer agrega `Avg("nota")` e
`Count("id")` das avaliações do produto, substituindo o valor persistido
de `Produto.avaliacao` na resposta por uma média arredondada para uma
casa decimal. Portanto, o valor devolvido representa a média calculada
no momento da serialização.

No cadastro, categorias são removidas dos dados validados, o produto é
criado e as relações são definidas com `.set()`. Na edição, as
categorias só são alteradas se o campo tiver sido enviado. O campo
`avaliacao` é descartado da escrita.

#### 25.4 AvaliacaoSerializer

Expõe o identificador, produto, nome do produto, nome do usuário, nota,
comentário e data de criação. `nome_produto` e `nome_usuario` são campos
somente leitura; o produto é recebido como chave primária.

Valida nota entre 1 e 5. Na validação do produto, verifica se o usuário
já possui avaliação para aquele produto, excluindo a própria instância
durante edição. A criação exige usuário autenticado e associa
`request.user` automaticamente.

A elegibilidade por compra não é verificada no serializer: ela é
aplicada pela view de criação de avaliações.

#### 25.5 ItemCompraSerializer

Retorna o produto completo em modo somente leitura, quantidade, preço
unitário e subtotal calculado como quantidade × preço unitário, com
`Decimal` e arredondamento para duas casas.

#### 25.6 CompraSerializer

Retorna `idCompra`, nome, telefone, forma de pagamento, status, data,
itens e total. Itens, status, data, identificador e total são somente
leitura no serializer.

O total é calculado pela soma dos subtotais dos itens relacionados. O
cadastro de compras não depende de escrita aninhada pelo serializer: a
view cria a compra e os `ItemCompra` manualmente.

### 26. Rotas da API --- `urls.py`

  -----------------------------------------------------------------------------------------
  Método(s)               Rota                                      View / finalidade
  implementado(s)                                                   
  ----------------------- ----------------------------------------- -----------------------
  GET, POST               `/produtos/`                              Lista produtos ou
                                                                    cadastra produto (POST
                                                                    restrito a
                                                                    administrador).

  GET, PUT, PATCH, DELETE `/produtos/{id}/`                         Consulta, atualiza ou
                                                                    exclui produto.

  PATCH                   `/produtos/{id}/favorito/`                Atualiza o booleano
                                                                    favorito.

  GET                     `/categorias/`                            Lista categorias.

  GET, POST               `/compras/`                               Histórico do usuário ou
                                                                    criação de compra.

  GET, POST               `/avaliacoes/`                            Lista avaliações ou
                                                                    registra uma avaliação.

  PATCH                   `/avaliacoes/{id}/`                       Edita avaliação do
                                                                    próprio usuário.

  GET                     `/compras/admin/`                         Lista todas as compras
                                                                    para administração.

  PATCH                   `/compras/admin/{id}/`                    Atualiza status e/ou
                                                                    confirmação de
                                                                    pagamento.

  GET                     `/fidelidade/carteira/`                   Consulta/cria carteira
                                                                    do usuário.

  GET                     `/fidelidade/cupons/`                     Lista cupons do
                                                                    usuário.

  POST                    `/fidelidade/cupons/{codigo}/utilizar/`   Valida se o cupom do
                                                                    usuário está
                                                                    disponível.

  GET                     `/fidelidade/admin/cupons/`               Lista/pesquisa cupons
                                                                    (admin).

  PATCH                   `/fidelidade/admin/cupons/{id}/`          Marca cupom como
                                                                    utilizado (admin).

  GET                     `/admin/dashboard/`                       Retorna indicadores e
                                                                    dados do dashboard
                                                                    (admin).
  -----------------------------------------------------------------------------------------

A rota `compras/admin/{id}/` usa a mesma classe `AdminComprasView` e
encaminha o identificador para o método `patch`. Não há método `GET` de
detalhe nessa view.

### 27. Regras e fluxos implementados em `views.py`

#### 27.1 Configuração da fidelidade e permissões

Constantes do backend:

-   `TOTAL_SELOS_FIDELIDADE = 10`.
-   `VALOR_MINIMO_FIDELIDADE = Decimal("20.00")`.
-   Prêmios possíveis: torta grátis, 10%, 25% ou 50% de desconto, pão
    grátis, café grátis e doce grátis.

Cada prêmio é escolhido aleatoriamente. Os dados registrados no cupom
incluem tipo, título, descrição e ícone Font Awesome.

A função `usuario_e_admin` considera administrador quem está autenticado
e possui `is_staff` ou `is_superuser`. Respostas auxiliares retornam 401
para não autenticado e 403 para falta de permissão.

#### 27.2 Produtos

`ProdutoListView.get` lista produtos em ordem alfabética, faz prefetch
das categorias e aceita filtro opcional `?categoria=`, aplicado por
correspondência parcial e sem distinção de maiúsculas/minúsculas ao nome
da categoria.

`ProdutoListView.post` exige autenticação e perfil administrativo.
Valida os dados com `ProdutoSerializer`, cria o produto dentro de
`transaction.atomic()` e responde 201 com mensagem e produto
serializado.

`ProdutoDetailView` permite consulta individual. PUT substitui os dados
enviados e PATCH permite atualização parcial. Ambas as operações de
escrita exigem usuário autenticado e administrador. DELETE também exige
administrador.

A exclusão de produto é executada em transação. Se `ItemCompra.produto`
impedir a exclusão por `PROTECT`, a view captura `ProtectedError` e
retorna HTTP 409 com explicação de que o histórico de compras precisa
ser preservado.

#### 27.3 Favoritos

`ProdutoFavoritoView.patch` localiza o produto e recebe `favorito`. Se o
campo não for enviado, mantém o valor atual. O valor precisa ser
booleano; caso contrário, retorna 400. Em seguida, atualiza somente esse
campo e responde com o novo estado.

**Ponto de atenção:** diferentemente das views administrativas de
produtos, essa view não declara `IsAuthenticated` nem verifica
`usuario_e_admin`. No código enviado, o endpoint de favorito não possui
bloqueio explícito de autenticação ou perfil. Como `favorito` está no
próprio modelo `Produto`, o estado é global ao produto, não individual
por usuário.

#### 27.4 Categorias

`CategoriaListView.get` retorna todas as categorias em ordem alfabética,
com `idCategoria` e `nome_categoria`. Não há método
POST/PUT/PATCH/DELETE nessa view.

#### 27.5 Criação e consulta de compras

`CompraCreateView` usa `IsAuthenticated`.

No GET, retorna somente as compras do usuário autenticado, ordenadas da
mais recente para a mais antiga, incluindo itens, produtos e categorias.

No POST, a view:

1.  Lê e normaliza `nome`, `telefone` e `formaPagamento` (convertendo a
    forma de pagamento para minúsculas).
2.  Aceita somente `pix` ou `cartao` como forma de pagamento.
3.  Exige nome, telefone e lista não vazia de itens.
4.  Para cada item, valida o identificador `idProduto` e a quantidade
    (aceita `quantidade` ou, como alternativa, `qtd`). Booleanos,
    números não inteiros, IDs menores que um e quantidades menores que
    um são rejeitados.
5.  Confere a existência de cada produto.
6.  Calcula o preço unitário com o desconto vigente no produto no
    momento da compra.
7.  Cria a `Compra` vinculada a `request.user` e cria os itens em lote
    com `bulk_create`.
8.  Reconsulta a compra com os relacionamentos necessários e retorna o
    `CompraSerializer` com HTTP 201.

O preço é calculado no servidor; o cliente não determina o valor
unitário enviado ao banco. A operação está protegida por
`transaction.atomic`, de modo que falhas durante a criação não devem
deixar uma compra parcialmente registrada.

#### 27.6 Avaliações

As views de avaliação exigem autenticação.

No GET de `/avaliacoes/`:

-   sem parâmetro `produto`, retorna avaliações do usuário autenticado;
-   com `?produto={id}`, valida o ID e retorna avaliações daquele
    produto, sem restringir a consulta ao autor.

No POST, o serializer valida os dados e a view verifica se o usuário
comprou o produto em uma compra com `pagamento_confirmado=True` e status
diferente de `cancelado`. Sem essa condição, responde 403. A criação é
feita em transação; `IntegrityError` é convertido em mensagem de
avaliação duplicada.

No PATCH de `/avaliacoes/{id}/`, a avaliação precisa pertencer ao
usuário autenticado. Não é permitido trocar o produto da avaliação. Os
demais campos permitidos pelo serializer podem ser atualizados
parcialmente.

**Observação de integração:** o backend aceita apenas uma avaliação por
usuário/produto e exige compra paga e não cancelada. A interface cliente
documentada na Parte I deve apresentar mensagens compatíveis com esses
retornos.

#### 27.7 Carteira e crédito de selos

`CarteiraFidelidadeView.get` cria uma carteira para o usuário se ainda
não existir e retorna usuário, quantidade de selos, total necessário,
faltam, indicador de cartão completo e datas.

No JSON da view, `progresso` recebe diretamente `selos` (quantidade
inteira), embora a propriedade `CarteiraFidelidade.progresso` do model
calcule um percentual. Portanto, consumidores da API devem interpretar
`progresso` como quantidade de selos, conforme a resposta atual, ou o
contrato deve ser uniformizado futuramente.

O crédito é realizado pela função `creditar_selo_da_compra`, chamada no
fluxo administrativo quando o pagamento passa a confirmado:

-   Se `selo_creditado` já for verdadeiro, não credita novamente.
-   Calcula o total pelos itens e preços unitários gravados.
-   Se o total for inferior a R\$ 20,00, marca `selo_creditado=True`,
    mas não adiciona selo.
-   A partir de R\$ 20,00, obtém/bloqueia a carteira do usuário,
    adiciona um selo e salva.
-   Ao atingir dez selos, cria um cupom aleatório e zera a contagem da
    carteira.
-   Marca a compra como processada para impedir novo crédito.

O código usa `select_for_update` para bloquear o usuário/carteira
durante o crédito e a view administrativa de compra também bloqueia a
compra. O fluxo ocorre dentro da transação do PATCH administrativo.

#### 27.8 Cupons do cliente

`CupomFidelidadeListView.get` retorna todos os cupons do usuário
autenticado e também separa os mesmos registros em `disponiveis` e
`utilizados`.

`serializar_cupom_fidelidade` retorna identificador, código, título,
descrição, tipo, ícone, status, datas e `compra_id`.

`CupomFidelidadeUtilizarView.post` procura o cupom pelo código sem
diferenciar maiúsculas/minúsculas, sempre filtrando também pelo usuário
autenticado. A view apenas valida e informa se o cupom está disponível.
Apesar do nome "utilizar", o método não altera `status`, não preenche
`utilizado_em` e não associa uma compra.

#### 27.9 Gerenciamento administrativo de cupons

`AdminCuponsFidelidadeView` exige autenticação e verifica `is_staff` ou
`is_superuser`.

GET lista todos os cupons, permite pesquisa parcial por código com
`?busca=` e retorna a lista, total, quantidade disponível e quantidade
utilizada. Os dados incluem ID do usuário, nome do cliente e e-mail.

PATCH localiza e bloqueia o cupom. A ação administrativa aceita apenas o
status `utilizado` (ou usa esse valor como padrão), registra
`timezone.now()` em `utilizado_em` e salva ambos os campos. Se já
estiver utilizado, responde sem repetir a alteração.

#### 27.10 Dashboard administrativo

`AdminDashboardView.get` exige administrador e monta um resumo para os
seis meses que incluem o mês atual e os cinco anteriores.

A resposta contém:

-   `resumo`: quantidade total de produtos, categorias, compras,
    usuários e cupons;
-   `grafico`: seis entradas mensais com abreviação do mês, quantidade
    de encomendas e faturamento;
-   `ultimas_encomendas`: até cinco compras mais recentes, com cliente,
    data, forma de pagamento, status e total;
-   `mais_vendidos`: até cinco produtos com maior quantidade vendida,
    número de compras distintas, preço e imagem.

O faturamento e as quantidades são agregados no banco por mês; meses sem
registros são preenchidos com zero na montagem do gráfico.

#### 27.11 Administração de compras e confirmação de pagamento

`AdminComprasView` exige usuário autenticado e administrador.

GET retorna todas as compras, com dados do cliente, e-mail, forma de
pagamento, status, datas, itens, total, confirmação de pagamento, data
da confirmação e indicador de selo creditado.

PATCH aceita pelo menos um dos campos `status` e `pagamento_confirmado`:

-   `status` deve pertencer às opções declaradas no model.
-   `pagamento_confirmado` precisa ser booleano.
-   Não permite confirmar pagamento se a compra estiver cancelada.
-   Na primeira confirmação, define `pagamento_confirmado=True` e
    registra a data/hora.
-   Ao processar confirmação verdadeira, chama `creditar_selo_da_compra`
    e inclui o resultado da fidelidade na resposta.
-   Ao receber falso, remove a confirmação e a data, mas não desfaz
    eventual selo já creditado nem remove cupom gerado.
-   Retorna a compra atualizada e, quando aplicável, o resultado do
    processamento de fidelidade.

A atualização é transacional e bloqueia a compra com
`select_for_update`. O código não implementa uma transição automática de
status quando o pagamento é confirmado.

### 28. Regras de negócio do backend

**RN302 --- Categoria obrigatória no catálogo:** cada produto se
relaciona com categorias por meio de muitos-para-muitos; a escrita do
serializer recebe uma lista de IDs.

**RN303 --- Faixa de desconto:** o desconto do produto deve estar entre
0% e 100%.

**RN304 --- Preço não negativo:** o preço e o preço unitário de item de
compra possuem validadores de valor mínimo zero.

**RN305 --- Preço histórico:** cada item armazena o preço unitário
calculado no momento da compra, incluindo o desconto vigente.

**RN306 --- Proteção do histórico:** produto referenciado por item de
compra não pode ser excluído; a API responde 409 nesse caso.

**RN307 --- Favorito global:** o campo `favorito` pertence ao produto,
portanto não representa uma lista individual de favoritos por usuário.

**RN308 --- Avaliação única:** o banco impede mais de uma avaliação do
mesmo usuário para o mesmo produto.

**RN309 --- Avaliação de compra válida:** só pode ser criada avaliação
para produto comprado pelo usuário em compra paga e não cancelada.

**RN310 --- Nota:** a avaliação aceita nota inteira de 1 a 5.

**RN311 --- Compra autenticada:** a consulta e a criação de compras
exigem usuário autenticado; a compra é associada ao usuário da sessão,
não a um ID informado pelo cliente.

**RN312 --- Formas de pagamento aceitas:** a criação da compra aceita
`pix` e `cartao` após normalização para minúsculas.

**RN313 --- Quantidade mínima:** cada item da compra deve ter quantidade
inteira maior ou igual a um.

**RN314 --- Preço calculado no servidor:** a API ignora preço informado
pelo cliente e calcula o preço final a partir do cadastro do produto.

**RN315 --- Confirmação administrativa:** somente administrador pode
consultar/alterar compras administrativas e confirmar o pagamento pelo
endpoint apresentado.

**RN316 --- Crédito mínimo de selo:** compra de pelo menos R\$ 20,00
recebe um selo quando o pagamento é confirmado e a compra ainda não foi
processada.

**RN317 --- Idempotência do crédito:** `selo_creditado` impede que a
mesma compra credite selo mais de uma vez.

**RN318 --- Cartão de fidelidade:** dez selos completam o cartão, geram
um cupom aleatório e reiniciam a contagem em zero.

**RN319 --- Cupom pessoal:** listagem e validação do cupom do cliente
filtram pelo usuário autenticado.

**RN320 --- Validação não é utilização:** o endpoint do cliente verifica
disponibilidade do cupom, mas não altera seu status.

**RN321 --- Uso administrativo do cupom:** administrador pode marcar
cupom disponível como utilizado, registrando data/hora.

**RN322 --- Dashboard por período:** o gráfico cobre os seis meses
incluindo o atual.

**RN323 --- Critérios de faturamento:** faturamento mensal e produtos
mais vendidos consideram compras pagas e não canceladas; contagem mensal
de encomendas inclui todos os status.

**RN324 --- Permissão administrativa:** as views administrativas
verificam `is_staff` ou `is_superuser`, além de autenticação.

### 29. Pontos de atenção e verificações de integração

Os itens abaixo são observações derivadas diretamente do código enviado
e devem ser avaliados antes de considerar o backend concluído:

1.  **Favoritos sem proteção explícita:** `ProdutoFavoritoView` não
    exige autenticação nem administrador, embora permita alterar um
    campo persistido globalmente no produto. Confirmar se isso é
    intencional ou se deve ser protegido.
2.  **Favoritos compartilhados:** o modelo contém um único booleano
    `Produto.favorito`; não há relação usuário-produto. Isso significa
    que a ação de um usuário altera o estado global exibido a todos.
3.  **Cupom do cliente não é consumido:**
    `/fidelidade/cupons/{codigo}/utilizar/` apenas valida. O consumo
    real ocorre no PATCH administrativo de cupons. Confirmar se o fluxo
    desejado é esse ou se falta uma etapa de vinculação à compra.
4.  **Cupom sem aplicação financeira:** o model não armazena percentual
    de desconto nem produto específico do prêmio; o código registra o
    tipo e a descrição. O cálculo de desconto de um cupom na compra não
    aparece no código fornecido.
5.  **Pagamento é marcado manualmente:** a criação de compra não integra
    gateway nem confirma pagamento por PIX/cartão. A confirmação é feita
    pelo PATCH administrativo. A tela PIX documentada na Parte I também
    é demonstrativa; não há integração de pagamento neste backend
    apresentado.
6.  **Desmarcar pagamento após crédito:** o PATCH permite definir
    `pagamento_confirmado=False`, mas não reverte selo, carteira ou
    cupom já gerado. A compra permanece com `selo_creditado=True`,
    evitando novo crédito se o pagamento for confirmado outra vez.
7.  **Compra abaixo do mínimo marcada como processada:** para total
    inferior a R\$ 20,00, `selo_creditado` passa a verdadeiro mesmo sem
    selo. Isso impede reprocessamento posterior, o que é coerente se o
    total for imutável, mas deve ser considerado em ajustes futuros de
    itens.
8.  **Cancelamento posterior:** o PATCH administrativo não bloqueia
    explicitamente a mudança de status para `cancelado` quando o
    pagamento já foi confirmado e não estorna fidelidade. Definir regra
    de estorno, se necessária.
9.  **Progresso da carteira divergente:** a propriedade do model calcula
    percentual, mas a API devolve quantidade de selos no campo
    `progresso`. Alinhar contrato com o frontend para evitar interpretar
    7 selos como 7% em vez de 70%.
10. **Média de avaliação:** o campo `Produto.avaliacao` existe no banco,
    mas o serializer calcula a média em tempo de resposta e não atualiza
    o campo persistido. Confirmar se o campo armazenado é necessário ou
    redundante.
11. **Possível consulta repetida:**
    `ProdutoSerializer.to_representation` executa agregação de
    avaliações para cada produto serializado. Em listagens extensas,
    avaliar anotação agregada na queryset para reduzir consultas.
12. **Dashboard --- últimas encomendas:** os totais das últimas cinco
    compras incluem todos os status e pagamentos; confirmar se isso é o
    comportamento esperado para os cartões/tabela do painel.
13. **Dashboard --- contagem mensal:** a série `encomendas` inclui
    compras canceladas e não pagas, enquanto faturamento exclui
    canceladas e não pagas. A interface deve rotular cada indicador de
    modo claro.
14. **Autorização global da API:** algumas views não declaram
    `permission_classes`; o comportamento final depende também de
    `DEFAULT_PERMISSION_CLASSES` em `settings.py`. Verificar essa
    configuração, em especial produtos, categorias e favoritos.
15. **Validação de modelos:** validadores declarados em campos Django
    não são executados automaticamente em todo `Model.save()`. Os
    serializers validam parte dos campos, mas confirmar que todas as
    entradas externas passam por validação adequada.
16. **Banco e migrations:** conferir `DATABASES`, migrations
    geradas/aplicadas, integridade das FKs e restrição única no banco
    real. O código de models não identifica por si só o SGBD utilizado.
17. **Datas e fuso horário:** o dashboard usa `timezone.localdate()` e
    torna o início do período consciente de fuso quando `USE_TZ` está
    ativo. Conferir `TIME_ZONE` e `USE_TZ` do projeto.
18. **Rotas e prefixo:** confirmar onde este `urlpatterns` é incluído no
    roteador principal para determinar os caminhos absolutos usados pelo
    frontend.
19. **Autenticação e token:** as views exigem `request.user`, mas o
    mecanismo de autenticação (JWT, TokenAuthentication, sessão ou
    outro) depende das configurações globais não fornecidas.
20. **Estoque:** não há modelo nem operação de estoque neste conjunto de
    models/views. Embora o projeto geral mencione controle de estoque,
    essa funcionalidade não está implementada no código de backend
    apresentado.

#### 29.1 Contratos que o frontend deve respeitar

-   Produto: identificador `idProduto`; categorias recebidas como
    objetos contendo `idCategoria` e `nome_categoria`; preço e desconto
    numéricos/decimais; preço final `preco_com_desconto`.
-   Compra: criação envia `nome`, `telefone`, `formaPagamento` e `itens`
    com `idProduto` e `quantidade` (ou `qtd`). O servidor devolve
    `idCompra`, `status`, `itens` e `total`.
-   Avaliação: criação envia `produto` como ID, `nota` e opcionalmente
    `comentario`; atualização parcial usa `/avaliacoes/{id}/` sem trocar
    o produto.
-   Carteira: resposta aninhada em `carteira`; `selos`, `total_selos`,
    `faltam` e `cartao_completo` são os campos mais diretos para exibir
    o progresso.
-   Cupons do cliente: resposta contém `cupons`, `disponiveis` e
    `utilizados`; status válidos são `disponivel` e `utilizado`.
-   Administração de compras: o PATCH aceita `status` e/ou
    `pagamento_confirmado`; a resposta inclui `compra` e, quando houve
    tentativa de crédito, `fidelidade`.
-   Dashboard: consumir `resumo`, `grafico`, `ultimas_encomendas` e
    `mais_vendidos` conforme os nomes exatos do JSON.

### ## 30.[3:] Backend --- autenticação, usuários e perfil

Esta seção documenta o segundo conjunto de arquivos Django enviado,
responsável pelo cadastro, login, autenticação administrativa,
consulta/edição do perfil e listagem administrativa de usuários. O
código pertence a um aplicativo de autenticação separado do aplicativo
de produtos, compras e fidelidade documentado nas seções anteriores.

### 30.1 `models.py` --- modelo personalizado `Usuario`

O model `Usuario` herda de `django.contrib.auth.models.AbstractUser`,
mantendo os campos e comportamentos padrão do sistema de autenticação do
Django, incluindo `username`, senha, permissões, grupos, `is_staff`,
`is_superuser`, `is_active` e datas de cadastro.

Campos e configurações adicionados:

-   `email`: `EmailField` obrigatório e único.
-   `foto_perfil`: `CloudinaryField("image")`, opcional e nulo, para
    armazenar a imagem de perfil no Cloudinary.
-   `USERNAME_FIELD = "email"`: define o e-mail como identificador
    utilizado na autenticação.
-   `REQUIRED_FIELDS = ["username"]`: indica que o nome de usuário
    continua sendo solicitado em comandos de criação de superusuário,
    além do campo principal de autenticação.
-   `__str__`: representa o usuário pelo e-mail.

**Consequência para o projeto:** o model mantém `username`, mas o campo
de login principal é `email`. O cadastro e o login devem enviar os nomes
de campos compatíveis com os serializers e com a configuração do
SimpleJWT.

### 30.2 `serializers.py` --- dados do usuário

#### `UsuarioSerializer`

Serializer utilizado no cadastro e na consulta/atualização do perfil.

Campos expostos:

-   `id`;
-   `username`;
-   `email`;
-   `password` (somente escrita);
-   `foto_perfil` (opcional e aceita nulo).

**Representação da foto:** sobrescreve `to_representation` para devolver
a URL pública de `foto_perfil`. Se não houver imagem ou se a URL não
puder ser obtida por `ValueError`/`AttributeError`, devolve `null`.

**Criação de usuário:**

1.  Retira a senha dos dados validados.
2.  Recusa a criação se a senha estiver ausente ou vazia.
3.  Instancia `Usuario` com os demais campos.
4.  Aplica `set_password`, armazenando a senha por meio do mecanismo de
    hash do Django.
5.  Salva o usuário.

**Atualização de perfil:**

-   Atualiza `username` e `email` quando enviados.
-   Atualiza `foto_perfil` quando a chave estiver presente, inclusive
    permitindo `null`.
-   Se uma senha for enviada e não estiver vazia, aplica `set_password`.
-   Salva a instância.

O serializer não expõe `is_staff`, `is_superuser` ou `is_active` para
edição pelo perfil do cliente.

#### `AdminUsuarioSerializer`

Serializer de leitura utilizado na listagem administrativa. Devolve:

-   `id`, `username`, `first_name` e `email`;
-   URL da `foto_perfil`, ou `null`;
-   `is_active` e `is_superuser`;
-   `date_joined`.

Não há, neste serializer, campos de senha nem operações para alterar
permissões, ativar/desativar ou editar usuários.

#### `AdminTokenObtainPairSerializer`

Estende `TokenObtainPairSerializer` do SimpleJWT.

-   Executa primeiro a validação padrão de credenciais e a geração dos
    dados do par de tokens.
-   Em seguida, verifica se o usuário autenticado possui `is_staff` ou
    `is_superuser`.
-   Se não possuir, lança `AuthenticationFailed` com a mensagem de
    ausência de acesso administrativo.
-   Para administradores, acrescenta `is_admin: true` e `username` à
    resposta.

O endpoint administrativo utiliza esse serializer, enquanto o login
comum utiliza o serializer padrão do SimpleJWT.

### 30.3 `urls.py` --- rotas de autenticação

As rotas declaradas no aplicativo são:

  -----------------------------------------------------------------------
  Caminho relativo        View                    Finalidade
  ----------------------- ----------------------- -----------------------
  `cadastro/`             `CadastroView`          Criar conta de cliente

  `login/`                `LoginView`             Obter tokens JWT com
                                                  credenciais

  `admin/login/`          `AdminLoginView`        Obter tokens JWT
                                                  somente para
                                                  administrador

  `perfil/`               `PerfilView`            Consultar e atualizar o
                                                  perfil autenticado

  `usuarios/`             `AdminUsuariosView`     Listar usuários para
                                                  administração
  -----------------------------------------------------------------------

O prefixo absoluto depende de como o `urlpatterns` deste aplicativo é
incluído no arquivo principal de URLs do projeto.

### 30.4 `views.py` --- cadastro e autenticação

#### `CadastroView`

-   Herda de `generics.CreateAPIView`.
-   Usa `UsuarioSerializer`.
-   Disponibiliza a operação de criação de conta.
-   Não declara `permission_classes` próprias; a possibilidade de
    cadastro público depende das permissões globais do DRF em
    `settings.py`.

#### `LoginView`

-   Herda de `TokenObtainPairView`.
-   Utiliza o serializer padrão do SimpleJWT.
-   Como o model define `USERNAME_FIELD = "email"`, o identificador de
    autenticação é o e-mail, desde que a configuração padrão do
    SimpleJWT esteja preservada.
-   O formato padrão do SimpleJWT retorna os tokens `access` e
    `refresh`.

#### `AdminLoginView`

-   Também herda de `TokenObtainPairView`.
-   Usa `AdminTokenObtainPairSerializer`.
-   Autentica as credenciais e restringe o acesso a contas com
    `is_staff` ou `is_superuser`.
-   A resposta administrativa inclui `is_admin` e `username`, além dos
    dados de token retornados pelo SimpleJWT.

### 30.5 `PerfilView` --- consulta e edição do perfil

A view exige `IsAuthenticated` e declara os parsers `MultiPartParser` e
`FormParser`, permitindo receber dados de formulário e upload de
arquivo.

**GET `/perfil/`:**

-   Serializa `request.user`.
-   Devolve os dados do usuário autenticado, incluindo a URL da foto de
    perfil quando disponível.

**PATCH `/perfil/`:**

-   Usa `UsuarioSerializer` com `partial=True`.
-   Atualiza somente os campos enviados.
-   Retorna os dados atualizados com HTTP 200 quando válido.
-   Retorna os erros do serializer com HTTP 400 quando inválido.

A foto pode ser enviada como arquivo multipart. Como a view substitui a
lista de parsers pelos dois parsers declarados, requisições
`application/json` não são aceitas por esta view na configuração
apresentada. Para atualizar apenas campos textuais via JSON, seria
necessário incluir `JSONParser` ou remover a sobrescrita de parsers,
conforme o contrato desejado.

### 30.6 `AdminUsuariosView` --- listagem administrativa

-   Herda de `generics.ListAPIView`.
-   Exige usuário autenticado por `IsAuthenticated`.
-   Usa `AdminUsuarioSerializer`.
-   `get_queryset` verifica `is_staff` ou `is_superuser`.
-   Usuário sem privilégio administrativo recebe `PermissionDenied`.
-   Lista todos os usuários em ordem decrescente de `date_joined`.

A view implementa somente listagem. Não há, no código enviado, endpoint
para editar, excluir, bloquear ou reativar contas.

### 30.7 Integração com o restante do backend

O aplicativo de produtos/compras usa `settings.AUTH_USER_MODEL` nas
relações de `Avaliacao`, `Compra`, `CarteiraFidelidade` e
`CupomFidelidade`. Para que essas relações apontem para este model
personalizado, o projeto precisa configurar em `settings.py`:

``` python
AUTH_USER_MODEL = "nome_do_app.Usuario"
```

A autenticação JWT também depende de `rest_framework` e
`rest_framework_simplejwt` estarem instalados e configurados. O código
fornecido não inclui o `settings.py`, portanto não é possível confirmar
as classes globais de autenticação, permissões padrão, validade dos
tokens ou configuração do Cloudinary.

### 30.8 Regras de negócio --- autenticação e usuários

**RN325 --- E-mail único:** cada usuário deve possuir e-mail único no
banco.

**RN326 --- Login por e-mail:** o campo principal de autenticação do
model é `email`, embora `username` continue existindo.

**RN327 --- Senha protegida:** a criação e a alteração de senha utilizam
`set_password`, evitando salvar a senha em texto puro por essas
operações.

**RN328 --- Senha obrigatória no cadastro:** `UsuarioSerializer.create`
recusa cadastro sem senha.

**RN329 --- Foto opcional:** a foto de perfil pode estar ausente ou ser
nula; quando disponível, sua URL é retornada pela API.

**RN330 --- Perfil autenticado:** consultar ou atualizar o perfil exige
autenticação.

**RN331 --- Atualização parcial:** o PATCH do perfil altera apenas os
campos enviados, incluindo foto e senha quando fornecidas.

**RN332 --- Login administrativo restrito:** somente usuários com
`is_staff` ou `is_superuser` podem concluir o login administrativo.

**RN333 --- Listagem administrativa restrita:** a listagem de usuários
exige autenticação e privilégio administrativo.

**RN334 --- Dados administrativos de leitura:** a listagem apresenta
estado da conta e dados cadastrais, mas não disponibiliza alteração
desses dados.

**RN335 --- Usuário personalizado compartilhado:** os demais aplicativos
devem referenciar o usuário por `settings.AUTH_USER_MODEL`, e o projeto
deve configurar esse model como `AUTH_USER_MODEL`.

### 30.9 Pontos de atenção e verificações de integração

1.  **Configuração `AUTH_USER_MODEL`:** confirmar o `app_label` correto
    e a configuração em `settings.py`. O código do model isoladamente
    não ativa o usuário personalizado.
2.  **Ordem das migrations:** confirmar que o model personalizado foi
    configurado antes das migrations iniciais dos aplicativos que
    possuem FKs para usuário.
3.  **Permissões do cadastro:** `CadastroView` não declara `AllowAny`.
    Se `DEFAULT_PERMISSION_CLASSES` estiver configurado como
    `IsAuthenticated`, o cadastro poderá exigir autenticação; definir
    explicitamente a permissão pública se esse for o fluxo desejado.
4.  **Permissões do login:** confirmar que as permissões globais do DRF
    não bloqueiam os endpoints de login e cadastro.
5.  **Formato do login:** o SimpleJWT padrão espera o campo definido em
    `USERNAME_FIELD` (neste caso, `email`) e a senha. O frontend deve
    enviar esses nomes e tratar `access`/`refresh`.
6.  **Armazenamento do token:** confirmar se o frontend guarda o token
    `access` e o envia no cabeçalho `Authorization: Bearer <token>` nas
    rotas autenticadas. O código enviado não mostra a configuração
    global de autenticação JWT.
7.  **Login comum não restringe papel:** `LoginView` aceita qualquer
    usuário válido, inclusive administrador. A separação de acesso
    administrativo é aplicada pelo endpoint `AdminLoginView` e pelas
    verificações nas views administrativas.
8.  **Resposta de erro administrativa:** usuário comum que informa
    credenciais válidas no login administrativo recebe falha de
    autenticação; o frontend deve exibir a mensagem retornada sem tratar
    a conta como autenticada para o painel.
9.  **Parsers do perfil:** `PerfilView` aceita multipart e formulário,
    mas não JSON explicitamente. Confirmar o `Content-Type` enviado pelo
    frontend para atualizar nome/e-mail e foto.
10. **Validação do e-mail:** o campo do model é único, mas verificar se
    o serializer retorna mensagem amigável quando o e-mail já está
    cadastrado.
11. **Atualização de senha:** senha vazia no PATCH é ignorada; confirmar
    se o frontend impede o envio de campo de senha vazio e se há uma
    tela/fluxo próprio para troca de senha.
12. **Atualização de e-mail:** o código permite alterar o e-mail sem
    fluxo de confirmação. Avaliar se o projeto exige verificação do novo
    endereço.
13. **Cloudinary:** confirmar instalação, credenciais, configuração de
    storage e variável de ambiente no projeto. A presença de
    `CloudinaryField` não comprova que o serviço externo esteja
    configurado.
14. **Exclusão/substituição de foto:** o serializer permite atribuir
    nova foto ou `null`, mas não implementa explicitamente a remoção do
    arquivo antigo no Cloudinary. Verificar a política de limpeza de
    arquivos.
15. **Campos administrativos:** `is_active` e `is_superuser` são
    retornados na listagem, mas não são editáveis pelas rotas enviadas.
    Não presumir que exista gerenciamento completo de contas.
16. **Username:** `AbstractUser` mantém as regras padrão do campo
    `username`; confirmar se o cadastro exige username e se o frontend
    envia esse campo.
17. **Nome exibido:** `AdminUsuarioSerializer` devolve `first_name`,
    enquanto `UsuarioSerializer` não o inclui. Confirmar qual campo a
    interface administrativa usa para identificar o cliente.
18. **Rotas absolutas:** o prefixo de inclusão do aplicativo não foi
    enviado; comparar os caminhos finais com as URLs utilizadas pelo
    frontend.
19. **Configuração JWT:** confirmar `DEFAULT_AUTHENTICATION_CLASSES`,
    `SIMPLE_JWT` e os tempos de expiração em `settings.py`.
20. **Testes:** criar testes para cadastro com e-mail duplicado, senha
    ausente, login por e-mail, login administrativo de cliente comum,
    perfil sem token, upload de foto e listagem por usuário não
    administrador.

#### 30.10 Contratos que o frontend deve respeitar

-   **Cadastro:** enviar `username`, `email` e `password`; `foto_perfil`
    é opcional. A resposta é serializada por `UsuarioSerializer`.
-   **Login do cliente:** enviar credenciais com `email` e `password`;
    tratar os campos `access` e `refresh` retornados pelo SimpleJWT.
-   **Login administrativo:** utilizar `/admin/login/`; além dos tokens,
    a resposta de sucesso inclui `is_admin: true` e `username`.
-   **Perfil:** usar `/perfil/` com token Bearer. GET retorna `id`,
    `username`, `email` e `foto_perfil`. PATCH permite atualizar
    `username`, `email`, `password` e `foto_perfil`.
-   **Upload da foto:** enviar `foto_perfil` como arquivo em
    `multipart/form-data`; para remover, enviar valor nulo em formato
    compatível com o parser.
-   **Usuários administrativos:** GET `/usuarios/` retorna uma lista com
    `id`, `username`, `first_name`, `email`, `foto_perfil`, `is_active`,
    `is_superuser` e `date_joined`.

------------------------------------------------------------------------


### Melhorias futuras e funcionalidades pendentes

Apesar das funcionalidades já desenvolvidas, o projeto Padaria Martins ainda possui melhorias planejadas para ampliar sua integração, segurança e experiência de uso.

Funcionalidades a implementar

- Integração com banco de imagens: conectar o sistema a um serviço de armazenamento e gerenciamento de imagens para produtos e perfis. Atualmente, algumas funcionalidades possuem apenas demonstrações.

- Login com Google: implementar autenticação por meio de uma conta Google, oferecendo uma alternativa ao cadastro tradicional por e-mail e senha.

- Sistema de notificações: implementar o envio de notificações aos usuários sobre atualizações de pedidos, promoções, novidades e cupons de fidelidade.

- Integração com pagamentos reais: substituir as simulações atuais por uma integração com um serviço de pagamento seguro.

- Aprimoramento da experiência administrativa: ampliar os recursos do painel administrativo para facilitar o gerenciamento de produtos, pedidos, usuários e promoções.

- Testes e validações: ampliar os testes de funcionamento, segurança e integração entre frontend, backend e banco de dados.

- Aprimoramento da versão mobile: continuar otimizando a interface para diferentes tamanhos de tela e dispositivos.

##### Por fim, ressaltamos que não pretendemos dar continuidade ao desenvolvimento deste projeto, encerrando esta etapa com as funcionalidades implementadas e as melhorias futuras registradas apenas como possibilidades, sem previsão de implementação.