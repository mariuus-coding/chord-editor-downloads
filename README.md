# chordwn

[Français](#français) · [English](#english)

## Français

chordwn (avant : Chord Editor) écrit des partitions paroles et accords. On tape un texte simple, on obtient un PDF bien mis en page.

**C'est 100 % gratuit.**

- Site et version web : <https://chordwn.expwnprods.com>
- Version Windows : **[télécharger la dernière version](https://github.com/mariuus-coding/chord-editor-downloads/releases/latest)**, ou [voir toutes les versions](https://github.com/mariuus-coding/chord-editor-downloads/releases)

### Installer

Il faut Windows 10 ou 11, en 64 bits.

1. Dans la version choisie, sous « Assets », téléchargez `ChordEditor-Installation-<version>.exe`.
2. Ouvrez le fichier. L'installation se fait en un clic, sans droits d'administrateur, et l'application s'ouvre à la fin.
3. Pour une nouvelle version, faites la même chose : elle remplace l'ancienne, et vos chants ne changent pas.

Vos chants sont enregistrés dans `Documents\chordwn`, ou dans `Documents\Chord Editor` si vous aviez déjà l'application sous son ancien nom. Ils y restent si vous désinstallez l'application, depuis les paramètres de Windows.

### « Windows a protégé votre ordinateur »

Windows peut afficher ce message, car l'installeur n'est pas signé : un certificat de signature est souvent payant. Windows ne connaît donc pas l'éditeur. Le message ne dit pas qu'un virus a été trouvé.

Si vous avez téléchargé le fichier depuis cette page :

1. Cliquez sur « Informations complémentaires ».
2. Cliquez sur « Exécuter quand même ».

Votre navigateur peut aussi demander s'il faut conserver le fichier. Pour être sûr que c'est le bon, vérifiez son empreinte, comme ci-dessous.

Sur certains ordinateurs, Windows bloque les applications non signées sans proposer de continuer. Ne désactivez pas vos protections : utilisez la [version web](https://chordwn.expwnprods.com).

### Vérifier le fichier (SHA-256)

Chaque version contient un fichier `.exe.sha256`, avec l'empreinte de l'installeur. Dans PowerShell, depuis le dossier du téléchargement :

```powershell
Get-FileHash .\ChordEditor-Installation-1.2.0.exe -Algorithm SHA256
```

Les deux empreintes doivent être identiques, sans tenir compte des majuscules. Sinon, n'ouvrez pas le fichier et téléchargez-le à nouveau.

### Et le code ?

Ce dépôt ne contient que les téléchargements. Le code source n'est pas ici : les archives « Source code » que GitHub ajoute à chaque version ne contiennent que cette page.

## English

chordwn (formerly Chord Editor) writes lyrics and chords sheets. You type simple text, you get a PDF with a clean layout.

**It is 100% free.**

- Website and web version: <https://chordwn.expwnprods.com>
- Windows version: **[download the latest version](https://github.com/mariuus-coding/chord-editor-downloads/releases/latest)**, or [see all the versions](https://github.com/mariuus-coding/chord-editor-downloads/releases)

### Install

You need Windows 10 or 11, 64-bit.

1. In the version you want, under "Assets", download `ChordEditor-Installation-<version>.exe`.
2. Open the file. It installs in one click, without administrator rights, and the application opens at the end.
3. For a new version, do the same: it replaces the old one, and your songs do not change.

Your songs are saved in `Documents\chordwn`, or in `Documents\Chord Editor` if you already had the application under its former name. They stay there if you uninstall the application, from the Windows settings.

### "Windows protected your PC"

Windows may show this message because the installer is not signed: a signing certificate usually has to be paid for. So Windows does not know the publisher. The message does not say that a virus was found.

If you downloaded the file from this page:

1. Click "More info".
2. Click "Run anyway".

Your browser may also ask whether to keep the file. To be sure it is the right one, check its hash, as shown below.

On some computers, Windows blocks unsigned applications without offering to continue. Do not turn off your protections: use the [web version](https://chordwn.expwnprods.com).

### Check the file (SHA-256)

Each version has a `.exe.sha256` file, with the hash of the installer. In PowerShell, from the download folder:

```powershell
Get-FileHash .\ChordEditor-Installation-1.2.0.exe -Algorithm SHA256
```

The two hashes must be the same, ignoring upper and lower case. If not, do not open the file, and download it again.

### Where is the code?

This repository only has the downloads. The source code is not here: the "Source code" archives that GitHub adds to each version only contain this page.
