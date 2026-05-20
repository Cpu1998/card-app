<script setup>
import { profile } from '../data/profile'
</script>

<template>
  <div class="slide slide-contact">
    <div class="section-title">认识一下？</div>
    <div class="qr-placeholder">
      微信二维码<br>（替换为你的二维码图片）
    </div>
    <div class="contact-hint">
      扫码加微信，期待与你相遇 ✨
      <div class="wechat-id">WeChat: {{ profile.wechat }}</div>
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

.slide-contact {
  background: linear-gradient(135deg, #1a1a2e 0%, #16213e 100%);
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

.qr-placeholder {
  width: 180px;
  height: 180px;
  background: #fff;
  border-radius: 16px;
  display: flex;
  align-items: center;
  justify-content: center;
  margin-bottom: 1.5rem;
  color: #333;
  font-size: 0.85rem;
  text-align: center;
  padding: 1rem;
}

.contact-hint {
  font-size: 1rem;
  color: rgba(255, 255, 255, 0.6);
  text-align: center;
  line-height: 1.8;
}

.wechat-id {
  font-size: 1.3rem;
  font-weight: 700;
  color: #667eea;
  margin-top: 0.5rem;
  letter-spacing: 1px;
}
</style>
