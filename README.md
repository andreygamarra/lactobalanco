# LactoBalanço: calculadora de padronização de gordura do leite

Calculadora gratuita para laticínios. Você informa o volume e os teores de gordura do silo, e ela mostra quantos litros de leite desnatado ou de creme adicionar para chegar à gordura desejada.

**[Abrir a calculadora](https://andreygamarra.github.io/lactobalanco/)**

Funciona no navegador do celular ou do computador, sem instalar nada e sem criar conta.

## O que ela faz

- **Reduzir gordura:** calcula o volume de leite desnatado a adicionar.
- **Aumentar gordura:** calcula o volume de creme ou de leite mais gordo a adicionar.
- Mostra o volume final no silo e permite copiar o resultado.
- Traz os padrões de gordura do leite fluido da IN 76/2018 do MAPA: integral, semidesnatado e desnatado.

## Como o cálculo é feito

É uma fórmula fixa de balanço de massa, que qualquer pessoa pode conferir.

**Reduzir gordura**, considerando o desnatado com 0% de gordura:

```
desnatado (L) = volume original × (gordura original − gordura desejada) ÷ gordura desejada
```

Exemplo: 25.000 L com 21% de gordura, para chegar a 17,5%, pedem 5.000 L de desnatado. Volume final: 30.000 L.

**Aumentar gordura:**

```
creme (L) = volume original × (gordura desejada − gordura original) ÷ (gordura do creme − gordura desejada)
```

Exemplo: 15.000 L com 15% de gordura, para chegar a 17% usando creme com 38%, pedem 1.428,57 L de creme. Volume final: 16.428,57 L.

## Limites

- O cálculo é feito em volume e não corrige a diferença de densidade entre leite e creme.
- Se o desnatado usado tiver gordura residual, o teor final fica um pouco acima do calculado.
- O resultado é uma estimativa. Confirme o teor final por análise antes de liberar o lote.

## Privacidade

A calculadora não pede dados pessoais e não usa cookies. Os números digitados ficam só no seu aparelho.

## Sugestões

Encontrou um erro ou tem uma ideia? Abra uma [issue](https://github.com/andreygamarra/lactobalanco/issues).

Desenvolvido por Andrey Gamarra.
