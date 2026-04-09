<script setup>
import { RouterLink } from 'vue-router'
</script>

<template>
  <section class="home">
    <div class="home-inner">
      <img src="/images/logo.png" alt="RE-SAVE" class="home-logo">

      <p class="tagline">Pensez commun, mangez malin.</p>

      <img src="/images/illustration-home.png" alt="Illustration RE-SAVE" class="hero-illu">

      <RouterLink to="/produits" class="discover-btn">
        DÉCOUVRIR
      </RouterLink>

      <div class="arrows">
        <span>↓</span>
        <span>↓</span>
      </div>
    </div>
  </section>
</template>

