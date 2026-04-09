<script setup>
import { RouterLink } from 'vue-router'
</script>

<template>
  <header class="header">
    <nav class="top-nav">
      <RouterLink to="/profil">Profil</RouterLink>
      <RouterLink to="/produits">Produits</RouterLink>

      <RouterLink to="/" class="logo-link">
        <img src="/images/logo.png" alt="RE-SAVE" class="logo">
      </RouterLink>

      <RouterLink to="/admin">Administration</RouterLink>
      <RouterLink to="/connexion">Connexion</RouterLink>
    </nav>

    <div class="bottom-nav">
      <button class="menu-btn">☰</button>

      <div class="search-wrapper">
        <input type="text" placeholder="Rechercher..." />
      </div>

      <button class="cart-btn"><img src="/images/cart.png" /></button>
    </div>
  </header>
</template>

