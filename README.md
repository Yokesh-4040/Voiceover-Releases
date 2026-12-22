<div align="center">

<img src="https://unitydev.in/voiceover/logo.png" alt="" width="160" />

# Voice Over Studio

Narration for industrial training, simulators and healthcare training, made inside the Unity Editor with ElevenLabs and Sarvam AI.

![Unity](https://img.shields.io/badge/Unity-2022.3%20to%206-black?logo=unity)
![Version](https://img.shields.io/github/v/release/Yokesh-4040/Voiceover-Releases?label=Version&color=E8A93A)
![Downloads](https://img.shields.io/github/downloads/Yokesh-4040/Voiceover-Releases/total?label=Downloads&color=blue)
![License](https://img.shields.io/badge/License-MIT-green)

**[Download](https://github.com/Yokesh-4040/Voiceover-Releases/releases/latest)** &nbsp;&nbsp; **[Documentation](https://unitydev.in/voiceover/)** &nbsp;&nbsp; **[What's new](https://unitydev.in/voiceover/guide/changelog.html)**

</div>

Type a step, pick a voice, and get a `.wav` in your project without leaving Unity. You use your own ElevenLabs or Sarvam AI account.

It's built for projects where every instruction has to be clear: safety inductions, machine operation, vehicle and equipment simulators, and clinical training. It works just as well for games. [Read the training guide](https://unitydev.in/voiceover/guide/training-simulations.html)

## What it does

- **Clear, steady narration.** Keep one voice for the whole course, and make it professional, calm or slower when needed.
- **Easy updates.** When a procedure changes, open a recent clip to get its text and voice back, then regenerate only that step.
- **Your team's language.** Hindi, Tamil, Telugu and seven more Indian languages through Sarvam AI, plus everything ElevenLabs speaks.
- **Plays offline.** Clips are normal `.wav` files, so the finished app needs no internet connection to play them.
- **Sound effects and music too.** Machine noise, alarms and background music from a description.
- **Shows what your account can use.** Voices are marked Free or Paid, and Settings lists what your API key is allowed to do.
- **Doesn't pay twice for the same line.** It asks before generating a clip you already have.
- **Works with AI agents.** Claude, Cursor and others can voice a whole procedure and put clips on objects in your scene.

## Get started

You need Unity 2022.3 or newer.

1. [Download the latest `.unitypackage`](https://github.com/Yokesh-4040/Voiceover-Releases/releases/latest) and drag it into your Project window.
2. Open **FF > Voiceover > Settings** and add your API key.
3. Open **FF > Voiceover > Speech** (`Cmd+Opt+V`, or `Ctrl+Alt+V` on Windows).
4. Pick a voice, type a line and press **Generate speech**.

To fill a field directly, right-click any `AudioClip` field in the Inspector and choose **Generate Speech**.

## Use it with an AI agent

You need [Node.js](https://nodejs.org) 18 or newer. In Settings, press **Copy prompt** and paste it into your agent, which then connects itself. Then ask for what you need:

> Here is our 24-step startup procedure. Show me how you'd word each step for narration. After I approve it, generate the clips as step_01 to step_24.

The [agent guide](https://unitydev.in/voiceover/guide/mcp.html) lists all nine tools.

## Good to know

- Generating audio uses credits from your own account.
- Your API key stays on your computer and is never saved in the project.
- Free ElevenLabs accounts can't use Voice Library voices through the API. ElevenLabs also plans to retire its default voices on December 31, 2026. [More about voices](https://unitydev.in/voiceover/guide/voices.html)
- For safety or healthcare content, have an expert listen to every clip, and never put patient details in the text, because it's sent to the provider.
- The plugin only runs in the Editor, so it adds nothing to your game except the audio you make.

## Help

Found a bug or have an idea? [Open an issue](https://github.com/Yokesh-4040/Voiceover-Releases/issues). If the plugin saves you time, a star helps other Unity developers find it.

## License

[MIT](https://opensource.org/license/mit). The package includes the full source code. Made by [4040 Labs](https://4040labs.in/). Not affiliated with ElevenLabs, Sarvam AI or Unity.
