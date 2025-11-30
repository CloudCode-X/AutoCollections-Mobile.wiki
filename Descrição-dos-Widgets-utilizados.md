#Descrição dos Widgets utilizados

A seguir, temos uma descrição de todos os principais widgets utilizados no projeto de aplicativo mobile, o objetivo é fornecer uma referência clara sobre a função de cada widget, em quais telas são aplicados e como contribuem para a construção da interface e da experiência do usuário.

---

# MaterialApp

Descrição: O `MaterialApp` é o widget raiz da aplicação Flutter, responsável por fornecer temas, navegação, rotas e configurações gerais do app. Ele envolve toda a aplicação, definindo a tela inicial (home) e permitindo o uso de componentes do Material Design. Presente na `main.dart`, engloba todo o app.

# Scaffold

Descrição: O `Scaffold` fornece a estrutura básica de cada tela, incluindo `AppBar`, `body`, `FloatingActionButton` e `Drawer`. Ele é usado em todas as telas principais do app: tela inicial, catálogo, marcas, categorias, materiais e detalhes, garantindo layout consistente.

# AppBar

Descrição: O `AppBar` é a barra superior de cada tela, exibindo título, ícones de navegação e ações. Presente em todas as telas principais, como inicio, catálogo, marcas, categorias, materiais e detalhes, oferecendo título e, às vezes, botões de ação.

# Text

Descrição: o `Text` exibe textos na tela, podendo receber estilização. É usado em todas as telas para nomes de produtos, descrições, preços, categorias, nomes de marcas, títulos de seções, avaliações e informações textuais visíveis ao usuário.

# Image / Image.asset

Descrição: O widget `Image` mostra imagens, o `Image.asset` carrega imagens dos assets, são usados para exibir fotos de miniaturas, logos de marcas e ícones visuais nas telas de produtos, marcas, categorias, materiais e detalhes de produtos.

# ListView

Descrição: `ListView` cria listas roláveis verticalmente. É usado nas telas de catálogo, marcas, categorias e materiais para exibir itens carregados dos arquivos JSON de forma dinâmica.

# ListTile

Descrição: `ListTile` representa um item de lista, podendo ter título, subtítulo, ícone ou imagem. Usado dentro de `ListView` para cada produto, categoria, marca ou material, mostrando imagem, nome e detalhes resumidos.

# Container

Descrição: Container organiza e estiliza elementos, podendo ter margens, `padding`, cor de fundo, bordas, tamanho e alinhamento. Usado para agrupar elementos visuais, criar cards de produtos, ajustar espaçamentos e organizar layouts em todas as telas.

# Padding

Descrição: `padding` adiciona espaço interno ao redor de outro widget. É usado em praticamente todas as telas para afastar textos, imagens e botões das bordas ou entre si, garantindo estética e legibilidade.

# Column

Descrição: `Column` organiza widgets verticalmente. É usado em telas de detalhes de produtos, materiais, categorias e marcas para alinhar títulos, descrições, imagens e botões.

# Row

Descrição: `Row` organiza widgets horizontalmente. É usado para avaliação com estrelas, preço ao lado de botão, ícones de ação, imagens de miniaturas lado a lado e informações em linha em detalhes de produto e cards de produtos.

# Icon

Descrição: `Icon` exibe ícones do Material Design. Usado em botões de navegação, estrelas de avaliação, filtros e ações, como voltar para tela anterior, abrir menu ou navegação de `Drawer`.

# ElevatedButton

Descrição: `ElevatedButton` é um botão com destaque visual e elevação. Usado para ações importantes como adicionar produto ao carrinho, confirmar escolhas ou navegar para outra tela.

# TextButton

Descrição: `TextButton` é um botão simples sem elevação. Usado para ações secundárias como ver mais detalhes, filtros e navegação leve entre telas.

# Form

Descrição: `Form` agrupa campos de entrada (`TextFormField`) e permite validação. Usado em telas de pesquisa, cadastro ou filtragem de produtos, garantindo que os dados sejam validados antes do envio.

