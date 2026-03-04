# Pesquisa em Dehazing com Deep Learning (Doutorado em Informática)

Bem-vindo(a) à Wiki do meu projeto de Doutorado! Este espaço é dedicado à documentação contínua, registro de ideias, códigos e experimentos focados na mitigação de névoa ou neblina em imagens (Single Image Dehazing).

**Tema:** Remoção de Névoa (_Dehazing_) utilizando Redes Neurais Profundas.
]
**Área:** Processamento de Imagens, Inteligência Artificial, Aprendizagem de Máquina, Reconstrução de Imagens e Melhoria de Qualidade Visual.

***

## 🎯 Sobre a Pesquisa

Pesquisa de doutorado focado em técnicas de processamento de imagens para mitigação de neblina (dehazing) em imagens coloridas, combinando fundamentos e modelos físicos com redes neurais profundas no estado da arte atual.

### 📌 O que é o problema de Dehazing em imagens?

**Dehazing** é o problema de remover neblina, névoa, fumaça ou poluição de imagens digitais para recuperar:
- nitidez
- contraste
- cores reais
- detalhes da cena

Em imagens com “**_haze_**”, a visibilidade é reduzida e os objetos parecem esbranquiçados, apagados ou borrados.

<img height="192" alt="image" src="https://github.com/user-attachments/assets/699ee8ab-bcca-4293-916d-1618bf50a490" />

Além disso, o problema de dehazing encontra-se na intersecção entre a reconstrução de imagens, a remoção de ruído e o melhoramento da qualidade visual.

### 🧠 Por que a neblina degrada a imagem?

Quando a luz viaja do objeto até a câmera, ela passa por partículas no ar (água, poeira, poluição).

Essas partículas causam:

**1️⃣ Espalhamento da luz:** A luz é desviada no caminho → perde informação.

**2️⃣ Luz atmosférica:** A luz do ambiente “invade” a imagem → cria efeito esbranquiçado.

> Resultado: <br>
> A câmera não recebe apenas a luz do objeto, mas também a “luz da névoa”.

### 🎯 Qual é o objetivo do Dehazing?

O processamento de imagens tenta reconstruir a cena real, como se o ar estivesse limpo. Ou seja, estimar:

> “Como essa imagem seria sem a neblina?”

Dessa forma, busca-se recuperar:

✔ Intensidade real da luz <br>
✔ Cores verdadeiras <br>
✔ Profundidade visual <br>
✔ Detalhes estruturais

### 🌍 Onde o Dehazing é importante?

Aplicações práticas:

🚗 Veículos autônomos: Melhora visão em neblina.

🛰️ Satélites e drones: Análise ambiental.

📷 Fotografia: Restauração de imagens.

📹 Vigilância: Reconhecimento em clima ruim.

🧠 Visão computacional: Pré-processamento para IA.

***



## 🎯 Objetivo da Pesquisa

Desenvolver, treinar e avaliar modelos baseados em arquiteturas de aprendizado profundo do estado da arte para resolver o problema de mitigação de névoa ou neblina em imagens (Single Image Dehazing).