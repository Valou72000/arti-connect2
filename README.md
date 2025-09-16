# Arti'Connect Backend

Backend API pour la plateforme Arti'Connect - Connecter clients et artisans qualifiés.

## 🚀 Technologies utilisées

- **Node.js** avec Express.js
- **PostgreSQL** avec Sequelize ORM
- **JWT** pour l'authentification
- **Bcrypt** pour le hachage des mots de passe
- **Nodemailer** pour les emails
- **Multer** pour l'upload de fichiers
- **Joi** pour la validation des données

## 📋 Prérequis

- Node.js (version 16 ou supérieure)
- PostgreSQL (version 12 ou supérieure)
- npm ou yarn

## 🛠️ Installation

### 1. Cloner le projet
```bash
git clone <votre-repo>
cd articonnect-backend
```

### 2. Installer les dépendances
```bash
npm install
```

### 3. Configuration de la base de données

#### Installer PostgreSQL
- **Windows/Mac** : Télécharger depuis [postgresql.org](https://www.postgresql.org/download/)
- **Ubuntu** :
```bash
sudo apt update
sudo apt install postgresql postgresql-contrib
```

#### Créer la base de données
```bash
sudo -u postgres psql
CREATE DATABASE articonnect;
CREATE USER articonnect_user WITH PASSWORD 'votre_mot_de_passe';
GRANT ALL PRIVILEGES ON DATABASE articonnect TO articonnect_user;
\q
```

### 4. Configuration des variables d'environnement

Copier le fichier d'exemple et le modifier :
```bash
cp .env.example .env
```

Modifier le fichier `.env` avec vos configurations :
```env
# Configuration du serveur
PORT=5000
NODE_ENV=development

# Base de données
DB_HOST=localhost
DB_PORT=5432
DB_NAME=articonnect
DB_USER=articonnect_user
DB_PASS=votre_mot_de_passe

# JWT (IMPORTANT: Changez cette clé en production!)
JWT_SECRET=votre-secret-jwt-ultra-securise-de-64-caracteres-minimum

# Email (optionnel pour le développement)
EMAIL_HOST=smtp.gmail.com
EMAIL_PORT=587
EMAIL_USER=votre-email@gmail.com
EMAIL_PASS=votre-mot-de-passe-app
```

### 5. Démarrer le serveur

#### Mode développement (avec auto-reload)
```bash
npm run dev
```

#### Mode production
```bash
npm start
```

Le serveur démarre sur `http://localhost:5000`

## 🔧 Configuration avancée

### Email (Gmail)

1. Activer l'authentification à 2 facteurs sur votre compte Gmail
2. Générer un mot de passe d'application :
   - Aller dans les paramètres de sécurité Google
   - Sélectionner "Mots de passe des applications"
   - Générer un nouveau mot de passe pour "Mail"
3. Utiliser ce mot de passe dans `EMAIL_PASS`

### Variables d'environnement importantes

| Variable | Description | Défaut |
|----------|-------------|---------|
| `PORT` | Port du serveur | 5000 |
| `NODE_ENV` | Environnement | development |
| `DB_FORCE_SYNC` | Recréer les tables (⚠️ efface les données) | false |
| `JWT_SECRET` | Clé secrète JWT (OBLIGATOIRE en production) | - |
| `FRONTEND_URL` | URL du frontend pour CORS | http://localhost:3000 |

## 📁 Structure du projet

```
articonnect-backend/
├── config/
│   ├── database.js          # Configuration base de données
│   └── jwt.js               # Configuration JWT
├── middleware/
│   ├── auth.js              # Authentification
│   └── validation.js        # Validation des données
├── models/
│   ├── index.js             # Initialisation des modèles
│   ├── User.js              # Modèle utilisateur
│   ├── Project.js           # Modèle projet
│   └── Conversation.js      # Modèles messagerie
├── routes/
│   ├── auth.js              # Routes authentification
│   └── projects.js          # Routes projets et messagerie
├── utils/
│   ├── email.js             # Utilitaires email
│   └── upload.js            # Gestion des fichiers
├── uploads/                 # Fichiers uploadés
├── server.js                # Point d'entrée
├── package.json
└── .env                     # Variables d'environnement
```

## 🔗 API Endpoints

### Authentification
- `POST /api/auth/register` - Inscription
- `POST /api/auth/login` - Connexion
- `GET /api/auth/me` - Profil utilisateur
- `PUT /api/auth/profile` - Modifier le profil
- `POST /api/auth/change-password` - Changer le mot de passe

### Projets
- `GET /api/projects` - Liste des projets publics
- `POST /api/projects` - Créer un projet (clients)
- `GET /api/projects/my` - Mes projets (clients)
- `GET /api/projects/:id` - Détails d'un projet
- `PUT /api/projects/:id` - Modifier un projet
- `DELETE /api/projects/:id` - Annuler un projet

### Messagerie
- `GET /api/projects/conversations` - Mes conversations
- `POST /api/projects/conversations` - Créer une conversation
- `GET /api/projects/conversations/:id/messages` - Messages d'une conversation
- `POST /api/projects/conversations/:id/messages` - Envoyer un message
- `GET /api/projects/conversations/stats` - Statistiques messagerie

## 🧪 Tests

### Tester l'API avec curl

#### Inscription
```bash
curl -X POST http://localhost:5000/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{
    "nom": "Jean Dupont",
    "email": "jean@test.com",
    "motDePasse": "password123",
    "telephone": "0123456789",
    "ville": "Paris",
    "typeCompte": "client"
  }'
```

#### Connexion
```bash
curl -X POST http://localhost:5000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "email": "jean@test.com",
    "motDePasse": "password123"
  }'
```

#### Créer un projet (avec token)
```bash
curl -X POST http://localhost:5000/api/projects \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer VOTRE_TOKEN" \
  -d '{
    "titre": "Réparation plomberie",
    "description": "Fuite dans la salle de bain",
    "typeService": "Plomberie",
    "localisation": "Paris",
    "typePublication": "standard"
  }'
```

### Comptes de test prédéfinis

Le système crée automatiquement des comptes de test :

**Client :**
- Email : `client@test.com`
- Mot de passe : `password123`

**Artisan :**
- Email : `artisan@test.com`
- Mot de passe : `password123`

## 🐛 Résolution des problèmes

### Erreur de connexion à la base de données
```bash
# Vérifier que PostgreSQL fonctionne
sudo service postgresql status

# Redémarrer PostgreSQL
sudo service postgresql restart

# Vérifier les logs
sudo journalctl -u postgresql
```

### Erreur "JWT_SECRET not defined"
- Assurez-vous que `JWT_SECRET` est défini dans votre fichier `.env`
- La clé doit faire au minimum 32 caractères

### Erreur de permissions sur les uploads
```bash
# Créer le dossier uploads avec les bonnes permissions
mkdir -p uploads/{projects,users,documents,temp}
chmod 755 uploads
chmod 755 uploads/*
```

### Port déjà utilisé
```bash
# Trouver le processus utilisant le port 5000
lsof -i :5000

# Arrêter le processus
kill -9 PID_DU_PROCESSUS
```

## 🚀 Déploiement

### Variables d'environnement de production

```env
NODE_ENV=production
JWT_SECRET=votre-clé-ultra-sécurisée-de-production-64-caractères-minimum
DB_FORCE_SYNC=false
FRONTEND_URL=https://votre-domaine.com
```

### Avec PM2 (recommandé)

```bash
# Installer PM2
npm install -g pm2

# Démarrer l'application
pm2 start server.js --name "articonnect-api"

# Configurer PM2 pour le redémarrage automatique
pm2 startup
pm2 save
```

### Avec Docker

```dockerfile
FROM node:16-alpine
WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production
COPY . .
EXPOSE 5000
CMD ["npm", "start"]
```

## 📊 Monitoring et logs

### Logs de l'application
Les logs sont affichés dans la console en développement.

### Santé de l'API
- `GET /api/health` - Statut de l'API

### Statistiques
- `GET /api/auth/stats` - Statistiques utilisateurs (admin)
- `GET /api/projects/stats/dashboard` - Statistiques dashboard

## 🔒 Sécurité

### Bonnes pratiques implémentées
- Hachage des mots de passe avec bcrypt
- Authentification JWT
- Validation des données avec Joi
- Protection CORS
- Rate limiting
- Helmet pour la sécurité des headers

### Recommandations production
- Utiliser HTTPS
- Configurer un reverse proxy (nginx)
- Mettre en place des sauvegardes automatiques
- Monitorer les logs d'erreur
- Configurer des alertes

## 📞 Support

Pour toute question ou problème :
1. Vérifier la documentation
2. Consulter les logs d'erreur
3. Tester avec les comptes de test
4. Vérifier la configuration des variables d'environnement

## 🔄 Mise à jour

```bash
# Sauvegarder la base de données
pg_dump articonnect > backup.sql

# Mettre à jour le code
git pull origin main

# Installer les nouvelles dépendances
npm install

# Redémarrer l'application
pm2 restart articonnect-api
```

## 📈 Prochaines étapes

- [ ] Système de propositions/devis
- [ ] Notifications push
- [ ] Géolocalisation avancée
- [ ] Système de paiement (Stripe)
- [ ] API de vérification d'identité
- [ ] Cache avec Redis
- [ ] Tests automatisés

---

🎉 **Votre backend Arti'Connect est maintenant prêt !**
