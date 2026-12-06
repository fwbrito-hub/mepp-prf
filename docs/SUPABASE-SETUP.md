# Configurar sincronização Supabase

O modo local funciona sem Supabase. A sincronização entre dispositivos é opcional.

## 1. Criar projeto
1. Crie um projeto no Supabase.
2. Abra **SQL Editor**.
3. Copie e execute `supabase/schema.sql`.

O script cria `public.mepp_user_data`, habilita RLS e limita cada conta à linha associada a `auth.uid()`.

## 2. Copiar credenciais públicas
No painel do projeto, em **Project Settings → API**, copie:
- Project URL;
- chave public/anon.

Não copie nem publique a chave `service_role`, secrets ou credenciais administrativas.

## 3. Conectar no aplicativo
1. Abra **Configurações**.
2. Informe Project URL e chave public/anon.
3. Salve.
4. Crie uma conta com e-mail e senha ou entre.
5. Use **Sincronizar agora** para sincronização manual.

A senha não é armazenada pelo MEPP-PRF. O Supabase Auth cuida da autenticação. A chave anon é pública; a privacidade dos registros depende das políticas RLS.

## 4. Cuidados
- Faça backups JSON periódicos.
- Se a cópia remota for mais recente, o app pede confirmação antes de substituir o estado local.
- A sincronização é acionada após registros e também pode ser solicitada manualmente.
- Não desative RLS e não conceda acesso anônimo à tabela.
- Nunca coloque a chave `service_role` no JavaScript, no GitHub ou no navegador.
