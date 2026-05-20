<script setup>
import { ref } from 'vue'
import { profile } from '../data/profile'

const activeHobby = ref(null)

function openDetail(hobby) {
  activeHobby.value = hobby
}

function closeDetail() {
  activeHobby.value = null
}
</script>

<template>
  <div class="slide slide-hobbies">
    <div class="section-title">兴趣爱好</div>
    <div class="hobby-grid">
      <div
        class="hobby-tag"
        v-for="h in profile.hobbies"
        :key="h.name"
        @click="openDetail(h)"
      >
        <span class="hobby-emoji">{{ h.emoji }}</span>{{ h.name }}
      </div>
    </div>

    <Teleport to="body">
      <Transition name="hobby-fade">
        <div class="hobby-overlay" v-if="activeHobby" @click.self="closeDetail">
          <div class="hobby-detail-card" @click.stop>
            <div class="hobby-detail-header">
              <span class="hobby-detail-emoji">{{ activeHobby.emoji }}</span>
              <span class="hobby-detail-name">{{ activeHobby.name }}</span>
            </div>
            <div class="hobby-detail-body" v-html="activeHobby.detail"></div>
            <button class="hobby-detail-close" @click="closeDetail">知道了</button>
          </div>
        </div>
      </Transition>
    </Teleport>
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
  cursor: pointer;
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

<style>
.hobby-overlay {
  position: fixed;
  inset: 0;
  background: rgba(0, 0, 0, 0.5);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 100;
  backdrop-filter: blur(4px);
}

.hobby-detail-card {
  background: rgba(255, 255, 255, 0.12);
  border: 1px solid rgba(255, 255, 255, 0.2);
  border-radius: 20px;
  padding: 2rem 1.5rem;
  max-width: 340px;
  width: 85%;
  max-height: 80vh;
  backdrop-filter: blur(20px);
  text-align: center;
  overflow-y: auto;
}

.hobby-detail-header {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 0.5rem;
  margin-bottom: 1rem;
}

.hobby-detail-emoji {
  font-size: 2rem;
}

.hobby-detail-name {
  font-size: 1.3rem;
  font-weight: 700;
}

.hobby-detail-body {
  font-size: 0.9rem;
  line-height: 1.7;
  color: rgba(255, 255, 255, 0.85);
  margin-bottom: 1.5rem;
  text-align: left;
}

.hobby-detail-body p {
  margin: 0.5rem 0;
}

.hobby-detail-body strong {
  color: #fff;
}

.hobby-detail-body ul {
  margin: 0.5rem 0;
  padding-left: 1.2rem;
}

.hobby-detail-body li {
  margin: 0.3rem 0;
}

.hobby-detail-body img {
  width: 100%;
  border-radius: 12px;
  margin: 0.8rem 0;
  display: block;
}

.hobby-detail-body a {
  color: #667eea;
}

.hobby-detail-close {
  background: rgba(255, 255, 255, 0.2);
  border: 1px solid rgba(255, 255, 255, 0.3);
  border-radius: 20px;
  color: #fff;
  padding: 0.5rem 1.8rem;
  font-size: 0.85rem;
  cursor: pointer;
  transition: all 0.3s;
}

.hobby-detail-close:active {
  background: rgba(255, 255, 255, 0.35);
  transform: scale(0.95);
}

.hobby-fade-enter-active,
.hobby-fade-leave-active {
  transition: opacity 0.25s ease;
}

.hobby-fade-enter-active .hobby-detail-card,
.hobby-fade-leave-active .hobby-detail-card {
  transition: transform 0.25s ease;
}

.hobby-fade-enter-from,
.hobby-fade-leave-to {
  opacity: 0;
}

.hobby-fade-enter-from .hobby-detail-card {
  transform: scale(0.85);
}

.hobby-fade-leave-to .hobby-detail-card {
  transform: scale(0.85);
}
</style>
