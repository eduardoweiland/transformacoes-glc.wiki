# Entrada da Gramática

A gramática deve ser entrada no painel da esquerda, que é exclusivo para edição da gramática de entrada.

![Entrada da Gramática](https://cloud.githubusercontent.com/assets/1799015/8140894/671a765c-1136-11e5-8628-267d17092163.png)

Nesse painel, existem 5 campos para criar a gramática, que são:

* **Símbolos não terminais**: devem ser digitados todos os símbolos que serão considerados **não terminais** na gramática, separados por espaços ou vírgulas. Ao digitar um desses separadores, os símbolos já são separados e exibidos como _tags_, como exibido na imagem a seguir.

![Símbolos como tags](https://cloud.githubusercontent.com/assets/1799015/8140975/7ceef1a0-1137-11e5-81e6-f7b2c7e361a0.png)

* **Símbolos terminais**: devem ser digitados todos os símbolos que serão considerados **terminais** na gramática, separados por espaços ou vírgulas. Ao digitar um desses separadores, os símbolos já são separados e exibidos como _tags_, da mesma forma que ocorre com os símbolos não terminais.

* **Símbolo do conjunto de produções**: define qual é o símbolo utilizado para representar o conjunto de produções quando o formalismo da gramática é exibido na tela.

* **Símbolo de início das produções**: deve ser escolhido um dos símbolos não terminais para ser utilizado como início das produções da gramática. Para isso, basta digitar o símbolo no campo, sem nenhum espaço adicional.

* **Conjunto de produções**: nessa parte são criadas todas as regras de produção da gramática. O painel é dividido em várias linhas, onde cada uma representa uma regra de produção. Para adicionar uma nova, basta clicar no botão **ADICIONAR** na parte inferior e uma nova linha em branco será adicionada. No campo à esquerda da seta é inserido o símbolo não-terminal que gera as produções, que por sua vez são digitadas no campo à direita da seta. Nesse campo das produções pode-se digitar uma sequência de símbolo e separar produções diferentes utilizando-se as teclas (espaço), **|** (_pipe_) e **,** (vírgula). Para adicionar a sentença vazia como produção, basta clicar no botão azul que apresenta o símbolo dela, e para excluir completamente a regra basta clicar no botão vermelho com um X.