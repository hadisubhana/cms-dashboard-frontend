<script setup>
import { RouterLink } from 'vue-router'
</script>

<template>

  <div class="sidebar">

    <h2>Menu</h2>

    <RouterLink to="/dashboard">
      Dashboard
    </RouterLink>

    <RouterLink to="/categories">
      Categories
    </RouterLink>

    <RouterLink to="/posts">
      Posts
    </RouterLink>

  </div>

</template>

<style scoped>

.sidebar {
  width: 220px;
  min-height: 100vh;
  background: #111827;
  padding: 20px;

  display: flex;
  flex-direction: column;
}

h2 {
  color: white;
  margin-bottom: 30px;
}

a {
  color: white;
  text-decoration: none;
  margin-bottom: 15px;
  padding: 10px;
  border-radius: 5px;
}

a:hover {
  background: #1f2937;
}

</style>