<script setup>
import { onMounted, onBeforeUnmount, ref, nextTick } from "vue";
import gsap from "gsap";
import ScrollTrigger from "gsap/ScrollTrigger";
import ScrollToPlugin from "gsap/ScrollToPlugin";
import Lenis from "@studio-freight/lenis";
import EraSection from "./components/EraSection.vue";
import Loader from "./components/ui/Loader.vue";
import Sidebar from "./components/ui/Sidebar.vue";

// Imagens
import imgRupestre from "./assets/images/era1-rupestre.png";
import imgAntiga from "./assets/images/era2-antiguidade.png";
import imgRenasc from "./assets/images/era3-renascimento.png";
import imgRomant from "./assets/images/era4-romantismo.png";
import imgImpres from "./assets/images/era5-impressionismo.png";
import imgSurreal from "./assets/images/era6-surrealismo.png";
import imgPop from "./assets/images/era7-popart.png";
import imgFuturo from "./assets/images/era8-futuro.png";

gsap.registerPlugin(ScrollTrigger, ScrollToPlugin);

// CONFIGURAÇÃO ANTI-LAG DO GSAP
gsap.ticker.lagSmoothing(1000, 16);
gsap.force3D = true;

const isLoading = ref(true);
const isMenuOpen = ref(false);
const activeIndex = ref(0);
const sectionRefs = ref([]);
const heroImageRefs = ref([]);
const masterTl = ref(null);
const heroLoopTl = ref(null);
const lenis = ref(null);
const cursorRef = ref(null);

const eras = [
  {
    title: "I. A Origem",
    poem: "No escuro frio,<br>riscaram a pedra.<br><br>O primeiro traço não foi arte...<br>foi um grito de<br><i>'eu existo'</i>.",
    image: imgRupestre,
    font: "'Caveat Brush', cursive",
    color: "#ffffff",
  },
  {
    title: "II. A Ordem",
    poem: "Tentamos domar o caos.<br>Buscamos a medida exata,<br>o corpo perfeito.<br><br>Achamos que a beleza<br>nos faria <strong>imortais</strong>.",
    image: imgAntiga,
    font: "'Cinzel', serif",
    color: "#fff8e0",
  },
  {
    title: "III. Consciência",
    poem: "Pintamos Deus<br>para nos enxergar.<br><br>Descobrimos a luz, a carne<br>e o pecado.<br>E no centro do universo...<br>nos sentimos sós.",
    image: imgRenasc,
    font: "'EB Garamond', serif",
    color: "#ffebd0",
  },
  {
    title: "IV. O Sublime",
    poem: "A razão falhou.<br>Diante do abismo,<br>o belo se tornou <i>terrível</i>.<br><br>Aprendemos que<br>sentir dói.",
    image: imgRomant,
    font: "'Playfair Display', serif",
    color: "#e0f7ff",
  },
  {
    title: "V. A Vibração",
    poem: "A realidade ficou pesada.<br>Dissolvemos o mundo<br>em luz e mancha.<br><br>Não o que víamos...<br>mas o que a alma gritava.",
    image: imgImpres,
    font: "'Lora', serif",
    color: "#fffde0",
  },
  {
    title: "VI. O Sonho",
    poem: "O tempo derreteu.<br>A lógica partiu.<br><br>Se nada faz sentido,<br>então <strong>tudo</strong><br>é permitido.",
    image: imgSurreal,
    font: "'Syne', sans-serif",
    color: "#ffe0d0",
  },
  {
    title: "VII. O Ruído",
    poem: "Repetição.<br>Plástico.<br>Consumo.<br><br>Transformamos a alma<br>em produto.",
    image: imgPop,
    font: "'Anton', sans-serif",
    color: "#ffebfa",
  },
  {
    title: "VIII. O Vazio",
    poem: "Agora somos dados,<br>luz e vidro.<br><br>Conectados a tudo.<br>Tocando nada.<br><br>O que nos resta?",
    image: imgFuturo,
    font: "'Roboto Mono', monospace",
    color: "#d0ffff",
  },
];

