<script setup>
import { ref, onMounted } from 'vue'
import api from '../services/api'

const apiKeys = ref([])
const loading = ref(true)
const showCreateModal = ref(false)
const newKeyName = ref('')
const newKeyPermissions = ref(['read', 'write'])
const createdKey = ref(null)
const error = ref('')

const fetchApiKeys = async () => {
  try {
    const response = await api.get('/api-keys')
    apiKeys.value = response.data.apiKeys || []
  } catch (e) {
    console.error('Failed to fetch API keys')
  }
  loading.value = false
}

const createApiKey = async () => {
  error.value = ''
  try {
    const response = await api.post('/api-keys', {
      name: newKeyName.value,
      permissions: newKeyPermissions.value
    })
    createdKey.value = response.data.key
    await fetchApiKeys()
    newKeyName.value = ''
  } catch (e) {
    error.value = e.response?.data?.error || 'Failed to create API key'
  }
}

const revokeApiKey = async (keyId) => {
  if (!confirm('Are you sure you want to revoke this API key? This action cannot be undone.')) return
  
  try {
    await api.delete(`/api-keys/${keyId}`)
    await fetchApiKeys()
  } catch (e) {
    alert('Failed to revoke API key')
  }
}

const copyToClipboard = (text) => {
  navigator.clipboard.writeText(text)
  alert('Copied to clipboard!')
}

onMounted(fetchApiKeys)
</script>

<template>
  <div>
    <div class="flex justify-between items-center mb-8">
      <div>
        <h1 class="text-2xl font-bold text-gray-900">API Keys</h1>
        <p class="text-gray-600">Manage your API keys for authentication.</p>
      </div>
      <button @click="showCreateModal = true" class="btn btn-primary">
        + Create API Key
      </button>
    </div>
    
    <!-- API Keys List -->
    <div class="card">
      <div v-if="loading" class="text-center py-8 text-gray-500">
        Loading...
      </div>
      
      <div v-else-if="apiKeys.length === 0" class="text-center py-8">
        <div class="text-gray-400 mb-4">
          <svg class="w-16 h-16 mx-auto" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 7a2 2 0 012 2m4 0a6 6 0 01-7.743 5.743L11 17H9v2H7v2H4a1 1 0 01-1-1v-2.586a1 1 0 01.293-.707l5.964-5.964A6 6 0 1121 9z"/>
          </svg>
        </div>
        <h3 class="text-lg font-medium text-gray-900 mb-2">No API Keys</h3>
        <p class="text-gray-500 mb-4">Create your first API key to start using the API.</p>
        <button @click="showCreateModal = true" class="btn btn-primary">
          Create API Key
        </button>
      </div>
      
      <table v-else class="min-w-full">
        <thead>
          <tr class="border-b border-gray-200">
            <th class="text-left py-3 px-4 text-sm font-medium text-gray-500">Name</th>
            <th class="text-left py-3 px-4 text-sm font-medium text-gray-500">Key</th>
            <th class="text-left py-3 px-4 text-sm font-medium text-gray-500">Permissions</th>
            <th class="text-left py-3 px-4 text-sm font-medium text-gray-500">Created</th>
            <th class="text-left py-3 px-4 text-sm font-medium text-gray-500">Last Used</th>
            <th class="text-right py-3 px-4 text-sm font-medium text-gray-500">Actions</th>
          </tr>
        </thead>
        <tbody>
          <tr v-for="key in apiKeys" :key="key.id" class="border-b border-gray-100">
            <td class="py-3 px-4 font-medium text-gray-900">{{ key.name }}</td>
            <td class="py-3 px-4">
              <code class="text-sm bg-gray-100 px-2 py-1 rounded">{{ key.prefix }}...{{ key.suffix }}</code>
            </td>
            <td class="py-3 px-4">
              <span v-for="perm in key.permissions" :key="perm" 
                    class="inline-flex items-center px-2 py-0.5 rounded text-xs font-medium bg-primary-100 text-primary-800 mr-1">
                {{ perm }}
              </span>
            </td>
            <td class="py-3 px-4 text-sm text-gray-500">{{ new Date(key.createdAt).toLocaleDateString() }}</td>
            <td class="py-3 px-4 text-sm text-gray-500">{{ key.lastUsed ? new Date(key.lastUsed).toLocaleDateString() : 'Never' }}</td>
            <td class="py-3 px-4 text-right">
              <button @click="revokeApiKey(key.id)" class="text-red-600 hover:text-red-800 text-sm font-medium">
                Revoke
              </button>
            </td>
          </tr>
        </tbody>
      </table>
    </div>
    
    <!-- Create Modal -->
    <div v-if="showCreateModal" class="fixed inset-0 bg-black bg-opacity-50 flex items-center justify-center z-50">
      <div class="bg-white rounded-xl shadow-xl max-w-md w-full mx-4 p-6">
        <h2 class="text-xl font-bold text-gray-900 mb-4">Create API Key</h2>
        
        <div v-if="createdKey" class="mb-4">
          <div class="bg-green-50 border border-green-200 rounded-lg p-4 mb-4">
            <p class="text-sm text-green-800 mb-2">
              <strong>Success!</strong> Make sure to copy your API key now. You won't be able to see it again!
            </p>
            <div class="flex items-center gap-2">
              <code class="flex-1 text-sm bg-white px-3 py-2 rounded border break-all">{{ createdKey }}</code>
              <button @click="copyToClipboard(createdKey)" class="btn btn-primary text-sm">
                Copy
              </button>
            </div>
          </div>
          <button @click="showCreateModal = false; createdKey = null" class="btn btn-secondary w-full">
            Done
          </button>
        </div>
        
        <form v-else @submit.prevent="createApiKey">
          <div v-if="error" class="bg-red-50 border border-red-200 text-red-700 px-4 py-3 rounded-lg mb-4">
            {{ error }}
          </div>
          
          <div class="mb-4">
            <label class="label">Key Name</label>
            <input v-model="newKeyName" type="text" class="input" placeholder="e.g., Production API" required />
          </div>
          
          <div class="mb-6">
            <label class="label">Permissions</label>
            <div class="space-y-2">
              <label class="flex items-center">
                <input type="checkbox" v-model="newKeyPermissions" value="read" class="rounded border-gray-300 text-primary-600" />
                <span class="ml-2 text-sm text-gray-700">Read (view accounts, check status)</span>
              </label>
              <label class="flex items-center">
                <input type="checkbox" v-model="newKeyPermissions" value="write" class="rounded border-gray-300 text-primary-600" />
                <span class="ml-2 text-sm text-gray-700">Write (create invoices)</span>
              </label>
            </div>
          </div>
          
          <div class="flex gap-3">
            <button type="button" @click="showCreateModal = false" class="btn btn-secondary flex-1">
              Cancel
            </button>
            <button type="submit" class="btn btn-primary flex-1">
              Create Key
            </button>
          </div>
        </form>
      </div>
    </div>
  </div>
</template>
