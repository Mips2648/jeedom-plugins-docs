---
layout: default
title: Documentation Proxmox
lang: fr_FR
pluginId: proxmox
---

# Description

Plugin permettant la gestion d'un serveur (un noeud) Proxmox ou d'un cluster (plusieurs noeuds dans le même cluster) Proxmox, autrement dit **un et un seul** *datacenter* Proxmox.
Il est possible de récupérer toutes les ressources (noeuds, vms, stockage...) et toutes leurs propriétés (statut, mémoire, CPU, disque, adresse IP, temps d'activité, list des snapshots...)
Le plugin permet aussi de démarrer et arrêter les VMs et les containers ainsi que de prendre des snapshots et des backups.
Il dispose également d'une page santé spécifique résumant l'ensemble des informations de vos équipements.

# Versions supportées

| Composant | Version                   |
|-----------|---------------------------|
| Debian    | Bookworm(12) & Trixie(13) |
| Jeedom    | >= 4.5                    |
| PHP       | >= 8.2                    |
| Proxmox   | >= 9.2                    |

# Installation

Afin d’utiliser le plugin, vous devez le télécharger, l’installer et l’activer comme tout plugin Jeedom.

# Configuration de Proxmox

Le compte Proxmox utilisé doit pouvoir accéder aux ressources que vous souhaitez surveiller. La création des comptes et des permissions n'est pas décrite en détail ici; consultez la documentation officielle de Proxmox pour plus d'informations.

Cette configuration se fait sur le "datacenter" dans l'interface de Proxmox, menu "Permissions"

## Attribution des permissions

L'utilisateur ou le token utilisé par Jeedom doit disposer des permissions nécessaires aux fonctions que vous souhaitez utiliser.

Il n'est pas recommandé de donner le rôle "Administrator" à l'utilisateur ou au token utilisé par Jeedom. Les privilèges minimum requis pour que toutes les fonctions du plugin fonctionnent sont les suivants:

| Privilèges              | Noeud: infos | Noeud: actions | VM & LXC: infos | VM & LXC: actions | VM & LXC: backup & snapshot | Stockage: infos |
|-------------------------|--------------|----------------|-----------------|-------------------|-----------------------------|-----------------|
| Datastore.Allocate      |              |                |                 |                   | requis                      |                 |
| Datastore.AllocateSpace |              |                |                 |                   | requis                      |                 |
| Datastore.Audit         |              |                |                 |                   | requis                      | requis          |
| Sys.Audit               | requis       | requis         |                 |                   |                             |                 |
| Sys.Modify              |              | requis         |                 |                   |                             |                 |
| Sys.PowerMgmt           |              | requis         |                 |                   |                             |                 |
| VM.Audit                |              |                | requis          | requis            |                             |                 |
| VM.Backup               |              |                |                 |                   | requis                      |                 |
| VM.PowerMgmt            |              |                |                 | requis            |                             |                 |
| VM.Snapshot             |              |                |                 |                   | requis                      |                 |

Pour limiter les accès à ce qui est strictement nécessaire, créez un rôle personnalisé dans "Permissions" > "Roles", puis accordez-lui les privilèges listés ci-dessus. Selon le mode d'authentification choisi, vous attribuerez ce rôle à l'utilisateur, ou à l'utilisateur propriétaire et au token API.

Exemple:\
![Création du rôle](../images/proxmox_role.png "Création du rôle")

Vous trouverez plus d'information ici: <https://pve.proxmox.com/wiki/User_Management>

## Modes d'authentification

Le plugin propose deux modes d'authentification: par token API ou par mot de passe.

> **Tip**
>
> Le mode d'authentification recommandé est le token API avec séparation des privilèges activée. L'authentification par nom d'utilisateur et mot de passe reste possible. Dans les deux cas, il est recommandé de créer un rôle personnalisé limité aux privilèges requis par le plugin, indiqués dans le tableau ci-dessus.

### Token API

Ce mode est recommandé. Créez un token pour l'utilisateur Proxmox de votre choix dans la gestion des tokens de cet utilisateur. Laissez activée la séparation des privilèges afin que les droits du token puissent être gérés indépendamment. Attention, le token reste limité par les permissions de son propriétaire.

> **Tip**
>
> Dans ce mode, il est acceptable de créer le token sur l'utilisateur `root@pam` si vous avez bien limité les accès du token à ce qui est scrictement nécessaire pour votre utilisation dans le plugin.

Exemple:\
![Création du token](../images/proxmox_token.png "Création du token")

Lors de la création, Proxmox affiche une seule fois le secret du token. Copiez-le immédiatement pour le saisir dans Jeedom.\
Dans le plugin, renseignez le nom de l'utilisateur propriétaire dans "Utilisateur", son royaume dans "Royaume", l'identifiant du token dans "Token ID" et le secret affiché par Proxmox dans "Secret".

> **Attention**
>
> Proxmox emploie parfois les termes « Token ID » et « Token name » de manière interchangeable : ils peuvent désigner le nom choisi pour le token (par exemple `jeedom`) ou son identifiant technique complet, au format `[USER]@[REALM]![TOKEN_NAME]`. Dans le champ « Token ID » de Jeedom, renseignez uniquement le nom choisi, par exemple `jeedom`.

Dans "Permissions", vérifiez que l'utilisateur propriétaire du token dispose au minimum de permissions équivalentes à celles du rôle personnalisé (l'utilisateur peut être administrateur). Ajoutez ensuite une permission pour le token lui-même et attribuez-lui le rôle précédemment créé. Avec la séparation des privilèges activée, les droits effectifs du token sont l'intersection des droits du propriétaire et de ceux du token.

