## Enunciado

Faça uma pesquisa sobre APIs gráficas e elabore um texto descrevendo os resultados da pesquisa.

O seu texto deve conter:

* Uma breve descrição da API gráfica que você selecionou para a pesquisa.
* Como a pipeline é documentada pelos desenvolvedores da API.
* Quais linguagens de shading (shaders) são suportadas pela API.
* Um exemplo de código que demonstra o uso da API (pode ser um "Hello, World!" gráfico – renderizar um triângulo na tela).
* Um exemplo de código de shader suportado pela API.
* A descrição de um exemplo de aplicação que usa a API.
***

# DirectX 12

Uma API gráfica é um conjunto de ferramentas e padrões de programação que permitem que os desenvolvedores criem e manipulem gráficos, imagens e elementos visuais em aplicativos de software. Elas oferecem uma maneira padronizada para que os desenvolvedores acessem e controlem recursos gráficos, como renderização de gráficos 2D e 3D, manipulação de imagens, criação de interfaces de usuário entre outras coisas.

As APIs gráficas ficam em uma camada entre as engines (os motores gráficos) dos jogos e o driver. O driver é o responsável pela tradução final, levando ao hardware instruções precisas do que precisa ser feito e entregue de volta aos aplicativos.

## Uma breve descrição da API gráfica que você selecionou para a pesquisa

Anunciado em 2014, O DirectX 12 é uma das mais poderosas APIs gráficas do mercado, contando com uma vasta biblioteca de recursos para composição de imagens em 3D.

A API contou com o apoio da NVIDIA, facilitando a programação dos jogos e garantindo maior desempenho pela redução das Draw Calls, comandos disparados pelo processador a renderização de uma cena na placa de vídeo. Outro destaque é a simplificação do uso de processadores multicore, o DirectX 12 utiliza todos os núcleos da CPU simultaneamente, aumentando a quantidade de trabalho que pode ser enviada para a placa de vídeo.

Entre alguns recursos suportados pelo DirectX 12 estão:

* **Ray Tracing:** O ray tracing permite um realismo excepcional e uma ampla variedade de recursos visuais através de cálculos de simulação de raios de luz em tempo real.
* **Sombreamento de taxa variável (VRS):** O VRS permite que diferentes partes de uma imagem sejam sombreadas com diferentes quantidades de capacidade de processamento, usando capacidade de processamento total para partes mais complexas de uma imagem e menos capacidade para partes mais simples da imagem.
* **Sombreadores de malha (Mesh Shaders):** Melhora consideravelmente o desempenho e a qualidade da imagem ao renderizar uma cena com um número substancial de objetos muito complexos, permitindo cenas mais realistas e imersivos.
* **Sampler Feedback:** Permite o carregamento eficiente de texturas de alta resolução. Essa otimização de streaming de textura permite o manuseio eficiente de texturas ao prever de forma inteligente quando elas serão necessárias no jogo, reduzindo a carga na GPU.

## Como a pipeline é documentada pelos desenvolvedores da API

![image](https://github.com/Leonardo-Biagiotti/Computacao-Visual/assets/83614505/c3804f10-c0f5-4049-b0e0-1f278eed5c62)

## Quais linguagens de shading (shaders) são suportadas pela API

A linguagem de shading suportada pelo DirectX 12 é a HLSL (High-Level Shading Language), ela é específica para o ambiente DirectX.

## Um exemplo de código que demonstra o uso da API

![image](https://github.com/Leonardo-Biagiotti/Computacao-Visual/assets/83614505/80fe48d7-89e1-43cd-a76b-1bc59f55ae79)

O código acima gera um triangulo vermelho utilizando a linguagem HLSL, entretanto essa é apenas uma das etapas necessárias para que esse código possa ser rodado, o processo completo inclui a configuração do pipeline gráfico, criação dos vértices do triângulo, envio dos vértices para a GPU, definição dos shaders HLSL e pôr fim a renderização do triângulo.

## Um exemplo de código de shader suportado pela API

![image](https://github.com/Leonardo-Biagiotti/Computacao-Visual/assets/83614505/b37807ef-eb44-4b17-b76e-1303727094ac)

O código acima inclui um shader de vértice e um shader de pixel simples que renderiza um triângulo colorido na tela.

## A descrição de um exemplo de aplicação que usa a API

A maioria dos jogos eletrônicos atuais utiliza o DirectX 12 como API gráfica, entre alguns títulos recentes estão A Plague Tale: Requiem (2022), Alan Wake II (2023), Assassin's Creed Mirage (2023), Cyberpunk 2077 (2020), Far Cry 6 (2021), Forza Horizon 5 (2021), Hogwarts Legacy (2023) e Red Dead Redemption 2 (2019).

### Referências Bibliográficas

https://blog.2amgaming.com/2019/09/o-que-e-api-grafica/

https://www.amd.com/pt/products/graphics/ecosystems/directx12.html

https://www.nvidia.com/pt-br/geforce/technologies/dx12/

https://www.intel.com.br/content/www/br/pt/products/docs/discrete-gpus/arc/technology/directx-12-ultimate.html

https://learn.microsoft.com/pt-br/windows/win32/direct3d12/pipelines-and-shaders-with-directx-12

https://www.pcgamingwiki.com/wiki/List_of_Direct3D_12_games

ChatGPT para os códigos



