<script setup>
import { profile } from '../data/profile'
</script>

<template>
  <div class="slide slide-about">
    <div class="section-title">关于我</div>
    <div class="info-grid">
      <div class="info-item" v-for="item in profile.info" :key="item.label">
        <div class="label">{{ item.label }}</div>
        <div class="value">{{ item.value }}</div>
      </div>
    </div>
    <div class="bio">{{ profile.bio }}</div>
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

.slide-about {
  background: linear-gradient(135deg, #0f3460 0%, #533483 100%);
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

.info-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 1rem;
  width: 100%;
  max-width: 320px;
}

.info-item {
  background: rgba(255, 255, 255, 0.08);
  border-radius: 16px;
  padding: 1rem;
  text-align: center;
  backdrop-filter: blur(10px);
}

.info-item .label {
  font-size: 0.75rem;
  color: rgba(255, 255, 255, 0.4);
  margin-bottom: 0.3rem;
}

.info-item .value {
  font-size: 1rem;
  font-weight: 600;
}

.bio {
  background: rgba(255, 255, 255, 0.08);
  border-radius: 16px;
  padding: 1.2rem;
  margin-top: 1.2rem;
  width: 100%;
  max-width: 320px;
  font-size: 0.9rem;
  line-height: 1.7;
  color: rgba(255, 255, 255, 0.8);
  backdrop-filter: blur(10px);
}
</style>
