# Instalação gerenciada — em preparação

Base: release upstream `v1.154.0`, commit `4ee106c397eb4cc2be71ce738145a771299e7d88`.
Destino da alteração: infraestrutura. O núcleo do CRM permanece o da release.

## Recursos criados

- Fork: https://github.com/eusoumarcossena/DeskcommCRM
- Vercel: projeto `deskcomm-crm`, equipe `eusoumarcossena-1083s-projects`.
- Railway: projeto `8009d3d7-fcbe-4e26-8d13-38a1c226c7e5`, ambiente `production`.
- Railway: serviços `redis`, `redis-http`, `waha`, `worker`, `scheduler`.
- WAHA: volume de sessões montado em `/app/.sessions`.
- Supabase: aguardando confirmação da organização antes de criar o projeto novo.

## Arquitetura alvo

Vercel serve a interface e as rotas compatíveis com funções. Supabase gerencia
Postgres, Auth, Storage e Realtime. Railway executa processamento contínuo,
agendamentos, Redis e WAHA. Os serviços se comunicam por endpoints autenticados;
endereços privados do Railway não são acessíveis pela Vercel.

Esta instalação ainda não está pronta para uso. Criar os recursos não prova os
fluxos de login, banco, mensagens, anexos ou automações.

## Etapas restantes

1. Criar Supabase em São Paulo na organização confirmada; verificar eventual custo.
2. Aplicar extensões e `supabase/baseline.sql` pelo procedimento da release,
   verificar schema, RLS, buckets e Realtime, e configurar Auth e dono da instalação.
3. Instalar credenciais exclusivamente nos ambientes dos serviços. Segredos locais
   ficam em `.env.managed`, ignorado pelo Git; nunca copiar para este diretório.
4. Adaptar o agendador: o upstream usa `http://app:3000` fixo. Definir o destino
   autenticado das rotinas antes de ativá-lo. Não substituir as rotinas de um
   minuto pelo cron nativo de cinco minutos do Railway.
5. Resolver processamento FFmpeg e uploads de até 50 MB fora das funções Vercel.
6. Configurar webhooks por sessão, assinaturas e URLs públicas de WAHA/Redis HTTP;
   não publicar a rota global interna do WAHA como se fosse webhook público.
7. Validar build, tipos, lint, login, recuperação de senha, isolamento entre
   organizações, mídia e execução/repetição de tarefas antes de produção.

## Operação

Manter app, worker e schema na mesma release. Não executar o atualizador de VPS
para atualizar esta arquitetura. Atualizar a branch própria, validar em ambiente
de teste, aplicar schema compatível e publicar os serviços de forma coordenada.

O build usa heap de 8 GiB: a primeira tentativa local esgotou o limite padrão de
4 GiB durante a checagem de tipos. Isso não desliga a verificação TypeScript.
Build local com `VERCEL=1`, heap de 8 GiB e telemetria desligada: passou.
Lint: exit 0, zero erros e 943 avisos herdados da release. Checagem completa
de tipos em Node 22 com heap de 12 GiB: passou (exit 0). Esses testes não
comprovam funcionamento do banco ou integrações, que ainda não estão configurados.

Telemetria comunitária deve permanecer desligada (`SENTRY_DSN=off`) até uma escolha
explícita do operador. WhatsApp e IA só são ativados depois da configuração e teste.
