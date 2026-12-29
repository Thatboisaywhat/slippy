# Slippy

**Talk to your PC. Slippy does it on your screen while you watch.**

Slippy is a free voice and screen agent for Windows. Hold Right Ctrl, say what you want, let go. It looks at your screen, moves its own purple pointer, clicks, types, draws and explains. It answers in text bubbles, and out loud too if you switch that on.

![Slippy turns on a lighthouse, explains a chart, draws a whale and asks before ringing a bell](docs/demo.webp)

This is the demo that comes with Slippy. The town is make-believe, the pointer and drawings are the real ones.

[**Download for Windows**](https://github.com/Thatboisaywhat/slippy/releases/latest/download/SlippySetup.exe) (Windows 11, about 97 MB in total)

> **This is a beta.** Expect a few rough edges, and please [report them](https://github.com/Thatboisaywhat/slippy/issues).

## What you can say

- "Where do I change this setting?" and it points at it.
- "Read this and tell me the short version."
- "Turn the volume down a bit."
- "Make a slideshow about volcanoes."
- "Draw me a whale. With a hat."
- "Blur my address on the screen."
- "What does this chart mean?"
- "Open the Bluetooth settings."

Don't want to hold a key? Switch on **Say "Hey Slippy"** in the settings, under Voice.

Slippy has its own pointer. If a job needs your real mouse, it asks first.

## You stay in charge

- Buying, sending, deleting and passwords always need your yes, every time.
- Slippy can run terminal commands. A short list of harmless ones just runs. For all others you see the exact command first and have to say yes, and a list of dangerous ones is always refused.
- One click on **Stop**, or just saying "stop", ends whatever it is doing.
- You can turn off clicking and typing. Then it only looks, explains and draws.
- You can hide apps from it by name.

## Use the AI you like

![The settings, with themes and AI services](docs/settings-ai.jpg)

Slippy needs a key from an AI service. **Google's free key is enough for most people**, and the setup shows you how to get one in about a minute.

You can also add OpenAI, Claude, OpenRouter, or anything that speaks the same language as OpenAI, including models on your own PC. Put them in the order you want. If one fails, the next one takes over.

**Everything except Google is experimental.** Google is the one Slippy is built and used with. The others passed our tests with pretend services, but have hardly been used for real yet. Some services cost money for each use. Claude and most local models can't hear, so talking then needs one more service.

## Make it yours

![Six themes and your own color](docs/settings-look.jpg)

Six themes or any color you like, dark and light, two shapes for the top bar, a girl or boy voice (off at first), and settings for less motion, bigger text and more contrast.

## Install

![The installer](docs/installer.jpg)

1. Download [SlippySetup.exe](https://github.com/Thatboisaywhat/slippy/releases/latest/download/SlippySetup.exe) and open it.
2. Follow the short setup.
3. Hold Right Ctrl and talk.

Slippy sits at the top of your screen and has an icon on the taskbar. Click the icon for the settings, or right-click it and pick **Close window** to quit. To remove Slippy, use Windows Settings, Apps.

> **Windows will warn you.** Slippy is new and not signed yet, so Windows doesn't know who made it. You may see "Windows protected your PC". Click **More info**, then **Run anyway**. Only download it from this page.
>
> If Smart App Control is on (some new Windows 11 PCs), Windows blocks apps that aren't signed, with no button to allow just one. We don't recommend turning that protection off just for Slippy.
>
> Want to check the file? Run `Get-FileHash SlippySetup.exe` in PowerShell and compare it with the SHA256 in the release text.

Slippy updates itself. It looks for a new version here on GitHub a few times a day and puts it in while you're away from the PC. You can turn that off in the settings, under About.

There is a version for ARM PCs too. Nobody has tried it on a real one yet.

## Your privacy

- While Slippy listens, your voice and pictures of your screen go to the AI service you picked. On Google's free plan, Google may use them to improve its products.
- Slippy has no server of its own and no tracking. There is no account. To find updates it asks GitHub for a small file, and nothing about you is in that request.
- The voice runs on your own PC. The first time you switch it on, it is downloaded once from GitHub and npm, about 33 MB.
- "Hey Slippy" is off at first. Switched on, your microphone stays on and a small program on your own PC waits for those words. Nothing is saved, and nothing is sent before it hears them. It can wake up by mistake now and then. The first time, it downloads about 27 MB from GitHub and npm.
- What a command prints goes to your AI service too, so it can tell you what came out.
- Your keys are locked by Windows and stay on your PC.
- Nobody sees Slippy in your recordings and screen shares, unless you turn on **Show Slippy in recordings**. Turn it on if you want to film it.
- Settings and memory are in the `.slippy` folder of your user folder. You can read and delete what it remembers in the settings.

## Good to know in the beta

- Say what went wrong with **Report a problem** in the settings, under About, or here in an [issue](https://github.com/Thatboisaywhat/slippy/issues): what you said, what it did, and which app you were in. Please leave private things out of pictures.
- It is an AI, so it can misread the screen or pick the wrong thing. Keep an eye on it, and don't let it work on something you can't undo.
- Google's free key has limits. When Slippy says that Google is refusing new connections, wait a few minutes.
- It was built and tested on Windows 11, mostly in English.
- Using speakers with the voice on? If it starts answering itself, use a headset and tell us.

## License

Slippy is free to use, but it is not open source. [The terms](LICENSE) are short.

The voice uses [sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx) (Apache 2.0) and [eSpeak NG](https://github.com/espeak-ng/espeak-ng) (GPL 3.0) with a [Piper](https://github.com/rhasspy/piper) voice made from [LibriTTS-R](https://www.openslr.org/141/) (CC BY 4.0). "Hey Slippy" uses sherpa-onnx with a keyword model from the same project (Apache 2.0). None of these are part of the download. They only come when you switch them on. Slippy runs on [Electron](https://www.electronjs.org) (MIT).

Slippy is its own project. It is not made by or connected to OpenAI, Google or Anthropic.
