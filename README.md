# Cybersecurity para Vibe Coder

Um pacote de skills para o Claude ajudar você a achar brechas e fechar falhas no seu app.

## O que é

Uma skill é um pacote de instruções que o Claude lê quando precisa.

A principal, `cybersecurity-para-vibe-coder`, ensina o Claude a agir como um desenvolvedor sênior de segurança: ele pensa como quem ataca, mostra a falha, corrige, testa de novo e explica em palavras simples.

As outras são skills de segurança oficiais de outras empresas, para casos específicos.

## Para quem serve

Para quem cria app, site ou sistema conversando com uma IA e não é programador.

Quem é programador também pode usar como lista de conferência.

## O que vem no pacote

A nossa skill funciona sozinha. As outras são reforço: comece pela nossa e ela diz quando chamar cada uma.

| Skill | De quem é | Para que serve | O que precisa para funcionar |
|---|---|---|---|
| `cybersecurity-para-vibe-coder` | Deste pacote | A porta de entrada: 29 pontos, como testar, como corrigir e o relatório | Só o Claude |
| `security-audit` | Cloudflare | Auditoria funda do projeto inteiro. Gasta mais | Só o Claude |
| `penetration-testing-with-strix` | Strix | Ataque de teste em app, código ou endereço | Programa da Strix, Docker e chave de IA paga |
| `web-app-penetration-testing` | Strix | Ataque de teste num site | O mesmo |
| `api-security-testing` | Strix | Ataque de teste numa API | O mesmo |
| `owasp-top-10-testing` | Strix | Teste pela lista OWASP Top 10 | O mesmo |
| `find-security-vulnerabilities-in-code` | Strix | Achar falha lendo o código | O mesmo |
| `fix-security-vulnerabilities-with-strix` | Strix | Corrigir o que a Strix achou | O mesmo |
| `application-security-testing` | Strix | Escolher o teste certo e montar o plano de correção | O mesmo |
| `ci-security-scanning-with-strix` | Strix | Testar a cada mudança no código | Esteira de publicação (CI) e chave de IA paga |
| `supabase` | Supabase | Trabalhar com banco, login e regras do Supabase | Um projeto Supabase e o conector ou a linha de comando oficial |
| `supabase-postgres-best-practices` | Supabase | Boas práticas de banco Postgres, incluindo regras de acesso | Só o Claude |
| `audit-hosting` | Hostinger | Revisar a conta de hospedagem, sem mudar nada | Conector oficial da Hostinger ligado à sua conta |
| `audit-vps` | Hostinger | Revisar os servidores VPS, sem mudar nada | O mesmo |
| `secure-vps` | Hostinger | Trancar um servidor VPS | O mesmo |
| `secure-managed-app` | Hostinger | Trancar um app gerenciado | O mesmo |

As skills de terceiros são escritas em inglês. Pode conversar em português.

Vercel: não há skill oficial de segurança da Vercel no pacote. Para apps lá, valem os 29 pontos.

## O que a skill principal confere

São 29 pontos:

| Tema | Pontos | Exemplo |
|---|---|---|
| Acesso e contas | 6 | Alguém digita `/admin` e entra |
| Dinheiro e pedidos | 5 | Alguém muda o preço antes de pagar |
| Segredos, banco e arquivos | 8 | A chave secreta aparece no site |
| IA e scripts | 5 | Alguém manda a IA ignorar as regras |
| Links e "esqueci a senha" | 4 | Um link antigo ainda abre a conta |
| Varredura | 1 | Ninguém nunca testou atacar o app |

Ela tem dois jeitos de trabalhar:

- **Consulta rápida:** enquanto você constrói, confere só a parte que está mudando.
- **Passada completa:** antes de publicar, confere tudo e entrega um relatório.

## Como instalar

1. Baixe este repositório.
2. Abra a pasta `skills` e copie **todas as pastas** que estão dentro dela.
3. Cole em um destes lugares:
   - `~/.claude/skills/` para valer em todos os seus projetos;
   - `.claude/skills/` dentro da pasta do projeto, para valer só nele.
4. Abra uma conversa nova.

Quer só a lista dos 29 pontos? Copie só a pasta `cybersecurity-para-vibe-coder`.

Se você já tiver uma skill com o mesmo nome de pasta, guarde a sua antes de colar por cima.

O sinal `~` quer dizer a sua pasta de usuário. Se a pasta `skills` não existir, crie.

## Como usar

Escreva no chat, com as suas palavras. Por exemplo:

- "Meu app está seguro?"
- "Vou publicar amanhã. Passa o pente fino na segurança."
- "Criei o 'esqueci a senha'. Confere se dá para burlar."
- "Acha as brechas no pagamento e fecha."

## O que ela NÃO faz

- Não substitui um teste de invasão feito por um profissional.
- Não garante que o app está 100% seguro.
- Só ataca ambiente de teste, com dados de teste. No app de verdade ela apenas olha, a não ser que você libere.
- Não paga nem instala ferramentas sozinha. Algumas cobram pelo uso.

As regras acima são da skill principal. Cada skill de terceiro tem o próprio texto, então leia o que o Claude pedir antes de autorizar.

Use só em sistemas que são seus, ou que o dono autorizou.

## De quem é cada parte

As skills da Cloudflare, Strix, Supabase e Hostinger pertencem às próprias empresas e seguem a licença de cada uma. Elas não têm ligação com este pacote nem o recomendam.

A origem, a versão e a licença de cada uma estão em [ORIGEM-E-LICENCAS.md](ORIGEM-E-LICENCAS.md). Os textos das licenças ficam na pasta `licencas`.
