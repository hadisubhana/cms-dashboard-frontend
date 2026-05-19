<script setup>
import { ref, onMounted } from 'vue'
import api from '@/services/api'
import MainLayout from '@/components/MainLayout.vue'
import Toast from '@/components/Toast.vue'

const categories = ref([])
const form = ref({
  name: ''
})

const editingId = ref(null)
const loading = ref(false)
const search = ref('')
const pagination = ref({})

const toast = ref({
  show: false,
  message: '',
  type: 'success'
})

const getCategories = async (page = 1) => {

  loading.value = true

  try {

    const response = await api.get('/categories', {
      params: {
        search: search.value,
        page: page
      }
    })

    categories.value = response.data.data

    pagination.value = response.data

  } catch (error) {

    console.log(error)

  } finally {

    loading.value = false

  }
}

const submitCategory = async () => {

  try {

    if (editingId.value) {

      await api.put(`/categories/${editingId.value}`, form.value)

      showToast('Category updated successfully')

    } else {

      await api.post('/categories', form.value)

      showToast('Category created successfully')

    }

    form.value.name = ''

    editingId.value = null

    getCategories()

  } catch (error) {

    showToast(
      error.response?.data?.message || 'Failed to delete category',
      'error'
    )

    console.log(error)

  }
}

const editCategory = (category) => {

  editingId.value = category.id

  form.value.name = category.name
}

const deleteCategory = async (id) => {

  const confirmed = confirm('Delete this category?')

  if (!confirmed) return

  try {

    await api.delete(`/categories/${id}`)

    showToast('Category deleted successfully')

    getCategories()

  } catch (error) {

    showToast(
      error.response?.data?.message || 'Failed to delete category',
      'error'
    )

    console.log(error)

  }
}

const resetForm = () => {

  editingId.value = null

  form.value.name = ''
}

const showToast = (message, type = 'success') => {

  toast.value = {
    show: true,
    message,
    type
  }

  setTimeout(() => {

    toast.value.show = false

  }, 3000)
}

onMounted(() => {

  getCategories()

})
</script>

<template>
  <MainLayout>

    <Toast v-if="toast.show" :message="toast.message" :type="toast.type" />

    <div class="container">

      <div class="topbar">

        <h1>Category Management</h1>

      </div>

      <div class="card">

        <form @submit.prevent="submitCategory">

          <input type="text" v-model="form.name" placeholder="Category name" />

          <div class="button-group">

            <button type="submit">

              {{ editingId ? 'Update' : 'Create' }}

            </button>

            <button type="button" class="cancel-btn" @click="resetForm">
              Clear
            </button>

          </div>

        </form>

      </div>

      <div v-if="loading" class="loading">
        Loading data...
      </div>

      <div class="card" v-else>

        <div class="search-box">
          <input type="text" v-model="search" placeholder="Search category..." @keyup="getCategories()" />

          <button @click="getCategories()">
            Search
          </button>
        </div>

        <table>

          <thead>
            <tr>
              <th>ID</th>
              <th>Name</th>
              <th>Slug</th>
              <th>Action</th>
            </tr>
          </thead>

          <tbody v-if="categories.length > 0">

            <tr v-for="category in categories" :key="category.id">

              <td>{{ category.id }}</td>
              <td>{{ category.name }}</td>
              <td>{{ category.slug }}</td>

              <td>

                <button class="edit-btn" @click="editCategory(category)">
                  Edit
                </button>

                <button class="delete-btn" @click="deleteCategory(category.id)">
                  Delete
                </button>

              </td>

            </tr>

          </tbody>

          <tbody v-else>
            <tr>
              <td colspan="5" class="empty-state">

                No posts available

              </td>
            </tr>
          </tbody>

        </table>

        <div class="pagination" v-if="categories.length > 0">

          <button :disabled="!pagination.prev_page_url" @click="getCategories(pagination.current_page - 1)">
            Prev
          </button>

          <span>
            Page {{ pagination.current_page }}
            of
            {{ pagination.last_page }}
          </span>

          <button :disabled="!pagination.next_page_url" @click="getCategories(pagination.current_page + 1)">
            Next
          </button>

        </div>

      </div>

    </div>
  </MainLayout>
</template>

<style scoped>
.container {
  min-height: 100vh;
  background: #f5f5f5;
  padding: 30px;
}

.topbar {
  margin-bottom: 20px;
}

.card {
  background: white;
  padding: 20px;
  border-radius: 10px;
  margin-bottom: 20px;
}

form {
  display: flex;
  gap: 10px;
}

input {
  flex: 1;
  padding: 10px;
}

button {
  padding: 10px 15px;
  border: none;
  color: white;
  border-radius: 5px;
  cursor: pointer;
  background: black;
}

.edit-btn {
  background: orange;
  margin-right: 5px;
}

.delete-btn {
  background: red;
}

table {
  width: 100%;
  border-collapse: collapse;
}

th,
td {
  padding: 12px;
  border-bottom: 1px solid #ddd;
  text-align: left;
}

.loading {
  text-align: center;
  padding: 30px;
  font-size: 18px;
}

.search-box {
  display: flex;
  justify-content: flex-end;
  gap: 10px;
  margin-bottom: 20px;
}

.search-box input {
  flex: none;
}

.pagination {
  display: flex;
  justify-content: center;
  align-items: center;
  gap: 10px;
  margin-top: 20px;
}

.empty-state {
  text-align: center;
  padding: 30px;
  color: gray;
}
.button-group {
  display: flex;
  gap: 10px;
}
.cancel-btn {
  background: gray;
}
</style>