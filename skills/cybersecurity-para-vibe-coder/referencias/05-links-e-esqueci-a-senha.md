# Links, códigos e "esqueci a senha" (pontos 25 a 28)

As 4 regras valem para **todo** link ou código que deixa alguém entrar, trocar a senha ou ver dado privado: recuperar senha, confirmar e-mail, link mágico, convite, primeiro acesso, link para cliente, sessão.

## Comece por uma tabela

Liste cada caminho e marque as 4 regras: Atende, Não atende ou Não se aplica.

| Caminho | 1 Segredo | 2 Só hash | 3 Prazo e uso único | 4 Derruba sessões |
|---|---|---|---|---|
| Esqueci a senha | | | | |
| Confirmar e-mail | | | | |
| Convite | | | | |
| Link para cliente | | | | |

## 25. Regra 1: segredo forte

**O que é:** o segredo do link é sorteado de verdade e é grande. Código que a pessoa **digita** pode ser curto, mas só com as condições do [ponto 4](01-acesso-e-contas.md#4-adivinhar-código).

**Como o atacante faz:** chuta códigos curtos ou calcula o que foi feito de ID, data, e-mail ou `Math.random`.

**Como testar:** ache no código onde cada segredo nasce e conte os bytes. Procure `Math.random` e `random()` e veja para que servem.

**Como corrigir:** gerador seguro (`crypto.randomBytes`, `secrets.token_urlsafe`, `gen_random_bytes`). Segredo que vai dentro de um link: 32 bytes ou mais.

**Seguro quando:** todo segredo vem de gerador seguro, o de link tem 32 bytes ou mais, e todo código curto digitado cumpre as regras do ponto 4.

**Armadilha:**
- Nome da pessoa mais um pedaço curto é fraco.
- Alguns serviços prontos usam um código curto de e-mail como segredo do link. Aumente o tamanho no painel e encurte o prazo.

## 26. Regra 2: o banco guarda só o hash

**O que é:** o banco guarda uma impressão digital (hash, SHA-256 serve) do segredo, não o segredo.

**Como o atacante faz:** quem lê o banco, um backup ou um log pega o link pronto e usa.

**Como testar:**
1. Crie um link de teste e procure o segredo em todas as tabelas, filas, logs e e-mails guardados.
2. Veja quem consegue ler essas tabelas.

**Como corrigir:** gravar só o hash e comparar o hash na hora de usar. Hash simples (SHA-256) só serve para segredo grande. Código curto precisa de HMAC com uma chave que fica só no servidor (ou de um hash lento), além da trava de tentativas. Onde o texto precisa esperar para ser enviado, só o serviço de envio pode ler.

**Seguro quando:** o segredo só existe no link que a pessoa recebeu.

**Armadilha:**
- Código de 6 dígitos tem só 1 milhão de possibilidades: quem lê o hash simples testa todas na hora e descobre o código.
- Vista na prática: a tabela de acesso guardava o hash, mas a **fila de mensagens** guardava o texto inteiro, com o código em claro. Funcionários liam a fila e podiam entrar na conta do cliente.

## 27. Regra 3: prazo curto, uso único, morre com a senha

**O que é:** o link vale 15 a 30 minutos, funciona uma vez, e para de valer se a senha mudar.

**Como o atacante faz:** acha um link antigo no histórico, no e-mail ou no celular e usa.

**Como testar:**
1. Peça um link e use com 16 e 31 minutos. Não espere de verdade: no ambiente de teste, mude a data de envio no banco.
2. Use o mesmo link duas vezes.
3. Peça dois e use o mais velho.
4. Peça um, troque a senha, e use o antigo.

**Como corrigir:** data de validade conferida no servidor, marca de usado gravada na mesma operação, link novo apaga o anterior.

**Seguro quando:** vencido, usado ou antigo dá a mesma recusa.

**Armadilha:**
- O prazo padrão de serviços prontos costuma ser longo (1 hora ou mais). Confira o número no painel, em teste **e** em produção.
- Antivírus de e-mail abre links sozinho. Abrir não deve gastar: só o botão "Continuar" gasta.
- Link de primeiro acesso às vezes precisa de horas (a pessoa abre depois). É decisão do dono, com uso único obrigatório.

## 28. Regra 4: trocou a senha, caem sessões e links

**O que é:** depois de trocar a senha, quem estava logado em outro aparelho sai na hora, e os links antigos morrem.

**Como o atacante faz:** roubou a sessão e continua dentro, mesmo depois que a vítima trocou a senha.

**Como testar:**
1. Entre duas vezes, como sessões A e B.
2. Troque a senha pela A.
3. Com a B, tente: renovar o acesso, chamar a API, abrir uma página. Os três têm de falhar.
4. A sessão A continua funcionando.
5. Volte a senha de teste ao que era.

**Como corrigir:** apagar as outras sessões e links na troca de senha, e fazer o servidor conferir se a sessão ainda existe.

**Seguro quando:** a sessão B perde o acesso no primeiro clique.

**Armadilha:**
- Token assinado (JWT) continua valendo até vencer, mesmo com a sessão apagada. Encurte o prazo ou confira a sessão a cada consulta.
- A tela precisa tratar a sessão morta: apagar o cookie e mandar ao login com um aviso. Cuidado com volta sem fim entre login e início.
- Tenha um jeito rápido de desligar a conferência nova, caso tranque todo mundo.

**Se for Supabase:** o token de acesso vale até vencer. Dá para conferir se o `session_id` do token ainda está em `auth.sessions`, na função central das regras de acesso. Prazo e tamanho do código ficam nas opções de e-mail do Authentication.

## Outros casos que a prática mostrou

### Link sem senha para dado de cliente
Um link "só para ver o extrato", sem prazo, é uma senha que nunca vence e que vai parar em conversas. Peça login, ou dê prazo curto e uso limitado. Se o dono quiser manter, registre como decisão.

### Prazo longo demais
Links de 24 horas ou de dias aumentam a janela de roubo. Leve ao dono o número atual, o sugerido e o que muda no dia a dia.

### Endereço interno num link de volta
Atrás de um intermediário (proxy), o servidor acha que seu endereço é o interno (como `0.0.0.0:3000`) e manda a pessoa para lá, ou aceita o endereço que o atacante informou no cabeçalho `Host`. Monte os links com o endereço público configurado. Teste o redirecionamento olhando para onde ele aponta.

**Se for Next.js:** não use `request.nextUrl.origin` para montar link que vai para o cliente.

### Descobrir quem tem conta
"Esse e-mail não existe" conta para o atacante quem é cliente. Use a mesma resposta. Se o dono preferir avisar, ponha limite de consultas.

### Caminhos esquecidos
A regra pode estar certa na gestão e errada na área do cliente, ou o contrário. Teste cada caminho da tabela.
