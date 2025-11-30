# Desenvolvimento da tela de Categorias

A seguir, temos a explicação de todo o código e desenvolvimento da tela de Categorias, divido em blocos de código para otimizar a explicação.

---

# Bloco 1 – Importações e estrutura principal da tela

```dart
import 'package:flutter/material.dart';

import '../appBar.dart';
import '../categoriaService.dart';
import '../categorias.dart';
import '../descricaoPag.dart';
import '../produto.dart';
import '../produtoService.dart';

class CategoriasScreen extends StatefulWidget {
  const CategoriasScreen({super.key});

  @override
  State<CategoriasScreen> createState() => _CategoriasScreenState();
}
```

função: Este bloco prepara a tela de Categorias, importando todos os recursos necessários: componentes de interface do Flutter, a app bar personalizada, os serviços de carregamento de categorias e produtos, os modelos de dados `Categoria` e `Produto`, e a página de descrição detalhada. A classe `CategoriasScreen` inicia a construção da tela e é declarada como *StatefulWidget* porque precisa gerenciar o estado dos produtos carregados e filtrados dinamicamente.

---

# Bloco 2 – Carregamento de dados e filtragem

```dart
class _CategoriasScreenState extends State<CategoriasScreen> {
  List<Produto> _produtos = [];

  @override
  void initState() {
    super.initState();
    _carregarProdutos();
  }

  Future<void> _carregarProdutos() async {
    _produtos = await ProdutoService().carregarProdutos();
    setState(() {});
  }

  List<Produto> _filtrarPorCategoria(String categoria) {
    return _produtos.where((p) => p.categoria == categoria).toList();
  }
```

função: Este bloco cuida do carregamento e filtragem dos dados. `_carregarProdutos()` utiliza o serviço `ProdutoService` para ler os produtos de um arquivo JSON ou de uma fonte de dados remota e transformá-los em objetos `Produto`. `_filtrarPorCategoria` permite que a tela selecione apenas os produtos de uma determinada categoria quando o usuário clicar em um card. O `setState()` garante que a interface seja atualizada assim que os produtos forem carregados.

---

# Bloco 3 – Estrutura visual e FutureBuilder

```dart
  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: const AppNavigationBar(),
      backgroundColor: const Color(0xFFFFF7E8),
      body: FutureBuilder<List<Categoria>>(
        future: CategoriasService.carregarCategorias(),
        builder: (context, snapshot) {
          if (!snapshot.hasData || _produtos.isEmpty) {
            return const Center(
              child: CircularProgressIndicator(color: Color(0xFF513020)),
            );
          }

          final categorias = snapshot.data!;
```

função: Aqui a tela monta a estrutura visual principal usando um `Scaffold` com app bar personalizada. O `FutureBuilder` aguarda a resposta do `CategoriasService.carregarCategorias()`, que lê as categorias de dados JSON e transforma cada item em um objeto `Categoria`. Enquanto os dados não chegam, é exibido um indicador de carregamento. Assim, a tela conecta a interface com a fonte de dados dinâmica e assíncrona.

---

# Bloco 4 – Layout, ListView e cards de categorias

```dart
          return Padding(
            padding: const EdgeInsets.symmetric(horizontal: 20, vertical: 16),
            child: LayoutBuilder(builder: (context, constraints) {
              final maxCardWidth = constraints.maxWidth * 0.95;
              final cardWidth = maxCardWidth > 400 ? 400.0 : maxCardWidth;

              return ListView.builder(
                itemCount: categorias.length + 1,
                padding: const EdgeInsets.symmetric(vertical: 10),
                itemBuilder: (context, index) {
                  if (index == 0) {
                    return const Padding(
                      padding: EdgeInsets.symmetric(vertical: 6),
                      child: Text(
                        'Categorias',
                        textAlign: TextAlign.center,
                        style: TextStyle(
                          fontSize: 30,
                          fontWeight: FontWeight.w900,
                          color: Color(0xFF513020),
                        ),
                      ),
                    );
                  }

                  final c = categorias[index - 1];

                  return Padding(
                    padding: const EdgeInsets.symmetric(vertical: 10),
                    child: Center(
                      child: ConstrainedBox(
                        constraints: BoxConstraints(
                          maxWidth: cardWidth,
                          minWidth: 240,
                        ),
                        child: InkWell(
                          borderRadius: BorderRadius.circular(14),
                          onTap: () {
                            final produtosFiltrados =
                                _filtrarPorCategoria(c.nome);

                            Navigator.push(
                              context,
                              MaterialPageRoute(
                                builder: (_) => DescricaoScreen(
                                  titulo: c.nome,
                                  descricao: c.descricao,
                                  produtos: produtosFiltrados,
                                ),
                              ),
                            );
                          },
                          child: Card(
                            color: Colors.white,
                            elevation: 4,
                            shape: RoundedRectangleBorder(
                              borderRadius: BorderRadius.circular(14),
                            ),
                            child: SizedBox(
                              height: 110,
                              child: Center(
                                child: Text(
                                  c.nome,
                                  textAlign: TextAlign.center,
                                  style: const TextStyle(
                                    fontSize: 22,
                                    fontWeight: FontWeight.bold,
                                    color: Color(0xFF513020),
                                  ),
                                ),
                              ),
                            ),
                          ),
                        ),
                      ),
                    ),
                  );
                },
              );
            }),
          );
        },
      ),
    );
  }
}
```

função: Este bloco monta o layout principal da tela. Um `ListView.builder` cria dinamicamente a lista de categorias carregadas do JSON, com o título "Categorias" no topo. Cada card é clicável e redireciona para a `DescricaoScreen`, mostrando produtos filtrados pela categoria. `LayoutBuilder` e `ConstrainedBox` garantem que os cards sejam responsivos, mantendo tamanhos máximos e mínimos para diferentes telas. Cada card exibe o nome da categoria com fonte personalizada e cor consistente com o tema do app.

---

# Resumo Geral da Tela

A tela de Categorias:

-  Possui app bar personalizada.
-  Exibe o título “Categorias” centralizado no topo.
-  Carrega categorias e produtos dos dados JSON através de serviços.
-  Cada categoria é exibida em um card clicável.
-  Ao clicar, o usuário vai para a tela de descrição com produtos filtrados.
-  Layout responsivo, adaptando os cards a diferentes larguras de tela.
 - Foi construída para facilitar a navegação por categorias e a visualização dos produtos correspondentes.
