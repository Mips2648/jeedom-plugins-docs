---
layout: default
title: Documentation UrbanHello - Remi
lang: fr_FR
pluginId: urbanhello
---

# Description

Plugin permettant d'intégrer les réveils connectés UrbanHello Remi

# Versions supportées

| Composant | Version                     |
|-----------|-----------------------------|
| Debian    | Bookworm(12) & Trixie(13)   |
| Jeedom    | >= 4.6                      |

# Installation

Afin d’utiliser le plugin, vous devez le télécharger, l’installer et l’activer comme tout plugin Jeedom.

# Configuration du plugin

Renseignez les identifiants du compte UrbanHello, puis démarrez le démon. Celui-ci crée un équipement par Remi et reçoit les modifications en temps réel via WebSocket. En cas de coupure, il tente automatiquement de se reconnecter.

Une synchronisation périodique toutes les 15 minutes reste active, y compris lorsque le WebSocket fonctionne : elle récupère l'état complet des équipements, détecte les Remi ajoutés au compte et assure le rattrapage en cas de coupure.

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
