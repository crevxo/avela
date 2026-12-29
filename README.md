<img src="icon.png" width="128" height="128" alt="Avela icon">

# Avela

An open source alternative to OpenAI’s Skydive: a voice assistant that uses your Mac with you. Say what you want, and it looks at the screen, moves its own pointer, clicks and types.

This is an early version, so keep an eye on what it does.

## What it does

- **Listens** when you press ⌃Space or click its Dock icon, and turns speech into text on your Mac.
- **Does it for you** in the apps you already have: opens things, clicks, types, scrolls and fills in forms.
- **Skips the AI for simple things**: “scroll down”, “new tab”, “split screen”, “click”, “again”.
- **Shows you things** with answers, notes, sketches and arrows on the screen.
- **Asks first** before it sends, pays or deletes, when it recognizes the step. Press Tab for yes. Without an answer, it cancels.
- **Stops** when you press Escape.

## What you need

- An Apple silicon Mac with macOS 26 or later
- The ChatGPT app or the Codex CLI, signed in. Avela uses your ChatGPT plan.

Live hears you directly and reacts while you’re still talking. It’s optional and needs your own OpenAI API key.

## Installing

Download [Avela.dmg](../../releases/latest/download/Avela.dmg), open it and drag Avela into Applications.

### If Apple can’t verify Avela

Avela hasn’t been notarized by Apple. Only continue if you trust the download and are confident it hasn’t been modified.

1. Open **Avela** from Applications, then dismiss the verification alert.
2. Go to **System Settings → Privacy & Security** and scroll down to **Security**.
3. Click **Open Anyway** beside Avela and confirm.

The button appears for about an hour after a blocked launch. If it’s missing, try opening Avela again. On managed Macs, contact your administrator.

**Stop if macOS says the app is damaged or will harm your Mac.**
See [Apple’s guide to these warnings](https://support.apple.com/en-us/102445).

## Permissions

Accessibility to click and type, Screen Recording to see what is on the screen, and the microphone to hear you. Avela walks you through them.

## Privacy

Avela sends pictures of your screen to OpenAI while it works on a request. Password fields are blacked out first, and so are windows it can’t check in time. Some apps don’t say where their password fields are, so close anything private. It doesn’t type passwords. You fill those in yourself.

## Updates

Avela updates itself while you aren’t using it. It only takes an update that is signed with the same certificate. You can turn this off in its settings.

## Source

[Browse the Avela source code](https://github.com/crevxo/avela-source).

## Bugs

Open an [issue](../../issues). This has run mostly on one Mac, so real reports are useful.

Avela is an independent project and isn’t affiliated with OpenAI.
