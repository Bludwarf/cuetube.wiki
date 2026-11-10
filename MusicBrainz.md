# Ajout d'une vidéo multipiste depuis MusicBrainz

Faire une recherche du disque avec Google.

Ouvrir la ou les parutions (release) qui semblent correspondre.

> Exemple : <https://musicbrainz.org/release/1f8d308c-59d2-4493-a642-7e819dab2e38/discids>

Vérifier la durée du ou des disques dans l'onglet "ID de disque". N'oubliez pas :
* Le disque a peut-être un silence de 2s au début, mais pas la vidéo => durée différente de 2s
* Démarrer la dernière piste au temps indiqué par MusicBrainz dans YouTube

> Exemple de liste de pistes : <https://musicbrainz.org/cdtoc/jJyA7MwyPP84MaTI9pPTwjoV3Xk->

Noter l'id FreeDB puis faire une recherche de cet ID à cette URL : <http://www.freedb.org/freedb_discid_check.php>

Copier tout ce qui se trouve après `http://www.freedb.org/freedb/` dans l'URL trouvée. Au format `<genre>/<id>`.

> Exemple : `http://www.freedb.org/freedb/soundtrack/200d0313` donne `soundtrack/200d0313`.

Télécharger la cuesheet à l'URL suivante : `http://regeert.nl/cuesheet/?id=<genre>/<id>` dans le dossier `client/cues` en la renommant avec l'id de la vidéo YouTube.

Ouvrir la cuesheet avec un éditeur de texte en remplaçant :
* FILE (la partie entre guillemets) par l'URL complète de la vidéo sur YouTube

Faire un reload de cuetube

# Exemples MusicBrainz

- Collection [Jeux vidéos](https://beta.musicbrainz.org/collection/e2dd78ec-2f62-41a2-bb84-4f5d83b27d98)
- Libs JS:
  - https://github.com/Borewit/musicbrainz-api
  - https://github.com/maxkueng/node-musicbrainz

# OAuth2

Pour éviter les erreurs de CORS on envoie le token dans le body, comme indiqué dans la [doc](https://musicbrainz.org/doc/Development/OAuth2).

# Ajout d'une vidéo multipiste avec Picard

Installer Picard en activant les plugins.

Dans les options de Picard, section plugins installer "Generate Cuesheet" puis le cocher.

Faire une recherche du disque avec le champs en haut à droite.

Une fois l'album trouvé cliquer sur le bouton vert `TAGGER`, l'album apparait dans Picard.

Clic droit sur l'album > Plugins > Generate cuesheet

Ouvrir la cuesheet avec un éditeur de texte en remplaçant :
* FILE (la partie entre guillemets) par l'URL complète de la vidéo sur YouTube

La sauvegarder dans `client/cues`.

# Ajout d'une playlist avec Picard

Suivre la même procédure que pour une vidéo multipiste (ci-dessus) en s'arrêtant juste avant la copie du fichier cue dans `client/cues`. Sauvegarder à la place le fichier dans un autre endroit.

En effet il vaut mieux d'abord importer la playlist dans cuetube puis modifier le fichier cue créé pour ajouter les informations obtenues de Picard.

Informations Picard à ajouter au fichier généré par cuetube :
* `REM MUSICBRAINZ_ALBUM_ID <ALBUM_ID>` pour retrouver l'album à l'URL `https://musicbrainz.org/release/<ALBUM_ID>`
* `REM MUSICBRAINZ_ALBUM_ARTIST_ID <ARTIST_ID>` _(optionnel)_
* `REM DATE <YYYY-MM-DD>`

Puis pour chaque vidéo :
* `REM MUSICBRAINZ_TRACK_ID <TRACK_ID>` _(optionnel)_
* `REM MUSICBRAINZ_ARTIST_ID <ARTIST_ID>` _(optionnel)_