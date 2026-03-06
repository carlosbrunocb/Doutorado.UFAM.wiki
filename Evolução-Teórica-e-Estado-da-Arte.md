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

