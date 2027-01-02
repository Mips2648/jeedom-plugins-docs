---
layout: default
title: Documentation VMC (Zehnder/Storkair)
lang: fr_FR
pluginId: vmczehnder
---

# Description

Plugin permettant d'interfacer une VMC de la marque Zehnder - aussi connue sous les noms Storkair, ComfoAir, Wernig - via le port série (RS232) utilisé par le CCEase/ComfoSense.
Les modèles suivants devraient être compatibles, mais ils n'ont pas tous été testés:

- ComfoAir 180, 200, SL 330, 350
- ComfoD 250/350/450/550
- WHR 920/930/950/960

# Versions supportées

| Composant | Version                     |
|-----------|-----------------------------|
| Debian    | Bookworm(12) & Trixie(13)   |
| Jeedom    | >= 4.5                      |

# Installation matérielle

## Pré-requis

Vous aurez besoin d'un Raspberry pi ou de tout autre système tournant sous Debian ([voir les versions supportées](#versions-supportées)).
Si votre Jeedom est proche de la VMC, vous pouvez l'utiliser mais je conseille de séparer les 2 rôles.
La suite de la documentation suppose que vous avez un pi, différent de Jeedom.

Vous devez installer votre Raspberry pi, le connecter au réseau avec une IP fixe et activer ssh.
Ce Raspberry hébergera un démon qui assurera la connexion entre la VMC (via son interface série, voir ci-dessous) et le plugin (via MQTT). La connexion SSH sert à l'installation et la configuration du démon distant.

Le plugin nécessite une installation fonctionnelle du plugin "MQTT Manager (MQTT2)", si ce plugin n'est pas encore présent sur votre système, il sera installé automatiquement mais vous devrez finaliser sa configuration (voir documentation de *MQTT Manager*).

A ce stade, il est recommandé de déjà mettre à jour votre pi (apt-get update, apt-get upgrade) afin d'accélérer l'installation du démon plus tard (voir ci-dessous).

> **Important**
>
> sudo doit être installé sur la machine connectée à la VMC, l'utilisateur servant au plugin doit être dans le groupe sudoers et avoir le droit d'exécuter une commande sudo sans confirmer son mot de passe.

## Raccordement de la VMC

Le plugin communiquera avec la VMC par l'intermédiaire de l'interface RS232. Sur la VMC, cette interface est disponible:

- soit via un bornier (4 fils) sur lequel le CCEase est peut-être branché si vous en avez un,
- soit un port DB9,
- soit parfois un port RJ45.

![Image interface série](../images/connectorBoard_picture.jpg "Interface série")

![Schéma interface série](../images/connectorBoard_schema.png "Schéma interface série")

Il vous faudra connecter cette interface sur le Raspberry Pi.
Il existe des adaptateurs DB9-USB, c'est le plus simple si le port DB9 est présent sur votre VMC.

![Adaptateur db9-usb](../images/db9_usb_adaptor.jpg "Adaptateur db9-usb")

Si le port DB9 n'est pas présent, il existe aussi des adaptateurs de borniers vers DB9 pour ensuite brancher un adaptateur DB9-USB, à vous alors de brancher les fils au bornier de la VMC ou au port RJ45.

![Adaptateur bornier_db9](../images/bornier_db9_adaptor.jpg "Adaptateur bornier_db9")

## Raccordement d'un boîtier CCEase ou ComfoSense (facultatif)

La VMC n'a souvent qu'un seul port RS232: si le pi l'utilise, le boîtier mural ne peut plus y être raccordé. Vous pouvez dans ce cas brancher le boîtier sur le pi avec un deuxième adaptateur USB-RS232: le démon relaie alors les échanges entre le boîtier et la VMC, et les deux peuvent être utilisés en même temps que Jeedom.

- Seuls les fils de communication et la masse du boîtier vont sur l'adaptateur. L'alimentation 12V du boîtier reste raccordée à la VMC, **jamais à l'adaptateur USB**.
- Le boîtier ne fonctionne que si le démon tourne: il affiche une erreur de connexion si le service ou le pi est arrêté. Après un redémarrage du service, il peut lui falloir une vingtaine de secondes pour se reconnecter.
- L'horloge d'un CCEase est mise à l'heure automatiquement par le démon, y compris lors du passage à l'heure d'été ou d'hiver.

# Installation du plugin

> **Tip**
>
> Afin d’utiliser le plugin, vous devez le télécharger, l’installer et l’activer comme tout plugin Jeedom.

Il n'y a pas de configuration supplémentaire à effectuer ici.

# Configuration des équipements

## Création de l'équipement dans votre Jeedom

