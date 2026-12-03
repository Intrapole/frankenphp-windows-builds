# frankenphp-windows-builds

Builds Windows de [FrankenPHP](https://github.com/php/frankenphp) avec une version de PHP au choix
(par exemple FrankenPHP v1.14.1 + PHP 8.5, alors que le build officiel de la 1.14 embarque PHP 8.6).

Le workflow `.github/workflows/frankenphp-windows.yaml` reprend la recette du workflow officiel
`windows.yaml` de FrankenPHP v1.14.1, avec deux différences :

- la version de PHP (Thread Safe, x64) est imposée au lieu de « la dernière publiée sur downloads.php.net » ;
- pour PHP < 8.6, `frankenphp.c` est patché à la volée : FrankenPHP 1.14 définit lui-même le cache TLS
  de TSRM (`_tsrm_ls_cache`) parce que le `php8embed.lib` de PHP 8.6 ne le définit plus, alors que celui
  de PHP 8.5 le définit encore. Sans ce patch, l'édition de liens échoue sur un symbole en double.

## Lancer un build

```powershell
gh workflow run frankenphp-windows.yaml -R Intrapole/frankenphp-windows-builds -f frankenphp-version=latest -f php-version=8.5
gh run watch -R Intrapole/frankenphp-windows-builds
```

- `frankenphp-version` : `latest` (défaut, dernière release de FrankenPHP) ou un tag (ex. `v1.14.1`)
- `php-version` : `8.5` = dernière 8.5.x publiée, ou version exacte (`8.5.13`)
- `run-tests` : lance la suite de tests FrankenPHP (long, désactivé par défaut)

Un push qui modifie le fichier du workflow sur `main` lance aussi un build avec les valeurs par défaut
(latest / PHP 8.5).

## Récupérer le résultat

```powershell
gh run download -R Intrapole/frankenphp-windows-builds --pattern "frankenphp-*-windows-x86_64"
```

Le dossier obtenu a le même contenu que le zip officiel : PHP complet (avec `ext\`), `frankenphp.exe`,
`libwatcher-c.dll`, les DLL brotli et `pthreadVC3.dll`. `frankenphp version` affiche
`FrankenPHP <version> PHP <version> Caddy`.

Les artefacts sont conservés selon la rétention configurée pour l'organisation (7 jours actuellement) :
relancer le workflow pour en regénérer un.
