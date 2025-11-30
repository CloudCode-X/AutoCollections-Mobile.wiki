# Desenvolvimento da barra de navegação superior

A seguir temos a barra de navegação superior (`AppBar`) dividida em blocos de código, com o objetivo de facilitar a compreensão de cada trecho de código;

---

# Bloco 1 – Importações e declaração da classe

```
import 'package:flutter/material.dart';

class AppNavigationBar extends 

StatelessWidget implements 

PreferredSizeWidget {
```

função: Este bloco importa o pacote Flutter Material, essencial para criar widgets visuais. A classe `AppNavigationBar` é declarada como `StatelessWidget` e implementa `PreferredSizeWidget`, permitindo definir uma altura fixa para a barra e utilizá-la como app bar em diferentes telas.

---

# Bloco 2 – Propriedades e tamanho da barra

```dart
final bool noSelection;

const AppNavigationBar({
  super.key,
  this.noSelection = false,
});

@override
Size get preferredSize => const Size.fromHeight(90);
```

função: Define a propriedade `noSelection`, que controla se algum botão de navegação deve aparecer selecionado. O método `preferredSize` determina a altura da barra como 90 pixels, garantindo consistência visual em todas as telas.

---

# Bloco 3 – Função de navegação

```dart
void _pushNamedReplace(BuildContext context, String route) {
  if (ModalRoute.of(context)?.settings.name == route) return;
  Navigator.pushReplacementNamed(context, route);
}
```

função: Cria uma função privada que realiza a navegação entre telas do aplicativo. Ela evita recarregar a tela atual se o usuário clicar no botão correspondente, substituindo a rota apenas quando necessário.

---

# Bloco 4 – Construção visual e largura da tela

```dart
final current = ModalRoute.of(context)?.settings.name ?? '';
final largura = MediaQuery.of(context).size.width;
```

função: Obtém o nome da rota atual para identificar qual botão deve aparecer selecionado. Mede a largura da tela para ajustar dinamicamente tamanhos de fonte, espaçamentos e dimensões do logo, tornando a barra responsiva.

---

# Bloco 5 – Ajustes de responsividade

```dart
double fontSize;
if (largura < 360) {
  fontSize = 13.4;
} else if (largura < 390) {
  fontSize = 13.8;
} else if (largura < 500) {
  fontSize = 14.4;
} else {
  fontSize = 15.5;
}
```

função: Calcula o tamanho da fonte dos botões de navegação com base na largura da tela, garantindo legibilidade em dispositivos de diferentes tamanhos.

---

# Bloco 6 – Estilo dos botões

```dart
TextStyle navStyle(bool selected) => TextStyle(
      color: selected ? const Color(0xFFE1BC7B) : Colors.white,
      fontWeight: selected ? FontWeight.w700 : FontWeight.w600,
      fontSize: fontSize,
    );
```

função: Define o estilo dos botões. Botões selecionados recebem cor e peso diferentes, indicando visualmente qual tela está ativa, melhorando a experiência do usuário.

---

# Bloco 7 – Layout da barra e logo

```dart
return AppBar(
  backgroundColor: const Color(0xFF9B2B1F),
  elevation: 0,
  toolbarHeight: 90,
  automaticallyImplyLeading: false,
  centerTitle: true,
  title: Row(
    children: [
      Padding(
        padding: const EdgeInsets.only(right: 8),
        child: Image.asset(
          'assets/img/logoCliente.png',
          height: logoSize,
          width: logoSize,
          fit: BoxFit.contain,
        ),
      ),
      Expanded(
        child: Align(
          alignment: Alignment.center,
          child: ConstrainedBox(
            constraints: BoxConstraints(maxWidth: maxRowWidth),
            child: FittedBox(
              fit: BoxFit.scaleDown,
              child: Row(
                mainAxisAlignment: MainAxisAlignment.center,
                children: [
                  // Botões de navegação
                ],
              ),
            ),
          ),
        ),
      ),
    ],
  ),
);
```

função: Monta visualmente a barra. Inclui o fundo vermelho escuro, o logo do cliente à esquerda e os botões centralizados. `ConstrainedBox` e `FittedBox` ajustam o layout a diferentes larguras de tela, garantindo que a barra permaneça proporcional.

---

# Bloco 8 – Botões de navegação

```dart
Widget _navButton(
  String label,
  String route,
  String current,
  TextStyle Function(bool) style,
  BuildContext context,
  double paddingH,
) {
  return TextButton(
    style: ButtonStyle(
      padding: WidgetStateProperty.all(
        EdgeInsets.symmetric(horizontal: paddingH, vertical: 5),
      ),
      minimumSize: WidgetStateProperty.all(const Size(0, 0)),
      tapTargetSize: MaterialTapTargetSize.shrinkWrap,
    ),
    onPressed: () => _pushNamedReplace(context, route),
    child: Text(
      label,
      style: style(!noSelection && current == route),
    ),
  );
}
```

função: Define os botões individuais usados na barra de navegação. Cada botão recebe rótulo, rota e estilo dinâmico. O clique aciona a navegação, e o padding horizontal e vertical se ajusta conforme a tela, garantindo que todos os botões fiquem proporcionais e funcionais.

---

# Resumo geral da barra de navegação:

-  Altura fixa de 90 pixels.
-  Fundo vermelho escuro com logo do cliente à esquerda.
-  Botões de navegação centralizados: Catálogo, Marcas, Categorias e Materiais.
-  Botões destacam a tela ativa mudando cor e peso da fonte.
-  Layout responsivo, ajustando fontes, espaçamentos e tamanho do logo de acordo com a largura da tela.
-  Navegação evita recarregar a tela atual e substitui rotas para manter o histórico limpo.
