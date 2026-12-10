# Como executar

## Pré-requisitos

Antes de iniciar, certifique-se de que os seguintes programas estejam instalados:

- **Node.js** (versão LTS). Para verificar a instalação, execute `node -v` no terminal.
- **MySQL Server** instalado e em execução. Você pode utilizar o MySQL Workbench para executar scripts.
- **Editor de código**, como o Visual Studio Code (VS Code).

## Preparar o backend (Node.js)

1. Abra o terminal e navegue até a pasta do backend:

   ```bash
   cd backend
   ```

2. Crie o arquivo `package.json` automaticamente. O comando `npm init -y` inicializa rapidamente um projeto Node.js, utilizando todas as opções padrão:

   ```bash
   npm init -y
   ```

3. Instale as três dependências necessárias para o projeto:

   ```bash
   npm install express cors mysql2
   ```

### Dependências do projeto

| Pacote | Finalidade |
|---|---|
| `express` | Cria o servidor e gerencia as rotas. |
| `cors` | Permite o acesso do frontend à API. |
| `mysql2` | Realiza a conexão entre o Node.js e o MySQL. |

## Configurar e iniciar o servidor

1. Abra o arquivo `db.js` e configure suas credenciais de acesso ao MySQL, informando seu usuário e sua senha.

2. Inicie o servidor executando o comando:

   ```bash
   node server.js
   ```

## Verificar a execução

Se tudo estiver configurado corretamente, o terminal exibirá as duas mensagens abaixo (a ordem pode variar):

```text
Servidor rodando na porta 3000
Conectado ao banco de dados MySQL!
```