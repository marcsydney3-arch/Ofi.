# OFI – Open Football Intelligence

Plateforme gratuite et open source d'analyse du football : direct, matchs, clubs, joueurs, compétitions, classements, comparateur, modèles statistiques explicables.

> **État : maquette + cahier des charges.** Il n'y a pas encore de backend ni de données réelles. Rien n'est simulé : les blocs sans source affichent « Donnée indisponible auprès des sources actuellement connectées. »

## Contenu du dépôt

- `index.html` : interface violet-rose (ouvrir dans un navigateur). Contient un calculateur de Poisson réel (buts attendus saisis par l'utilisateur).
- `docs/SOURCES.md` : sources de données gratuites, limites et licences.
- `docs/ROADMAP.md` : état d'avancement et prochaines étapes.
- `CLAUDE.md` : règles du projet à donner à Claude Code.
- `.env.example` : variables d'environnement.

## Démarrer

1. Ouvrez `index.html` pour voir l'interface.
2. Copiez `.env.example` en `.env` et ajoutez votre clé gratuite football-data.org.
3. Lancez Claude Code dans ce dossier et demandez-lui de suivre `docs/ROADMAP.md`.

## Gratuité

Le logiciel est gratuit (licence MIT). L'hébergement et le nom de domaine ne sont pas gratuits à vie par défaut : une exécution locale est toujours possible.

## Bibliothèques open source prévues

| Rôle | Projet | Lien |
|---|---|---|
| Interface | React | https://react.dev |
| Build | Vite | https://vite.dev |
| Style | Tailwind CSS | https://tailwindcss.com |
| Graphiques | Recharts | https://recharts.org |
| Données distantes | TanStack Query | https://tanstack.com/query |
| Serveur | Express | https://expressjs.com |
| Base de données | PostgreSQL | https://www.postgresql.org |
| Tests | Vitest | https://vitest.dev |
| Tests navigateur | Playwright | https://playwright.dev |
| IA locale (optionnel) | Ollama | https://ollama.com |

Vérifiez la licence de chaque dépendance dans son dépôt avant publication.

## Licence

MIT, voir `LICENSE`. Les données des sources tierces gardent leurs propres licences (voir `docs/SOURCES.md`).
