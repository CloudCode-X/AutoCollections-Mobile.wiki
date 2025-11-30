## A seguir, temos a explicação de todo o código e desenvolvimento da tela inicial do aplicativo, divido em blocos de código para otimizar a explicação.
---

# Importações

<img width="617" height="123" alt="image" src="https://github.com/user-attachments/assets/4df42619-1cdb-4aa4-a18a-9a4ea50cece2" />

### Função:

A primeira linha desativa avisos do Flutter sobre nomes de arquivos e dependências. E logo abaixo importa os arquivos 'Material Design' para componentes visuais do Flutter, 'Google Fonts' permitindo usar fontes personalizadas, e a página 'CatalogoScreen' que é necessária para navegação. Em resumo, permite usar widgets, textos estilizados e a navegação para a próxima tela.

---

# Declaração da Classe da Tela Inicial

<img width="442" height="77" alt="image" src="https://github.com/user-attachments/assets/b41febc3-2ac3-4d6e-8487-ab730bb8b790" />

### Função:

Esse trecho do código cria uma tela inicial como um 'StatelessWidget', já que ela não precisa mudar dinamicamente. No geral, define a primeira tela vista pelo usuário ao abrir o aplicativo.

---

# Estrutura Principal da Tela (Scaffold)

<img width="385" height="107" alt="image" src="https://github.com/user-attachments/assets/fcc532b2-166f-4752-8cac-5b7cc68acf46" />

### Função:

O 'Scaffold' presente no código, fornece a estrutura básica da tela, O 'body' recebe um Container, que será o fundo da tela. Dessa forma, criando a base onde todos os outros componentes serão montados.

---

# Fundo com Gradiente Radial

<img width="403" height="261" alt="image" src="https://github.com/user-attachments/assets/dd5db946-4314-4fd2-8565-b2ca50546ab5" />

### Função:

Cria um 'gradiente radial' com duas cores específicas da identidade AutoCollections, gerando o fundo visual característico da tela inicial.

---

# 📌 SafeArea + Center

<img width="182" height="47" alt="image" src="https://github.com/user-attachments/assets/1bcce587-334e-4310-8a69-fffcb2be3e8a" />

### Função:

O `SafeArea`: evita que conteúdo fique atrás da barra superior ou inferior do celular, já o `Center` centraliza todos os elementos da tela. Ambos mantém o conteúdo bem posicionado e protegido visualmente.

# Rolagem com SingleChildScrollView

<img width="438" height="52" alt="image" src="https://github.com/user-attachments/assets/b02cac38-9cfc-4880-8e8b-011b099c6b32" />

### **Função:
Esse trecho permite a rolagem da tela. O `BouncingScrollPhysics` dá aqueleum efeito de “puxar e voltar”. Evita quebra de layout em telas menores e melhora a experiência visual.

---

# Padding Geral + Coluna Principal

<img width="642" height="147" alt="image" src="https://github.com/user-attachments/assets/ce1e19a5-76fe-4a75-a946-b1f2aa0d78c9" />

### Função:

Adiciona espaçamento ao redor do conteúdo, coloca todos os widgets principais verticalmente. De modo geral, organiza todos os elementos da interface de forma limpa e centralizada.

---

# Logomarca da AutoCollections

<img width="337" height="200" alt="image" src="https://github.com/user-attachments/assets/ad9b8159-b1fc-4625-ad73-77650438b11f" />

### Função:

Exibe a logomarca com tamanho fixo e apresenta a identidade visual da marca assim que o aplicativo é aberto.

---

# Texto do Título:

<img width="372" height="237" alt="image" src="https://github.com/user-attachments/assets/a4bf1c78-ffc7-4670-9229-e88a27efe2b0" />

### Função:

Exibe o nome da empresa com fonte personalizada e reforça a identidade visual, dando destaque ao nome da marca.

---

# Texto do Slogan

<img width="448" height="237" alt="image" src="https://github.com/user-attachments/assets/f6ae6a96-4c6a-4def-ba2d-930a2be28cde" />

### Função: 

Mostra o slogan com estilo diferenciado e mais leve. Além de complementar a parte visual da tela com uma frase marcante da marca.

---

# Botão de iniciar

<img width="492" height="707" alt="image" src="https://github.com/user-attachments/assets/6fcd3290-b28c-4b8e-9656-69904c860d9f" />

### Função:

Cria o botão principal da tela, define design (cores, bordas, tamanho), e ao ser clicado, leva o usuário para a tela de catálogo. Sendo o elemento que permite o usuário começar a explorar o conteúdo do aplicativo.

# Organização com SizedBox

Ao longo do código, vários `SizedBox` foram usados:

<img width="276" height="23" alt="image" src="https://github.com/user-attachments/assets/04939b29-1628-42ca-909c-a1b8dbe8ae5f" />
<img width="277" height="20" alt="image" src="https://github.com/user-attachments/assets/820b1543-64e4-4406-9712-dff330d71fbb" />

### Função:

Eles criam espaçamentos verticais entre os elementos, melhorando o layout, tornando a visualização mais limpa, leve e organizada.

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

