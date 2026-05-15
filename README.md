# 🛍️ SHOPCORE - Marketplace Platform

**SHOPCORE** est une plateforme de marketplace moderne qui connecte les **fournisseurs** et les **clients** à travers Madagascar et l'international.

## 📋 Vue d'ensemble

- **Modèle**: Marketplace B2B2C (Fournisseurs + Clients)
- **Commission**: 20% pour SHOPCORE
- **Paiement**: Simultané (80% fournisseur, 20% SHOPCORE)
- **Devises supportées**: USD, EUR, Ariary (MGA), Dirham (AED)
- **Pays prioritaire**: Madagascar
- **Langues**: Français 🇫🇷 + Anglais 🇬🇧

## 🎯 Fonctionnalités principales

### Pour les Clients
- ✅ Inscription et authentification
- ✅ Parcourir les produits par catégorie
- ✅ Recherche et filtrage avancé
- ✅ Panier d'achat
- ✅ Paiement sécurisé multi-devises
- ✅ Historique des commandes
- ✅ Système de notation/avis
- ✅ Chat avec fournisseurs

### Pour les Fournisseurs
- ✅ Inscription et vérification
- ✅ Tableau de bord de gestion
- ✅ Gestion des produits (CRUD)
- ✅ Gestion des stocks
- ✅ Suivi des commandes
- ✅ Rapports de ventes
- ✅ Gestion des paiements

### Pour l'Admin (SHOPCORE)
- ✅ Tableau de bord général
- ✅ Gestion des utilisateurs
- ✅ Modération des contenus
- ✅ Rapports de revenus (20%)
- ✅ Gestion des devises
- ✅ Statistiques en temps réel

## 🛠️ Stack Technologique

### Frontend
- **Framework**: Next.js 14
- **UI Library**: React 18
- **Styling**: Tailwind CSS
- **State Management**: Zustand
- **HTTP Client**: Axios
- **Form Validation**: Zod

### Backend
- **Runtime**: Node.js
- **Framework**: Express.js
- **Database**: PostgreSQL
- **ORM**: Prisma
- **Authentication**: JWT + Bcrypt
- **Payment Gateway**: Stripe API
- **File Storage**: AWS S3 (ou Cloudinary)

### DevOps
- **Container**: Docker
- **Version Control**: Git + GitHub
- **CI/CD**: GitHub Actions
- **Deployment**: Vercel (Frontend) + Heroku/Railway (Backend)

## 📁 Structure du projet

```
shopcore/
├── frontend/                 # Application Next.js
│   ├── app/
│   ├── components/
│   ├── lib/
│   ├── public/
│   └── package.json
│
├── backend/                  # API Node.js + Express
│   ├── src/
│   │   ├── routes/
│   │   ├── controllers/
│   │   ├── models/
│   │   ├── middleware/
│   │   └── config/
│   ├── prisma/
│   ├── .env.example
│   └── package.json
│
├── docker-compose.yml        # Configuration Docker
├── .github/
│   └── workflows/           # CI/CD workflows
└── docs/                    # Documentation
```

## 🚀 Démarrage rapide

### Prérequis
- Node.js 18+
- PostgreSQL 14+
- npm ou yarn

### Installation

1. **Cloner le dépôt**
```bash
git clone https://github.com/niainaniavo5-code/moneco-app-.git
cd moneco-app-
```

2. **Frontend Setup**
```bash
cd frontend
npm install
cp .env.example .env.local
npm run dev
```

3. **Backend Setup**
```bash
cd ../backend
npm install
cp .env.example .env
npx prisma migrate dev
npm run dev
```

4. **Accéder à l'application**
- Frontend: http://localhost:3000
- API: http://localhost:5000

## 💳 Système de Paiement

### Flux de paiement
1. Client effectue un achat
2. Paiement traité via Stripe
3. **Fournisseur reçoit**: 80%
4. **SHOPCORE reçoit**: 20% (commission)
5. Paiements effectués simultanément

### Devises supportées
- 🇺🇸 USD (Dollar américain)
- 🇪🇺 EUR (Euro)
- 🇲🇬 MGA (Ariary malgache)
- 🇦🇪 AED (Dirham émirati)

## 🔐 Sécurité

- ✅ Authentification JWT
- ✅ Mots de passe chiffrés (Bcrypt)
- ✅ HTTPS obligatoire
- ✅ Protection CSRF
- ✅ Rate limiting
- ✅ Validation des données (Zod)
- ✅ Sanitization des entrées

## 📞 Support

- **Email**: support@shopcore.mg
- **WhatsApp**: +261 (XX) XXX XXXX
- **Documentation**: Voir le dossier `/docs`

## 📄 Licence

MIT License - Voir LICENSE.md

## 👥 Contributeurs

- **Owner**: niainaniavo5-code

---

**Version**: 1.0.0  
**Dernière mise à jour**: 15 Mai 2026  
**Status**: 🚀 En développement
