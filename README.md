# Desenvolvimento de APIs e Backend — Semana 7

Continuei a API da papelaria com cadastro e login. O SQLite guarda o hash da senha feito com bcrypt. O login gera um JWT de uma hora com o ID e o perfil do usuário. A rota de perfil exige o token, e só o administrador pode excluir usuários.

## Como rodar

Use Node.js 24 ou superior. Na primeira execução, gere a chave local e inicie a API.

```bash
npm ci --ignore-scripts
test -e .env || (umask 077 && node -e 'console.log("JWT_SECRET=" + require("node:crypto").randomBytes(32).toString("hex"))' > .env)
npm start
```

Abra [Swagger](http://127.0.0.1:3000/api-docs) e teste `POST /register` com `nome`, `email` e `senha` de pelo menos 8 caracteres. Depois faça login em `POST /login`, copie o campo `token` e cole no botão **Authorize** para usar `GET /perfil` e `DELETE /usuarios/{id}`. O cadastro público cria um usuário comum.

Para testar a exclusão como administrador, rode em outro terminal Bash.

```bash
read -rsp 'Senha do admin: ' senha_admin
echo
ADMIN_PASSWORD="$senha_admin" npm run criar-admin -- "Admin" "admin@exemplo.test"
unset senha_admin
```

O catálogo da Semana 6 continua em `GET /produtos`. O banco é atualizado na primeira execução e mantém os cadastros anteriores. Contas antigas sem senha ficam sem acesso ao login.

[Rotas, banco de dados e diagramas](docs/projeto.md)
