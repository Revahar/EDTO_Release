# Confidentialité / Privacy

**Version 0.2.0 — Français | [English](#english)**

## Données traitées sur le PC

EDTO lit les fichiers de jeu autorisés (journaux, état courant, inventaires) afin d'afficher et de calculer les informations du commandant. Le profil local peut contenir identifiants de jeu, positions, progression, transactions de jeu, préférences, notes et caches. Le profil est conservé notamment sous `%APPDATA%\edto` sur Windows. Les sauvegardes et exports peuvent contenir ces mêmes informations. La clé Inara enregistrée est protégée par le mécanisme de stockage sécurisé de Windows via Electron. Le navigateur intégré peut conserver une session et des cookies selon les réglages. Les données locales restent sur l'appareil sauf échanges nécessaires décrits ci-dessous ou partage à l'initiative de l'utilisateur.

## Connexions externes

| Service | Finalité et données susceptibles d'être transmises |
|---|---|
| GitHub Releases | Vérification et téléchargement des mises à jour signées. Informations réseau habituelles (adresse IP, requête HTTP). |
| Spansh | Critères de recherche et système de référence pour trouver des destinations et comparer des données de marché. |
| Inara | Si configuré, appels de consultation de profil, escadron et objectifs communautaires. Identifiants nécessaires à la recherche et identifiants d'API requis. |
| EDDN | Si le collecteur est présent et actif, réception de données communautaires de marché. Une connexion révèle les informations réseau usuelles au relais. |
| Sites Web ouverts | Les sites consultés, services de connexion et cookies relèvent des règles de ces sites. |
| GitHub Issues, Discussions, Tipeee | Si l'utilisateur ouvre ces services, leurs propres politiques s'appliquent. |

Frontier CAPI reste en attente d'intégration opérationnelle pour cette version. Les informations de marché ne sont pas garanties en temps réel. Les fournisseurs de services peuvent traiter des données en dehors de l'UE selon leurs propres politiques.

## Contrôle et conservation

Les données du profil et les sauvegardes locales subsistent tant que l'utilisateur les conserve ou que les mécanismes de l'application les maintiennent. Les sauvegardes exportées sont sous son contrôle. Pour gérer ces informations, utiliser Paramètres et les fonctions de maintenance, supprimer les exports inutiles et fermer EDTO avant toute opération manuelle sur son profil. Ne jamais partager un profil entier, des secrets, des notes ou des journaux non anonymisés. La vérification automatique des mises à jour est désactivable.

Le mainteneur Revahar peut recevoir les informations que l'utilisateur transmet volontairement lors d'un signalement. Leur usage est limité à la réponse, au suivi des anomalies et à l'amélioration de la sécurité. Pour le suivi des signalements, la base envisagée est l'intérêt légitime du mainteneur à assurer l'assistance et la sécurité, sous réserve des droits de la personne concernée. Les messages privés d'assistance sont destinés à être conservés au maximum 12 mois après clôture, sauf obligation légale ou nécessité de conserver des éléments pour la défense de droits. Les tickets publics restent visibles et peuvent être indexés. Les demandes de retrait sont traitées dans la mesure des possibilités de la plateforme. Les signalements privés doivent être limités aux informations nécessaires.

Pour une question ou exercer les droits applicables (accès, rectification, effacement, limitation, opposition et portabilité selon les conditions légales), demander un canal privé au mainteneur via le [dépôt officiel](https://github.com/Revahar/EDTO_Release). Le [Discord officiel](https://discord.gg/v3MTVr9pb) permet également de demander un canal privé. Ne pas publier sa demande détaillée dans un ticket ou un salon public. Il est possible de saisir la [CNIL](https://www.cnil.fr/).

Politiques externes : [GitHub](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement), [Inara](https://inara.cz/), [Spansh](https://spansh.co.uk/), [EDDN](https://github.com/EDCD/EDDN), [Tipeee](https://fr.tipeee.com/).

## English

### Local processing

EDTO reads authorized game files (journals, status and inventories) to calculate and display commander information. The local profile may contain in-game identifiers, locations, progression, transactions, preferences, notes and caches. On Windows, the profile is stored notably under `%APPDATA%\edto`. Backups and exports may contain the same information. The saved Inara API key is protected by Windows secure storage through Electron. The embedded browser can retain sessions and cookies depending on settings. Local data stays on the device except for necessary communications described below or deliberate sharing by the user.

### External connections

| Service | Purpose and data that may be sent |
|---|---|
| GitHub Releases | Signed update checks and downloads, usual network information (IP address, HTTP request). |
| Spansh | Search criteria and reference system for destinations and market comparisons. |
| Inara | If configured, read-only profile, squadron and community goal lookups, required search identifiers and API credentials. |
| EDDN | If the collector is included and active, receiving community market data. The relay receives usual connection information. |
| Websites opened | Visited websites, login services and cookies are governed by those websites' policies. |
| GitHub Issues, Discussions, Tipeee | Their own policies apply when users open these services. |

Frontier CAPI operational integration is still pending for this release. Market information is not guaranteed to be real-time. Providers may process data outside the EU according to their own policies.

### Control and retention

Local profiles and backups persist while retained by the user or application mechanisms. Users control exported backups. Use Settings and maintenance features, delete unneeded exports, and close EDTO before manually modifying the profile. Never share complete profiles, secrets, notes or unsanitized journals. Automatic update checks can be disabled.

Maintainer Revahar may receive information voluntarily submitted in reports. It is used to respond, track defects and improve security. The intended lawful basis for report handling is the maintainer's legitimate interest in support and security, subject to the data subject's rights. Private support messages are intended to be retained for up to 12 months after closure, unless legally required or necessary for defending legal rights. Public reports remain visible and may be indexed. Removal requests are handled within platform capabilities. Private reports should contain only necessary information.

For questions or applicable rights (access, rectification, erasure, restriction, objection and portability subject to legal conditions), request a private channel from the maintainer through the [official repository](https://github.com/Revahar/EDTO_Release). The [official Discord](https://discord.gg/v3MTVr9pb) can also be used to request private contact. Do not post detailed privacy requests publicly. You may lodge a complaint with the [CNIL](https://www.cnil.fr/).

External policies: [GitHub](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement), [Inara](https://inara.cz/), [Spansh](https://spansh.co.uk/), [EDDN](https://github.com/EDCD/EDDN), [Tipeee](https://fr.tipeee.com/).