const allImages = eras.map((e) => e.image);

// --- MENU TOGGLE ---
const toggleMenu = () => {
  isMenuOpen.value = !isMenuOpen.value;
  const menuOverlay = document.querySelector(".menu-overlay");
  const menuContent = document.querySelectorAll(".menu-content > *");

  if (isMenuOpen.value) {
    lenis.value.stop();
    gsap.to(menuOverlay, {
      clipPath: "circle(150% at 95% 5%)",
      duration: 1,
      ease: "power2.inOut",
    });
    gsap.fromTo(
      menuContent,
      { y: 50, opacity: 0 },
      { y: 0, opacity: 1, stagger: 0.1, duration: 0.8, delay: 0.3 },
    );
  } else {
    lenis.value.start();
    gsap.to(menuOverlay, {
      clipPath: "circle(0% at 95% 5%)",
      duration: 0.8,
      ease: "power3.inOut",
    });
  }
};

const startExperience = async () => {
  isLoading.value = false;
  await nextTick();
  initScrollAnimation();
  startHeroLoop();
};

const scrollToEra = (index) => {
  if (isMenuOpen.value) toggleMenu();
  const targetScroll = window.innerHeight * 3 * index;
  lenis.value.scrollTo(targetScroll, {
    duration: 2,
    easing: (t) => Math.min(1, 1.001 - Math.pow(2, -10 * t)),
  });
};

// --- HERO LOOP VIVO ---
const startHeroLoop = () => {
  gsap.set(heroImageRefs.value[0], { opacity: 1, zIndex: 2 });
  heroLoopTl.value = gsap.timeline({ repeat: -1, paused: false });

  heroImageRefs.value.forEach((img, i) => {
    const nextImg = heroImageRefs.value[(i + 1) % heroImageRefs.value.length];
    heroLoopTl.value
      .to(
        nextImg,
        { opacity: 1, duration: 2, ease: "power2.inOut", zIndex: 2 },
        `+=2`,
      )
      .to(img, { opacity: 0, duration: 2, zIndex: 1 }, "<");

    // Respiração sutil
    gsap.fromTo(
      img,
      { scale: 1 },
      { scale: 1.1, duration: 4, ease: "sine.inOut", repeat: -1, yoyo: true },
      0,
    );
  });
};

const initScrollAnimation = () => {
  lenis.value = new Lenis({
    duration: 1.5,
    easing: (t) => Math.min(1, 1.001 - Math.pow(2, -10 * t)),
    smooth: true,
  });
  function raf(time) {
    lenis.value.raf(time);
    requestAnimationFrame(raf);
  }
  requestAnimationFrame(raf);

  const tl = gsap.timeline({
    scrollTrigger: {
      trigger: ".scroll-spacer",
      start: "top top",
      end: "bottom bottom",
      scrub: 0.5,
      onUpdate: (self) => {
        const progress = self.progress;
        const total = eras.length;
        activeIndex.value = Math.min(Math.floor(progress * total), total - 1);

        const velocity = Math.abs(self.getVelocity());
        const distortion = Math.min(velocity / 300, 30);
        gsap.to("#distortionFilter feDisplacementMap", {
          attr: { scale: distortion },
          duration: 0.1,
          overwrite: true,
        });
      },
      onStart: () => heroLoopTl.value?.pause(), // Pausa o hero pra economizar CPU
      onLeaveBack: () => heroLoopTl.value?.play(),
    },
  });

  tl.to(
    ".intro-overlay",
    { opacity: 0, duration: 1.5, ease: "power2.inOut", pointerEvents: "none" },
    0,
  );

  sectionRefs.value.forEach((eraComp, i) => {
    const { containerRef, imageRef, titleRef, poemRef } = eraComp;
    const chars = titleRef.querySelectorAll(".char");
    tl.fromTo(
      chars,
      { y: 150, opacity: 0, rotateX: -90 },
      {
        y: 0,
        opacity: 1,
        rotateX: 0,
        stagger: 0.05,
        duration: 2,
        ease: "back.out(1.7)",
      },
      `era-${i}-start`,
    );
    tl.to(
      poemRef,
      { opacity: 1, y: 0, duration: 1.5, ease: "power2.out" },
      `era-${i}-start+=1`,
    );

    if (i < sectionRefs.value.length - 1) {
      tl.to(
        imageRef,
        {
          scale: 4,
          rotationZ: i % 2 === 0 ? 3 : -3,
          duration: 5,
          ease: "power1.inOut",
        },
        `era-${i}-zoom`,
      );
      tl.to(
        [titleRef, poemRef],
        { y: -100, opacity: 0, blur: 10, duration: 1 },
        `era-${i}-zoom+=2`,
      );
      tl.to(
        containerRef,
        { opacity: 0, duration: 1, ease: "power2.in" },
        `era-${i}-zoom+=4`,
      );
      tl.addLabel(`era-${i + 1}-start`, ">-=0.5");
    } else {
      tl.to(imageRef, { scale: 3, duration: 5 }, `era-${i}-zoom`);
    }
  });

  masterTl.value = tl;
};

