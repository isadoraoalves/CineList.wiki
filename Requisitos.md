# Requisitos do Sistema

## 📋 Histórias de Usuário
*As 8 histórias de usuário obrigatórias mapeadas no Jira serão detalhadas nesta seção, especificando o critério de aceitação de cada uma e se foram entregues ao final do projeto.*


## ⚙️ Requisitos Não-Funcionais
* Definição de persistência de dados local (SQLite).
* Interface responsiva para navegadores web estruturada em HTML/CSS/JS.
* Resposta rápida nas requisições da API com FastAPI.

# Requisitos do Sistema e Histórias de Usuário

Nesta seção, documento as histórias de usuário que mapeei para o desenvolvimento do CineList, bem como os critérios técnicos e os requisitos não-funcionais que sustentam a minha aplicação.

## 📋 Histórias que desenvolvi na Sprint 2

### [História 3] Visualização do Catálogo (Listagem)
* **História:** Como um usuário logado, quero ver uma lista com todos os filmes que já cadastrei para navegar pelo meu catálogo.
* **Critérios de Aceitação:** * O sistema deve renderizar uma tabela limpa e legível contendo colunas para Título, Gênero, Ano de Lançamento e Avaliação.
  * A exibição gráfica deve ser amigável e dinâmica.
* **Status:** 🚀 Entregue com sucesso por mim na Sprint 2.

### [História 4] Cadastro de Novo Filme
* **História:** Como um usuário logado, quero adicionar um novo filme informando título, gênero, ano e uma nota de 1 a 5 para alimentar minha lista.
* **Critérios de Aceitação:**
  * O formulário deve validar e capturar inputs de texto para Título e Gênero, numérico para Ano, e uma caixa de seleção fechada para as Notas (de 1 a 5 estrelas).
  * Ao clicar no botão de submissão, a lista de filmes deve ser imediatamente atualizada na interface gráfica sem necessidade de eu reinicializar o servidor.
* **Status:** 🚀 Entregue com sucesso por mim na Sprint 2.

## 📋 Histórias que desenvolvi na Sprint 3

### [História 5] Edição de Filme
* **História:** Como um usuário logado, quero alterar os detalhes ou a nota de um filme que já cadastrei para corrigir erros ou mudar minha opinião sobre ele.
* **Critérios de Aceitação:**
  * O sistema deve exibir um gatilho de edição para cada registro.
  * Ao acionar a edição, o formulário principal deve ser preenchido com os dados atuais do filme.
* **Status:** 🚀 Entregue com sucesso por mim na Sprint 3.

### [História 6] Exclusão de Filme
* **História:** Como um usuário logado, quero deletar um filme da minha lista para remover títulos que adicionei por engano.
* **Critérios de Aceitação:**
  * Cada item deve apresentar uma opção clara de remoção.
  * O registro deve ser eliminado instantaneamente da memória e da listagem gráfica após a confirmação.
* **Status:** 🚀 Entregue com sucesso por mim na Sprint 3.

## 📋 Histórias que desenvolvi na Sprint 4

### [História 1] Cadastro de Conta
* **História:** Como um usuário visitante, quero criar uma conta no sistema para ter meu próprio catálogo de filmes reservado.
* **Status:** 🚀 Entregue com sucesso por mim na Sprint 4.

### [História 2] Autenticação e Login
* **História:** Como um usuário cadastrado, quero fazer login com meu usuário para acessar meus filmes salvos com segurança.
* **Status:** 🚀 Entregue com sucesso por mim na Sprint 4.

### [História 7] Filtrar Filmes por Gênero
* **História:** Como um usuário com muitos filmes salvos, quero filtrar a listagem por gênero para encontrar mais rápido o que procuro.
* **Status:** 🚀 Entregue com sucesso por mim na Sprint 4.

### [História 8] Painel de Estatísticas (Dashboard)
* **História:** Como um usuário cinéfilo, quero ver no topo da tela o total de filmes que já assisti e a minha nota média geral para acompanhar meu progresso.
* **Status:** 🚀 Entregue com sucesso por mim na Sprint 4.

## ⚙️ Requisitos Não-Funcionais (RNF)

Para garantir o bom funcionamento e a manutenibilidade do meu software, estabeleci e implementei os seguintes requisitos não-funcionais:
1. **RNF01 - Persistência de Dados Temporária:** Armazenamento dos estados e registros em memória utilizando listas nativas estruturadas do Python, otimizando as chamadas internas de leitura e escrita para o meu protótipo inicial.
2. **RNF02 - Usabilidade e Interface Visual:** Construção de interface puramente responsiva via navegadores modernos, aplicando estilização em Dark Mode (padrão de paleta escura) com foco no conforto visual e legibilidade.
3. **RNF03 - Desempenho do Backend:** Utilização do ecossistema assíncrono do framework FastAPI com validação de dados automática via Pydantic, garantindo tempo de resposta mínimo (baixa latência) nas rotas de renderização e inserção.
