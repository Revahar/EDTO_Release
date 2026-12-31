# Guide local de publication EDTO

Seul le contenu de `public` va dans Revahar/EDTO_Release. Garde ce guide, le modèle et les clés hors du dépôt public. L’archive ne contient aucun binaire.

## Initialisation

Depuis PowerShell, dans le dossier extrait, clone le dépôt dans un nouveau dossier. La copie remplace le README initial dans ce clone. Examine les changements avant toute publication.

```powershell
git clone https://github.com/Revahar/EDTO_Release.git
if ($LASTEXITCODE -ne 0) { throw "Échec du clonage" }
Get-ChildItem -LiteralPath .\public -Force | Copy-Item -Destination .\EDTO_Release -Recurse -Force
git -C .\EDTO_Release status --short --untracked-files=all
git -C .\EDTO_Release diff -- README.md
```

- Active Issues, Discussions, le bouton Sponsor personnalisé et le signalement privé des vulnérabilités si souhaité. La procédure détaillée est dans CHECKLIST_PUBLICATION.md.
- Relis le projet de licence propriétaire binaire EDTO-BDL 1.0, les mentions tierces et la politique de confidentialité. La licence du dépôt de développement reste inchangée. Confirme les conditions et mets les documents en cohérence avec les paquets.
- Complète les coordonnées publiques de contact. Les liens Discord et Tipeee fournis par Revahar figurent déjà dans les README.
- Compare les fonctionnalités annoncées à la recette Windows. Ne promets pas de date pour les modules futurs.

## À chaque version stable

1. Prépare `notes/vX.Y.Z.md` à partir du modèle. Pour la première sortie, relis le brouillon 0.2.0 déjà fourni. Ajoute les problèmes connus, les éventuelles migrations et les corrections vérifiées.
2. Construis et teste les deux paquets depuis le projet privé. Fais également la vérification des licences et de la confidentialité décrite dans CHECKLIST_PUBLICATION.md. Vérifie leur contenu, y compris les ressources embarquées, les notices et l’absence de secrets. Garde la correspondance avec le commit source dans ton suivi privé.
3. Signe localement avec la clé correspondant à la clé publique intégrée. Ne régénère pas la paire. Exemple depuis la racine du projet privé, après avoir défini les trois chemins absolus $clePrivee, $dossierPaquets et $depotPublic. Le dossier de sortie doit être neuf et hors des dépôts.

```powershell
$v = '0.2.0'
$setup = Join-Path $dossierPaquets "EDTO-Setup-$v-x64.exe"
$portable = Join-Path $dossierPaquets "EDTO-Portable-$v-x64.zip"
$notes = Join-Path $depotPublic "notes\v$v.md"
$manifest = Join-Path $dossierPaquets 'edto-update.json'
node scripts/edto-update-release.cjs sign stable $v "$clePrivee" "$setup" "$portable" "$notes" "$manifest"
if ($LASTEXITCODE -ne 0) { throw "Signature interrompue" }
Get-FileHash -Algorithm SHA256 -LiteralPath $setup,$portable
```

Les notes sont affichées en texte brut dans EDTO. Limite-les à 16 000 caractères et 64 000 octets. L’exemple signe la note française ; pour un manifeste bilingue, prépare au préalable un fichier UTF-8 réunissant les deux textes dans le dossier local de publication, puis utilise ce fichier comme $notes.

4. Une fois la documentation validée et envoyée sur main, prépare une GitHub Release sur un **nouveau tag** `vX.Y.Z` du dépôt public. Colle les notes FR et EN dans la description, dans deux sections distinctes, ajoute les empreintes SHA-256 et joins l’EXE et le ZIP sans les renommer. Publie cette version comme dernière version stable.
5. Télécharge les deux fichiers sans connexion à GitHub. Compare leurs empreintes aux originaux. En cas d’écart, arrête la procédure avant de toucher au canal stable.
6. Crée ou actualise la publication technique du tag fixe `edto-stable`, sans la désigner comme dernière version. Joins uniquement `edto-update.json` signé. Conserve une copie locale de chaque manifeste. Le fichier du canal doit rester remplaçable. Si les releases sont verrouillées, résous cette incompatibilité avant la première diffusion.
7. Vérifie https://github.com/Revahar/EDTO_Release/releases/download/edto-stable/edto-update.json et contrôle la recherche depuis EDTO. À version identique, aucune mise à jour ne doit être proposée. Pour les sorties suivantes, teste aussi depuis la version stable précédente.
8. Actualise les deux README avec le lien de téléchargement, puis ajoute en haut des deux CHANGELOG la date réelle, le lien vers les notes FR/EN et celui vers https://github.com/Revahar/EDTO_Release/releases/tag/vX.Y.Z en remplaçant le numéro. Retire le statut de préparation. Garde les anciennes entrées, notes, tags et pièces jointes. Pour corriger un binaire, publie un nouveau numéro.
