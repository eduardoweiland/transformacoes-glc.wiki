# Ajuda sobre Transformações em GLC

## Interface do Sistema

A interface do sistema é dividida em três partes principais:

* A barra superior, que oferece as [ações globais](Ações da Barra Superior) que podem ser executadas no software
* O painel esquerdo é utilizado para [digitar a gramática de entrada](Entrada da Gramática)
* O painel direito é utilizado para apresentar os resultados das [transformações](Transformações).

## Organização do Código Fonte

O código fonte da **implementação** do software está dentro da pasta app na raiz do repositório. Todos os outros arquivos fora dessa pasta são utilizados apenas para o processo de desenvolvimento e **não fazem parte** do código fonte.

Dentro da pasta **app** existe um arquivo inicial chamado **index.html**. Este arquivo define o _layout_ do aplicativo, apenas. Nenhum lógica é implementada nesse arquivo. Um subdiretório de **app** é o **css**, que contém apenas um arquivo de personalização do _layout_, e também não possui nenhuma lógica dentro deste arquivo.

A implementação de toda a lógica da aplicação é feita dentro dos arquivos que estão no subdiretório **js**. Alguns deles não implementam a lógica da tarefa especificada no trabalho, mas apenas lógicas auxiliares (por exemplo, abrir e salvar arquivos e manipulação dos campos de entrada da gramática). Os únicos arquivos **relevantes** para a tarefa especificada são: _grammar.js_, _productionrule.js_ e _transformations.js_.

## Instalando o Software

Para ser possível instalar o software é necessário que o sistema já possua instalado algumas dependências. É **IMPOSSÍVEL EXECUTAR O SOFTWARE** se essas dependências não estiverem presentes. Caso seja inviável a configuração desses _softwares_ no computador, é disponibilizada uma [versão _online_](http://eduardoweiland.github.io/transformacoes-glc/) da ferramenta cujo funcionamento é igual ao que seria obtido seguindo os passos descritos a seguir.

### Requisitos

* Um servidor HTTP configurado para servir arquivos estáticos (no mínimo)
  * Tutorial: http://www.superdownloads.com.br/materias/6956-instalando-servidor-apache-no-windows-linux.htm
* [NodeJS](https://nodejs.org/) instalado no sistema.
  * Tutorial: http://udgwebdev.com/node-js-para-leigos-instalacao-e-configuracao/

### Instalação

A maneira mais fácil de instalar o software é apenas baixar a versão com todas as dependências instaladas (branch gh-pages). Tendo esses arquivos baixados e descompactos, basta colocá-los dentro da pasta do servidor web (localização depende da instalação) e acessar o caminho **/app** no caminho de instalação do software.