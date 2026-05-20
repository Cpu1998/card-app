<script setup>
import { ref, computed } from 'vue'
import CoverSlide from './components/CoverSlide.vue'
import AboutSlide from './components/AboutSlide.vue'
import HobbySlide from './components/HobbySlide.vue'
import WishSlide from './components/WishSlide.vue'
import ContactSlide from './components/ContactSlide.vue'

const current = ref(0)
const slides = [CoverSlide, AboutSlide, HobbySlide, WishSlide, ContactSlide]
const total = slides.length
const touching = ref(false)
const startX = ref(0)

const offset = computed(() => -current.value * 100)

function goTo(index) {
  if (index < 0 || index >= total) return
  current.value = index
}

function onTouchStart(e) {
  startX.value = e.touches[0].clientX
  touching.value = true
}

function onTouchEnd(e) {
  if (!touching.value) return
  const diff = startX.value - e.changedTouches[0].clientX
  if (Math.abs(diff) > 50) {
    goTo(current.value + (diff > 0 ? 1 : -1))
  }
  touching.value = false
}

function onKeydown(e) {
  if (e.key === 'ArrowLeft') goTo(current.value - 1)
  if (e.key === 'ArrowRight') goTo(current.value + 1)
}
</script>

<template>
  <div
    class="slides"
    :style="{ transform: `translateX(${offset}vw)` }"
    @touchstart="onTouchStart"
    @touchend="onTouchEnd"
    tabindex="0"
    @keydown="onKeydown"
  >
    <component :is="slide" v-for="(slide, i) in slides" :key="i" />
  </div>

  <div class="swipe-hint">← 左右滑动切换 →</div>

  <div class="nav-dots">
    <div
      v-for="i in total"
      :key="i"
      class="dot"
      :class="{ active: i - 1 === current }"
      @click="goTo(i - 1)"
    />
  </div>
</template>

<style scoped>
.slides {
  display: flex;
  height: 100vh;
  transition: transform 0.5s cubic-bezier(0.25, 0.46, 0.45, 0.94);
  will-change: transform;
  outline: none;
}

.nav-dots {
  position: fixed;
  bottom: 2rem;
  left: 50%;
  transform: translateX(-50%);
  display: flex;
  gap: 8px;
  z-index: 10;
}

.dot {
  width: 8px;
  height: 8px;
  border-radius: 4px;
  background: rgba(255, 255, 255, 0.3);
  transition: all 0.3s;
  cursor: pointer;
}

.dot.active {
  width: 24px;
  background: #667eea;
}

.swipe-hint {
  position: fixed;
  bottom: 3.5rem;
  left: 50%;
  transform: translateX(-50%);
  font-size: 0.75rem;
  color: rgba(255, 255, 255, 0.3);
  animation: fadeInOut 2s infinite;
  white-space: nowrap;
}

@keyframes fadeInOut {
  0%, 100% { opacity: 0.3; }
  50% { opacity: 0.7; }
}
</style>