- Rendez-vous sur la page de configuration des équipements via le menu "Plugins", puis "Confort" et "VMC (Zehnder/Storkair)";
- Cliquez sur "Ajouter" et donnez un nom;
- Vous arriverez sur la page de configuration de l'équipement. Configurez-y les options habituelles de Jeedom et n'oubliez pas d'**activer** votre nouvel équipement.

L'onglet *Equipement* contient ensuite trois blocs, à compléter dans l'ordre:

1. *Connexion au pi*: les informations de connexion SSH;
2. *Ports série du pi*: les adaptateurs sur lesquels sont branchés la VMC et, éventuellement, le boîtier;
3. *Service sur le pi*: le statut et la version du démon, ainsi que les boutons pour l'installer et le configurer.

## Connexion au pi (configuration SSH)

Dans le bloc *Connexion au pi*, renseignez:

- *Adresse IP*: celle du Raspberry précédemment installé et connecté à la VMC;
- *Port SSH*: uniquement s'il est différent du port par défaut (22);
- *Utilisateur*: uniquement s'il est différent de "pi";
- *Mot de passe*: celui de cet utilisateur.

> **Important**
>
> L'utilisateur configuré doit être dans le groupe sudoers et avoir le droit de faire un sudo sans retaper le mot de passe.

**Sauvegardez** ensuite votre équipement avant de passer à l'étape suivante.

## Installation & configuration du démon

### Première installation

Après la sauvegarde de l'équipement, les listes déroulantes du bloc *Ports série du pi* devraient contenir les adaptateurs USB détectés sur le pi, par exemple *Prise USB 1.3 - ttyUSB0 (FT232R USB UART)*. Si ce n'est pas le cas:

- vérifiez les informations de connexion: adresse IP, utilisateur, mot de passe;
- vérifiez que l'adaptateur USB est correctement branché sur le pi;
- cliquez sur le bouton **Actualiser la liste des ports**.

Sélectionnez ensuite les ports:

- *Port série VMC*: le port de l'adaptateur branché sur la VMC;
- *Port série boîtier*: le port de l'adaptateur branché sur le boîtier CCEase ou ComfoSense. Laissez *Aucun* si vous n'avez pas de boîtier branché sur le pi.

> **Tip**
>
> Le port enregistré correspond à la prise USB du pi: laissez toujours chaque adaptateur branché sur la même prise. Si vous avez deux adaptateurs et que vous ne savez pas lequel choisir, débranchez celui du boîtier puis cliquez sur **Actualiser la liste des ports**: celui qui reste dans la liste est celui de la VMC.

**Sauvegardez** l'équipement puis, dans le bloc *Service sur le pi*, cliquez sur le bouton **Installer le service**. Cela peut prendre du temps: vous recevrez régulièrement des notifications sur l'avancement.

L'installation va:

- copier les fichiers nécessaires sur le pi (via SSH);
- installer les dépendances;
- démarrer le service.

Si tout se passe correctement, le service commence à envoyer les informations de la VMC et son *Statut* passe à *OK*.

### Mise à jour du service

Une mise à jour du plugin peut contenir une nouvelle version du service installé sur le pi. Dans ce cas, le plugin vous prévient dans le centre de messages et sur la page santé, et la page de l'équipement affiche la version disponible. Cliquez alors sur **Mettre à jour le service**.

Si le service est déjà à jour, le même bouton devient **Réinstaller le service**.

Les ports `/dev/ttyUSB...` configurés avec une version précédente du plugin sont remplacés automatiquement par la prise USB correspondante lors de cette mise à jour.

### Changement de configuration

Si vous changez un des ports série à utiliser, vous devez, après avoir sauvegardé l'équipement, renvoyer la configuration. Pour ce faire, vous pouvez cliquer sur le bouton **Appliquer la configuration & redémarrer**. Ce bouton sert aussi à simplement redémarrer le service.

## Suppression de l'équipement

Lorsque vous supprimez l'équipement ou désinstallez le plugin, le service est arrêté et désinstallé du pi, avec son environnement Python. Seuls les paquets système installés via apt (python3, pip...) sont conservés, car d'autres applications peuvent les utiliser.

Si le pi n'est pas joignable à ce moment-là, l'équipement est quand même supprimé. Vous pouvez alors désinstaller le service avec ces commandes, à exécuter sur le pi:

```bash
sudo systemctl disable --now zehnder2mqtt.service
sudo rm -f /etc/systemd/system/zehnder2mqtt.service
sudo systemctl daemon-reload
sudo rm -rf /opt/zehnder2mqtt
```

# Configuration de la VMC

L'onglet *Configuration* présente les informations lues depuis la VMC:

