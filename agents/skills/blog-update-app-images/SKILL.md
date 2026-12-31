---
name: blog-update-app-images
description: Add or replace the icon, screenshots, and other images of an app on the Blog, with their location, names, and optimized variants. Use when an app icon changes, when an app is added to the Blog, or when another workflow needs to update the Blog images of an app.
---

# Blog Update App Images

This skill owns where the images of each app live in the Blog and how they are named. Other workflows provide the source image and leave the paths to this skill.

## Location and Names

Each app has one folder, and every file in it starts with the name of the app:

```text
resources/apps/<app>/<app>-<image>.<ext>
```

- `<app>` is the name of the app in lowercase. Use a hyphen only where the name has a space: `HomeControl` is `homecontrol`.
- `<image>` describes the image in kebab case, from general to specific, such as `icon`, `icon-dark`, or `mac-overview`.
- Keep image files out of the top level of `resources/apps/`.

Templates build these paths with `_includes/app-resource.html`. Do not write them by hand in a page.

## Variants

- `<app>-<image>.raw.png` is the source image and the only one to replace by hand.
- `.web.png`, `.web.avif`, and `.web.webp` are generated from it, and they are the ones that the site shows.

## Workflow

1. Replace or add the `.raw.png` file. Every app needs an `icon`: use the light 1024-pixel version, without margins around its shape.
2. The site keeps showing the old image until its web variants are regenerated. Follow the asset regeneration step of `blog-guide`, which asks before running it.
3. Verify the result with `blog-preview`.
