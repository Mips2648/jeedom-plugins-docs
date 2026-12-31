---
layout: default
title: Changelog Solaredge
lang: fr_FR
pluginId: onduleursolaredge
---

# Changelog

## 2026-12-31

- Mise à jour de dépendance composer
- La page de configuration du plugin est désormais réservée aux administrateurs

## 2026-12-11

- Affichage et copie de l'URL de redirection OAuth dans la configuration, avec validation de l'accès externe HTTPS
- Réorganisation de la configuration de l'application SolarEdge et vérification des informations avant la liaison ou l'actualisation du statut
- Création automatique de l'équipement lorsque SolarEdge fournit un identifiant de site après avoir effectuer le lien, sans créer de doublon
- Amélioration des messages de retour OAuth et redirection vers les équipements après une liaison réussie
- Remplacement de jQuery et Bootbox dans la configuration par les utilitaires Jeedom et les API DOM natives
- Amélioration des logs
- Mise à jour de dépendances

## 2026-10-28

> **Attention**
>
> Migration vers l'API SolarEdge v2: cette version introduit des changements incompatibles avec l'ancienne configuration. La connexion et les équipements doivent être reconfigurés; consultez la section migration de la documentation.

- Debian 12 & PHP 8.2+ requis
- Remplacement de la clé API par une liaison OAuth avec Client Id et Client Secret; renouvellement automatique des jetons
- Désactivation des anciens équipements v1 et suppression des anciennes tâches de rafraîchissement
- Configuration de plusieurs commandes de production par équipement: puissance, énergie par période et énergie totale
- Choix de la période et de l'unité selon la donnée récupérée
- Planification cron au niveau de l'équipement et de chaque commande; suppression du calcul basé sur le lever et le coucher du soleil
- Actualisation des caractéristiques du site et des équipements
- Extraction de la dernière valeur numérique disponible lorsque les derniers points de mesure valent `null`, en conservant les valeurs à zéro
- Mise à jour de la documentation pour la configuration et la migration vers l'API v2

## 2026-06-12

- Mise en place d'un nouveau flux de déploiement pour la documentation

## 2026-05-12

- Mise à jour de dépendances
- Jeedom v4.5 requis

## 2024-12-25

- Mise à jour de dépendances
- Mise à jour de l'icône

## 2024-10-17

- Mise à jour de dépendances
- Jeedom v4.4 requis

## 2024-09-16

- Traduction du plugin en anglais, allemand, espagnol, italien, portugais

## 2024-03-18

- Meilleure validation des dates / commandes de lever & coucher du soleil

## 2023-10-02

- Correction d'un problème avec la commande *Date de mise à jour*

## 2022-10-17

- Ajout du pourcentage de charge de batterie sur l'équipement "Puissance & Flux"
- Changement des heures de fonctionnement par défaut (si aucune configuration n'était réalisée) : précédemment de 4h00 à 22h00 et à présent de 0h00 à 23h59. Vous pouvez adapter la configuration du plugin si nécessaire
- Prise en compte des multiples onduleurs dans l'affichage des détails du site
- Mise à jour de la présentation des commandes pour Jeedom v4.3

## 2021-10-04

- Nouvelle présentation de la liste des objets
- Amélioration de la mise en page de la configuration de l'équipement et des commandes

## 2020-08-24

- Nettoyage de la mise en page pour la V4

## 2020-03-30

- Déplacement de la documentation

## 2020-03-27

- Ajout de vérification sur les valeurs configurées erronées pour éviter des erreurs
- Optimisations mineures.

## 2019-09-10

- Support Jeedom V4 et PHP 7.3

## 2019-03-19

- Mise en page de la page d'équipement au standard 3.3
- Ajout d'option pour le cron: gestion dynamique (comme précédemment), valeur fixe ou désactivé.

## 2019-03-15

- Changement vers un cron dédié au plugin
- Calcul dynamiquement de la fréquence du cron basé sur les heures de lever et de coucher du soleil pour maximiser le nombre d'exécution sans dépasser la limite autorisée des 300 requêtes par jour
- Ajout d'un second essai en cas d'erreur technique avec l'API Solaredge

## 2019-02-25

- Ajout d'une option pour choisir le type d'information à récupérer
- Ajout des unités sur les commandes
- Affichage des informations sur l'onduleur dans la page d'équipement

## 2018-11-06

- Ajout option pour récupérer les détails d'énergie: consommation, auto-consommation, achat et vente du réseau (si disponible dans votre installation)
- Changement mise en page de la page des commandes

## 2018-09-30

- Ajout des traductions en_US

## 2018-09-24

- Première version

# Documentation

[Voir la documentation]({{site.baseurl}}/{{page.pluginId}}/{{page.lang}})
