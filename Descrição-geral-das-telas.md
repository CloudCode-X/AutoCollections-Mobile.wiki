# Descrição geral das telas

A seguir, temos uma descrição geral de cada tela, contendo funcionalidade, navegação e elementos visuais, além de uma foto da tela, todas telas fiéis ao protótipo.

<img width="776" height="1600" alt="image" src="https://github.com/user-attachments/assets/1e67353c-6d06-4406-91d0-0788b99f1a55" />

# Tela Inicial

A tela inicial apresenta uma interface limpa com a cor de fundo seguindo a paleta de cores da marca, a logo, nome e slogan da marca, além de um botão "iniciar" que redireciona para a tela de catálogo, iniciando a sessão e saindo da tela de abertura do aplicativo.

---

<img width="781" height="1600" alt="image" src="https://github.com/user-attachments/assets/dcb943b8-85a6-4c50-b965-7d8520e1ae9d" />


# Tela de Catálogo de Produtos

Essa tela lista todos os produtos disponíveis carregados a partir do arquivo JSON de produtos.
Visualmente, utiliza um GridView para mostrar os produtos em cards, contendo imagem (Image.asset), nome (Text), preço (Text) em cada card, sendo cada um clicável para levar o usuário à tela de descrição do produto. Contém ainda uma barra de navegação superior que redireciona para as telas de marcas, categorias ou materiais, barra de navegação presente nessas 4 telas.

---

<img width="782" height="1600" alt="image" src="https://github.com/user-attachments/assets/94ee74fe-492a-42ff-bb41-0f5a9b0c4601" />


# Tela de Descrição do Produto

Exibe todas as informações de um produto selecionado e apresenta a imagem do produto em destaque, nome, descrição, preço, avaliação com estrelas (RatingBar) e sessão de comentários feitos por outros clientes. O usuário pode retornar ao catálogo ou outra tela presente através da barra de navegação superior.

---

<img width="778" height="1600" alt="image" src="https://github.com/user-attachments/assets/7924c9b8-c3bd-4adb-801e-007d249f30e3" />


# Tela de Marcas

Lista todas as marcas disponíveis na qual a loja trabalha, carregadas do JSON de marcas. Visualmente, cada marca é exibida com sua logo e nome, e ao clicar em uma marca, o usuário é levado a uma tela de descrição da respectiva marca.

---

<img width="778" height="1600" alt="image" src="https://github.com/user-attachments/assets/7924c9b8-c3bd-4adb-801e-007d249f30e3" />


# Tela de Descrição das Marcas
 
<img width="781" height="1600" alt="image" src="https://github.com/user-attachments/assets/98be1bc6-031b-4c05-9675-b7b6428856d3" />

A tela acima é redirecionada ao clicar em alguma marca da tela de marcas, e mostra informações como nome, logo, descrição e produtos associados a wessa marca, sendo navegável entre telas pela barra de navegação.

---

<img width="780" height="1600" alt="image" src="https://github.com/user-attachments/assets/b9b289d6-51f4-4b1c-83ba-501f154095a4" />

# Tela de Categorias

Mostra todas as categorias de produtos, carregadas do JSON de categorias. Visualmente, cada categoria é exibida em botões retangulares, com nome de cada categoria, e cada card é clicável para navegar para uma lista de produtos filtrados pela categoria.

---

<img width="784" height="1600" alt="image" src="https://github.com/user-attachments/assets/6c127060-0e00-4401-9dbe-6879b2365dd0" />


# Tela de Materiais

Apresenta os diferentes materiais de miniaturas (Metal, Plástico, Resina, Madeira, Impressão 3D).
Visualmente, cada material aparece com seu respectivo nome. Ao clicar em um material disponível, o usuário é levado a uma tela mostrando todos os produtos feitos daquele material, além do nome e descrição do material escolhido.

---

<img width="779" height="1600" alt="image" src="https://github.com/user-attachments/assets/3a1a4a1b-6efc-44a5-bb02-6fc97d5341b0" /> <img width="777" height="1600" alt="image" src="https://github.com/user-attachments/assets/7e0d8044-7ed9-4ffd-bf67-15a2afceafe4" />


# Tela de Descrição de Categoria / Material

Exibe informações detalhadas sobre uma categoria ou material selecionado, apresentando nome, descrição e lista de produtos relacionados ao tipo escolhido. Funcionalmente, permite que o usuário clique em qualquer produto listado para ir à tela de detalhes do produto. 

---
