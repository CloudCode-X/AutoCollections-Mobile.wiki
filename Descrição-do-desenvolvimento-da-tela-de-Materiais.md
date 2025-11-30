# Desenvolvimento da tela de Materiais

A seguir, apresentamos a explicação completa do código da tela de Materiais, dividida em blocos para facilitar a compreensão.

---

# Bloco 1 – Importações e estrutura principal da tela

```dart
// ignore_for_file: file_names

import 'package:application_autocollections/appBar.dart';
import 'package:application_autocollections/descricaoPag.dart';
import 'package:application_autocollections/materiais.dart';
import 'package:application_autocollections/materialService.dart';
import 'package:application_autocollections/produto.dart';
import 'package:application_autocollections/produtoService.dart';
import 'package:flutter/material.dart';

class MateriaisScreen extends StatefulWidget {
  const MateriaisScreen({super.key});
```

Função: Este bloco prepara a tela de Materiais para funcionar no aplicativo. Ele importa pacotes essenciais do Flutter, a app bar personalizada, a página de descrição de produtos, os modelos de dados `Materiais` e `Produto` e os serviços responsáveis por carregar seus dados a partir de arquivos JSON. A classe `MateriaisScreen` inicia a construção da tela, servindo como ponto de entrada para a interface de seleção de materiais.

---

# Bloco 2 – Inicialização e carregamento dos dados

```dart
  @override
  void initState() {
    super.initState();

    // Agora vindo do JSON como marcas/categorias
    futuroMateriais = MaterialService().carregarMateriais();
    futuroProdutos = ProdutoService().carregarProdutos();
  }
```

Função: Este bloco inicializa o estado da tela, criando **futuras** para os materiais e produtos. Cada futuro chama o serviço correspondente, que carrega os dados do JSON e converte em objetos utilizáveis no aplicativo. Isso permite que a interface seja construída dinamicamente assim que os dados forem carregados.

---

# Bloco 3 – Função de filtragem por material

```dart
  List<Produto> _filtrarPorMaterial(
    List<Produto> produtos,
    String material,
  ) {
    return produtos.where((p) => p.material == material).toList();
  }
```

Função: Esta função recebe a lista de produtos e um material específico, retornando apenas os produtos que correspondem a esse material. É usada para que, ao clicar em um card de material, a tela de descrição mostre somente os produtos filtrados.

---

# Bloco 4 – Scaffold, FutureBuilder e layout geral

```dart
  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: const AppNavigationBar(),
      backgroundColor: const Color(0xFFFFF7E8),
      body: FutureBuilder(
        future: Future.wait([futuroMateriais, futuroProdutos]),
        builder: (context, snapshot) {
          if (snapshot.connectionState == ConnectionState.waiting) {
            return const Center(
              child: CircularProgressIndicator(color: Color(0xFF513020)),
            );
          }

          if (!snapshot.hasData || snapshot.data![0].isEmpty) {
            return const Center(
              child: Text(
                "Nenhum material encontrado",
                style: TextStyle(
                  fontSize: 18,
                  color: Color(0xFF513020),
                ),
              ),
            );
          }

          final materiais = snapshot.data![0] as List<Materiais>;
          final produtos = snapshot.data![1] as List<Produto>;
```

Função: Este bloco cria a estrutura básica da tela de Materiais. O `Scaffold` oferece a estrutura visual com app bar personalizada e fundo claro. O `FutureBuilder` aguarda a conclusão das duas operações assíncronas (materiais e produtos). Enquanto os dados não chegam, exibe um indicador de carregamento. Quando os dados são carregados do **JSON**, a lista de materiais e produtos é armazenada para ser usada na construção da interface.

---

# Bloco 5 – Layout da lista de materiais

```dart
          return Padding(
            padding: const EdgeInsets.symmetric(horizontal: 20, vertical: 16),
            child: LayoutBuilder(builder: (context, constraints) {
              final maxCardWidth = constraints.maxWidth * 0.95;
              final cardWidth = maxCardWidth > 400 ? 400.0 : maxCardWidth;

              return ListView.builder(
                itemCount: materiais.length + 1,
                padding: const EdgeInsets.symmetric(vertical: 10),
                itemBuilder: (context, index) {
                  if (index == 0) {
                    return const Padding(
                      padding: EdgeInsets.symmetric(vertical: 6),
                      child: Text(
                        'Materiais',
                        textAlign: TextAlign.center,
                        style: TextStyle(
                          fontSize: 30,
                          fontWeight: FontWeight.w900,
                          color: Color(0xFF513020),
                        ),
                      ),
                    );
                  }

                  final m = materiais[index - 1];

                  return Padding(
                    padding: const EdgeInsets.symmetric(vertical: 10),
                    child: Center(
                      child: ConstrainedBox(
                        constraints:
                            BoxConstraints(maxWidth: cardWidth, minWidth: 240),
                        child: InkWell(
                          borderRadius: BorderRadius.circular(14),
                          onTap: () {
                            final produtosFiltrados =
                                _filtrarPorMaterial(produtos, m.nome);

                            Navigator.push(
                              context,
                              MaterialPageRoute(
                                builder: (_) => DescricaoScreen(
                                  titulo: m.nome,
                                  descricao: m.descricao,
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
                                  m.nome,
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
```

Função: Este bloco constrói a lista de materiais. Cada item da lista é exibido em um card centralizado, com largura adaptável ao tamanho da tela. Ao clicar em um card, os produtos correspondentes ao material selecionado são filtrados e enviados para a tela de descrição. O título “Materiais” aparece centralizado no topo, garantindo clareza e consistência visual.

---

# Resumo Geral da Tela

A tela de Materiais:

-  Possui barra de navegação superior.
-  Exibe o título “Materiais” centralizado.
-  Carrega os dados de materiais e produtos a partir de arquivos JSON.
-  Mostra cada material em um card clicável.
-  Ao selecionar um material, a tela de descrição mostra apenas os produtos filtrados por ele.
-  O layout é responsivo, ajustando o tamanho dos cards à largura da tela.
-  Foi construída para facilitar a navegação e a visualização dos produtos de acordo com seus materiais.

