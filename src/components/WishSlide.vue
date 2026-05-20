<script setup>
import { profile } from '../data/profile'
</script>

<template>
  <div class="slide slide-looking">
    <div class="section-title">期待的你</div>
    <div class="wish-list">
      <div class="wish-item" v-for="w in profile.wishes" :key="w.icon">
        <div class="wish-icon">{{ w.icon }}</div>
        <div class="wish-text">{{ w.text }}</div>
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

.slide-looking {
  background: linear-gradient(135deg, #ff6b6b 0%, #feca57 100%);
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

.wish-list {
  width: 100%;
  max-width: 320px;
  display: flex;
  flex-direction: column;
  gap: 0.8rem;
}

.wish-item {
  display: flex;
  align-items: center;
  gap: 1rem;
  background: rgba(255, 255, 255, 0.15);
  border-radius: 16px;
  padding: 1rem 1.2rem;
  backdrop-filter: blur(10px);
}

.wish-icon {
  font-size: 1.5rem;
}

.wish-text {
  font-size: 0.95rem;
  line-height: 1.5;
}
</style>
