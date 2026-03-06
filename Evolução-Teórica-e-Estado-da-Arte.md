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
