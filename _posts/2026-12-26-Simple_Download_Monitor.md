---
layout: post
title: "CVE-2026-155200 : mon premier CVE tenait dans un fichier texte"
category: WordPress
image: '/assets/images/cve/CVE-2026-155200.png'
author: mr0me
---

**Versions touchées :** jusqu'à 4.1.4. **Corrigée dans :** 4.1.5.

On imagine un premier CVE avec un terminal vert, trois nuits blanches et un sweat à capuche. Le mien a demandé de décompresser un zip. Le sweat est resté au placard.

## La cible
**Simple Download Monitor**, d'Arsenal21, est un plugin WordPress qui gère des fichiers à télécharger et suit les téléchargements. Qui dit suivi dit informations sur les visiteurs, et qui dit informations donne envie de savoir où elles finissent.

## La découverte
J'ai téléchargé le zip, je l'ai décompressé, et là, posé dans le dossier du plugin : `sdm-debug-log.txt`. Un journal à la racine d'un dossier web, c'est un journal intime oublié sur le paillasson.

Restait la vraie question : **qu'est-ce qu'on écrit dedans ?** Un fichier vide ne fait pas une faille.

## Suivre le fil dans VS Code
Avec `Ctrl+Shift+F`, j'ai cherché `sdm-debug-log`, qui mène à la définition :

```php
define('WP_SDM_LOG_FILE', WP_SIMPLE_DL_MONITOR_PATH . 'sdm-debug-log.txt');
```

Puis j'ai cherché `WP_SDM_LOG_FILE` et suivi les appels qui écrivent dans ce fichier. Selon le contexte, le journal peut recevoir des adresses IP, des noms d'utilisateurs, des détails de téléchargement et des données de débogage.

## La preuve
Sur une installation de test : j'active le mode Debug, je lance un téléchargement, je me déconnecte, puis je demande le fichier.

```bash
curl -i "http://localhost/wp-content/plugins/simple-download-monitor/sdm-debug-log.txt"
```

Un `200 OK` avec le contenu, et le journal n'a plus rien d'intime. Désactiver le mode Debug n'efface pas ce qui a déjà été écrit.

![capture du contenu, données personnelles masquées](/assets/images/cve/CVE-2026-161851_demo.png)

## Le correctif
J'ai ouvert un ticket GitHub, et l'éditeur a réagi vite. La version 4.1.5 déplace le journal dans un dossier protégé. Supprimez tout de même les anciens fichiers, et installez la **dernière version disponible** du plugin.

**Moralité :** avant de sortir l'artillerie, ouvrez le zip et lisez la liste des fichiers.

## Vérifier la CVE
- [CVE.org](https://www.cve.org/CVERecord?id=CVE-2026-155200)
- [NVD (NIST)](https://nvd.nist.gov/vuln/detail/CVE-2026-155200)
- [VulDB : VDB-460730](https://vuldb.com/vuln/460730)
- [Ticket GitHub #149](https://github.com/Arsenal21/simple-download-monitor/issues/149)
- [Commit du correctif](https://github.com/Arsenal21/simple-download-monitor/commit/82a56eba54b976b3ff1765d0fdf0693a7194d012)

