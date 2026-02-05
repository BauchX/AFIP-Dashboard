<script setup>
import { ref, computed, onMounted } from 'vue'
import api from '../services/api'

const accounts = ref([])
const selectedAccount = ref('')
const pointsOfSale = ref([])
const loading = ref(false)
const response = ref(null)
const error = ref('')

const invoiceData = ref({
  invoiceType: 11,
  pointOfSale: '',
  concept: 2,
  docType: 99,
  docNumber: '0',
  customerName: 'Consumidor Final',
  items: [
    { description: 'Servicios', quantity: 1, unitPrice: 10000, ivaRate: 3 }
  ],
  serviceFromDate: new Date().toISOString().slice(0, 10).replace(/-/g, ''),
  serviceToDate: new Date().toISOString().slice(0, 10).replace(/-/g, ''),
  paymentDueDate: new Date(Date.now() + 7 * 24 * 60 * 60 * 1000).toISOString().slice(0, 10).replace(/-/g, '')
})

const invoiceTypes = [
  { id: 1, name: 'Factura A' },
  { id: 6, name: 'Factura B' },
  { id: 11, name: 'Factura C' },
]

const docTypes = [
  { id: 99, name: 'Consumidor Final' },
  { id: 80, name: 'CUIT' },
  { id: 86, name: 'CUIL' },
  { id: 96, name: 'DNI' },
]

const ivaRates = [
  { id: 3, name: '0% (Monotributo/Exento)' },
  { id: 4, name: '10.5%' },
  { id: 5, name: '21%' },
  { id: 6, name: '27%' },
]

const totalAmount = computed(() => {
  return invoiceData.value.items.reduce((sum, item) => sum + (item.quantity * item.unitPrice), 0)
})

const fetchAccounts = async () => {
  try {
    const res = await api.get('/accounts')
    accounts.value = res.data.accounts || []
    if (accounts.value.length > 0) {
      selectedAccount.value = accounts.value[0].name
      await fetchPointsOfSale()
    }
  } catch (e) {
    console.error('Failed to fetch accounts')
  }
}

const fetchPointsOfSale = async () => {
  if (!selectedAccount.value) return
  try {
    const res = await api.get(`/invoices/points-of-sale/${encodeURIComponent(selectedAccount.value)}`)
    pointsOfSale.value = res.data.pointsOfSale || []
    if (pointsOfSale.value.length > 0) {
      invoiceData.value.pointOfSale = pointsOfSale.value[0].number
    }
  } catch (e) {
    console.error('Failed to fetch points of sale')
  }
}

const addItem = () => {
  invoiceData.value.items.push({ description: '', quantity: 1, unitPrice: 0, ivaRate: 3 })
}

const removeItem = (index) => {
  if (invoiceData.value.items.length > 1) {
    invoiceData.value.items.splice(index, 1)
  }
}

const createInvoice = async () => {
  loading.value = true
  error.value = ''
  response.value = null
  
  try {
    const payload = {
      accountName: selectedAccount.value,
      ...invoiceData.value
    }
    
    const res = await api.post('/invoices/create-with-pdf', payload)
    response.value = res.data
  } catch (e) {
    error.value = e.response?.data?.error || e.message
  }
  
  loading.value = false
}

const downloadPdf = () => {
  if (response.value?.pdf) {
    const link = document.createElement('a')
    link.href = `data:application/pdf;base64,${response.value.pdf}`
    link.download = `factura_${response.value.invoiceNumber}.pdf`
    link.click()
  }
}

onMounted(fetchAccounts)
</script>

