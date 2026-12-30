<img src="icon.png" width="128" height="128" alt="Avela icon">

# Avela

Avela is an open source alternative to OpenAI’s Skydive. Tell your Mac what you want, and Avela looks at the screen, moves its own pointer, clicks and types.

![Avela checking an email, with a prompt that says Tab to send](preview.png)

It works with the AI you prefer: your ChatGPT plan, Claude Code, Claude, Gemini, OpenAI, Grok, OpenRouter, or a model on your own Mac.

[**Download Avela**](../../releases/latest/download/Avela.dmg) for Apple silicon Macs with macOS 26 or later.

This is an early version. Watch what it does.

## Using it

Press ⌃Space or click Avela in the Dock, then talk.

- “Scroll down”, “new tab”, “split screen”, “click” and “again” happen at once, without the AI.
- For anything longer, it works through the steps in the apps you already have open.
- Keep talking while it works. It works in what belongs to the task and does anything else afterward.
- With the ChatGPT plan or Claude Code, it can start on the first part of what you say before you finish. For Claude Code, you can turn this off in the settings.
- “Undo that” takes back what Avela did last, where the app allows it. A sent message can’t be taken back.
- “Remember that Sam means Sam Ortiz” is kept for later. Say “what do you remember?” to see or delete it.
- It can also answer on the screen, with notes, sketches and arrows.
- It asks before it pays or deletes, and before it sends something you didn’t clearly tell it to send. For several things at once, it asks once. Press Tab or say yes. Paying always needs Tab. If you don’t answer, it cancels. It can miss a step that isn’t labeled clearly, and it doesn’t double-check who a message goes to.
- It can work in a window behind yours while you use another app. This is new, and you can turn it off in Settings under **Work in the background**.
- Press Escape or say “stop” to stop it.

Ask “what can you do?” for more examples. Say “open your settings” to change the AI, the mouse speed, the sounds and more.

## When Claude reaches its limit

In Settings, select Claude Code and turn on **Use ChatGPT at Claude’s limit** to use your signed-in ChatGPT plan as a backup. This is off by default. During fallback, your request, screen images and any context included with the request go to ChatGPT. Avela won’t repeat a request if Claude already started acting on your Mac.

Avela tries Claude again on the first request after the reset time Claude reports. If there’s no reset time, it waits an hour. You can turn off fallback to return to Claude immediately.

## Claude Code chats

Avela can work with the Claude Code chats saved on your Mac, whichever AI you use. Turn on **Claude Code chats** in its settings, then ask:

- “Copy the essay from my Claude chat and paste it here.” It copies the text word for word.
- “Ask my essay chat for a shorter ending.” It opens the chat in the Claude app, sends your message and tells you what Claude says.
- “Start a new Claude chat about my trip.”

When Claude sends a picture in its reply, it appears in the corner of your screen. Click it to open it.

Chats on claude.ai aren’t saved on your Mac, so Avela reads those from the screen.

## Choosing an AI

| AI | What you need |
| --- | --- |
| ChatGPT plan | The ChatGPT app or the Codex CLI, signed in |
| Claude Code | Claude Code, signed in. It uses your Claude subscription, and there’s a risk (see below) |
| Claude API, Gemini, OpenAI, Grok, OpenRouter | An API key, billed by that company |
| On this Mac | Ollama or LM Studio, with a model that sees images and uses tools |
| Another service | An address that works with the OpenAI chat API |

The ChatGPT plan has had the most testing. The others are new.

**Claude Code or Claude API?** They reach the same models. Claude Code uses your Claude subscription. The Claude API needs a key and is billed separately. Anthropic says other apps should use an API key, not your subscription, and it could limit your account for using Claude Code here. If that worries you, choose the Claude API.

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

Avela can’t read your Claude Code chats until you turn that on. Then it looks through them when you ask about one, and the parts it finds go to the AI you chose. It hides API keys and passwords it recognizes, but it can miss some.

What you ask Avela to remember is kept on your Mac and goes to the AI you chose with each request.

API keys are kept in your keychain.

## Updates

Avela updates itself while you aren’t using it, and only takes updates signed with the same certificate. You can turn this off in its settings.

## Source and bugs

The code is in [avela-source](https://github.com/crevxo/avela-source). If something goes wrong, open an [issue](../../issues) and say which AI you use.

Avela is independent and not affiliated with OpenAI.
