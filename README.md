# 🎯 SHEARN - Plateforme d'Investissement avec Système de Parrainage

## 📋 Vue d'ensemble

**Shearn** est une plateforme d'investissement moderne et sécurisée offrant :
- 💰 Investissements entre 100€ et 200€
- 📈 Rendement de 0,05% par jour (configurable admin)
- 👥 Système de parrainage (1€ par filleul)
- 💳 Retraits après 1 mois + 20 parrains minimum
- 🌍 Français + Anglais
- 🛡️ Sécurité maximale (injections, XSS, CSRF, hachage MD)

---

## 📁 Structure du Projet

```
shearn-site.je/
├── frontend/                 # Application Vue.js / React
│   ├── public/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── store/
│   │   └── assets/
│   └── package.json
├── backend/                  # API Node.js / Express
│   ├── routes/
│   ├── middleware/
│   ├── controllers/
│   ├── models/
│   ├── utils/
│   └── server.js
├── docs/                     # Documentation
│   ├── SECURITY.md
│   ├── API.md
│   ├── DATABASE.md
│   ├── TELEGRAM_FLOWS.md
│   └── ADMIN_PANEL.md
└── .env.example
```

---

## 🔐 Sécurité (Priorité Maximale)

✅ **Authentification & Autorisation**
- JWT avec refresh tokens
- Vérification email obligatoire
- Hash bcrypt pour mots de passe
- Rate limiting sur endpoints critiques

✅ **Protection contre attaques**
- CSRF tokens sur formulaires
- Sanitization XSS
- Paramètres préparés SQL
- HTTPS obligatoire
- CORS configuré

✅ **Données sensibles**
- Tokens Telegram en variables d'environnement
- Encryption pour données critiques
- Audit logs pour admin panel
- Session timeouts

---

## 🚀 Déploiement

- **Frontend**: Netlify / Vercel
- **Backend**: Heroku / Railway / VPS
- **Base de données**: MongoDB / PostgreSQL
- **Authentification**: JWT
- **Paiements**: API Transcash/Neosurf/Paysafecard

---

## 📚 Documentation

Voir les fichiers dans `/docs/` pour :
- Architecture complète
- Flux Telegram
- Schéma base de données
- Endpoints API
- Design UI/UX

---

**Créé le**: 20 Juillet 2026
**Statut**: En développement
