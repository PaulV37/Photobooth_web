# Photobooth – version web

Version navigateur de l'app iPad « Photobooth Valadon ». Aucun serveur, aucune installation : ce sont des fichiers statiques.

- `index.html` : tout le site (écrans, filtres, décors, galerie, options)
- `icon.png`, `manifest.webmanifest` : icône et ajout à l'écran d'accueil

## Mise en ligne

La caméra ne fonctionne qu'en HTTPS (ou sur `localhost`). Avec GitHub Pages : Settings > Pages > Deploy from a branch > `main` / root.

Test en local : `python3 -m http.server 8000`, puis http://localhost:8000

## À savoir

- Les photos restent dans le navigateur de l'appareil (IndexedDB). Effacer les données du site les supprime.
- Code des Options par défaut : 1234, à changer dans les Options. Il écarte les invités curieux ; ce n'est pas une vraie protection.
- Kodak Instant : impression directe en Bluetooth (Web Bluetooth) dans Bluefy sur iPad, ou Chrome sur Android et ordinateur. Ailleurs, le site utilise la fenêtre d'impression de l'appareil.
- Envoi par mail : depuis le compte Google du photobooth s'il est relié, sinon par le menu de partage de l'appareil.
- Grand angle : le site utilise le dézoom ou la deuxième caméra avant, si le navigateur les propose. Sinon un message s'affiche.
- Un site ne peut pas savoir si une imprimante est branchée : un message d'aide s'affiche après chaque impression.
- iPad et iPhone : Safari et Chrome n'ont pas accès au Bluetooth. Pour une Kodak, passer par « Envoyer » puis l'app Kodak.
- Accessoires (chapeaux, bonnets, rennes, couronnes) : visages détectés sur l'appareil avec [face-api](https://github.com/vladmandic/face-api) (licence MIT, dossier `faces/`). Aucune image n'est envoyée.
- Google Drive et mail : le site génère (Options) un petit script Google Apps Script à installer sur le compte du photobooth. L'adresse et la clé restent sur l'appareil, jamais dans ce dépôt.
