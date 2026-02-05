<script setup>
import { ref, onMounted } from 'vue'
import { useAuthStore } from '../stores/auth'
import api from '../services/api'

const authStore = useAuthStore()
const stats = ref({
  apiKeys: 0,
  accounts: 0,
  invoicesThisMonth: 0,
  totalInvoices: 0
})
const recentActivity = ref([])
const loading = ref(true)

onMounted(async () => {
  try {
    // Fetch dashboard stats
    const response = await api.get('/dashboard/stats')
    stats.value = response.data
  } catch (e) {
    console.error('Failed to load dashboard stats')
  }
  loading.value = false
})
</script>

<template>
  <div>
    <div class="mb-8">
      <h1 class="text-2xl font-bold text-gray-900">
        Welcome back, {{ authStore.user?.name || 'User' }}! 👋
      </h1>
      <p class="text-gray-600">Here's an overview of your AFIP API usage.</p>
    </div>
    
    <!-- Stats Grid -->
    <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-6 mb-8">
      <div class="card">
        <div class="flex items-center">
          <div class="p-3 bg-primary-100 rounded-lg">
            <svg class="w-6 h-6 text-primary-600" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 7a2 2 0 012 2m4 0a6 6 0 01-7.743 5.743L11 17H9v2H7v2H4a1 1 0 01-1-1v-2.586a1 1 0 01.293-.707l5.964-5.964A6 6 0 1121 9z"/>
            </svg>
          </div>
          <div class="ml-4">
            <p class="text-sm font-medium text-gray-500">API Keys</p>
            <p class="text-2xl font-bold text-gray-900">{{ stats.apiKeys }}</p>
          </div>
        </div>
      </div>
      
      <div class="card">
        <div class="flex items-center">
          <div class="p-3 bg-green-100 rounded-lg">
            <svg class="w-6 h-6 text-green-600" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 21V5a2 2 0 00-2-2H7a2 2 0 00-2 2v16m14 0h2m-2 0h-5m-9 0H3m2 0h5M9 7h1m-1 4h1m4-4h1m-1 4h1m-5 10v-5a1 1 0 011-1h2a1 1 0 011 1v5m-4 0h4"/>
            </svg>
          </div>
          <div class="ml-4">
            <p class="text-sm font-medium text-gray-500">AFIP Accounts</p>
            <p class="text-2xl font-bold text-gray-900">{{ stats.accounts }}</p>
          </div>
        </div>
      </div>
      
      <div class="card">
        <div class="flex items-center">
          <div class="p-3 bg-yellow-100 rounded-lg">
            <svg class="w-6 h-6 text-yellow-600" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 12h6m-6 4h6m2 5H7a2 2 0 01-2-2V5a2 2 0 012-2h5.586a1 1 0 01.707.293l5.414 5.414a1 1 0 01.293.707V19a2 2 0 01-2 2z"/>
            </svg>
          </div>
          <div class="ml-4">
            <p class="text-sm font-medium text-gray-500">Invoices This Month</p>
            <p class="text-2xl font-bold text-gray-900">{{ stats.invoicesThisMonth }}</p>
          </div>
        </div>
      </div>
      
      <div class="card">
        <div class="flex items-center">
          <div class="p-3 bg-purple-100 rounded-lg">
            <svg class="w-6 h-6 text-purple-600" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 17v-2m3 2v-4m3 4v-6m2 10H7a2 2 0 01-2-2V5a2 2 0 012-2h5.586a1 1 0 01.707.293l5.414 5.414a1 1 0 01.293.707V19a2 2 0 01-2 2z"/>
            </svg>
          </div>
          <div class="ml-4">
            <p class="text-sm font-medium text-gray-500">Total Invoices</p>
            <p class="text-2xl font-bold text-gray-900">{{ stats.totalInvoices }}</p>
          </div>
        </div>
      </div>
    </div>
    
    <!-- Quick Actions -->
    <div class="card mb-8">
      <h2 class="text-lg font-semibold text-gray-900 mb-4">Quick Actions</h2>
      <div class="flex flex-wrap gap-4">
        <router-link to="/api-keys" class="btn btn-primary">
          + New API Key
        </router-link>
        <router-link to="/accounts" class="btn btn-secondary">
          + Add AFIP Account
        </router-link>
        <router-link to="/playground" class="btn btn-secondary">
          🧪 Test Playground
        </router-link>
      </div>
    </div>
    
    <!-- Getting Started -->
    <div class="card">
      <h2 class="text-lg font-semibold text-gray-900 mb-4">Getting Started</h2>
      <div class="space-y-4">
        <div class="flex items-start">
          <div class="flex-shrink-0 w-8 h-8 bg-primary-100 rounded-full flex items-center justify-center text-primary-600 font-bold">1</div>
          <div class="ml-4">
            <h3 class="font-medium text-gray-900">Create an API Key</h3>
            <p class="text-sm text-gray-500">Generate an API key to authenticate your requests.</p>
          </div>
        </div>
        <div class="flex items-start">
          <div class="flex-shrink-0 w-8 h-8 bg-primary-100 rounded-full flex items-center justify-center text-primary-600 font-bold">2</div>
          <div class="ml-4">
            <h3 class="font-medium text-gray-900">Add an AFIP Account</h3>
            <p class="text-sm text-gray-500">Upload your AFIP certificate and key to enable invoicing.</p>
          </div>
        </div>
        <div class="flex items-start">
          <div class="flex-shrink-0 w-8 h-8 bg-primary-100 rounded-full flex items-center justify-center text-primary-600 font-bold">3</div>
          <div class="ml-4">
            <h3 class="font-medium text-gray-900">Test in the Playground</h3>
            <p class="text-sm text-gray-500">Use the playground to test creating invoices before going live.</p>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>
