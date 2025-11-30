# Desenvolvimento da tela de Marcas

A seguir, temos a explicação do código da tela de Marcas do aplicativo, divido em blocos de código para otimizar a explicação.

---

# Bloco 1 – Importações e estrutura principal da tela

```dart
// ignore_for_file: file_names

import 'package:flutter/material.dart';

import '../appBar.dart';
import '../descricaoPag.dart';
import '../marcaService.dart';
import '../marcas.dart';
import '../produto.dart';
import '../produtoService.dart';

class MarcasScreen extends StatefulWidget {
  const MarcasScreen({super.key});

  @override
  State<MarcasScreen> createState() => _MarcasScreenState();
}
```

função: Este bloco importa os pacotes necessários para a tela de Marcas, incluindo Flutter Material para interface, a app bar personalizada, a página de descrição de marca, o serviço de marcas e produtos e os modelos de dados correspondentes. A classe `MarcasScreen` define a tela que exibirá todas as marcas disponíveis e serve como ponto de entrada desta interface. É um `StatefulWidget` porque a tela depende de dados carregados de forma assíncrona e precisa reagir a atualizações de estado.

---

# Bloco 2 – Inicialização de dados e filtro de produtos

```dart
class _MarcasScreenState extends State<MarcasScreen> {
  late Future<List<Marca>> futuroMarcas;
  late Future<List<Produto>> futuroProdutos;

  @override
  void initState() {
    super.initState();
    futuroMarcas = MarcasService.carregarMarcas();
    futuroProdutos = ProdutoService().carregarProdutos();
  }

  List<Produto> _filtrarPorMarca(List<Produto> produtos, String marca) {
    return produtos.where((p) => p.marca == marca).toList();
  }
```

função: Este bloco inicializa os `futures` que carregam as listas de marcas e produtos de forma assíncrona quando a tela é criada. Também define uma função auxiliar `_filtrarPorMarca`, que recebe a lista completa de produtos e retorna apenas aqueles que pertencem à marca selecionada. Com isso, o app consegue filtrar produtos dinamicamente ao navegar para a página de descrição de cada marca.

---

# Bloco 3 – Scaffold, FutureBuilder e carregamento de dados

```dart
  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: const AppNavigationBar(),
      backgroundColor: const Color(0xFFFFF7E8),
      body: FutureBuilder(
        future: Future.wait([futuroMarcas, futuroProdutos]),
        builder: (context, snapshot) {
          if (snapshot.connectionState == ConnectionState.waiting) {
            return const Center(
              child: CircularProgressIndicator(color: Color(0xFF513020)),
            );
          }

          if (!snapshot.hasData || snapshot.data![0].isEmpty) {
            return const Center(
              child: Text(
                "Nenhuma marca encontrada",
                style: TextStyle(
                  fontSize: 18,
                  color: Color(0xFF513020),
                ),
              ),
            );
          }

          final marcas = snapshot.data![0] as List<Marca>;
          final produtos = snapshot.data![1] as List<Produto>;
```

função: Este bloco monta a estrutura básica da tela com um `Scaffold`, usando a app bar personalizada e fundo claro. O `FutureBuilder` aguarda simultaneamente o carregamento das listas de marcas e produtos com `Future.wait`. Enquanto os dados não chegam, exibe um indicador de carregamento. Se não houver marcas, mostra uma mensagem informativa. Quando os dados estão disponíveis, são armazenados nas variáveis `marcas` e `produtos` para serem exibidos na interface. Dessa forma, o App conecta a interface à fonte de dados de forma segura.

---

# Bloco 4 – Layout principal, título e imagem

```dart
          return LayoutBuilder(
            builder: (context, constraints) {
              final screenWidth = constraints.maxWidth;

              const crossAxisCount = 2;

              return SingleChildScrollView(
                child: Padding(
                  padding: const EdgeInsets.symmetric(vertical: 20),
                  child: Column(
                    children: [
                      const Text(
                        'Marcas',
                        style: TextStyle(
                          fontSize: 34,
                          fontWeight: FontWeight.w900,
                          color: Color(0xFF513020),
                        ),
                      ),
                      const SizedBox(height: 10),
                      Image.asset('assets/img/logoCliente.png', height: 150),
                      const SizedBox(height: 30),
```