<template>
  <div>
    <div class="mb-8">
      <h1 class="text-2xl font-bold text-gray-900">🧪 Invoice Playground</h1>
      <p class="text-gray-600">Test creating invoices before integrating into your app.</p>
    </div>
    
    <div class="grid grid-cols-1 lg:grid-cols-2 gap-6">
      <!-- Invoice Form -->
      <div class="card">
        <h2 class="text-lg font-semibold text-gray-900 mb-4">Invoice Details</h2>
        
        <form @submit.prevent="createInvoice" class="space-y-4">
          <div class="grid grid-cols-2 gap-4">
            <div>
              <label class="label">Account</label>
              <select v-model="selectedAccount" @change="fetchPointsOfSale" class="input">
                <option v-for="acc in accounts" :key="acc.name" :value="acc.name">
                  {{ acc.name }}
                </option>
              </select>
            </div>
            
            <div>
              <label class="label">Point of Sale</label>
              <select v-model="invoiceData.pointOfSale" class="input">
                <option v-for="pos in pointsOfSale" :key="pos.number" :value="pos.number">
                  #{{ pos.number }} - {{ pos.emissionType }}
                </option>
              </select>
            </div>
          </div>
          
          <div class="grid grid-cols-2 gap-4">
            <div>
              <label class="label">Invoice Type</label>
              <select v-model="invoiceData.invoiceType" class="input">
                <option v-for="type in invoiceTypes" :key="type.id" :value="type.id">
                  {{ type.name }}
                </option>
              </select>
            </div>
            
            <div>
              <label class="label">Document Type</label>
              <select v-model="invoiceData.docType" class="input">
                <option v-for="doc in docTypes" :key="doc.id" :value="doc.id">
                  {{ doc.name }}
                </option>
              </select>
            </div>
          </div>
          
          <div v-if="invoiceData.docType !== 99">
            <label class="label">Document Number</label>
            <input v-model="invoiceData.docNumber" type="text" class="input" />
          </div>
          
          <div>
            <label class="label">Customer Name</label>
            <input v-model="invoiceData.customerName" type="text" class="input" />
          </div>
          
          <!-- Items -->
          <div>
            <div class="flex justify-between items-center mb-2">
              <label class="label mb-0">Items</label>
              <button type="button" @click="addItem" class="text-primary-600 text-sm font-medium">
                + Add Item
              </button>
            </div>
            
            <div v-for="(item, index) in invoiceData.items" :key="index" class="bg-gray-50 p-3 rounded-lg mb-2">
              <div class="grid grid-cols-12 gap-2">
                <div class="col-span-5">
                  <input v-model="item.description" type="text" class="input text-sm" placeholder="Description" />
                </div>
                <div class="col-span-2">
                  <input v-model.number="item.quantity" type="number" class="input text-sm" placeholder="Qty" min="1" />
                </div>
                <div class="col-span-3">
                  <input v-model.number="item.unitPrice" type="number" class="input text-sm" placeholder="Price" />
                </div>
                <div class="col-span-2 flex items-center">
                  <button v-if="invoiceData.items.length > 1" type="button" @click="removeItem(index)" class="text-red-500">
                    ✕
                  </button>
                </div>
              </div>
            </div>
          </div>
          
          <div class="bg-gray-100 p-4 rounded-lg">
            <div class="flex justify-between text-lg font-bold">
              <span>Total:</span>
              <span>${{ totalAmount.toLocaleString() }}</span>
            </div>
          </div>
          
          <button type="submit" :disabled="loading" class="btn btn-primary w-full py-3">
            {{ loading ? 'Creating...' : '🧾 Create Invoice' }}
          </button>
        </form>
      </div>
      
      <!-- Response -->
      <div class="card">
        <h2 class="text-lg font-semibold text-gray-900 mb-4">Response</h2>
        
        <div v-if="error" class="bg-red-50 border border-red-200 text-red-700 px-4 py-3 rounded-lg">
          <strong>Error:</strong> {{ error }}
        </div>
        
        <div v-else-if="response" class="space-y-4">
          <div class="bg-green-50 border border-green-200 text-green-700 px-4 py-3 rounded-lg">
            <strong>✅ Invoice Created Successfully!</strong>
          </div>
          
          <div class="space-y-2">
            <p><strong>Invoice Number:</strong> {{ response.invoiceNumber }}</p>
            <p><strong>CAE:</strong> {{ response.cae }}</p>
            <p><strong>CAE Expiration:</strong> {{ response.caeExpiration }}</p>
          </div>
          
          <button v-if="response.pdf" @click="downloadPdf" class="btn btn-primary w-full">
            📥 Download PDF
          </button>
          
          <details class="mt-4">
            <summary class="cursor-pointer text-sm text-gray-600">Raw Response</summary>
            <pre class="mt-2 text-xs bg-gray-100 p-3 rounded overflow-auto max-h-64">{{ JSON.stringify(response, null, 2) }}</pre>
          </details>
        </div>
        
        <div v-else class="text-center py-12 text-gray-400">
          <p>Create an invoice to see the response here.</p>
        </div>
      </div>
    </div>
  </div>
</template>