![Permissions token](../images/token_permissions.png "Permissions token")

Consultez la documentation Proxmox sur les [tokens API](https://pve.proxmox.com/pve-docs/pve-admin-guide.html#pveum_tokens) et la [gestion des permissions](https://pve.proxmox.com/pve-docs/pve-admin-guide.html#pveum_permission_management) pour les détails et les effets de la séparation des privilèges.

### Utilisateur et mot de passe

Si vous choisissez l'authentification par mot de passe, créez un compte Proxmox pour Jeedom dans "Permissions" > "Users". Il est recommandé d'utiliser un compte dédié avec un mot de passe réservé à cet usage.

Lors de la création, sélectionnez le realm "Proxmox VE authentication server" pour définir le mot de passe dans Proxmox:

![Création de l'utilisateur](../images/proxmox_user.png "Création de l'utilisateur")

Conservez le nom d'utilisateur, son realm et le mot de passe pour les saisir dans la configuration du plugin. N'activez pas la double authentification (2FA) pour ce compte: elle n'est pas prise en charge par le mode d'authentification par mot de passe du plugin.

Dans le menu principal "Permissions", cliquez sur "Add" puis "User permission" pour attribuer un rôle (voir la documentation de Proxmox pour plus de détails):

![Permissions utilisateur](../images/user_permissions.png "Permissions utilisateur")

# Configuration du plugin

Il faut saisir les informations suivantes dans la configuration du plugin:

- Nom d'hôte, domaine ou adresse IP de votre serveur (ou d'un des noeuds du cluster si vous en avez plusieurs). Vous pouvez configurer une liste de valeur vers chacun des noeuds **d'un même cluster / datacenter**, séparée par une virgule; exemple: `pve1,pve2,192.168.0.100,192.168.0.200`
- le port si différent du port par défaut (8006)
- un nom d'utilisateur et son royaume d'authentification, si différent de "pve" (="Proxmox VE authentication server", royaume par défaut pour les utilisateurs créés localement sur Proxmox)
- le Token ID et le secret (mode recommandé),
- ou le mot de passe de l'utilisateur Proxmox

Si le Token ID et le Secret sont tous deux renseignés, le plugin utilise le token, même si un mot de passe est également configuré. Pour utiliser le mot de passe, videz les deux champs du token. Un token incomplet n'est pas utilisé.

![Configuration plugin](../images/plugin_config.png "Configuration plugin")

Vous pouvez définir des tags à inclure ou à exclure pour filtrer les nouvelles machines virtuelles et les nouveaux containers créés dans Jeedom. Si des tags sont configurés pour l'inclusion, seules les ressources portant au moins l'un de ces tags seront créées. Une ressource portant un tag exclu ne sera pas créée.

Vous pouvez également choisir l'objet parent par défaut auquel rattacher les équipements afin de ne pas avoir à les déplacer ensuite. Le plugin ne l'assignera pas si un équipement du même nom existe déjà dans cet objet.

Vous pouvez enfin régler le délai d'actualisation des informations, de 30 secondes par défaut.

Enregistrez la configuration après chaque modification avant de démarrer le démon. Si votre configuration est correcte, son statut restera « OK ».

Vous pouvez aussi activer le panel pour le dashboard qui sera accessible via le menu *Accueil*:\
![Menu panel](../images/panel_menu.png "Menu panel")

# Panel

Le panel est très complet, il offre une vue globale de toute les ressources proxmox (les containers, les machines virtuelles et les espaces de stockage) organisées par noeuds. Il est possible d'effectuer toutes les actions sur les VMs directement depuis le panel et les informations sont mises à jours en temps réel.

![Panel](../images/panel.png "Panel")

# Fonctionnement du plugin

Dès que la configuration du plugin sera terminée, le démon devrait démarrer et essaiera de se connecter à Proxmox selon le délai configuré afin de synchroniser les informations.

Les équipements correspondant aux ressources auxquelles le plugin a accès sont automatiquement créés dans Jeedom et activés, sous réserve des filtres de tags configurés. Il n'est pas possible de créer un équipement manuellement. Le nom des équipements n'est pas modifiable sous Jeedom : il correspond au nom sous Proxmox.

La case **Activer** d'un équipement est en lecture seule : son état est géré par le plugin lors de la synchronisation. Un équipement est activé lorsque sa ressource figure dans la liste récupérée depuis Proxmox et désactivé lorsqu'elle n'y figure plus. Il n'est jamais supprimé automatiquement et sera réactivé si sa ressource réapparaît. Cet état est indépendant du statut de la ressource : une VM ou un container arrêté reste activé dans Jeedom tant que sa ressource est présente.

Les tags à inclure ou à exclure filtrent uniquement la création de nouveaux équipements. Modifier ces tags ne désactive pas les équipements déjà créés.

Il est possible de faire une synchronisation manuelle via le bouton dans la page des équipements.

Lors d'une action (prise d'un snapshot ou redémarrage d'une machine par exemple), l'état de l'équipement sera automatiquement actualisé également.

# Les commandes disponibles

## Les noeuds

Ces équipements disposent de plusieurs commandes info donnant le temps d'activité, l'utilisation CPU, disque et mémoire ainsi que des informations sur le nombre et le type de CPU et la version du kernel utilisé.
Les commandes actions suivantes sont également disponibles:

- **Redémarrer le noeud**: Arrête toutes les VMs et redémarre le noeud
- **Arrêter le noeud**: Arrête toutes les VMS et le noeud
- **Démarrer tout**: Démarre toutes les machines et les containers qui ont l'option "Démarrage automatique" activée
- **Arrêter tout**: Arrête toutes les machines virtuelles et les containers
- **Snapshot VM et CT actifs** : lance un snapshot de chaque équipement VM et conteneur du noeud dont le statut est en cours d'exécution. La rétention après création s'applique si elle est activée.

## Les machines virtuelles & containers

Plusieurs commandes info existent donnant entre autre le statut, le nombre de CPU et leur utilisation, la mémoire totale et l'utilisation, le temps d'activité, les adresses IPv4 et IPv6.

La commande **Liste des snapshots** contient leurs noms séparés par des virgules, du plus ancien au plus récent. La commande **Nombre de snapshots** indique leur nombre. L'entrée `current` de Proxmox est exclue des deux commandes. Les snapshots sans date sont placés en fin de liste.

Dans la configuration de chaque VM ou conteneur, la rétention permet de définir un âge maximal en jours et un nombre maximal de snapshots. Une valeur de `0` désactive la règle correspondante ; par défaut les deux règles sont désactivées. Lorsque les deux sont actives, les snapshots dépassant l'âge sont supprimés, puis les plus anciens si nécessaire pour respecter le nombre maximal.

La rétention peut être lancée après la création d'un snapshot par le plugin, une fois la tâche Proxmox terminée avec succès, et/ou chaque jour lors du cron quotidien du plugin pour prendre en compte les snapshots créés hors de Jeedom. Les équipements désactivés et les templates ne sont pas traités.

Les suppressions sont irréversibles. Elles sont consignées dans le log et effectuées une par une après confirmation de la tâche précédente. Si une date manque, si la liste est indisponible ou si une tâche échoue ou expire, le traitement s'arrête. Les limites s'appliquent à tous les snapshots de l'équipement, y compris ceux créés hors du plugin.

> **Tip**
>
> Pour remonter les adresses IP, il est nécessaire d'installer l'agent Proxmox sur les VMs et de l'activer (voir documentation Proxmox). Cet agent assurera aussi un état stable de votre VM lors des sauvegardes et snapshots.

Les commandes actions suivantes sont également disponibles:

- **Démarrer**: Démarre la machine virtuelle ou le container.
- **Arrêter**: Cela déclenche un arrêt propre de la machine virtuelle ou du container.
- **Arrêter immédiatement**: Cela coupe immédiatement et brutalement la machine virtuelle ou le container, cela peut endommager les données.
- **Pause**: Suspend la machine virtuelle ou le container
- **Reprendre**: Relance la machine virtuelle ou le container après avoir été suspendu
- **Snapshot**: permet de prendre un snapshot, il est possible de donner le nom du snapshot (optionnel) et une desription (optionelle également). Le nom doit être composé exclusivement de lettre et de chiffre ainsi que du caractère tiret bas (_) et doit commencer par une lettre. Si aucun nom n'est fourni ou si le nom n'est pas valide, un nom aléatoire sera généré par le plugin. Pour les VM, il est également possible de choisir d'inclure ou pas la RAM lors de l'utilisation de la commande dans un scénario.
- **Supprimer le plus ancien snapshot** : récupère la liste actuelle auprès de Proxmox et supprime le snapshot le plus ancien. Si aucun snapshot n'existe ou si une date manque, aucune suppression n'est effectuée.
- **Appliquer la rétention des snapshots** : applique immédiatement les règles de rétention configurées pour l'équipement, en arrière-plan. La commande de suppression du plus ancien reste indépendante de ces règles.
- **Backup**: permet de prendre une sauvegarde. Cette commande (de type message) a un champ 'email' qui peut contenir une adresse email à laquelle sera envoyé une notification une fois la sauvegarde terminée (email envoyé par votre serveur Proxmox) et un champ 'Options' dans lequel il faut indiquer chaque option voulue sous la forme *option=valeur* (utiliser un espace pour séparer plusieurs options; voir le tableau ci-dessous pour la liste des options disponibles); exemple: `mode=snapshot compress=zstd mailnotification=failure`

| Nom              | Description                                                                                                                        | Format                                                                                                                                                          | Valeur par défaut                                                    |
|------------------|------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------|
| storage          | Emplacement du backup                                                                                                              | Nom de la ressource de type stockage qui doit être configurée pour le type de contenu 'backup' et avoir le statut 'available'. Attention de respecter la casse. | Par défaut, le premier stockage respectant les critères est utilisé. |
| mode             | Mode du backup                                                                                                                     | les valeurs possibles sont: `snapshot`, `suspend`, `stop`                                                                                                       | `snapshot`                                                           |
| compress         | Compression backup                                                                                                                 | les valeurs possibles sont: `0`, `gzip`, `lzo`, `zstd`                                                                                                          | `lzo`                                                                |
| mailnotification | Spécifie quand envoyer une notification                                                                                            | les valeurs possibles sont: `always`, `failure`                                                                                                                 | `always`                                                             |
| remove           | Supprime les anciennes sauvegardes s'ils y en a plus que le maximum configuré pour le stockage choisi (voir configuration Proxmox) | les valeurs possibles sont: `0`, `1`                                                                                                                            | `1`                                                                  |

## Les stockages

Des commandes info donnent l'usage disque ainsi que le status de l'équipement.

Il est également possible de visualiser le type de contenu de celui-ci (backup, iso, disques des vms...); cette information est utile lors de l'utilisation de la commande "Backup" des machines virtuelles.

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
