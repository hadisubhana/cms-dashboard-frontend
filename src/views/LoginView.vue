<script setup>
import api from '@/services/api'
import { ref } from 'vue'
import { useRouter } from 'vue-router'

const router = useRouter()

const email = ref('')
const password = ref('')

const loading = ref(false)
const errorMessage = ref('')

const handleLogin = async () => {

  loading.value = true
  errorMessage.value = ''

  try {

    const response = await api.post('/login', {
      email: email.value,
      password: password.value
    })

    localStorage.setItem('token', response.data.token)

    router.push('/dashboard')

  } catch (error) {

    errorMessage.value =
      error.response?.data?.message || 'Login failed'

  } finally {

    loading.value = false

  }
}
</script>

<template>
  <div class="container">

    <div class="login-card">

      <h1>CMS Login</h1>

      <p>Please login to continue</p>

      <div v-if="errorMessage" class="error">
        {{ errorMessage }}
      </div>

      <form @submit.prevent="handleLogin">

        <div class="form-group">
          <label>Email</label>

          <input type="email" v-model="email" placeholder="Enter email" />
        </div>

        <div class="form-group">
          <label>Password</label>

          <input type="password" v-model="password" placeholder="Enter password" />
        </div>

        <button type="submit" :disabled="loading">

          {{ loading ? 'Loading...' : 'Login' }}

        </button>

      </form>

    </div>

  </div>
</template>

<style scoped>
.container {
  height: 100vh;
  display: flex;
  justify-content: center;
  align-items: center;
  background: #f5f5f5;
}

.login-card {
  width: 350px;
  background: white;
  padding: 30px;
  border-radius: 10px;
}

h1 {
  margin-bottom: 10px;
}

p {
  margin-bottom: 20px;
  color: gray;
}

.form-group {
  margin-bottom: 15px;
}

label {
  display: block;
  margin-bottom: 5px;
}

input {
  width: 100%;
  padding: 10px;
  border: 1px solid #ddd;
  border-radius: 5px;
}

button {
  width: 100%;
  padding: 12px;
  border: none;
  background: black;
  color: white;
  border-radius: 5px;
  cursor: pointer;
}

.error {
  background: #ffdddd;
  padding: 10px;
  margin-bottom: 15px;
  border-radius: 5px;
}
</style>