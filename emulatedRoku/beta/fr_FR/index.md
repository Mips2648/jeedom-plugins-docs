---
layout: default
title: Documentation Roku
lang: fr_FR
pluginId: emulatedRoku
---

# Présentation

Le plugin **Emulated Roku** fait apparaître Jeedom sur le réseau local comme un ou plusieurs appareils Roku virtuels. Un équipement Jeedom correspond à un appareil émulé et possède son propre port réseau. Les commandes reçues de la télécommande ou d’un client compatible sont remontées dans Jeedom sous forme d’événements.

Les équipements peuvent notamment servir de cibles à des applications ou systèmes capables de découvrir et de piloter un appareil Roku sur le réseau local. Le plugin remonte les touches reçues ; il ne transforme pas les commandes d’information en commandes d’action Jeedom.

# Prérequis et compatibilité

| Composant | Version                     |
|-----------|-----------------------------|
| Debian    | Bookworm(12) & Trixie(13)   |
| Jeedom    | >= 4.6                      |

Le serveur Jeedom et les appareils clients doivent pouvoir communiquer sur le réseau local. La découverte d’un appareil dépend également de la configuration réseau et du pare-feu: les échanges locaux et la diffusion réseau nécessaires ne doivent pas être bloqués.

# Installation

1. Depuis le Market Jeedom, installez le plugin **Emulated Roku**, puis activez-le.
2. Dans la page de configuration du plugin, lancez l’installation des dépendances et attendez que leur état soit **OK**. Le plugin installe son environnement Python et les bibliothèques nécessaires.
3. Vérifiez que le démon du plugin est démarré.
4. Créez un équipement selon la procédure ci-dessous.

Après une mise à jour, si les dépendances sont signalées comme absentes ou incorrectes, relancez leur installation depuis la page de configuration du plugin.

# Création d’un équipement

1. Ouvrez **Plugins > Multimédia > Emulated Roku** et cliquez sur **Ajouter**.
2. Saisissez un nom explicite pour l’équipement. Vous pouvez aussi définir son objet parent, ses catégories, sa visibilité et son état d’activation.
3. Vérifiez le champ **Port**. À la création, le plugin attribue automatiquement le premier port disponible à partir de `8060`. Vous pouvez le modifier avec un port compris entre `1024` et `65535`, à condition qu’il ne soit pas encore utilisé sur votre installation.
4. Enregistrez l’équipement. S’il est activé et que le démon fonctionne, le serveur Roku virtuel associé est démarré.

Chaque équipement utilise un port distinct. Pour en créer plusieurs, ajoutez simplement un équipement. Désactiver un équipement arrête son serveur; le supprimer arrête également le serveur correspondant.

# Commandes et événements

Les commandes sont créées automatiquement lors de l’enregistrement de l’équipement. Ce sont des commandes **Info** qui reçoivent le nom de la touche pressée. Elles peuvent être utilisées comme déclencheurs ou conditions dans les scénarios Jeedom.

Les commandes disponibles couvrent les familles suivantes :

| Famille | Touches remontées |
| --- | --- |
| Navigation | Accueil, haut, bas, gauche, droite, sélection, retour |
| Lecture | Lecture/pause, retour rapide, avance rapide, replay instantané |
| Recherche et informations | Recherche, entrée, effacement, informations |
| Télécommande | Localiser la télécommande |
| Volume et alimentation | Volume +, volume -, muet, arrêt |
| Chaînes et entrées | Chaîne suivante, chaîne précédente, tuner, HDMI 1 à 4, AV |

# Changelog

[Voir le changelog](./changelog)

# Support

Si vous avez un problème, commencez par lire les derniers sujets en rapport avec le plugin sur [community]({{site.forum}}/tag/plugin-{{page.pluginId}}).

Si malgré tout vous ne trouvez pas de réponse à votre question, n'hésitez pas à créer un nouveau sujet en n'oubliant pas de mettre le tag du plugin ([plugin-{{page.pluginId}}]({{site.forum}}/tag/plugin-{{page.pluginId}})).

Il faudra au minimum fournir:

- une capture d'écran de la page santé Jeedom
- une capture d'écran de la page de config du plugin
- tous les logs disponibles du plugin, en niveau *INFO*, collés dans un `Texte préformaté` (bouton `</>` sur community), pas de fichiers!
- selon les cas, une capture d'écran de l'erreur rencontrée, une capture d'écran de la configuration posant problème...
