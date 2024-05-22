## Enunciado

Faça uma pesquisa sobre a técnica de toon/cel shading e escreva um resumo sobre como essa técnica funciona.

Além da descrição da técnica, inclua em seu resumo:

* As semelhanças e diferenças entre o toon/cel shading e o Gouraud shading e Phong shading.
* Inclua imagens que mostrem modelos 3D renderizados usando toon/cel shading.
* Inclua imagens que comparem o toon/cel shading com Gouraud/Phong shading.
***

# Toon/Cel shading

Toon/cel shading é um estilo de arte de renderização não fotorrealista projetado para fazer gráficos de computador 3D ou obras de arte parecerem tridimensionais, mas criando cores planas em cima de uma cor base, fazendo com que o objeto pareça tridimensional enquanto mantém o efeito 2D no resultado.

Uma das características mais marcantes do Cel shading é a presença de bordas escuras e nítidas ao redor dos objetos, que ajudam a delinear suas formas de maneira semelhante aos contornos em desenhos animados. Em vez de sombreamento suave e gradiente que é comum em renderizações 3D tradicionais, o Cel shading utiliza sombras planas e bem demarcadas, criando um efeito de contraste acentuado entre áreas iluminadas e sombreadas. As superfícies dos objetos em Cel shading geralmente apresentam cores uniformes e sem gradientes. A técnica de iluminação no Cel shading é simplificada, muitas vezes ignorando detalhes complexos de como a luz interage com a superfície dos objetos e focando mais em manter a consistência do estilo visual.

O Cel shading se originou em centros de mídia populares, como Coreia do Sul, Estados Unidos e Japão. Além das animações, os jogos eletrônicos também adotaram a técnica, para dar um aspecto de aventuras fantásticas dos quadrinhos (HQ) ou mangás e animes.

Para realizar um Cel shading existem três passos bem estabelecidos. Primeiramente, algoritmos são usados para detectar as bordas dos objetos 3D e desenhar linhas escuras ao longo dessas bordas. Em seguida, as cores são aplicadas às superfícies dos objetos de maneira uniforme e simplificada, sem gradientes complexos. Por fim, as sombras são geradas com base em um número limitado de tons, criando áreas bem definidas de sombra que contrastam fortemente com as áreas iluminadas.

![1LjWN7m](https://github.com/Leonardo-Biagiotti/Computacao-Visual/assets/83614505/48f95ecc-831c-431d-87a0-1e76ec44749a)

Modelo 3D renderizado (esquerda) e modelo com cel shading (direita).

![Celshading](https://github.com/Leonardo-Biagiotti/Computacao-Visual/assets/83614505/fa6d941b-44ec-4414-87c6-9691caad3041)

Modelo 3D renderizado (esquerda) e modelo com cel shading (direita).
***

## Gouraud shading e Phong shading

Gouraud shading é uma técnica de sombreamento utilizada para simular a variação de iluminação e criar uma aparência mais suave e realista em superfícies tridimensionais, oferecendo um bom compromisso entre qualidade visual e eficiência de processamento.

Phong shading é uma técnica de sombreamento utilizada para renderização de superfícies 3D, proporcionando uma alta qualidade visual através de cálculos precisos de iluminação por pixel e interpolação de normais, resultando em imagens realistas e detalhadas. Oferece um maior nível de realismo visual, especialmente para objetos com superfícies curvas e brilhantes. Produz transições suaves e detalhadas de luz e sombra, eliminando o efeito de "facetado" comum em técnicas mais simples.

Essas técnicas atendem a diferentes necessidades e preferências estéticas, o Cel shading tem como objetivo principal imitar a aparência de desenhos animados ou quadrinhos, com cores sólidas e contornos bem definidos, já as técnicas Gouraud e Phong shading tem como objetivo principal criar uma aparência mais realista e suave, simulando a iluminação e os efeitos de luz.

![maxresdefault](https://github.com/Leonardo-Biagiotti/Computacao-Visual/assets/83614505/881900f6-562c-4d27-8451-edb944157f15)

Comparação das técnicas Cel shading, Gouraud shading e Phong shading.

![phong-shading-_shading fit_lim s](https://github.com/Leonardo-Biagiotti/Computacao-Visual/assets/83614505/5f73363c-d211-45b7-bfec-b1d8c638dcfc)

Comparação das técnicas Gouraud shading e Phong shading.

***





