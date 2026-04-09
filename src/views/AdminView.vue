<script setup>
import AppHeader from '../components/AppHeader.vue'
import AppFooter from '../components/AppFooter.vue'
</script>

<template>
  <AppHeader />

  <section class="page">
    <h1 class="section-title">Administration RE-SAVE</h1>

    <section class="admin-box card">
      <div class="box-head">
        <h2>UTILISATEURS INSCRITS</h2>
        <span>2</span>
      </div>

      <div class="admin-table">
        <div class="row head">
          <span>Email</span>
          <span>Rôle</span>
          <span>Actions</span>
        </div>

        <div class="row">
          <span>chocohafsa@gmail.com</span>
          <span class="role-stack">
            <em>ROLE_ADMIN</em>
            <em>ROLE_ADMIN</em>
          </span>
          <span>Moi</span>
        </div>

        <div class="row">
          <span>chocohafsa@gmail.com</span>
          <span class="role-stack">
            <em>ROLE_ADMIN</em>
          </span>
          <span>🗑️</span>
        </div>
      </div>
    </section>

    <section class="admin-box card">
      <div class="box-head">
        <h2>TOUS LES PRODUITS</h2>
        <span>4</span>
      </div>

      <div class="admin-table">
        <div class="row head">
          <span>Nom</span>
          <span>Prix</span>
          <span>Actions</span>
        </div>

        <div class="row">
          <span>Panier de Yaourts Nature (x6)</span>
          <span>1.5 €</span>
          <span>Supprimer</span>
        </div>

        <div class="row">
          <span>Pommes invendues</span>
          <span>2.5 €</span>
          <span>Supprimer</span>
        </div>

        <div class="row">
          <span>Crème fraîche</span>
          <span>2.3 €</span>
          <span>Supprimer</span>
        </div>

        <div class="row">
          <span>Baguette</span>
          <span>1.5 €</span>
          <span>Supprimer</span>
        </div>
      </div>
    </section>

    <div class="flower-left">
      <img src="/images/fleur.png" alt="">
    </div>
  </section>

  <AppFooter />
</template>

