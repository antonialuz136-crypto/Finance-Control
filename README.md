# Finance Control — Painel de Despesas

Aplicação web para controle de despesas pessoais, desenvolvida a partir da estrutura-base fornecida para o projeto acadêmico Painel de Despesas.

## Tecnologias

- Vite para desenvolvimento e build do front-end;
- TypeScript para a lógica do navegador e do servidor;
- HTML e CSS para estrutura, aparência e responsividade;
- Express para a API REST;
- JSON para persistência local;
- JWT para autenticação e `scrypt` com salt aleatório para proteção de senhas.

## Funcionalidades

- Cadastro com nome completo, e-mail, telefone, CPF e senha;
- Validação de e-mail, telefone, CPF e senha no cliente e no servidor;
- Login por e-mail e senha, token JWT e encerramento de sessão;
- Rotas de despesas protegidas por autenticação;
- Cadastro, listagem, edição e exclusão de despesas;
- Resumo geral e totais por categoria;
- Relatório com filtros por categoria e período, quantidade de resultados e total filtrado;
- Formatação de valores em reais;
- Interface responsiva.

## Melhorias autorais

1. **Ordenação da lista:** permite organizar as despesas por data (mais recentes ou mais antigas) e por valor (maior ou menor), sem alterar os dados persistidos.
2. **Exportação CSV:** exporta os itens retornados pelo relatório atual, respeitando os filtros aplicados. O arquivo pode ser aberto em programas de planilha.

## Requisitos para executar

- Node.js 22 ou versão LTS recente;
- npm;
- navegador atualizado.

## Instalação e execução

1. Abra o terminal nesta pasta (`primeiro-projeto-vite`).
2. Instale as dependências:

   ```bash
   npm install
   ```

3. Copie `.env.example` para `.env` e defina um segredo JWT próprio:

   ```env
   JWT_SEGREDO=coloque-um-segredo-longo-e-aleatorio
   PORTA_API=3333
   ```

4. Inicie o front-end e a API:

   ```bash
   npm run dev
   ```

5. Acesse o endereço informado pelo Vite, normalmente `http://localhost:5173`.

A API é iniciada pelo plugin do Vite na porta 3333. Para iniciar somente a API em outro terminal, use `npm run dev:api`.

## Comandos

- `npm run dev`: inicia Vite e API no ambiente de desenvolvimento;
- `npm run dev:api`: inicia apenas a API;
- `npm run build`: verifica os tipos TypeScript e gera a versão de produção;
- `npm run preview`: disponibiliza localmente o build gerado.

## Estrutura principal

```text
primeiro-projeto-vite/
├── index.html
├── login.html
├── src/
│   ├── api.ts
│   ├── main.ts
│   ├── login.ts
│   ├── types.ts
│   ├── categorias.ts
│   ├── validacoes.ts
│   └── style.css
├── server/
│   ├── index.ts
│   ├── autenticacao.ts
│   ├── banco.ts
│   ├── rotasAutenticacao.ts
│   ├── rotasDespesas.ts
│   └── dados/
├── public/
├── package.json
├── package-lock.json
└── vite.config.ts
```

## Persistência e segurança

Os dados são gravados localmente em `server/dados/banco.json`, criado durante a execução. Cada despesa é associada ao usuário autenticado. As rotas de despesas exigem `Authorization: Bearer <token>`. As senhas são armazenadas como hash com salt; não são persistidas em texto puro.

O arquivo `.env` e o banco local não devem ser enviados junto com o código-fonte. O segredo JWT padrão existe apenas para facilitar o primeiro uso local; configure seu próprio valor no `.env`.

## Roteiro de validação antes da apresentação

- [ ] Criar uma conta com dados válidos.
- [ ] Confirmar que e-mail e CPF duplicados são recusados.
- [ ] Tentar login com senha incorreta e confirmar a rejeição.
- [ ] Entrar e confirmar o acesso ao painel.
- [ ] Cadastrar despesas nas categorias previstas.
- [ ] Editar uma despesa e conferir o resumo atualizado.
- [ ] Excluir uma despesa e conferir a atualização da lista.
- [ ] Gerar relatórios por categoria e intervalo de datas.
- [ ] Testar ordenação por data e por valor.
- [ ] Exportar o relatório filtrado para CSV.
- [ ] Sair e confirmar que o painel exige autenticação.
- [ ] Testar a interface em uma largura de celular.
- [ ] Executar `npm run build`.

> Observação: o build precisa ser executado no computador de desenvolvimento após `npm install`. Nesta preparação, a instalação de dependências não concluiu dentro do ambiente de execução, portanto o build ainda não foi validado aqui.
