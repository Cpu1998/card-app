<script setup>
import { profile } from '../data/profile'
</script>

<template>
  <div class="slide slide-hobbies">
    <div class="section-title">兴趣爱好</div>
    <div class="hobby-grid">
      <div class="hobby-tag" v-for="h in profile.hobbies" :key="h.name">
        <span class="hobby-emoji">{{ h.emoji }}</span>{{ h.name }}
      </div>
    </div>
  </div>
</template>

<style scoped>
.slide {
  min-width: 100vw;
  height: 100vh;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  padding: 2rem 1.5rem;
}

.slide-hobbies {
  background: linear-gradient(135deg, #533483 0%, #e94560 50%, #ff6b6b 100%);
}

.section-title {
  font-size: 1.4rem;
  font-weight: 700;
  margin-bottom: 2rem;
  display: flex;
  align-items: center;
  gap: 0.5rem;
}

.section-title::before {
  content: '';
  width: 4px;
  height: 1.4rem;
  background: #667eea;
  border-radius: 2px;
}

.hobby-grid {
  display: flex;
  flex-wrap: wrap;
  gap: 0.8rem;
  justify-content: center;
  max-width: 320px;
}

.hobby-tag {
  background: rgba(255, 255, 255, 0.15);
  border: 1px solid rgba(255, 255, 255, 0.2);
  border-radius: 30px;
  padding: 0.6rem 1.2rem;
  font-size: 0.9rem;
  backdrop-filter: blur(10px);
  transition: all 0.3s;
}

.hobby-tag:active {
  transform: scale(1.1);
  background: rgba(255, 255, 255, 0.25);
}

.hobby-emoji {
  font-size: 1.1rem;
  margin-right: 0.3rem;
}
</style>
