# RR Construção

Sistema web responsivo para gestão de obras, funcionários e andamento diário.

## Estrutura
- `index.html`: aplicação web.
- Supabase: autenticação, banco de dados e armazenamento privado de fotos.
- Cloudflare Pages: hospedagem estática.

## Publicação no Cloudflare Pages
Conecte este repositório ao Cloudflare Pages, selecione a branch `main` e defina:
- Framework preset: None
- Build command: (vazio)
- Build output directory: `/`

O arquivo `wrangler.jsonc` também permite publicar pelo Wrangler com `wrangler pages deploy . --project-name rr-construcoes`.

## Configuração do acesso
O frontend usa Supabase Auth. O login do encarregado utiliza o identificador interno `helder@rrconstrucoes.com.br`, apresentado na tela apenas como usuário. A conta precisa ser criada no Supabase Auth antes do primeiro acesso. Não existe cadastro público no aplicativo.

Configure uma conta Auth para o encarregado e mantenha o papel de acesso administrativo somente no usuário autorizado. Nunca coloque a chave service_role no frontend. A chave publishable usada no navegador é apropriada somente em conjunto com RLS.

## Banco
Tabelas: `rr_obras`, `rr_funcionarios`, `rr_obra_funcionarios`, `rr_andamentos`, `rr_fotos_andamento`.
Bucket privado: `rr-andamentos`.
## Presença por obra
A tela de detalhes de cada obra permite abrir a confirmação individual de presença por funcionário, registrar presente/ausente por data e iniciar contato pelo WhatsApp quando houver telefone cadastrado.
