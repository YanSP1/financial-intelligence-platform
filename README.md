# Financial Intelligence Platform

[Comparar cenários no navegador](https://yansp1.github.io/finance.html)

Ferramenta educativa para comparar dois cenários de capitalização, mantendo aportes e inflação iguais. O cálculo roda no navegador, sem transmitir dados. As taxas são hipóteses do usuário. Esta versão não consulta cotações, não recomenda ativos e não deduz impostos ou taxas.

## Exemplo reproduzível

Abra finance.html ou execute `python -m http.server 8080 --bind 127.0.0.1` e visite http://127.0.0.1:8080/finance.html. Use R$ 1.000 iniciais, aporte zero, 12 meses, taxa A de 8%, B de 12% e inflação de 8%. Os saldos nominais serão R$ 1.080 e R$ 1.120. O primeiro equivale a R$ 1.000 de hoje.

```mermaid
flowchart LR
  Formulário --> Projeção
  Projeção --> Gráfico
  Projeção --> CSV
```

## Método e limites

Para taxa anual efetiva r e inflação anual i em frações, o saldo mensal é S(t) = S(t−1) × (1+r)^(1/12) + aporte. O poder de compra é S(t) / (1+i)^(t/12). O aporte é nominal e constante. Limite de 600 meses. Os cálculos usam ponto flutuante e o arredondamento de centavos acontece na apresentação e na exportação.

Execute `node --test test.js` com Node 22 ou superior. Os testes cobrem inflação, perdas, momento dos aportes, valores inválidos e capitalização. O CSV contém o mês zero.
