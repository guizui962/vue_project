<template>
  <section class="hero">
    <div class="container">
      <h1>全民反诈，从我做起</h1>
      <p class="subtitle">识骗防骗不转账，陌生链接不点开，疑似骗局速报警</p>
      <div class="cta-group">
        <a class="btn primary" href="#tips">快速了解识别技巧</a>
        <a class="btn" href="#help">遇到诈骗如何求助</a>
      </div>
    </div>
  </section>
</template>

<script setup lang="ts">
</script>

<style scoped>
.hero {
  background: linear-gradient(135deg, #0ea5e9, #22c55e);
  color: #fff;
  padding: 64px 16px;
}
.container {
  max-width: 960px;
  margin: 0 auto;
  text-align: center;
}
h1 {
  font-size: 2.2rem;
  line-height: 1.25;
  margin: 0 0 12px;
}
.subtitle {
  margin: 0 auto 24px;
  font-size: 1rem;
  opacity: 0.95;
}
.cta-group {
  display: flex;
  gap: 12px;
  justify-content: center;
  flex-wrap: wrap;
}
.btn {
  display: inline-block;
  padding: 10px 16px;
  border-radius: 8px;
  background: rgba(255, 255, 255, 0.15);
  color: #fff;
  text-decoration: none;
  transition: background 0.2s ease;
}
.btn:hover {
  background: rgba(255, 255, 255, 0.25);
}
.btn.primary {
  background: #111827;
}
.btn.primary:hover {
  background: #0b1220;
}
@media (max-width: 640px) {
  h1 { font-size: 1.8rem; }
}
</style>

