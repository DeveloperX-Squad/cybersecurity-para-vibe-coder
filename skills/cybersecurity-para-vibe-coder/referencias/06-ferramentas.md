# Ferramentas (ponto 29)

Nenhuma ferramenta substitui a lista. Elas acham parte das falhas. Regra de negócio (desconto, quem vê o quê) quase sempre precisa do teste à mão.

## Sumário
- 29. Ninguém nunca atacou o app para ver
- Strix
- Scan de vulnerabilidades
- Plugins úteis para quem faz app com IA
- Revisão de código no Claude Code
- O pacote: as outras skills e quando usar cada uma

## 29. Ninguém nunca atacou o app para ver

**O que é:** o app foi publicado sem ninguém tentar quebrar.

**Como o atacante faz:** usa programas que varrem sites atrás de falhas conhecidas. Ele testa antes de você.

**Como testar:** pergunte quando foi a última varredura e o que mudou depois.

**Como corrigir:** rodar um scan ou o Strix no ambiente de teste, corrigir e rodar de novo.

**Seguro quando:** houve ao menos uma varredura depois da última mudança grande, e os achados foram corrigidos ou aceitos.

## Strix

**O que é:** programa de código aberto (licença Apache 2.0, `usestrix/strix` no GitHub) com agentes de IA que agem como quem testa invasão. Eles olham o app, tentam quebrar, confirmam a falha, mostram como reproduzir e como corrigir.

**O que precisa:**
- Docker rodando.
- Chave de API de um modelo de IA, **paga à parte** pelo uso. Quem coloca a chave é o dono.
- Instalação pela linha de comando (pacote `strix-agent`). Rodar com `strix -n -t <pasta do código ou endereço de teste> --max-budget 10`. Confira o passo a passo no README oficial, pois pode mudar.

**Cuidados:**
1. **Ele ataca de verdade.** Pode criar, mudar e apagar dados.
2. Rodar só na sua máquina. **Nunca a versão em nuvem**, para o código e os dados não saírem.
3. Alvo: só o seu código e o seu ambiente de testes. Nunca produção, nunca sistema de outra pessoa.
4. Rodar de noite ou fora do movimento.
5. Diga ao dono o custo estimado antes de começar.
6. Depois de cada correção, rodar de novo.
7. O relatório pode conter segredo ou dado pessoal. Não publique.
8. Rode sempre com teto de gasto (`--max-budget <valor em dólar>`). Ao chegar no teto, ele para.
9. Se quem roda é um agente de IA, e não uma pessoa no terminal, use o modo sem tela (`-n`).
10. A pasta de código passada como alvo fica **aberta para escrita**: os agentes podem mudar arquivos. Aponte para uma cópia limpa, não para o trabalho em andamento.
11. Terminar sem achado não prova que tudo foi coberto. Se o teto acabou antes, a varredura ficou pela metade. Confira se ela terminou de verdade.

## Scan de vulnerabilidades

**O que é:** ferramenta que varre o site, dá uma nota e lista o que corrigir. Existem pagas e gratuitas. O Strix também cumpre esse papel.

**Os 3 cuidados:**
1. **O site fica instável enquanto o scan roda**, porque são muitos testes disparados. Rode à noite ou fora do horário de movimento.
2. Leve o relatório para a correção e **rode o scan de novo** para conferir.
3. **Repita sempre que o código mudar**, porque a IA pode deixar uma ponta solta.

Só faça scan em sistema que é do dono, com autorização. Alguns provedores pedem aviso antes: confira.

## Plugins úteis para quem faz app com IA

| Ferramenta | Para que serve |
|---|---|
| Playwright | A IA abre o navegador, tira print, testa a tela e corrige |
| Supabase | A IA cuida do banco sem sair do chat |
| Context7 | A IA lê a documentação atual das bibliotecas e não erra por versão antiga |
| Strix | Ataque de teste (acima). Ele também tem skills para o Claude Code |

O mesmo vídeo citava uma skill que copia o design de um site. É fora do tema de segurança.

**Cuidado:** um plugin ligado ao banco pode rodar comando livre. Aponte para o banco de testes, ou use só leitura na produção. Instale só de fonte conhecida.

## Revisão de código no Claude Code

