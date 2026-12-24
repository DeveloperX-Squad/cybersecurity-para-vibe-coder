# Origem e licenças

Conferido em 24/12/2026.

A pasta `skills/cybersecurity-para-vibe-coder/` é deste pacote. A origem dela está no `ORIGEM.md` de dentro da pasta.

O resto é de terceiros. Cada um segue a própria licença, com o texto na pasta `licencas/`.

## Cloudflare

- Repositório: https://github.com/cloudflare/security-audit-skill
- Commit: `c1c8a8c1471069fb0e188eeaff69b8e8db6564a8`
- Data do commit: 14/09/2026
- Licença: MIT (`licencas/LICENSE-cloudflare-MIT.txt`)
- Pasta que entrou: `security-audit`
- O que foi mudado: nada.

## Strix

- Repositório: https://github.com/usestrix/strix
- Commit: `1435efc26a73d0fcf7f8f2e572c610980716d71d`
- Data do commit: 24/12/2026
- Licença: Apache-2.0 (`licencas/LICENSE-strix-Apache-2.0.txt`)
- Pastas que entraram: `penetration-testing-with-strix`, `web-app-penetration-testing`, `api-security-testing`, `owasp-top-10-testing`, `find-security-vulnerabilities-in-code`, `fix-security-vulnerabilities-with-strix`, `application-security-testing`, `ci-security-scanning-with-strix`
- O que foi mudado: este pacote somou um bloco "AVISO DO PACOTE" no `SKILL.md` de cada uma das 8, logo depois do cabeçalho. São 6 linhas somadas por arquivo (uma em branco e 5 de aviso). Nenhuma linha foi tirada ou alterada.

## Supabase

- Repositório: https://github.com/supabase/agent-skills
- Commit: `c9be0e931b7930f7d02126d04774d904c381e7d7`
- Data do commit: 02/10/2026
- Licença: MIT (`licencas/LICENSE-supabase-MIT.txt`)
- Pastas que entraram: `supabase`, `supabase-postgres-best-practices`
- O que foi mudado: nada.

## Hostinger

- Repositório: https://github.com/hostinger/mcp
- Commit: `56a572532ed661ee2e1244beda025e46c1b7457f`
- Data do commit: 23/12/2026
- Licença: MIT (`licencas/LICENSE-hostinger-MIT.txt`)
- Pastas que entraram: `audit-hosting`, `audit-vps`, `secure-vps`, `secure-managed-app`
- O que foi mudado: nada.
- Para funcionar, precisam do conector oficial da Hostinger ligado à conta. O passo a passo oficial está em https://github.com/hostinger/claude-plugin, que traz cópias iguais dessas 4 pastas.

## O que ficou de fora

| O quê | Por quê |
|---|---|
| `managed-pentesting-with-strix` (Strix) | É só a versão em nuvem: pede conta nova, envia o código para fora e compra créditos |
| Vercel | O repositório `vercel-labs/agent-skills` não tinha skill de segurança nem arquivo de licença na data da conferência |
| Outras skills da Hostinger (publicar, migrar, consertar, domínio) | Não são de segurança |
| Demais skills dos outros repositórios | Só entrou o que é de segurança ou do banco |

Algumas skills que entraram citam, no texto, skills que ficaram de fora. O texto não foi alterado.

## Atualizações

Estas são cópias de uma data. Para a versão mais nova, vá ao repositório de origem.
