# Modelo de relatório

Copie, preencha e entregue. Frases curtas. Sem chave, senha, token ou dado pessoal.

---

# Revisão de segurança: (nome do app), (data)

**O que foi testado:** (ambiente de teste, versão do código)
**O que só foi olhado:** (produção, painéis)
**Quem pediu:** (dono)

## Resumo

- Falhas críticas: 0
- Falhas altas: 0
- Falhas médias: 0
- Falhas baixas: 0
- Decisões esperando o dono: 0

## Os pontos

Resultado: **Seguro**, **Corrigido**, **Decisão do dono** ou **Não se aplica**.
Se não deu para testar, não marque "Seguro": escreva o motivo em "O que ficou aberto".

| Nº | Ponto | Resultado | O que foi feito |
|---|---|---|---|
| 1 | Área de admin sem guarda | | |
| 2 | Trocar o ID | | |
| 3 | Virar admin pelo cadastro ou login | | |
| 4 | Adivinhar código | | |
| 5 | Limite de tentativas e captcha | | |
| 6 | Segundo fator | | |
| 7 | Alterar o preço | | |
| 8 | Pedido falso | | |
| 9 | Pagamento forjado | | |
| 10 | Cupom ou saque repetido | | |
| 11 | Desconto sem teto | | |
| 12 | Chave no navegador ou no Git | | |
| 13 | Arquivo `.env` | | |
| 14 | Banco aberto | | |
| 15 | SQL injection | | |
| 16 | Validar no site e no servidor | | |
| 17 | Upload falso | | |
| 18 | Firewall e portas | | |
| 19 | Pacotes e auditoria | | |
| 20 | Script em campo de texto | | |
| 21 | Fórmula em CSV | | |
| 22 | Prompt injection | | |
| 23 | IA com poder demais | | |
| 24 | Rota paga sem limite | | |
| 25 | Link: segredo forte | | |
| 26 | Link: só o hash no banco | | |
| 27 | Link: prazo e uso único | | |
| 28 | Link: trocar a senha derruba tudo | | |
| 29 | Varredura ou ataque de teste | | |

## Achados

Um bloco por achado.

### A. (título curto) | Gravidade: (crítico, alto, médio, baixo) | (corrigido, aberto)

- **O que acontece:** (uma frase com exemplo)
- **Prova:** (como reproduzir, passo a passo)
- **Correção:** (o que mudou e onde)
- **Teste depois:** (o mesmo ataque, resultado)

## Escala de gravidade

| Nível | Quando usar | Prazo |
|---|---|---|
| Crítico | Qualquer um de fora lê ou muda dados de todos, entra como admin ou move dinheiro | Agora |
| Alto | Um ataque realista alcança dados ou dinheiro de outras pessoas | Antes de publicar |
| Médio | Precisa de uma condição (ter conta, já saber a senha, ser funcionário) ou o estrago é limitado | Nas próximas semanas |
| Baixo | Reforço. Sozinho não causa estrago | Quando der |

## Decisões do dono

Uma por linha, em palavras simples, com a recomendação.

| Nº | Pergunta | Opções | Recomendação | Resposta |
|---|---|---|---|---|
| 1 | | (a) (b) | | |

## O que ficou aberto

- Não testado, e por quê.
- Correção feita só no ambiente de teste, ainda não publicada.
- O que só o dono pode fazer (painel, conta, chave, compra).
- Como desfazer cada mudança importante.
- Quando repetir a varredura.
