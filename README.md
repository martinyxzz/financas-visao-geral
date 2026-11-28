# Finanças - Gerencie suas finanças

## Estrutura

- `index.html`: página inicial do aplicativo.
- `css/style.css`: estilos e referências às fontes.
- `js/app.js`: lógica da aplicação.
- `config/config.js`: configuração pública do Supabase.
- `fonts/`: fontes locais.
- `manifest.webmanifest`, `icon.svg` e `service-worker.js`: instalação e funcionamento offline (PWA).

## Configuração e execução

1. Revise `config/config.js` e informe a URL e a chave publicável do seu projeto Supabase. Nunca coloque uma chave secreta nesse arquivo.
2. Publique a pasta em um servidor web com HTTPS para usar o login, o service worker e os recursos PWA. A abertura direta por `file://` não oferece todos esses recursos.
3. Configure no Supabase as tabelas, políticas de acesso e autenticação que a aplicação já espera.