# Expanded

Descrição: `Expanded` ocupa espaço disponível dentro de `Row` ou `Column`, distribuindo layout proporcionalmente. Usado em cards de produtos e detalhes de tela para ajustar tamanho de textos e imagens.

# Flexible

Descrição: `Flexible` funciona parecido com `Expanded`, permitindo ajuste proporcional de espaço. Usado em layouts de produtos e detalhes para equilibrar espaço entre imagem, texto e botões.

# Card

Descrição: Card é um container com elevação e bordas arredondadas, usado para destacar conteúdo. Presente nos cards de produtos, combinando imagem, nome, preço e avaliação.

# CircleAvatar

Descrição: `CircleAvatar` exibe uma imagem em círculo. Usado para logos de marcas e imagens circulares de destaque, como ícones de categorias ou miniaturas.

# SizedBox

Descrição: `SizedBox` adiciona espaço fixo ou define tamanho de widgets. Usado para espaçamento entre títulos, descrições, imagens ou entre elementos em cards e listas.

# Spacer

Descrição: `Spacer` adiciona espaço flexível em Row ou Column. Usado para separar elementos uniformemente, como preço à esquerda e botão à direita em cards.

# RatingBar / Star Rating

Descrição: Widget personalizado ou de pacote externo para exibir avaliação de produtos com estrelas. Presente nas listas de produtos e detalhes de produtos.

# GridView

Descrição: `GridView` cria uma grade rolável de widgets. Usado em telas de catálogo para exibir múltiplos produtos lado a lado em categorias e subcategorias.

# GridTile

Descrição: `GridTile` é usado dentro de `GridView` para cada item com cabeçalho, rodapé e corpo. Presente nos cards de produtos dentro da grade.

# ClipRRect

Descrição: `ClipRRect` recorta bordas de widgets, normalmente para arredondar imagens. Usado em imagens de produtos e logos de marcas para dar cantos arredondados.

# Hero

Descrição: `Hero` permite animação de transição entre telas, destacando um elemento visual. Usado em imagens de produtos entre listas e tela de detalhes.

# InkWell / GestureDetector

Descrição: Detectam toques do usuário. `InkWell` adiciona efeito `ripple`. Aplicados em cards de produtos, imagens e botões para navegação ou ações.

# Drawer

Descrição: `Drawer` é a gaveta lateral de navegação. Permite acesso a categorias, marcas ou outras telas a partir de qualquer página principal.

# BottomNavigationBar

Descrição: `BottomNavigationBar` exibe menu inferior com ícones para navegar entre seções do app. Usado na tela principal para alternar entre catálogo, favoritos e carrinho.

# SingleChildScrollView

Descrição: `SingleChildScrollView` permite rolagem vertical de uma única coluna de widgets. Usado em telas de detalhes de produtos e descrições longas para manter conteúdo acessível.

# FutureBuilder

Descrição: `FutureBuilder` constrói widgets com base em operação assíncrona. Usado para carregar dados de arquivos JSON nas telas de produtos, marcas, categorias e materiais.

# Resumo geral dos Widgets:

O aplicativo utiliza uma variedade de widgets para criar uma interface intuitiva e dinâmica. O MaterialApp serve como o widget raiz, configurando o tema e a navegação, enquanto o Scaffold estrutura as telas com a AppBar, Drawer e BottomNavigationBar. Widgets como ListView, GridView, ListTile e GridTile são usados para exibir listas e produtos de forma organizada, e Container, Padding, Column e Row ajudam no layout e organização dos elementos. A interação é facilitada por ElevatedButton, TextButton,  e TextFormField, enquanto Icon, CircleAvatar e Image são usados para exibir ícones, logotipos e imagens. O RatingBar exibe avaliações, e o FutureBuilder carrega dados de forma assíncrona. Widgets como SizedBox, Spacer, ClipRRect e Hero são aplicados para ajustes estéticos e transições de animação. Para a detecção de toques, são usados InkWell e GestureDetector, garantindo uma navegação fluida e interativa em todo o aplicativo.
