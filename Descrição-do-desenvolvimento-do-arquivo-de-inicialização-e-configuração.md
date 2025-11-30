# Descrição do main.dart – arquivo de Configuração e inicialização do aplicativo

A seguir, temos a explicação de todo o código do arquivo `main.dart`, que configura e inicializa o aplicativo AutoCollections, ele define o tema global e integra todas as telas do app e estabelece as rotas de navegação. A explicação está dividida em blocos para facilitar o entendimento de cada parte do código.

---

# Bloco 1 – Importações

```dart
// ignore_for_file: depend_on_referenced_packages

import 'package:application_autocollections/catalogoPag.dart';
import 'package:application_autocollections/categoriasPag.dart';
import 'package:application_autocollections/inicioPag.dart';
import 'package:application_autocollections/marcasPag.dart';
import 'package:application_autocollections/materiaisPag.dart';
import 'package:flutter/material.dart';
import 'package:google_fonts/google_fonts.dart';
```

função: Este bloco importa todos os pacotes necessários para o funcionamento do aplicativo. Ele traz as telas do aplicativo (catálogo, categorias, marcas, materiais e página inicial), o pacote principal do Flutter para a interface gráfica e o Google Fonts para personalização da tipografia. Este passo garante que todos os componentes e estilos estejam disponíveis para a construção do app.

---

# Bloco 2 – Função principal

```dart
void main() {
  runApp(const AutoCollectionsApp());
}
```

função: Este bloco inicia o aplicativo. A função `main()` é o ponto de entrada de qualquer app Flutter, e `runApp()` carrega o widget raiz, que neste caso é a classe `AutoCollectionsApp`. Com isso, toda a interface e a lógica do app são inicializadas.

---

# Bloco 3 – Classe principal do aplicativo

```dart
class AutoCollectionsApp extends StatelessWidget {
  const AutoCollectionsApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      title: 'AutoCollections',
      debugShowCheckedModeBanner: false,
      theme: ThemeData(
        useMaterial3: true,
        iconTheme: const IconThemeData(color: Color(0xFF9B2B1F)),
        textTheme: GoogleFonts.montserratTextTheme(
          ThemeData.light().textTheme,
        ),
      ),
      initialRoute: '/',
      routes: {
        '/': (context) => const HomeScreen(),
        '/catalog': (context) => const CatalogoScreen(),
        '/marcas': (context) => const MarcasScreen(),
        '/categorias': (context) => const CategoriasScreen(),
        '/materiais': (context) => const MateriaisScreen(),
      },
    );
  }
}
```

função: Este bloco define a classe principal do aplicativo, `AutoCollectionsApp`, que herda de `StatelessWidget`. Dentro do `build()`, é usado um `MaterialApp`, que configura a aparência e o comportamento geral do app. Ele define o título, remove o banner de debug, aplica o tema global usando `ThemeData` e `GoogleFonts`, e configura as rotas de navegação, ligando cada caminho a uma tela específica. A propriedade `initialRoute` garante que a primeira tela exibida seja a `HomeScreen`. Este bloco é responsável por centralizar toda a configuração e controle de navegação do aplicativo.

---

# Resumo Geral do arquivo main.dart

O `main.dart`:

-  Define o ponto de entrada do aplicativo com a função `main()`.
-  Importa todas as telas e pacotes necessários.
-  Configura o tema global e a tipografia com Google Fonts.
-  Remove o banner de debug.
-  Estabelece as rotas de navegação e a tela inicial do app.
-  Centraliza a configuração do Flutter e conecta todas as telas do aplicativo.
