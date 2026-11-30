# Sistema de Gestão de Biblioteca Universitária

## 1. Título do Minimundo

**Sistema de Gestão de Biblioteca Universitária**


## 2. Elevator Pitch

O Sistema de Gestão de Biblioteca Universitária tem como objetivo controlar o cadastro de livros, usuários, empréstimos, devoluções e reservas de exemplares. Seu público-alvo são estudantes, professores e bibliotecários de instituições de ensino. O principal propósito é otimizar a administração do acervo e facilitar o acesso aos materiais bibliográficos.


## 3. Escopo Incluso

O Sistema de Gestão de Biblioteca Universitária será responsável por gerenciar as principais operações relacionadas ao acervo bibliográfico e aos usuários da biblioteca.

### Cadastro e gerenciamento de livros

- Registrar livros com informações como título, autor, editora, ISBN, ano de publicação e quantidade de exemplares.
- Atualizar, consultar e remover registros de livros quando necessário.

### Cadastro e gerenciamento de usuários

- Cadastrar alunos, professores e demais usuários autorizados.
- Armazenar informações como nome, matrícula, curso, e-mail e telefone.
- Atualizar dados cadastrais dos usuários.

### Controle de empréstimos

- Registrar empréstimos de livros aos usuários.
- Controlar datas de empréstimo e devolução prevista.
- Consultar o histórico de empréstimos realizados.

### Controle de devoluções

- Registrar a devolução dos livros emprestados.
- Atualizar automaticamente a disponibilidade dos exemplares no acervo.

### Sistema de reservas

- Permitir que usuários realizem reservas de livros indisponíveis.
- Controlar a fila de reservas e a disponibilidade dos exemplares.

### Consulta ao acervo

- Pesquisar livros por título, autor, ISBN, editora ou categoria.
- Verificar disponibilidade dos exemplares para empréstimo.

### Relatórios gerenciais

- Emitir relatórios de livros emprestrados.
- Listar livros mais procurados.
- Consultar usuários com empréstimos ativos.
- Gerar estatísticas básicas de utilização da biblioteca.

### Controle de exemplares

- Gerenciar múltiplos exemplares de um mesmo livro.
- Registrar status do exemplar (disponível, emprestado, reservado ou indisponível).


## 4. Escopo Excluso

Para manter a simplicidade da modelagem e garantir a viabilidade do projeto nesta fase inicial, as seguintes funcionalidades estarão fora do escopo:

- Venda de livros ou materiais.
- Integração com sistemas financeiros.
- Controle de multas e pagamentos.
- Gerenciamento de biblioteca digital (e-books e downloads).
- Controle de funcionários e recursos humanos.
- Integração com sistemas acadêmicos da universidade.
- Notificações automáticas por e-mail ou SMS.
- Controle patrimonial avançado dos livros.
- Gestão de múltiplas bibliotecas ou filiais.
- Sistemas de recomendação por inteligência artificial.
- Aplicativos móveis.


## 5. Perfis de Usuários

### Bibliotecário

**Papel:** Responsável pela operação diária da biblioteca.

**Responsabilidades:**

- Cadastrar, atualizar e remover livros e exemplares.
- Registrar empréstimos e devoluções.
- Gerenciar reservas.
- Consultar informações de usuários e do acervo.
- Emitir relatórios operacionais.

### Aluno

**Papel:** Usuário da biblioteca vinculado à instituição de ensino.

**Responsabilidades:**

- Consultar o catálogo de livros.
- Verificar disponibilidade dos exemplares.
- Solicitar empréstimos.
- Realizar reservas.
- Acompanhar histórico de empréstimos.

### Professor

**Papel:** Usuário acadêmico da biblioteca.

**Responsabilidades:**

- Consultar o acervo.
- Solicitar empréstimos e reservas.
- Acompanhar suas movimentações.
- Utilizar materiais de apoio para ensino e pesquisa.

### Administrador do Sistema

**Papel:** Responsável pela administração e manutenção do sistema.

**Responsabilidades:**

- Gerenciar usuários do sistema.
- Configurar permissões de acesso.
- Manter a integridade dos dados.
- Gerar relatórios administrativos.

### Gestor da Biblioteca

**Papel:** Responsável pelo acompanhamento e supervisão da biblioteca.

**Responsabilidades:**

- Consultar relatórios estatísticos.
- Monitorar a utilização do acervo.
- Avaliar os livros mais demandados.
- Apoiar a tomada de decisões administrativas.


## 6. Objetivo do Projeto

Desenvolver uma modelagem de banco de dados capaz de atender às necessidades de uma biblioteca universitária, permitindo o controle eficiente de usuários, livros, empréstimos, devoluções e reservas, garantindo organização, rastreabilidade das operações e suporte à gestão do acervo.


## 7. Resumo dos Processos

### Empréstimo

O usuário consulta a disponibilidade do livro e solicita o empréstimo. O bibliotecário registra o usuário, o exemplar e as datas de empréstimo e devolução prevista. O sistema atualiza o status do exemplar para emprestado e mantém o registro da movimentação.

### Devolução

O bibliotecário registra a devolução do exemplar emprestado. O sistema encerra o empréstimo e atualiza a disponibilidade do exemplar no acervo.

### Reserva

Quando o livro está indisponível, o usuário pode solicitar uma reserva. O sistema registra a solicitação na fila e controla sua posição e a disponibilidade dos exemplares para atendimento.