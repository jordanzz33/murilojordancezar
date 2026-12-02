# Clínica Veterinária – Sistema de Gerenciamento

**Desenvolvido por:** Murilo Jordan  
**Número de chamada:** 24

Este projeto foi criado para facilitar o controle de uma clínica veterinária. Nele é possível cadastrar tutores, registrar animais e organizar os agendamentos.

Foram utilizadas as tecnologias HTML, CSS, JavaScript, Node.js, Express, Prisma e MySQL.

## Login do sistema

Para acessar o sistema, utilize:

- **E-mail:** admin@clinica.com
- **Senha:** 123456

Após entrar, o sistema gera um token JWT que permite acessar as outras funcionalidades. Esse token fica salvo no navegador por até 2 horas.

## Como configurar o banco de dados

1. Abra o XAMPP.
2. Inicie o serviço MySQL.
3. Acesse o phpMyAdmin pelo endereço `http://localhost/phpmyadmin`.
4. Clique na opção **Importar**.
5. Escolha o arquivo `saep_db.sql`, localizado na pasta do projeto.
6. Confirme a importação.

Depois disso, o banco `clinica_veterinaria` estará criado com as tabelas necessárias para o funcionamento do sistema.

**Outra opção:** se o XAMPP estiver instalado em `C:\xampp` e o MySQL estiver com o usuário `root` sem senha, também é possível executar o arquivo `IMPORTAR_BANCO.bat`.

## Iniciando o servidor

Abra o terminal na pasta do projeto e entre na pasta `api`:

```powershell
cd api
npm install
npm run gerar
npm run dev
```

O servidor será iniciado na porta 3000.

Caso prefira, também pode utilizar o arquivo `INICIAR_API.bat` que está na pasta principal.

O arquivo `api/.env` já possui as configurações para o MySQL padrão do XAMPP. Se você utilizar outra senha, será necessário alterar a conexão:

```env
DATABASE_URL="mysql://root:SUA_SENHA@localhost:3306/clinica_veterinaria"
```

Se o arquivo `.env` não estiver disponível, faça uma cópia do `.env.example` e renomeie para `.env`.

## Testando a conexão

Com o servidor funcionando, entre no endereço:

`http://localhost:3000/status`

Se estiver tudo certo, aparecerá uma resposta parecida com esta:

```json
{
  "api": "online",
  "banco": "conectado",
  "database": "clinica_veterinaria"
}
```

Se o banco não conectar, confira se o MySQL está ligado e se a configuração do arquivo `.env` está correta.

## Criando novamente o usuário administrador

Se precisar cadastrar o administrador novamente, entre na pasta `api` pelo terminal e execute:

```powershell
npm run admin:criar
```

O comando cria ou atualiza o usuário administrador. A senha padrão é `123456`, mas os dados podem ser alterados pelas variáveis `ADMIN_NOME`, `ADMIN_EMAIL` e `ADMIN_SENHA` no `.env`.

## Acessando o sistema

Depois de iniciar a API:

1. Abra a pasta `web`.
2. Localize o arquivo `index.html`.
3. Abra utilizando o Live Server do VS Code.
4. Entre com o e-mail e a senha informados no início deste README.

## O que o sistema permite fazer?

- Realizar login de funcionários.
- Consultar os dados do usuário conectado.
- Cadastrar e editar tutores.
- Pesquisar tutores cadastrados.
- Registrar pets e relacioná-los aos seus tutores.
- Cadastrar e consultar agendamentos.
- Alterar datas e horários dos agendamentos.

O CPF dos tutores é protegido por criptografia AES-256-GCM, e o acesso às rotas privadas é feito por token JWT.

## Endpoints disponíveis

| Método | Caminho | Função |
|---|---|---|
| GET | `/` | Exibe informações da API |
| GET | `/status` | Verifica o banco de dados |
| POST | `/usuario/login` | Faz o login |
| GET | `/usuario/atual` | Consulta o usuário conectado |
| POST | `/tutor/cadastrar` | Cadastra um tutor |
| GET | `/tutor/listar?busca=termo` | Lista e pesquisa tutores |
| GET | `/tutor/buscar/:id` | Busca um tutor |
| PUT | `/tutor/atualizar/:id` | Edita um tutor |
| POST | `/pet/cadastrar` | Cadastra um pet |
| GET | `/pet/listar` | Mostra os pets |
| GET | `/pet/buscar/:id` | Busca um pet |
| PUT | `/pet/atualizar/:id` | Edita um pet |
| POST | `/agendamento/cadastrar` | Cria um agendamento |
| GET | `/agendamento/listar` | Lista os agendamentos |
| GET | `/agendamento/buscar/:id` | Busca um agendamento |
| PUT | `/agendamento/atualizar/:id` | Atualiza um agendamento |

As rotas que exigem autenticação precisam receber o token JWT.

## Organização das pastas

```text
Murilo Jordan/
├── api/
│   ├── prisma/
│   │   └── schema.prisma
│   ├── scripts/
│   │   └── criar-admin.js
│   ├── src/
│   │   ├── controllers/
│   │   ├── data/
│   │   ├── middleware/
│   │   └── routes/
│   ├── .env
│   ├── .env.example
│   ├── package.json
│   ├── prisma.config.ts
│   └── server.js
├── docs/
├── web/
└── saep_db.sql
```

## Algumas observações

- É necessário fazer login antes de acessar as páginas internas.
- Não compartilhe o arquivo `.env`, pois ele possui informações importantes da configuração.
- O projeto já está preparado para utilizar o XAMPP com as configurações padrão.
- Caso faça alterações no banco, execute `npm run db:sincronizar` dentro da pasta `api` para atualizar as tabelas pelo Prisma.