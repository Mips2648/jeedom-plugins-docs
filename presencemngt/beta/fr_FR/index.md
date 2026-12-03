---
layout: default
title: Documentation Gestion présence
lang: fr_FR
pluginId: presencemngt
---

# Description

Le plugin **Gestion présence** permet de calculer la présence d'une personne ou d'un objet à partir de plusieurs conditions Jeedom. Chaque équipement représente une présence indépendante et expose trois commandes : le nombre de conditions vraies, la présence immédiate et la présence confirmée.

La présence immédiate sert aux actions qui peuvent être déclenchées dès qu'un indice est détecté, par exemple allumer une lumière. La présence confirmée applique les seuils et les conditions obligatoires configurés; elle convient aux actions qui nécessitent davantage de certitude.

# Versions supportées

| Composant | Version                     |
|-----------|-----------------------------|
| Debian    | Bookworm(12) & Trixie(13)   |
| Jeedom    | >= 4.6                      |

# Installation

Téléchargez et installez le plugin depuis le Market Jeedom, puis activez-le.

# Utilisation

## Créer un équipement

Depuis la page du plugin, cliquez sur **Ajouter**, donnez un nom à l'équipement et activez-le. Vous pouvez également lui associer un objet parent, une catégorie et une description comme pour les autres équipements Jeedom.

Un équipement doit être activé pour que ses commandes soient recalculées lors des changements des commandes utilisées dans ses conditions.

## Définir les conditions

Dans la section **Gestion des conditions de présence**, ajoutez une ligne par condition. Saisissez une expression Jeedom dans le champ **Présent si**; le bouton de sélection permet d'insérer une commande information.

Chaque ligne possède deux options :

- **Actif** : inclut la condition dans le calcul. Une condition inactive est ignorée.
- **Requis** : si cette condition est fausse, la présence confirmée est considérée comme absente, quel que soit le nombre des autres conditions vraies.

Une condition active vraie contribue de 1 au nombre de conditions vraies. Elle suffit à activer la commande **Présence**, même si une autre condition marquée comme requise n'est pas satisfaite. Une condition requise n'a donc pas d'effet sur la présence immédiate.

Les équipements sont recalculés lorsque les commandes référencées dans leurs expressions changent. Vous pouvez aussi configurer l'auto-actualisation de l'équipement si vous souhaitez un rafraîchissement périodique.

## Régler les seuils

- **Seuil de présence confirmée** : nombre minimal de conditions vraies nécessaire pour confirmer la présence. La valeur par défaut est `2`.
- **Seuil d'absence** : si le nombre de conditions vraies est inférieur ou égal à ce seuil, la présence confirmée passe à absent. La valeur par défaut est `0`.

Le seuil de présence confirmée doit être supérieur à zéro. Le seuil d'absence doit être positif ou nul et strictement inférieur au seuil de présence confirmée.

Lorsque le nombre de conditions vraies se situe entre les deux seuils, la commande **Présence confirmée** conserve son état précédent. Si une condition requise est fausse, le nombre utilisé pour le calcul confirmé est ramené à zéro; le nombre affiché par **Conditions vraies**, lui, reste le décompte réel des conditions actives vraies.

## Commandes créées

| Nom | Type | Fonction |
| --- | --- | --- |
| Conditions vraies | Numérique | Nombre de conditions actives évaluées à vrai, sans appliquer le veto des conditions requises. |
| Présence | Binaire | Vrai dès qu'au moins une condition active est vraie. |
| Présence confirmée | Binaire | État déterminé par les seuils et les conditions requises. |

Ces commandes peuvent être utilisées dans des scénarios Jeedom. Par exemple, **Présence** peut déclencher un éclairage réactif, tandis que **Présence confirmée** peut servir de condition à une action plus sensible.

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
