<script setup>
import { ref, onMounted } from 'vue'
import api from '../services/api'

const accounts = ref([])
const loading = ref(true)
const showAddModal = ref(false)
const error = ref('')

const newAccount = ref({
  name: '',
  cuit: '',
  businessName: '',
  ivaCondition: 'Monotributista',
  production: true
})
const certFile = ref(null)
const keyFile = ref(null)
const submitting = ref(false)

const fetchAccounts = async () => {
  try {
    const response = await api.get('/accounts')
    accounts.value = response.data.accounts || []
  } catch (e) {
    console.error('Failed to fetch accounts')
  }
  loading.value = false
}

const handleCertChange = (e) => {
  certFile.value = e.target.files[0]
}

const handleKeyChange = (e) => {
  keyFile.value = e.target.files[0]
}

const addAccount = async () => {
  error.value = ''
  submitting.value = true
  
  try {
    const formData = new FormData()
    formData.append('name', newAccount.value.name)
    formData.append('cuit', newAccount.value.cuit)
    formData.append('businessName', newAccount.value.businessName)
    formData.append('ivaCondition', newAccount.value.ivaCondition)
    formData.append('production', newAccount.value.production)
    formData.append('cert', certFile.value)
    formData.append('key', keyFile.value)
    
    await api.post('/accounts', formData, {
      headers: { 'Content-Type': 'multipart/form-data' }
    })
    
    await fetchAccounts()
    showAddModal.value = false
    newAccount.value = { name: '', cuit: '', businessName: '', ivaCondition: 'Monotributista', production: true }
    certFile.value = null
    keyFile.value = null
  } catch (e) {
    error.value = e.response?.data?.error || 'Failed to add account'
  }
  
  submitting.value = false
}

const testAccount = async (accountName) => {
  try {
    const response = await api.post(`/accounts/${encodeURIComponent(accountName)}/test`)
    alert(response.data.message)
  } catch (e) {
    alert('Connection failed: ' + (e.response?.data?.error || e.message))
  }
}

const deleteAccount = async (accountName) => {
  if (!confirm(`Are you sure you want to delete the account "${accountName}"? This cannot be undone.`)) return
  
  try {
    await api.delete(`/accounts/${encodeURIComponent(accountName)}`)
    await fetchAccounts()
  } catch (e) {
    alert('Failed to delete account')
  }
}

onMounted(fetchAccounts)
</script>

<template>
  <div>
    <div class="flex justify-between items-center mb-8">
      <div>
        <h1 class="text-2xl font-bold text-gray-900">AFIP Accounts</h1>
        <p class="text-gray-600">Manage your linked AFIP accounts and certificates.</p>
      </div>
      <button @click="showAddModal = true" class="btn btn-primary">
        + Add Account
      </button>
    </div>
    
    <!-- Accounts Grid -->
    <div v-if="loading" class="text-center py-8 text-gray-500">
      Loading...
    </div>
    
    <div v-else-if="accounts.length === 0" class="card text-center py-12">
      <div class="text-gray-400 mb-4">
        <svg class="w-16 h-16 mx-auto" fill="none" stroke="currentColor" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 21V5a2 2 0 00-2-2H7a2 2 0 00-2 2v16m14 0h2m-2 0h-5m-9 0H3m2 0h5M9 7h1m-1 4h1m4-4h1m-1 4h1m-5 10v-5a1 1 0 011-1h2a1 1 0 011 1v5m-4 0h4"/>
        </svg>
      </div>
      <h3 class="text-lg font-medium text-gray-900 mb-2">No AFIP Accounts</h3>
      <p class="text-gray-500 mb-4">Add your first AFIP account to start creating invoices.</p>
      <button @click="showAddModal = true" class="btn btn-primary">
        Add Account
      </button>
    </div>
    
    <div v-else class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
      <div v-for="account in accounts" :key="account.name" class="card">
        <div class="flex justify-between items-start mb-4">
          <div>
            <h3 class="font-semibold text-gray-900">{{ account.name }}</h3>
            <p class="text-sm text-gray-500">CUIT: {{ account.cuit }}</p>
          </div>
          <span :class="[
            'px-2 py-1 text-xs font-medium rounded',
            account.production ? 'bg-green-100 text-green-800' : 'bg-yellow-100 text-yellow-800'
          ]">
            {{ account.production ? 'Production' : 'Testing' }}
          </span>
        </div>
        
        <div class="space-y-2 text-sm text-gray-600 mb-4">
          <p v-if="account.businessName"><strong>Business:</strong> {{ account.businessName }}</p>
          <p v-if="account.ivaCondition"><strong>IVA:</strong> {{ account.ivaCondition }}</p>
        </div>
        
        <div class="flex gap-2 pt-4 border-t border-gray-100">
          <button @click="testAccount(account.name)" class="btn btn-secondary text-sm flex-1">
            Test Connection
          </button>
          <button @click="deleteAccount(account.name)" class="btn btn-danger text-sm">
            Delete
          </button>
        </div>
      </div>
    </div>
    
    <!-- Add Account Modal -->
    <div v-if="showAddModal" class="fixed inset-0 bg-black bg-opacity-50 flex items-center justify-center z-50">
      <div class="bg-white rounded-xl shadow-xl max-w-lg w-full mx-4 p-6 max-h-[90vh] overflow-y-auto">
        <h2 class="text-xl font-bold text-gray-900 mb-4">Add AFIP Account</h2>
        
        <form @submit.prevent="addAccount">
          <div v-if="error" class="bg-red-50 border border-red-200 text-red-700 px-4 py-3 rounded-lg mb-4">
            {{ error }}
          </div>
          
          <div class="space-y-4">
            <div>
              <label class="label">Account Name</label>
              <input v-model="newAccount.name" type="text" class="input" placeholder="e.g., Mi Empresa" required />
            </div>
            
            <div>
              <label class="label">CUIT</label>
              <input v-model="newAccount.cuit" type="text" class="input" placeholder="20123456789" required />
            </div>
            
            <div>
              <label class="label">Business Name</label>
              <input v-model="newAccount.businessName" type="text" class="input" placeholder="RAZÓN SOCIAL" />
            </div>
            
            <div>
              <label class="label">IVA Condition</label>
              <select v-model="newAccount.ivaCondition" class="input">
                <option value="Monotributista">Monotributista</option>
                <option value="Responsable Inscripto">Responsable Inscripto</option>
                <option value="Exento">Exento</option>
              </select>
            </div>
            
            <div>
              <label class="label">Certificate File (.crt)</label>
              <input type="file" @change="handleCertChange" accept=".crt,.pem" class="input" required />
            </div>
            
            <div>
              <label class="label">Private Key File (.key)</label>
              <input type="file" @change="handleKeyChange" accept=".key,.pem" class="input" required />
            </div>
            
            <div>
              <label class="flex items-center">
                <input type="checkbox" v-model="newAccount.production" class="rounded border-gray-300 text-primary-600" />
                <span class="ml-2 text-sm text-gray-700">Production Mode (create real invoices)</span>
              </label>
            </div>
          </div>
          
          <div class="flex gap-3 mt-6">
            <button type="button" @click="showAddModal = false" class="btn btn-secondary flex-1">
              Cancel
            </button>
            <button type="submit" :disabled="submitting" class="btn btn-primary flex-1">
              {{ submitting ? 'Adding...' : 'Add Account' }}
            </button>
          </div>
        </form>
      </div>
    </div>
  </div>
</template>
