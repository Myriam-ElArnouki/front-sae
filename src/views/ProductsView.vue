<script setup>
import { RouterLink } from 'vue-router'
import AppHeader from '../components/AppHeader.vue'
import AppFooter from '../components/AppFooter.vue'
import ProductCard from '../components/ProductCard.vue'

const products = [
  {
    id: 1,
    title: 'Panier de Yaourts Nature',
    description:
      'Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat.',
    price: '1.5€'
  },
  {
    id: 2,
    title: 'Pommes invendues',
    description:
      'Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat.',
    price: '2.5€'
  },
  {
    id: 3,
    title: 'Baguette',
    description:
      'Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat.',
    price: '2.3€'
  },
  {
    id: 4,
    title: 'Panier de Yaourts Nature',
    description:
      'Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat.',
    price: '1.5€'
  }
]
</script>

<template>
  <AppHeader />

  <section class="page products-page">
    <div class="products-banner-wrap">
      <div class="products-banner">
        <span>Aliments disponibles</span>
      </div>
    </div>

    <RouterLink to="/poster" class="post-link btn btn-pink">
      Poster une annonce
    </RouterLink>

    <div class="products-list">
      <ProductCard
        v-for="product in products"
        :key="product.id"
        :product="product"
      />
    </div>

    <img src="/images/fleur.png" alt="" class="profile-flower-bottom" />
  </section>

  <AppFooter />
</template>