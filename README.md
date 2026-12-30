# Axiom WORM Backups (off-Supabase, gratuito)

Cópia cifrada append-only dos backups do Axiom, fora do Supabase/da VPS/do PC do dono.

- Cada backup .axbak e cada snapshot lógico/RLS do Supabase é enviado pelo Axiom (nuvem-worm.cjs) como um **novo commit** via GitHub Contents API.
- Branch `main` com proteção: **sem force-push, sem deleção, histórico linear, enforce_admins=true**.
- Arquivos cifrados com **AES-256-GCM** (o conteúdo/segredo nunca entra no repositório).
- Caminhos: `backups/AAAA-MM-DD/backup-*.axbak` e `supabase-logical/AAAA-MM-DD/schema-rls-*.json.gz.enc`.
- Manifesto oficial com trigger WORM continua no Supabase (`public.axiom_worm_manifest` + bucket `axiom-backups-worm`). Este repositório é o espelho gratuito independente (WORM-like via histórico Git protegido).
- Verificação: `git log --oneline` mostra a linha do tempo; cada arquivo tem SHA-256 registrado em `data/nuvem-worm.json` no Axiom.
