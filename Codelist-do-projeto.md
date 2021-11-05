# A Codelist do projeto contêm as informações de como um manual deve ser gerado

Clicando no botão de Codelist na [página de gerenciamento](https://github.com/Syank/AirplaneDocGenerator/wiki/P%C3%A1gina-de-gerenciamento-do-projeto), a seguinte janela será apresentada

<p align="center">
    <img src="https://github.com/Syank/AirplaneDocGenerator/blob/documentation/doc/wikiImages/codelistprojeto.png" width="800"/>
</p>

As codelists guardam toda a informação sobre o projeto e suas variações de manuais que ele pode gerar, nela, com exceção das colunas ***Nº Subseção*** e ***Subseção***, todos os outros campos são obrigatórios

À direita da tabela está um campo de busca de linhas, onde você pode escolher o critério de filtro para pesquisar linhas

Logo abaixo estão alguns botões de administração da codelist. O botão de exportar irá salvar uma copia da codelist do tipo ***.xlsx*** em seu computador, no local escolhido. O botão de importar permite substituir a codelist atual por uma nova, importada de um arquivo ***.xlsx*** válido. Você pode consultar o formato válido de uma codelist [aqui](https://github.com/Syank/AirplaneDocGenerator/wiki/Erros-e-problemas-que-podem-surgir-durante-a-utiliza%C3%A7%C3%A3o-do-sistema#formato-correto-da-codelist)

O botão de criar nova linha irá exibir a janela abaixo, onde você deve preencher todos os campos obrigatórios (já mencionados) e selecionar um arquivo para associar com a linha

<p align="center">
    <img src="https://github.com/Syank/AirplaneDocGenerator/blob/documentation/doc/wikiImages/novalinha.png" width="800"/>
</p>

<h1></h1>

As linhas possuem funcionalidades próprias, você pode editá-la ou associar arquivos a elas

Toda linha deve possuir um arquivo associado, quando o ícone de arquivo estiver vermelho, isso significa que não existe um arquivo associado à ela. Para resolver essa situação, você deverá clicar no ícone, onde uma janela de seleção de arquivos irá permitir escolher um arquivo ***.pdf*** em seu computador para associar com a linha

<p align="center">
    <img src="https://github.com/Syank/AirplaneDocGenerator/blob/documentation/doc/wikiImages/linha.png" width="800"/>
</p>

Após a associação, o ícone de arquivo da linha em questão deverá ficar verde, indicando que a linha agora possuí um arquivo

<p align="center">
    <img src="https://github.com/Syank/AirplaneDocGenerator/blob/documentation/doc/wikiImages/linhacomarquivo.png" width="800"/>
</p>

As informações da linha também podem ser editadas. Caso uma coluna da linha não seja preenchida, será mantido o seu valor original, isso com exceção das colunas não obrigatórias já mencionadas, ***Nº Subseção*** e ***Subseção***, que, caso não tenham seus valores preenchidos, confirmar a atualização das informações da linha fará com que sejam atribuído a elas valores vazios

<p align="center">
    <img src="https://github.com/Syank/AirplaneDocGenerator/blob/documentation/doc/wikiImages/editandolinha.png" width="800"/>
</p>

Valendo ressaltar algumas informações importantes: 
- A coluna ***Remarks*** da linha possuí um padrão bem estabelecido para declarar o seu valor, na imagem acima é possível ver que existem dois remarks associados com a linha, ***-50 (Mars), -60(Satrun)***, sendo separados pela vírgula. Para declarar um remark, deve-se escrever neste padrão: **-XX (APELIDO)**, separando vários remarks por vírgula, onde X são números e APELIDO deve ser o apelido do remark.

- Desta forma, ao declarar um novo remark, o sistema automaticamente irá identificá-lo e criar sua visualização na lista de variações na [página de administração](https://github.com/Syank/AirplaneDocGenerator/wiki/P%C3%A1gina-de-gerenciamento-do-projeto) do projeto

### Revisão
Revisões são feitas a partir da janela da codelist, mas para facilitar a organização, separamos em outro tópico que você pode consultar [aqui](https://github.com/Syank/AirplaneDocGenerator/wiki/Criando-revis%C3%B5es)
