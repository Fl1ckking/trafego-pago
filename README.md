# trafego-pago

Skill de tráfego pago no Meta. Ensina três estruturas separadas para o agente que opera a conta: teste e controle, teto de lance por ângulo, e teste de um criativo por campanha com escala no teto.

Não cita pessoa, curso nem apelido. As regras estão no `SKILL.md`.

## O que o agente faz com ela

- Monta teste e controle, e corta pelo CPA da conta.
- Monta o teto de lance por ângulo, com pré-escala e a segunda conta.
- Monta o teste 1-1-1 e a escala no teto, com o pacote de 5 anúncios.
- Não mistura as três na mesma conta. A ordem diz qual usar.

## Instalar

A pasta precisa se chamar `trafego-pago` e ter o `SKILL.md` dentro.

No Grok, o caminho de skill do projeto é:

```text
.grok/skills/trafego-pago/SKILL.md
```

Copia os dois arquivos pra essa pasta, ou clona este repositório com esse nome dentro de `skills`.

O agente chama com `/trafego-pago`. Também entra sozinho quando o pedido for ligar, cortar ou escalar anúncio.

## Repositório

Privado. É o método da operação, não um texto público.
