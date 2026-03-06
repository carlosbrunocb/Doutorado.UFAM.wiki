# 📚 Evolução Teórica e Estado da Arte

A restauração de imagens com névoa (**_dehazing_**) evoluiu desde os modelos de equações físicas até o uso de modelos generativos complexos. Abaixo está o mapeamento das técnicas, desde as abordagens iniciais e preliminares deste estudo até o atual estado da arte.

## 1. Modelos Baseados na Física: Dispersão Atmosférica (ASM)

O fundamento do **_dehazing_** clássico repousa no **Modelo de Dispersão Atmosférica (Atmospheric Scattering Model - ASM)**. A equação descreve como a luz é absorvida e espalhada pelas partículas suspensas (névoa):

$I(x) = J(x)t(x) + A(1 - t(x))$

Onde

- $I(x)$ é a imagem com neblina (input)
- $J(x)$ é a imagem "limpa" estimada (que se deseja recuperar)
- $t(x)$ é o mapa de transmissão
- A é a luz atmosférica global.

> **Abordagem:** encontrar a inversa dessa fórmula. Em estudos prévios, o foco consiste em estimar $t(x)$ e $A$ utilizando técnicas baseadas em priors (como o Dark Channel Prior) para, então, reverter a equação e obter a imagem original $J(x)$.

## 2. Deep Learning: Redes Convolucionais (CNNs) e Autoencoders

As arquiteturas de Autoencoder (compostas por um Encoder para compressão espacial e um Decoder para reconstrução) baseadas em convoluções são aplicadas para fazer a rede aprender a representação latente das imagens corrompidas e mapeá-las para imagens limpas. 

## 3. Ajuste de Qualidade: Transformação Gamma Regressiva
A reconstrução primária da imagem, muitas vezes a imagem resultante apresenta problemas de iluminação, contraste ou cores desbotadas.

**Power-Law (Gamma) Transformations:** Para corrigir e melhorar a qualidade final em imagens coloridas foi realizado e incorporamos o estudo das Transformações Gamma:

$V_{out} = c * (V_{in} + &epsilon;)^γ$

**Inovação:** Em vez de definir o parâmetro Gamma (γ) manualmente, o estudo propôs o uso de uma Rede Neural Regressiva capaz de analisar a imagem e prever os parâmetros dinâmicos ideais de ajuste. Isso garante um realce adaptativo e otimizado para as condições específicas de cada imagem restaurada.

## 4. O Atual Estado da Arte (SOTA)
Atualmente, a fronteira do conhecimento superou as CNNs tradicionais, adotando modelos que compreendem a imagem globalmente e que geram texturas de forma muito mais realista:

**Vision Transformers (ViTs)**

Adaptados do processamento de linguagem, os ViTs dividem a imagem em patches e usam Self-Attention. Isso permite que a rede analise a relação de partes distantes da imagem simultaneamente. Para dehazing, redes como o Restormer e o DehazeFormer são o estado da arte porque o mecanismo de atenção consegue usar áreas sem névoa da imagem para inferir a reconstrução de áreas muito espessas, superando a limitação local das CNNs.

**Modelos de Difusão (Diffusion Models)**

São os modelos generativos de maior destaque hoje (superando as GANs). Eles operam adicionando ruído gradativamente à imagem e treinando uma rede para reverter esse processo (remoção de ruído passo a passo).
Para dehazing, utiliza-se a Difusão Condicionada (ex: Palette, DiffIR): a rede aprende a remover o ruído e gerar uma imagem hiper-realista e detalhada, sendo guiada (condicionada) pela imagem original embaçada. Essa técnica (que injeta ruídos no processo de aprendizado) é o que há de mais moderno para recuperação de alta frequência e texturas.

***

# Tabela de Artigos Fundamentais e SOTA

