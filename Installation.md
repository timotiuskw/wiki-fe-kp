## 🛠️ Environment Setup

### Development Commands

```bash
# Install dependencies
npm install

# Run development server
npm run dev

# Build for production
npm run build

```

### Environment Variables

```env
NEXT_PUBLIC_APP_NAME="Website Sarjana Teknik Informatika UDINUS"
NEXT_PUBLIC_APP_DESCRIPTION="Aplikasi Sarjana Teknik Informatika UDINUS"
NEXT_PUBLIC_SERVER_URL="http://localhost:3000"
NEXT_PUBLIC_API_URL="https://api-dev-sti.dinus.id/api/v1" # Staging API
NEXT_PUBLIC_API_URL="https://api-sti.dinus.id/api/v1" # Production API
NEXT_PUBLIC_COOKIE_NAME="_sti"
NEXT_PUBLIC_API_CHATBOT_URL="https://sti.dinus.id/besti-api/api/v1/navigator-advance"
NEXT_PUBLIC_API_PUBLIKASI_URL="https://sti.dinus.id/publikasi-api/api"
```

## 🚦 Deployment Architecture

### Deployment Flow

```
Git Push
    ↓
Merge into staging
    ↓
GitHub Actions
    ↓
Build Process
```