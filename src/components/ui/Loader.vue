<script setup>
import { ref, onMounted } from "vue";
import gsap from "gsap";

const props = defineProps(["images"]);
const emit = defineEmits(["start"]);

const progress = ref(0);
const artEraName = ref("A ORIGEM");
const isReady = ref(false);
const containerRef = ref(null);

// Lista de nomes que vão piscar enquanto carrega
const eras = [
  "RUPESTRE",
  "CLÁSSICO",
  "RENASCIMENTO",
  "ROMANTISMO",
  "IMPRESSIONISMO",
  "SURREALISMO",
  "POP ART",
  "DIGITAL",
  "FUTURO",
];

onMounted(async () => {
  // Simula o carregamento dos nomes trocando rápido
  let eraIndex = 0;
  const eraInterval = setInterval(() => {
    artEraName.value = eras[eraIndex];
    eraIndex = (eraIndex + 1) % eras.length;
  }, 250); // Troca a cada 250ms

  // Carregamento real das imagens
  const imagePromises = props.images.map((src) => {
    return new Promise((resolve) => {
      const img = new Image();
      img.src = src;
      img.onload = resolve;
      img.onerror = resolve;
    });
  });

  const minTimePromise = new Promise((resolve) => setTimeout(resolve, 3000)); // 3s de drama

  Promise.all([Promise.all(imagePromises), minTimePromise]).then(() => {
    clearInterval(eraInterval);
    artEraName.value = "A SUA VEZ"; // Mensagem final
    isReady.value = true;

    // Animação de entrada do botão
    gsap.fromTo(
      ".enter-btn",
      { opacity: 0, scale: 0.9 },
      { opacity: 1, scale: 1, duration: 1, ease: "power3.out" },
    );
  });

  // Barra de progresso visual (linha fina elegante)
  gsap.to(progress, {
    value: 100,
    duration: 3,
    ease: "power1.inOut",
  });
});

const enterExperience = () => {
  gsap.to(containerRef.value, {
    y: "-100%", // Sobe como uma cortina de teatro
    duration: 1.2,
    ease: "power4.inOut",
    onComplete: () => {
      emit("start");
    },
  });
};
</script>

<template>
  <div ref="containerRef" class="loader-wrapper">
    <div class="loader-content">
      <h1 class="art-cycle">{{ artEraName }}</h1>

      <div class="progress-bar-bg">
        <div class="progress-bar-fill" :style="{ width: progress + '%' }"></div>
      </div>

      <button v-if="isReady" @click="enterExperience" class="enter-btn">
        <span class="btn-text">ENTRAR NA GALERIA</span>
      </button>
    </div>
  </div>
</template>

<style lang="scss" scoped>
.loader-wrapper {
  position: fixed;
  top: 0;
  left: 0;
  width: 100vw;
  height: 100vh;
  background-color: #0e0e0e; /* Um preto levemente mais suave (carvão) */
  z-index: 9999;
  display: flex;
  justify-content: center;
  align-items: center;
  color: #f0f0f0;
}

.loader-content {
  display: flex;
  flex-direction: column;
  align-items: center;
  width: 300px;
}

.art-cycle {
  font-family: "Italiana", serif;
  font-size: 3rem;
  letter-spacing: 0.1em;
  font-weight: 400;
  text-align: center;
  min-height: 60px; /* Evita pulo de layout */
  margin-bottom: 30px;
  color: #fff;
}

.progress-bar-bg {
  width: 100%;
  height: 2px;
  background: rgba(255, 255, 255, 0.1);
  margin-bottom: 40px;
  position: relative;
}

.progress-bar-fill {
  height: 100%;
  background: #fff;
  transition: width 0.1s linear;
}

.enter-btn {
  background: transparent;
  border: none;
  cursor: pointer;
  overflow: hidden;
  padding: 10px 20px;

  .btn-text {
    font-family: "Syne", sans-serif;
    font-weight: 700;
    font-size: 1rem;
    letter-spacing: 0.3em;
    color: #fff;
    position: relative;

    &::after {
      content: "";
      position: absolute;
      bottom: -5px;
      left: 0;
      width: 100%;
      height: 1px;
      background: #fff;
      transform: scaleX(0);
      transform-origin: right;
      transition: transform 0.4s ease;
    }
  }

  &:hover .btn-text::after {
    transform: scaleX(1);
    transform-origin: left;
  }
}
</style>
