# Descrição da utilização do pubspec.yaml

O arquivo `pubspec.yaml` é a configuração principal do projeto Flutter, responsável por definir informações do aplicativo, dependências, versão, recursos e ativos utilizados. Ele integra o código do Flutter com os recursos externos e garante que pacotes necessários sejam incluídos.

No `pubspec.yaml` do projeto `application_autocollections`, temos:

# Identificação do projeto

```yaml
name: application_autocollections
description: "A new Flutter project."
publish_to: "none"
version: 1.0.0+1
environment:
  sdk: ^3.5.3
```

Função: O name define o nome do projeto e é usado pelo Flutter para identificar o aplicativo. A description fornece uma breve descrição do aplicativo. O publish_to indica que o projeto não será publicado no pub.dev, sendo útil para aplicativos privados. A version especifica a versão do aplicativo, que no caso é 1.0.0, e o número de build, que é +1. Por fim, a environment determina a versão mínima do Dart necessária para executar o projeto, que é ^3.5.3.

---

# Dependências

```yaml
dependencies:
  flutter:
    sdk: flutter
  cupertino_icons: ^1.0.8
  google_fonts: ^6.3.0
```

Função: O `flutter` indica o SDK principal usado para o desenvolvimento do aplicativo Flutter. O `cupertino_icons` é uma biblioteca que fornece ícones com estilo iOS. Já o `google_fonts` permite que o aplicativo utilize fontes disponíveis no Google Fonts.


```yaml
dev_dependencies:
  flutter_test:
    sdk: flutter
  flutter_lints: ^4.0.0
```

Função: O `flutter_test` oferece ferramentas e recursos para realizar testes unitários e testes de widgets no aplicativo. O `flutter_lints` fornece um conjunto de regras de lint que ajudam a manter boas práticas de codificação e consistência no projeto.


---

# Configuração do Flutter

```yaml
flutter:
  uses-material-design: true
  assets:
    - assets/data/marcas.json
    - assets/data/categorias.json
    - assets/data/materiais.json
    - assets/data/produtos.json
    - assets/img/logoCliente.png
    - assets/img/logoAudi.png
    ...
```

Função: A configuração `uses-material-design: true` permite que o aplicativo utilize ícones e componentes do Material Design. A seção `assets` lista os arquivos incluídos no app, como imagens e arquivos JSON, que podem ser carregados durante a execução. Por exemplo, arquivos de dados como `produtos.json` e `materiais.json` e imagens de produtos e marcas. Todos os arquivos declarados em `assets` podem ser acessados no app usando `rootBundle.loadString()` para arquivos de texto/JSON ou `Image.asset()` para imagens.

---

# Resumo geral do pubspec.yaml

-  Define nome, descrição, versão e ambiente do app.
-  Lista dependências necessárias (Flutter SDK, ícones, fontes).
-  Lista `dev_dependencies` para testes e linting.
-  Configura o Flutter para usar Material Design e inclui assets (dados e imagens) que serão usados nas telas e serviços do aplicativo.

