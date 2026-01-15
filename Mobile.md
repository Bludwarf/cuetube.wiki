# Ajout de disque

## V1

1. Créer le disque sur un PC avec Firefox et le sauvegarder
2. Copier ses données depuis le Local Storage du PC
3. Ouvrir CueTube sur le mobile
4. Démarrer un debug entre les deux appareils : `about:debugging`
5. Coller les données vers le Local Storage du mobile
6. Ouvrir le lien de la vidéo sur le PC et envoyer le lien vers le mobile
7. Copier le lien sur le mobile
8. Ajouter le disque via le lien copié

## V2

1. Créer le disque sur un PC avec Firefox et le sauvegarder
2. Générer un QRCode de l'URL YouTube du disque (ou va l'appeler l'ID, mais ce serait plus court avec le vrai ID YouTube) ([exemple d'outil](https://qr.munb.me/url-qr))
3. Scanner le QRCode avec le mobile, pour copier l'ID du disque
4. Ouvrir CueTube sur le mobile
5. Ajouter le disque en collant l'ID du disque

## V3

Étape préalable aux autres versions, pour mettre à jour [youtube-cues](/Bludwarf/youtube-cues) : 

1. Cloner le dépôt à mettre à jour
2. Télécharger le dossier Google Drive contenant les disques ([exemple](https://drive.google.com/drive/u/0/folders/1WKl0QTL-qjKwQXmuZJWzSwZrzf0xxsYo))
3. Dézipper dans un dossier temporaire
4. Répartir les fichiers dans 3 niveaux de dossiers en fonction des 3 premières lettres du nom du fichier (exemple : `ABC.cue` -> `A/B/C/ABC.cue`) (utiliser le script `scripts/migrate-cues.js`)
5. Commit/push
