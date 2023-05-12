# Tetloose-WP

Tetloose WP is a custom Wordpress framework that uses [Bedrock Wordpress](https://roots.io/bedrock/).

## Recommended VSCode Extensions

`cmd shift p` then type recommended.

The sidebar will open with a list of recommended extensions to be installed.

'Workspaces' is a great plugin that allows you to show hide files.

See [Workspaces](https://marketplace.visualstudio.com/items?itemName=Fooxly.workspace) docs.

## Core

- [Tetloose-Pattern-Library](https://github.com/tetloose/tetloose-wp-pattern-library) Wordpress Pattern Library
- [Tetloose-Theme](https://github.com/tetloose/tetloose-theme) Wordpress Theme
- [Tetloose-Styles](https://github.com/tetloose/tetloose-styles) SCSS starter package
- [Tetloose-ACF](https://github.com/tetloose/tetloose-ACF) Advanced custom fields Pro - scraper

## Features

- Favicon generation
- Icon generation from [icomoon](https://icomoon.io/)
- PHP linting
- Modern js
- Jest
- SCSS modules
- SCSS
- WCAG AAA
- Performance optimized with dynamic Module loading

## Issues

There is a rare issue that happens randomly with PHPCS linting while running `yarn dev`, the linting function lags out and everything freezes while it waits for PHPCS lint to return.

If this happens, cancel `yarn dev` then run `yarn serve`. This will bypass the php function, as `yarn dev` has already populated the project with components and assets, we just need to serve it.

## Docs

- [ENVIRONMENT >>](Setup/environment.md)
- [SETUP >>](Setup/setup.md)
- [SSH >>](Setup/ssh.md)
- [ENV >>](Setup/env.md)
- [COMMANDS >>](Setup/commands.md)

## Development

- [WEBPACK CHUNKS >>](Development/webpack-chunks.md)
- [COMPONENTS >>](Development/components.md)
- [TYPESCRIPT >>](Development/TypeScript.md)
- [SCSS-MODULES >>](Development/scss-modules.md)
- [SCSS >>](Development/scss.md)
- [TESTING >>](Development/testing.md)
- [UTILITIES >>](Development/utilities.md)
- [ICONS >>](Development/icons.md)
- [FAVICONS >>](Development/favicons.md)

## Scripts

- [DEPLOY >>](Scripts/deploy.md)
- [DATABASE >>](Scripts/database.md)
- [UPLOADS >>](Scripts/uploads.md)
- [CLONING >>](Scripts/cloning.md)
- [BACKUP >>](Scripts/backup.md)
- [PACKAGE >>](Scripts/package.md)
- [PATTERN-LIBRARY >>](Scripts/pattern-library.md)

## Wordpress

- [FIRST LOAD >>](Wordpress/first-load.md)
- [THEME >>](Wordpress/theme.md)
- [STATIC CONTENT >>](Wordpress/static-content.md)
- [NEWS LANDING >>](Wordpress/news-landing.md)
- [SHARED FIELDS >>](Wordpress/shared-fields.md)
- [PAGE BUILDER >>](Wordpress/page-builder.md)
- [COMPONENTS >>](Wordpress/components.md)
- [ACF >>](Wordpress/acf.md)
