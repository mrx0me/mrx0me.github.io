---
layout: post
title: "CVE-2026-161851 : quand un bouton « Fermer » ouvre la porte à une XSS"
category: WordPress
image: "/assets/images/cve/CVE-2026-161851.png"
author: mr0me
---

**Versions touchées :** antérieures à 1.1.5 (testée sur la 1.1.4). **Corrigée dans :** 1.1.5.

## La cible
**File Upload For WPForms – Filenzo** est un plugin WordPress qui permet d'ajouter un champ de téléversement de fichiers aux formulaires WPForms. Il plaît pour une raison simple : il offre gratuitement une fonction normalement réservée à la version payante. Les visiteurs peuvent ainsi joindre un CV, une photo ou un PDF, et les fichiers atterrissent dans `/wp-content/uploads/wpxform-uploads/`.

Un plugin qui manipule des fichiers envoyés par des inconnus, ça donne envie d'aller voir sous le capot. Spoiler : la faille n'était pas dans l'upload, mais dans un modeste bouton « Fermer ».

## La chasse
J'ai téléchargé le zip depuis WordPress.org, ouvert le code dans VS Code et lancé un `Ctrl+Shift+F` (mode regex) pour trouver les données venant de la requête :

```
\$_(GET|POST|REQUEST|SERVER)
```

Dans `upload.php` :

```php
private function get_dismiss_admin_url() {
    $scheme = is_ssl() ? 'https://' : 'http://';
    $host = $_SERVER['HTTP_HOST'];
    $request = $_SERVER['REQUEST_URI'];
    return $scheme . $host . $request . '&fileupfo-ignore-field-notice=1';
}
```

Deux valeurs issues de la requête, recopiées sans les relire. En suivant les références de la méthode, on arrive au `href` du lien de fermeture de la notification, **sans `esc_url()`**. La porte est ouverte, et personne à l'entrée.

## La preuve
Avec Burp Repeater, j'ai envoyé une requête piégée vers le constructeur de formulaires. La réponse renvoyait ma charge, non échappée, dans l'attribut `href`.

![Burp Repeater](/assets/images/file_upload_wpform/success_exploitation.png)

## Les limites
La page visée est dans l'administration : il faut qu'un utilisateur autorisé la charge, et connaître le `form_id`. L'encodage des URL par les navigateurs peut aussi empêcher l'exécution. La réflexion est confirmée, pas l'exploitation dans tous les environnements.

## Le correctif
Signalée le 26 décembre 2026 à 09:53, corrigée à 13:25. Réponse du développeur : « Thank you. Fixed ». Court, efficace, on aime.

![Reponse](/assets/images/file_upload_wpform/gmail_response.png)


La version 1.1.5 construit l'URL avec `add_query_arg()` et `admin_url()`, ajoute un nonce et échappe le résultat avec `esc_url()`.

**Moralité :** même un bouton « Fermer » peut laisser quelque chose ouvert. Mettez à jour.


Je vérifie que la fiche est bien en ligne avant de te donner les liens.

La fiche est bien publique : elle a été publiée le 30 décembre 2026 et indique les versions 1.1.0 à 1.1.4 comme touchées, la 1.1.5 étant saine. Ajoute ce bloc à la fin de l'article :

## Références

- [CVE.org : CVE-2026-161851](https://www.cve.org/CVERecord?id=CVE-2026-161851)
- [NVD (NIST) : CVE-2026-161851](https://nvd.nist.gov/vuln/detail/CVE-2026-161851)
- [VulDB : VDB-466685](https://vuldb.com/vuln/466685)
- [Fiche du plugin sur WordPress.org](https://wordpress.org/plugins/file-upload-for-wpforms/)

**Score VulDB :** 4.3 en CVSS 3.1 et 5.3 en CVSS 4.0 (moyen).

