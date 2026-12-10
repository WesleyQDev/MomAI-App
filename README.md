<div align="center">

<img src="https://momaiassistente.studio/icon.png" width="160" alt="MomAI" />

# MomAI

**The assistant that sees, listens, speaks and acts on your systems.**

[![Latest release](https://img.shields.io/github/v/release/WesleyQDev/MomAI-App?style=for-the-badge&label=latest%20release&color=8B5CF6)](https://github.com/WesleyQDev/MomAI-App/releases) [![Microsoft Store](https://img.shields.io/badge/Microsoft_Store-download-0078D4?style=for-the-badge&logo=microsoft)](https://apps.microsoft.com/detail/9nm4jg67cgcd?hl=en-US&gl=US) [![Documentation](https://img.shields.io/badge/docs-user%20guide-0EA5E9?style=for-the-badge&logo=readthedocs&logoColor=white)](https://momaiassistente.studio/docs/)

<p><strong>English</strong> | <a href="README.pt-BR.md">Português (BR)</a></p>

</div>

## What is MomAI?

MomAI is an assistant for Windows and Linux. You talk to it by text or voice. It works with your notes and documents, and it runs tasks on your computer through tools and extensions: open programs, control smart home devices, reply on WhatsApp, read and send email.

Run the models on your own machine, or connect a cloud provider with your own key. You can pick a different model for chat, agents, vision and summaries.

You can use MomAI without an account. An account is optional: with one, the app can read your balance, orders and purchased items in the store.

This repository is the public home for MomAI releases, the extension catalog and extension documentation. The app source code is not distributed here.

## Download

- **Windows 10/11 (x64):** [Microsoft Store](https://apps.microsoft.com/detail/9nm4jg67cgcd?hl=en-US&gl=US) (recommended) or the [direct installer](https://github.com/WesleyQDev/MomAI-App/releases/latest/download/MomAI-Installer.exe).
- **Linux (x64):** the `.flatpak` bundle from [Releases](https://github.com/WesleyQDev/MomAI-App/releases). Install Flatpak first, then run `flatpak install --user ./MomAI-<version>.flatpak`. The Flatpak runtime is downloaded on the first install.
- **MomAI Server (advanced):** standalone server builds are also on [Releases](https://github.com/WesleyQDev/MomAI-App/releases).

MomAI is free to download. Cloud providers charge by their own pricing, and some extensions are paid in the store.

## What it does

- **Chat that remembers.** Talk by text or voice and keep long conversations in context. MomAI saves facts from your conversations in memory. Review, edit, pin or forget them in Settings > Memory.
- **Voice, hands-free.** Say "Luna" to wake MomAI, speak naturally, and hear replies as they are generated. Choose local Kokoro voices or the online Edge voice.
- **Local or cloud models.** Run MomAI Lite, Pro or Ultra on your CPU/GPU, or connect Google Gemini, OpenAI, Groq, DeepSeek, OpenRouter, OpenCode Zen or OpenCode Go with your own key.
- **Notes and documents.** Keep multiple Markdown vaults, edit with the built-in editor, follow the note graph, and open the same files in Obsidian or any text editor. Attach PDF, Word, spreadsheet and text files to chat, up to 6 attachments and 25 MB per message. MomAI indexes larger files on your machine and answers from the relevant sections.
- **Extensions run tasks.** Official extensions add tools, screens and widgets for WhatsApp, desktop automation, email, smart home, vision, news, coding and documents.
- **A home screen you set up.** Widgets for chat, reminders, automations, weather and daily content. Routines run on a schedule or when something happens.
- **Make it yours.** Six UI languages, themes, a desktop pet, global shortcuts, accessibility controls and a compact overlay for quick access.

## See it in action

[![Watch the MomAI demo](assets/demo-cover.png)](https://www.youtube.com/watch?v=qMNFRyFCZuY)

<sub>Demo in Portuguese.</sub>

## Screenshots

<sub>Chat, notes, agenda and the store, at the app window size (880 x 670).</sub>

<p align="center"><img src="assets/screenshots/chat.png" width="760" alt="MomAI chat"></p>
<p align="center"><img src="assets/screenshots/notes.png" width="760" alt="MomAI notes"></p>
<p align="center"><img src="assets/screenshots/agenda.png" width="760" alt="MomAI agenda"></p>
<p align="center"><img src="assets/screenshots/store.png" width="760" alt="MomAI store"></p>

## Official extensions

Extensions are optional. Each one lists its permissions in the store before installation. You can disable or remove an extension at any time.

| Extension | What it adds |
| --- | --- |
| [MomAI Desktop](https://github.com/WesleyQDev/momai-desktop) | Opens programs and automates on-screen tasks. MomAI shows each step. |
| [MomAI WhatsApp](https://github.com/WesleyQDev/momai-whatsapp) | Follows WhatsApp conversations and replies by voice or text from your PC. |
| [MomAI Smart Home](https://github.com/WesleyQDev/momai-smarthome) | Controls Home Assistant lights, TVs, climate, sensors and more. |
| [MomAI Vision](https://github.com/WesleyQDev/momai-vision) | Camera snapshots, motion alerts and local monitoring. |
| [MomAI E-mails](https://github.com/WesleyQDev/momai-emails) | Reads, sends and organizes email without opening the browser. |
| [MomAI News](https://github.com/WesleyQDev/momai-noticias) | A personalized Discover-style news feed with curated and custom sources. |
| [MomAI Code](https://github.com/WesleyQDev/momai-code) | Terminal with approval rules, file editing and coding projects. |
| [MomAI Docs](https://github.com/WesleyQDev/momai-docs) | Creates documents, academic papers, presentations, podcasts and explainer videos from your sources. Paid in the store. |
| [Holy Bible](https://github.com/WesleyQDev/momai-biblia-sagrada) | Bible study in six languages, 640 hymns, search, verse of the day and favorites. |

Browse the full catalog in the app store or on the [extension page](https://momaiassistente.studio/#/extensoes).

## Privacy, account and permissions

- **Account is optional.** Download and use MomAI as a guest. If you create an account, the app uses it to read your balance, orders and purchased items in the store.
- **Your data stays on your computer by default.** Local models, notes, memory and settings stay on your machine.
- **Cloud only when you turn it on.** If you configure a provider or an online feature, that service receives the data needed for the request.
- **Permissions are listed before installation.** Each extension declares its permissions in the store. Disable or remove an extension in the app to stop its future access.
- **No analytics.** The app does not include analytics or third-party tracking SDKs.
- **Verify your download.** Releases include `SHA256SUMS.txt`. The Microsoft Store is the recommended Windows channel.

Read the [privacy policy](https://momaiassistente.studio/privacy-policy-momai.html) and the [security notes](https://momaiassistente.studio/#/seguranca).

## Requirements

- **Windows:** Windows 10 or 11, x64.
- **Linux:** x64 system with Flatpak installed. Download the `.flatpak` bundle from [Releases](https://github.com/WesleyQDev/MomAI-App/releases) and install it with `flatpak install --user ./MomAI-<version>.flatpak`.
- **Hardware:** there is no single requirement for every model. Local models download on first use. Smaller models run on the CPU; larger models run better with a GPU.
- **Internet:** used for downloads, updates, web search, the store catalog and cloud providers. Local inference works offline once the models are installed.

## Documentation and support

- [User guide](https://momaiassistente.studio/docs/): setup, chat, voice, notes, providers, extensions and settings.
- [Changelog](https://momaiassistente.studio/#/changelog): what changed in each version.
- [Extension catalog](https://momaiassistente.studio/#/extensoes): official and community extensions.
- [Report an issue](https://github.com/WesleyQDev/MomAI-App/issues): include your MomAI version, operating system and steps to reproduce. Never share API keys, passwords or personal data.
- [Security notes](https://momaiassistente.studio/#/seguranca): how downloads, providers and extensions are handled.

### Build an extension

Extensions are packages with a manifest, optional React UI, tools and widgets. The published catalog is served from the MomAI registry at [`v2/store.json`](https://momai-registry.wesleyqueirozdeveloper.workers.dev/v2/store.json).

- [Extension development guide](https://momaiassistente.studio/docs/dev/overview)
- [Publishing guide](https://momaiassistente.studio/docs/dev/publishing)

## License

MomAI is proprietary software, free to download and use under the terms of the [LICENSE](LICENSE). This repository hosts public releases, the extension catalog and public extension documentation. It does not contain the application source code.

---

<div align="center">

<sub>MomAI is developed by Wesley Developer Studios.</sub>

</div>
