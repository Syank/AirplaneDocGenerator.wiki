# 🗃️ A _Codelist_ do projeto contém as informações de como um manual deve ser gerado.

Clicando no botão de _Codelist_ na [página de gerenciamento](https://github.com/Syank/AirplaneDocGenerator/wiki/04-CRAB-%23P%C3%A1gina-de-gerenciamento-do-projeto), a seguinte janela será apresentada

<p align="center">
    <img src="https://github.com/Syank/AirplaneDocGenerator/blob/documentation/doc/wikiImages/codelistprojeto.png" width="800"/>
</p>

As _codelists_ guardam toda a informação sobre o projeto e as variações que os manuais que ele podem ter. Com exceção das colunas ***Nº Subseção*** e ***Subseção***, todos os outros campos são obrigatórios.

À direita da tabela há um campo de busca de linhas, em que você pode escolher o critério de filtro para pesquisar linhas da _Codelist_!

Logo abaixo estão alguns botões de administração da _Codelist_. O botão de exportar salvará uma cópia da _Codelist_ no formato ***.xlsx*** em seu computador, no local escolhido. O botão de importar permite substituir a _Codelist_ atual por uma nova, através de um arquivo ***.xlsx*** válido. Você pode consultar o formato válido de uma codelist [aqui](https://github.com/Syank/AirplaneDocGenerator/wiki/07-CRAB-%23Erros-e-problemas-que-podem-surgir-durante-a-utiliza%C3%A7%C3%A3o-do-sistema#%EF%B8%8F-formato-correto-da-codelist).

O botão de criar nova linha irá exibir a janela abaixo, em que você deve preencher todos os campos obrigatórios (já mencionados) e selecionar um arquivo para associar à linha.

<p align="center">
    <img src="https://github.com/Syank/AirplaneDocGenerator/blob/documentation/doc/wikiImages/novalinha.png" width="800"/>
</p>

<h1></h1>

As linhas possuem funcionalidades próprias, você pode editá-las ou associar arquivos a elas.

Toda linha deve possuir um arquivo associado. Quando o ícone de arquivo estiver vermelho, isso significa que não existe um arquivo associado a ela. Para resolver essa situação, você deverá clicar no ícone e então uma janela de seleção de arquivos irá permitir a escolha de um arquivo ***.pdf*** em seu computador para associar com a linha.

<p align="center">
    <img src="https://github.com/Syank/AirplaneDocGenerator/blob/documentation/doc/wikiImages/linha.png" width="800"/>
</p>

Após a associação, o ícone de arquivo da linha em questão deverá ficar verde, indicando que a linha agora possui um arquivo.

<p align="center">
    <img src="https://github.com/Syank/AirplaneDocGenerator/blob/documentation/doc/wikiImages/linhacomarquivo.png" width="800"/>
</p>

As informações da linha também podem ser editadas. Caso uma coluna da linha não seja preenchida, será mantido o seu valor original, isso com exceção das colunas não obrigatórias já mencionadas, ***Nº Subseção*** e ***Subseção***, que, caso não tenham seus valores preenchidos, ao confirmar a atualização das informações da linha fará com que seja atribuído a elas os valores novos, que serão vazios.

<p align="center">
    <img src="https://github.com/Syank/AirplaneDocGenerator/blob/documentation/doc/wikiImages/editandolinha.png" width="800"/>
</p>

Vale ressaltar algumas informações importantes: 
- A coluna ***Remarks*** da linha possui um padrão bem estabelecido para declarar o seu valor. Na imagem acima é possível ver que existem dois _remarks_ associados à linha, ***-50 (Mars), -60 (Satrun)***, sendo separados pela vírgula. Para declarar um _remark_, deve-se escrever neste padrão: **-XX (APELIDO)**, separando vários _remarks_ por vírgula, onde X são números e APELIDO deve ser o apelido do _remark_.

- Desta forma, ao declarar um novo _remark_, o sistema automaticamente irá identificá-lo e criar sua visualização na lista de variações da [página de administração](https://github.com/Syank/AirplaneDocGenerator/wiki/04-CRAB-%23P%C3%A1gina-de-gerenciamento-do-projeto) do projeto

### Revisão
Revisões são feitas a partir da janela da codelist, mas para facilitar a organização, separamos em outro tópico que você pode consultar [aqui](https://github.com/Syank/AirplaneDocGenerator/wiki/06-CRAB-%23Criando-revis%C3%B5es).
