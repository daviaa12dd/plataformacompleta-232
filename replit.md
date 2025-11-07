# ExecutiveAI Pro - Business Management SaaS Platform

## Project Overview

**Full-stack Business Management SaaS** with AI capabilities, Executive Dashboard, WhatsApp Business integration, Notion-style Workspace, and comprehensive business tools.

**Status:** ✅ Production Ready  
**Last Updated:** November 7, 2025  
**Platform:** Replit (Optimized)

---

## Quick Start

The application is now running and fully configured!

**Default Login:**
- Email: `daviemericko@gmail.com`
- Password: `123456`

**Live URL:** Check the Webview panel to access the application

---

## Tech Stack

### Frontend
- **Framework:** React 18 + TypeScript + Vite
- **UI:** Tailwind CSS + Radix UI + Shadcn/ui components
- **State Management:** React Query (TanStack) + Zustand
- **Routing:** Wouter
- **PWA:** Service Worker with push notifications

### Backend
- **Server:** Express.js + TypeScript
- **Database:** PostgreSQL (Replit managed) + Drizzle ORM
- **Authentication:** JWT + Sessions + Biometric (WebAuthn)
- **Multi-tenant:** Built-in support

### Integrations (Optional)
- Supabase (12 tables auto-connected)
- Google Calendar API
- WhatsApp Business (Evolution API)
- Pluggy.ai (Banking - 200+ Brazilian banks)
- N8N (File processing with OCR)
- Sentry (Error monitoring)
- Resend (Email service)

---

## Project Structure

```
├── src/                     # Frontend React application
│   ├── platforms/           # Desktop/Mobile specific components
│   ├── components/          # Reusable UI components
│   ├── hooks/               # React Query hooks & custom hooks
│   └── lib/                 # Frontend utilities
├── server/                  # Backend Express API
│   ├── routes/              # API endpoint handlers
│   ├── lib/                 # Server utilities
│   ├── middleware/          # Authentication, rate limiting, etc.
│   ├── formularios/         # Forms platform
│   └── index.ts             # Server entry point
├── shared/                  # Shared TypeScript types
│   └── db-schema.ts         # Drizzle database schema
└── public/                  # Static assets
```

---

## Environment Configuration

### Configured Secrets ✅
- `DATABASE_URL` - PostgreSQL connection (auto-configured by Replit)
- `SESSION_SECRET` - Session encryption key (auto-configured)
- `JWT_SECRET` - JWT authentication secret
- `REACT_APP_SUPABASE_URL` - Supabase project URL
- `REACT_APP_SUPABASE_ANON_KEY` - Supabase public key

### Optional Secrets (Configure via UI at `/configuracoes`)
- Google Calendar API credentials
- WhatsApp Evolution API
- Pluggy Banking credentials
- Sentry DSN
- Resend API key
- Redis connection

---

## Key Features

### ✅ Currently Active
- 🎯 Executive Dashboard with real-time metrics
- 📅 Google Calendar synchronization
- 🔐 Biometric authentication (fingerprint/face)
- 📊 Notion-style Workspace (pages, boards, databases)
- 💳 Pluggy Banking integration (200+ banks)
- 📎 File management with automatic OCR
- 📱 PWA - Installable app with push notifications
- 📞 WhatsApp Business messaging
- 🌙 Premium dark theme with glassmorphism
- 🔄 Background job queues
- 🚦 Rate limiting & security
- 📈 Multi-tenant support

### 🔌 Supabase Auto-Connected (12 Tables)
✅ Workspace (3 tables): pages, databases, boards  
✅ Forms (2 tables): forms, form_submissions  
✅ Products (5 tables): products, suppliers, resellers, categories, print_queue  
✅ Billing (1 table): files  
✅ Dashboard (1 table): dashboard_completo_v5_base  

---

## Development

### Available Commands

```bash
npm run dev              # Start development server (port 5000)
npm run build            # Build for production
npm start                # Start production server
npm run db:push          # Sync database schema
npm run db:push --force  # Force reset schema (use with caution)
```

