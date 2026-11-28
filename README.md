# Finanças — Visão Geral

Aplicação web responsiva e instalável como PWA para organizar finanças pessoais. Registra receitas, despesas, contas a pagar, orçamentos e valores emprestados, com dados sincronizados pelo Supabase.

## Recursos

- Painel mensal com saldo, receitas, despesas, valores a receber e despesas por categoria.
- Cadastro, edição, pesquisa e filtros de lançamentos financeiros.
- Calendário de vencimentos e compromissos financeiros.
- Orçamentos mensais por categoria.
- Recorrências semanais, mensais e anuais para receitas e despesas.
- Controle de valores emprestados, pagamentos recebidos e saldos em aberto.
- Categorias e formas de pagamento personalizáveis.
- Exportação e importação de backup em JSON.
- Autenticação de usuários, recuperação de senha e tema claro/escuro.
- Interface responsiva, fontes locais e recursos de PWA.

## Tecnologias

- HTML5, CSS3 e JavaScript sem framework.
- Supabase Auth para autenticação.
- Supabase REST API/PostgreSQL para persistência dos dados.
- Web App Manifest e Service Worker para instalação e cache dos recursos da aplicação.

## Estrutura do projeto

```text
.
├── index.html
├── config/
│   └── config.js
├── css/
│   └── style.css
├── js/
│   └── app.js
├── fonts/
├── icon.svg
├── manifest.webmanifest
└── service-worker.js
```

## Configuração

1. Crie ou selecione um projeto no [Supabase](https://supabase.com/).
2. No painel do Supabase, configure a autenticação por e-mail e crie as tabelas e políticas de acesso necessárias. A aplicação consulta as tabelas `transactions`, `debts` e `debt_payments`; os dados pessoais de categorias, formas de pagamento, orçamentos e recorrências são salvos nos metadados do usuário.
3. Em `config/config.js`, informe a URL do projeto e uma chave **publicável** (`sb_publishable_...` ou `anon`):