Categoria | Técnica | Título do Artigo | Ano | Por que ler?
-- | -- | -- | -- | --
Base | Difusão | Denoising Diffusion Probabilistic Models (DDPM) (Ho et al.) | 2020 | É a base matemática de todos os modelos de difusão modernos.
Base | ViT | An Image is Worth 16x16 Words: Transformers for Image Recognition at Scale (Dosovitskiy et al.) | 2020 | O artigo original que introduziu os Transformers para processamento de imagens.
SOTA | ViT | Swin Transformer: Hierarchical Vision Transformer using Shifted Windows (Liu et al.) | 2021 | Resolve problemas computacionais do ViT original, sendo a espinha dorsal de muitas redes de restauração hoje.
SOTA | ViT (Restauração) | Restormer: Efficient Transformer for High-Resolution Image Restoration (Zamir et al.) | 2022 | Um marco na restauração de imagens (incluindo dehazing). Adaptou o Transformer para lidar com imagens de alta resolução de forma eficiente.
SOTA | ViT (Dehazing) | Vision Transformers for Single Image Dehazing (DehazeFormer) (Song et al.) | 2023 | Arquitetura focada especificamente no seu tema, melhorando as métricas normais de ViTs aplicadas a névoa.
SOTA | Difusão (Restauração) | Palette: Image-to-Image Diffusion Models (Saharia et al.) | 2022 | Mostra como usar modelos de difusão não apenas para gerar imagens do zero, mas para tarefas como colorização e restauração (condicionamento).
SOTA | Difusão (Restauração) | DiffIR: Efficient Diffusion Model for Image Restoration (Xia et al.) | 2023/24 | Uma abordagem mais recente para tornar a difusão mais rápida e eficiente computacionalmente para restauração de imagens.

Título | Ano | Técnica / Método | Relevância | Link / Referência
-- | -- | -- | -- | --
PEDNet: Physics-guided Encoder–Decoder Network for Image Dehazing | 2025 | CNN + ASM físico | Trabalho mais recente integrando ASM diretamente | (library.imaging.org)
Wavelet-based Diffusion Transformer for Image Dehazing | 2026 | Diffusion + Transformer | Estado da arte em difusão + detalhes | (ScienceDirect)
Distilled Pooling Transformer Encoder for Efficient Realistic Image Dehazing | 2024 | Transformadores ViT com distilação | Transformers eficientes | (arXiv)
Dehaze-Attention: Multi-Scale Attention Dehazing | 2025 | Attn + multi-escala | Fortemente baseado em atenção | (Nature)
Remote sensing image dehazing using wavelet-based GAN | 2025 | GAN + wavelet | Aplicações remotas / GANs | (Nature)
U-Net-Like Spiking Neural Networks for Single Image Dehazing | 2025 | SNN + U-Net | Estrutura alternativa eficiente | (arXiv)
Comprehensive Survey on Deep Learning based Image Dehazing | 2024 | Survey / categorização | Revisão detalhada | (ScienceDirect)
Review of Diffusion Models for Image Restoration (incl. dehazing) | 2025 | Diffusion generative models | Panorama SOTA | (MDPI)
Low-Light Gamma Learning + Attention Networks | 2025 | Gamma learning + deep nets | Relevante para correção de luminância | (arXiv)
Adaptive Gamma Correction Deep Model (DLAGC) | 2025 | Gamma-based enhancement | Aplicação a qualidade de imagem | (Jisem Journal)

