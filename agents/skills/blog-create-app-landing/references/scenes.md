# Scenes

How to build the interactive scene at the top of a page and the interfaces that a page draws.

## Choose the Scene

- Show cause and effect: an action in the app changes something real. The visitor can start it, if that makes the idea clearer. Examples that work are a menu that changes the light of a room, a mask that changes a website, a scale that measures together with a phone, and passes that open like a hand of cards.
- Use the real feature where the browser allows it, such as Picture-in-Picture in Safari, and a simulation only where it does not.
- Use one large render in each page, in the top scene. Other sections use captures, lists, or the controls themselves.
- Do not put small text inside a render. Use a label over it.
- Show windows as people leave them on a desktop: same scale, natural overlap, and the main one first. Avoid symmetric, cascade, or grid layouts, and too many windows.

## Draw an Interface

- Draw it only if the visitor can use it. Otherwise, use a real capture.
- Copy a current capture of the real interface: items, order, icons, sizes, corners, material, and language. Never draw from memory or invent icons, separators, or buttons.
- Small liberties are fine only when they highlight the app, such as its extension in a separate capsule with the accent color.
- Make other apps recognizable by their color, layout, and place in the Dock, without their logo. Do not imitate the icons of system apps: use plain placeholders, so only the app that matters stands out.
- Use images for emoji. The browser of the visitor may not have the ones from Apple.
- Do not take over a keyboard shortcut that the installed app also uses.

## State

- Keep the state in one object, and paint it with one function that writes the CSS variables. The interface and the scene then cannot disagree.
- For a simple choice, radio buttons and `:has(:checked)` need no JavaScript.
- Put all the states in the same grid cell (`grid-area: 1 / 1`), so the height does not jump.
- In a group of controls with one result, the one in use is lit and the others are gray.
- If a switch changes the height of the page, keep the pressed button at the same place in the window.
- Support pointer, touch, and keyboard. Turn off transitions while a slider moves.

## Layout

- Size the whole scene in one unit taken from its container, such as `cqw`, or `em` with a font size in `cqw`, so all the parts scale together.
- Keep a shared position in one variable, and use it for both the button and its popover or arrow.
- Place a popover outside of the element that hides its overflow.
- Device case: start from the screenshot, add an equal bezel on the four sides, and use an outer radius equal to the inner radius plus the bezel.
- To center an icon that has a label, center the icon alone and place the label with `position: absolute`.
- For equal blocks, use `repeat(<count>, 1fr)` with `width: fit-content` and `margin-inline: auto`.
- In a flexible toolbar, give `flex: none` to the fixed items and `min-width: max-content` to their groups. Use `minmax(0, 1fr)`, `min-width: 0`, and an ellipsis for text that may not fit.
- `.advanced .art` has a fixed height. For short contents, override it in the page with `height: auto`.
- Use specific class names. Generic classes and bare selectors collide in a long page, and shared selectors can win over the ones in the page.

## Color and Motion

- Accent in dark mode: `light-dark(var(--accent), oklch(from var(--accent) 0.72 c h))`.
- Move a whole layer with `transform`. Moving `background-position` slowly looks jerky.
- Keep the shadow of something that appears fixed, with `box-shadow`, and only fade it. An animated scale over a `drop-shadow` can jump in Safari.
- To wait for the visitor, pause the CSS animations with `animation-play-state`, inside `@media (scripting: enabled)`, until an `IntersectionObserver` with a `threshold` of about 0.35 adds a class to the scene. Disconnect it after the first time. `_apps/chatshare.html` is the example.
- A color line can appear at a rounded edge during a fade, only in Safari. End the lower layer behind an opaque part, and clip the whole scene with `clip-path: inset(0 round <radius>)`.
- SVG gradients do not take the color of the element that uses them. Use one for each color.

## 3D Renders

- Build the scene in Blender from a script, without external models when possible. Reserve an empty area for the interface before choosing the camera.
- Judge a small, fast render with the interface over it before the final one.
- Beveled edges, small surface bumps, several soft lights, and irregular details avoid a cardboard look.
- Render each light alone, white, with the `Standard` view transform. Add them in the page over black:

```css
.room {
    isolation: isolate;
    background: #000000;
}

.light {
    background-blend-mode: multiply;
    mix-blend-mode: plus-lighter;
    transition: opacity 0.7s ease, background-color 0.7s ease;
}
```

- The opacity of a layer is its brightness, and its background color is the color of the light. Join the lights that always change together, and crop each layer to the area that it reaches.
- Check the dark gradients after compression, and raise the quality of those layers if they show bands.

## Jekyll

- Liquid does not accept a filter inside `for`: use `assign` first.
- An error in a background image is silent. Check in the browser that each one loads.
- Use `capture` for a piece that the page repeats.
