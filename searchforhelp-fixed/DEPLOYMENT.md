# Vercel Deployment Gids

## Stap-voor-stap Instructies

### Voorbereiding

1. **Maak een Vercel account aan** op [vercel.com](https://vercel.com)
2. **Upload je project naar GitHub** (of GitLab/Bitbucket)

### Methode 1: Via Vercel Dashboard (Makkelijkst)

1. **Login op Vercel**
   - Ga naar [vercel.com/dashboard](https://vercel.com/dashboard)

2. **Nieuwe Project**
   - Klik op "Add New..." → "Project"
   - Selecteer je Git provider (GitHub)
   - Autoriseer Vercel om toegang te krijgen tot je repositories

3. **Importeer Repository**
   - Zoek en selecteer je `searchforhelp-fixed` repository
   - Klik op "Import"

4. **Project Configuratie**
   Vercel zou automatisch moeten detecteren:
   - **Framework Preset**: Vite
   - **Build Command**: `npm run build`
   - **Output Directory**: `dist/public`
   - **Install Command**: `npm install`

   Als het niet automatisch gedetecteerd wordt, vul deze waarden handmatig in.

5. **Deploy**
   - Klik op "Deploy"
   - Wacht tot de deployment voltooid is (meestal 1-2 minuten)
   - Je krijgt een URL zoals: `https://jouw-project.vercel.app`

### Methode 2: Via Vercel CLI

1. **Installeer Vercel CLI**
   ```bash
   npm install -g vercel
   ```

2. **Login**
   ```bash
   vercel login
   ```
   Volg de instructies in je browser.

3. **Deploy**
   ```bash
   cd searchforhelp-fixed
   vercel
   ```
   
   Bij de eerste deployment:
   - Bevestig de project naam
   - Selecteer je Vercel team (of gebruik je persoonlijke account)
   - Vercel detecteert automatisch de instellingen

4. **Productie Deployment**
   ```bash
   vercel --prod
   ```

### Veelvoorkomende Problemen

#### Categorieën worden niet geladen

**Probleem**: API endpoints geven 404 of CORS errors

**Oplossing**:
1. Check of `vercel.json` correct is geconfigureerd
2. Verifieer dat `api/index.ts` bestaat
3. Bekijk de Vercel function logs:
   - Ga naar je project in Vercel Dashboard
   - Klik op "Functions"
   - Bekijk de logs voor errors

#### Build faalt

**Probleem**: TypeScript errors of missing dependencies

**Oplossing**:
1. Test lokaal eerst:
   ```bash
   npm install
   npm run build
   ```
2. Fix eventuele errors
3. Commit en push naar Git
4. Vercel zal automatisch opnieuw deployen

#### Routes werken niet (404 op refresh)

**Probleem**: Client-side routing werkt niet na page refresh

**Oplossing**: Dit zou niet moeten gebeuren met de huidige `vercel.json`, maar als het wel gebeurt:
1. Check of `vercel.json` de correcte rewrites heeft
2. Vercel Dashboard → Project Settings → General → kijk naar "Rewrites and Redirects"

### Environment Variables (Optioneel)

Als je later environment variables nodig hebt:

1. Ga naar Vercel Dashboard → je project
2. Klik op "Settings" → "Environment Variables"
3. Voeg variabelen toe voor Production/Preview/Development

### Custom Domain Toevoegen

1. Ga naar je project in Vercel Dashboard
2. Klik op "Settings" → "Domains"
3. Voeg je custom domain toe
4. Volg de DNS instructies
5. Wacht op DNS propagatie (kan tot 48 uur duren)

### Automatische Deployments

Na de eerste deployment:
- **Elke push naar main branch** → automatische productie deployment
- **Elke push naar andere branches** → automatische preview deployment
- **Elke pull request** → automatische preview URL

### Monitoring

1. **Function Logs**: Dashboard → Functions → bekijk realtime logs
2. **Analytics**: Dashboard → Analytics → bekijk traffic en performance
3. **Speed Insights**: Dashboard → Speed Insights → bekijk Core Web Vitals

### Support

- Vercel Docs: https://vercel.com/docs
- Vercel Discord: https://vercel.com/discord
- GitHub Issues: Open een issue in je repository

## Checklist voor Deployment

- [ ] Code geüpload naar Git repository
- [ ] `package.json` heeft correcte scripts
- [ ] `vercel.json` is correct geconfigureerd
- [ ] Lokale build test geslaagd (`npm run build`)
- [ ] Vercel account aangemaakt
- [ ] Project geïmporteerd in Vercel
- [ ] Deployment succesvol
- [ ] Website werkt op de Vercel URL
- [ ] API endpoints testen in browser
- [ ] Categorieën worden correct geladen
- [ ] Zoekfunctionaliteit werkt
- [ ] Mobiele weergave testen

Succes met je deployment! 🚀
