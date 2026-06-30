# Requisitos do Sistema e Histórias de Usuário

Nesta seção, documentamos as histórias de usuário mapeadas para o desenvolvimento do CineList, bem como os critérios técnicos e os requisitos não-funcionais que sustentam a aplicação.

## 📋 Histórias desenvolvidas na Sprint 2

### [História 3] Visualização do Catálogo (Listagem)
* **História:** Como um usuário logado, quero ver uma lista com todos os filmes que cadastrei para navegar pelo meu catálogo de forma organizada.
* **Critérios de Aceitação:** * O sistema deve renderizar uma tabela limpa e legível contendo colunas para Título, Gênero, Ano de Lançamento e Avaliação.
  * A exibição gráfica deve ser amigável e dinâmica.
* **Status:** 🚀 Entregue com sucesso na Sprint 2.

### [História 4] Cadastro de Novo Filme
* **História:** Como um usuário logado, quero adicionar um novo filme informando título, gênero, ano e nota para alimentar minha lista.
* **Critérios de Aceitação:**
  * O formulário deve validar e capturar inputs de texto para Título e Gênero, numérico para Ano, e uma caixa de seleção fechada para as Notas (de 1 a 5 estrelas).
  * Ao clicar no botão de submissão, a lista de filmes deve ser imediatamente atualizada na interface gráfica sem necessidade de reinicializar o servidor.
* **Status:** 🚀 Entregue com sucesso na Sprint 2.

## ⚙️ Requisitos Não-Funcionais (RNF)

Para garantir o bom funcionamento e a manutenibilidade do software, os seguintes requisitos não-funcionais foram estabelecidos e implementados:
1. **RNF01 - Persistência de Dados Temporária:** Armazenamento dos estados e registros em memória utilizando listas nativas estruturadas do Python, otimizando as chamadas internas de leitura e escrita para o protótipo inicial.
2. **RNF02 - Usabilidade e Interface Visual:** Construção de interface puramente responsiva via navegadores modernos, aplicando estilização em Dark Mode (padrão de paleta escura) com foco no conforto visual e legibilidade do usuário cinéfilo.
3. **RNF03 - Desempenho do Backend:** Utilização do ecossistema assíncrono do framework FastAPI com validação de dados automática via Pydantic, garantindo tempo de resposta mínimo (baixa latência) nas rotas de renderização e inserção.