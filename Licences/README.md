# Bibliothèques tierces — O.R.B.I.T. 5.0 NEXUS RC3

Le paquet candidat actuel est `ORBIT_5.0_NEXUS_RC3.zip` (SHA-256 `d024c4a5500d7c0416053e4074d092758614ed8938e4cd8ae6f64ac12a793b2e`). Les notices intégrales incluses se trouvent dans `ORBIT/Docs/Licences tierces`.

- Qt, PySide6 et Shiboken6 6.12.1 : liaison dynamique, option LGPL v3, droits de remplacement et de débogage réservés. Le fichier séparé `ORBIT_QT_6.12.1_SOURCES.zip` contient les quatre archives sources amont de Qtbase, QtSvg, QtImageFormats et PySide/Shiboken (SHA-256 `7c74a9d60ea165b01ebde5ec5049791b2add4bfb59e847642e44bd614b6bf973`). Il n'est pas nécessaire pour installer ORBIT. Voir [obligations LGPL](https://www.qt.io/development/open-source-lgpl-obligations).
- Python 3.14.11 : licence PSF et notices embarquées.
- OpenSSL 3.5.10 : Apache 2.0, texte de licence embarqué, [sources](https://github.com/openssl/openssl/tree/openssl-3.5.10). La notice historique OpenSSL 3.0.15 de ce dépôt ne correspond plus au candidat actuel.
- SQLite 3.55.0 : domaine public, [sources et informations](https://sqlite.org/releaselog/3_55_0.html).
- Go 1.27.5 : notices LICENSE/PATENTS embarquées.
- Microsoft Visual C++ : bibliothèques d'exécution redistribuables sous conditions ; [liste officielle 2022](https://learn.microsoft.com/fr-fr/visualstudio/releases/2022/redistribution), [conditions](https://visualstudio.microsoft.com/license-terms/).

Le code propriétaire ORBIT n'est pas inclus dans les archives sources des dépendances. Ces informations documentent le candidat, sans certifier sa conformité complète ni autoriser sa publication tant que les droits et la qualification ne sont pas établis.