- les compteurs d'utilisation, avec un bouton pour réinitialiser le compteur des filtres;
- le débit d'insufflation et d'extraction de chaque vitesse de ventilation;
- les différents délais (interrupteur de la salle de bain, hotte, boost, avertissement pour les filtres).

Le modèle et les versions de la VMC sont affichés dans la partie *Informations* de l'onglet *Equipement*.

Ces informations sont mises à jour automatiquement à chaque démarrage du service. Il n'est donc normalement pas nécessaire d'utiliser le bouton **Recharger la configuration** de l'onglet *Equipement*. Si vous l'utilisez, les nouvelles valeurs s'affichent après quelques secondes.

# Commandes

Toutes les commandes créées se trouvent évidemment dans l'onglet *Commandes*.
Vous y trouverez un bouton pour recréer les commandes manquantes sur votre équipement. Il n'y a aucun risque à effectuer cette action, une commande existante ne sera jamais remplacée ni écrasée.

En plus des commandes d'info (vitesse de ventilation actuelle, températures mesurées...), mises à jour automatiquement, il existe:

- une commande pour chaque vitesse de ventilation (0-absent, 1-lente, 2-moyenne, 3-rapide) pour définir la vitesse de ventilation correspondante.
Vous pouvez utiliser ces commandes dans vos scénarios pour par exemple diminuer la vitesse en cas d'absence, de vacances ou pendant la nuit ou l'augmenter en cas d'augmentation de l'humidité dans la salle de bain et/ou la cuisine (via capteurs séparés).
- une commande pour définir la température de confort, acceptant une valeur entre 12°C et 28°C. La température de confort détermine l'utilisation ou non du bypass par la VMC (afin de refroidir la maison en cas de surchauffe, cf. manuel de la VMC). Il n'est pas recommandé de changer souvent cette valeur, la VMC se chargera de la gestion une fois la température définie et cette température est probablement déjà définie correctement dans votre installation.

La commande *Connecté* indique si le démon distant fonctionne **et** si la VMC lui répond. Elle passe à 0 si le service ou le pi est arrêté, ou si la VMC ne répond plus depuis une minute environ (câble débranché, mauvais port série...).

Si un boîtier CCEase ou ComfoSense est branché sur le pi, la commande *Température boîtier* donne la température ambiante transmise par le boîtier. Si elle est systématiquement trop haute ou trop basse, vous pouvez la corriger dans la configuration avancée de la commande, avec la formule de calcul (par exemple `#value# - 4`).

## Mode automatique, boost et ventilateurs actifs

Ces commandes ne sont créées que si un boîtier est branché sur le pi. La VMC n'a pas de commande pour ces réglages: le service simule un appui sur les touches du boîtier, puis vérifie le résultat sur ce que la VMC affiche.

- *Mode auto* et *Mode manuel*: en mode automatique, la VMC suit le programme horaire défini sur le boîtier CCEase. Avec un ComfoSense, c'est le boîtier qui gère ce mode: ces deux commandes et leur état ne fonctionnent pas.
- *Boost marche* et *Boost arrêt*: ventilation à la vitesse la plus haute pendant une durée limitée. Cette durée est réglée dans la VMC (paramètre P27 du boîtier) et affichée dans l'onglet *Configuration* de l'équipement.
- *Insufflation et extraction*, *Insufflation seule* et *Extraction seule*: choix des ventilateurs actifs. Ce choix reste actif jusqu'au prochain changement. Avec un seul ventilateur, il n'y a plus de récupération de chaleur.

Un changement peut prendre quelques secondes. Il n'est pas effectué si le boîtier affiche autre chose que son écran principal (menu, température, erreur...): le log du service l'indique.

> **Attention**
>
> *Extraction seule* met l'habitation en dépression. Avec un poêle ou une cheminée qui prend son air dans la pièce, les fumées et le monoxyde de carbone peuvent être aspirés dans l'habitation. La VMC passe aussi brièvement par ce mode pour aller vers *Insufflation seule*, et peut y rester si le changement échoue.

# Rendement

Le plugin calcule le rendement de la VMC via la formule du rendement sur air neuf: ηt = (T°C Air insufflé – T°C Air Neuf) / (T°C Air Extrait – T°C Air Neuf)

Le résultat obtenu donne une indication de l'encrassement de vos filtres: des filtres sales diminueront le rendement de la VMC.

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

# Vous aimez le plugin?

S'il vous facilite le quotidien, un petit soutien aide à faire vivre le projet.

[![Sponsor Mips2648](https://img.shields.io/badge/Sponsor-Mips2648-ea4aaa?logo=githubsponsors)](https://github.com/sponsors/Mips2648)
