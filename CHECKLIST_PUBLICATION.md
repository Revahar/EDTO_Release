# Contrôles avant la mise en ligne — EDTO 0.2.0

Document de travail privé. Les fichiers dans public sont des projets de documents destinés à être relus et intégrés au dépôt de distribution. Aucune action distante n'a été effectuée par ce kit.

## Licence et notices

- [ ] Confirmer que les restrictions EDTO-BDL correspondent à l'intention de Revahar, notamment la redistribution et les usages dérivés. Faire relire juridiquement si nécessaire. La licence conserve les droits impératifs de l'utilisateur et les licences de tiers.
- [ ] Vérifier que les fichiers LICENCE, PRIVACY.md et THIRD_PARTY_NOTICES.md sont consultables avant le téléchargement et dans les deux distributions, y compris le parcours d'installation. Le script de packaging privé actuel copie des fichiers choisis. Le kit documentaire ne modifie pas ce script : intégrer les documents au processus de packaging avant de signer.
- [ ] Extraire la liste exacte des fichiers embarqués et relever les versions réelles, composants natifs, modèles vocaux, polices, icônes et données. Ne pas redistribuer de catalogue d'évaluation sans licence autorisant cette diffusion.
- [ ] Conserver le LICENSE Electron et LICENSES.chromium.html ainsi que la notice complète Node.js du runtime livré. Vérifier également tous les autres avis de copyright et les licences de bibliothèques et ressources réellement embarquées.
- [ ] ZeroMQ.js et libzmq : le code actuel prévoit une candidate EDDN privée distincte. Ne pas transformer cette candidate en release publique sans les validations et obligations propres au paquet effectivement livré. Si présents, vérifier également les dépendances natives et les obligations de fourniture du code ou des notices.
- [ ] Si Piper ou des voix sont livrés, identifier l'édition exacte du moteur et les conditions propres à chaque modèle. Ne pas supposer que tous les modèles partagent la licence du moteur.
- [ ] Comparer les inventaires installateur et portable. Ajouter les textes intégraux de licence et les éventuelles sources ou offres de sources requises à chaque paquet avant la signature. Le fichier THIRD_PARTY_NOTICES.md est un inventaire de préparation, pas un audit complet des binaires.
- [ ] Associer à la release les références et attributions requises pour les ressources et services externes. Vérifier les règles Frontier pour outils communautaires, marques, visuels et automatisations.

## Confidentialité

- [ ] Confirmer l'identité et un moyen de contact privé utilisable pour les demandes de droits, à ajouter dans PRIVACY.md et SECURITY.md. Le pseudonyme et le dépôt officiels sont utilisés dans le projet pour éviter de publier une adresse personnelle sans validation.
- [ ] Vérifier les flux en recette réseau (DNS, connexions, paramètres envoyés, fréquence, erreurs), ainsi que les cookies, clés Inara, exports, sauvegardes, diagnostics et éventuels autres services. Adapter la politique au binaire définitif. Ne pas présenter Frontier CAPI ou EDDN comme opérationnels si leur distribution n'est pas validée.
- [ ] Confirmer la base juridique proposée pour l'assistance et la sécurité, ainsi que la règle proposée de conservation de 12 mois après clôture des signalements privés. Mettre en place la suppression et une procédure d'exercice des droits. Identifier les destinataires, lieux de traitement, garanties de transfert et délais réels applicables, selon les traitements effectivement effectués. La politique de confidentialité reste un projet jusqu'à ces vérifications.
- [ ] Confirmer les contrôles utilisateurs, paramètres et emplacement des données avant publication.

## GitHub

Dans le dépôt public, ouvrir Settings → General → Features.

- [ ] Issues : activer. Les deux modèles FR/EN du kit sont dans .github/ISSUE_TEMPLATE.
- [ ] Discussions : activer, organiser les catégories Announcements, General, Q&A et Ideas. Les bugs reproductibles restent dans Issues. Le code de conduite figure à la racine.
- [ ] Sponsorships : activer l'affichage du bouton Sponsor si proposé et vérifier .github/FUNDING.yml.
- [ ] Security : activer le signalement privé de vulnérabilités (Settings → Code security, ou Security → Advisories). Vérifier que le lien de SECURITY.md ouvre le formulaire.
- [ ] Vérifier le lien Discord https://discord.gg/v3MTVr9pb et le lien Tipeee présents dans les deux README avant mise en ligne.
- [ ] Conserver les tags numérotés et leurs fichiers. Le canal stable doit rester actualisable.
- [ ] Préparer un message d'accueil dans Discussions expliquant les règles, les bugs et les suggestions. Brouillon ci-dessous.

## Galerie et documentation

- [ ] Revahar réalisera les captures officielles. La galerie est prête à les recevoir ; aucune capture de développement n'est incluse.
- [ ] Produire des captures fraîches depuis la version publique avec un profil fictif/anonymisé : tableau de bord, Commandant, Missions, Combat, Exploration, Recherche, Commerce et overlays en vol. Éviter les modules archivés et les données de compte, noms, identifiants, positions, clés ou chemins personnels.
- [ ] Ajouter les fichiers à public/assets/screenshots, puis renseigner les légendes FR/EN dans la galerie. Conserver les deux README, roadmaps, changelogs et notes de versions synchronisés.

## Brouillon Discussion de bienvenue

Bienvenue dans la communauté EDTO ! Cet espace accueille les questions, retours d'expérience et suggestions en français ou en anglais. Pour un bug reproductible, utilise Issues et précise la version et le contexte. Pour une vulnérabilité, utilise le signalement privé. Merci de ne pas partager de données personnelles, journaux complets ou clés API.

Welcome to the EDTO community! Use Discussions for questions, feedback and suggestions in English or French. For reproducible bugs, use Issues and specify your version and context. Report security vulnerabilities privately. Please avoid sharing personal data, complete journals or API keys.

## Références de vérification

- Code de la propriété intellectuelle, article L. 122-6-1 : https://www.legifrance.gouv.fr/codes/article_lc/LEGIARTI000044365559
- Code de la consommation, article L. 224-25-2 : https://www.legifrance.gouv.fr/codes/article_lc/LEGIARTI000044132948
- CNIL, information des personnes : https://cnil.fr/fr/informer-les-personnes
- GitHub Discussions : https://docs.github.com/fr/repositories/managing-your-repositorys-settings-and-features/enabling-features-for-your-repository/enabling-or-disabling-github-discussions-for-a-repository
- Signalement privé : https://docs.github.com/fr/code-security/how-tos/report-and-fix-vulnerabilities/configure-vulnerability-reporting/configure-for-a-repository
