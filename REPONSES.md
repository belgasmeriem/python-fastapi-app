# TP8 – Réponses

Branche : `feature/tp-strategies` – workflow : `.github/workflows/tp-strategies.yml`

**Q1.** 6 jobs : ubuntu-latest avec 3.11, 3.12 et 3.13 ; windows-latest avec 3.11, 3.12 et 3.13.

**Q2.** 6 jobs : 6 combinaisons de base, moins 1 exclue (windows-latest + 3.11), plus 1 ajoutée par include (ubuntu-latest + 3.14, experimental).

**Q3.** Exclure la combinaison 3.14 n'aurait aucun effet : exclude s'applique avant include, donc la combinaison 3.14 n'existe pas encore au moment de l'exclusion. Elle serait ajoutée ensuite par include.

**Q4.** Avec fail-fast: true : X jobs réussis, Y échoués (Windows), Z annulés. Avec fail-fast: false : tous les jobs vont au bout, seuls les jobs Windows échouent, aucun n'est annulé. On choisit true pour un retour rapide et économiser des minutes (PR où un échec suffit à bloquer) ; false pour connaître toutes les combinaisons en échec (compatibilité, release).

**Q5.** (1) Limiter la consommation de runners et de minutes (coûts, quotas de concurrence). (2) Protéger une ressource partagée (base de test, API tierce avec limite de requêtes, environnement de staging) contre trop d'accès simultanés.