função: Este bloco organiza visualmente a tela de marcas. Um `SingleChildScrollView` permite rolagem vertical, enquanto o `Padding` cria espaçamento ao redor do conteúdo. O título “Marcas” é exibido centralizado e abaixo dele aparece a logo do cliente, reforçando a identidade visual. A utilização do `LayoutBuilder` permite ajustar dinamicamente elementos com base na largura da tela, garantindo responsividade.

---

# Bloco 5 – Grid de marcas e botões de navegação

```dart
                      Padding(
                        padding: EdgeInsets.symmetric(
                          horizontal: screenWidth < 500 ? 12 : 24,
                        ),
                        child: GridView.builder(
                          shrinkWrap: true,
                          physics: const NeverScrollableScrollPhysics(),
                          gridDelegate:
                              const SliverGridDelegateWithFixedCrossAxisCount(
                            crossAxisCount: crossAxisCount,
                            crossAxisSpacing: 16,
                            mainAxisSpacing: 16,
                            childAspectRatio: 0.9,
                          ),
                          itemCount: marcas.length,
                          itemBuilder: (context, index) {
                            final m = marcas[index];

                            return Card(
                              elevation: 4,
                              shape: RoundedRectangleBorder(
                                borderRadius: BorderRadius.circular(20),
                              ),
                              child: Padding(
                                padding: const EdgeInsets.all(16),
                                child: Column(
                                  mainAxisAlignment:
                                      MainAxisAlignment.spaceBetween,
                                  children: [
                                    Expanded(
                                      child: Image.asset(
                                        m.logoPath,
                                        fit: BoxFit.contain,
                                      ),
                                    ),
                                    const SizedBox(height: 10),
                                    Text(
                                      m.nome,
                                      textAlign: TextAlign.center,
                                      style: const TextStyle(
                                        color: Color(0xFF513020),
                                        fontWeight: FontWeight.bold,
                                        fontSize: 17,
                                      ),
                                    ),
                                    SizedBox(
                                      width: double.infinity,
                                      child: ElevatedButton(
                                        style: ElevatedButton.styleFrom(
                                          backgroundColor:
                                              const Color(0xFFE1BC7B),
                                          foregroundColor:
                                              const Color(0xFF7A2E1B),
                                        ),
                                        onPressed: () {
                                          final prods = _filtrarPorMarca(
                                              produtos, m.nome);

                                          Navigator.push(
                                            context,
                                            MaterialPageRoute(
                                              builder: (_) => DescricaoScreen(
                                                titulo: m.nome,
                                                descricao: m.descricao,
                                                imagem: m.logoPath,
                                                produtos: prods,
                                              ),
                                            ),
                                          );
                                        },
                                        child: const Text(
                                          "Saber mais",
                                          overflow: TextOverflow.ellipsis,
                                        ),
                                      ),
                                    ),
                                  ],
                                ),
                              ),
                            );
                          },
                        ),
                      ),
```

função: Este bloco cria a grade de marcas usando `GridView.builder`. Cada marca é exibida em um Card arredondado com sombra, contendo o logo da marca, o nome e um botão “Saber mais”. O botão filtra os produtos correspondentes à marca selecionada e redireciona para a tela de descrição (`DescricaoScreen`), passando os dados necessários. O layout é responsivo, ajustando espaçamentos horizontais dependendo da largura da tela, garantindo boa visualização em diferentes dispositivos.

---

# Resumo Geral da Tela

A tela de marcas:

- Possui app bar personalizada.
-  Exibe o título “Marcas” centralizado e a logo do cliente.
-  Mostra as marcas em uma grade de duas colunas.
-  Cada card apresenta o logo, nome da marca e botão “Saber mais”.
-  O botão filtra os produtos da marca e abre a página de descrição correspondente.
-  O layout é responsivo e permite rolagem vertical.
-  Foi construída para facilitar a navegação e a visualização das marcas e seus produtos.
- Os produtos exibidos vêm através da leitura de um arquivo JSON, integrando a interface com a fonte de dados.

