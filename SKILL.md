---
name: trafego-pago
description: >
  Opera tráfego pago no Meta com três estruturas separadas: teste e controle,
  teto de lance por ângulo, e teste de um criativo por campanha com escala no
  teto. Use quando for ligar, cortar ou escalar anúncio, escolher a estrutura,
  ler jornada, ou quando pedirem /trafego-pago.
---

# Tráfego pago

Três estruturas. A ordem diz qual a conta usa. Uma conta roda uma. Misturar as três na mesma conta vira caos.

Uma oferta por conta de anúncio. Uma página por oferta. Não duplica o mesmo anúncio na mesma conta: ele briga consigo no leilão.

Orçamento mudado no mesmo dia reseta o aprendizado. O dia seguinte, inteiro, no valor novo, é que mostra.

Dia bom e dia ruim existem. A plataforma entrega pros melhores que o orçamento alcança. Subiu a verba, entra gente menos pronta, o número cai. Não é a plataforma que quebrou.

## 1. Teste e controle

A de cima é a campanha. A de baixo é a leitura. Sem a leitura, a estrutura erra.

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

O número que decide é o CPA da conta inteira, o gasto dividido pelas vendas de verdade. Não decide por último clique. Não decide pelo ROAS que a plataforma mostra no anúncio.

### Leitura

Antes de cortar, olha duas coisas e só essas:

1. Gastou ou não gastou.
2. O CPA da conta inteira subiu ou caiu.

O início de checkout no primeiro dia é leitura. Não é a régua do corte.

A jornada conta. Um criativo de conteúdo prepara. Um de prova fecha dias depois. Quem olha só a marcação do último clique pausa o que preparou, e a peça que vendia cai junto. O teste que gastou e não marcou venda pode ter achado gente nova. A plataforma mostra pra essa gente o anúncio que já vende. Pausar esse teste corta a entrada.

O dado fica no domínio da oferta. Não usa rastreador automático que recebe o webhook da venda. Quem recebe o webhook vê a oferta inteira. A visita da página e o início do checkout precisam aparecer com o mesmo identificador. A venda do dia 1 ou 2 casa pelo código que foi no link do checkout.

### Corte do teste

Primeira vez do produto: tem que vender no primeiro ou no segundo dia.

Já existe campanha vendendo: o teste fica 3 dias antes da decisão.

- Não gastou: corta. Não isola a peça esperando.
- Gastou e o CPA da conta caiu: passa pra controle.
- Gastou e o CPA da conta subiu: corta.
- Criativo que não gasta não fica no ar por estar bonito.

O que passou fica na controle e pode continuar no teste enquanto o CPA do teste estiver até 2 vezes o preço do produto. Passou disso: mata o teste e deixa a peça só na controle.

### Corte da controle

Mata a peça que ficar uma semana sem gastar.

Mata a peça cujo CPA passar de 2 vezes o preço do produto.

### Escala

Sobe 20% do orçamento a cada 2 dias. Não triplica no dia da venda.

Mais criativo que passou é mais escala. Nem todo nicho escala. O primeiro alvo é lucro de 1 a 2 mil por dia. 5 mil por dia é outro jogo.

Criativo novo não entra dentro da controle. Vira campanha de teste nova. O que passar entra no único conjunto da controle.

O teto de lance entra por último, só na controle, e só depois que a conta já tem um CPA. O teto nasce desse CPA. Não começa teste dentro de campanha com teto. Se a controle parou de gastar depois do teto, espera o dia seguinte antes de mexer.

## 2. Teto de lance por ângulo

O teto de lance é o máximo que se paga por compra. O teste já nasce com teto e com orçamento baixo. A pré-escala tira o teto de gasto e deixa o criativo decidir quanto gasta.

Duas montagens, e a conta usa uma:

- Uma campanha, com um conjunto por ângulo.
- Uma campanha por conjunto.

Nos 3 primeiros dias o que importa é volume e se o funil converte. Não gastar já é resposta. De 100 anúncios, 1 ou 2 acertam. Se 100 não gastam, a oferta é o problema.

Na pré-escala só sobe o orçamento, de 20% a 50%, e não mexe no lance. Quando instabiliza, reduz até o teto. No exemplo, o teto de gasto fica abaixo de 7 mil por dia. Prefere ficar abaixo do teto.

