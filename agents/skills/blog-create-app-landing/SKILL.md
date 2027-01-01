---
name: blog-create-app-landing
description: Create or revise the landing page of an app on the Blog, with a custom interactive scene, real screenshots in light and dark mode, and texts checked against the app. Use when an app needs a landing page, or when an existing one needs new sections, scenes, screenshots, or texts.
---

# Blog Create App Landing

This skill owns the design, contents, and review of the pages in `_apps/`. Other skills own the rest:

- `blog-update-app-images`: location, names, and variants of the images.
- `blog-preview` and `blog-deploy`: preview and publication.
- `app-project-app-store-metadata`: App Store texts and screenshots.
- `development-xcode-guide`: builds, launch arguments, and local package overrides.
- `writing-style-guide`: general editorial rules.

Read a reference only when the work needs it:

- [Scenes](references/scenes.md): interactive scenes, drawn interfaces, 3D renders, and their CSS.
- [Captures](references/captures.md): sample data, simulators, Mac windows, and matching light and dark pairs.

## Page Anatomy

| Piece | Owner |
| --- | --- |
| Name, full App Store name, subtitle, description, platforms, and App Store link | `_data/apps.yml`. Never repeat them in the page or reorder the list; a new app goes last. `full_name` is the page title, exactly as in the App Store: never build it from other fields |
| Head, share metadata, navigation, footer, and App Store banner | `_layouts/app.html`, with the banner switch in `_config.yml`. Never add metadata to one page only |
| Google Analytics | `_includes/analytics.html`, shared with the rest of the site |
| Shared styles: hero, frames, features, mosaic, terminals, details, and ending | `style/app.css` |
| Size of the image in each device frame | `_data/frames.yml`. Update it if the images change size |
| Icon, button, image, device frame, and video | `_includes/app-*.html` |
| Safari window and extension popover | `_includes/app-safari.html`. Its comment explains its parameters |
| Contents and styles of one app | `_apps/<app>.html` |
| Accent color of each app, for its page and its hero | `_data/app_accents.yml` |

- Use the same `<app>` identifier in the data, the page, the URL, and the images.
- Write plain HTML with good defaults. Extract an include only when a second page needs the same piece, and then use it in every page that draws that piece.
- After a change in a shared file, check every page that uses it.
- Every page needs `<app>-card.jpg`, a share image of 1200×630 pixels. It is a copy of `<App>-Hero-Compact.jpg`, one of the heroes that `extra/Scripts/HeroBuilder` draws with one layout for every app: the icon, name, and tagline on the left, and the scene on the right. Edit `Hero.json` and `Hero.html`, never the output. `Formats.json` lists the sizes, and `--format` renders one of them. The compact and large heroes are general and show the most iconic scene of the app. The `App-Store-Mac`, `App-Store-iPad`, `App-Store-iPhone`, and `App-Store-iPhoneDuo` ones are for one device. All but the compact one also show the three `points`. `overrides` changes the texts of one format, and `Hero-<format>.html` its scene: on iPhone and iPad, show that device and not Mac windows, and say "tap" instead of "click".

## Design

### What Every Page Shares

- **Header:** always the shared centered one, with the icon, name, tagline, and button, in that order. To show more of the scene on the first screen, change the scene, never the header.
- **Tagline:** it names the app or system that the app extends or works with, such as Safari and "a Safari extension", WhatsApp, HomeKit, Shortcuts, or the command line.
- **Icon:** always the default version, also in dark mode and for other apps in a drawn scene. Leave `adaptive_icon` off. Real dark screenshots stay as the system shows them.
- **Colors:** neutral backgrounds, without cream or tints. The only color is the accent, taken from the icon. It has one tone for light and another for dark, in `_data/app_accents.yml`; never write it in a page or in a hero.
- **Ending:** a short list of details, eight at most and the same number in each column, and then the final action.

### What Is Different in Each Page

- Design the page around what the app does. Use the published pages as the quality reference, not as a template: do not copy their order or scene.
- Start with one scene that explains what the app does at a glance. It must be believable and look good before anybody touches it. Light interaction is welcome when it helps to explain the app, but it is not required: one or two clear actions are enough.
- Tell one story: the same sample website, home, device names, or values in the scene, the screenshots, the share image, and the App Store.
- If two apps are related, choose clearly different scenes for them.

### Sections

- Follow this order as a start: the scene, the main use in a large real image, the range of the app, advanced features, automation, details, and ending.
- Give each section one idea, a title of two to five words, and a layout different from the previous one. Repeating text beside a screenshot is a wall.
- Split a dense section in two, each with its own image.
- Group advanced features in a visual mosaic, each with its own kind of image. Do not use grids of text boxes or generic icons as the main visual.
- Add a selector only if its options show really different things.
- If the app has two ways to do the same thing, show both in the general features with one switch for the page, and give a section only to what is specific to each one.
- **Automation:** start with a short example of commands and add a second, compact block for AI agents that does not repeat it. Use recognizable examples and the real output of the tool. In a terminal, only the command has the accent color; AppleScript has none.