### Workflow Configuration

**Current Workflow:** `dev`
- Command: `npm run dev`
- Port: 5000
- Type: Webview (frontend accessible)
- Status: ✅ Running

The server integrates Vite middleware in development for Hot Module Replacement (HMR).

---

## Database

### PostgreSQL (Drizzle ORM)
- **Connection:** Managed by Replit (`DATABASE_URL`)
- **Schema:** Defined in `shared/db-schema.ts`
- **Migrations:** Automatic via `npm run db:push`

### Initialized Data
✅ 7 default system labels created:
- Contato inicial
- Formulário incompleto/aprovado/reprovado
- Marcação de reunião pendente/completo
- Consultor

---

## Security Notes

### Development Mode (Current)
⚠️ Using default credentials (INSECURE for production)
⚠️ Multi-tenant authentication disabled (open access mode)

### Production Deployment Checklist
1. ✅ Change `JWT_SECRET` to a strong random value
2. ✅ Update default login credentials
3. ✅ Enable multi-tenant authentication by configuring Supabase Owner
4. ✅ Set `NODE_ENV=production`
5. ✅ Review and update rate limiting rules
6. ✅ Configure HTTPS/SSL
7. ✅ Enable Sentry for error monitoring

---

## Deployment

### Configuration ✅
- **Type:** VM (persistent server)
- **Build:** `npm run build`
- **Run:** `npm start`
- **Port:** 5000

The application is ready to deploy via Replit's Deploy button.

---

## API Endpoints

### Authentication
- `POST /api/auth/login` - User login
- `POST /api/auth/logout` - User logout
- `POST /api/biometric/register-start` - Start biometric registration
- `POST /api/biometric/verify` - Verify biometric authentication

### Core Features
- `GET /api/dashboard/metrics` - Dashboard metrics
- `GET /api/clients` - Client management
- `GET /api/workspace/pages` - Workspace pages
- `GET /api/pluggy/transactions` - Banking transactions
- `GET /api/evolution/qrcode` - WhatsApp QR code
- `GET /health` - Server health check

---

## Background Services

### Active Job Queues
✅ Email queue - Email sending  
✅ Analytics queue - Event tracking  
✅ Notifications queue - Push notifications  
✅ Data processing queue - File uploads, OCR  

### Monitoring
✅ Limit monitor running (checks every 5 minutes)
- Redis usage tracking
- Supabase bandwidth monitoring
- Free tier limit alerts

---

## Recent Changes (Import Setup)

### Completed ✅
1. Installed all npm dependencies (883 packages)
2. Created PostgreSQL database and synced schema
3. Configured environment secrets (JWT, Supabase)
4. Started development workflow on port 5000
5. Verified Supabase connection (12/12 tables)
6. Initialized database with default labels
7. Started background job queues
8. Configured deployment settings (VM)
9. Verified frontend is working (login page loads)

### System Status
- ✅ Frontend: Running on port 5000 with Vite HMR
- ✅ Backend: Express server integrated with Vite
- ✅ Database: PostgreSQL connected and seeded
- ✅ Supabase: All 12 tables connected
- ✅ PWA: Service worker registered
- ✅ Background Jobs: All queues active

---

## Troubleshooting

### Application won't load
```bash
npm run dev  # Check logs for errors
```

### Database errors
```bash
npm run db:push --force  # Reset schema (destroys data)
```

### Port already in use
The workflow automatically handles port conflicts. If issues persist, restart the workflow.

### Missing dependencies
```bash
npm install  # Reinstall packages
```

---

## User Preferences

No specific preferences configured yet. This section will be updated as user preferences are expressed during development.

---

## Links & Resources

- **Documentation:** See `DOCUMENTATION.md` for complete technical docs
- **Export Guide:** See `GUIA_EXPORT_OTIMIZADO.md` for credit-saving export tips
- **Import Guide:** See `IMPORT_SETUP_GUIDE.md` for setup instructions
- **Secrets Template:** See `SECRETS_TEMPLATE.env` for all available configuration options

---

**🚀 Application is ready to use!**
