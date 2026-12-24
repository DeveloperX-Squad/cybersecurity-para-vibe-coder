# Dinheiro e pedidos (pontos 7 a 11)

Regra de ouro: tudo que vale dinheiro é decidido no servidor ou no banco. O navegador só pede.

## Sumário
7. Alterar o preço no navegador
8. Pedido falso
9. Pagamento forjado
10. Cupom ou saque repetido (corrida)
11. Desconto sem teto

Antes de começar, faça a lista de todos os caminhos que criam ou mudam compra, reserva, saldo ou pagamento: cliente, funcionário, avisos de fora e rotinas automáticas.

## 7. Alterar o preço no navegador

**O que é:** a tela manda `preco: 120`. A pessoa muda para `preco: 1` e compra por 1 real.

**Como o atacante faz:** edita a chamada no navegador ou repete a chamada com outro valor. Também tenta valor zero, negativo e soma de pagamentos que não fecha.

**Como testar:**
1. Capture a chamada de compra e repita mudando preço, quantidade, frete e total.
2. Confira no banco o valor que ficou.
3. Tente gravar o item ou marcar como pago direto na tabela.
4. Tente pagar menos no provedor e veja se o pedido fecha.

**Como corrigir:** a chamada manda só o que foi escolhido (qual produto, quantos). O preço, o frete e o total o servidor busca e calcula.

**Seguro quando:** o valor gravado é o do banco, não importa o que a tela mandou.

**Armadilha:** o caminho do cliente costuma estar certo, e o do funcionário aceita qualquer preço. Teste os dois.

**Se for Supabase:** funções abertas ao visitante não devem receber preço nem valor. Tire do visitante o direito de inserir e mudar nas tabelas de pedido.

## 8. Pedido falso

**O que é:** alguém cria pedidos sem pagar e segura o estoque, ou mexe no pedido de outra pessoa.

**Como o atacante faz:** grava direto na tabela, reserva muitas vezes, confirma o próprio pagamento, usa o pedido de outro.

**Como testar:**
1. Sem login, tente criar pedido direto no banco.
2. Com a conta B, mexa no pedido da conta A.
3. Ponha item já vendido no carrinho.
4. Tente confirmar o próprio pagamento.
5. Dispare várias reservas do mesmo item ao mesmo tempo. Só uma pode ganhar.

**Como corrigir:** só funções do servidor criam pedido. Reserva com prazo, limite por pessoa e por hora. Quem confirma pagamento manual é a loja. Trave a linha do item antes de conferir se está livre.

**Seguro quando:** não há pedido sem as regras e cada item é vendido uma vez só.

**Armadilha:** o botão "já paguei" pode segurar o item sem prazo. Ponha um aviso ao dono depois de um tempo. Não libere nem confirme nada sozinho sem o dono decidir.

## 9. Pagamento forjado

**O que é:** o app recebe um aviso "pago" (webhook) e acredita, sem conferir de quem veio.

**Como o atacante faz:** chama o endereço do aviso, ou a função do banco por trás dele, com dados inventados.

**Como testar:**
1. Liste todo aviso que vem de fora e toda função que grava pagamento.
2. Chame cada um com dados inventados, sem chave, com chave errada.
3. Chame a função do banco direto, pulando a rota do app.
4. Mande valor menor que o do pedido.
5. Mande o mesmo aviso duas vezes. O segundo não pode mudar nada.

**Como corrigir:**
- Confira a assinatura do aviso (HMAC) quando o provedor oferece.
- Pergunte ao provedor se aquele pagamento existe, e compare valor e pedido.
- A função que grava exige uma chave que só o servidor tem.
- Apague a versão antiga da função, sem a chave. Se ela ficar, a porta continua aberta.

**Seguro quando:** aviso inventado não grava nada, e aviso verdadeiro continua passando.

**Armadilha:**
- A rota conferia com o provedor, mas a função do banco aceitava qualquer um. Um aviso falso travou a cobrança e o verdadeiro passou a ser ignorado. Proteja as duas camadas.
- Ao mudar a assinatura da função, código e banco precisam entrar juntos. Planeje a ordem.
- Sem pagamento de verdade, o teste não prova tudo. Diga isso no relatório.

## 10. Cupom ou saque repetido ao mesmo tempo (corrida)

**O que é:** um cupom de uma vez só é usado 100 vezes, porque os 100 pedidos chegam juntos e todos veem "ainda não usado".

**Como o atacante faz:** dispara muitas chamadas no mesmo instante: cupom, saque, crédito, voucher, último item.

**Como testar:**
1. No ambiente de teste, dispare 5 ou mais chamadas em paralelo (um script com `Promise.all` serve).
2. Só uma pode passar.
3. Tente também valor negativo e acima do saldo.
4. Apague o que o teste criou.

**Como corrigir:** o banco trava a linha (`SELECT ... FOR UPDATE`) antes de conferir, ou usa uma regra única (índice `unique`), ou faz a mudança numa frase só (`UPDATE ... WHERE usado = false`).

**Seguro quando:** 5 tentativas juntas dão 1 sucesso e 4 recusas.

**Armadilha:** testar um clique depois do outro não mostra o problema. Tem de ser ao mesmo tempo. Se o app não tem cupom, teste os parentes: saque, crédito, reserva.

## 11. Desconto sem teto

**O que é:** um funcionário vende um item de 120 reais por 1 centavo. Também vale para quem baixa o preço no cadastro e vende depois "sem desconto".

**Como o atacante faz:** usa o desconto livre, ou soma baixas pequenas.

**Como testar:**
1. Com a conta de menor poder, venda por quase zero.
2. Baixe o preço 20% e depois dê mais 20%.
3. Tente por todos os caminhos: caixa, cadastro, mudança em lote, promoção, importar planilha, integração com marketplace.
4. Veja se o valor com desconto aparece (QR, total da maquininha) antes da autorização.

**Como corrigir:** é regra de negócio, então **o dono decide**. Um desenho que funciona:
- permissão "dar desconto", desligada por padrão;
- teto em porcentagem, que o dono muda;
- acima do teto, senha de quem pode, com liberação de uso único e prazo curto;
- o teto conta somado, a partir do preço de referência;
- registro de quem pediu, quem liberou e quanto;
- limite de tentativas na senha de liberação.

**Seguro quando:** o banco recusa o que passa do limite, em todos os caminhos.

**Armadilha (todas vistas na prática):**
- Vender pelo preço atual da etiqueta nunca é desconto. A trava não pode barrar isso, nem a subida de preço.
- Confira **antes** de mostrar QR ou valor. Travar só no "finalizar" é tarde: a cliente já pagou.
- Se o app muda o preço num serviço de fora, confira antes de chamar o serviço, e só depois grave.
- Arredonde a favor de quem vende e teste o centavo do limite.
- Tenha uma chave de emergência para desligar a regra.
- Sobra comum: item novo pode ser cadastrado já barato. Conte ao dono.
