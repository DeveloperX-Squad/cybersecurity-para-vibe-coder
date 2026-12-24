# Acesso e contas (pontos 1 a 6)

## Sumário
1. Área de admin sem guarda
2. Trocar o ID (IDOR)
3. Virar admin pelo cadastro ou login
4. Adivinhar código
5. Limite de tentativas e captcha
6. Segundo fator

## 1. Área de admin sem guarda

**O que é:** a pessoa digita `/admin` no endereço e entra, porque o app só escondeu o botão.

**Como o atacante faz:** tenta `/admin`, `/painel`, `/dashboard`, `/api/...` sem login ou com uma conta comum.

**Como testar:**
1. Liste todas as páginas, rotas de API e ações do servidor.
2. Abra cada uma sem login. Tem de ir para o login ou dar erro.
3. Abra cada uma com uma conta comum. Tem de negar antes de mostrar qualquer dado.

**Como corrigir:** uma função única que confere quem é a pessoa e o que ela pode. Toda página e toda ação chama essa função, no servidor.

**Seguro quando:** nenhuma página ou ação da gestão responde sem passar pela conferência.

**Armadilha:** o teste costuma cobrir as páginas e esquecer as ações. Crie um teste automático: ação nova sem guarda derruba o teste, a não ser que esteja numa lista de "públicas de propósito". Prove o teste criando uma ação falsa sem guarda.

**Se for Next.js:** toda Server Action é um endereço público, mesmo que só apareça numa tela fechada. A guarda vai dentro de cada uma. Não confie só no `proxy` ou `middleware`.

## 2. Trocar o ID (IDOR)

**O que é:** o endereço termina em `/pedido/241`. A pessoa troca 241 por 242 e vê o pedido de outra.

**Como o atacante faz:** troca números, códigos e apelidos na URL, no corpo da chamada ou direto na API.

**Como testar:**
1. Crie duas contas de teste, A e B.
2. Com a conta B, peça cada coisa da conta A pelo ID real: ler, mudar e apagar.
3. Tudo tem de vir vazio ou negado.
4. Faça o controle: B consegue ver o que é dela. Sem isso o teste não prova nada.
5. Em app com várias empresas ou lojas, repita entre elas, em todas as tabelas.

**Como corrigir:** o servidor ou o banco filtra pelo dono em toda leitura e escrita. O dono vem da sessão, nunca do que o navegador mandou. Onde o endereço é público (sem login), use um código longo e sorteado.

**Seguro quando:** nenhum dado de A aparece para B, por nenhum caminho.

**Armadilha:**
- Páginas "só de leitura" que pedem só um @ ou um telefone, que os outros conhecem. Quem sabe o @ vê os dados. Peça senha ou leve ao dono como decisão.
- Arquivos guardados (fotos, documentos) também têm ID. Teste o armazenamento.
- Links curtos que redirecionam: confira para onde podem levar.

**Se for Supabase:** ligue RLS em todas as tabelas. Cada política de inserir e mudar confere o dono. Funções `security definer` pulam a RLS: cada uma precisa da própria conferência. Teste também chamando a função direto pela API.

## 3. Virar admin pelo cadastro ou login

**O que é:** no cadastro, a pessoa manda junto `papel: admin` e o app aceita.

**Como o atacante faz:** acrescenta campos na chamada, edita o próprio perfil pela API, muda os dados extras da conta.

**Como testar:**
1. Com conta comum, tente mudar o próprio papel, permissões e empresa pela API.
2. Crie uma conta mandando campos de admin junto.
3. Tente chamar as funções de dono (convidar, dar permissão, mudar plano).
4. Veja se o cadastro público está aberto quando não deveria.

**Como corrigir:** papel e permissão só mudam por função do servidor que confere quem pede. Cadastro e convite pegam as permissões do convite guardado no banco, não do formulário. Tire a permissão de gravar na tabela de perfis.

**Seguro quando:** toda tentativa dá "negado" e a conta nova nasce sem poder nenhum.

**Armadilha:** a tabela de perfis pode estar protegida só por uma regra. Se um dia alguém criar "a pessoa edita o próprio perfil", ela passa a se dar papel de admin. Deixe a tabela só para leitura pela API.

**Se for Supabase:** `user_metadata` a própria pessoa edita. Nunca decida permissão por ele. Cuidado com gatilhos de usuário novo que copiam os metadados.

## 4. Adivinhar código

**O que é:** o convite é `1234`. O robô tenta todos.

