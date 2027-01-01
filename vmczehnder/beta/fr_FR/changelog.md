---
layout: default
title: Changelog VMC (Zehnder/Storkair)
lang: fr_FR
pluginId: vmczehnder
---

# Changelog

## 2027-01-01

- Ajout de la possibilité de brancher un boîtier CCEase ou ComfoSense sur le pi avec un deuxième adaptateur, afin de l'utiliser en même temps que Jeedom (voir documentation)
- Ajout de la commande *Température boîtier*, si un boîtier est configuré
- Mise à l'heure automatique de l'horloge du boîtier CCEase
- Ajout des ports `/dev/serial/by-path/...` dans la liste des ports série: ils restent identiques après un redémarrage du pi, contrairement aux ports `/dev/ttyUSB...`. Il est recommandé de modifier la configuration de vos équipements en conséquence (voir documentation)
- Le plugin détecte qu'une nouvelle version du service est disponible et l'indique dans le centre de messages, sur la page santé et sur la page de l'équipement
- Simplification de la page de l'équipement: un seul bouton pour installer ou mettre à jour le service, un autre pour appliquer la configuration et le redémarrer
- Il est nécessaire de mettre à jour le service via le bouton **Mettre à jour le service** pour profiter de cette version
- La commande *Connecté* tient désormais compte de la VMC: elle passe à 0 si la VMC ne répond plus au service, et la page de l'équipement ainsi que la page santé l'indiquent
- Sans boîtier branché sur le pi, les changements de vitesse et de température de confort sont pris en compte et affichés beaucoup plus rapidement
- Le service est arrêté et désinstallé du pi lors de la suppression de l'équipement ou de la désinstallation du plugin
- Correction du service qui pouvait ne plus se reconnecter à MQTT après une longue coupure du broker
- Après une coupure de MQTT, le service publie les valeurs actuelles et non plus toutes celles de la période de coupure
- Le port série configuré n'est plus perdu lors de la sauvegarde de l'équipement si l'adaptateur n'est pas détecté
- La page de l'équipement attend la réponse du service avant d'afficher les nouvelles valeurs après avoir rechargé la configuration ou réinitialisé le compteur des filtres
- Corrections mineures
- La page de configuration du plugin est désormais réservée aux administrateurs
- Debian 12 requis
- Debian 13 supporté
- Mise à jour de dépendances

## 2026-06-12

- Mise en place d'un nouveau flux de déploiement pour la documentation

## 2026-05-12

- Mise à jour de dépendances
- Jeedom v4.5 requis

## 2025-04-18

- Correction sur la reconfiguration du service qui ne fonctionnait pas dans certains cas
- Adaptation du client ID MQTT sous la forme "zehnder2mqtt-[ID aléatoire]" afin de permettre un monitoring plus facile

## 2024-12-25

- Mise à jour de dépendances
- Mise à jour de l'icône
- Jeedom v4.4 requis

## 2024-09-16

- Mise à jour de dépendances
- Traduction du plugin en anglais, allemand, espagnol, italien, portugais
- Version Debian 11 minimum requise

## 2024-06-01

- Compatibilité du service distant avec Debian 12
- Mise à jour de dépendances

## 2023-10-03

- Correction d'un problème potentiel lors de l'installation des dépendances
- Correction d'un problème potentiel en cas de connexion au broker MQTT sans utilisateur et mot de passe

## 2023-09-30

- Réécriture complète du plugin qui se base à présent sur MQTT pour les échanges entre Jeedom et le Pi distant branché à la VMC
- Mise à jour de la page liste des équipements
- Amélioration des champs de mot de passe
- Mise à jour de la gestion des dépendances v4.2
- Compatibilité Jeedom v4.4

> **Important**
>
> Le plugin et le démon distant nécessitent au minimum Debian Buster pour fonctionner, y compris donc pour le Pi distant branché à la VMC.
>
> Le plugin nécessite une installation fonctionnelle du plugin "MQTT Manager (MQTT2)", si ce plugin n'est pas encore présent sur votre système, il sera installé automatiquement avec la mise à jour mais vous devrez finaliser sa configuration (voir documentation de *MQTT Manager*).

## 2022-10-17

- Mise à jour de la présentation des commandes pour Jeedom v4.3

## 2021-02-06

- Nouvelle présentation de la liste des objets
- Amélioration de la mise en page de la configuration de l'équipement et des commandes

## 2020-06-18

- Correction d'un bug sur l'installation du démon
- Refonte des pages de configuration en vue de futures mise à jours pour permettre la modification des configurations de la VMC

## 2020-01-29

- Amélioration de la connexion avec le démon distant
- Correction du message d'erreur en cas d'erreur de connexion

## 2019-08-03

- Mises à jour en préparation du support de Jeedom v4 et PHP 7.3
- Utilisation d'un démon propre au plugin au lieu du démon générique afin d'éviter les effets de bord avec d'autres plugins

## 2019-03-19

- Ajout du délai configuré (visible dans l'onglet de configuration de votre VMC)
- Ajout de compteurs d'utilisation (disponibles sous forme de commandes info et visibles dans l'onglet de configuration de votre VMC)
- Ajout d'une action pour réinitialiser le compteur des filtres (dans l'onglet de configuration de votre VMC)
- Ajout de la commande filterError (binaire) indiquant que les filtres doivent être nettoyés ou remplacés
- Adaptation de la mise en page de l'écran de l'équipement pour correspondre à Jeedom v3.3

## 2019-03-15

- Ajout de la gestion des dépendances locales
- Synchronisation avec la VMC toutes les minutes au lieu de toutes les 5 minutes
- Amélioration de la gestion du démon
- Ajout de la récupération des logs du démon distant (toutes les 5 min)
- Ajout de la mise à jour automatique du démon distant après la mise à jour du plugin
- Ajout de la gestion de socat sur le Pi distant (pour connecter le module CCEase/comfoSense)

## 2019-03-02

- Réduction de l'utilisation CPU du démon distant

## 2019-02-25

Première version stable

# Documentation

[Voir la documentation]({{site.baseurl}}/{{page.pluginId}})
