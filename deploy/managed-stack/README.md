# DeskcommCRM em serviços gerenciados

A branch `deploy/managed-stack` do fork parte da release `v1.154.0`, commit
`4ee106c397eb4cc2be71ce738145a771299e7d88`. O núcleo do CRM acompanha a release.

## Arquitetura

- Vercel hospeda o Next.js em São Paulo com Node.js 22. As rotas `/api/*`
  seguem para o serviço `app` do Railway por HTTPS com a variável de servidor
  `DESKCOMM_API_ORIGIN`. O processo da API inclui o FFmpeg.
- Supabase em São Paulo fornece Postgres, Auth, Storage e Realtime. O banco
  recebeu as extensões e o baseline da release em uma instância vazia.
  A conexão usa o pooler de sessão com verificação TLS e a CA deste diretório.
  O papel de execução do servidor tem BYPASSRLS. Nunca exponha sua URL no cliente.
- Railway executa `app`, `worker`, `scheduler`, `redis`, `redis-http` e `waha`.
  As três imagens do Deskcomm usam a tag `1.154.0` do upstream. O agendador
  mantém os intervalos originais e resolve o destino em `app.railway.internal`
  na inicialização. Não crie crons duplicados na Vercel.
- WAHA mantém as sessões no volume `/app/.sessions` e entrega os webhooks na
  rede privada. O acesso externo ao Redis HTTP exige autenticação.

## Primeiro acesso

O cadastro público está fechado. A conta inicial abre o assistente para conferir
a organização, o fuso e os termos. O operador conecta o WhatsApp pelo QR code e
pode configurar um provedor de IA. A telemetria comunitária permanece desligada.
Guarde as credenciais em um gerenciador de senhas. Arquivos locais de ambiente,
incluindo `.env.owner` e `.env.managed`, nunca devem entrar no Git.

## Operação

Os deploys automáticos do Git estão desativados. Publique explicitamente
`deploy/managed-stack` como produção na Vercel. Não publique a branch `main`
diretamente. O build usa o lockfile do pnpm e 8 GiB de heap para verificar os
tipos. Para atualizar, ensaie em homologação, faça backup e confira as migrações
da versão antes de coordenar a publicação da interface com as imagens de app,
worker e scheduler. Não reaplique o baseline nem use o atualizador de VPS.

Após cada publicação, verifique `/api/v1/health`, login, as filas e os logs do
agendador. Depois de configurar os canais, teste mensagens e anexos nos dois
sentidos, inclusive o limite de upload do proxy. Valide SMTP, recuperação de
senha e políticas de acesso antes de convidar a equipe.
