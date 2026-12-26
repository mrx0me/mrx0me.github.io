---
layout: vulnerability_detail
title: "Arsenal21 Simple Download Monitor — CWE-532"
date: 2026-11-21
product: "WordPress — Simple Download Monitor"
status: "CVE"
cve:
  - "CVE-2026-155200"
summary: "Versions <= 4.1.4 : fichier sdm-debug-log.txt accessible sans authentification dans un répertoire web."
post_url: "/wordpress/2026/12/26/Simple_Download_Monitor.html"
---

Le journal de débogage pouvait être placé sous `wp-content/plugins/simple-download-monitor/` et récupéré directement sans authentification. Le fournisseur a publié une version corrective après un signalement responsable.
