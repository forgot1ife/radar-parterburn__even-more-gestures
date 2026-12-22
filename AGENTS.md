# AGENTS.md

A Mac menu bar app (SwiftPM, macOS 14+) that ships to the public through GitHub releases and Sparkle.

## Build and test

- `./Scripts/test.sh` runs every test. Run it once when you're done. While working, run only the test you need (`swift test --disable-sandbox --cache-path .build/cache --scratch-path .build --filter <name>`).
- `./Scripts/build-app.sh` builds the app. Cloud sessions on Linux can't build or test it: say so in the pull request, and don't merge until it has been built on a Mac.
- Gestures can't be tested by a script. When a change needs a person at the trackpad, build it, open it, and give one numbered list of everything to try, with the expected result for each.

## Presets

- Presets live in `Sources/GestureCore/Resources/presets.json`. They reach people through the signed defaults feed, so a new preset doesn't need an app release.
- Adding one? Before publishing, ask once whether other apps should go in the same batch.
- Check each shortcut against the app's own menus or documentation, and say which source you used.
- `Scripts/make-preset-feed.py` writes `docs/defaults/stable.json`. Its signature (`stable.sig`) must be made again on the Mac that holds the Sparkle key, or apps reject the feed.

## Before a release

1. List what's going in and anything obvious that's missing. Hold for one answer.
2. Have a fresh subagent read the diff since the last tag. Look hardest at anything that sends a keystroke to the wrong app or into a text field, permissions, and older builds reading the new feed.
3. For changed windows or settings, screenshot them in light and dark and have a fresh subagent critique the pictures. Two rounds at most.
4. Check that every line of the release notes is true of this build.
5. Follow `Documentation/RELEASE.md`. Publishing can't be taken back once Sparkle offers it, so wait for a clear yes.

Never commit keys or credentials.
