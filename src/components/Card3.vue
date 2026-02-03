<script setup lang="ts">
const emit = defineEmits<{
  back: []
}>()
</script>

<template>
  <div class="card-view card-3-view">
    <!-- Back Button -->
    <button class="back-button" @click="emit('back')">
      ← Back to Cards
    </button>

    <!-- Card Header -->
    <div class="card-header">
      <div class="card-icon">❓</div>
      <h1 class="card-title">Valentine Question</h1>
      <p class="card-subtitle">A Very Special Question</p>
    </div>

    <!-- Main Question -->
    <div class="question-section">
      <div class="question-box">
        <div class="question-text">
          Will you be my Valentine? 💖
        </div>
        <div class="hearts-animation">
          <div class="floating-heart" v-for="i in 8" :key="i" :style="{ 
            animationDelay: i * 0.2 + 's',
            left: Math.random() * 100 + '%',
            top: Math.random() * 100 + '%'
          }">
            ❤️
          </div>
        </div>
      </div>
    </div>

    <!-- Romantic Message -->
    <div class="romantic-message">
      <p class="message-text">
        You've made these past months the most magical time of my life. 
        Every moment with you feels like a dream I never want to wake up from.
      </p>
      <p class="message-text">
        I can't imagine my world without you in it. Your smile, your laugh, 
        your kindness - they've captured my heart completely.
      </p>
      <p class="message-text">
        So this Valentine's Day, I'm not just asking you to be my date...
      </p>
      <p class="message-text signature">
        I'm asking you to be mine. Forever. 💕
      </p>
    </div>

    <!-- Floating hearts -->
    <div class="card-hearts">
      <div v-for="i in 8" :key="i" class="card-heart" :style="{ 
        left: Math.random() * 90 + '%',
        animationDelay: Math.random() * 3 + 's'
      }">
        💞
      </div>
    </div>
  </div>
</template>

<style scoped>
.card-view {
  background: linear-gradient(135deg, #fff 0%, #fff9e6 50%, #fff 100%);
  border-radius: 25px;
  padding: 3rem;
  box-shadow: 0 20px 40px rgba(0, 0, 0, 0.1);
  max-width: 900px;
  width: 100%;
  position: relative;
  animation: slideIn 0.8s cubic-bezier(0.25, 1, 0.5, 1);
  border: 3px solid #feca57;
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
  background: #feca57;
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
  background: #ff9f43;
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
  animation: spin 4s infinite linear;
}

@keyframes spin {
  0% { transform: rotate(0deg); }
  100% { transform: rotate(360deg); }
}

.card-title {
  font-size: 2.5rem;
  color: #feca57;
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

.question-section {
  text-align: center;
  margin-bottom: 3rem;
  position: relative;
}

.question-box {
  background: rgba(255, 255, 255, 0.9);
  border-radius: 25px;
  padding: 3rem;
  border: 3px solid #feca57;
  box-shadow: 0 15px 30px rgba(0, 0, 0, 0.1);
  position: relative;
  overflow: hidden;
  animation: pulse 2s infinite;
}

@keyframes pulse {
  0% { transform: scale(1); box-shadow: 0 15px 30px rgba(0, 0, 0, 0.1); }
  50% { transform: scale(1.02); box-shadow: 0 20px 40px rgba(0, 0, 0, 0.2); }
  100% { transform: scale(1); box-shadow: 0 15px 30px rgba(0, 0, 0, 0.1); }
}

.question-text {
  font-size: 2.5rem;
  color: #feca57;
  font-weight: bold;
  margin: 0;
  text-shadow: 2px 2px 0px rgba(0,0,0,0.1);
  line-height: 1.2;
}

.hearts-animation {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  pointer-events: none;
  overflow: hidden;
}

.floating-heart {
  position: absolute;
  font-size: 2rem;
  opacity: 0.3;
  animation: heartFloat 4s ease-in-out infinite;
  filter: drop-shadow(0 2px 4px rgba(0,0,0,0.2));
}

@keyframes heartFloat {
  0%, 100% { transform: translateY(0px) scale(1); }
  50% { transform: translateY(-20px) scale(1.2); }
}

.romantic-message {
  background: rgba(255, 255, 255, 0.9);
  border-radius: 20px;
  padding: 2.5rem;
  border: 2px solid #fff9e6;
  text-align: center;
  box-shadow: 0 5px 15px rgba(0, 0, 0, 0.05);
}

.message-text {
  font-size: 1.2rem;
  color: #555;
  margin: 0 0 1.5rem 0;
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
  line-height: 1.8;
  text-align: justify;
}

.message-text:last-child {
  font-size: 1.4rem;
  font-weight: bold;
  color: #feca57;
  margin-top: 1rem;
  text-align: center;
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

  .question-box {
    padding: 2rem;
  }

  .question-text {
    font-size: 1.8rem;
  }

  .message-text {
    font-size: 1rem;
  }

  .message-text:last-child {
    font-size: 1.2rem;
  }
}
</style>