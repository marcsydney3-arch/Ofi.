# Sources de données gratuites

Dernière vérification : 9 décembre 2026. Les offres changent : revérifiez avant de vous y fier.

| Source | Lien | Ce qu'elle apporte | Limites connues | Statut |
|---|---|---|---|---|
| football-data.org | https://docs.football-data.org/general/v4/policies.html | Scores, calendriers, classements, effectifs | Offre gratuite : 10 requêtes/min avec clé. Environ 12 compétitions. Événements du direct possiblement retardés (~5 min, d'après un retour d'utilisateur). Usage personnel/éducatif d'après des sites tiers. | À VÉRIFIER (conditions d'usage) |
| openfootball | https://github.com/openfootball | Calendriers et résultats, domaine public, sans clé | Pas de direct, pas de statistiques détaillées. Mises à jour par la communauté. | Utilisable |
| StatsBomb Open Data | https://github.com/statsbomb/open-data | Données d'événements détaillées (historique, certaines compétitions) | Pas de direct. Mention de la source et logo StatsBomb obligatoires si vous publiez des analyses. Accord d'utilisation à lire. | Utilisable sous conditions |
| API-Football | https://www.api-football.com/pricing | Couverture large, direct, événements, compositions | Offre gratuite : 100 requêtes/jour, sans carte bancaire. Insuffisant pour un direct continu. | Utilisable en complément |
| TheSportsDB | https://www.thesportsdb.com | Métadonnées et visuels collaboratifs | Conditions et quotas non vérifiés ici. | À VÉRIFIER |

## Non retenu

Sofascore, Flashscore, FotMob, FBref : pas d'API publique documentée trouvée ici. Le scraping n'est pas retenu tant que leurs conditions d'utilisation n'ont pas été lues et ne l'autorisent pas. Les points d'accès non documentés ne sont pas des sources fiables.

## Règles

- Un connecteur par source, remplaçable.
- Respect des quotas (cache, polling adapté : fréquent pendant un match, rare sinon).
- Chaque donnée affichée porte sa source et sa date de récupération.
- Pas de xG, blessures ou compositions « probables » sans source qui les fournit.
