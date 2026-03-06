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


