<script setup>
import { RouterView } from 'vue-router'
import { useAuthStore } from './stores/auth'
import Sidebar from './components/Sidebar.vue'

const authStore = useAuthStore()
</script>

<template>
  <div class="min-h-screen bg-gray-50">
    <div v-if="authStore.isAuthenticated" class="flex">
      <Sidebar />
      <main class="flex-1 p-8">
        <RouterView />
      </main>
    </div>
    <div v-else>
      <RouterView />
    </div>
  </div>
</template>
