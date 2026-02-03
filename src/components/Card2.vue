<script setup lang="ts">
const emit = defineEmits<{
  back: []
}>()
</script>

<template>
  <div class="card-view card-2-view">
    <!-- Back Button -->
    <button class="back-button" @click="emit('back')">
      ← Back to Cards
    </button>

    <!-- Card Header -->
    <div class="card-header">
      <div class="card-icon">💌</div>
      <h1 class="card-title">Monthsary Letter</h1>
      <p class="card-subtitle">My Heartfelt Appreciation</p>
    </div>

    <!-- Special Message -->
    <div class="special-message">
      <div class="monthsary-badge">
        <span class="badge-text">Happy 4th Monthsary ❤️</span>
      </div>
    </div>

    <!-- Appreciation Letter -->
    <div class="appreciation-section">
      <div class="letter-content">
        <p class="letter-text">
          My Dearest Angel Musa,
        </p>
        <p class="letter-text">
          Hey Angel! Can you believe it? Has it already been 4 months since you officially entered my life? I still cannot believe how lucky I am to have found someone as amazing as you. Whenever I think about the night you agreed to be my girlfriend at Grapevine, I get butterflies all over again. You have no idea how much joy and happiness you have brought into my life in such a short amount of time. A year with you feels like a lifetime of love and laughter condensed into these few months.
        </p>
        <p class="letter-text">
          I believe you are the most amazing, caring, bright, smart, and beautiful person this world has given me. Your existence alone is the most extraordinary gift life has ever bestowed upon me. Every day with you feels like a blessing, and I am endlessly grateful for your presence in my life.
        </p>
        <p class="letter-text">
          Thank you for being exactly who you are - for your patience, your understanding, your unwavering support. Thank you for seeing the best in me, even when I struggle to see it myself. Thank you for loving me in a way that makes me feel truly seen and valued.
        </p>
        <p class="letter-text">
          I look forward to every tomorrow with you, knowing that each day will be better than the last. Here's to many more months, years, and lifetimes of love, laughter, and beautiful memories together.
        </p>
        <p class="letter-text signature">
          With all my love and gratitude,<br>
          <span class="lover-name">Luis Jay Galvez</span> 💕
        </p>
      </div>
    </div>

    <!-- Floating hearts -->
    <div class="card-hearts">
      <div v-for="i in 6" :key="i" class="card-heart" :style="{ 
        left: Math.random() * 90 + '%',
        animationDelay: Math.random() * 3 + 's'
      }">
        💘
      </div>
    </div>
  </div>
</template>

<style scoped>
.card-view {
  background: linear-gradient(135deg, #fff 0%, #ffeef2 50%, #fff 100%);
  border-radius: 25px;
  padding: 3rem;
  box-shadow: 0 20px 40px rgba(0, 0, 0, 0.1);
  max-width: 900px;
  width: 100%;
  position: relative;
  animation: slideIn 0.8s cubic-bezier(0.25, 1, 0.5, 1);
  border: 3px solid #ff6b6b;
  overflow: hidden;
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
  background: #ff6b6b;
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
  background: #ee5a52;
  transform: translateY(-2px);
}

.card-header {
  text-align: center;
  margin-bottom: 2rem;
}

.card-icon {
  font-size: 4rem;
  margin-bottom: 1rem;
  display: block;
  animation: bounce 2s infinite;
}

@keyframes bounce {
  0%, 20%, 50%, 80%, 100% { transform: translateY(0); }
  40% { transform: translateY(-10px); }
  60% { transform: translateY(-5px); }
}

.card-title {
  font-size: 2.5rem;
  color: #ff6b6b;
  margin: 0 0 0.5rem 0;
  font-weight: 700;
  text-shadow: 2px 2px 0px rgba(0,0,0,0.1);
}

.card-subtitle {
  font-size: 1.2rem;
  color: #666;
  margin: 0;
  font-style: italic;
}

.special-message {
  text-align: center;
  margin-bottom: 3rem;
}

.monthsary-badge {
  display: inline-block;
  background: linear-gradient(135deg, #ff6b6b 0%, #ee5a52 100%);
  color: white;
  padding: 15px 30px;
  border-radius: 30px;
  font-weight: bold;
  font-size: 1.5rem;
  box-shadow: 0 10px 20px rgba(238, 90, 82, 0.3);
  animation: pulse 2s infinite;
  border: 3px solid #fff;
}

@keyframes pulse {
  0% { transform: scale(1); box-shadow: 0 10px 20px rgba(238, 90, 82, 0.3); }
  50% { transform: scale(1.05); box-shadow: 0 15px 30px rgba(238, 90, 82, 0.5); }
  100% { transform: scale(1); box-shadow: 0 10px 20px rgba(238, 90, 82, 0.3); }
}

.badge-text {
  text-shadow: 2px 2px 0px rgba(0,0,0,0.2);
}

.appreciation-section {
  background: rgba(255, 255, 255, 0.9);
  border-radius: 20px;
  padding: 2.5rem;
  border: 2px solid #ffeef2;
  text-align: center;
  box-shadow: 0 5px 15px rgba(0, 0, 0, 0.05);
}

.letter-content {
  text-align: left;
  line-height: 1.9;
  max-width: 700px;
  margin: 0 auto;
}

.letter-text {
  font-size: 1.1rem;
  color: #555;
  margin: 0 0 1.5rem 0;
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
  text-align: justify;
}

.letter-text:first-child {
  font-size: 1.3rem;
  font-weight: bold;
  color: #ff6b6b;
  margin-bottom: 2rem;
}

.letter-text.signature {
  text-align: right;
  margin-top: 2rem;
  font-style: italic;
  color: #ff6b6b;
}

.lover-name {
  font-weight: bold;
  font-size: 1.2rem;
}

.card-hearts {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  pointer-events: none;
  overflow: hidden;
}

.card-heart {
  position: absolute;
  font-size: 2rem;
  opacity: 0.2;
  animation: cardFloat 5s ease-in-out infinite;
}

@keyframes cardFloat {
  0%, 100% { transform: translateY(0px) rotate(0deg); }
  50% { transform: translateY(-20px) rotate(180deg); }
}

@media (max-width: 768px) {
  .card-view {
    padding: 2rem;
  }

  .back-button {
    top: -45px;
    padding: 10px 20px;
    font-size: 12px;
  }

  .card-title {
    font-size: 2rem;
  }

  .card-subtitle {
    font-size: 1rem;
  }

  .monthsary-badge {
    font-size: 1.2rem;
    padding: 12px 25px;
  }

  .letter-text {
    font-size: 1rem;
  }

  .letter-text:first-child {
    font-size: 1.1rem;
  }
}
</style>