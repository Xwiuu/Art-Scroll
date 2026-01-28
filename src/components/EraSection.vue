<script setup>
import { onMounted, onBeforeUnmount, ref } from "vue";
import gsap from "gsap";

const props = defineProps({
  index: Number,
  title: String,
  poem: String,
  image: String,
  font: String,
  color: String,
});

const zIndex = 100 - props.index;

const containerRef = ref(null);
const imageRef = ref(null);
const titleRef = ref(null);
const textRef = ref(null);
const poemRef = ref(null);
const overlayRef = ref(null);
const glowRef = ref(null);

defineExpose({
  containerRef,
  imageRef,
  titleRef,
  textRef,
  poemRef,
  overlayRef,
});

// Variáveis para as funções otimizadas do GSAP (quickTo)
let xToImage, yToImage, xToText, yToText, xToGlow, yToGlow;

const isMobile = () => window.innerWidth <= 768;

const handleMouseMove = (e) => {
  if (!containerRef.value || isMobile()) return;

  const { innerWidth, innerHeight } = window;
  // Cálculo normalizado (-1 a 1)
  const xPos = (e.clientX / innerWidth - 0.5) * 2;
  const yPos = (e.clientY / innerHeight - 0.5) * 2;

  // Usa quickTo para performance máxima (não cria novas tweens a cada frame)
  if (xToImage) {
    xToImage(xPos * 20);
    yToImage(yPos * 20);

    xToText(xPos * -40);
    yToText(yPos * -40);

    xToGlow(xPos * 100);
    yToGlow(yPos * 100);

    // Rotação 3D é leve o suficiente para usar .to com overwrite
    gsap.to(imageRef.value, {
      rotationY: xPos * 2,
      rotationX: -yPos * 2,
      duration: 1,
      overwrite: "auto",
    });
  }
};

onMounted(() => {
  const title = titleRef.value;
  const chars = title.innerText.split("");
  title.innerHTML = chars
    .map(
      (char) =>
        `<span class="char" style="display:inline-block; will-change:transform;">${char === " " ? "&nbsp;" : char}</span>`,
    )
    .join("");

  if (!isMobile()) {
    // Configura o quickTo para reagir instantaneamente mas com suavidade
    xToImage = gsap.quickTo(imageRef.value, "x", {
      duration: 1,
      ease: "power2.out",
    });
    yToImage = gsap.quickTo(imageRef.value, "y", {
      duration: 1,
      ease: "power2.out",
    });

    xToText = gsap.quickTo(textRef.value, "x", {
      duration: 1.2,
      ease: "power2.out",
    });
    yToText = gsap.quickTo(textRef.value, "y", {
      duration: 1.2,
      ease: "power2.out",
    });

    xToGlow = gsap.quickTo(glowRef.value, "x", {
      duration: 2,
      ease: "power1.out",
    });
    yToGlow = gsap.quickTo(glowRef.value, "y", {
      duration: 2,
      ease: "power1.out",
    });

    window.addEventListener("mousemove", handleMouseMove);
  }
});

onBeforeUnmount(() => {
  window.removeEventListener("mousemove", handleMouseMove);
});
</script>

<template>
  <div ref="containerRef" class="era-panel">
    <div
      ref="glowRef"
      class="ambient-glow"
      :style="{
        background: `radial-gradient(circle, ${color}40 0%, transparent 70%)`,
      }"
    ></div>

    <div class="image-wrapper">
      <img
        ref="imageRef"
        :src="image"
        :alt="title"
        style="filter: url(#distortionFilter)"
      />

      <div ref="overlayRef" class="overlay"></div>
    </div>

    <div
      ref="textRef"
      class="content-wrapper"
      :style="{ fontFamily: font, color: color }"
    >
      <h2 ref="titleRef" class="era-title">{{ title }}</h2>
      <p
        ref="poemRef"
        class="era-poem"
        v-html="poem.replace(/\n/g, '<br>')"
      ></p>
    </div>
  </div>
</template>

<style lang="scss" scoped>
.era-panel {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100vh;
  display: flex;
  justify-content: center;
  align-items: center;
  overflow: hidden;
  background-color: #050505;
  z-index: v-bind(zIndex);
  /* Força aceleração de hardware (GPU) */
  transform: translate3d(0, 0, 0);
  backface-visibility: hidden;
  will-change: transform, opacity;
  perspective: 1000px;
}

.ambient-glow {
  position: absolute;
  top: 50%;
  left: 50%;
  width: 150vw;
  height: 150vw;
  transform: translate(-50%, -50%);
  z-index: 0;
  pointer-events: none;
  opacity: 0.6;
  mix-blend-mode: screen;
  will-change: transform; /* Otimização */
}

.image-wrapper {
  position: absolute;
  top: -5%;
  left: -5%;
  width: 110%;
  height: 110%; /* Maior para o parallax não cortar */
  z-index: 1;

  img {
    width: 100%;
    height: 100%;
    object-fit: cover;
    transform-origin: center center;
    will-change: transform;
    content-visibility: auto; /* Ajuda o browser a renderizar */
  }

  .overlay {
    position: absolute;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    /* Gradiente agressivo nas bordas para o texto branco estourar */
    background: radial-gradient(
      circle,
      rgba(0, 0, 0, 0.2) 0%,
      rgba(0, 0, 0, 0.95) 90%
    );
    pointer-events: none;
  }
}

.content-wrapper {
  position: relative;
  z-index: 10;
  text-align: center;
  padding: 0 20px;
  width: 100%;
  max-width: 1400px;
  /* Isola camada de texto */
  transform: translateZ(0);
  will-change: transform;

  .era-title {
    white-space: nowrap; /* Título numa linha só SEMPRE */
    font-size: 6vw;
    margin-bottom: 2rem;
    text-transform: uppercase;
    font-weight: bold;
    letter-spacing: -0.02em;
    line-height: 1.1;
    overflow: visible;
    text-shadow: 0 10px 40px rgba(0, 0, 0, 0.9);

    @media (max-width: 768px) {
      font-size: 9vw;
    }
  }

  .era-poem {
    font-size: 1.8rem;
    line-height: 1.5;
    font-weight: 500;
    opacity: 0;
    transform: translateY(30px);
    max-width: 800px;
    margin: 0 auto;
    will-change: opacity, transform;
    text-shadow: 0 2px 20px rgba(0, 0, 0, 1);
    filter: drop-shadow(0 0 10px rgba(0, 0, 0, 0.5));

    @media (max-width: 768px) {
      font-size: 1.1rem;
    }
  }
}
</style>
