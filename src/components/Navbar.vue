<script setup>
import { useRouter } from 'vue-router'
import api from '../services/api'

const router = useRouter()

const logout = async () => {

  try {

    await api.post('/logout')

  } catch (error) {

    console.log(error)

  } finally {

    localStorage.removeItem('token')

    router.push('/')

  }
}
</script>

<template>

  <div class="navbar">

    <div class="logo">
      CMS Dashboard
    </div>

    <button @click="logout">
      Logout
    </button>

  </div>

</template>

<style scoped>
.navbar {
  height: 60px;
  background: white;
  border-bottom: 1px solid #ddd;

  display: flex;
  justify-content: space-between;
  align-items: center;

  padding: 0 20px;
}

.logo {
  font-weight: bold;
  font-size: 20px;
}

button {
  background: black;
  color: white;
  border: none;
  padding: 10px 15px;
  border-radius: 5px;
  cursor: pointer;
}
</style>