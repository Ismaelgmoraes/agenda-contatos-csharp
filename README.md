# Agenda de Contatos (CRUD)

Aplicação desktop de agenda de contatos em C# com Windows Forms e banco de dados MySQL (via XAMPP). Permite cadastrar e gerenciar contatos com as operações básicas de um CRUD, persistindo os dados no MySQL.

## Funcionalidades

- Criar, consultar, atualizar e excluir contatos (CRUD completo).
- Cadastro com nome, telefone, celular, e-mail e endereço.
- Persistência dos contatos em banco de dados MySQL.

## Tecnologias

- C#
- Windows Forms
- MySQL (XAMPP)

## Pré-requisitos

- Visual Studio
- MySQL em execução (por exemplo, via XAMPP), com o banco de dados da aplicação criado

## Configuração

A senha do MySQL não fica no código: a aplicação a lê da variável de ambiente `AGENDA_DB_PASSWORD`. Defina a sua senha localmente antes de executar, por exemplo no PowerShell:

```powershell
$env:AGENDA_DB_PASSWORD = "sua_senha_local"
```

Ou defina a variável nas configurações de variáveis de ambiente do Windows. Não grave a senha real no código nem a envie para o repositório.

## Como executar

1. Clone este repositório.
2. Inicie o MySQL (por exemplo, pelo painel do XAMPP).
3. Defina a variável de ambiente `AGENDA_DB_PASSWORD` com a sua senha local do MySQL.
4. Abra a solução `CRUD.sln` no Visual Studio.
5. Execute o projeto (F5).

## Autor

Ismael Moraes — Engenharia de Software, logística industrial e SAP MM. [LinkedIn](https://www.linkedin.com/in/ismael-de-moraes-b7aa79222/)
