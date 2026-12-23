---
name: trafego-pago
description: >
  Opera tráfego pago no Meta. Monta campanha de teste e campanha de controle,
  corta pelo gasto e pelo CPA da conta, escala o orçamento e só então usa teto
  de lance. Use quando for ligar, cortar ou escalar anúncio, escolher a
  estrutura da campanha, ler jornada de compra, ou quando pedirem /trafego-pago.
---

# Tráfego pago

Duas camadas. A de cima é a campanha. A de baixo é a leitura do dado. Sem a leitura, a estrutura erra.

Uma oferta por conta de anúncio. Uma página por oferta. Não mistura duas ofertas na mesma conta.

O número que decide é o CPA da conta inteira, o gasto dividido pelas vendas de verdade. Não decide por último clique. Não decide pelo ROAS que a plataforma mostra no anúncio.

## Estrutura

```
cada teste = uma campanha nova
        |
        v
controle = uma campanha só, com o que passou
        |
        v
teto de lance = só na controle, depois que o CPA da conta existe
```

As duas campanhas são CBO, com um conjunto. O conjunto leva os anúncios. O público não se fatia copiando o mesmo anúncio. A fatia é o criativo.

No teste, no mínimo 3 criativos. Cada um difere dos outros em formato e em texto. Sobe sabendo o ângulo, o formato e quem aquilo alcança. Menos peça, com motivo.

Orçamento do teste: 1 CPA por criativo, e nenhum criativo entra com menos de R$ 30. Não espalha R$ 30 em dez peças.

A controle recebe só o que passou. Orçamento dela: 1 CPA por peça.

## Leitura

Antes de cortar, olha duas coisas e só essas:

1. Gastou ou não gastou.
2. O CPA da conta inteira subiu ou caiu.

O início de checkout no primeiro dia é leitura. Não é a régua do corte.

A jornada conta. Um criativo de conteúdo prepara. Um de prova fecha dias depois. Quem olha só a marcação do último clique pausa o que preparou, e a peça que vendia cai junto. O teste que gastou e não marcou venda pode ter achado gente nova. A plataforma mostra pra essa gente o anúncio que já vende. Pausar esse teste corta a entrada.

O dado fica no domínio da oferta. Não usa rastreador automático que recebe o webhook da venda. Quem recebe o webhook vê a oferta inteira. A visita da página e o início do checkout precisam aparecer com o mesmo identificador. A venda do dia 1 ou 2 casa pelo código que foi no link do checkout.

## Corte do teste

Primeira vez do produto: tem que vender no primeiro ou no segundo dia.

Já existe campanha vendendo: o teste fica 3 dias antes da decisão.

- Não gastou: corta. Não isola a peça esperando.
- Gastou e o CPA da conta caiu: passa pra controle.
- Gastou e o CPA da conta subiu: corta.
- Criativo que não gasta não fica no ar por estar bonito.

O que passou fica na controle e pode continuar no teste enquanto o CPA do teste estiver até 2 vezes o preço do produto. Passou disso: mata o teste e deixa a peça só na controle.

## Corte da controle

Mata a peça que ficar uma semana sem gastar.

Mata a peça cujo CPA passar de 2 vezes o preço do produto.

## Escala

Sobe 20% do orçamento a cada 2 dias. Não triplica no dia da venda. O dia seguinte, inteiro, no valor novo, é que mostra.

Mais criativo que passou é mais escala. Nem todo nicho escala. O primeiro alvo é lucro de 1 a 2 mil por dia. 5 mil por dia é outro jogo.

## Quando um criativo passa

A leva seguinte melhora o que vendeu. Não abre outro ângulo no lugar.

Melhora a promessa, a prova, a analogia, a frase mais simples, o mecanismo, o número e o depoimento. No vídeo, usa o que o orgânico desse público segura hoje pra prender.

Cardápio da leva, em cima da peça que passou:

- Imagem: a original, uma com gancho de 3 linhas, e mais três imagens.
- Vídeo: a original, outra de gancho, outra de manchete, outra de música.

Trocar só o gancho no mesmo corpo conta como o mesmo anúncio. Cada peça do teste ainda precisa diferir em formato e em texto.

Criativo novo não entra dentro da controle. Vira campanha de teste nova. O que passar entra no único conjunto da controle.

## Teto de lance

O teto de lance é o máximo que a campanha pode pagar por resultado. Entra por último, só na controle, e só depois que a conta já tem um CPA. O teto nasce desse CPA. Não começa teste dentro de campanha com teto.

Se a controle parou de gastar depois do teto, espera o dia seguinte antes de mexer. O dia inteiro no valor novo é que mostra se o teto está baixo ou se a peça cansou.