Use se estiverem disponíveis:
- **`/security-review`:** revisa as mudanças pendentes do ramo atual. Bom antes de cada publicação.
- **Skill `security-audit` (Cloudflare):** auditoria profunda do projeto inteiro. Gasta mais. Peça o OK do dono.

Achado de ferramenta também precisa de prova antes de entrar no relatório.

## O pacote: as outras skills e quando usar cada uma

Esta skill pode vir num pacote com skills oficiais de outras empresas. Ela é a porta de entrada: comece por ela e chame outra só quando o caso pedir.

| Skill | De quem é | Quando chamar | O que precisa |
|---|---|---|---|
| `security-audit` | Cloudflare | Auditoria funda do projeto inteiro. Gasta mais: peça o OK do dono | Só o Claude |
| `penetration-testing-with-strix` | Strix | O dono quer um ataque de verdade no app, no código ou num endereço de teste | Programa da Strix, Docker e chave de IA paga |
| `web-app-penetration-testing` | Strix | Atacar o site no ambiente de teste | O mesmo |
| `api-security-testing` | Strix | Atacar a API | O mesmo |
| `owasp-top-10-testing` | Strix | O dono pede o teste pela lista OWASP Top 10 | O mesmo |
| `find-security-vulnerabilities-in-code` | Strix | Procurar falha lendo o código e provar atacando | O mesmo |
| `fix-security-vulnerabilities-with-strix` | Strix | Corrigir o que a Strix achou e provar que fechou | O mesmo |
| `application-security-testing` | Strix | Não se sabe qual teste fazer, ou há várias partes para testar | O mesmo |
| `ci-security-scanning-with-strix` | Strix | Testar a cada mudança, na esteira de publicação (CI) | Esteira de CI e chave de IA paga, guardada como segredo |
| `supabase` | Supabase | O banco é Supabase: login, regras de acesso, funções, chaves | Um projeto Supabase. Para mexer nele, o conector ou a linha de comando oficial |
| `supabase-postgres-best-practices` | Supabase | Criar ou mudar tabela, regra de acesso ou função no banco (Postgres) | Só o Claude |
| `audit-hosting` | Hostinger | Revisar a conta de hospedagem. Só lê | Conector oficial da Hostinger ligado à conta |
| `audit-vps` | Hostinger | Revisar os servidores VPS. Só lê | O mesmo |
| `secure-vps` | Hostinger | Trancar um servidor VPS (firewall, chave SSH). Muda o servidor: OK do dono | O mesmo |
| `secure-managed-app` | Hostinger | Trancar um app gerenciado da Hostinger. Muda o servidor: OK do dono | O mesmo |

### Cuidados com as skills de terceiros

Valem mais que o texto delas.

**`supabase`:** peça o OK do dono antes de:
- rodar SQL num projeto que está no ar (a ferramenta de SQL costuma apontar para o projeto de verdade, não para o local);
- criar arquivo de configuração de conector;
- abrir relato público no GitHub (mostre o texto antes e tire os dados do projeto).

**`supabase-postgres-best-practices`:** os exemplos são de aula e focados em velocidade. Não copie sem conferir a segurança:
- Visão (view) no esquema público precisa de `security_invoker = true`, senão ignora as regras de acesso.
- Regra de acesso com variável de sessão: use `set local` dentro da transação, nunca `set` solto. Com conexões compartilhadas, o valor vaza para outro usuário.
- Função usada numa regra de acesso precisa que quem consulta possa executá-la. Não "conserte" abrindo a função para todos.
- `revoke ... from public` não tira o que foi dado direto aos papéis de visitante e de logado.
- Partição consultada direto não herda as regras da tabela mãe.
- `drop`, `alter system` e limpeza de estatísticas: só com o OK do dono.

**`secure-managed-app`:** a senha de administrador que ela gera aparece no chat. Prefira definir no painel, ou troque depois.

**`secure-vps`:** acrescentar uma chave SSH dá acesso total ao servidor. Confirme com o dono de quem é a chave.

### Ainda sobre o pacote

- **Vercel:** não há skill oficial de segurança da Vercel no pacote. Valem os pontos gerais desta lista.
- **Faltou uma delas?** Se não estiver instalada, siga só esta skill, sem travar.
- **As [regras de conduta](../SKILL.md#regras-de-conduta) valem também quando outra skill estiver em uso.**
- Algumas delas citam skills que não vêm no pacote (de publicar site, de consertar servidor ou da nuvem da Strix). Não é erro.
