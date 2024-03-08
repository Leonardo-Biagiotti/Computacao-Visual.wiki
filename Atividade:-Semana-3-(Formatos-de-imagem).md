## Enunciado

Cada elemento da matriz bidimensional (e da imagem digital) corresponde a um pixel.

No entanto, quando trabalhamos com arquivos de imagem (isto é, o conteúdo desses arquivos é interpretado como a representação de uma imagem digital), eles raramente armazenam apenas as informações dos pixels que formam a imagem.

Sabendo disso, escolha um formato de arquivo de imagem e descreva como o conteúdo do arquivo é organizado. Na descrição, detalhe as principais seções do formato de arquivo de imagem escolhido.
Descreva cada aplicação entre 3-5 parágrafos. Em seguida, explique porque você escolheu a aplicação.
***


# PNG

O formato PNG (Portable Network Graphics) possui 24bits para RGB e 32 bits para RGBA, sendo A o alpha (α) que auxilia no processo de transparência, o formato suporta várias tonalidades do espectro cinza, isso foi feito com a intenção de comportar mais cores, porém não é compatível com o modo de cor CMYK, gerando resultados com cores levemente diferentes e ou desbotadas ao imprimir.

O conteúdo de um arquivo PNG é organizado em várias seções, cada uma com um propósito específico:

**Assinatura PNG:** O arquivo começa com uma assinatura de 8 bytes, que identifica o arquivo como um PNG.

**Chuncks:** O restante do arquivo é dividido em blocos, que são unidades de dados organizadas de maneira hierárquica. Cada Chunk consiste em quatro partes:
* Comprimento do Chunk: campo de 4 bytes que indica o comprimento dos dados do Chunk em bytes.
* Tipo do Chunk: um identificador de 4 bytes que especifíca o tipo de chunk.
* Dados do Chunk: os dados do chunk em si.
* CRC (Cyclic Redundancy Check): um campo de 4 bytes usado para verificar a integridade dos dados do chunk.

**Tipos de Chunks principais:**
* IHDR (Header): Contém informações como largura, altura, profundidade de bits, tipo de cor e método de compressão.
* PLTE (Palette): Armazena uma tabela de cores para imagens com paleta.
* IDAT (Data): Contém os dados da imagem comprimidos usando o algoritmo de compressão DEFLATE.
* IEND (End): Marca o final do arquivo.

Escolhemos o formato PNG por ser eficiente em termos de compressão e suportar uma variedade de tipos de imagens. A estrutura modular dos chunks permite uma flexibilidade significativa na representação de dados, tornando o PNG adequado para uma ampla gama de aplicações.

### Referências Bibliográficas

https://www.adobe.com/br/creativecloud/file-types/image/raster/png-file.html

https://www.avellareduarte.com.br/conteudo/publicacao-de-imagens-online/forma

https://www.w3.org/TR/REC-png-multi.html

https://olhardigital.com.br/2017/06/08/dicas-e-tutoriais/jpg-png-gif-e-bmp-quais-as-diferencas-entre-os-principais-formatos-de-imagens/

https://www.eduardo-monica.com/new-blog/o-que-png


