# Symfony Flex recipes — alexandrebulete/*

Recipes for the `alexandrebulete/ddd-*` packages: Flex registers each bundle and
copies the configuration it needs when the package is required. No install
script in any bundle, nothing to wire by hand.

| Package | Recipe | What it does |
|---|---|---|
| ddd-symfony-bundle | 1.0 | registers the bundle |
| ddd-doctrine-bundle | 1.0 | registers the bundle |
| ddd-apiplatform-bundle | 1.0 | registers the bundle |
| ddd-sylius-bundle | 1.0 | registers the bundle |
| ddd-iam-bundle | 2.0 | registers the bundle, `config/packages/iam.yaml` (non-expiring API tokens allowed), `config/routes/iam.yaml` |
| ddd-outbox-bundle | 1.0 | registers the bundle, `config/routes/outbox.yaml` |
| ddd-activity-bundle | 1.0 | registers the bundle |
| ddd-notification-bundle | 1.0 | registers the bundle |
| ddd-scheduler-bundle | 1.0 | registers the bundle |
| ddd-blog-bundle | 1.0, 2.0 | registers the bundle; 2.0: `config/routes/blog.yaml` (back-office translation actions) |
| ddd-media-bundle | 1.0 | registers the bundle (LiipImagine and Flysystem come with their own recipes) |
| ddd-contact-bundle | 1.0 | registers the bundle |
| ddd-page-bundle | 1.0, 2.0 | registers the bundle; 2.0: `config/routes/page.yaml` (back-office translation action) |
| ddd-menu-bundle | 1.0, 2.0 | registers the bundle; 2.0: `config/routes/menu.yaml` (back-office translation action) |
| ddd-seo-bundle | 1.0 | registers the bundle, `config/routes/seo.yaml` (sitemap, robots.txt) |
| ddd-comment-bundle | 1.0 | registers the bundle, `config/routes/comment.yaml` (bulk moderation) |
| ddd-antispam-bundle | 1.0 | registers the bundle |
| ddd-mcp-bundle | 1.0 | registers the bundle (the `mcp` firewall stays in the application's security.yaml; symfony/mcp-bundle's recipe adds the routes) |
| ddd-site-bundle | 1.3 | registers the bundle, `config/packages/ddd_site.yaml` (the default public site on, the texts its theme prints), `config/routes/ddd_site.yaml` |
| ddd-payment-bundle | 1.0 | registers the bundle, `config/routes/payment.yaml` (the Stripe webhook), `STRIPE_SECRET_KEY` and `STRIPE_WEBHOOK_SECRET` in `.env` |
| ddd-payment-bundle | 2.0 | registers the bundle, `config/routes/payment.yaml` (every payment method's webhook, the refund form) |
| ddd-stripe-bridge | 1.0 | registers the bundle, `STRIPE_SECRET_KEY` and `STRIPE_WEBHOOK_SECRET` in `.env` |
| ddd-portfolio-bundle | 1.0 | registers the bundle, `config/routes/portfolio.yaml` (back-office translation actions) |

## Scope

Recipes of the packages published under `alexandrebulete/*`, and nothing else:

- one recipe per package that ships a bundle, in the package's own folder;
  libraries without a bundle (ddd-foundation, the bridges) need none;
- never a recipe for a third-party package: it would shadow the official one
  for every application using this endpoint — that goes to
  symfony/recipes-contrib;
- never project-specific configuration: that lives in the project.

## Using it in an application

```bash
composer config --json extra.symfony.endpoint \
  '["https://raw.githubusercontent.com/AlexandreBulete/symfony-recipes/flex/main/index.json", "flex://defaults"]'
```

The order matters: the first endpoint that knows a package wins, so this one
comes before `flex://defaults`. Already installed packages get their recipe
with `composer recipes:install alexandrebulete/<package> --force`.

## What a recipe does not do

A recipe only creates files that do not exist yet. Files owned by another
package's recipe (`security.yaml`, `messenger.yaml`, `doctrine.yaml`) stay the
application's job — the bundles document what to put there.

## Layout

The symfony/recipes layout: `<vendor>/<package>/<version>/manifest.json`, the
files to copy next to it, and an optional `post-install.txt`. The version is the
first package version the recipe applies to; Flex picks the highest one not
above the installed package.

`bin/build <dir> <base url>` compiles them into a Flex endpoint (`index.json`
and one JSON per recipe) and rejects unknown manifest keys or a
`copy-from-recipe` that matches no file. On every push to `main`, the workflow
publishes the result on the `flex/main` branch.

```bash
docker run --rm -v "$PWD":/app -w /app php:8.4-cli php bin/build /tmp/out http://localhost
```
