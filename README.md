# MyBulk — application fitness progressive

MyBulk est une application web progressive (PWA) en français, pensée pour suivre l'entraînement, la nutrition et la progression personnelle.

## Fonctions disponibles

- Tableau de bord quotidien : calories, protéines, poids, séances et habitudes.
- Entraînement : programmes de salle, maison et extérieur, chronomètre de séance, suivi des séries, répétitions, charges et exercices cochés.
- Bibliothèque d'exercices : recherche par nom, groupe musculaire et matériel, avec conseils de réalisation et saisie d'une performance.
- Nutrition : journal alimentaire daté, calories et macros, objectifs modifiables.
- Progression : historique du poids, graphique, mensurations (taille, poitrine, bras, cuisse) et activités cardio.
- Récupération : hydratation, sommeil et checklist d'habitudes.
- Coach local : bilans automatiques simples à partir des données saisies (ce n'est pas un modèle d'IA connecté).
- Données : stockage local dans le navigateur, export et import JSON.
- PWA : installation possible et mode hors ligne pour l'application déjà chargée.

## Déploiement statique

Le dépôt peut être publié comme site statique sur Netlify :
- Build command : laisser vide.
- Publish directory : . (racine du dépôt).

## Limites connues avant une mise en production complète

- Aucun compte utilisateur, authentification ou synchronisation cloud n'est encore configuré. Les données restent sur l'appareil et dans le navigateur utilisés.
- Le coach est local et déterministe ; il n'appelle pas de service d'IA.
- Le journal alimentaire est saisi manuellement ; aucune base nutritionnelle externe ou lecture de code-barres n'est connectée.
- Aucune intégration Apple Health, Google Fit, montre connectée ou GPS n'est configurée.
- Les objectifs proposés sont des valeurs de départ modifiables, pas des recommandations médicales ou nutritionnelles personnalisées.

## Confidentialité et sauvegardes

Les données sont stockées dans localStorage du navigateur. Utilise régulièrement l'export JSON pour conserver une copie. Effacer les données du navigateur peut supprimer les données MyBulk non exportées.
