<script setup lang="ts">
import Hero from '@/components/Hero.vue';
import ScamTypes from '@/components/ScamTypes.vue';
import Tips from '@/components/Tips.vue';
import HelpInfo from '@/components/HelpInfo.vue';
import SiteFooter from '@/components/SiteFooter.vue';
</script>

<template>
  <h1>Hello World</h1>
  <div class="page">
    <Hero />
    <main class="main">
      <ScamTypes />
      <Tips />
      <HelpInfo />
    </main>
    <SiteFooter />
  </div>
  
</template>

<style scoped>
.page { background: #ffffff; color: #111827; }
.main { display: block; }
</style>
