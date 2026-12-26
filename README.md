# Poulpe : téléchargements

Poulpe est un organiseur de projets pour Windows, macOS et Linux. Vos projets restent
des dossiers sur votre disque, avec leurs notes, tâches, agenda et comptes
rendus de réunion, et une messagerie chiffrée de bout en bout pour échanger
avec d'autres utilisateurs.

Pour vos projets de recherche, l'onglet R&D rassemble le temps passé, le code,
les pipelines de CI et les tests en un dossier de preuves, prêt pour un dossier
de crédit d'impôt recherche ou innovation (CIR, CII).

Ce dépôt ne contient que les installeurs.
**[Télécharger la dernière version](https://github.com/quetzalcoatl79/poulpe-releases/releases/latest)**

## Installer

**Windows 10 et 11** : téléchargez `poulpe-X.Y.Z-x86_64.msi` et lancez-le.
L'installeur n'est pas encore signé par un certificat : si Windows affiche
« Windows a protégé votre ordinateur », cliquez sur *Informations
complémentaires*, puis sur *Exécuter quand même*.

**Debian 12 et plus, Ubuntu 22.04 et plus** : téléchargez
`poulpe_X.Y.Z-1_amd64.deb`, puis :

```bash
sudo apt install ./poulpe_X.Y.Z-1_amd64.deb
```

**macOS 11 et plus, Apple Silicon et Intel** : téléchargez
`poulpe-X.Y.Z-macos-universal.zip`, ouvrez-le, puis glissez Poulpe dans le
dossier Applications. L'application n'est pas encore validée par Apple : au
premier lancement, macOS la bloque. Allez dans *Réglages Système*, puis
*Confidentialité et sécurité*, et cliquez sur *Ouvrir quand même*.

En réunion, le son de l'ordinateur s'enregistre à partir de macOS 14.4 (Poulpe
1.11) ; avant, seul le micro est enregistré. Sur Mac, le temps passé ne se
compte que dans Poulpe.

## Mettre à jour

À partir de la version 1.7, Poulpe signale lui-même chaque nouvelle version :
un bandeau s'affiche, et « Mettre à jour » télécharge l'installeur depuis cette
page, vérifie son empreinte puis le lance. Depuis une version plus ancienne,
installez la dernière version une fois à la main, comme ci-dessus.

Sur macOS, le bandeau signale la nouvelle version, mais ne l'installe pas :
téléchargez-la ici et remplacez l'application. Vos projets et vos réglages sont
conservés.

## Vérifier le fichier téléchargé

Chaque version publie un fichier `SHA256SUMS`. L'empreinte de votre fichier
doit être identique à celle de sa ligne :

- Windows (PowerShell) : `Get-FileHash .\poulpe-X.Y.Z-x86_64.msi`
- Linux : `sha256sum -c SHA256SUMS --ignore-missing`
- macOS : `shasum -a 256 poulpe-X.Y.Z-macos-universal.zip`

## Vous avez reçu une invitation ?

1. Installez Poulpe, puis ouvrez-le.
2. Page **Messages** : choisissez un pseudo, puis collez l'adresse **complète**
   de l'invitation dans le champ prévu. Elle contient un « # » : copiez-la en
   entier, depuis la barre d'adresse.
3. Créez votre profil : vous êtes en contact avec la personne qui vous a
   invité, vérifiés des deux côtés.

Le lien ne sert qu'une fois et expire au bout de 30 jours. Les messages et les
fichiers sont chiffrés de bout en bout : le serveur Poulpe ne peut pas les lire.

## Licence

MIT, voir [LICENSE](LICENSE).
