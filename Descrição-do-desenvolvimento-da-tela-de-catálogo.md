# Desenvolvimento da tela de Catálogo

A seguir, temos a explicação de todo o código e desenvolvimento da tela de Catálogo do aplicativo, divido em blocos de código para otimizar a explicação.

---

# Bloco 1 – Importações e estrutura principal da tela

```dart
// ignore_for_file: file_names

import 'package:application_autocollections/produtoDescPag.dart';
import 'package:flutter/material.dart';

import 'appBar.dart';
import 'produto.dart';
import 'produtoService.dart';

class CatalogoScreen extends StatelessWidget {
  const CatalogoScreen({super.key});
```

função: Este bloco prepara tudo o que a tela do catálogo precisa para funcionar dentro do aplicativo. Ele importa os pacotes essenciais, como o Flutter Material para a interface gráfica, a página de descrição de produto, o componente de barra de navegação personalizada da aplicação, o modelo de dados Produto e o serviço responsável por carregar os produtos. A classe `CatalogoScreen` inicia a construção da tela que mostrará a lista de produtos do catálogo, servindo como ponto de entrada dessa interface.

---

# Bloco 2 – Scaffold, FutureBuilder e layout geral

```dart
  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: const AppNavigationBar(),
      backgroundColor: const Color(0xfffff7e8),
      body: FutureBuilder<List<Produto>>(
        future: ProdutoService().carregarProdutos(),
        builder: (context, snapshot) {
          if (!snapshot.hasData) {
            return const Center(
              child: CircularProgressIndicator(color: Color(0xFF513020)),
            );
          }

          final produtos = snapshot.data!;
```

função: Este bloco monta toda a estrutura básica da tela de catálogo. O `Scaffold` oferece a estrutura visual da página, usando uma app bar personalizada e um fundo claro. O `FutureBuilder` aguarda a resposta assíncrona do serviço que carrega os produtos; enquanto os dados não chegam, exibe um indicador de carregamento. Quando a lista estiver pronta, armazena os produtos para montar a grade do catálogo. O aplicativo, neste trecho, basicamente conecta a interface à fonte de dados e prepara a tela para ser preenchida dinamicamente.

---

# Bloco 3 – Padding, LayoutBuilder, cálculo dos cards e GridView

```dart
          return Padding(
            padding: const EdgeInsets.symmetric(horizontal: 16, vertical: 16),
            child: LayoutBuilder(
              builder: (context, constraints) {
                final gridWidth = constraints.maxWidth;
                const crossAxisSpacing = 24.0;

                final cardWidth =
                    (gridWidth - crossAxisSpacing * 1.5) / 2 * 0.9;
                final cardHeight = cardWidth * 1.32;

                return ListView(
                  children: [
                    const Text(
                      'Catálogo',
                      textAlign: TextAlign.center,
                      style: TextStyle(
                        fontSize: 30,
                        fontWeight: FontWeight.w900,
                        color: Color(0xFF513020),
                      ),
                    ),
                    const SizedBox(height: 18),
                    GridView.builder(
                      shrinkWrap: true,
                      physics: const NeverScrollableScrollPhysics(),
                      itemCount: produtos.length,
                      gridDelegate: SliverGridDelegateWithFixedCrossAxisCount(
                        crossAxisCount: 2,
                        crossAxisSpacing: crossAxisSpacing,
                        mainAxisSpacing: crossAxisSpacing,
                        childAspectRatio: cardWidth / cardHeight,
                      ),
                      itemBuilder: (context, index) {
                        final item = produtos[index];
                        final whiteCardWidth = cardWidth * 0.85;
                        final whiteCardHeight = cardHeight * 0.48;

                        return Center(
                          child: _HoverableCard(
                            width: cardWidth,
                            height: cardHeight,
                            whiteCardWidth: whiteCardWidth,
                            whiteCardHeight: whiteCardHeight,
                            produto: item,
                          ),
                        );
                      },
                    ),
                  ],
                );
              },
            ),
          );
```

função: Este bloco monta a área principal da tela, aplicando um espaçamento uniforme com `Padding` e usando o `LayoutBuilder` para calcular dinamicamente os tamanhos dos cards baseado na largura disponível na tela. O texto “Catálogo” funciona como título da página. Em seguida, o `GridView.builder` cria uma grade de produtos com duas colunas, mantendo espaçamentos constantes e uma proporção visual definida pelos cálculos de largura e altura. O `itemBuilder` gera cada card individual, enviando ao widget `_HoverableCard` as dimensões calculadas e os dados do produto. Com isso, o aplicativo apresenta os produtos em uma grade responsiva, adaptável a diferentes tamanhos de tela.

---

