# O.R.B.I.T. — NEXUS

**Operational Records & Behavioral Inspection Tool**

ORBIT est une application Windows qui permet de consulter et de rechercher son historique d'activité local.

> **RC3 — candidat de test, non recommandé pour une utilisation quotidienne.** Le premier essai réel a révélé des problèmes d'interface sur petit écran et une anomalie ODK. L'ODK inclus est un diagnostic runtime réduit, et non le kit développeur complet. La validation finale est suspendue ; aucun remplacement du paquet publié n'est effectué à ce stade.

## Télécharger ORBIT

**Version finale : en préparation.**

[Versions de test et documents (Releases)](https://github.com/xPolxk/ORBIT-Releases/releases)

Le premier paquet autonome est en cours de qualification. Tant qu'aucune version n'apparaît dans les Releases, aucun installateur public n'est disponible.

Pour télécharger RC3 après publication, ouvrir sa section **Assets** et choisir `ORBIT_5.0_NEXUS_RC3.zip`. Le téléchargement ne requiert pas de compte GitHub. `ORBIT_QT_6.12.1_SOURCES.zip` contient les sources des bibliothèques tierces et n'est pas nécessaire à l'installation. `SHA256_ORBIT_RC3.txt` fournit les empreintes des deux archives. Ne pas utiliser le bouton vert **Code > Download ZIP** ni les archives automatiques **Source code** : elles ne contiennent pas le logiciel.

## Installation d'une version publiée

1. Télécharger l'archive ORBIT depuis les Releases.
2. Vérifier son empreinte SHA-256 si elle est fournie.
3. Extraire entièrement l'archive dans un dossier.
4. Suivre la notice accompagnant la version et ouvrir `Setup.exe` si présent.

Les versions candidates sont destinées aux tests et ne constituent pas une version stable. Ne pas désactiver les protections de Windows. Pour retirer une version portable, quitter ORBIT complètement et suivre sa notice de désinstallation.

## Confidentialité

L'utilisation doit respecter la vie privée des personnes concernées. Les utilisateurs doivent être informés des fonctionnalités de collecte et de leurs réglages. Ne partagez pas de rapports contenant des données personnelles.

## Licence

ORBIT est un logiciel propriétaire. Ce dépôt est destiné à la distribution, et non à la publication du code source. Les notices des dépendances sont dans `Docs/Licences tierces` du paquet et dans [Licences](Licences/README.md). Les droits accordés par les licences des bibliothèques tierces, dont la LGPL, restent intégralement applicables. Les composants Microsoft Visual C++ demeurent soumis à leurs [conditions de licence](https://visualstudio.microsoft.com/license-terms/) et ne sont pas licenciés sous LGPL. ORBIT n'est ni affilié à Microsoft ni approuvé par Microsoft. RC3 est non signée, destinée à la qualification Windows 11 x64 ; Windows 10 et les validations sur système vierge ne sont pas encore qualifiés.
