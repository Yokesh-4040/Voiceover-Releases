<div align="center">

<img src="https://unitydev.in/voiceover/logo.png" alt="" width="160" />

# Voice Over Studio

Speech, sound effects and music inside the Unity Editor, with ElevenLabs and Sarvam AI.

![Unity](https://img.shields.io/badge/Unity-2022.3%20to%206-black?logo=unity)
![Version](https://img.shields.io/github/v/release/Yokesh-4040/Voiceover-Releases?label=Version&color=E8A93A)
![Downloads](https://img.shields.io/github/downloads/Yokesh-4040/Voiceover-Releases/total?label=Downloads&color=blue)
![License](https://img.shields.io/badge/License-MIT-green)

**[Download](https://github.com/Yokesh-4040/Voiceover-Releases/releases/latest)** &nbsp;&nbsp; **[Documentation](https://unitydev.in/voiceover/)** &nbsp;&nbsp; **[What's new](https://unitydev.in/voiceover/guide/changelog.html)**

</div>

Pick a voice, type a line, and get a `.wav` in your project without leaving Unity. You use your own ElevenLabs or Sarvam AI account.

## What it does

- **Speech, sound effects and music in one window.** Listen first, then name the clip or discard it.
- **The same voice, read differently.** Make it professional, calm, soft or slower without looking for another voice.
- **Shows what your account can use.** Voices are marked Free or Paid, and Settings lists what your API key is allowed to do.
- **Doesn't pay twice for the same line.** It asks before generating a clip you already have.
- **Remembers what you typed.** Open a recent clip to see its text, change it and generate it again.
- **Works with AI agents.** Claude, Cursor and others can create audio and put it on objects in your scene.
- **Many languages.** Everything ElevenLabs speaks, plus English and 10 Indian languages through Sarvam AI.

## Get started

You need Unity 2022.3 or newer.

1. [Download the latest `.unitypackage`](https://github.com/Yokesh-4040/Voiceover-Releases/releases/latest) and drag it into your Project window.
2. Open **FF > Voiceover > Settings** and add your API key.
3. Open **FF > Voiceover > Speech** (`Cmd+Opt+V`, or `Ctrl+Alt+V` on Windows).
4. Pick a voice, type a line and press **Generate speech**.

To fill a field directly, right-click any `AudioClip` field in the Inspector and choose **Generate Speech**.

## Use it with an AI agent

You need [Node.js](https://nodejs.org) 18 or newer. In Settings, press **Copy prompt** and paste it into your agent, which then connects itself. Then ask for what you need:

> Give each guard under NPCs a short, grumpy greeting, using voices that work on the free plan.

The [agent guide](https://unitydev.in/voiceover/guide/mcp.html) lists all nine tools.

## Good to know

- Generating audio uses credits from your own account.
- Your API key stays on your computer and is never saved in the project.
- Free ElevenLabs accounts can't use Voice Library voices through the API. ElevenLabs also plans to retire its default voices on December 31, 2026. [More about voices](https://unitydev.in/voiceover/guide/voices.html)
- The plugin only runs in the Editor, so it adds nothing to your game except the audio you make.

## Help

Found a bug or have an idea? [Open an issue](https://github.com/Yokesh-4040/Voiceover-Releases/issues). If the plugin saves you time, a star helps other Unity developers find it.

## License

[MIT](https://opensource.org/license/mit). The package includes the full source code. Made by [4040 Labs](https://4040labs.in/). Not affiliated with ElevenLabs, Sarvam AI or Unity.