# Bloco 4 – Estrutura do card interativo (_HoverableCard)

```dart
class _HoverableCard extends StatefulWidget {
  final double width;
  final double height;
  final double whiteCardWidth;
  final double whiteCardHeight;
  final Produto produto;

  const _HoverableCard({
    required this.width,
    required this.height,
    required this.whiteCardWidth,
    required this.whiteCardHeight,
    required this.produto,
  });

  @override
  State<_HoverableCard> createState() => _HoverableCardState();
}
```

função: Define o widget responsável por exibir cada card do catálogo. Ele recebe dimensões calculadas e o produto correspondente. Como o card precisa reagir à interação do mouse (efeito `hover`), é declarado como `StatefulWidget`. A função deste bloco no aplicativo é encapsular toda a lógica visual e interativa de cada item da grade.

---

# Bloco 5 – Hover e construção do card animado

```dart
class _HoverableCardState extends State<_HoverableCard> {
  bool isHovered = false;

  @override
  Widget build(BuildContext context) {
    return MouseRegion(
      cursor: SystemMouseCursors.click,
      onEnter: (_) => setState(() => isHovered = true),
      onExit: (_) => setState(() => isHovered = false),
      child: GestureDetector(
        onTap: () {
          Navigator.push(
            context,
            MaterialPageRoute(
              builder: (context) => ProdutoDescPag(produto: widget.produto),
            ),
          );
        },
        child: AnimatedContainer(
          duration: const Duration(milliseconds: 150),
          width: widget.width,
          height: widget.height,
          padding: const EdgeInsets.all(8),
          decoration: BoxDecoration(
            color:
                isHovered ? const Color(0xFFb53a2c) : const Color(0xFF9b2b1f),
            borderRadius: BorderRadius.circular(14),
            boxShadow: [
              BoxShadow(
                color: Colors.black26,
                blurRadius: isHovered ? 8 : 6,
                offset: const Offset(-2, 4),
              ),
            ],
          ),
          child: Column(
            children: [
              Container(
                margin: EdgeInsets.symmetric(
                  horizontal: (widget.width - widget.whiteCardWidth) / 2,
                  vertical: (widget.width - widget.whiteCardWidth) / 2 * 0.5,
                ),
                width: widget.whiteCardWidth,
                height: widget.whiteCardHeight,
                decoration: BoxDecoration(
                  color: Colors.white,
                  borderRadius: BorderRadius.circular(12),
                ),
                padding: const EdgeInsets.all(6),
                child: Center(
                  child: Image.asset(
                    widget.produto.imagem,
                    fit: BoxFit.contain,
                    width: double.infinity,
                    height: double.infinity,
                  ),
                ),
              ),
              const SizedBox(height: 4),
              Text(
                widget.produto.nome,
                textAlign: TextAlign.center,
                overflow: TextOverflow.ellipsis,
                maxLines: 2,
                style: TextStyle(
                  color: Colors.white,
                  fontSize: widget.height * 0.05,
                  fontWeight: FontWeight.bold,
                  height: 1.1,
                ),
              ),
              const Spacer(),
              Text(
                'R\$ ${widget.produto.preco.toStringAsFixed(2)}',
                style: TextStyle(
                  color: Colors.white,
                  fontSize: widget.height * 0.06,
                  fontWeight: FontWeight.w600,
                ),
              ),
              const SizedBox(height: 6),
            ],
          ),
        ),
      ),
    );
  }
}
```

função: Este bloco trata a interação e a exibição visual do card. O `MouseRegion` detecta quando o cursor passa sobre o card, alterando o estado para criar um efeito de destaque. O `GestureDetector` torna o card clicável, redirecionando o usuário para a página de descrição do produto. O `AnimatedContainer` permite animações suaves ao mudar a cor e o tamanho da sombra durante o `hover`. Dentro dele, uma `Column` organiza a imagem do produto, o nome e o preço. A imagem fica dentro de um container branco centralizado, garantindo contraste. Assim, este bloco constrói um card responsivo, animado e totalmente funcional, que apresenta os produtos e permite acessar detalhes ao clicar.

---

# Resumo Geral da Tela

A tela de catálogo:

- Possui app bar personalizada.

- Exibe o título “Catálogo” centralizado.

- Mostra os produtos em uma grade de duas colunas.

- Cada card apresenta imagem, nome e preço do produto.

- Cards têm efeito de hover e são clicáveis para abrir a página de descrição.

- O layout é responsivo, ajustando o tamanho dos cards à largura da tela.

- Foi construída para facilitar a navegação e a visualização dos produtos.

- Os dados dos produtos exibidos vêm de através de um arquivo JSON, integrando a interface com a fonte de dados.