<script setup>
import AppHeader from '../components/AppHeader.vue'
import AppFooter from '../components/AppFooter.vue'
</script>

<template>
  <AppHeader />

  <section class="page">
    <div class="ribbon">
      <span>Poster une nouvelle annonce</span>
    </div>

    <div class="card form-box">
      <div class="form-group">
        <label>Nom de l'aliment</label>
        <input class="input" type="text" placeholder="Ex: Panier de légumes, Baguettes...">
      </div>

      <div class="form-group">
        <label>Description / état de conservation</label>
        <textarea class="textarea" placeholder="Précisez si c'est à consommer rapidement !"></textarea>
      </div>

      <div class="price-line">
        <div class="form-group price-field">
          <label>Prix</label>
          <input class="input" type="text">
        </div>
        <span class="euro">€</span>
      </div>

      <div class="center-btn">
        <button class="btn btn-pink">Valider l'annonce</button>
      </div>
    </div>

    <div class="back-btn-wrap">
      <button class="btn btn-green">Retour à la liste</button>
    </div>

    <div class="flower-bottom">
      <img src="/images/fleur.png" alt="">
    </div>
  </section>

  <AppFooter />
</template>

