# frankenphp-windows-builds

Builds Windows de [FrankenPHP](https://github.com/php/frankenphp) avec une version de PHP au choix
(par exemple FrankenPHP v1.14.1 + PHP 8.5, alors que le build officiel de la 1.14 embarque PHP 8.6),
et l'extension [phpredis](https://github.com/phpredis/phpredis) correspondant à cette version de PHP.

**Les binaires sont dans les [releases](https://github.com/Intrapole/frankenphp-windows-builds/releases)**, une par combinaison
FrankenPHP / PHP / phpredis, par exemple `v1.14.1-php8.5.13-redis6.3.0` : un zip prêt à l'emploi et son empreinte SHA-256.

## Extension redis

Le zip contient `ext\php_redis.dll`, la DLL Windows officielle de phpredis (PECL) compilée pour la
version mineure de PHP du build (8.5, Thread Safe, x64). Elle ne dépend que de `php8ts.dll` (ni igbinary,
ni msgpack). Elle n'est pas activée par défaut ; dans le `php.ini` :

```ini
extension_dir = "C:\chemin\vers\frankenphp\ext"
extension = redis
```

Le build vérifie qu'elle se charge bien dans `frankenphp.exe`. S'il n'existe aucune version stable de
phpredis pour la version de PHP demandée (c'est le cas de PHP 8.6 pour l'instant), le build se fait sans
redis, avec un avertissement.

## Loader Caraphpace

Les releases encodées d'EventSoft ont besoin de `ext\php_caraphpace.dll`, publié pour un **patch exact** de PHP.
Le build l'inclut quand ces deux secrets existent, et se fait sans sinon :

- `CARAPHPACE_TOKEN` : jeton d'accès du compte Caraphpace. À créer une fois l'abonnement payant actif : l'éditeur
  n'autorise pas la diffusion du loader pendant l'essai gratuit ;
- `CARAPHPACE_APP_ID` : champ `app_id` de `caraphpace.json`. Le loader est lié à cette application et n'en ouvre pas
  d'autre. Il ne lit que les fichiers encodés avec Caraphpace 0.5.0 ou plus récent.

Quand il est inclus, le nom de la release se termine par `-caraphpace<version>`. Il se copie toujours avec le PHP du
même build, et s'active avec `extension = caraphpace` dans le `php.ini`.

> EventSoft inclut le loader CaraPHPace (`php_caraphpace.dll`), propriété de Dunglas Services SAS. Vous pouvez
> l'utiliser et le copier uniquement dans la mesure nécessaire à l'exécution d'EventSoft, y compris sur vos miroirs
> internes. Vous ne pouvez ni le redistribuer, ni le modifier, ni en faire l'ingénierie inverse, sauf dans les cas
> expressément autorisés par la loi.

## Builds automatiques

Toutes les 3 heures, le workflow regarde la dernière release de FrankenPHP, la dernière version de
PHP 8.5.x publiée pour Windows et la dernière version stable de phpredis pour PHP 8.5. Si la release
correspondante n'existe pas encore ici, il la construit et la publie. Une nouvelle version de FrankenPHP,
de PHP 8.5 **ou** de phpredis donne donc une nouvelle release, en général dans les 3 heures. Une release
publiée n'est jamais écrasée.

La branche PHP des builds automatiques se règle avec `DEFAULT_PHP_BRANCH` en tête du workflow.

## Lancer un build à la main

```powershell
gh workflow run frankenphp-windows.yaml -R Intrapole/frankenphp-windows-builds -f frankenphp-version=latest -f php-version=8.5
gh run watch -R Intrapole/frankenphp-windows-builds
```

- `frankenphp-version` : `latest` (défaut, dernière release de FrankenPHP) ou un tag (ex. `v1.14.1`)
- `php-version` : `8.5` = dernière 8.5.x publiée, ou version exacte (`8.5.13`)
- `redis-version` : `latest` (défaut, dernière stable publiée pour ce PHP), `none` (sans redis) ou une
  version (`6.3.0`, `6.4.0RC2`)
- `run-tests` : lance la suite de tests FrankenPHP (long, désactivé par défaut)

Un lancement manuel construit toujours. Il publie une release si elle n'existe pas encore ; sinon le
résultat n'est disponible que comme artefact du run (conservé 7 jours, rétention de l'organisation) :

```powershell
gh run download -R Intrapole/frankenphp-windows-builds --pattern "frankenphp-*-windows-x86_64"
```

Seule la dernière FrankenPHP avec la branche PHP par défaut est marquée « Latest ».

## Différences avec le build officiel

Le workflow `.github/workflows/frankenphp-windows.yaml` reprend la recette du workflow officiel
`windows.yaml` de FrankenPHP v1.14.1, avec ces différences (en plus de l'extension redis) :

- la version de PHP (Thread Safe, x64) est imposée au lieu de « la dernière publiée sur downloads.php.net » ;
- pour PHP < 8.6, `frankenphp.c` est patché à la volée : FrankenPHP 1.14 définit lui-même le cache TLS
  de TSRM (`_tsrm_ls_cache`) parce que le `php8embed.lib` de PHP 8.6 ne le définit plus, alors que celui
  de PHP 8.5 le définit encore. Sans ce patch, l'édition de liens échoue sur un symbole en double.

Le contenu du zip est le même que celui du zip officiel : PHP complet (avec `ext\`), `frankenphp.exe`,
`libwatcher-c.dll`, les DLL brotli et `pthreadVC3.dll`. `frankenphp version` affiche
`FrankenPHP <version> PHP <version> Caddy`.