### Balance by Platform

- Ask for or look up where the app is most used before planning the captures. The main platform leads the first images, their size, and their number.
- iPhone Duo is one more iPhone: it never replaces the normal iPhone or takes more space than the main platform.
- Show every platform that the app supports, even if it is only once, lower down.
- Usage and sales figures are private. Never write them in a page, image, App Store text, commit, or this skill.

### Motion

- Something moves only to show what the app does, usually as a response to the visitor, and then it stops. Never add decorative or endless motion.
- A scene that plays on its own waits until the visitor sees it, also when it is at the top of the page: on mobile it starts below the first screen. Start it when about a third of it is visible, not when all of it is.
- The animated icon at the end is the exception, where the app has one.
- Respect the reduced motion setting.

## Texts

- Use simple, short, natural English, without boasting. Say what the reader can do. If the image already says it, remove the sentence.
- Use sentence case in headings, and Title Case for the names of modes and sample items.
- Check every sentence, command, and example in the current code. Check also that they agree with the scene: a light that the text calls on must be on.
- Leave out what changes easily, such as the number of options or system versions, and how the page itself was made.
- State the real limits and the compatibility of the app in the details.
- Use "Privacy by design" for privacy.
- The page and the App Store description must agree. Report any mismatch instead of hiding it.

## Workflow

### 1. Prepare

1. Look at the published pages in a browser, on desktop and mobile.
2. Read the metadata, documentation, code, and existing screenshots of the app. List its features, and mark each one as general or specific to a platform or mode. That list is the outline of the page.
3. Ask once, at the start, for everything that only the user can give: access to Xcode, unlocking the computer, a change of its appearance, or a capture from a device that cannot be simulated. Explain for which images it is.

### 2. Agree on the Idea

1. Get one real capture of each interface that the page will draw.
2. Build the page with the shared header, a rough scene, and the section order, directly in `_apps/`.
3. Show it to the user before the final renders and captures: most of the comments are about the scene.

### 3. Produce

1. Add the sample data to the app, as [Captures](references/captures.md) explains.
2. Write the full list of captures: each image, device, and appearance, for the page and the App Store.
3. Take all the captures of one device in one go.
4. Finish the scene and the sections, and then the share image.
5. Make the App Store screenshots that reuse the scene last, because every change in the page makes them old.

### 4. Save the Sources

Save everything needed to make the images again in the project of the app, as you go and not at the end:

Use the `app-project-guide` skill for the folders and names of these sources:

- The hero: its texts, scenes, images, and output.
- The landing page: its scenes, images, scripts, and samples, only the ones that apply, and a `README.md` with the steps, tools, licenses, and sources.
- The original screenshots, in light and dark. Never replace older ones.
- Check that the scripts work from that folder, without fixed or temporary paths.

Then delete only the temporary files that you created, including builds, test apps, and sample shortcuts. If you cannot tell whose a file is, leave it and report it.

## Review

Automatic checks do not replace looking: a page can pass all of them and still look wrong. Before showing it:

- Look at every section and every tile at full size, in light and dark, at 390 and 1440 pixels. Measure the overflow at 320, 801, and 1100 pixels too.
- Use Safari as well as another browser, also in the middle of each animation.
- Load the page on mobile, wait, and then scroll: the motion must not have started before, and must start early enough to be seen whole.
- Check that there is no horizontal scroll, no broken image, and no motion when the scene is at rest. Lazy images report no size until they load: load them before counting.
- On mobile, check that the text inside captures can be read and that terminals are not cut. Break long commands by hand.
- Measure what must be aligned: arrows with their button, equal bezels on the four sides, equal columns, and optically centered icons. A few pixels are visible.
- Look for empty space without a reason, and for the same message repeated.
- Compare drawn interfaces side by side with the real capture.
- After adding images, wait for the preview to rebuild and compare the served files with the ones on disk. If one was copied halfway, `touch` it.

## Publication and Privacy

- After publishing, check in the live page the title, description, share image, Analytics, and App Store link or banner.
- The repository is public. Use only sample data in images, texts, and metadata: no real names, addresses, domains, chats, homes, passes, health data, or desktops. Use reserved domains, such as `name.example`.
- Use only images, video, and sounds with a license that allows it, and keep their source in the marketing folder.
- Do not draw the logos of other companies or suggest that the app is official.
- Creating or revising a page does not authorize a commit, a push, or an App Store upload. One approval covers only the change that the user saw.
- Other work can share this checkout: commit by explicit path.
