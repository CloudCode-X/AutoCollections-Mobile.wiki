# Descrição geral dos arquivos JSON

Os arquivos JSON são a fonte principal de dados do aplicativo AutoCollections, eles armazenam informações sobre produtos, materiais, marcas e categorias, que são carregadas pelos serviços correspondentes (`ProdutoService`, `MaterialService`, `MarcasService`, `CategoriasService`) para serem exibidas nas telas do app. Cada JSON possui uma estrutura específica e serve para popular os objetos das classes correspondentes, permitindo que o app funcione sem depender de banco de dados externo.

---

# Arquivo produtos.json

```json
[
  {
    "nome": "Miniatura Lamborghini Revuelto Hybrid",
    "descricao": "Miniatura de Lamborghini Revuelto Hybrid, ano 2023, da série Special Edition, na escala 1:18. Feito em metal",
    "imagem": "assets/img/miniLamboHybrid.png",
    "preco": 439.9,
    "avaliacao": 5,
    "escala": "1:18",
    "categoria": "Edição limitada",
    "marca": "Lamborghini",
    "material": "Metal",
    "qtdPecas": 1,
    "qtdEstoque": 39
  },
  ...
]
```

Função: Contém todas as informações sobre os produtos disponíveis no app, incluindo nome, descrição, imagem, preço, avaliação, escala, categoria, marca, material, quantidade de peças e estoque. Este arquivo é lido pelo `ProdutoService` para gerar a lista de objetos `Produto` usados nas telas de catálogo, detalhes e filtragem.

---

# Arquivo materiais.json

```json
[
  {
    "nome": "Impressão 3D",
    "descricao": "A impressão 3D revolucionou o automodelismo moderno, permitindo a criação de modelos personalizados e exclusivos com altíssima precisão..."
  },
  {
    "nome": "Plástico",
    "descricao": "O plástico é o material mais versátil e acessível no automodelismo. Usado em kits de montagem e modelos prontos..."
  },
  ...
]
```

Função: Armazena os tipos de materiais usados nas miniaturas, com nome e descrição de cada material. É lido pelo `MaterialService` para popular a lista de objetos `Materiais`, que podem ser exibidos para filtro ou descrição de produtos.

---

# Arquivo marcas.json

```json
[
  {
    "nome": "Mercedes-Benz",
    "descricao": "Mercedes-Benz é uma marca alemã de automóveis de luxo, reconhecida por sua engenharia de alta performance e design sofisticado.",
    "logoPath": "assets/img/logoMercedes.png"
  },
  {
    "nome": "Porsche",
    "descricao": "Porsche é uma montadora alemã que une tradição e tecnologia para criar carros esportivos de alto desempenho e elegância.",
    "logoPath": "assets/img/logoPorsche.png"
  },
  ...
]
```

Função: Contém informações sobre as marcas de miniaturas, incluindo nome, descrição e caminho do logo. Este arquivo é carregado pelo `MarcasService` para exibir logos e informações de cada marca na tela de marcas e detalhes de produtos.

---

# Arquivo categorias.json

```json
[
  {
    "nome": "Montável",
    "descricao": "Essa categoria é voltada para quem gosta de participar ativamente da montagem do modelo...",
    "produtoIds": []
  },
  {
    "nome": "Pré-montado",
    "descricao": "Os modelos Pré-Montados são entregues prontos para exposição, sem necessidade de montagem pelo comprador...",
    "produtoIds": []
  },
  ...
]
```

Função: Define as categorias de miniaturas, com nome, descrição e lista de IDs de produtos pertencentes à categoria. Lido pelo `CategoriasService`, este JSON permite organizar os produtos por tipo, como Montável, Pré-montado, Edição limitada ou Personalizáveis.

---

# Resumo geral dos arquivos JSON

-  produtos.json: contém os produtos e suas propriedades detalhadas.
-  materiais.json: lista os materiais usados nas miniaturas.
-  marcas.json: fornece informações sobre as marcas e seus logos.
-  categorias.json: define categorias de produtos e permite agrupamento por tipo.

Esses arquivos são conectados aos serviços do app, que transformam os dados em objetos das classes correspondentes (`Produto`, `Materiais`, `Marca`, `Categoria`). Dessa forma, o aplicativo consegue exibir, filtrar e organizar todas as informações de forma dinâmica sem depender de um banco de dados externo.
