# Desenvolvimento da tela de descrição de material/categoria

A seguir, temos a explicação de todo o código da tela que exibe a descrição de um material ou categoria e a lista de produtos associados a esse material/categoria.

---

# Bloco 1 – Estrutura dos cards de produtos (`ProdutoCardDescricao`)

```dart
class ProdutoCardDescricao extends StatefulWidget {
  final double width;
  final double height;
  final double whiteCardWidth;
  final double whiteCardHeight;
  final Produto produto;

  const ProdutoCardDescricao({
    super.key,
    required this.width,
    required this.height,
    required this.whiteCardWidth,
    required this.whiteCardHeight,
    required this.produto,
  });

  @override
  State<ProdutoCardDescricao> createState() => _ProdutoCardDescricaoState();
}
```

função: Este bloco define o widget responsável por exibir cada produto como card interativo. Ele recebe dimensões calculadas e o objeto `Produto`. Cada card reage à interação do mouse, com efeito de hover, e ao ser clicado navega para a página de descrição detalhada do produto (`ProdutoDescPag`).

---

# Bloco 2 – Hover e construção do card animado

```dart
class _ProdutoCardDescricaoState extends State<ProdutoCardDescricao> {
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
              builder: (_) => ProdutoDescPag(produto: widget.produto),
            ),
          );
        },
        child: AnimatedContainer(
          duration: const Duration(milliseconds: 150),
          width: widget.width,
          height: widget.height,
          padding: const EdgeInsets.all(8),
          decoration: BoxDecoration(
            color: isHovered ? const Color(0xFFb53a2c) : const Color(0xFF9b2b1f),
            borderRadius: BorderRadius.circular(14),
            boxShadow: const [
              BoxShadow(
                color: Colors.black26,
                blurRadius: 6,
                offset: Offset(-2, 4),
              ),
            ],
          ),
          child: Column(
            children: [
              Container(
                width: widget.whiteCardWidth,
                height: widget.whiteCardHeight,
                decoration: BoxDecoration(
                  color: Colors.white,
                  borderRadius: BorderRadius.circular(12),
                ),
                padding: const EdgeInsets.all(6),
                child: Image.asset(
                  widget.produto.imagem,
                  fit: BoxFit.contain,
                ),
              ),
              const SizedBox(height: 6),
              Text(
                widget.produto.nome,
                textAlign: TextAlign.center,
                style: TextStyle(
                  color: Colors.white,
                  fontSize: widget.height * 0.065,
                  fontWeight: FontWeight.bold,
                ),
                maxLines: 2,
                overflow: TextOverflow.ellipsis,
              ),
              const Spacer(),
            ],
          ),
        ),
      ),
    );
  }
}
```

função: Este bloco monta visualmente o card de cada produto, aplicando efeitos de hover e tornando-o clicável. A imagem do produto aparece centralizada em um container branco, seguida do nome do produto. A animação suave e a sombra criam destaque visual ao passar o mouse.

---

# Bloco 3 – Tela de descrição (`DescricaoScreen`)

```dart
class DescricaoScreen extends StatelessWidget {
  final String titulo;
  final String descricao;
  final List<Produto> produtos;
  final String? imagem;

  const DescricaoScreen({
    super.key,
    required this.titulo,
    required this.descricao,
    required this.produtos,
    this.imagem,
  });

  @override
  Widget build(BuildContext context) {
    const cardWidth = 120.0;
    const cardHeight = 150.0;
    const whiteCardWidth = cardWidth * 0.85;
    const whiteCardHeight = cardHeight * 0.48;

    return Scaffold(
      appBar: const AppNavigationBar(noSelection: true),
      backgroundColor: const Color(0xFFFFF7E8),
      body: SingleChildScrollView(
        padding: const EdgeInsets.symmetric(horizontal: 12, vertical: 24),
        child: Column(
          crossAxisAlignment: CrossAxisAlignment.center,
          children: [
            if (imagem != null) ...[
              Center(
                child: Image.asset(
                  imagem!,
                  height: 130,
                  fit: BoxFit.contain,
                ),
              ),
              const SizedBox(height: 18),
            ],
            Center(
              child: Text(
                titulo,
                textAlign: TextAlign.center,
                style: const TextStyle(
                  fontSize: 30,
                  fontWeight: FontWeight.w900,
                  color: Color(0xFF513020),
                ),
              ),
            ),
            const SizedBox(height: 18),
            Center(
              child: ConstrainedBox(
                constraints: const BoxConstraints(maxWidth: 500),
                child: Card(
                  color: Colors.white,
                  elevation: 4,
                  shape: RoundedRectangleBorder(
                    borderRadius: BorderRadius.circular(14),
                  ),
                  child: Padding(
                    padding: const EdgeInsets.symmetric(horizontal: 18, vertical: 22),
                    child: Text(
                      descricao,
                      textAlign: TextAlign.center,
                      style: const TextStyle(
                        fontSize: 17,
                        height: 1.5,
                        color: Color(0xFF513020),
                      ),
                    ),
                  ),
                ),
              ),
            ),
            const SizedBox(height: 28),
            const Text(
              'Produtos',
              textAlign: TextAlign.center,
              style: TextStyle(
                fontSize: 22,
                fontWeight: FontWeight.w700,
                color: Color(0xFF513020),
              ),
            ),
            const SizedBox(height: 20),
            produtos.isNotEmpty
                ? Center(
                    child: Wrap(
                      alignment: WrapAlignment.center,
                      spacing: 14,
                      runSpacing: 14,
                      children: produtos
                          .map(
                            (p) => ProdutoCardDescricao(
                              width: cardWidth,
                              height: cardHeight,
                              whiteCardWidth: whiteCardWidth,
                              whiteCardHeight: whiteCardHeight,
                              produto: p,
                            ),
                          )
                          .toList(),
                    ),
                  )
                : const Center(
                    child: Text(
                      'Nenhum produto associado.',
                      style: TextStyle(color: Colors.black54),
                    ),
                  ),
            const SizedBox(height: 24),
          ],
        ),
      ),
    );
  }
}
```

função: Este bloco monta a tela de descrição de material ou categoria. O título e a descrição aparecem centralizados, com um card branco para o texto explicativo. Abaixo, os produtos associados são listados usando `ProdutoCardDescricao`. Caso não haja produtos, uma mensagem informativa é exibida. A tela é responsiva e organizada para facilitar a leitura e a navegação.

---

# Resumo Geral da Tela

* Mostra o título e a descrição de um material ou categoria.
* Exibe uma imagem opcional do material/categoria.
* Lista os produtos associados em cards interativos com efeito de hover.
* Cada card leva à página de descrição detalhada do produto (`ProdutoDescPag`).
* Layout responsivo, organizado e com espaçamento consistente.
* Os produtos exibidos vêm de um JSON, integrando a interface com a fonte de dados.
