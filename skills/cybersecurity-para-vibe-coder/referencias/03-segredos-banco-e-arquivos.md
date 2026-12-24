# Segredos, banco e arquivos (pontos 12 a 19)

## Sumário
12. Chave secreta no navegador ou no Git
13. Arquivo `.env`
14. Banco aberto (RLS)
15. SQL injection
16. Validar no site e no servidor
17. Upload que não é o que diz ser
18. Firewall e portas
19. Pacotes inventados e auditoria

## 12. Chave secreta no navegador ou no Git

**O que é:** a chave da IA está no código do site. Qualquer um copia, usa, e a fatura chega para você.

**Como o atacante faz:** abre o código do site no navegador, baixa os arquivos JavaScript, lê o histórico do repositório.

**Como testar:**
1. Baixe os arquivos JavaScript do site (com e sem login) e procure prefixos de chave, `service_role`, `secret`, `Bearer`, chave privada e nomes das variáveis secretas.
2. Veja se existem mapas de código (`.js.map`) públicos.
3. Procure no histórico inteiro do Git, não só nos arquivos de hoje.
4. Veja segredos guardados em tabela: leia cada uma com cada tipo de usuário.
5. Veja se algum segredo vai dentro do texto mandado para uma IA ou para o log.

**Como corrigir:** segredo só no servidor, em variável de ambiente. O site chama o seu servidor, e o servidor chama o serviço. **Chave que vazou tem de ser trocada**, apagar do arquivo não basta.

**Seguro quando:** no navegador só existe o que é público de propósito (endereço, chave publicável, chave de site do captcha).

**Armadilha:** um achado no histórico pode ser chave de mentira de teste. Confira antes de alarmar. E chave "publicável" do banco é pública mesmo: o que protege é a regra de acesso (ponto 14).

**Se for Next.js:** tudo que começa com `NEXT_PUBLIC_` vai para o navegador. Marque módulos com segredo com `server-only`.

**Se for Supabase:** a chave `service_role` ou `sb_secret_` pula todas as regras. Nunca no site.

## 13. Arquivo `.env`

**O que é:** o arquivo com as senhas foi para o Git, ou o site entrega o arquivo.

**Como o atacante faz:** pede `/.env`, `/.git/config`, `/backup.zip`, `/dump.sql`, ou lê um repositório.

**Como testar:**
1. Veja quais `.env*` o Git rastreia e o histórico deles.
2. Peça ao site: `/.env`, `/.env.local`, `/.env.production`, `/.git/HEAD`, `/db.sql`, `/backup.zip`.
3. Todos têm de dar negado ou não existir.

**Como corrigir:** `.env*` no `.gitignore` (menos o exemplo, só com nomes). Se vazou, trocar as chaves. Bloquear arquivos ocultos no servidor. Repositório privado, com segundo fator nas contas.

**Seguro quando:** histórico sem segredo e o site não entrega arquivo nenhum desses.

**Armadilha:** resposta 200 pode ser só a tela de login do app, e não o arquivo. Abra o conteúdo antes de concluir.

## 14. Banco aberto (RLS)

**O que é:** o app só mostra os seus dados, mas a tabela inteira pode ser lida direto pela API.

**Como o atacante faz:** pega o endereço e a chave pública no próprio site e consulta as tabelas.

**Como testar:**
1. Com a chave pública, sem login, leia todas as tabelas e visões.
2. Crie uma conta nova sem nenhum vínculo e leia tudo de novo.
3. Tente inserir, mudar e apagar.
4. Chame cada função do banco que o visitante pode chamar.
5. O esperado é zero linhas ou "permissão negada".

**Como corrigir:** regras de acesso ligadas em toda tabela. Negar por padrão e liberar só o preciso. Tirar do visitante os privilégios que sobram. Todo objeto novo nasce fechado.

**Seguro quando:** visitante e conta sem vínculo não leem nem gravam nada que não seja público.

**Armadilha:**
- Funções novas podem nascer abertas para todo mundo, mesmo com as tabelas fechadas.
- Visões podem rodar como o dono e ignorar as regras. Cada uma precisa de filtro próprio.
- Armazenamento de arquivos tem regras separadas. Teste.
- Guardar coluna com hash ou token liberada para leitura é o mesmo que abrir a conta.
- Depois de tirar um privilégio, confira que as páginas públicas continuam abrindo.

**Se for Supabase:**
- `enable row level security` em todas as tabelas do `public`.
- `security definer` com `set search_path = ''` e conferência de quem chama.
- `revoke execute ... from public, anon` nas funções que não são de visitante.
- Rode os avisos de segurança (advisors) do painel e explique cada um.
- Para testar um papel: dentro de uma transação, `set local role anon` e desfaça no fim.

