# marsAI

Plateforme web d'un festival international de courts métrages réalisés avec l'IA. Les réalisateurs soumettent leur film, l'équipe du festival les modère et les note, puis le site présente la sélection et les lauréats.

🔗 **Site en ligne :** https://marsai.vercel.app

Projet réalisé en équipe de 5, organisé en tickets et en branches par fonctionnalité.

## Fonctionnalités

**Côté public**
- **Soumission de film** : fiche réalisateur, film (titres, synopsis en langue originale et en anglais), collaborateurs, tags, images et **déclaration d'usage de l'IA** (type d'œuvre, outils utilisés, méthode).
- **Envoi de la vidéo** vers un stockage S3 (Scaleway), par URL présignée ou par le serveur, puis publication automatique sur YouTube en non répertorié.
- **Site qui change selon la phase du festival** : appel à films (phase 1), sélection et programme (phase 2), lauréats et bilan (phase 3), avec compte à rebours.
- Galerie et page détail des films, jury, partenaires, contact, inscription à la newsletter.
- Site bilingue **français / anglais**, bandeau cookies, Google Analytics, balises SEO et sitemap.

**Côté administration**
- Connexion par JWT, deux rôles : `admin` et `super_admin`.
- Répartition des films entre les membres du comité, avis et note pour chaque film, « drapeau vert » pour signaler ses coups de cœur.
- Décision finale par le super admin : statut du film (sélectionné, accepté, refusé, avec motif) et désignation des lauréats.
- Gestion du jury, des partenaires, des administrateurs et de la phase du festival (réservée au super admin).
- Envoi de newsletters via Brevo et tableau de bord statistique.

## Architecture

```mermaid
flowchart LR
    U[Visiteur / réalisateur] --> F[Front React<br/>Vercel]
    A[Admin / super admin] --> F
    F -->|API REST + JWT| B[API Express<br/>Render]
    B --> DB[(MariaDB / TiDB Cloud)]
    B --> S3[(Scaleway S3<br/>vidéos et images)]
    B -->|upload + suivi du statut| YT[YouTube Data API]
    B -->|emails et newsletters| BR[Brevo]
```

Points techniques :
- **API en couches** : routes, contrôleurs, services, middlewares. Requêtes SQL paramétrées (`mysql2`) et transactions pour les écritures liées.
- **Traitement en arrière-plan** : la vidéo est d'abord enregistrée sur S3, l'email de confirmation part tout de suite, et l'upload YouTube se fait ensuite. Un worker périodique vérifie le statut des vidéos sur YouTube.
- **Accès selon la phase** : un middleware n'ouvre certaines routes (soumission en phase 1, liste des films et du jury ensuite) que pendant la bonne phase du festival. Le super admin n'est pas limité.
- **Sécurité** : Helmet, CORS restreint aux domaines autorisés, limitation de débit (général, connexion, soumission, contact), mots de passe hachés avec bcrypt, connexion TLS à la base en production.

## Stack

| | |
|---|---|
| Front | React 19, React Router 7, Tailwind CSS, Framer Motion, i18next |
| Back | Node.js, Express, JWT, bcrypt, Multer, Helmet, express-rate-limit |
| Données | MariaDB 11 (local), TiDB Cloud (production) |
| Services | Scaleway S3 (AWS SDK v3), YouTube Data API, Brevo |
| Déploiement | Vercel (front), Render (API), Docker Compose (base locale) |
| Contenu | Sanity Studio pendant le développement, contenu figé ensuite dans le front |

## Lancer le projet en local

### Prérequis

- Docker et Docker Compose
- Node.js 18 ou plus, npm

### 1. Base de données

```bash
docker-compose up -d
```

Cela démarre MariaDB sur le port `3306` et phpMyAdmin sur http://localhost:8080 (utilisateur `festivalAi`, mot de passe `festivalAi`).

Importer ensuite le schéma :

```bash
docker exec -i mariadb mariadb -ufestivalAi -pfestivalAi marsAi < database/marsAi.sql
```

### 2. Variables d'environnement

Créer `backend/.env` :

```env
PORT=5000
NODE_ENV=development

DB_HOST=localhost
DB_PORT=3306
DB_NAME=marsAi
DB_USER=festivalAi
DB_PASSWORD=festivalAi

FRONTEND_URL=http://localhost:3000

JWT_SECRET=change_me
JWT_EXPIRES_IN=1d

YOUTUBE_API_KEY=
YOUTUBE_CHANNEL_ID=
YOUTUBE_CLIENT_ID=
YOUTUBE_CLIENT_SECRET=
YOUTUBE_REFRESH_TOKEN=

BREVO_API_KEY=
BREVO_LIST_ID=
BREVO_SENDER_EMAIL=
SMTP_HOST=smtp-relay.brevo.com
SMTP_PORT=587
SMTP_USER=
SMTP_PASSWORD=

SCALEWAY_ACCESS_KEY=
SCALEWAY_SECRET_KEY=
SCALEWAY_ENDPOINT=https://s3.fr-par.scw.cloud
SCALEWAY_BUCKET_NAME=
SCALEWAY_REGION=fr-par
SCALEWAY_FOLDER=

CONTACT_RECIPIENT_EMAIL=
CONTACT_EMAIL=
```

Créer `frontend/.env` :

```env
REACT_APP_API_URL=http://localhost:5000
```

### 3. API

```bash
cd backend
npm install
npm run dev
```

L'API démarre sur http://localhost:5000 (`/api/health` pour vérifier).

### 4. Front

```bash
cd frontend
npm install
npm start
```

Le site démarre sur http://localhost:3000.

### 5. Sanity Studio (optionnel)

Le dossier `cms-sanity/` contient le Studio Sanity utilisé pendant le développement. Le site déployé n'en dépend plus : son contenu a été figé en données statiques dans `frontend/src/content/`.

```bash
cd cms-sanity
npm install
npm run dev
```

## Structure

```
backend/
  Routes/        une route par ressource (films, jury, partenaires, phase…)
  Controllers/   lecture de la requête, appel du service, réponse
  Services/      logique métier, SQL, S3, YouTube, emails
  Middlewares/   authentification, rôles, phase du festival, upload, erreurs
  Jobs/          worker de suivi des vidéos YouTube
frontend/
  src/pages/     pages du site public et de l'administration
  src/components/
  src/i18n/      traductions fr et en
cms-sanity/      schémas du Studio Sanity
database/        schéma SQL complet
```
