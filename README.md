# Caffeine Tracker : prototype web

Prototype web d'une application de suivi de la caféine, publié en mars 2026. Il m'a servi à préparer les écrans de l'application iOS [CaffeineTracker](https://github.com/ztalali09/CaffeineTracker), écrite ensuite en Swift.

## Fonctionnalités

- Ajout de boissons, avec favoris et boissons personnalisées
- Total du jour, caféine encore active et effet probable sur le sommeil
- Historique, graphiques et succès
- Limite quotidienne, heure de coucher et mode sombre
- Export des données en JSON

Quelques boissons d'exemple sont affichées au premier lancement. Les données restent dans le `localStorage` du navigateur. L'interface est en anglais et prévue pour un écran de téléphone.

## Technologies

Next.js 16, React 19, TypeScript, Tailwind CSS 4, Zustand (données), Recharts (graphiques) et composants shadcn/ui. La base du prototype a été générée avec v0, l'outil de Vercel.

## Installation

Il faut Node.js 20.9 ou plus récent, et pnpm.

```bash
git clone https://github.com/ztalali09/IOS.git
cd IOS/b_nXwkS7r6IcJ-1774012525662
pnpm install
pnpm dev
```

Le site s'ouvre sur http://localhost:3000.

## Limites

C'est un prototype : il n'y a ni compte, ni synchronisation, ni tests automatisés.

## Auteur

Zakaria Talali, projet réalisé seul : [portfolio](https://zakaria-talali.vercel.app)
