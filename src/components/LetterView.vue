<script setup lang="ts">
const emit = defineEmits<{
  openCard: [cardIndex: number]
  back: []
}>()

const openCard = (cardIndex: number) => {
  emit('openCard', cardIndex)
}
</script>

<template>
  <div class="letter-view">
    <!-- Back Button -->
    <button class="back-button" @click="emit('back')">
      ← Back to Envelope
    </button>

    <!-- Letter Header -->
    <div class="letter-header">
      <h1 class="letter-title">My Dearest Angel</h1>
      <p class="letter-subtitle">Open these cards to see what's in my heart</p>
    </div>

    <!-- Hidden Cards Grid - Mysterious with Subtle Placeholders -->
    <div class="cards-grid hidden-cards">
      <!-- Card 1: Photo Memories -->
      <div class="card-placeholder" @click="openCard(1)">
        <div class="mystery-card">
          <div class="card-back">
            <div class="card-seal">🔒</div>
          </div>
        </div>
      </div>

      <!-- Card 2: Monthsary Letter -->
      <div class="card-placeholder" @click="openCard(2)">
        <div class="mystery-card">
          <div class="card-back">
            <div class="card-seal">🔒</div>
          </div>
        </div>
      </div>

      <!-- Card 3: Valentine Question -->
      <div class="card-placeholder" @click="openCard(3)">
        <div class="mystery-card">
          <div class="card-back">
            <div class="card-seal">🔒</div>
          </div>
        </div>
      </div>
    </div>

    <!-- Mysterious Message -->
    <div class="mysterious-message">
      <p class="mystery-text">"Three secrets await your discovery..."</p>
      <p class="hint-text">Click anywhere on this letter to reveal them</p>
    </div>

    <!-- Floating hearts in letter view -->
    <div class="letter-hearts">
      <div v-for="i in 8" :key="i" class="letter-heart" :style="{ 
        left: Math.random() * 80 + 10 + '%',
        animationDelay: Math.random() * 2 + 's'
      }">
        💕
      </div>
    </div>
  </div>
</template>

<style scoped>
.letter-view {
  background: rgba(255, 255, 255, 0.9);
  border-radius: 20px;
  padding: 3rem;
  box-shadow: 0 20px 40px rgba(0, 0, 0, 0.1);
  max-width: 800px;
  width: 100%;
  position: relative;
  animation: slideIn 0.8s cubic-bezier(0.25, 1, 0.5, 1);
  border: 3px solid #e84393;
}

@keyframes slideIn {
  from {
    opacity: 0;
    transform: translateY(30px) scale(0.9);
  }
  to {
    opacity: 1;
    transform: translateY(0) scale(1);
  }
}

.back-button {
  position: absolute;
  top: -60px;
  left: 0;
  background: #e84393;
  color: white;
  border: none;
  padding: 12px 24px;
  border-radius: 25px;
  font-weight: bold;
  cursor: pointer;
  box-shadow: 0 4px 15px rgba(0, 0, 0, 0.2);
  transition: all 0.3s ease;
  font-size: 14px;
}

.back-button:hover {
  background: #c0392b;
  transform: translateY(-2px);
}

.letter-header {
  text-align: center;
  margin-bottom: 3rem;
}

.letter-title {
  font-size: 2.5rem;
  color: #e84393;
  margin: 0 0 0.5rem 0;
  font-weight: 700;
  text-shadow: 2px 2px 0px rgba(0,0,0,0.1);
}

.letter-subtitle {
  font-size: 1.1rem;
  color: #666;
  margin: 0;
  font-style: italic;
}

.cards-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 2rem;
  margin-bottom: 2rem;
  max-width: 800px;
  margin-left: auto;
  margin-right: auto;
}

.card {
  background: white;
  border-radius: 15px;
  padding: 2rem;
  text-align: center;
  cursor: pointer;
  transition: all 0.3s ease;
  box-shadow: 0 10px 20px rgba(0, 0, 0, 0.1);
  border: 2px solid transparent;
  position: relative;
  overflow: hidden;
}

.card:hover {
  transform: translateY(-5px);
  box-shadow: 0 15px 30px rgba(0, 0, 0, 0.15);
}

