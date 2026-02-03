<script setup lang="ts">
const emit = defineEmits<{
  back: []
}>()
</script>

<template>
  <div class="card-view card-1-view">
    <!-- Back Button -->
    <button class="back-button" @click="emit('back')">
      ← Back to Cards
    </button>

    <!-- Card Header -->
    <div class="card-header">
      <div class="card-icon">📸</div>
      <h1 class="card-title">Photo Memories</h1>
      <p class="card-subtitle">Our Special Moments Together</p>
    </div>

<!-- Photo Gallery - Flip Book Animation -->
<div class="photo-gallery">
  <div class="gallery">
    <img src="../assets/agape.jpg" alt="Beautiful moment together">
    <img src="../assets/Date while journey home.JPG" alt="">
    <img src="../assets/UAAP.JPG" alt="Our adventure">
    <img src="../assets/VIKINGS.jpg" alt="Happy times">
    <img src="../assets/First_Photo.jpg" alt="Love story">
    <img src="../assets/1st valentine.jpg" alt="Love story">
    <img src="../assets/firstdigipic.jpg" alt="Love story">
    <img src="../assets/gym.jpg" alt="Love story">
    <img src="../assets/garden.jpg" alt="Love story">
    <img src="../assets/christmasdate.jpg" alt="Love story">
    <img src="../assets/kiwkiw.jpg" alt="Love story">
    <img src="../assets/ustpic.jpg" alt="Love story">
    <img src="../assets/malatang.jpg" alt="Love story">
    <img src="../assets/paydaytreat.jpg" alt="Love story">
    <img src="../assets/rockwelldate.jpg" alt="Love story">
  </div>
</div>

    <!-- Appreciation Letter -->
    <div class="appreciation-section">
      <h2 class="section-title">A Little Note</h2>
      <div class="letter-content">
        <p class="letter-text">
          Every photo tells a story, and ours is the most beautiful one I've ever been part of. 
          Each moment we've shared has painted a masterpiece in my heart, and I can't wait to 
          fill these frames with our laughter, our adventures, and our love.
        </p>
        <p class="letter-text">
          From our first meeting to every little moment in between, you've brought so much 
          joy and warmth into my life. These photos will be more than just images - they'll 
          be treasures that capture the magic of us.
        </p>
        <p class="letter-text signature">
          With all my love,<br>
          <span class="lover-name">Luis Jay</span> 💕
        </p>
      </div>
    </div>

    <!-- Floating hearts -->
    <div class="card-hearts">
      <div v-for="i in 6" :key="i" class="card-heart" :style="{ 
        left: Math.random() * 90 + '%',
        animationDelay: Math.random() * 3 + 's'
      }">
        💖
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
  border: 3px solid #ff9ff3;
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
  background: #ff9ff3;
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
  background: #f368e0;
  transform: translateY(-2px);
}

.card-header {
  text-align: center;
  margin-bottom: 3rem;
}

.card-icon {
  font-size: 4rem;
  margin-bottom: 1rem;
  display: block;
  animation: pulse 2s infinite;
}

