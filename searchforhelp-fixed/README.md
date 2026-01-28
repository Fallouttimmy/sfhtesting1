# Searchforhelp - Nederlandse Hulplijnen

Een moderne webapplicatie die alle hulplijnen in Nederland op één plek verzamelt.

## Features

- 🔍 Zoeken door alle hulplijnen
- 📱 Responsive design voor mobiel en desktop
- 📂 Categorieën voor eenvoudige navigatie
- 🚨 Snelle toegang tot noodlijnen (112, 113)
- 🎨 Modern UI met Tailwind CSS en shadcn/ui components
- ⚡ Snel en lichtgewicht

## Tech Stack

- **Frontend**: React + TypeScript + Vite
- **Styling**: Tailwind CSS + shadcn/ui
- **Routing**: Wouter
- **State Management**: TanStack Query
- **Icons**: Lucide React
- **Backend**: Vercel Serverless Functions

## Deployment op Vercel

### Optie 1: Via GitHub (Aanbevolen)

1. Push deze code naar een GitHub repository
2. Ga naar [vercel.com](https://vercel.com)
3. Klik op "New Project"
4. Importeer je GitHub repository
5. Vercel detecteert automatisch de instellingen
6. Klik op "Deploy"

### Optie 2: Via Vercel CLI

```bash
# Installeer Vercel CLI
npm i -g vercel

# Login
vercel login

# Deploy
vercel
```

## Lokaal Development

```bash
# Installeer dependencies
npm install

# Start development server
npm run dev

# Build voor productie
npm run build
```

## Project Structuur

```
searchforhelp-fixed/
├── api/                    # Vercel serverless functions
│   └── index.ts           # API endpoints
├── client/
│   ├── src/
│   │   ├── components/    # React components
│   │   ├── pages/        # Route pages
│   │   ├── hooks/        # Custom React hooks
│   │   ├── lib/          # Utility functions
│   │   └── main.tsx      # App entry point
│   └── public/           # Static assets
├── server/               # Server-side code (local dev)
├── shared/              # Shared types/schemas
├── vercel.json          # Vercel configuration
└── package.json
```

## API Endpoints

- `GET /api/categories` - Haal alle categorieën op
- `GET /api/categories/:slug` - Haal specifieke categorie op
- `GET /api/helplines` - Haal alle hulplijnen op
- `GET /api/helplines/featured` - Haal uitgelichte hulplijnen op
- `GET /api/helplines/category/:slug` - Haal hulplijnen per categorie op
- `GET /api/helplines/search/:query` - Zoek hulplijnen

## Configuratie

De `vercel.json` is geconfigureerd voor:
- Static file serving vanuit `dist/public`
- API routes via `/api/*`
- SPA routing voor client-side routes

## Hulplijnen Toevoegen/Bewerken

Bewerk het `helplines` array in `api/index.ts` om hulplijnen toe te voegen of te wijzigen:

```typescript
{
  id: "unique-id",
  name: "Hulplijn Naam",
  description: "English description",
  descriptionNl: "Nederlandse beschrijving",
  phone: "0800-xxxx",
  website: "https://website.nl",
  categoryId: "category-slug",
  hoursNl: "Ma-Vr 9:00-17:00",
  languages: ["Nederlands"],
  isEmergency: false,
  isFeatured: false,
}
```

## Categorieën Toevoegen/Bewerken

Bewerk het `categories` array in `api/index.ts`:

```typescript
{
  id: "category-id",
  name: "English Name",
  nameNl: "Nederlandse Naam",
  description: "English description",
  descriptionNl: "Nederlandse beschrijving",
  icon: "icon-name", // lucide icon name
  slug: "category-slug",
}
```

## Troubleshooting

### Categorieën worden niet getoond op Vercel

- Controleer of de build succesvol is: `npm run build`
- Check de Vercel logs voor errors
- Verifieer dat de API endpoint `/api/categories` bereikbaar is
- Controleer de browser console voor CORS errors

### API geeft 404 errors

- Zorg dat `vercel.json` correct is geconfigureerd
- Check of het `api/index.ts` bestand bestaat
- Verifieer de route configuratie in Vercel dashboard

## License

MIT

## Contact

Voor vragen of suggesties, open een issue op GitHub.
