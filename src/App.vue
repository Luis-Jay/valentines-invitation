<script setup lang="ts">
import { ref } from 'vue'
import Envelope from './components/Envelope.vue'
import LetterView from './components/LetterView.vue'
import Card1 from './components/Card1.vue'
import Card2 from './components/Card2.vue'
import Card3 from './components/Card3.vue'

const isEnvelopeOpen = ref(false)
const currentView = ref<'envelope' | 'letter' | 'card'>('envelope')
const selectedCard = ref<number | null>(null)

const openEnvelope = () => {
  isEnvelopeOpen.value = true
  setTimeout(() => {
    currentView.value = 'letter'
  }, 1000) // Wait for animation to complete
}

const openCard = (cardIndex: number) => {
  selectedCard.value = cardIndex
  currentView.value = 'card'
}

const goBack = () => {
  if (currentView.value === 'card') {
    selectedCard.value = null
    currentView.value = 'letter'
  } else if (currentView.value === 'letter') {
    currentView.value = 'envelope'
    isEnvelopeOpen.value = false
  }
}

</script>

<template>
  <div class="valentine-app">
    <!-- Floating hearts background -->
    <div class="floating-hearts">
      <div v-for="i in 15" :key="i" class="heart" :style="{ 
        left: Math.random() * 100 + '%',
        animationDelay: Math.random() * 3 + 's',
        animationDuration: (Math.random() * 2 + 3) + 's'
      }">
        ❤️
      </div>
    </div>

    <!-- Envelope View -->
    <div v-if="currentView === 'envelope'" class="envelope-container">
      <Envelope :is-open="isEnvelopeOpen" @open="openEnvelope" />
    </div>

    <!-- Letter View with Cards -->
    <div v-else-if="currentView === 'letter'" class="letter-container">
      <LetterView @open-card="openCard" @back="goBack" />
    </div>

    <!-- Individual Card View -->
    <div v-else-if="currentView === 'card'" class="card-container">
      <Card1 v-if="selectedCard === 1" @back="goBack" />
      <Card2 v-else-if="selectedCard === 2" @back="goBack" />
      <Card3 v-else-if="selectedCard === 3" @back="goBack" />
    </div>
  </div>
</template>

<style scoped>
.valentine-app {
  min-height: 100vh;
  background: linear-gradient(135deg, #ff9a9e 0%, #fecfef 50%, #fecfef 100%);
  position: relative;
  overflow: hidden;
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
}

.floating-hearts {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  pointer-events: none;
  z-index: 1;
}

.heart {
  position: absolute;
  font-size: 2rem;
  opacity: 0.3;
  animation: float 3s ease-in-out infinite;
  filter: drop-shadow(0 2px 4px rgba(0,0,0,0.1));
}

@keyframes float {
  0%, 100% { transform: translateY(0px); }
  50% { transform: translateY(-20px); }
}

.envelope-container,
.letter-container,
.card-container {
  position: relative;
  z-index: 2;
  display: flex;
  justify-content: center;
  align-items: center;
  min-height: 100vh;
  padding: 2rem;
}
</style>