// Cursor Magnético
onMounted(() => {
  const cursor = cursorRef.value;
  let mouseX = 0,
    mouseY = 0;
  let cursorX = 0,
    cursorY = 0;

  window.addEventListener("mousemove", (e) => {
    mouseX = e.clientX;
    mouseY = e.clientY;
    const target = e.target.closest("[data-magnetic]");
    if (target) {
      const rect = target.getBoundingClientRect();
      const centerX = rect.left + rect.width / 2;
      const centerY = rect.top + rect.height / 2;
      mouseX = centerX + (mouseX - centerX) * 0.3;
      mouseY = centerY + (mouseY - centerY) * 0.3;
      cursor.classList.add("is-magnetic");
    } else {
      cursor.classList.remove("is-magnetic");
    }
  });

  const renderCursor = () => {
    cursorX += (mouseX - cursorX) * 0.15;
    cursorY += (mouseY - cursorY) * 0.15;
    if (cursor)
      cursor.style.transform = `translate(${cursorX}px, ${cursorY}px) translate(-50%, -50%)`;
    requestAnimationFrame(renderCursor);
  };
  requestAnimationFrame(renderCursor);
});

onBeforeUnmount(() => {
  if (lenis.value) lenis.value.destroy();
  if (masterTl.value) masterTl.value.kill();
  if (heroLoopTl.value) heroLoopTl.value.kill();
});
</script>

