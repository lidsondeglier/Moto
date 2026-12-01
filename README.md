# Moto Community

React + TypeScript + Tailwind + Supabase. PWA, mobile first.

## Banco de dados
Rode no SQL Editor do Supabase, na ordem: `supabase/migrations/001_perfis.sql` e `002_perfil_motos_fotos.sql`.

## Rodar localmente
1. `npm install`
2. Copie `.env.example` para `.env` e preencha (Supabase > Project Settings > API: Project URL e anon public key).
3. No Supabase, SQL Editor: cole e rode `supabase/schema.sql`.
4. `npm run dev`

Sem `.env`, abre em modo demonstração (nada é salvo).

## Publicar (GitHub + Vercel)
1. Crie um repositório no GitHub e envie o projeto (o `.env` NÃO vai: já está no .gitignore).
2. Vercel > Add New > Project > importe o repositório. Framework: Vite (detecta sozinho).
3. Em Environment Variables, cadastre `VITE_SUPABASE_URL` e `VITE_SUPABASE_ANON_KEY`. Deploy.
4. Supabase > Authentication > URL Configuration: coloque o endereço da Vercel em Site URL e em Redirect URLs.
Cada `git push` publica uma nova versão automaticamente.
