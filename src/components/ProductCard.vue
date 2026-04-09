<script setup>
import { RouterLink } from 'vue-router'

defineProps({
  product: {
    type: Object,
    required: true
  }
})
</script>

<template>
  <article class="product-card">
    <div class="product-price">{{ product.price }}</div>

    

    <div class="product-content">
      <h3>{{ product.title }}</h3>
      <p>{{ product.description }}</p>
    </div>

    <div class="product-actions">
      <RouterLink :to="`/produits/${product.id}`" class="product-btn">
        Consulter
      </RouterLink>
      <button class="product-btn" type="button">
        Modifier
      </button>
    </div>
  </article>
</template>