<template>
  <main class="experience-wrapper">
    <div ref="cursorRef" class="custom-cursor"></div>
    <div class="noise-overlay"></div>

    <svg
      style="
        position: absolute;
        width: 0;
        height: 0;
        overflow: hidden;
        pointer-events: none;
      "
    >
      <defs>
        <filter id="distortionFilter" color-interpolation-filters="sRGB">
          <feTurbulence
            type="fractalNoise"
            baseFrequency="0.01 0.003"
            numOctaves="1"
            result="warp"
          />
          <feDisplacementMap
            xChannelSelector="R"
            yChannelSelector="G"
            scale="0"
            in="SourceGraphic"
            in2="warp"
          />
        </filter>
      </defs>
    </svg>

    <header class="main-header">
      <div class="logo">ART.SCROLL</div>
      <button class="menu-btn" @click="toggleMenu" data-magnetic="true">
        {{ isMenuOpen ? "FECHAR" : "INFO" }}
      </button>
    </header>

    <div class="menu-overlay">
      <div class="menu-content">
        <h2>SOBRE O PROJETO</h2>
        <p>
          Uma exploração imersiva através das eras da história da arte,
          desenvolvida para desafiar os limites do navegador.
        </p>
        <div class="menu-credits">
          <div class="credit-block">
            <span>DESIGN & CODE</span><strong>WILLIAM REIS</strong>
          </div>
          <div class="credit-block">
            <span>STACK</span><strong>VUE 3 · GSAP · LENIS</strong>
          </div>
        </div>
      </div>
    </div>

    <Loader v-if="isLoading" :images="allImages" @start="startExperience" />

    <div class="site-content" :class="{ visible: !isLoading }">
      <Sidebar
        :active-index="activeIndex"
        :eras="eras"
        @navigate="scrollToEra"
      />

      <div class="pinned-gallery">
        <div class="intro-overlay">
          <div class="hero-image-loop">
            <img
              v-for="(img, index) in allImages"
              :key="index"
              ref="heroImageRefs"
              :src="img"
              alt="Hero Art"
              class="hero-bg-img"
              decoding="async"
              style="filter: url(#distortionFilter)"
            />
            <div class="hero-dark-overlay"></div>
          </div>
          <div class="hero-content-wrapper">
            <div class="hero-content">
              <h1 class="hero-title">ART.SCROLL</h1>
              <p class="hero-subtitle">UMA VIAGEM VISUAL</p>
            </div>
            <div class="scroll-hint" data-magnetic="true">
              <span class="scroll-text">ROLE</span>
            </div>
          </div>
        </div>

        <EraSection
          v-for="(era, index) in eras"
          :key="index"
          v-bind="era"
          :index="index"
          ref="sectionRefs"
        />
      </div>

      <div
        class="scroll-spacer"
        :style="{ height: eras.length * 300 + 'vh' }"
      ></div>

      <section class="outro">
        <h2>O PRÓXIMO CAPÍTULO</h2>
        <div class="btn-container" data-magnetic="true">
          <p>É VOCÊ QUEM CRIA.</p>
        </div>
      </section>
    </div>
  </main>
</template>

<style lang="scss" scoped>
/* GENERAL STYLES */
.experience-wrapper {
  background-color: #000;
  width: 100%;
  min-height: 100vh;
  cursor: none;
}
.site-content {
  opacity: 0;
  transition: opacity 1s ease-in;
  &.visible {
    opacity: 1;
  }
}
.pinned-gallery {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100vh;
  z-index: 10;
  overflow: hidden;
  pointer-events: none;
}
.pinned-gallery > * {
  pointer-events: auto;
}
.scroll-spacer {
  width: 100%;
  position: relative;
  z-index: 1;
}
.noise-overlay {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  pointer-events: none;
  z-index: 999;
  opacity: 0.05;
  background-image: url("data:image/svg+xml,%3Csvg viewBox='0 0 200 200' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='noiseFilter'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.65' numOctaves='3' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23noiseFilter)'/%3E%3C/svg%3E");
}
.custom-cursor {
  position: fixed;
  top: 0;
  left: 0;
  width: 15px;
  height: 15px;
  background-color: white;
  border-radius: 50%;
  pointer-events: none;
  z-index: 10000;
  mix-blend-mode: difference;
  transition:
    width 0.3s cubic-bezier(0.19, 1, 0.22, 1),
    height 0.3s cubic-bezier(0.19, 1, 0.22, 1);
}
.custom-cursor.is-magnetic {
  width: 60px;
  height: 60px;
  background-color: rgba(255, 255, 255, 0.2);
  border: 1px solid white;
}
body:active .custom-cursor {
  width: 40px;
  height: 40px;
}

/* HEADER */
.main-header {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  padding: 30px 50px;
  display: flex;
  justify-content: space-between;
  align-items: center;
  z-index: 2000;
  mix-blend-mode: difference;
  color: white;
}
.logo {
  font-family: "Italiana", serif;
  font-size: 1.2rem;
  letter-spacing: 0.1em;
}
.menu-btn {
  background: transparent;
  border: none;
  color: white;
  font-family: "Syne", sans-serif;
  font-weight: 700;
  cursor: pointer;
  letter-spacing: 0.2em;
}

