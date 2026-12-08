# Karimonaute

Site vitrine et boutique du porte-clés **Karimonaute** : une nuit étoilée où la lune passe du croissant à la pleine lune, puis les étoiles se rassemblent pour révéler le porte-clés.

- `index.html` : la page (aucune dépendance à installer)
- `moon.jpg` : texture lunaire NASA / LRO (domaine public)
- `karimonaute.webp` : photo détourée du porte-clés
- `og.jpg` : aperçu affiché quand le lien est partagé (WhatsApp, Instagram…)
- `favicon.png`, `apple-touch-icon.png` : icônes d'onglet et d'écran d'accueil

## Réglages (en haut du script dans `index.html`)

- `PRICE` : prix unitaire
- `SHIPPING` : forfait d'envoi postal par commande
- `IG_NAME` : nom Instagram affiché
- `IG_HANDLE` : pseudo Instagram exact, sans @ ; s'il est rempli, un bouton « Ouvrir Instagram » apparaît après la commande

## Ce qui aide à vendre

- **Packs Solo / Duo / Trio** dans le formulaire : l'envoi étant un forfait, le prix livré par pièce baisse quand on en prend plusieurs (calculé tout seul à partir de `PRICE` et `SHIPPING`, liste `PACKS` dans le script)
- **Taille réelle** : le porte-clés dessiné à l'échelle à côté d'une carte bancaire
- **Comment ça marche + FAQ** : rassure avant le formulaire (rien n'est payé sur le site)
- **Case « C'est pour offrir »** : ajoutée au message Instagram
- **Barre « Commander »** qui suit le scroll après l'intro et se cache près du formulaire
- **Effet 3D** : le porte-clés se penche sous la souris
- Données produit (`application/ld+json`) pour que Google affiche le prix

Le prix, la taille, la livraison et le paiement sont aussi écrits en clair dans la section « Infos pratiques » dans les balises `meta` et dans le bloc `application/ld+json` : pense à les modifier au même endroit si ça change.
