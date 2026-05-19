<script setup>
import { ref, onMounted } from 'vue'
import api from '@/services/api'
import MainLayout from '@/components/MainLayout.vue'
import Toast from '@/components/Toast.vue'

const posts = ref([])
const categories = ref([])

const editingId = ref(null)

const form = ref({
  category_id: '',
  title: '',
  content: ''
})

const loading = ref(false)
const search = ref('')
const pagination = ref({})
const selectedPost = ref(null)

const toast = ref({
  show: false,
  message: '',
  type: 'success'
})

const getPosts = async (page = 1) => {

  loading.value = true

  try {

    const response = await api.get('/posts', {
      params: {
        search: search.value,
        page: page
      }
    })

    posts.value = response.data.data
    pagination.value = response.data

  } catch (error) {

    console.log(error)

  } finally {

    loading.value = false

  }
}

const getCategories = async () => {

  try {

    const response = await api.get('/categories')

    categories.value = response.data.data

  } catch (error) {

    console.log(error)

  }
}

const submitPost = async () => {

  try {

    if (editingId.value) {

      await api.put(`/posts/${editingId.value}`, form.value)

      showToast('Post updated successfully')

    } else {

      await api.post('/posts', form.value)

      showToast('Post created successfully')
    }

    resetForm()

    getPosts()

  } catch (error) {

    showToast(
      error.response?.data?.message || 'Failed to delete post',
      'error'
    )

    console.log(error)

  }
}

const editPost = (post) => {

  editingId.value = post.id

  form.value = {
    category_id: post.category_id,
    title: post.title,
    content: post.content
  }
}

const deletePost = async (id) => {

  const confirmed = confirm('Delete this post?')

  if (!confirmed) return

  try {

    await api.delete(`/posts/${id}`)

    showToast('Post deleted successfully')

    getPosts()

  } catch (error) {

    showToast(
      error.response?.data?.message || 'Failed to delete post',
      'error'
    )

    console.log(error)

  }
}

const resetForm = () => {

  editingId.value = null

  form.value = {
    category_id: '',
    title: '',
    content: ''
  }
}

const showPost = (post) => {

  selectedPost.value = post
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

  getPosts()
  getCategories()

})
</script>

<template>

  <Toast v-if="toast.show" :message="toast.message" :type="toast.type" />

  <MainLayout>
    <div class="container">

      <div class="topbar">
        <h1>Post Management</h1>
      </div>

      <div class="card">

        <form @submit.prevent="submitPost">

          <select v-model="form.category_id">

            <option value="">Select Category</option>

            <option v-for="category in categories" :key="category.id" :value="category.id">
              {{ category.name }}
            </option>

          </select>

          <input type="text" v-model="form.title" placeholder="Post title" />

          <textarea v-model="form.content" placeholder="Post content"></textarea>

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
          <input type="text" v-model="search" placeholder="Search posts..." @keyup="getPosts()" />

          <button @click="getPosts()">
            Search
          </button>
        </div>

        <table>

          <thead>

            <tr>
              <th>ID</th>
              <th>Category</th>
              <th>Title</th>
              <th>Author</th>
              <th>Action</th>
            </tr>

          </thead>

          <tbody v-if="posts.length > 0">

            <tr v-for="post in posts" :key="post.id">

              <td>{{ post.id }}</td>
              <td>{{ post.category?.name }}</td>
              <td>{{ post.title }}</td>
              <td>{{ post.user?.name }}</td>

              <td>

                <button class="show-btn" @click="showPost(post)">
                  Show
                </button>

                <button class="edit-btn" @click="editPost(post)">
                  Edit
                </button>

                <button class="delete-btn" @click="deletePost(post.id)">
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

        <div class="pagination" v-if="posts.length > 0">

          <button :disabled="!pagination.prev_page_url" @click="getPosts(pagination.current_page - 1)">
            Prev
          </button>

          <span>
            Page {{ pagination.current_page }}
            of
            {{ pagination.last_page }}
          </span>

          <button :disabled="!pagination.next_page_url" @click="getPosts(pagination.current_page + 1)">
            Next
          </button>

        </div>

      </div>

    </div>
  </MainLayout>

  <div v-if="selectedPost" class="modal-overlay">

    <div class="modal">

      <h2>{{ selectedPost.title }}</h2>

      <p>
        <strong>Category:</strong>
        {{ selectedPost.category?.name }}
      </p>

      <p>
        <strong>Author:</strong>
        {{ selectedPost.user?.name }}
      </p>

      <div class="content-box">

        {{ selectedPost.content }}

      </div>

      <button @click="selectedPost = null">
        Close
      </button>

    </div>

  </div>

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
  flex-direction: column;
  gap: 10px;
}

input,
textarea,
select {
  padding: 10px;
}

textarea {
  min-height: 120px;
}

button {
  padding: 10px;
  border: none;
  border-radius: 5px;
  color: white;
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

.search-box {
  display: flex;
  justify-content: flex-end;
  gap: 10px;
  margin-bottom: 20px;
}

.pagination {
  display: flex;
  justify-content: center;
  align-items: center;
  gap: 10px;
  margin-top: 20px;
}

.show-btn {
  background: #2563eb;
  margin-right: 5px;
}

.modal-overlay {
  position: fixed;
  top: 0;
  left: 0;

  width: 100%;
  height: 100%;

  background: rgba(0, 0, 0, 0.5);

  display: flex;
  justify-content: center;
  align-items: center;
}

.modal {
  width: 600px;
  background: white;
  padding: 20px;
  border-radius: 10px;
}

.content-box {
  margin: 20px 0;
  padding: 15px;
  background: #f5f5f5;
  border-radius: 5px;
  white-space: pre-line;
}

.loading {
  text-align: center;
  padding: 30px;
  font-size: 18px;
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