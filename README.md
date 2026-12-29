<div align="center">

<img src="docs/seneschal.png" width="180" alt="Seneschal: a blue house with a moustache that turns into a light bulb and puts on headphones">

# Seneschal for Home Assistant

**Your smart home, one shortcut away.**

Seneschal is the bridge between your Mac and the assistant that lives in your Home Assistant.<br>
Speak or type on the Mac, and a steward with a moustache carries your words home and brings back the answer.

🖥️ **Your Mac** &nbsp;⇄&nbsp; 🏰 **Seneschal** &nbsp;⇄&nbsp; 🏠 **Your Home Assistant**

![macOS 26+](https://img.shields.io/badge/macOS-26%2B-0B2F6E?logo=apple&logoColor=white)
![Home Assistant Assist](https://img.shields.io/badge/Home%20Assistant-Assist-18BCF2?logo=homeassistant&logoColor=white)
![12 languages](https://img.shields.io/badge/languages-12-5CCBF9)
[![Buy me a coffee](https://img.shields.io/badge/Buy%20me%20a%20coffee-FFDD00?logo=buymeacoffee&logoColor=black)](https://buymeacoffee.com/seneschal.ha)

https://github.com/user-attachments/assets/e70c50af-6f33-4092-82e9-0a92b4544425

[Features](#-features) · [Your assistant](#-set-up-your-assistant) · [Download](#-download) · [Access token](#-connect-to-home-assistant) · [Usage](#-usage) · [Languages](#-languages)

</div>

## ✨ Features

- 🎙️ **Voice on a shortcut.** Tap ⌃⌥V and speak, or hold it like a walkie-talkie.
- 🪶 **Out of your way.** A small bar waits and speaks in the corner while you keep working.
- 💬 **Real conversations.** When the assistant asks back, just answer. No need to press anything.
- ⚡ **Quick to speak.** The reply plays as it arrives, without waiting for the whole recording.
- ⌨️ **Part of the Mac.** A text panel on a shortcut, the Services menu and a URL scheme.
- ⏲️ **Timers from your speakers.** They count down in the menu bar and ring on your Mac too.
- 🎭 **A face that shows what is going on.** It becomes a light bulb, a padlock, a thermometer, a cloud and more.
- 🔒 **Careful with your data.** It talks directly to your Home Assistant, runs in the macOS sandbox and keeps the token in the Keychain.

> [!IMPORTANT]
> Seneschal is only the bridge; the thinking happens in the assistant on the other side. For the full experience, set up an assistant there with an **AI conversation agent**, **speech-to-text** and **text-to-speech**. See [Set up your assistant](#-set-up-your-assistant).

## 🎭 Eleven faces

<div align="center">
<img src="docs/faces.gif" width="720" alt="The eleven faces of Seneschal, each with its own remark while thinking">
</div>

Moustache, monocle, glasses, king, smile, wink, cool, pirate, sleepy, cat and bow. Pick one in Settings; each has its own remarks for longer waits.

## 🧠 Set up your assistant

Seneschal uses an assistant from Home Assistant (Settings → Voice assistants). It adds nothing to Home Assistant, but it can only be as clever as the assistant behind it:

| Part | What it gives you | Without it |
| --- | --- | --- |
| 🧠 **AI conversation agent** | Understands free wording, asks back and holds a conversation | The built-in agent understands only [set sentences](https://www.home-assistant.io/voice_control/builtin_sentences/) |
| 👂 **Speech-to-text (STT)** | Turns your voice into text | You can only type |
| 🗣️ **Text-to-speech (TTS)** | Reads the replies aloud | Replies appear only as text |

Guides from the Home Assistant documentation:

1. **Voice (STT and TTS):** [with Home Assistant Link](https://www.home-assistant.io/voice_control/voice_remote_cloud_assistant/), the simplest way, or [fully local](https://www.home-assistant.io/voice_control/voice_remote_local_assistant/) with Whisper and Piper.
2. **AI:** [create a personality with AI](https://www.home-assistant.io/voice_control/assist_create_open_ai_personality/), with a cloud service such as OpenAI, Anthropic or Google Gemini, or on your own hardware with Ollama.
3. **Devices:** [expose the entities](https://www.home-assistant.io/voice_control/voice_remote_expose_devices/) the assistant may see and control.
4. **Good results:** [best practices](https://www.home-assistant.io/voice_control/best_practices/) for names, areas and aliases.

New to all this? Start with [Assist](https://www.home-assistant.io/voice_control/). Then choose the assistant in the settings of Seneschal.

## 🚀 Download

You need macOS 26 or newer, on Apple silicon or Intel, and Home Assistant with [an assistant](#-set-up-your-assistant).

1. Download the `.dmg` from [Releases](https://github.com/seneschal-app/seneschal/releases/latest) and drag Seneschal to Applications.
2. Open it. macOS blocks the first launch, because this build is not notarized by Apple.
3. Go to System Settings → Privacy & Security, scroll down and click **Open Anyway**.
4. [Connect it to Home Assistant](#-connect-to-home-assistant) with an access token.
5. Press <kbd>⌃</kbd><kbd>⌥</kbd><kbd>V</kbd> and speak. The first time, macOS asks for access to the microphone; click **Allow**.

**After an update**, macOS may ask whether Seneschal can use the token saved in your keychain. Enter your Mac login password and click **Always Allow**. This happens because macOS treats each build without an Apple developer signature as a new app. The password goes to macOS, not to Seneschal.

> [!NOTE]
> This is an early version. Spotlight, Siri and Shortcuts are built in, but macOS allows them only in apps signed by an Apple developer team, so they do not work in this build yet.

## 🔑 Connect to Home Assistant

Seneschal signs in with a **long-lived access token**, a key that you create in your Home Assistant profile.

[![Open your Home Assistant profile at the security settings](https://my.home-assistant.io/badges/profile_security.svg)](https://my.home-assistant.io/redirect/profile_security/)

1. **Open your profile.** Use the button above, or in Home Assistant click your name at the bottom of the sidebar and choose the **Security** tab. In Seneschal, the link **Create a token in your Home Assistant profile** opens the same page.
2. **Create the token.** Scroll down to **Long-lived access tokens**, click **Create token** and name it, for example, `Seneschal`.
3. **Copy it right away.** Home Assistant shows the token only once. If you lose it, delete it and create a new one.
4. **Paste it into Seneschal.** In the settings, enter the address you use to open Home Assistant, such as `https://home.example.com` or, at home, `http://homeassistant.local:8123`, paste the token and click **Save and connect**. A green **Connected** means that everything works.
   The token works only with the address you saved it for. If the address changes, Seneschal asks for a token again.
5. **Choose the assistant** in the section below, or leave **Preferred in Home Assistant**.

> [!WARNING]
> A token works like a password: whoever has it can do in Home Assistant whatever you can. Do not share it or paste it into issues and screenshots. Seneschal keeps it in the macOS Keychain. To cut off access, delete the token on the same page in Home Assistant.

More in the Home Assistant documentation: [Authentication](https://www.home-assistant.io/docs/authentication/) and [My Home Assistant links](https://www.home-assistant.io/integrations/my/).

## 🏰 Usage

<div align="center">
<img src="docs/demo.gif" width="800" alt="Animated demo: spoken commands turn on the lights and check a window, a typed one locks the front door, and a kitchen timer rings in the menu bar">
</div>

| From | How |
| --- | --- |
| 🎙️ **Voice** | Tap <kbd>⌃</kbd><kbd>⌥</kbd><kbd>V</kbd> and speak; silence or another tap ends the recording. Or hold the keys for as long as you speak |
| ⌨️ **Panel** | <kbd>⌃</kbd><kbd>⌥</kbd><kbd>S</kbd> |
| 📝 **Selected text** | Services menu → Ask Seneschal |
| 🔗 **Link** | `seneschal://ask?text=…` (only fills in the field) |

### Voice bar

With the panel closed, a voice command shows only a small bar. It moves to the bottom left corner, waits there and speaks the reply. A reply that is not read aloud stays until you close it.

### Menu bar icon

The face turns into what is going on: a microphone, a speech bubble, a light bulb, a switch, a padlock, a blind, a thermometer, a cloud, headphones, a vacuum, a question mark, or a ghost when Home Assistant is out of reach.

### Timers

A timer set on a speaker counts down in the menu bar and in the panel. At the end the face turns into a ringing bell and a notification appears.

This needs Home Assistant 2026.12 or newer and speakers that support timers, but no automations. The sound belongs to the notification, so macOS silences it in Focus modes such as Do Not Disturb.

## 🌍 Languages

The whole app is translated, down to the remarks the faces make while thinking:

| | Language | In English | | Language | In English |
| :-: | --- | --- | :-: | --- | --- |
| 🇬🇧 | **English** | English (base) | 🇮🇩 | **Bahasa Indonesia** | Indonesian |
| 🇵🇱 | **Polski** | Polish | 🇷🇺 | **Русский** | Russian |
| 🇩🇪 | **Deutsch** | German | 🇨🇳 | **简体中文** | Chinese (Simplified) |
| 🇪🇸 | **Español** | Spanish | 🇮🇳 | **हिन्दी** | Hindi |
| 🇫🇷 | **Français** | French | 🇧🇩 | **বাংলা** | Bengali |
| 🇧🇷 | **Português (Brasil)** | Portuguese (Brazil) | 🇸🇦 | **العربية** | Arabic (right to left) |

- **App language:** follows macOS. To change it only for Seneschal, use System Settings → General → Language & Region → Applications.
- **Spoken language:** set by your Assist pipeline, so you can speak any language your pipeline supports, even one missing from this table.
- **Something sounds off?** Corrections from native speakers are welcome: [open an issue](https://github.com/seneschal-app/seneschal/issues).

## 🔒 Privacy and security

Seneschal connects directly to your Home Assistant.

- No Seneschal account and no servers in between.
- No analytics, tracking or advertising.
- The access token is kept in the macOS Keychain and is sent only to the address you saved it for.
- The app runs inside the macOS App Sandbox. It listens only when you start it, or when the assistant asks you something back.

Your voice and commands are processed by your Assist pipeline. Depending on how you set it up, that may include cloud services. To keep everything at home, use a [fully local assistant](https://www.home-assistant.io/voice_control/voice_remote_local_assistant/).

> [!WARNING]
> Plain `http` does not encrypt your token, voice or commands. Use it only on a home network you trust or over a VPN, and `https` everywhere else. Seneschal asks before it sends a token over `http` outside the home network.

Every release lists the SHA-256 checksum of its `.dmg`. To check your download, run `shasum -a 256 ~/Downloads/Seneschal-*.dmg`.

### Reporting a security problem

Please do not open a public issue. Write to [seneschal.ha@gmail.com](mailto:seneschal.ha@gmail.com) and describe how to repeat the problem. Never send your access token.

## 🐞 Problems and ideas

Questions, ideas or just want to say hello? Join the [thread on the Home Assistant forum](https://community.home-assistant.io/t/meet-seneschal-a-native-macos-app-for-your-home-assistant-voice-assistant-with-a-moustache/1041616).

Found a bug? [Open an issue](https://github.com/seneschal-app/seneschal/issues) and add your macOS and Home Assistant versions. Never paste your access token there. This repository holds the downloads and the documentation; the source code is not public.

## ☕ Support

Seneschal is free. If it makes your home a little nicer to talk to, you can buy its steward a coffee. He takes it with a splash of milk and tries to keep his moustache out of it.

<a href="https://buymeacoffee.com/seneschal.ha"><img src="https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png" height="48" alt="Buy me a coffee"></a>

No money to spare? A star, a bug report or a better translation helps just as much.

## 🙏 Credits

Sounds: [Home Assistant Voice Preview Edition Sounds](https://github.com/esphome/home-assistant-voice-pe/tree/dev/sounds) © 2024 by [Clayton Charles Tapp](https://www.cctaudio.com/), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Changes are listed in [`SOUNDS-LICENSE.md`](SOUNDS-LICENSE.md).

Seneschal is an unofficial project, not affiliated with Home Assistant or the Open Home Foundation.
