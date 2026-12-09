# Règles du projet OFI (pour Claude Code)

Open Football Intelligence : plateforme d'analyse du football, en français.

1. 100 % gratuit : aucune API payante, aucun abonnement, aucune carte bancaire. Signaler toute dépense d'hébergement avant de la rendre nécessaire.
2. Jamais de fausses données : si une donnée manque, afficher « Donnée indisponible auprès des sources actuellement connectées. »
3. Chaque donnée est reliée à une source et une date de récupération. Une estimation n'est jamais présentée comme un fait.
4. Aucun conseil de pari, aucune cote.
5. Clés API uniquement côté serveur (.env), jamais dans le frontend ni dans Git.
6. Connecteurs de sources indépendants et remplaçables. Respecter quotas et conditions d'utilisation (voir docs/SOURCES.md). Pas de scraping interdit.
7. Palette : violet (#8b3dff) et rose (#ff3d9a), thème clair/sombre, responsive mobile d'abord. Référence visuelle : index.html.
8. Ne déclarer une fonctionnalité terminée qu'après l'avoir testée (statuts : VALIDÉ, PARTIEL, À FAIRE, À VÉRIFIER, voir docs/ROADMAP.md).
9. Stack visée : React + TypeScript + Vite + Tailwind, Node/Express, PostgreSQL, Vitest, Playwright.
