# Descrição do desenvolvimento dos Serviços de carregamento de dados

 O aplicativo AutoCollections utiliza serviços para carregar os dados de produtos, materiais, marcas e categorias diretamente de arquivos JSON localizados na pasta `assets/data/`. Cada serviço é responsável por ler o arquivo correspondente, interpretar o conteúdo JSON e retornar uma lista de objetos do tipo apropriado para ser usada nas telas do aplicativo. Sendo eles o `ProdutoService`, que carrega os produtos do arquivo `produtos.json`, o `MaterialService `que carrega os materiais do arquivo `materiais.json`, o `MarcasService` que carrega as marcas do arquivo `marcas.json`, e o `CategoriasService` que carrega as categorias do arquivo `categorias.json`. A seguir, temos a explicação do código e função de cada serviço.

---

# Serviço 1 – ProdutoService

```dart
class ProdutoService {
  Future<List<Produto>> carregarProdutos() async {
    final jsonString = await rootBundle.loadString('assets/data/produtos.json');
    final List lista = jsonDecode(jsonString);
    return lista.map((e) => Produto.fromJson(e)).toList();
  }
}
```

função: Este serviço é responsável por ler o arquivo `produtos.json` localizado em `assets/data/`, decodificar o JSON e converter cada item em um objeto do tipo `Produto`. A função `carregarProdutos()` retorna uma lista de produtos que pode ser utilizada pelas telas de catálogo, descrição ou filtragem por material/categoria.

---

# Serviço 2 – MaterialService

```dart
class MaterialService {
  Future<List<Materiais>> carregarMateriais() async {
    final String response =
        await rootBundle.loadString('assets/data/materiais.json');
    final List<dynamic> data = jsonDecode(response);
    return data.map((json) => Materiais.fromJson(json)).toList();
  }
}
```

função: Este serviço carrega os materiais disponíveis do arquivo `materiais.json`. A função `carregarMateriais()` lê o arquivo, converte o JSON em uma lista de objetos `Materiais` e retorna essa lista para uso na tela de materiais.

---

# Serviço 3 – MarcasService

```dart
class MarcasService {
  static Future<List<Marca>> carregarMarcas() async {
    final jsonString = await rootBundle.loadString('assets/data/marcas.json');
    final List lista = jsonDecode(jsonString);
    return lista.map((e) => Marca.fromJson(e)).toList();
  }
}
```

função: Este serviço lê o arquivo `marcas.json` e transforma os dados em uma lista de objetos `Marca`. A função `carregarMarcas()` é estática e retorna a lista pronta para ser exibida na tela de marcas.

---

# Serviço 4 – CategoriasService

```dart
class CategoriasService {
  static Future<List<Categoria>> carregarCategorias() async {
    final jsonString =
        await rootBundle.loadString('assets/data/categorias.json');
    final List list = jsonDecode(jsonString);
    return list.map((e) => Categoria.fromJson(e)).toList();
  }
}
```

função: Este serviço lê o arquivo `categorias.json` e converte cada item em um objeto `Categoria`. A função `carregarCategorias()` retorna uma lista de categorias que pode ser usada para exibição na tela de categorias.

# Resumo geral dos Serviços

Serviços:

- ProdutoService: carrega os produtos do arquivo produtos.json e os converte em objetos Produto.

- MaterialService: carrega os materiais do arquivo materiais.json e os converte em objetos Materiais.

- MarcasService: carrega as marcas do arquivo marcas.json e os converte em objetos Marca.

- CategoriasService: carrega as categorias do arquivo categorias.json e os converte em objetos
