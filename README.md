<img src="icon.png" width="128" height="128" alt="Avela icon">

# Avela

Avela is an open source alternative to OpenAI’s Skydive. Tell your Mac what you want, and Avela looks at the screen, moves its own pointer, clicks and types.

It works with the AI you prefer: your ChatGPT plan, Claude, Gemini, OpenAI, Grok, OpenRouter, or a model on your own Mac.

[**Download Avela**](../../releases/latest/download/Avela.dmg) for Apple silicon Macs with macOS 26 or later.

This is an early version. Watch what it does.

## Using it

Press ⌃Space or click Avela in the Dock, then talk.

- “Scroll down”, “new tab”, “split screen”, “click” and “again” happen at once, without the AI.
- For anything longer, it works through the steps in the apps you already have open.
- It can also answer on the screen, with notes, sketches and arrows.
- Before it sends, pays or deletes, it asks. Press Tab for yes. If you don’t answer, it cancels. It can miss a step that isn’t labeled clearly.
- Press Escape to stop it.

Say “open your settings” to change the AI, the mouse speed, the sounds and more.

## Choosing an AI

| AI | What you need |
| --- | --- |
| ChatGPT plan | The ChatGPT app or the Codex CLI, signed in |
| Claude, Gemini, OpenAI, Grok, OpenRouter | An API key, billed by that company |
| On this Mac | Ollama or LM Studio, with a model that sees images and uses tools |
| Another service | An address that works with the OpenAI chat API |

The ChatGPT plan has had the most testing. The others are new.

Live is separate and optional. It hears you directly and reacts while you’re still talking. It needs an OpenAI API key, and it stops at the monthly limit you set.

## Installing

Open the DMG and drag Avela into Applications. Avela isn’t notarized by Apple, so macOS blocks it the first time:

1. Open Avela and dismiss the warning.
2. In **System Settings → Privacy & Security**, scroll down to **Security**.
3. Click **Open Anyway** beside Avela and confirm.

The button stays for about an hour. If it’s gone, open Avela again. **Stop if macOS says the app is damaged or will harm your Mac.** [Apple explains these warnings here](https://support.apple.com/en-us/102445).

Avela then walks you through three permissions: Accessibility to click and type, Screen Recording to see the screen, and the microphone to hear you.

## Privacy

Your speech becomes text on your Mac, unless you turn on Live. While Avela works on a request, it sends pictures of your screen to the AI you chose. With a model on your Mac, they stay there.

Password fields are blacked out first, and so are windows Avela can’t check in time. Some apps don’t say where their password fields are, so close anything private. Avela doesn’t type passwords. You do that yourself.

API keys are kept in your keychain.

## Updates

Avela updates itself while you aren’t using it, and only takes updates signed with the same certificate. You can turn this off in its settings.

## Source and bugs

The code is in [avela-source](https://github.com/crevxo/avela-source). If something goes wrong, open an [issue](../../issues) and say which AI you use.

Avela is independent and not affiliated with OpenAI.
