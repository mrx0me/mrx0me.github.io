---
layout: vulnerability_detail
title: "XSS réfléchie — File Upload For WPForms – Filenzo"
date: 2026-12-26
product: "WordPress — File Upload For WPForms (Filenzo)"
status: "CVE en attente"
summary: "Les versions antérieures à 1.1.5 inséraient une URL dérivée de la requête sans échappement dans l'attribut href d'une notification du constructeur WPForms. Corrigé en 1.1.5."
post_url: "/wordpress/2026/12/26/Filenzo_WPForms_XSS.html"
---

XSS réfléchie conditionnelle dans le panneau d'options du champ de téléversement, affectant les versions antérieures à 1.1.5 (la version 1.1.4 a été testée). Le diff du code de `upload.php` dans la version 1.1.5 montre la suppression de la concaténation de l'hôte et de l'URI de la requête, puis l'ajout d'une construction d'URL d'administration avec nonce et échappement via `esc_url()`. Le développeur a confirmé par courriel que le problème était corrigé. Signalement effectué le 26 décembre 2026 à 09:53 ; correctif paru à 13:25. La demande d'attribution de CVE est en attente.
