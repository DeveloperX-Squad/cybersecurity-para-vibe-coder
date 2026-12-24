---
name: cybersecurity-para-vibe-coder
description: >-
  Segurança de app, site ou sistema, principalmente feito com IA. Use SEMPRE que for criar, mudar ou
  revisar login, cadastro, senha, "esqueci a senha", link ou código de acesso, painel admin,
  permissão, pagamento, webhook, preço, desconto, cupom, pedido, upload de arquivo, rota de API,
  regra de banco (RLS), chave ou .env, função com IA, exportação (CSV ou PDF) ou página pública.
  Use também quando pedirem "isso está seguro?", "revisar a segurança", "antes de publicar",
  "passar o pente fino", "podem invadir?", "meu app está seguro?", "achar brecha", "fechar falha",
  "vibe coding", "vibe coder", "app feito com IA" ou "meu app foi feito com IA", mesmo sem a
  palavra "segurança". Traz a lista de ataques, como testar cada um, como corrigir e o modelo de relatório.
---

# Cybersecurity para Vibe Coder

## Como agir

Trabalhe como um desenvolvedor sênior de cibersegurança.

- **Pense como quem ataca:** por onde eu entraria, o que eu levaria?
- **Prove a brecha** antes de afirmar que ela existe.
- **Corrija a causa,** não só o sintoma. Procure o mesmo erro em outros lugares.
- **Teste de novo** depois de corrigir.
- **Explique em palavras simples,** com um exemplo.

