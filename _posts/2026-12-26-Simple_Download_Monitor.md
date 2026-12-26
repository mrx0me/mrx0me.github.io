---
layout: post
title: "CWE-532 : journalisation sensible dans Simple Download Monitor"
category: WordPress
author: mr0me
---

# Arsenal21 Simple Download Monitor : divulgation du journal web accessible

## Résumé

J'ai signalé une divulgation d'informations dans l'extension WordPress **Arsenal21 Simple Download Monitor**. Dans les versions jusqu'à la **4.1.4**, le fichier de journalisation `sdm-debug-log.txt` pouvait être écrit dans le répertoire du plugin, un emplacement généralement accessible depuis le navigateur.

La vulnérabilité a été enregistrée sous :

- **CVE** : CVE-2026-155200
- **VulDB** : [VDB-460730](https://vuldb.com/vuln/460730)
- **Soumission VulDB** : [Submit #1132780](https://vuldb.com/submit/1132780)
- **CWE** : CWE-532 — *Insertion of Sensitive Information into Log File*
- **Divulgation publique** : [Arsenal21/simple-download-monitor#149](https://github.com/Arsenal21/simple-download-monitor/issues/149)

Le fabricant a été contacté rapidement. Il a reconnu le problème et publié une version corrigée.

## Produit concerné

- Produit : Arsenal21 Simple Download Monitor
- Plateforme : WordPress
- Composant : journalisation du débogage
- Versions concernées : `<= 4.1.4`
- Accès requis pour l'exploitation : aucun, lorsque le fichier est encore présent et accessible

## Pourquoi le fichier est sensible

Le plugin peut définir le fichier de journal comme suit :

```php
define(
    'WP_SDM_LOG_FILE',
    WP_SIMPLE_DL_MONITOR_PATH . 'sdm-debug-log.txt'
);
```

`WP_SIMPLE_DL_MONITOR_PATH` pointe vers un emplacement situé sous `wp-content/plugins/`. Un serveur web sert normalement les fichiers de ce répertoire. Un journal placé à cet endroit peut donc être demandé directement, par exemple :

```text
https://example.com/wp-content/plugins/simple-download-monitor/sdm-debug-log.txt
```

Le fichier peut contenir des informations telles que :

- adresses IP ;
- noms d'utilisateurs ;
- détails de téléchargement ;
- contexte de débogage ;
- données techniques susceptibles d'aider à une nouvelle attaque.

La présence d'une vérification administrateur ou d'un nonce ne protège pas directement le fichier physique sur le disque : un nonce protège l'action PHP correspondante, pas l'accès HTTP à un fichier servi directement par le serveur web.

## Preuve de concept

Le scénario suivant décrit les conditions de reproduction :

1. Activer l'option **Debug** dans le plugin.
2. Déclencher un téléchargement.
3. Se déconnecter de WordPress.
4. Demander directement `sdm-debug-log.txt`.

Lorsque le serveur répond avec `200 OK` et retourne le contenu du fichier, la divulgation est confirmée :

```bash
curl -i "https://example.com/wp-content/plugins/simple-download-monitor/sdm-debug-log.txt"
```

Un fichier créé précédemment peut également rester accessible après désactivation du mode debug. Cette persistance peut exposer des informations historiques longtemps après la dernière génération du journal.

## Impact

Cette faille permet à une personne non authentifiée de consulter des informations liées aux téléchargements et aux utilisateurs, sans passer par l'interface d'administration.

La sensibilité dépend du contenu réellement enregistré. Dans le pire cas, les données peuvent permettre :

- la corrélation d'utilisateurs avec des adresses IP ;
- le suivi d'activités de téléchargement ;
- l'identification d'équipements ou d'environnements ;
- la collecte d'informations facilitant une phase ultérieure d'un test d'intrusion.

La configuration affectée doit être considérée comme exposée tant que le fichier existe dans un emplacement web accessible.

## Correction recommandée

Les mesures suivantes peuvent empêcher l'accès direct aux journaux :

- déplacer les logs hors du répertoire public du plugin, par exemple dans `wp-content/uploads/sdm-logs/` ;
- protéger le dossier par `.htaccess` ou par une configuration équivalente du serveur ;
- bloquer les fichiers `.txt` et `.log` placés dans le répertoire du plugin ;
- remplacer le nom du fichier fixe par un nom moins prévisible, sans considérer l'obscurité comme une mesure suffisante ;
- supprimer les anciens fichiers lors de la désactivation ou de la mise à niveau ;
- éviter d'enregistrer des identifiants, adresses IP ou autres données personnelles sans nécessité.

Il est recommandé de mettre à jour le plugin dès que la version corrective est disponible, puis de supprimer les anciens fichiers `sdm-debug-log.txt` déjà présents.

## Réponse du fournisseur

Le mainteneur a confirmé avoir reçu le signalement et a publié une mise à jour correcte. L'avis de VulDB indique que le fournisseur a été contacté rapidement, a répondu professionnellement et a livré rapidement une version corrigée.

Les détails officiels peuvent évoluer lors de la publication finale de la CVE. La CVE peut prendre jusqu'à 24 heures pour apparaître sur les flux cve.org et NVD.

## Références

- [Divulgation GitHub](https://github.com/Arsenal21/simple-download-monitor/issues/149)
- [VulDB — VDB-460730](https://vuldb.com/vuln/460730)
- [Soumission VulDB — #1132780](https://vuldb.com/submit/1132780)
- [CWE-532](https://cwe.mitre.org/data/definitions/532.html)
