# MEPP-PRF

Aplicação pessoal de execução dos quatro planos do Método de Estudo por Planos Programados (MEPP), associada à matriz QBStudy PRF — edição 14/10/2026.

## Implementado nesta versão

- **Plano Aprender:** metas com até três disciplinas, dez etapas, sequência de assuntos, resumo/checklist e materiais associados.
- **Plano Revisar:** revisões essenciais (+1 dia, +1 semana, +1 mês) e revisões permanentes.
- **Plano de Exercícios:** tríades de três disciplinas fechadas, listas por assunto, múltiplas tentativas, percentual e simulado complementar.
- **Plano de Legislação:** normas relacionadas a disciplinas fechadas, blocos semânticos e registro diário.
- Matriz com 136 títulos principais, busca, relatórios e backup JSON.
- Armazenamento local e sincronização opcional via Supabase Auth + Row Level Security (RLS).

## Executar localmente

Como a matriz é carregada com `fetch()`, use um servidor HTTP (abrir diretamente como `file://` pode ser bloqueado pelo navegador):

```bash
python -m http.server 8000
```

Acesse `http://localhost:8000`.

## Publicar no GitHub Pages

O workflow `.github/workflows/pages.yml` prepara apenas `index.html` e `assets/` e publica pelo GitHub Actions.

1. Abra **Settings → Pages**.
2. Em **Build and deployment**, selecione **GitHub Actions**.
3. Faça um novo push em `main` ou execute o workflow manualmente em **Actions**.
4. Consulte a URL em **Settings → Pages** ou no ambiente `github-pages`.

**Atenção:** este repositório é privado. GitHub Pages em repositórios privados exige GitHub Pro, Team ou Enterprise; no plano Free, o repositório precisa ser público. Além disso, o site Pages publicado fica público na internet, mesmo quando o repositório de origem pode ser privado (salvo configuração empresarial específica). Não torne o repositório público sem aceitar essa exposição. Consulte a documentação oficial sobre [planos GitHub](https://docs.github.com/en/get-started/learning-about-github/githubs-plans) e [criação do Pages](https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site).

## Sincronização Supabase (opcional)

1. Crie projeto no Supabase.
2. Execute `supabase/schema.sql` no SQL Editor.
3. No aplicativo, abra **Configurações**, informe Project URL e chave public/anon, salve e crie conta/login.
4. Nunca use a chave `service_role` no navegador.

Instruções: [docs/SUPABASE-SETUP.md](docs/SUPABASE-SETUP.md).

## Metodologia e fontes

Veja [docs/MEPP-METODOLOGIA.md](docs/MEPP-METODOLOGIA.md). O Plano Aprender não é cronograma diário; os quatro planos têm controles próprios.

A QBStudy declara como base o Edital PRF nº 1/2021, atualizado no documento para outubro de 2026. Não é um novo edital oficial. Os 136 títulos principais são usados como assuntos; os subitens detalhados não aumentam a contagem. Jurisprudência é mantida como grupo transversal.

## Dados e privacidade

Sem Supabase, dados ficam no armazenamento local deste navegador. Exporte backups JSON regularmente. Com Supabase, cada conta pode acessar apenas sua própria linha pela política RLS. O repositório não recebe dados pessoais de progresso.
