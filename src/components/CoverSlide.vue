<script setup>
import { profile } from '../data/profile'
</script>

<template>
  <div class="slide slide-cover">
    <div class="avatar">{{ profile.avatar }}</div>
    <div class="cover-name">{{ profile.name }}</div>
    <div class="cover-tagline">{{ profile.tagline }}</div>
    <div class="cover-stats">
      <div v-for="s in profile.stats" :key="s.value">
        <span>{{ s.value }}</span> {{ s.label }}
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

.slide-cover {
  background: linear-gradient(135deg, #1a1a2e 0%, #16213e 50%, #0f3460 100%);
}

.avatar {
  width: 140px;
  height: 140px;
  border-radius: 50%;
  border: 3px solid rgba(255, 255, 255, 0.3);
  background: linear-gradient(135deg, #667eea, #764ba2);
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 3.5rem;
  margin-bottom: 1.5rem;
  box-shadow: 0 8px 32px rgba(102, 126, 234, 0.3);
}

.cover-name {
  font-size: 2rem;
  font-weight: 700;
  margin-bottom: 0.5rem;
  letter-spacing: 2px;
}

.cover-tagline {
  font-size: 1rem;
  color: rgba(255, 255, 255, 0.6);
  background: rgba(255, 255, 255, 0.1);
  padding: 0.4rem 1.2rem;
  border-radius: 20px;
  margin-bottom: 1.5rem;
}

.cover-stats {
  display: flex;
  gap: 2rem;
  font-size: 0.9rem;
  color: rgba(255, 255, 255, 0.5);
}

.cover-stats span {
  color: #667eea;
  font-weight: 600;
}
</style>
