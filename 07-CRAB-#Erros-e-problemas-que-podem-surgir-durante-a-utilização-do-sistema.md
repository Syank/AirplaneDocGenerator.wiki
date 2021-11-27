# Durante a utilização da aplicação, problemas podem surgir

### ❌ Erros durante a criação de um projeto
Ao criar um novo projeto, verifique se:
- O nome do novo projeto é único, isto é, não existe outro no sistema com o mesmo nome;
- O arquivo da _Codelist_ escolhida está no [formato correto](#%EF%B8%8F-formato-correto-da-codelist);
- O arquivo da _Codelist_ possui um ***Sheet*** com o mesmo nome escolhido para o projeto.

### ❌  Erros durante a importação de um projeto
Ao importar um projeto, certifique-se que:
- Não exista outro projeto no sistema com o mesmo nome da pasta do projeto, já que o nome da pasta escolhida será o nome do projeto;
- O nome da pasta é um nome de projeto válido, seguindo o padrão XXX-YYYY, em que X são números e Y são letras;
- O arquivo da codelist possui um ***Sheet*** com o mesmo nome escolhido para o projeto.

### ❌ Erros durante a importação de uma nova codelist
Ao importar uma nova codelist a um projeto já existente, verifique se:
- O arquivo da _Codelist_ escolhido está no [formato correto](#%EF%B8%8F-formato-correto-da-codelist);
- O arquivo da _Codelist_ possui um ***Sheet*** com o mesmo nome escolhido para o projeto.

### ❌ Erros durante a geração de manuais
Ao gerar um manual, verifique se:
- Todas as linha da codelist do projeto selecionado possuem um arquivo associado.
- Todos os arquivos da última revisão possuem um arquivo associado.

### ✔️ Formato correto da Codelist

A _Codelist_ deve possuir as seguintes colunas, com o mesmo nome. As colunas dos _remarks_ podem mudar, porque cada manual tem seus _remarks_. Cada _remark_ gera uma nova coluna no arquivo da _Codelist_. Veja um exemplo na imagem abaixo:

<p align="center">
    <img src="https://github.com/Syank/AirplaneDocGenerator/blob/documentation/doc/wikiImages/colunascodelist.png" width="800"/>
</p>