.card-1 {
  border-color: #ff9ff3;
  background: linear-gradient(135deg, #ff9ff3 0%, #f368e0 100%);
}

.card-2 {
  border-color: #ff6b6b;
  background: linear-gradient(135deg, #ff6b6b 0%, #ee5a52 100%);
}

.card-3 {
  border-color: #feca57;
  background: linear-gradient(135deg, #feca57 0%, #ff9ff3 100%);
}

.card-front {
  position: relative;
  z-index: 2;
}

.card-icon {
  font-size: 3rem;
  margin-bottom: 1rem;
  display: block;
  animation: bounce 2s infinite;
}

.card-1 .card-icon {
  animation: pulse 2s infinite;
}

.card-2 .card-icon {
  animation: float 3s infinite;
}

.card-3 .card-icon {
  animation: spin 4s infinite linear;
}

@keyframes bounce {
  0%, 20%, 50%, 80%, 100% { transform: translateY(0); }
  40% { transform: translateY(-10px); }
  60% { transform: translateY(-5px); }
}

@keyframes pulse {
  0% { transform: scale(1); }
  50% { transform: scale(1.1); }
  100% { transform: scale(1); }
}

@keyframes float {
  0%, 100% { transform: translateY(0px); }
  50% { transform: translateY(-10px); }
}

@keyframes spin {
  0% { transform: rotate(0deg); }
  100% { transform: rotate(360deg); }
}

.card h3 {
  color: white;
  margin: 0 0 0.5rem 0;
  font-size: 1.3rem;
  text-shadow: 1px 1px 0px rgba(0,0,0,0.2);
}

.card p {
  color: rgba(255, 255, 255, 0.9);
  margin: 0;
  font-size: 0.9rem;
  font-style: italic;
}

.letter-hearts {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  pointer-events: none;
  overflow: hidden;
}

.letter-heart {
  position: absolute;
  font-size: 1.5rem;
  opacity: 0.3;
  animation: letterFloat 4s ease-in-out infinite;
}

@keyframes letterFloat {
  0%, 100% { transform: translateY(0px) rotate(0deg); }
  50% { transform: translateY(-15px) rotate(180deg); }
}

/* Mysterious Message Styles */
.mysterious-message {
  text-align: center;
  margin-top: 2rem;
  cursor: pointer;
  transition: all 0.3s ease;
  padding: 2rem;
  border-radius: 15px;
  background: rgba(232, 67, 146, 0.1);
  border: 2px dashed #e84393;
}

.mysterious-message:hover {
  background: rgba(232, 67, 146, 0.2);
  transform: scale(1.02);
}

.mystery-text {
  font-size: 1.5rem;
  color: #e84393;
  margin: 0 0 0.5rem 0;
  font-style: italic;
  font-weight: bold;
  text-shadow: 1px 1px 0px rgba(0,0,0,0.1);
}

.hint-text {
  font-size: 1rem;
  color: #666;
  margin: 0;
  font-style: italic;
}

/* Hidden Cards Styles */
.hidden-cards {
  opacity: 0.3;
  pointer-events: auto;
  transition: opacity 0.5s ease, transform 0.3s ease;
}

.letter-view:hover .hidden-cards {
  opacity: 1;
}

/* Mystery Card Placeholders */
.card-placeholder {
  cursor: pointer;
  transition: all 0.4s cubic-bezier(0.25, 1, 0.5, 1);
  perspective: 1000px;
}

.card-placeholder:hover {
  transform: translateY(-8px) rotateX(5deg);
}

.mystery-card {
  background: rgba(255, 255, 255, 0.95);
  border-radius: 16px;
  padding: 2rem;
  text-align: center;
  box-shadow: 
    0 10px 30px rgba(0, 0, 0, 0.1),
    inset 0 1px 0 rgba(255, 255, 255, 0.5);
  border: 2px solid rgba(232, 67, 146, 0.2);
  position: relative;
  overflow: hidden;
  transition: all 0.4s cubic-bezier(0.25, 1, 0.5, 1);
  height: 200px;
  display: flex;
  align-items: center;
  justify-content: center;
  backdrop-filter: blur(10px);
}

.mystery-card::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  height: 4px;
  background: linear-gradient(90deg, #e84393, #ff9ff3, #e84393);
  opacity: 0.8;
}

.mystery-card:hover {
  box-shadow: 
    0 20px 40px rgba(0, 0, 0, 0.2),
    0 0 0 2px rgba(232, 67, 146, 0.3);
  transform: translateY(-12px) scale(1.03) rotateX(8deg);
  border-color: rgba(232, 67, 146, 0.5);
}

.card-back {
  background: 
    linear-gradient(135deg, #ffffff 0%, #f8f9fa 50%, #ffffff 100%),
    radial-gradient(circle at 50% 50%, rgba(232, 67, 146, 0.1) 0%, transparent 70%);
  border-radius: 14px;
  padding: 1.5rem;
  border: 2px solid rgba(222, 226, 230, 0.8);
  width: 100%;
  height: 100%;
  display: flex;
  align-items: center;
  justify-content: center;
  position: relative;
  transition: all 0.3s ease;
}

.card-back::after {
  content: '';
  position: absolute;
  top: -50%;
  left: -50%;
  width: 200%;
  height: 200%;
  background: linear-gradient(90deg, transparent, rgba(255, 255, 255, 0.4), transparent);
  transform: rotate(25deg);
  animation: shine 6s infinite;
}

@keyframes shine {
  0% { transform: translateX(-100%) rotate(25deg); }
  100% { transform: translateX(100%) rotate(25deg); }
}

.card-seal {
  font-size: 3rem;
  opacity: 0.8;
  animation: sealFloat 4s ease-in-out infinite;
  filter: drop-shadow(0 4px 8px rgba(0,0,0,0.3));
  text-shadow: 0 2px 4px rgba(0,0,0,0.2);
  z-index: 2;
}

@keyframes sealFloat {
  0%, 100% { transform: translateY(0px) rotate(0deg) scale(1); }
  50% { transform: translateY(-8px) rotate(180deg) scale(1.1); }
}

/* Professional hover effects */
.mystery-card:hover .card-back {
  border-color: rgba(232, 67, 146, 0.6);
  background: 
    linear-gradient(135deg, #ffffff 0%, #fff5f7 50%, #ffffff 100%),
    radial-gradient(circle at 50% 50%, rgba(232, 67, 146, 0.2) 0%, transparent 70%);
}

.mystery-card:hover .card-seal {
  opacity: 1;
  filter: drop-shadow(0 6px 12px rgba(0,0,0,0.4));
}

/* Make letter clickable to reveal cards */
.letter-view {
  cursor: pointer;
}

.letter-view:active .hidden-cards {
  opacity: 1;
  pointer-events: auto;
}

@media (max-width: 768px) {
  .letter-view {
    padding: 2rem;
  }

  .back-button {
    top: -45px;
    padding: 10px 20px;
    font-size: 12px;
  }

  .letter-title {
    font-size: 2rem;
  }

  .letter-subtitle {
    font-size: 1rem;
  }

  .cards-grid {
    grid-template-columns: 1fr;
    gap: 1.5rem;
  }

  .mystery-text {
    font-size: 1.2rem;
  }

  .hint-text {
    font-size: 0.9rem;
  }
}
</style>