/* MENU OVERLAY */
.menu-overlay {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100vh;
  background-color: #fff;
  color: #000;
  z-index: 1500;
  display: flex;
  justify-content: center;
  align-items: center;
  clip-path: circle(0% at 95% 5%);
  pointer-events: auto;
}
.menu-content {
  text-align: center;
  max-width: 600px;
  padding: 20px;
}
.menu-content h2 {
  font-family: "Italiana", serif;
  font-size: 4rem;
  margin-bottom: 20px;
}
.menu-content p {
  font-family: "Syne", sans-serif;
  font-size: 1.2rem;
  margin-bottom: 50px;
  opacity: 0.7;
}
.menu-credits {
  display: flex;
  justify-content: space-around;
  width: 100%;
}
.credit-block {
  display: flex;
  flex-direction: column;
  gap: 10px;
}
.credit-block span {
  font-family: "Syne", sans-serif;
  font-size: 0.8rem;
  color: #666;
}
.credit-block strong {
  font-family: "Italiana", serif;
  font-size: 1.5rem;
}

/* HERO */
.intro-overlay {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  z-index: 500;
  pointer-events: none;
}
.hero-image-loop {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  z-index: 1;
}
.hero-bg-img {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  object-fit: cover;
  opacity: 0;
  will-change: transform, opacity;
  transform-origin: center center;
}
.hero-dark-overlay {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: rgba(0, 0, 0, 0.5);
  z-index: 10;
}
.hero-content-wrapper {
  position: relative;
  z-index: 20;
  width: 100%;
  height: 100%;
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  color: white;
}
.hero-content {
  text-align: center;
}
.hero-title {
  font-family: "Italiana", serif;
  font-size: 11vw;
  letter-spacing: -0.02em;
  margin: 0;
  line-height: 1;
  color: #fff;
  text-shadow: 0 10px 50px rgba(0, 0, 0, 1);
}
.hero-subtitle {
  font-family: "Syne", sans-serif;
  font-weight: 700;
  font-size: 1rem;
  letter-spacing: 0.4em;
  margin-top: 20px;
  opacity: 0.9;
  text-shadow: 0 2px 10px rgba(0, 0, 0, 1);
}
.scroll-hint {
  position: absolute;
  bottom: 40px;
  display: flex;
  flex-direction: column;
  align-items: center;
  pointer-events: auto;
  padding: 20px;
}
.scroll-hint .scroll-text {
  font-family: "Syne", sans-serif;
  font-size: 0.7rem;
  letter-spacing: 0.2em;
  margin-bottom: 10px;
  opacity: 0.8;
  text-shadow: 0 2px 5px rgba(0, 0, 0, 1);
}
.scroll-hint::after {
  content: "↓";
  font-size: 2rem;
  font-family: "Italiana", serif;
  animation: bounce 2s infinite;
  text-shadow: 0 2px 5px rgba(0, 0, 0, 1);
}

/* OUTRO */
.outro {
  position: relative;
  height: 100vh;
  background: black;
  color: white;
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  z-index: 20;
}
.outro h2 {
  font-family: "Italiana", serif;
  font-size: 8vw;
  text-align: center;
  font-weight: 400;
}
.outro .btn-container {
  pointer-events: auto;
  padding: 30px;
}
.outro p {
  font-family: "Syne", sans-serif;
  font-weight: 700;
  letter-spacing: 0.2em;
  opacity: 0.7;
  margin-top: 20px;
  text-transform: uppercase;
}

@keyframes bounce {
  0%,
  20%,
  50%,
  80%,
  100% {
    transform: translateY(0);
  }
  40% {
    transform: translateY(-10px);
  }
  60% {
    transform: translateY(-5px);
  }
}
</style>
