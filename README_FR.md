# AI-bulk-txt-optimizer — copie de Mahamat

## À quoi correspond ce code
**Atelier IA, amélioration de textes très longs par équipe d'agents** : `index.php` et `indexV2.php` (backend PHP + SQLite + interface SPA vanilla, sans framework), un README très complet (~38 Ko) et un gros texte d'exemple. 9 types de texte (discours, poème, presse, roman, essai, commercial, e-mail pro, juridique, généraliste), 17 agents prédéfinis plus agents sur mesure, chaîne Ouvriers → Synthétiseur → Vérificateur → Accélérateur avec superviseur périodique, diff mot à mot, édition bloc par bloc, relance unitaire, journal complet des prompts et réponses, console admin, rotation de 10 clés Agnes avec statistiques par clé, exports .txt/.md. Objectif affiché : monter en qualité sans inventer faits, chiffres ni citations.

On s'en sert ainsi : 1) PHP 8.0+ (`pdo_sqlite`, `curl`, `mbstring`), `php -S localhost:8000` en local ; 2) coller ses clés Agnes (10 max) et tester ; 3) charger le texte, choisir type et agents ; 4) lancer la production par blocs ; 5) relire le diff, corriger, exporter.

Clés API : Agnes (`https://apihub.agnes-ai.com/v1`, `agnes-3.0-flash`, compatible OpenAI). Limites visibles : **admin sans mot de passe par conception** — à ne jamais exposer en ligne sans protection ; clés éventuellement en `localStorage` (pas sur poste partagé) ; serveur PHP requis.

Utilité pour Mahamat : **brique texte prioritaire** pour Vitrine IA (pages commerces, fiches produits, scripts TikTok, e-mails) : multi-agents, vérification anti-invention, diff relisible avant livraison. Version généralisée du pipeline programme-LFI, donc à préférer pour ses usages.

## Fonctionnalités (d'après l'origine)
Voir description ci-dessus et README d'origine s'il existe. Ne pas supposer de fonction non présente dans les fichiers.

## Comment le lancer
PHP/SQLite : lancer avec Laragon (dossier dans C:\laragon\www) ou `php -S localhost:8787`, puis ouvrir http://localhost:8787. Vérifier les extensions PDO/SQLite.

## Prérequis et clés
- Clés API Agnes et/ou Mistral de Mahamat, à coller uniquement dans les réglages de l'outil ou en variable locale, jamais en dur dans le code, jamais dans GitHub.
- Connexion internet pour les API Agnes/Mistral, sauf moteur local.
- Respecter les quotas fournisseurs : parallélisme oui, contournement non.

## Origine exacte
- Auteur : Laurent Voanh
- Dépôt d'origine : LaurentVoanhcool/AI-bulk-txt-optimizer
- Lien source : https://github.com/LaurentVoanhcool/AI-bulk-txt-optimizer
- Copie prévue : https://github.com/mahamattahir37200-spec/AI-bulk-txt-optimizer
- Date de copie préparée : 17 décembre 2026
- Licence écrite dans le dépôt d'origine : aucune détectée. Autorisation publique de copier et améliorer rapportée par Mahamat (vidéos TikTok de Laurent) ; trace à conserver. Usage personnel de Mahamat, pas de vente du code, pas de publication sous le nom de Laurent.

## Problèmes détectés et corrections
Aucune clé réelle détectée au scan du 17/12/2026 (seuls des exemples fictifs de format sk- dans les placeholders, le cas échéant). Aucune correction de code faite : copie telle quelle selon la règle de Mahamat.


## À quoi ça peut servir dans ton outil autonome
Vidéos et visuels pour vitrine ia commerces de tours et contenu manettes sans visage ; brique agents / chat llm / orchestration de l'outil autonome.
