# Champ · Windows desktop companion

**Kaiden Moodley** · Personal project · Windows x64 prototype

I wanted a quicker way to ask about an error while I was still looking at it. Champ sits on the desktop, reads text from a screenshot I choose, and lets me review the text before asking for help. The character is based on my dog, Champ.

| Desktop companion | Chat and screen help |
| --- | --- |
| ![Champ raising a paw in the violet desktop interface](Champ.png) | ![A local calculation and the steps for attaching a screenshot](Chat.png) |

These previews show the setup screen and two built-in responses that work before a model is loaded.

## What I worked on

- **Product and interface design.** I shaped the animated character, selected the visual style and tested how the floating window works alongside other apps.
- **Windows troubleshooting.** I reproduced a startup failure and tested a revised build that runs the AI engine in a separate process. The interface can queue a question while the model loads.
- **Response quality.** When a model repeated one numbered point several times, the example became a regression test for duplicate filtering.
- **Updates.** The app checks GitHub Releases on request, verifies a package against its published SHA-256 digest and switches versions on restart.

## How it works

The Python and Qt interface talks to a local llama.cpp process running Qwen2.5. Windows OCR extracts text from a selected snip. Screen questions stay out of follow-up prompts. An optional Wikipedia lookup sends the typed topic to Wikipedia.

I developed this project with AI coding assistance and tested it iteratively on Windows. The project is still a prototype. Next steps include testing on clean Windows installations and more CPU configurations.
