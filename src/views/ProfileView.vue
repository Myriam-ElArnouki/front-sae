<script setup>
import { reactive, ref } from 'vue'
import { RouterLink } from 'vue-router'
import AppHeader from '../components/AppHeader.vue'
import AppFooter from '../components/AppFooter.vue'

const annonces = [
  { id: 1, title: 'Panier de Yaourts Nature (x6)', price: '1.5 €' },
  { id: 2, title: 'Pommes invendues', price: '2.5 €' },
  { id: 3, title: 'Baguettes', price: '1.5 €' }
]

const isEditingProfile = ref(false)

const profile = reactive({
  email: 'chocohafsa@gmail.com',
  phone: '0325252525',
  address: '35 rue du Pasteur\n74019 Paris'
})

const annoncesSection = ref(null)

function scrollToAnnonces() {
  annoncesSection.value?.scrollIntoView({
    behavior: 'smooth',
    block: 'start'
  })
}

function toggleEditProfile() {
  isEditingProfile.value = !isEditingProfile.value
}

function saveProfile() {
  isEditingProfile.value = false
}
</script>

<template>
    <AppHeader />
  
    <section class="page profile-page">
      <div class="profile-top-wrap">
        <aside class="profile-sidebar">
          <h2>Mon Profil</h2>
  
          <nav class="profile-nav">
            <button
              class="profile-nav-link active"
              type="button"
              @click="scrollToAnnonces"
            >
              Mes Annonces
            </button>
  
          </nav>
        </aside>
  
        <div class="profile-main">
          <div class="profile-heading">
            <div class="profile-heading-text">
              <h1>Bonjour, Hafsa!</h1>
              <p>Mon Espace Personnel</p>
            </div>
  
            <img src="/images/fleur.png" alt="" class="profile-flower-top" />
          </div>
  
          <section class="profile-card">
            <div class="profile-avatar-col">
              <div class="profile-avatar">H</div>
            </div>
  
            <div class="profile-content-col">
              <div class="profile-user-head">
                <h3>{{ profile.email }}</h3>
                <p>Membre de la communauté RE-SAVE</p>
              </div>
  
              <div class="profile-info-grid">
                <span class="label">Email</span>
                <div>
                  <input
                    v-if="isEditingProfile"
                    v-model="profile.email"
                    type="email"
                    class="profile-input"
                  />
                  <span v-else>{{ profile.email }}</span>
                </div>
  
                <span class="label">Téléphone</span>
                <div>
                  <input
                    v-if="isEditingProfile"
                    v-model="profile.phone"
                    type="text"
                    class="profile-input"
                  />
                  <span v-else>{{ profile.phone }}</span>
                </div>
  
                <span class="label">Adresse</span>
                <div>
                  <textarea
                    v-if="isEditingProfile"
                    v-model="profile.address"
                    class="profile-textarea"
                  ></textarea>
                  <span v-else class="address-text">{{ profile.address }}</span>
                </div>
  
                <span class="label">Rôles</span>
                <div class="roles">
                  <span class="role-badge">ROLE_ADMIN</span>
                  <span class="role-badge">ROLE_USER</span>
                </div>
              </div>
  
              <div class="profile-card-actions">
                <button
                  v-if="!isEditingProfile"
                  class="btn btn-green"
                  type="button"
                  @click="toggleEditProfile"
                >
                  Modifier mes Infos
                </button>
  
                <button
                  v-else
                  class="btn btn-green"
                  type="button"
                  @click="saveProfile"
                >
                  Enregistrer
                </button>
              </div>
            </div>
          </section>
  
          <div class="logout-wrap">
            <button class="btn btn-pink logout-btn" type="button">
              Se déconnecter
            </button>
          </div>
        </div>
      </div>
  
      <section ref="annoncesSection" class="annonces-card card">
        <h2>MES ANNONCES EN LIGNES</h2>
  
        <div
          v-for="annonce in annonces"
          :key="annonce.id"
          class="annonce-row"
        >
          <RouterLink :to="`/produits/${annonce.id}`" class="annonce-link">
            {{ annonce.title }}
          </RouterLink>
  
          <button class="price-pill" type="button">
            {{ annonce.price }}
          </button>
        </div>
  
        <div class="more-row">
          <button class="more-btn" type="button">•••</button>
        </div>
      </section>
  
      <img src="/images/fleur.png" alt="" class="profile-flower-bottom" />
    </section>
  
    <AppFooter />
  </template>