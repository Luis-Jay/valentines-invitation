<script setup lang="ts">
import { computed } from 'vue'

const props = defineProps<{
  isOpen: boolean
}>()

const emit = defineEmits<{
  open: []
}>()

const envelopeClass = computed(() => ({
  'envelope-open': props.isOpen
}))

const handleClick = () => {
  if (!props.isOpen) emit('open')
}
</script>

<template>
  <div class="envelope-wrapper" @click="handleClick">
    <div class="envelope-container" :class="envelopeClass">
      
      <div class="envelope-back"></div>

      <div class="letter">
        <div class="letter-content">
          <div class="letter-header">💌</div>
          <div class="letter-lines">
            <div class="line"></div>
            <div class="line"></div>
            <div class="line"></div>
            <div class="line short"></div>
          </div>
        </div>
      </div>

      <div class="envelope-front">
        <div class="envelope-seal"></div>
      </div>

      <div class="envelope-flap"></div>
      
      <div class="envelope-button" v-if="!isOpen">
        Click to Open
      </div>
    </div>
  </div>
</template>

<style scoped>
.envelope-wrapper {
  cursor: pointer;
  user-select: none;
  display: flex;
  justify-content: center;
  align-items: center;
  padding: 50px;
}

.envelope-container {
  position: relative;
  width: 300px;
  height: 200px;
  transform-style: preserve-3d;
  transition: transform 0.6s ease;
}

/* Hover effect only when closed */
.envelope-wrapper:hover .envelope-container:not(.envelope-open) {
  transform: translateY(-5px) rotateX(5deg);
}

/* =====================
   Envelope Parts
===================== */

/* Back Face */
.envelope-back {
  position: absolute;
  inset: 0;
  background: #c0392b; /* Slightly darker than front */
  border-radius: 12px;
  z-index: 1;
}

/* Front Face (The V-shape cutout look) */
.envelope-front {
  position: absolute;
  inset: 0;
  background: #e84393;
  border-radius: 12px;
  z-index: 3; /* Above the letter */
  clip-path: polygon(0 0, 0 100%, 100% 100%, 100% 0, 50% 50%);
  border: 1px solid rgba(0,0,0,0.1);
}

.envelope-seal {
  position: absolute;
  bottom: 20%;
  left: 50%;
  transform: translateX(-50%);
  width: 50px;
  height: 50px;
  background: white;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  box-shadow: 0 4px 10px rgba(0,0,0,0.2);
  font-size: 20px;
  z-index: 4;
}

.envelope-seal::after { content: '❤️'; }

/* The Flap */
.envelope-flap {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: #ff7675;
  clip-path: polygon(0 0, 100% 0, 50% 50%);
  transform-origin: top;
  transition: transform 0.5s ease-in-out, z-index 0.1s 0.25s;
  z-index: 4; /* On top when closed */
}

.envelope-open .envelope-flap {
  transform: rotateX(180deg);
  z-index: 0; /* Move behind the letter once opened */
}

/* =====================
   The Letter
===================== */
.letter {
  position: absolute;
  bottom: 10px;
  left: 50%;
  transform: translateX(-50%);
  width: 90%;
  height: 80%;
  background: white;
  border-radius: 8px;
  padding: 15px;
  box-shadow: 0 0 15px rgba(0,0,0,0.1);
  z-index: 2; /* Between back and front */
  transition: transform 0.6s cubic-bezier(0.175, 0.885, 0.32, 1.275) 0.4s;
}

.envelope-open .letter {
  transform: translateX(-50%) translateY(-100px);
}

.letter-content {
  display: flex;
  flex-direction: column;
  gap: 10px;
}

.line {
  height: 4px;
  background: #f0f0f0;
  border-radius: 2px;
}
.line.short { width: 50%; }

/* =====================
   Button & Polish
===================== */
.envelope-button {
  position: absolute;
  top: 110%;
  left: 50%;
  transform: translateX(-50%);
  white-space: nowrap;
  background: #e84393;
  color: white;
  padding: 8px 20px;
  border-radius: 20px;
  font-family: sans-serif;
  font-weight: bold;
}

@media (max-width: 768px) {
  .envelope-container {
    width: 250px;
    height: 167px;
  }
  .envelope-button {
    font-size: 0.9em;
  }
}
</style>