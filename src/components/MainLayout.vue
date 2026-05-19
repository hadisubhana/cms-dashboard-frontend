<script setup>
import Navbar from './Navbar.vue'
import Sidebar from './Sidebar.vue'
</script>

<template>

  <div class="layout">

    <Sidebar />

    <div class="main">

      <Navbar />

      <div class="content">

        <slot />

      </div>

    </div>

  </div>

</template>

<style scoped>
.layout {
  display: flex;
}

.main {
  flex: 1;
  background: #f5f5f5;
  min-height: 100vh;
}

.content {
  padding: 20px;
}
</style>