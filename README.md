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


## 8. Principais Entidades do Sistema

- **Livro:** representa a obra bibliográfica, com dados como título, ISBN e ano de publicação. Esses dados são necessários para identificar, catalogar e pesquisar as obras do acervo.
- **Exemplar:** representa cada unidade física de um livro. Seu registro permite controlar disponibilidade, localização e situação individual, como disponível, emprestado ou reservado.
- **Usuário:** representa alunos, professores e demais pessoas autorizadas a utilizar a biblioteca. Seus dados permitem identificar quem realiza empréstimos e reservas e acompanhar suas movimentações.
- **Empréstimo:** registra a retirada de um exemplar por um usuário, incluindo as datas e a situação da operação. É necessário para controlar prazos, devoluções e o histórico de circulação.
- **Reserva:** registra a solicitação de um usuário por um livro indisponível e sua posição na fila. É necessária para organizar a demanda e acompanhar o atendimento quando houver disponibilidade.
- **Autor:** representa quem escreveu ou participou da criação de uma obra. Armazenar seus dados permite relacioná-los aos livros e facilitar a consulta ao catálogo.
- **Editora:** representa a empresa responsável pela publicação de uma obra. Seus dados complementam a identificação bibliográfica e permitem pesquisar e organizar os livros por editora.
- **Categoria:** representa o assunto ou área temática de um livro. Sua classificação permite organizar o acervo e localizar obras por tema.
- **Perfil de Acesso:** representa um conjunto de permissões associado aos usuários do sistema, como bibliotecário ou administrador. É necessário para controlar quais operações cada pessoa pode realizar.


## 9. Transformação de Dados em Informação

As datas e contagens numéricas nesta tabela são exemplos ilustrativos, não dados reais do sistema.

| Exemplo de Dado (Fato Bruto) | Exemplo de Informação (Dado com Contexto) | Contexto / Justificativa (Como o dado virou informação?) |
| --- | --- | --- |
| Status do exemplar: emprestado. | O exemplar não está disponível para um novo empréstimo. | O status do exemplar é interpretado no contexto da consulta de disponibilidade do acervo. |
| Data prevista de devolução: 02/12/2026; data de referência: 30/11/2026 (datas ilustrativas). | A devolução está prevista para daqui a dois dias. | A data prevista é comparada com a data de referência para contextualizar o prazo restante. |
| Posição da reserva na fila: 2 (posição ilustrativa). | Há uma solicitação à frente na fila de reserva. | A posição indica a ordem de atendimento em relação às demais solicitações do mesmo livro. |
| Usuário e seus empréstimos ativos. | É possível consultar a quantidade de empréstimos ativos desse usuário. | Os empréstimos são relacionados ao usuário e contados considerando apenas os registros ainda ativos. |
| ISBN de uma obra e nenhum exemplar disponível. | A obra está indisponível para empréstimo. | O ISBN identifica a obra, e a situação de disponibilidade é obtida considerando os status de seus exemplares. |
| Total de empréstimos por ISBN em um período: 12 (contagem ilustrativa). | O livro identificado por esse ISBN foi o mais procurado no período. | Os empréstimos são agrupados por ISBN e comparados dentro do período analisado; a contagem é apenas ilustrativa. |
| Categoria de livros e empréstimos associados: 25 (contagem ilustrativa). | É possível identificar as áreas de maior utilização. | Os empréstimos são agrupados pela categoria dos livros para comparar a procura por assunto; a contagem é apenas ilustrativa. |
| Perfil “Bibliotecário” e permissões configuradas. | O bibliotecário pode registrar empréstimos e devoluções. | As permissões associadas ao perfil são comparadas com as operações solicitadas para determinar o acesso. |
| Data prevista e data real de devolução, com a data real posterior à prevista. | A devolução ocorreu após o prazo. | As duas datas são comparadas no contexto do mesmo empréstimo. Isso não implica multa, funcionalidade fora do escopo do projeto. |


## 10. Dados Estruturados e Não Estruturados

No escopo atual, os dados são principalmente estruturados e organizados em campos padronizados. Os exemplos não estruturados abaixo são propostas opcionais, fora do escopo confirmado, e dependem de confirmação e ampliação do escopo. Poderiam ser armazenados em campos de texto ou documentos, mas seu conteúdo não segue um esquema semântico fixo.

| Exemplo de Dado | Tipo (Estruturado / Não Estruturado) | Justificativa (Por que ele se classifica assim?) |
| --- | --- | --- |
| ISBN do livro. | Estruturado | Tem formato conhecido e pode ser armazenado em uma coluna própria com validações definidas. |
| Matrícula do usuário. | Estruturado | É um identificador registrado em campo fixo, adequado para validação e consulta. |
| Data do empréstimo e data prevista de devolução. | Estruturado | São valores de data armazenados em colunas padronizadas, permitindo comparação e controle de prazos. |
| Status do exemplar. | Estruturado | É selecionado de um domínio de valores definido, como disponível, emprestado ou reservado. |
| Posição na fila de reserva. | Estruturado | É um valor inteiro que pode ser armazenado em campo próprio e ordenado para controlar a fila. |
| Sinopse livre do livro. | Não Estruturado — proposta opcional fora do escopo confirmado. | O conteúdo pode variar livremente e não segue um esquema semântico fixo; sua inclusão exige confirmar a ampliação do escopo. |
| Observação sobre a conservação física do exemplar. | Não Estruturado — proposta opcional fora do escopo confirmado. | O texto pode descrever situações variadas sem campos semânticos padronizados; sua inclusão exige confirmar a ampliação do escopo. |
| Relato livre de ocorrência na devolução. | Não Estruturado — proposta opcional fora do escopo confirmado. | A descrição pode ter formato e conteúdo variáveis, sem uma estrutura semântica previsível; sua inclusão exige confirmar a ampliação do escopo. |
| Anotação de atendimento do bibliotecário. | Não Estruturado — proposta opcional fora do escopo confirmado. | O registro em texto livre pode conter informações diversas sem esquema semântico fixo; sua inclusão exige confirmar a ampliação do escopo. |
| Observação livre associada a uma reserva. | Não Estruturado — proposta opcional fora do escopo confirmado. | O texto pode conter informações variadas sem estrutura semântica previsível; sua inclusão exige confirmar a ampliação do escopo. |