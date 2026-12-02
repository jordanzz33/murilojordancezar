# Documentação – Sistema de Gestão Veterinária

**Aluno:** Murilo Jordan  
**Número de chamada:** 24  
**Projeto:** Sistema para controle de tutores, animais e consultas  
**Tecnologias utilizadas:** HTML, CSS, JavaScript, Node.js, Express, Prisma ORM e MySQL/MariaDB  
**Nome do banco:** `clinica_veterinaria`

Documentação referente ao sistema desenvolvido durante a atividade prática do SAEP.

---

## 1. Sobre o projeto

O sistema tem como objetivo facilitar o gerenciamento de uma clínica veterinária, reunindo em um só lugar as informações dos tutores, seus animais e os horários das consultas.

A ideia é substituir os registros feitos manualmente por um sistema digital, facilitando a consulta e a organização dos dados.

O projeto conta com uma parte visual feita em HTML, CSS e JavaScript, enquanto o servidor utiliza Node.js e Express. As informações são armazenadas no MySQL/MariaDB, com auxílio do Prisma ORM.

### 1.1 O que pode ser feito no sistema?

- Entrar no sistema utilizando e-mail e senha.
- Visualizar o funcionário que está conectado.
- Cadastrar, consultar, pesquisar e editar tutores.
- Proteger os CPFs cadastrados por meio de criptografia.
- Registrar animais e relacioná-los aos seus responsáveis.
- Criar e visualizar agendamentos.
- Modificar a data e o horário de consultas já cadastradas.

## 2. Funcionamento e requisitos

### 2.1 Requisitos funcionais

| Código | O que o sistema precisa fazer |
|---|---|
| RF01 | Permitir o acesso utilizando e-mail e senha. |
| RF02 | Verificar os dados informados no login. |
| RF03 | Encerrar a sessão depois de 2 horas. |
| RF04 | Mostrar o nome do funcionário conectado. |
| RF05 | Permitir navegar entre as áreas do sistema e sair da conta. |
| RF06 | Realizar o cadastro e a consulta de tutores. |
| RF07 | Pesquisar tutores cadastrados. |
| RF08 | Permitir modificar informações de um tutor. |
| RF09 | Cadastrar animais associados a um tutor. |
| RF10 | Exibir os agendamentos com as informações dos animais e responsáveis. |
| RF11 | Alterar a data e o horário de um agendamento. |

### 2.2 Regras utilizadas

Durante o desenvolvimento, foram consideradas algumas regras para manter os dados organizados:

- O banco começa com um usuário administrador e as tabelas necessárias para o funcionamento.
- As senhas são protegidas utilizando hash bcrypt.
- Os CPFs não são armazenados diretamente, pois passam por um processo de criptografia.
- Para cadastrar um pet, é necessário selecionar um tutor que já esteja registrado.
- Cada agendamento deve estar relacionado a um animal.
- Os agendamentos aparecem organizados de acordo com a data e o horário.

## 3. Proteção das informações

O sistema possui alguns recursos para evitar que informações importantes fiquem expostas.

### 3.1 Sistema de login

A autenticação é realizada utilizando e-mail e senha. Para conferir as senhas, é utilizado o `bcryptjs`, que permite armazenar uma versão protegida da senha no banco de dados.

Quando o funcionário consegue entrar, o servidor cria um token JWT válido por 2 horas. Esse token é utilizado para liberar o acesso às outras funcionalidades.

### 3.2 Proteção do CPF

Como o CPF é uma informação pessoal, o sistema utiliza o método AES-256-GCM para proteger esse dado antes de salvá-lo.

Nesse processo, é criada uma chave de criptografia e um vetor de inicialização (IV), além de um código de autenticação. Quando necessário, a API consegue recuperar a informação original para exibição ou pesquisa.

### 3.3 Arquivo de configuração

As chaves utilizadas para autenticação e criptografia ficam no arquivo `.env`, dentro da pasta `api`.

As principais variáveis são:

- `CHAVE_TOKEN`
- `CHAVE_CPF`

Esse arquivo não deve ser compartilhado publicamente, pois contém informações importantes para o funcionamento do sistema.

> A segurança implementada atende à proposta do projeto. Para utilizar o sistema em uma clínica real, seria necessário adicionar outros cuidados, como HTTPS, backups e controle de permissões.

## 4. Estrutura do banco de dados

O banco `clinica_veterinaria` possui quatro tabelas principais, responsáveis por guardar as informações do sistema.

| Tabela | Para que serve |
|---|---|
| `Usuario` | Guarda os dados dos funcionários que acessam o sistema. |
| `Tutor` | Armazena as informações dos responsáveis pelos animais. |
| `Pet` | Registra os animais cadastrados. |
| `Agendamento` | Guarda os dados das consultas marcadas. |

### 4.1 Campos de cada tabela

**Tabela Usuario**

| Campo | Tipo | Descrição |
|---|---|---|
| `id` | INT | Identificador do usuário |
| `nome` | VARCHAR(191) | Nome do funcionário |
| `email` | VARCHAR(191) | E-mail de acesso |
| `senha` | VARCHAR(255) | Senha em hash bcrypt |
| `ativo` | BOOLEAN | Indica se o usuário está ativo |

**Tabela Tutor**

| Campo | Tipo | Descrição |
|---|---|---|
| `id` | INT | Identificador do tutor |
| `nome` | VARCHAR(191) | Nome completo |
| `cpfCriptografado` | VARCHAR(255) | CPF protegido |
| `telefone` | VARCHAR(30) | Telefone para contato |
| `email` | VARCHAR(191) | E-mail do tutor |
| `endereco` | VARCHAR(191) | Endereço |

**Tabela Pet**

| Campo | Tipo | Descrição |
|---|---|---|
| `id` | INT | Identificador do animal |
| `nome` | VARCHAR(191) | Nome do pet |
| `especie` | VARCHAR(100) | Espécie do animal |
| `raca` | VARCHAR(100) | Raça |
| `idade` | INT | Idade do animal |
| `tutorId` | INT | Código do tutor responsável |

**Tabela Agendamento**

| Campo | Tipo | Descrição |
|---|---|---|
| `id` | INT | Identificador da consulta |
| `data` | DATETIME(3) | Data do agendamento |
| `horario` | VARCHAR(5) | Horário marcado |
| `motivo` | VARCHAR(191) | Motivo da consulta |
| `status` | VARCHAR(50) | Situação do agendamento |
| `petId` | INT | Código do animal |

### 4.2 Ligação entre as tabelas

As tabelas possuem relacionamentos para que as informações sejam conectadas corretamente:

- Um tutor pode ter vários animais cadastrados.
- Um animal pertence a apenas um tutor.
- Um pet pode ter vários agendamentos ao longo do tempo.
- Cada agendamento está associado a um único pet.
- A tabela de usuários não possui ligação direta com as outras tabelas.

O relacionamento entre essas informações também está representado no arquivo `der.drawio`, que pode ser aberto pelo site diagrams.net.

O arquivo `saep_db.sql` é responsável por criar o banco e suas tabelas, incluindo as chaves primárias e estrangeiras.

## 5. Arquivos e pastas do projeto

A estrutura foi dividida em duas partes principais: a