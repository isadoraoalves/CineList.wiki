# Análise e Projeto do Software

## 🏗️ Projeto Arquitetural

O **CineList** adota o padrão arquitetural **Cliente-Servidor (API REST)**[cite: 3]. A camada de **Frontend** (interface web) é renderizada via HTML5 e CSS3 (Dark Mode), enviando requisições HTTP (GET/POST) diretamente ao servidor[cite: 3]. 

O **Backend** em Python utiliza o framework **FastAPI** para processar as requisições, aplicar regras de negócio Orientadas a Objetos e atualizar dynamicamente a interface renderizada[cite: 3].

---

## 🧩 Projeto de Componentes e Estrutura de Classes

A aplicação foi projetada utilizando o paradigma de **Orientação a Objetos (OO)** e validação de dados via Pydantic[cite: 3]. A estrutura interna do software é dividida nos seguintes componentes e classes principais[cite: 3]:

### 1. Diagrama de Classes (Modelos de Dados)

* **Classe `Usuario`**
  * **Atributos:**
    * `nome` (*str*): Nome do usuário cadastrado[cite: 3].
    * `email` (*str*): Chave primária do usuário utilizada para autenticação e vínculo dos filmes[cite: 3].
    * `senha` (*str*): Credencial de acesso[cite: 3].

* **Classe `Filme`**
  * **Atributos:**
    * `id` (*int*): Identificador único do registro[cite: 3].
    * `titulo` (*str*): Título da obra[cite: 3].
    * `genero` (*str*): Categoria/Gênero cinematográfico[cite: 3].
    * `ano` (*int*): Ano de lançamento[cite: 3].
    * `nota` (*int*): Avaliação do usuário de 1 a 5 estrelas[cite: 3].
    * `usuario_email` (*str*): Chave estrangeira que associa o filme ao e-mail do criador[cite: 3].

---

### 2. Módulos e Componentes do Backend

* **Módulo de Autenticação e Sessão:** Gerencia a sessão do usuário em memória (`usuario_logado`) e as rotas `/login` e `/cadastrar`[cite: 3].
* **Módulo Controlador de Filmes (CRUD):** Contém a lógica de listagem (`/`), cadastro (`/adicionar`), atualização (`/editar/{id}`) e remoção (`/deletar/{id}`)[cite: 3].
* **Módulo de Filtro e Estatísticas:** Processa consultas por gênero na lista e calcula o total de títulos e a média geral das notas exibidas no Dashboard[cite: 3].
* **Camada de Persistência em Memória:** Estrutura os objetos em coleções nativas do Python (`banco_usuarios` e `banco_de_filmes`), garantindo respostas rápidas sem dependência externa de banco de dados[cite: 3].

