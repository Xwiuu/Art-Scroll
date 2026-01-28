<script setup>
import { ref, watch, onMounted } from "vue";
import gsap from "gsap";

const props = defineProps({
  activeIndex: Number,
  eras: Array, // Agora recebemos o array completo pra mostrar os títulos
});

const emit = defineEmits(["navigate"]);
const markerRef = ref(null);

// Quando o índice ativo mudar, movemos o marcador com física elástica
watch(
  () => props.activeIndex,
  (newIndex) => {
    // Altura de cada item (baseado no CSS: 40px gap + tamanho do dot)
    // Vamos calcular dinamicamente pra ser preciso
    const items = document.querySelectorAll(".nav-item");
    if (items[newIndex]) {
      const targetTop = items[newIndex].offsetTop;

      gsap.to(markerRef.value, {
        y: targetTop,
        duration: 1,
        ease: "elastic.out(1, 0.5)", // O segredo: efeito elástico/mola
      });
    }
  },
);

onMounted(() => {
  // Posiciona o marcador no início
  gsap.set(markerRef.value, { y: 0 });
});
</script>

<template>
  <aside class="sidebar">
    <div class="track-line"></div>

    <div ref="markerRef" class="active-marker">
      <span class="marker-glow"></span>
    </div>

    <div class="nav-container">
      <button
        v-for="(era, index) in eras"
        :key="index"
        class="nav-item"
        :class="{ 'is-active': index === activeIndex }"
        @click="emit('navigate', index)"
        data-magnetic="true"
      >
        <span class="era-label">{{
          era.title.replace(/^[IVX]+\.\s/, "")
        }}</span>

        <span class="roman-num">
          {{ ["I", "II", "III", "IV", "V", "VI", "VII", "VIII"][index] }}
        </span>
      </button>
    </div>
  </aside>
</template>

<style lang="scss" scoped>
.sidebar {
  position: fixed;
  right: 50px;
  top: 50%;
  transform: translateY(-50%);
  z-index: 100;
  display: flex;
  flex-direction: column;
  align-items: center;
  mix-blend-mode: difference; /* Garante que apareça em cima do branco e preto */
  color: white;
  /* Altura fixa pra garantir alinhamento */
  height: auto;
}

.track-line {
  position: absolute;
  top: 20px;
  bottom: 20px;
  right: 14px; /* Alinhado com o centro dos números */
  width: 1px;
  background: rgba(255, 255, 255, 0.15);
  z-index: 0;
}

.active-marker {
  position: absolute;
  top: 0;
  right: 9px; /* Ajuste fino pra centralizar na linha */
  width: 10px;
  height: 10px;
  z-index: 1;
  pointer-events: none; /* Não atrapalha o clique */
}

.marker-glow {
  display: block;
  width: 100%;
  height: 100%;
  background: #fff;
  border-radius: 50%;
  box-shadow: 0 0 15px 2px rgba(255, 255, 255, 0.8);
}

.nav-container {
  display: flex;
  flex-direction: column;
  gap: 40px; /* Espaço generoso entre os itens */
  position: relative;
  z-index: 2;
}

.nav-item {
  background: transparent;
  border: none;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: flex-end;
  gap: 20px;
  padding: 0;
  position: relative;
  height: 20px; /* Altura fixa pro cálculo do GSAP */

  /* LABEL (Nome da Era) */
  .era-label {
    font-family: "Syne", sans-serif;
    font-weight: 700;
    font-size: 0.7rem;
    letter-spacing: 0.1em;
    text-transform: uppercase;
    color: #fff;
    opacity: 0;
    transform: translateX(20px);
    transition: all 0.4s cubic-bezier(0.165, 0.84, 0.44, 1);
    white-space: nowrap;
    text-shadow: 0 2px 4px rgba(0, 0, 0, 1);
  }

  /* NÚMERO ROMANO */
  .roman-num {
    font-family: "Italiana", serif;
    font-size: 0.8rem;
    color: rgba(255, 255, 255, 0.4);
    transition: all 0.5s ease;
    width: 30px;
    text-align: center;
  }

  /* ESTADO HOVER */
  &:hover {
    .era-label {
      opacity: 1;
      transform: translateX(0);
    }
    .roman-num {
      color: #fff;
      transform: scale(1.2);
    }
  }

  /* ESTADO ATIVO (Controlado pela prop) */
  &.is-active {
    .roman-num {
      color: #fff;
      font-size: 1.5rem; /* Fica gigante */
      font-weight: 400;
      text-shadow: 0 0 10px rgba(255, 255, 255, 0.5);
      transform: scale(1.2);
    }
  }
}

@media (max-width: 768px) {
  .sidebar {
    display: none;
  }
}
</style>