Escala, acima de 15 mil por dia, é outra conta, sem teto de lance, com os anúncios que gastaram pouco e venderam.

## 3. Um criativo por campanha, escala no teto

Quem está começando não inventa funil. Copia o que já escala.

1. Espiona o que está funcionando.
2. Modela melhorando: em cada bloco promete mais, faz analogia melhor, põe prova melhor, edita pra prender.
3. Compra tráfego nesta estrutura.

Descobrir estrutura nova tem custo de descoberta. Repetir o que já vende tem custo de execução. O segundo é mais barato. Criativo, aqui, é fazer melhor o que já funciona. Promete mais, mostra mais prova, explica o mecanismo com mais efeito, escreve mais simples, destaca mais benefício, põe mais número e mais depoimento. Olha o que o orgânico desse público segura hoje pra prender.

A primeira conversão fica mais fácil num produto barato, porque tem mais gente disputando o mesmo cliente. O viés desta estrutura é o produto barato. Produto físico caro, pacote e time comercial existem, e a conta deles é pior na escala.

Nicho que esta estrutura trata como evergreen: saúde, beleza e dinheiro. Relacionamento, nela, perdeu força.

### Teste

Uma campanha CBO 1-1-1 para cada criativo. Uma campanha, um conjunto, um anúncio.

No exemplo, o payout é US$ 80 e o orçamento é US$ 40 por dia, por 2 dias. A conta precisa da própria métrica de início de checkout. No exemplo, esse custo fica entre US$ 15 e US$ 20.

- Dia 1: olha CPM e CPC. Fora da métrica da oferta, descarta o criativo.
- Dia 2: olha o custo por início de checkout. Não bateu a métrica da oferta, descarta.

Fez uma venda e empatou: troca o gancho pra subir o clique, a taxa de gancho e a taxa de retenção.

Fez 2 vendas ou mais: vai direto pra campanha de teto.

Não joga anúncio novo dentro do teto pra testar. Às vezes ele é bom e não gasta, porque dentro do teto já tem peça melhor.

### Escala

Sobe a escala no fim de semana. Vende mais fácil.

Campanha CBO com teto de lance, no formato 1-X-X. No exemplo, 1 campanha, 1 conjunto e 5 anúncios. O orçamento inicial é 3 vezes o ticket. Com ticket de US$ 80, o orçamento inicial é US$ 240. O lance começa em 1 ticket, US$ 80.

Os 5 anúncios são o original mais 4 variações.

- Imagem: original, gancho de 3 linhas, imagem I, imagem II, imagem III.
- Vídeo: original, avatar, gancho, manchete, música de fundo.

Mexe o mínimo possível.

Orçamento, no máximo duas vezes no dia:

- ROAS de 2,0 a 2,5: sobe 50% em cada aumento.
- ROAS de 1,3 a 1,9: sobe 20% em cada aumento.

Lance:

- Fica numa faixa de 20% acima ou abaixo do valor que está gerando venda.
- Subiu o orçamento e a campanha não gasta o extra: sobe o lance no dia seguinte.
- Subiu o lance e continua sem gastar: abaixa o lance. O problema é o criativo.
- Gasta o orçamento rápido e segura o ROAS alto: a peça é um vencedor grande.

Criativo novo que passou no 1-1-1:

- Mesmo ângulo: entra na mesma campanha. Limite de 10 criativos por campanha.
- Ângulo diferente: abre um conjunto novo dentro da mesma campanha.

A escala que esta estrutura trata como a melhor é US$ 2 mil de gasto por conta, vezes uma quantidade grande de contas.

## Leva em cima do que já vendeu

Vale nas três. A leva seguinte melhora o que vendeu. Não abre outro ângulo no lugar.

Melhora a promessa, a prova, a analogia, a frase mais simples, o mecanismo, o número e o depoimento. No vídeo, usa o que o orgânico desse público segura hoje pra prender.

Trocar só o gancho no mesmo corpo conta como o mesmo anúncio.

Na estrutura 1, cada peça do teste ainda precisa diferir em formato e em texto. Na estrutura 3, o pacote de 5 anúncios da escala é o cardápio: original, gancho, e as outras variações de imagem ou de vídeo listadas lá.
