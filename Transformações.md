# Transformações

As transformações são exibidas do lado direito da tela. Cada transformação é apresentada em um painel separado, que possui um botão **Executar** individual. Depois que a gramática estiver editada no lado esquerdo, basta clicar nos botões executar de cada painel para que os resultados sejam exibidos.

Cada etapa das transformações utiliza o valor da etapa anterior como entrada. Então, se uma das etapas estiver desatualizada (se a gramática foi modificada depois que a transformação foi executada), todas as etapas seguintes utilizarão dados antigos. Ao executar uma das etapas, as seguintes **não** serão executadas automaticamente.

## Eliminar símbolos inúteis

![Eliminar símbolos inúteis](https://cloud.githubusercontent.com/assets/1799015/8527072/ef540954-23e0-11e5-827b-df8828e9304e.png)

## Retirar produções vazias

![Retirar produções vazias](https://cloud.githubusercontent.com/assets/1799015/8527071/ef52cb3e-23e0-11e5-8780-5f436a0e6751.png)

## Fatorar

![Fatorar](https://cloud.githubusercontent.com/assets/1799015/8527070/ef5172b6-23e0-11e5-9561-bfd7e28b58b3.png)

## Eliminar recursão à esquerda

![Eliminar recursão à esquerda](https://cloud.githubusercontent.com/assets/1799015/8527073/ef9e511c-23e0-11e5-9565-7d53691374f6.png)
