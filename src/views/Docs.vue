<script setup>
const baseUrl = import.meta.env.VITE_API_URL || 'https://afip.baux.ar'

const copyCode = (code) => {
  navigator.clipboard.writeText(code)
}
</script>

<template>
  <div>
    <div class="mb-8">
      <h1 class="text-2xl font-bold text-gray-900">📚 API Documentation</h1>
      <p class="text-gray-600">Learn how to integrate with the AFIP API.</p>
    </div>
    
    <!-- Authentication -->
    <div class="card mb-6">
      <h2 class="text-lg font-semibold text-gray-900 mb-4">🔐 Authentication</h2>
      <p class="text-gray-600 mb-4">
        Include your API key in the <code class="bg-gray-100 px-2 py-1 rounded">X-API-Key</code> header with every request.
      </p>
      <pre class="bg-gray-900 text-gray-100 p-4 rounded-lg overflow-x-auto"><code>curl {{ baseUrl }}/api/accounts \
  -H "X-API-Key: your_api_key_here"</code></pre>
    </div>
    
    <!-- Endpoints -->
    <div class="card mb-6">
      <h2 class="text-lg font-semibold text-gray-900 mb-4">📡 Endpoints</h2>
      
      <div class="space-y-6">
        <!-- List Accounts -->
        <div class="border-b border-gray-200 pb-4">
          <div class="flex items-center gap-2 mb-2">
            <span class="px-2 py-1 text-xs font-bold bg-blue-100 text-blue-800 rounded">GET</span>
            <code class="text-sm">/api/accounts</code>
          </div>
          <p class="text-gray-600 text-sm">List all AFIP accounts you have access to.</p>
        </div>
        
        <!-- Get Points of Sale -->
        <div class="border-b border-gray-200 pb-4">
          <div class="flex items-center gap-2 mb-2">
            <span class="px-2 py-1 text-xs font-bold bg-blue-100 text-blue-800 rounded">GET</span>
            <code class="text-sm">/api/invoices/points-of-sale/:accountName</code>
          </div>
          <p class="text-gray-600 text-sm">Get available points of sale for an account.</p>
        </div>
        
        <!-- Create Invoice -->
        <div class="border-b border-gray-200 pb-4">
          <div class="flex items-center gap-2 mb-2">
            <span class="px-2 py-1 text-xs font-bold bg-green-100 text-green-800 rounded">POST</span>
            <code class="text-sm">/api/invoices/create</code>
          </div>
          <p class="text-gray-600 text-sm mb-3">Create an invoice and get CAE.</p>
          <pre class="bg-gray-900 text-gray-100 p-4 rounded-lg overflow-x-auto text-sm"><code>{
  "accountName": "Mi Empresa",
  "invoiceType": 11,
  "pointOfSale": 2,
  "concept": 2,
  "docType": 99,
  "docNumber": "0",
  "customerName": "Consumidor Final",
  "items": [
    {
      "description": "Servicios de desarrollo",
      "quantity": 1,
      "unitPrice": 50000,
      "ivaRate": 3
    }
  ],
  "serviceFromDate": "20260201",
  "serviceToDate": "20260205",
  "paymentDueDate": "20260210"
}</code></pre>
        </div>
        
        <!-- Create Invoice with PDF -->
        <div class="border-b border-gray-200 pb-4">
          <div class="flex items-center gap-2 mb-2">
            <span class="px-2 py-1 text-xs font-bold bg-green-100 text-green-800 rounded">POST</span>
            <code class="text-sm">/api/invoices/create-with-pdf</code>
          </div>
          <p class="text-gray-600 text-sm">Create an invoice and get CAE + PDF (base64).</p>
        </div>
        
        <!-- AFIP Status -->
        <div>
          <div class="flex items-center gap-2 mb-2">
            <span class="px-2 py-1 text-xs font-bold bg-blue-100 text-blue-800 rounded">GET</span>
            <code class="text-sm">/api/invoices/status/:accountName</code>
          </div>
          <p class="text-gray-600 text-sm">Check AFIP server status.</p>
        </div>
      </div>
    </div>
    
    <!-- Invoice Types -->
    <div class="card mb-6">
      <h2 class="text-lg font-semibold text-gray-900 mb-4">📋 Reference Tables</h2>
      
      <h3 class="font-medium text-gray-900 mb-2">Invoice Types</h3>
      <table class="min-w-full mb-6">
        <thead>
          <tr class="border-b border-gray-200">
            <th class="text-left py-2 text-sm font-medium text-gray-500">ID</th>
            <th class="text-left py-2 text-sm font-medium text-gray-500">Type</th>
            <th class="text-left py-2 text-sm font-medium text-gray-500">Use For</th>
          </tr>
        </thead>
        <tbody class="text-sm">
          <tr class="border-b border-gray-100"><td class="py-2">1</td><td>Factura A</td><td>Sales to Responsable Inscripto</td></tr>
          <tr class="border-b border-gray-100"><td class="py-2">6</td><td>Factura B</td><td>Sales to Consumidor Final (by RI)</td></tr>
          <tr class="border-b border-gray-100"><td class="py-2">11</td><td>Factura C</td><td>Sales by Monotributista</td></tr>
        </tbody>
      </table>
      
      <h3 class="font-medium text-gray-900 mb-2">IVA Rates</h3>
      <table class="min-w-full mb-6">
        <thead>
          <tr class="border-b border-gray-200">
            <th class="text-left py-2 text-sm font-medium text-gray-500">ID</th>
            <th class="text-left py-2 text-sm font-medium text-gray-500">Rate</th>
          </tr>
        </thead>
        <tbody class="text-sm">
          <tr class="border-b border-gray-100"><td class="py-2">3</td><td>0% (Monotributo/Exento)</td></tr>
          <tr class="border-b border-gray-100"><td class="py-2">4</td><td>10.5%</td></tr>
          <tr class="border-b border-gray-100"><td class="py-2">5</td><td>21%</td></tr>
          <tr class="border-b border-gray-100"><td class="py-2">6</td><td>27%</td></tr>
        </tbody>
      </table>
      
      <h3 class="font-medium text-gray-900 mb-2">Document Types</h3>
      <table class="min-w-full">
        <thead>
          <tr class="border-b border-gray-200">
            <th class="text-left py-2 text-sm font-medium text-gray-500">ID</th>
            <th class="text-left py-2 text-sm font-medium text-gray-500">Type</th>
          </tr>
        </thead>
        <tbody class="text-sm">
          <tr class="border-b border-gray-100"><td class="py-2">80</td><td>CUIT</td></tr>
          <tr class="border-b border-gray-100"><td class="py-2">86</td><td>CUIL</td></tr>
          <tr class="border-b border-gray-100"><td class="py-2">96</td><td>DNI</td></tr>
          <tr class="border-b border-gray-100"><td class="py-2">99</td><td>Consumidor Final</td></tr>
        </tbody>
      </table>
    </div>
    
    <!-- Full Guide Link -->
    <div class="card">
      <h2 class="text-lg font-semibold text-gray-900 mb-2">📖 Full Guide</h2>
      <p class="text-gray-600 mb-4">
        For the complete setup guide including AFIP certificate generation, visit:
      </p>
      <a :href="baseUrl" target="_blank" class="btn btn-primary">
        Open Full Documentation →
      </a>
    </div>
  </div>
</template>
