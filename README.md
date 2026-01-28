# ART.SCROLL | Uma Viagem Visual

![Project Banner](./public/cover-mover.png)
*(Substitua este link por um print ou GIF do seu projeto rodando)*

> **Live Demo:** [Insira o Link da Vercel Aqui]

## 🎨 Sobre o Projeto

**ART.SCROLL** é uma experiência imersiva web que explora a evolução da história da arte, desde as pinturas rupestres até a era digital. 

O objetivo deste projeto não foi apenas apresentar imagens, mas criar uma **narrativa interativa**. Utilizando técnicas avançadas de animação e manipulação de DOM, o site transforma o ato de "rolar a página" em uma viagem no tempo.

Desenvolvido com foco em **Performance**, **Acessibilidade** e **Estética Editorial**.

---

## ✨ Features & Destaques

* **Distorção Líquida (Fake WebGL):** Utilização de filtros SVG (`feTurbulence` e `feDisplacementMap`) sincronizados com a velocidade do scroll para criar um efeito de distorção orgânica sem o peso de bibliotecas 3D pesadas.
* **Hero "Vivo":** Uma introdução cinematográfica com loop infinito de imagens e efeito de respiração, que transiciona suavemente para a navegação ao iniciar o scroll.
* **Scroll Suave (Lenis):** Implementação do `lenis` para garantir uma rolagem manteiga (buttery smooth) em qualquer dispositivo.
* **Animações GSAP:**
    * **Kinetic Typography:** Títulos que se montam letra por letra.
    * **Parallax 3D:** Efeito de profundidade controlado pelo mouse (apenas Desktop).
    * **Timeline:** Sincronização precisa entre texto, imagem e fundo.
* **UI Interativa:**
    * Cursor Magnético customizado.
    * Sidebar de navegação fluida com física elástica.
    * Menu de créditos com animação de `clip-path`.

---

## 🛠️ Tech Stack

* **Core:** [Vue.js 3](https://vuejs.org/) (Composition API)
* **Build:** [Vite](https://vitejs.dev/)
* **Animação:** [GSAP](https://greensock.com/) (ScrollTrigger, ScrollTo, quickTo)
* **Scroll:** [Lenis](https://github.com/studio-freight/lenis)
* **Estilo:** SCSS / Sass
* **Fontes:** Google Fonts (Italiana, Syne, Cinzel, etc.)

---

## ⚡ Performance & Otimizações (Under the Hood)

Para garantir 60FPS mesmo com animações complexas, diversas técnicas avançadas foram aplicadas:

1.  **GSAP `quickTo`:** Utilizado para as animações de mouse. Ao contrário do `.to()` tradicional, o `quickTo` reaproveita a instância da animação, evitando o "Garbage Collection" e eliminando micro-travamentos.
2.  **Aceleração de Hardware:** Uso de `transform: translate3d(0,0,0)` e `will-change` para forçar o navegador a renderizar as camadas na GPU, aliviando a CPU.
3.  **Logica Mobile-First:** Ouvintes de eventos pesados (como `mousemove` para o efeito Parallax) são completamente desligados em dispositivos móveis para economizar bateria e processamento.
4.  **Imagens Async:** Atributos `decoding="async"` nas imagens pesadas para evitar o bloqueio da thread principal durante a renderização.
5.  **Desligamento de Loops:** O loop de animação do Hero é pausado via JS assim que o usuário rola a página, liberando recursos para o restante da experiência.

---

## 🚀 Como Rodar Localmente

Certifique-se de ter o [Node.js](https://nodejs.org/) instalado.

```
# 1. Clone o repositório
git clone [https://github.com/SEU-USUARIO/art-scroll.git](https://github.com/SEU-USUARIO/art-scroll.git)

# 2. Entre na pasta
cd art-scroll

# 3. Instale as dependências
npm install

# 4. Rode o servidor de desenvolvimento
npm run dev

```
---
## 📂 Estrutura do Projeto
```
src/
├── assets/ 
├── components/
│   ├── ui/          # Componentes de Interface (Loader, Sidebar, Cursor)
│   └── EraSection.vue # O componente core de cada seção
├── App.vue          # O Maestro (Lógica global e Timeline Mestra)
└── style.scss       # Estilos globais e reset
```
## 🏆 Créditos
Design & Code: William Reis / Synx

Imagens: Gemini / Domínio Público

Fontes: Google Fonts

<p align="center"> Feito com 💜 e muita distorção de pixel. </p>