</body></html><!--EndFragment-->
</body>
</html>| **Título**                                                                       | **Ano** | **Técnica / Método**               | **Relevância**                                   | **Link / Referência**      |
| -------------------------------------------------------------------------------- | ------- | ---------------------------------- | ------------------------------------------------ | -------------------------- |
| **PEDNet: Physics-guided Encoder–Decoder Network for Image Dehazing**            | 2025    | CNN + ASM físico                   | Trabalho mais recente integrando ASM diretamente | ([[library.imaging.org](https://library.imaging.org/jist/articles/69/6?utm_source=chatgpt.com)][1]) |
| **Wavelet-based Diffusion Transformer for Image Dehazing**                       | 2026    | Diffusion + Transformer            | Estado da arte em difusão + detalhes             | ([[ScienceDirect](https://www.sciencedirect.com/science/article/pii/S0167865526000243?utm_source=chatgpt.com)][2])       |
| **Distilled Pooling Transformer Encoder for Efficient Realistic Image Dehazing** | 2024    | Transformadores ViT com distilação | Transformers eficientes                          | ([[arXiv](https://arxiv.org/abs/2412.14220?utm_source=chatgpt.com)][3])               |
| **Dehaze-Attention: Multi-Scale Attention Dehazing**                             | 2025    | Attn + multi-escala                | Fortemente baseado em atenção                    | ([[Nature](https://www.nature.com/articles/s41598-025-27959-x?utm_source=chatgpt.com)][4])              |
| **Remote sensing image dehazing using wavelet-based GAN**                        | 2025    | GAN + wavelet                      | Aplicações remotas / GANs                        | ([[Nature](https://www.nature.com/articles/s41598-025-87240-z?utm_source=chatgpt.com)][5])              |
| **U-Net-Like Spiking Neural Networks for Single Image Dehazing**                 | 2025    | SNN + U-Net                        | Estrutura alternativa eficiente                  | ([[arXiv](https://arxiv.org/abs/2512.23950?utm_source=chatgpt.com)][6])               |
| **Comprehensive Survey on Deep Learning based Image Dehazing**                   | 2024    | Survey / categorização             | Revisão detalhada                                | ([[ScienceDirect](https://www.sciencedirect.com/science/article/pii/S0925231224013535?utm_source=chatgpt.com)][7])       |
| **Review of Diffusion Models for Image Restoration (incl. dehazing)**            | 2025    | Diffusion generative models        | Panorama SOTA                                    | ([[MDPI](https://www.mdpi.com/2227-7390/13/13/2079?utm_source=chatgpt.com)][8])                |
| **Low-Light Gamma Learning + Attention Networks**                                | 2025    | Gamma learning + deep nets         | Relevante para correção de luminância            | ([[arXiv](https://arxiv.org/abs/2510.22547?utm_source=chatgpt.com)][9])               |
| **Adaptive Gamma Correction Deep Model (DLAGC)**                                 | 2025    | Gamma-based enhancement            | Aplicação a qualidade de imagem                  | ([[Jisem Journal](https://jisem-journal.com/index.php/journal/article/view/6610?utm_source=chatgpt.com)][10])      |

[1]: https://library.imaging.org/jist/articles/69/6?utm_source=chatgpt.com "IS&T | Library"
[2]: https://www.sciencedirect.com/science/article/pii/S0167865526000243?utm_source=chatgpt.com "Wavelet-based diffusion transformer for image dehazing - ScienceDirect"
[3]: https://arxiv.org/abs/2412.14220?utm_source=chatgpt.com "Distilled Pooling Transformer Encoder for Efficient Realistic Image Dehazing"
[4]: https://www.nature.com/articles/s41598-025-27959-x?utm_source=chatgpt.com "Dehaze-attention: enhancing image dehazing with a multi-scale, attention-based deep learning framework | Scientific Reports"
[5]: https://www.nature.com/articles/s41598-025-87240-z?utm_source=chatgpt.com "Remote sensing image dehazing using a wavelet-based generative adversarial networks | Scientific Reports"
[6]: https://arxiv.org/abs/2512.23950?utm_source=chatgpt.com "U-Net-Like Spiking Neural Networks for Single Image Dehazing"
[7]: https://www.sciencedirect.com/science/article/pii/S0925231224013535?utm_source=chatgpt.com "A comprehensive qualitative and quantitative survey on image dehazing based on deep neural networks - ScienceDirect"
[8]: https://www.mdpi.com/2227-7390/13/13/2079?utm_source=chatgpt.com "A Comprehensive Review of Image Restoration Research ..."
[9]: https://arxiv.org/abs/2510.22547?utm_source=chatgpt.com "Low-Light Image Enhancement Using Gamma Learning And Attention-Enabled Encoder-Decoder Networks"
[10]: https://jisem-journal.com/index.php/journal/article/view/6610?utm_source=chatgpt.com "Fusion Deep Learning with Adaptive Gamma Correction (DLAGC) to ..."


