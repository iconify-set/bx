# BoxIcons v2 for PHP

The [BoxIcons v2](https://icon-sets.iconify.design/bx/) icon set from [Iconify](https://iconify.design), as a PHP enum with every icon name, plus the set's Iconify JSON data.

> [!IMPORTANT]
> This package is generated automatically by [abetwothree/iconify-sets](https://github.com/abetwothree/iconify-sets) from the [`iconify/json`](https://github.com/iconify/icon-sets) package. Do not edit it by hand. Open issues and pull requests in [abetwothree/iconify-sets](https://github.com/abetwothree/iconify-sets).

Browse the icons at [icon-sets.iconify.design/bx](https://icon-sets.iconify.design/bx/).

## Installation

```bash
composer require iconify-set/bx
```

## Usage

This package ties in seamlessly with the [Laravel Iconify API](https://github.com/abetwothree/laravel-iconify-api) for rendering icons in a Laravel application. However, this package also works standalone for your personal use as needed.

Each icon is a case of the string-backed `IconifySet\Bx` enum. The case value is the full Iconify icon name.

```php
use IconifySet\Bx;

$icon = Bx::HeartCircle;

// 'bx:heart-circle', the full Iconify icon name
$icon->value;

// Bx::HeartCircle
Bx::from('bx:heart-circle');

// null
Bx::tryFrom('bx:not-an-icon');
```

Case names are the icon names in StudlyCase: `account-check` becomes `AccountCheck`. A part of a name that starts with a digit gets a `_` in front, so `1-2-3` becomes `_1_2_3`. The names `class` and `namespace` also get a `_` in front: `_Class` and `_Namespace`. Icon aliases have their own cases, so the enum can have more cases than the icon count below.

Cases for icons that Iconify has hidden are marked `@deprecated`. They still render, but Iconify no longer lists them.

## Using it with Laravel Iconify API

This package works on its own. The enum and the JSON data need no other package.

To render these icons in a Laravel app, install it alongside [Laravel Iconify API](https://github.com/abetwothree/laravel-iconify-api). That package serves Iconify icons from your Laravel app to Iconify's on-demand icon components, and renders icons inline as SVG in Blade views and PHP. It reads the icon data from this package, so your app does not need Iconify's npm icon sets. See its README for setup.

## Icon set details

| | |
|---|---|
| Iconify prefix | `bx` |
| Icons | 814 |
| Deprecated icons | 795 (hidden by Iconify, still rendered) |
| Author | [Boxicons](https://github.com/box-icons/boxicons) |
| License | [MIT](https://github.com/box-icons/boxicons/blob/main/LICENSE) (`MIT`) |
| Category | UI 24px |
| Upstream version | 2.1.4 |
| Grid height | 24px |
| Colors | Monotone (uses `currentColor`) |
| Tags | Precise Shapes, Has Padding |

## Included files

| Path | Contents |
|---|---|
| `src/Bx.php` | The `IconifySet\Bx` enum |
| `icons.json` | The full Iconify JSON for the set: icons, aliases and SVG bodies |
| `info.json` | The set's prefix and info, as in the npm package |

## License

The icons are made by [Boxicons](https://github.com/box-icons/boxicons) and licensed under [MIT](https://github.com/box-icons/boxicons/blob/main/LICENSE) (`MIT`). The same license applies to this package.