## 15. SQL injection

**O que é:** a pessoa digita um pedaço de comando na busca e o banco executa.

**Como o atacante faz:** escreve aspas, `' or 1=1`, ou sinais especiais em buscas, filtros e ordenação.

**Como testar:**
1. Procure no código SQL montado juntando texto (`+`, crase com `${}`).
2. Procure `execute` e SQL dinâmico dentro do banco.
3. Em cada busca, digite `'`, `%`, `,`, `(`, `)` e veja se dá erro estranho ou traz demais.

**Como corrigir:** sempre consulta com parâmetro ou ORM. No SQL dinâmico, `format` com `%I` e `using`.

**Seguro quando:** texto digitado nunca vira comando.

**Armadilha:** bibliotecas de consulta também têm filtros que aceitam texto (`.or()`, `.ilike()`). Tire os sinais especiais antes. Uma IA que escreve SQL na hora é o mesmo risco (ver ponto 23).

## 16. Validar no site e no servidor

**O que é:** a tela não deixa escrever quantidade negativa. Mas alguém copia a chamada e manda direto ao servidor.

**Como o atacante faz:** repete a chamada com campos vazios, gigantes, negativos, de outro tipo ou a mais.

**Como testar:** para cada ação que grava, mande a chamada por fora da tela com valores errados.

**Como corrigir:** a validação da tela é conforto. A que vale é no servidor, com um esquema (tipo, tamanho, faixa, lista fechada) e, para o que é crítico, regra no banco também. Aceite só os campos esperados.

**Seguro quando:** toda entrada errada é recusada mesmo sem passar pela tela.

**Armadilha:** corpo sem limite de tamanho derruba o servidor ou sai caro. Ponha teto.

## 17. Upload que não é o que diz ser

**O que é:** um "logo.png" que na verdade é uma página com script.

**Como o atacante faz:** muda o nome ou o tipo informado, manda SVG, HTML, arquivo enorme, nome com `../`.

**Como testar:**
1. Liste todos os envios de arquivo do app, um por um.
2. Envie um HTML dizendo que é imagem, um SVG, um arquivo grande.
3. Abra o arquivo guardado e veja se algo roda.
4. Tente gravar e ler na pasta de outra pessoa ou empresa.

**Como corrigir:**
- Lista curta de tipos e limite de tamanho, no depósito também.
- Confira os primeiros bytes do arquivo, ou converta a imagem de novo.
- O app escolhe o nome e a pasta. Nunca use o nome que veio.
- Sirva como anexo, com `nosniff`, ou em domínio separado.
- Evite SVG enviado por usuário.

**Seguro quando:** arquivo falso é recusado ou nunca roda.

**Armadilha:** o depósito confia no tipo informado, então a lista de tipos sozinha não basta. Depósito "público" costuma deixar listar os arquivos de todos. E áudio ou "outros" sem lista de tipos aceita qualquer coisa.

## 18. Firewall e portas

**O que é:** o banco ou um painel do servidor ficou aberto para a internet.

**Como o atacante faz:** varre as portas do endereço e tenta entrar no que responder.

**Como testar:** só no servidor do próprio dono, com autorização. Liste o que está escutando e o que o firewall libera (no servidor: `ss -tlnp` e a regra do firewall).

**Como corrigir:** fechar tudo, menos o necessário: em geral 80 e 443 (site) e 22 (acesso remoto, por chave e não por senha). Banco só interno.

**Seguro quando:** de fora só respondem as portas necessárias.

**Armadilha:** em hospedagem gerenciada quem cuida das portas é o provedor: vale pouco, marque "Não se aplica" e diga por quê. Contêineres podem abrir portas por fora do firewall. Cuidado para não se trancar fora ao mexer na porta 22.

## 19. Pacotes inventados e auditoria

**O que é:** a IA manda instalar uma biblioteca que não existe. Um hacker registra esse nome com vírus.

**Como o atacante faz:** publica pacotes com nomes que as IAs costumam inventar, ou parecidos com os famosos.

**Como testar:**
1. Antes de instalar, veja no registro oficial: existe? há quanto tempo? quantos usam? aponta para um repositório de verdade?
2. Revise as dependências já instaladas.
3. Rode a auditoria (`npm audit`, `pip-audit` ou equivalente) e veja os alertas do repositório e da hospedagem.

**Como corrigir:** trocar ou remover o suspeito, atualizar o que tem falha, manter o arquivo de trava (lockfile).

**Seguro quando:** todo pacote é conhecido e a auditoria não tem falha alta sem explicação.

**Armadilha:** `npm audit fix --force` pode quebrar o app. Atualize com cuidado e teste. Confira se o alerta vale para a versão que está no ar.
