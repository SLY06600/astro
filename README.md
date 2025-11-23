# Retrograde Raspberry

Projet local (backend + frontend).

Racine du projet: `c:\Users\Baraduc\Desktop\retrograde-raspberry`

Commandes principales (PowerShell / Windows):

- Backend

```powershell
cd frontend\..\backend
npm install
npm start    # lance node server.js
```

- Frontend (Astro)

```powershell
cd frontend
npm install
npm start    # lance `astro dev` (même que `npm run dev`)
```

- Audit sécurité (frontend)

```powershell
cd frontend
npm audit fix           # corrige issues non rompantes
# si des vulnérabilités persistent et vous acceptez des breaking changes:
npm audit fix --force
```

Notes:
- Le backend écoute par défaut sur `http://localhost:3001`.
- Le frontend Astro est servi localement (développement) sur `http://localhost:4321/`.
- Après `npm install` vous pouvez voir des vulnérabilités listées par `npm audit`.

Si vous voulez, je peux:
- tenter de migrer/désinstaller la dépendance `porfolio-dev` qui entraîne des vulnérabilités bloquantes,
- ouvrir automatiquement la page sur chaque machine distante,
- commiter ces changements dans Git.
