# AFIP API Dashboard

A modern dashboard for managing AFIP (Argentina's tax authority) API integrations.

## Features

- 🔐 **User Authentication** - Secure login and registration
- 🔑 **API Key Management** - Create and revoke API keys
- 🏢 **AFIP Account Management** - Link multiple AFIP accounts with certificates
- 🧪 **Invoice Playground** - Test creating invoices before going live
- 📚 **Documentation** - Built-in API reference

## Tech Stack

- Vue 3 + Vite
- Tailwind CSS
- Vue Router
- Pinia (state management)
- Axios

## Getting Started

```bash
# Install dependencies
npm install

# Copy environment file
cp .env.example .env

# Start development server
npm run dev

# Build for production
npm run build
```

## Environment Variables

| Variable | Description | Default |
|----------|-------------|---------|
| `VITE_API_URL` | AFIP API base URL | `https://afip.baux.ar/api` |

## Project Structure

```
src/
├── components/     # Reusable Vue components
├── router/         # Vue Router configuration
├── services/       # API service layer
├── stores/         # Pinia stores
├── views/          # Page components
├── App.vue         # Root component
├── main.js         # Entry point
└── style.css       # Global styles + Tailwind
```

## License

MIT
