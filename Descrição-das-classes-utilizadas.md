# Descrição do desenvolvimento das Classes utilizadas

As classes são utilizadas para representar os dados carregados pelos serviços. Cada classe corresponde a um tipo de dado específico do aplicativo, como produtos, materiais, marcas e categorias. As classes são responsáveis por armazenar as informações de cada item e fornecer métodos de conversão de e para JSON, permitindo integração direta com os arquivos `assets/data/`. As classes utilizadas são: `Produto`, `Materiais`, `Marca` e `Categoria`.

---

# Classe Produto

```dart
class Produto {
  static int _nextId = 1;

  final int id;
  String nome;
  String descricao;
  String imagem;
  double preco;
  String escala;
  String categoria;
  String marca;
  String material;
  int qtdPecas;
  int avaliacao;
  int qtdEstoque;

  Produto({
    required this.nome,
    this.descricao = '',
    required this.imagem,
    this.preco = 0,
    this.avaliacao = 0,
    this.escala = '',
    this.material = '',
    this.marca = '',
    this.categoria = '',
    this.qtdPecas = 1,
    this.qtdEstoque = 0,
  }) : id = _nextId++;

  factory Produto.fromJson(Map<String, dynamic> json) {
    return Produto(
      nome: json['nome'],
      descricao: json['descricao'] ?? '',
      imagem: json['imagem'],
      preco: (json['preco'] ?? 0).toDouble(),
      avaliacao: json['avaliacao'] ?? 0,
      escala: json['escala'] ?? '',
      material: json['material'] ?? '',
      marca: json['marca'] ?? '',
      categoria: json['categoria'] ?? '',
      qtdPecas: json['qtdPecas'] ?? 1,
      qtdEstoque: json['qtdEstoque'] ?? 0,
    );
  }

  Map<String, dynamic> toJson() {
    return {
      'nome': nome,
      'descricao': descricao,
      'imagem': imagem,
      'preco': preco,
      'avaliacao': avaliacao,
      'escala': escala,
      'material': material,
      'marca': marca,
      'categoria': categoria,
      'qtdPecas': qtdPecas,
      'qtdEstoque': qtdEstoque,
    };
  }
}
```

função: A classe `Produto` representa cada produto do catálogo. Ela armazena informações como nome, descrição, imagem, preço, avaliação, material, marca, categoria, quantidade de peças e estoque. Possui métodos para criar um objeto a partir de JSON (`fromJson`) e converter de volta para JSON (`toJson`), permitindo integração direta com `ProdutoService`.

---

# Classe Materiais

```dart
class Materiais {
  final String nome;
  final String descricao;

  Materiais({
    required this.nome,
    required this.descricao,
  });

  factory Materiais.fromJson(Map<String, dynamic> json) {
    return Materiais(
      nome: json['nome'],
      descricao: json['descricao'],
    );
  }
}
```

função: A classe `Materiais` representa cada tipo de material usado nos produtos. Possui nome e descrição, e fornece o método `fromJson` para criar objetos a partir do JSON lido pelo `MaterialService`. É usada principalmente na tela de materiais e para filtrar produtos por material.

---

# Classe Marca

```dart
class Marca {
  final String nome;
  final String descricao;
  final String logoPath;

  Marca({
    required this.nome,
    required this.descricao,
    required this.logoPath,
  });

  factory Marca.fromJson(Map<String, dynamic> json) {
    return Marca(
      nome: json['nome'] ?? '',
      descricao: json['descricao'] ?? '',
      logoPath: json['logoPath'] ?? '',
    );
  }
}
```

função: A classe `Marca` representa cada marca cadastrada. Armazena nome, descrição e o caminho do logo da marca. O método `fromJson` permite criar instâncias a partir do JSON carregado pelo `MarcasService`, sendo utilizada na tela de marcas e em filtros.

---

# Classe Categoria

```dart
class Categoria {
  String nome;
  String descricao;
  List<int> produtoIds;

  Categoria({
    required this.nome,
    required this.descricao,
    required this.produtoIds,
  });

  factory Categoria.fromJson(Map<String, dynamic> json) {
    return Categoria(
      nome: json["nome"] ?? "",
      descricao: json["descricao"] ?? "",
      produtoIds:
          (json["produtoIds"] as List?)?.map((e) => e as int).toList() ?? [],
    );
  }

  Map<String, dynamic> toJson() {
    return {
      "nome": nome,
      "descricao": descricao,
      "produtoIds": produtoIds,
    };
  }
}
```

função: A classe `Categoria` representa cada categoria de produtos. Armazena nome, descrição e uma lista de IDs dos produtos que pertencem à categoria. Possui métodos para criar objetos a partir do JSON (`fromJson`) e converter para JSON (`toJson`), sendo utilizada nas telas de categorias e para filtrar produtos.

---

# Resumo geral das classes

Classes:

-  Produto: representa produtos, armazenando informações detalhadas e permitindo conversão de/para JSON.
-  Materiais: representa materiais, com nome e descrição.
-  Marca: representa marcas, com nome, descrição e caminho do logo.
-  Categoria: representa categorias, com nome, descrição e lista de produtos associados.

