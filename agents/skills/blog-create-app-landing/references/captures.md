# Captures

How to take the screenshots of an app for its page and for the App Store.

## Sample Data

- Add the sample data to the real app, behind a user default that is off by default. Look first for a simulation that already exists in the app or its packages, and extend it.
- Pass the default as a launch argument. Only when a process cannot receive arguments, such as an extension or a widget, write it in the defaults of that process, and delete it at the end.
- With the default on, the app must not read or write real data, iCloud, or the keychain, or send anything. With the default off, nothing changes.
- Add the launch argument to the scheme, turned off, and document it where the project documents its build configuration.
- Never copy the project, and never create another project, package, or workspace, even a temporary one that only links the real ones. For unpublished changes in a package, use a local package override in the real project, and do not commit it.
- Do not change the real data or settings of the user to take a capture.

## Light and Dark

- Take every capture in both appearances, with the same content, position, and crop. Change only the appearance between the two.
- Compare the size and the average brightness of each pair with a script: a "dark" capture can be light by mistake.
- Show the one that follows the appearance of the visitor, and load both with `loading="lazy"`, so the hidden one is not downloaded.
- Put back the original appearance at the end, and check it.

## Simulators

- Use the built-in simulators that already exist, in English. Never create one.
- Never write the global preferences file of a simulator with `defaults write` and its path: it can change the language of the Mac. Use `xcrun simctl spawn <device-id> defaults write -g`.
- Set the time, battery, and signal with `xcrun simctl status_bar`. Use `--batteryState discharging --batteryLevel 100` to hide the charging symbol.
- Open the app from the Home Screen, so that the status bar does not show a link back to another app.
- Pass `--display=<display-id>` to capture a foldable device.
- Widgets, Control Center, and Spotlight can be captured in the simulator. Prefer them to a drawing.
- Before you start, write down the state of the simulator. At the end, clear the status bar, remove what you added, and shut it down if you started it.

## Mac

- Windows cannot be captured while the screen is locked. Use `user-computer-unlock`, prepare everything before, and keep the time short.
- Capture only the windows of the app, by name, never the desktop. Activate the window first: an inactive one has gray buttons.
- Change the appearance of the app and not of the Mac. The menu of a menu bar item follows the menu bar, so set its appearance in the sample data mode.
- The icons of the Share menu follow the appearance of the Mac. To capture them, ask before changing it.
- A translucent menu looks gray without a background. Place a light or dark one under it.
- Repeat the first captures after unlocking if they are empty or without the selection.

## Websites and Browsers

- Use a sample website of our own, with a fictional name and a reserved domain. Maps, video sites, and real pages show contents that we cannot publish.
- Do not use the browser of the user if a separate window can show the same.
- Close only the tabs that you opened.

## Crop and Color

- Crop a capture to the part that matters, especially for mobile.
- Convert to sRGB before removing the color profile, or the colors look washed out.
- Use crops of whole pixels, and check that both images of a pair have the same size.
