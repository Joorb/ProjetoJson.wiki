# Experiência de Desenvolvimento

### Primeiro, tivemos que entender como funciona um arquivo .json e como ele armazena os dados. Depois disso, criamos um site que sorteia um filme usando os dados do .json. Para isso, criamos uma classe chamada Filmes, que guarda o título, o ano de lançamento, a descrição e a imagem do filme.

### Então, primeiramente, criamos o método fromJson e, depois, o toJson. O fromJson transforma os dados do .json em objetos da nossa classe Filmes. Já o toJson faz o contrário, ou seja, transforma o objeto de volta para o formato .json.

### Após a criação dos métodos, conseguimos carregar os filmes do arquivo .json, escolher um filme aleatório e mostrar suas informações para o usuário. Para carregar os dados do arquivo, usamos o rootBundle, que permite pegar o arquivo .json dentro do app, e o json.decode, que permite ao Flutter entender os dados do arquivo.

### Por fim, fizemos a interface de forma simples e clara para mostrar o filme sorteado, com o título, o ano, a descrição e a imagem. Quando o usuário clica para sortear, o filme é escolhido aleatoriamente, e as informações são exibidas na tela.