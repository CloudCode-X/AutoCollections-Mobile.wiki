 # Desenvolvimento da tela inicial

A seguir, temos a explicação de todo o código e desenvolvimento da tela inicial do aplicativo, divido em blocos de código para otimizar a explicação.

---

# Bloco 1 – Importações, classe principal e estrutura inicial

```dart
// ignore_for_file: file_names, depend_on_referenced_packages
import 'package:flutter/material.dart';
import 'package:google_fonts/google_fonts.dart';

import 'catalogoPag.dart';

class HomeScreen extends StatelessWidget {
  const HomeScreen({super.key});
```

função: Este bloco prepara o arquivo para usar os recursos necessários da tela inicial. Ele importa o Material Design do Flutter, permitindo criar a interface gráfica; importa a biblioteca Google Fonts, que possibilita usar fontes personalizadas como Montserrat; e importa a página `CatalogoScreen`, que será acessada quando o usuário tocar no botão de entrada. A classe `HomeScreen` define a tela inicial como um `StatelessWidget`, já que ela não precisa alterar estado durante seu uso. Tudo aqui estabelece a base estrutural da tela que dá boas-vindas ao usuário e faz a ponte com a próxima tela do aplicativo.

---

# Bloco 2 – Scaffold, fundo com gradiente e área central com rolagem

```dart
  @override
  Widget build(BuildContext context) {
    return Scaffold(
      body: Container(
        width: double.infinity,
        height: double.infinity,
        decoration: const BoxDecoration(
          gradient: RadialGradient(
            center: Alignment.center,
            radius: 1.0,
            colors: [
              Color(0xFF9B2B1F),
              Color(0xFF2D1A10),
            ],
            stops: [0.0, 1.0],
          ),
        ),
        child: SafeArea(
          child: Center(
            child: SingleChildScrollView(
              physics: const BouncingScrollPhysics(),
              child: Padding(
                padding: const EdgeInsets.symmetric(
                    horizontal: 24.0, vertical: 40.0),
```

função: Este bloco monta toda a estrutura visual da tela inicial. O `Scaffold` serve como esqueleto básico da tela. Dentro dele, o Container cria o fundo usando um gradiente radial que mistura tons característicos da identidade da ``AutoCollections. O `SafeArea` garante que todo o conteúdo fique protegido de barras do sistema. O Center centraliza todo o layout verticalmente. O `SingleChildScrollView` permite que a tela deslize caso o dispositivo seja menor, e suas físicas de rolagem dão um efeito suave. O `Padding` aplica espaçamento ao redor de todo o conteúdo, mantendo o layout proporcional e agradável. Este bloco prepara a tela para exibir os elementos centrais: logo, textos e botão, estruturando o ambiente visual e garantindo adaptação a diferentes tamanhos de tela.

---

# Bloco 3 – Logo, textos e o botão de navegação

```dart
                child: Column(
                  mainAxisAlignment: MainAxisAlignment.center,
                  crossAxisAlignment: CrossAxisAlignment.center,
                  children: [
                    SizedBox(
                      width: 280,
                      height: 280,
                      child: Image.asset(
                        'assets/img/logoCliente.png',
                        fit: BoxFit.contain,
                      ),
                    ),
                    const SizedBox(height: 25),
                    Text(
                      'AutoCollections',
                      textAlign: TextAlign.center,
                      style: GoogleFonts.montserrat(
                        color: const Color(0xFFE1BC7B),
                        fontSize: 34,
                        fontWeight: FontWeight.w700,
                        letterSpacing: 0.8,
                      ),
                    ),
                    const SizedBox(height: 8),
                    Text(
                      'WHERE PASSION MEETS PRECISION',
                      textAlign: TextAlign.center,
                      style: GoogleFonts.montserrat(
                        color: const Color(0xFFE1BC7B),
                        fontSize: 15,
                        fontWeight: FontWeight.w400,
                        letterSpacing: 1.1,
                      ),
                    ),
                    const SizedBox(height: 70),
                    SizedBox(
                      width: 220,
                      height: 50,
                      child: ElevatedButton(
                        style: ElevatedButton.styleFrom(
                          backgroundColor: const Color(0xFFE1BC7B),
                          foregroundColor: const Color(0xFF513020),
                          shape: RoundedRectangleBorder(
                            borderRadius: BorderRadius.circular(12),
                          ),
                          elevation: 4,
                        ),
                        onPressed: () {
                          Navigator.push(
                            context,
                            MaterialPageRoute(
                              builder: (_) => const CatalogoScreen(),
                            ),
                          );
                        },
                        child: const Text(
                          'Entrar',
                          style: TextStyle(
                            fontSize: 20,
                            fontWeight: FontWeight.w600,
                            color: Color(0xFF513020),
                          ),
                        ),
                      ),
                    ),
                  ],
                ), 
```

função: Este bloco exibe todo o conteúdo principal da tela. A `Column` organiza os elementos verticalmente. A imagem da logomarca é carregada dos assets do app e exibida em um tamanho fixo para manter proporcionalidade. Os dois textos seguintes formam o nome da marca e o slogan, ambos estilizados com a fonte Montserrat da Google Fonts. Os `SizedBox` garantem espaçamentos bem distribuídos. O botão de entrada é construído com `ElevatedButton` e recebe uma estilização personalizada com cores e bordas arredondadas; ao ser pressionado, envia o usuário para a tela do catálogo usando navegação por `MaterialPageRoute`. Esse bloco é responsável por apresentar visualmente a identidade da marca e fornecer a ação principal da tela inicial: acessar o catálogo de produtos.

---

# Resumo Geral da Tela

A tela inicial:

-  Possui fundo com gradiente.
-  Mostra a logo, nome e slogan da AutoCollections.
-  Usa fontes personalizadas com Google Fonts.
-  Possui botão que leva ao catálogo.
- Foi construída com rolagem e alinhamento central.
-  Segue fielmente o protótipo visual da aplicação.

---

