# Fathul Fattah - Admin & Portal

Plateforme web complète pour Fathul Fattah incluant un espace d'administration et un portail institutionnel public.

## 🎯 Fonctionnalités

### Espace Administration (Privé)
- Dashboard avec statistiques
- Gestion des utilisateurs (RBAC)
- Gestion des articles (Markdown + S3)
- Gestion des produits
- E-Radio, Musée VR, Médias
- Messagerie interne

### Portal Institutionnel (Public)
- Page d'accueil
- Articles publiés
- Événements
- Contact

## 🛠️ Stack

React 19 + Tailwind 4 + Express + tRPC + MySQL + S3

## 📦 Installation

```bash
pnpm install
pnpm db:push
pnpm dev
```

## 🚀 Build

```bash
pnpm build
node dist/index.js
```

---
© 2025 Fathul Fattah
