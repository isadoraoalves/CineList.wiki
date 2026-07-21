# Conclusão

## 🎓 Lições Aprendidas

Ao longo do desenvolvimento do **CineList**, a aplicação prática dos conceitos de Engenharia de Software e metodologias ágeis proporcionou aprendizados valiosos para a minha formação em Sistemas de Informação:

* **Gestão Ágil Individual:** A adaptação do framework Scrum para a execução solo exigiu disciplina no cumprimento dos rituais, no detalhamento do backlog e no acompanhamento das entregas por meio do Scrumboard no Jira. A divisão do escopo em 4 sprints permitiu um progresso contínuo e sem sobrecarga.
* **Desenvolvimento com FastAPI:** O uso do framework FastAPI em Python demonstrou na prática a eficiência da construção de APIs de alto desempenho, integrando rotas assíncronas, validação automática de dados via Pydantic e renderização dinâmica de interfaces.
* **Modelagem Orientada a Objetos e Organização:** Entendi a importância de uma modelagem de classes sólida para sustentar a lógica de negócios, permitindo que funcionalidades complexas como filtragem por gênero, calculadoras para o dashboard e isolamento de dados por usuário fossem implementadas de maneira limpa e sustentável.

---

## ⚠️ Dificuldades Encontradas

Durante a jornada de desenvolvimento do sistema de forma estritamente individual, enfrentei desafios técnicos e de gestão de escopo que exigiram adaptações rápidas:

* **Gerenciamento do Tempo e Papéis Múltiplos:** Atuar simultaneamente como Product Owner (PO), Scrum Master e Desenvolvedora exigiu uma constante alternância de foco entre a visão estratégica do produto e a implementação técnica do código dentro dos prazos de cada sprint.
* **Unificação de Arquitetura em Arquivo Único:** A decisão de integrar o backend e a renderização do frontend no mesmo arquivo (`main.py`) para simplificar a implantação exigiu um cuidado extra na organização de templates HTML, estilos em CSS e manipulação de formulários sem comprometer a legibilidade do código.
* **Simulação de Estado e Persistência em Memória:** Estruturar a lógica de sessão e autenticação de usuários sem utilizar um banco de dados relacional externo demandou um controle rigoroso sobre a manipulação das coleções em memória, garantindo que o catálogo de filmes ficasse corretamente vinculado a cada conta ativa.