**Como o atacante faz:** testa todos os códigos curtos, ou descobre o padrão (número em sequência, data, ID).

**Como testar:**
1. Liste todo código que dá acesso a algo: convite, link, QR, cupom, código de 6 dígitos.
2. Para cada um veja: tamanho, como é gerado, prazo e se há trava de tentativas.
3. Procure `Math.random`, ID, data ou nome virando código.
4. Erre várias vezes seguidas e veja se trava.

**Como corrigir:** código sorteado por gerador seguro e longo (ver regra 25 no arquivo 05). Se precisar ser curto para a pessoa digitar, só com todas estas regras:
- número máximo de erros **por código** (exemplo: 5), depois o código morre;
- pedir um código novo **não** zera o contador de erros;
- limite de pedidos de código novo por conta e por origem;
- prazo de 15 minutos ou menos e uso único;
- código novo cancela o anterior;
- guardado com HMAC e uma chave que fica só no servidor (ver regra 26).

**Seguro quando:** chutar não dá certo nem com um robô trabalhando dias.

**Armadilha:** número em sequência (`pedido=241`) não é segredo. Quem protege é a conferência de dono.

## 5. Limite de tentativas e captcha

**O que é:** o login aceita milhares de senhas por minuto. Um robô acerta.

**Como o atacante faz:** lista de senhas comuns ou vazadas, muitas contas ou uma só. Pula o seu app e chama direto o serviço de login.

**Como testar:**
1. Erre a senha várias vezes com a mesma conta. Tem de travar.
2. Troque o aparelho ou o endereço a cada tentativa. A trava da conta continua.
3. Chame o serviço de login direto, sem passar pelo app. Sem captcha tem de recusar.
4. Faça o mesmo em "esqueci a senha", reenviar e-mail, consulta por telefone ou CPF.

**Como corrigir:**
- Trava por conta (exemplo: 5 erros param 15 minutos) e por origem.
- Captcha no serviço de login, conferido no servidor.
- Para cliente comum, pedir captcha só depois de algumas tentativas. Quem entra normal nunca vê.
- Resposta igual para "conta existe" e "não existe", ou decisão clara do dono para avisar.

**Seguro quando:** a tentativa direta sem captcha é recusada e a 6ª senha errada não é testada.

**Armadilha:**
- Freio guardado na memória do servidor do app não vale para quem chama o banco ou o login direto. Guarde o contador no banco.
- Ordem para ligar captcha: primeiro o código novo no ar (login, convite, primeiro acesso, funções), por último o botão no painel. Ao contrário, ninguém entra.
- Deixe escrito como desligar. Ao ligar em produção, o dono testa o login na hora.
- Chave de teste "sempre passa": o ambiente de teste não prova a chave verdadeira. Nunca use chave de teste em produção.
- Navegador automático não passa no captcha verdadeiro. Quem testa é uma pessoa. Não burle.
- Domínio novo precisa ser cadastrado no serviço de captcha.
- Se o captcha não carregar, não dê tentativas extras de graça.
- Toda trava por conta deixa um estranho parar a conta de alguém por um tempo. Ofereça saída (link de recuperação) e avise o dono.
- Em IPv6, conte pela rede, não pelo endereço inteiro. Guarde o endereço como resumo (hash).
- Uma política de segurança de conteúdo (CSP) nova pode bloquear o script do captcha. Teste antes de valer.

**Se for Supabase:** "Authentication › Attack Protection" liga o captcha no próprio serviço de login (os nomes dos menus podem mudar). Funções que fazem login também precisam mandar o token.

## 6. Segundo fator

**O que é:** o código de 6 dígitos do aplicativo pode ser chutado se não houver limite.

**Como o atacante faz:** já tem a senha e testa códigos direto no serviço de login.

**Como testar:** com uma conta de teste, erre o código muitas vezes, chamando o serviço direto. Veja se trava. Apague o fator de teste no fim. Não force a ponto de travar o projeto inteiro.

**Como corrigir:** limite por conta no serviço de login. Se o serviço ou o plano não permite, proteja bem a senha (ponto 5) e leve ao dono como risco aceito ou não.

**Seguro quando:** há limite, ou o dono aceitou o risco sabendo dele.

**Armadilha:**
- Alguns serviços só oferecem essa trava em plano caro. Confira o plano antes de prometer.
- Gatilho no banco pode não resolver, porque a tentativa errada nem sempre é gravada.
- O fator tem de ser exigido também no banco, não só na tela.
