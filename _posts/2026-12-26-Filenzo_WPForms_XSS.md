---
layout: post
title: "XSS réfléchie dans File Upload For WPForms – Filenzo"
category: WordPress
author: mr0me
---

# XSS réfléchie dans l'extension File Upload For WPForms – Filenzo

## Résumé

J'ai signalé une faille de cross-site scripting (XSS) réfléchie dans l'extension WordPress **File Upload For WPForms – Filenzo**. La méthode qui construit l'URL du lien de fermeture d'une notification réutilisait des données de la requête HTTP sans les échapper avant leur insertion dans un attribut HTML.

Le signalement a été envoyé le **26 décembre 2026 à 09:53**. La vulnérabilité concerne les versions **antérieures à 1.1.5** (dont la version `1.1.4` testée). Un correctif a été publié dans la version **1.1.5 le même jour à 13:25**. Une demande d'attribution de CVE est en attente ; aucun identifiant CVE ne doit donc être considéré comme attribué à ce stade.

## Produit et versions concernés

- Produit : File Upload For WPForms – Filenzo
- Plateforme : WordPress, avec WPForms Lite
- Composant : panneau d'options du champ de téléversement (`upload.php`)
- Versions concernées : `< 1.1.5`
- Version vulnérable testée : `1.1.4`
- Version corrigée : `1.1.5`
- Interaction requise : un utilisateur authentifié ayant accès au constructeur de formulaires doit afficher la page concernée
- Statut CVE : demande d'attribution en attente

## Cause

La méthode `get_dismiss_admin_url()` assemble une URL à partir de `HTTP_HOST` et `REQUEST_URI` :

```php
private function get_dismiss_admin_url() {
    $scheme = is_ssl() ? 'https://' : 'http://';
    $host = $_SERVER['HTTP_HOST'];
    $request = $_SERVER['REQUEST_URI'];
    return $scheme . $host . $request . '&fileupfo-ignore-field-notice=1';
}
```

Cette valeur est ensuite insérée directement dans l'attribut `href` du lien de fermeture de la notification. Une requête HTTP spécialement construite peut ainsi injecter des caractères qui ferment l'attribut et ajoutent du HTML dans la réponse. Si cette réponse est interprétée dans un navigateur avec la session d'un utilisateur autorisé, le JavaScript injecté peut s'exécuter dans le contexte du site.

## Preuve dans le code et correctif

Le diff du fichier `upload.php` entre le code vulnérable et le tag `1.1.5` montre la cause et le correctif. Dans l'ancienne version, `HTTP_HOST` et `REQUEST_URI` étaient concaténés directement ; l'URL retournée était ensuite placée dans l'attribut `href` de la notification sans échappement HTML adapté.

![Diff du correctif Filenzo 1.1.5 dans upload.php : suppression de la concaténation de l'hôte et de l'URI de la requête](/assets/images/file_upload_wpform/diff_gitlab_code.png)

Le code corrigé construit désormais une URL d'administration à partir de paramètres contrôlés par l'application, ajoute un nonce puis échappe l'URL avant son insertion dans l'attribut :

```php
$url = add_query_arg(
    array(
        'page' => 'wpforms-builder',
        'fileupfo-ignore-field-notice' => '1',
        'view' => 'fields',
        'form_id' => $form_id,
    ),
    admin_url('admin.php')
);

$nonce_url = wp_nonce_url($url, 'fileupfo_ignore_notice');

return esc_url($nonce_url);
```

La différence entre les deux versions documente le flux de données non sûr puis sa correction. Elle constitue une preuve de la cause dans le code ; elle ne prétend pas, à elle seule, démontrer l'exécution d'une charge utile dans tous les navigateurs ou toutes les configurations.

## Preuve d'exploitation

Pour confirmer l'exploitabilité au-delà de la lecture du code, une requête a été forgée via Burp Suite (Repeater).

**Prérequis :** l'exploitation nécessite de connaître au préalable l'**ID du formulaire ciblé** (`form_id`), puisque le panneau d'options vulnérable n'est rendu que sur la page de constructeur du formulaire correspondant (`wp-admin/admin.php?page=wpforms-builder&view=fields&form_id=<ID>`).

La capture montre la requête envoyée depuis Burp Repeater avec la charge utile incluse dans le paramètre, ainsi que la réponse du serveur confirmant que le payload est reflété sans échappement dans l'attribut `href`:

![Requête Burp Repeater avec la charge utile XSS incluse dans le paramètre ciblant le formulaire](/assets/images/file_upload_wpform/success_exploitation.png)


Le développeur a répondu au signalement par courriel en confirmant brièvement que le problème était corrigé :

![Réponse par courriel du développeur au rapport de vulnérabilité : « Thank you. Fixed »](/assets/images/file_upload_wpform/gmail_response.png)

## Impact et limites

La faille permettait à des données de requête de contrôler une valeur insérée dans un attribut HTML. L'exploitation rapportée dépend de la façon dont le serveur et les intermédiaires traitent l'URI : l'encodage standard des URL par les navigateurs peut limiter la reproductibilité. Le diff établit la cause et la correction dans le code ; la portée pratique doit être évaluée selon l'environnement concerné.

## Chronologie

- **26 décembre 2026, 09:53** — signalement de la vulnérabilité.
- **26 décembre 2026, 13:25** — publication du correctif dans Filenzo `1.1.5`.
- **CVE** — attribution demandée, en attente.

## Recommandation

Mettez à jour Filenzo vers la version **1.1.5** ou une version ultérieure. Les valeurs provenant de la requête doivent être validées selon leur usage et échappées dans leur contexte de sortie HTML, notamment lors de leur insertion dans un attribut.