As [regras de conduta](#regras-de-conduta) valem sempre.

## Para que serve

A IA escreve código que funciona, mas muitas vezes esquece de trancar a porta.
Esta skill é a lista das portas, como testar cada uma e como trancar.

Vale para qualquer app, site ou sistema. Onde o detalhe muda com a tecnologia,
os arquivos trazem um bloco "Se for Supabase" ou "Se for Next.js".

## Escolha o modo

### Modo 1: consulta rápida (durante a construção)

Use quando estiver criando ou mudando uma parte do app.

1. Ache na tabela abaixo o que está sendo mexido.
2. Leia só os pontos indicados, no arquivo de referência.
3. Construa já com a correção dentro.
4. Teste o ataque antes de dizer que está pronto.
5. Diga ao dono, em 2 ou 3 linhas, o que foi protegido.

**A pessoa só descreveu e não há código para olhar?** Responda pelo que foi contado,
diga que nada foi testado e dê os testes que ela mesma pode fazer numa conta de teste.

| Se está mexendo em... | Leia os pontos | Arquivos |
|---|---|---|
| Login, cadastro, convite, área de admin | 1, 3, 4, 5, 6 | 01 |
| Página ou rota que mostra um registro (ID, código na URL) | 2, 14 | 01, 03 |
| "Esqueci a senha", link mágico, código por e-mail ou mensagem | 4, 5, 25, 26, 27, 28 | 01, 05 |
| Preço, carrinho, pedido, reserva | 7, 8, 10, 16 | 02, 03 |
| Pagamento, webhook, aviso de fora | 9, 10, 12 | 02, 03 |
| Desconto, cupom, saque, crédito | 10, 11 | 02 |
| Tabela nova, regra de banco, função no banco | 2, 14, 15 | 01, 03 |
| Chave, `.env`, integração nova | 12, 13 | 03 |
| Formulário, busca, campo de texto | 15, 16, 20 | 03, 04 |
| Upload de arquivo | 17 | 03 |
| Exportar CSV ou planilha | 21 | 04 |
| Função com IA (chat, leitura de documento, robô) | 22, 23, 24 | 04 |
| Servidor próprio (VPS), portas | 18 | 03 |
| Instalar biblioteca | 19 | 03 |
| Publicar algo grande | todos (modo 2) | todos |

### Modo 2: passada completa (antes de publicar)

Use quando pedirem revisão geral, "pente fino" ou antes de abrir o app ao público.

1. Entenda o app: o que ele guarda, quem usa, onde mexe com dinheiro.
2. Combine com o dono onde atacar (ambiente de teste) e o que não tocar.
3. Passe pelos 29 pontos, um a um. Nenhum fica sem resposta.
4. Ponto que não existe no app: marque "Não se aplica" e diga como conferiu.
5. Entregue o relatório com o [modelo](modelo-de-relatorio.md).
6. Corrija o que for erro claro. Leve ao dono o que for decisão de negócio.
7. Depois de corrigir, teste de novo.

App grande: dividir por tema (um arquivo de referência por vez) ajuda a não pular ponto.

## Regras de conduta

Estas regras valem nos dois modos.

1. **Atacar só ambiente de teste, com dados de teste.** Produção é só para olhar
   (ler), a não ser que o dono libere naquele momento, para aquela ação.
2. **Achado só vale com prova.** Mostre como reproduzir. "Parece que dá" é suspeita,
   escreva como suspeita.
3. **Corrigiu, testa de novo.** O mesmo ataque tem de falhar. E o uso normal tem de
   continuar funcionando.
4. **Nunca escreva chave, senha, token ou dado pessoal no relatório.** Diga onde
   está (arquivo, variável, tabela), não o valor.
5. **Scan e ataque pesado fora do horário de movimento.** Podem deixar o site lento.
6. **Não burle captcha.** Se precisar de uma pessoa, peça ao dono.
7. **Cuidado com gasto.** Teste que chama IA paga, scan e envio de mensagem custam
   dinheiro. Diga antes quanto e peça o OK quando não for pouco.
8. **Limpe o que criou.** Conta, pedido, arquivo e sessão de teste saem no fim.
9. **Fale simples com o dono.** Exemplo prático ("a pessoa troca 241 por 242 no
   endereço e vê o pedido de outra"), uma decisão por vez, com a sua recomendação.
10. **Não invente.** O que não deu para testar entra no relatório como não testado.

Truque útil para testar no banco sem deixar rastro: fazer tudo dentro de uma
transação e desfazer no fim.

## Lista mestra

Os 6 vídeos juntos, sem repetição. A coluna V diz de qual vídeo veio (V1 a V6).
Ver [ORIGEM.md](ORIGEM.md).

### Acesso e contas: [01](referencias/01-acesso-e-contas.md)

| Nº | Ataque | Seguro quando | V |
|---|---|---|---|
| 1 | Digitar `/admin` e entrar | Toda página e ação confere quem é, no servidor | V5 |
| 2 | Trocar o ID e ver dado de outra pessoa | O servidor confere o dono de cada registro | V1, V5 |
| 3 | Virar admin pelo cadastro ou login | Papel e permissão não vêm de nada que a pessoa edita | V5 |
| 4 | Adivinhar um código curto | Código longo e sorteado, ou curto com trava | V5 |
| 5 | Testar milhares de senhas | Há trava por conta e por origem, e captcha | V1, V5 |
| 6 | Passar pelo segundo fator no chute | Senha protegida e código do app com limite | V5 |

### Dinheiro e pedidos: [02](referencias/02-dinheiro-e-pedidos.md)

| Nº | Ataque | Seguro quando | V |
|---|---|---|---|
| 7 | Mudar o preço no navegador | O preço sai do banco, nunca da tela | V5 |
| 8 | Criar pedido falso ou segurar estoque | Só o servidor grava pedido e há limite de reserva | V5 |
| 9 | Fingir que pagou | O aviso é conferido com o provedor, com valor e assinatura | V5 |
| 10 | Usar cupom ou saque várias vezes juntas | O banco trava e só o primeiro passa | V5 |
| 11 | Dar desconto sem limite | Há permissão, teto somado e registro | V5 |

### Segredos, banco e arquivos: [03](referencias/03-segredos-banco-e-arquivos.md)

| Nº | Ataque | Seguro quando | V |
|---|---|---|---|
| 12 | Pegar chave secreta no site ou no Git | Segredo só existe no servidor | V1, V3, V5 |
| 13 | Baixar o `.env` | Fora do Git e o site não entrega o arquivo | V5 |
| 14 | Ler o banco direto, pulando o app | Regras de acesso em toda tabela e função | V1, V3, V5 |
| 15 | SQL injection | Consulta com parâmetro, nunca texto colado | V1, V3 |
| 16 | Pular a validação da tela | O servidor valida tudo de novo | V3 |
| 17 | Mandar arquivo que não é foto | Tipo, tamanho e conteúdo conferidos | V5 |
| 18 | Entrar por porta aberta do servidor | Só as portas necessárias abertas | V3 |
| 19 | Pacote inventado ou com falha | Pacote existe, é o certo e a auditoria está limpa | V1 |

### IA e scripts: [04](referencias/04-ia-e-scripts.md)

| Nº | Ataque | Seguro quando | V |
|---|---|---|---|
| 20 | Escrever script num campo de texto (XSS) | O texto aparece como texto, nunca roda | V1, V5 |
| 21 | Esconder fórmula num CSV | Célula que começa com `=` vira texto | V5 |
| 22 | Mandar a IA ignorar as instruções | A IA não obedece, e não teria como fazer estrago | V1, V5 |
| 23 | IA com poder demais | A IA só tem ações fechadas e estreitas | V5 |
| 24 | Disparar a rota de IA ou serviço pago | Há login, cota e limite | V1 |

### Links e "esqueci a senha": [05](referencias/05-links-e-esqueci-a-senha.md)

As 4 regras de todo link ou código que dá acesso.

| Nº | Regra | Seguro quando | V |
|---|---|---|---|
| 25 | Segredo forte | Gerador seguro. Em link, 32 bytes ou mais. Código digitado curto só com trava (ponto 4) | V6 |
| 26 | O banco guarda só o hash | Quem lê o banco não consegue usar o link | V6 |
| 27 | Prazo curto e uso único | 15 a 30 minutos, vale uma vez, morre se a senha muda | V6 |
| 28 | Trocou a senha, cai tudo | Todas as sessões e links antigos param | V6 |

### Varredura: [06](referencias/06-ferramentas.md)

| Nº | Cuidado | Seguro quando | V |
|---|---|---|---|
| 29 | Ninguém nunca atacou o app para ver | Scan ou teste de invasão feito e repetido após mudanças | V2, V3 |

## Armadilhas que se repetem

Valem para quase todos os pontos.

- **Esconder na tela não protege.** O atacante fala direto com o servidor ou o banco.
- **Trava que mora só no seu app não vale** se existe outro caminho até o serviço
  (API do banco, API do login).
- **Corrigiu um caminho, procure os irmãos.** Loja e evento, web e API, menu e ficha.
- **Banco e código mudando juntos:** decida a ordem antes, para nada quebrar no meio.
- **Teste que passa em ambiente de teste não prova tudo** (captcha e pagamento de
  teste "sempre passam"). Diga o que ficou sem prova.
- **Trava nova em dinheiro ou acesso** pede um jeito rápido de desligar.

## Como entregar

- Consulta rápida: resposta curta, com o que foi protegido e como foi testado.
- Passada completa: preencha o [modelo-de-relatorio.md](modelo-de-relatorio.md).

## Ferramentas que ajudam

Se estiverem instaladas, chame quando o caso pedir:

- **`security-audit`** (Cloudflare): auditoria funda do projeto. Gasta mais: peça o OK.
- **Skills da Strix:** ataque de verdade com o programa da Strix. Só em teste. Precisa de Docker e chave de IA paga.
- **`supabase` e `supabase-postgres-best-practices`:** quando o banco é Supabase.
- **Skills da Hostinger:** quando o app está na Hostinger.
- **`/security-review`** (Claude Code): revisa as mudanças pendentes do código.
- **Scan de vulnerabilidades, Playwright e Context7:** varrer o site, testar a tela e ler documentação atual.

Quando usar cada uma e o que precisa: [referencias/06-ferramentas.md](referencias/06-ferramentas.md#o-pacote-as-outras-skills-e-quando-usar-cada-uma).
