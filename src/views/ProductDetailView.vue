<script setup>
import AppHeader from '../components/AppHeader.vue'
import AppFooter from '../components/AppFooter.vue'
</script>

<template>
  <AppHeader />

  <section class="page">
    <h1 class="section-title">Aliments disponibles</h1>

    <article class="card detail-card">
      <div class="flower">
        <img src="/images/fleur.png" alt="">
      </div>

      <div class="price">1.5€</div>

      <h2>Pommes invendues</h2>
      <p class="seller">Proposé par chocoha...</p>

      <p class="desc">
        Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua.
      </p>

      <div class="actions">
        <button class="btn btn-pink full-btn">Contacter le vendeur</button>
        <button class="btn btn-green full-btn">Retour à la liste</button>
      </div>
    </article>

    <div class="flower-left">
      <img src="/images/fleur.png" alt="">
    </div>
  </section>

  <AppFooter />
</template>