@keyframes pulse {
  0% { transform: scale(1); }
  50% { transform: scale(1.1); }
  100% { transform: scale(1); }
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

.photo-gallery {
  display: flex;
  justify-content: center;
  align-items: center;
  margin-bottom: 3rem;
}

/* Flip Book Gallery Styles */
.gallery {
  --d: 45s;   /* duration - much longer for slower effect */
  display: grid;
  place-items: center;
  width: 220px;
}

.gallery > img {
  grid-area: 1/1;
  width: 100%;
  aspect-ratio: 1;
  object-fit: cover;
  border: 10px solid #f2f2f2;
  box-shadow: 0 0 4px #0007;
  z-index: 2;
  animation: slide var(--d) infinite, z-order var(--d) infinite steps(1);
}

.gallery img:last-child {
  animation-name: slide, z-order-last;
}

/* Per-image delays and rotations */
.gallery > img:nth-child(1) {
  animation-delay: calc(0*var(--d));
  --r: 16deg;
}

.gallery > img:nth-child(2) {
  animation-delay: calc(-0.0667*var(--d));
  --r: -1deg;
}

.gallery > img:nth-child(3) {
  animation-delay: calc(-0.1333*var(--d));
  --r: -19deg;
}

.gallery > img:nth-child(4) {
  animation-delay: calc(-0.2*var(--d));
  --r: 6deg;
}

.gallery > img:nth-child(5) {
  animation-delay: calc(-0.2667*var(--d));
  --r: -8deg;
}

.gallery > img:nth-child(6) {
  animation-delay: calc(-0.3333*var(--d));
  --r: -10deg;
}

.gallery > img:nth-child(7) {
  animation-delay: calc(-0.4*var(--d));
  --r: 12deg;
}

.gallery > img:nth-child(8) {
  animation-delay: calc(-0.4667*var(--d));
  --r: -4deg;
}

.gallery > img:nth-child(9) {
  animation-delay: calc(-0.5333*var(--d));
  --r: 18deg;
}

.gallery > img:nth-child(10) {
  animation-delay: calc(-0.6*var(--d));
  --r: -15deg;
}

.gallery > img:nth-child(11) {
  animation-delay: calc(-0.6667*var(--d));
  --r: 3deg;
}

.gallery > img:nth-child(12) {
  animation-delay: calc(-0.7333*var(--d));
  --r: -22deg;
}

.gallery > img:nth-child(13) {
  animation-delay: calc(-0.8*var(--d));
  --r: 9deg;
}

.gallery > img:nth-child(14) {
  animation-delay: calc(-0.8667*var(--d));
  --r: -6deg;
}

.gallery > img:nth-child(15) {
  animation-delay: calc(-0.9333*var(--d));
  --r: 14deg;
}

@keyframes slide {
  3% {
    transform: translateX(120%) rotate(var(--r));
  }
  0%, 6%, 100% {
    transform: translateX(0%) rotate(var(--r));
  }
}

@keyframes z-order {
  3%, 6% {
    z-index: 1;
  }
  93% {
    z-index: 2;
  }
}

@keyframes z-order-last {
  3%, 6% {
    z-index: 1;
  }
  96% {
    z-index: 2;
  }
}

.photo-placeholder {
  position: relative;
  cursor: pointer;
  transition: all 0.3s ease;
}

.photo-placeholder:hover {
  transform: translateY(-5px);
}

.photo-frame {
  background: white;
  border-radius: 15px;
  padding: 1.5rem;
  box-shadow: 0 10px 20px rgba(0, 0, 0, 0.1);
  border: 3px solid #ff9ff3;
  text-align: center;
  transition: all 0.3s ease;
  position: relative;
  overflow: hidden;
}

.photo-placeholder:hover .photo-frame {
  box-shadow: 0 15px 30px rgba(0, 0, 0, 0.2);
  transform: scale(1.05);
}

.photo-content {
  position: relative;
  z-index: 2;
}

.photo-icon {
  font-size: 3rem;
  margin-bottom: 1rem;
  color: #ff9ff3;
}

.photo-text {
  font-size: 1.2rem;
  font-weight: bold;
  color: #333;
  margin: 0 0 0.5rem 0;
}

.photo-date {
  font-size: 0.9rem;
  color: #888;
  margin: 0;
  font-style: italic;
}

.photo-overlay {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: rgba(255, 159, 243, 0.1);
  display: flex;
  align-items: center;
  justify-content: center;
  opacity: 0;
  transition: opacity 0.3s ease;
  font-size: 1.1rem;
  color: #ff9ff3;
  font-weight: bold;
}

.photo-placeholder:hover .photo-overlay {
  opacity: 1;
}

.appreciation-section {
  background: rgba(255, 255, 255, 0.8);
  border-radius: 20px;
  padding: 2rem;
  border: 2px solid #ffeef2;
  text-align: center;
}

.section-title {
  font-size: 1.8rem;
  color: #ff6b6b;
  margin: 0 0 2rem 0;
  font-weight: 600;
}

.letter-content {
  text-align: left;
  line-height: 1.8;
}

.letter-text {
  font-size: 1.1rem;
  color: #555;
  margin: 0 0 1.5rem 0;
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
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

  .gallery {
    width: 180px;
  }

  .section-title {
    font-size: 1.5rem;
  }

  .letter-text {
    font-size: 1rem;
  }
}
</style>