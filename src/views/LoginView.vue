<script setup>
import { ref } from 'vue'
import { useRouter } from 'vue-router'
import { loginUser } from '../services/auth'
import AppHeader from '../components/AppHeader.vue'
import AppFooter from '../components/AppFooter.vue'

const router = useRouter()

const email = ref('')
const password = ref('')
const errorMessage = ref('')

const handleLogin = async () => {
  errorMessage.value = ''

  try {
    await loginUser(email.value, password.value)
    router.push('/profil')
  } catch (error) {
    errorMessage.value = 'Email ou mot de passe incorrect'
    console.error(error)
  }
}
</script>

<template>
  <AppHeader />

  <section class="page">
    <div class="ribbon">
      <span>Veuillez vous connecter</span>
    </div>

    <div class="card form-box">
      <div class="form-group">
        <label>Email</label>
        <input v-model="email" class="input" type="email" />
      </div>

      <div class="form-group">
        <label>Mot de passe</label>
        <input v-model="password" class="input" type="password" />
      </div>

      <p v-if="errorMessage">{{ errorMessage }}</p>

      <div class="login-actions">
        <button class="btn btn-green" type="button" @click="handleLogin">
          Se connecter
        </button>
      </div>
    </div>
  </section>

  <AppFooter />
</template>