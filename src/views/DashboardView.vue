<script setup>
import { ref, onMounted } from 'vue'
import { useRouter } from 'vue-router'
import api from '@/services/api'
import MainLayout from '@/components/MainLayout.vue'

const router = useRouter()

const user = ref(null)

const getUser = async () => {

  try {

    const response = await api.get('/me')

    user.value = response.data

  } catch (error) {

    localStorage.removeItem('token')

    router.push('/')

  }
}

onMounted(() => {

  getUser()

})
</script>

<template>

  <MainLayout>

    <h1>Dashboard</h1>

    <div class="card">

      <h3>Welcome to CMS Dashboard</h3>

      <p>Laravel API + Vue.js</p>

    </div>

  </MainLayout>

</template>

<style scoped>
.card {
  background: white;
  padding: 20px;
  border-radius: 10px;
}
</style>