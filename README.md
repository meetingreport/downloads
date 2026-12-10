# MeetingReport™ — downloads

**MeetingReport turns your meetings into Word and PDF minutes, in a few minutes.**
An Android phone records the meeting, your Windows PC transcribes it locally and recognises who is speaking, and an optional AI writes the summary, the decisions and the action items. Three modes: everything on your PC (free), Expert (the sound stays on your PC, personal data masked before the AI) or full cloud AI (the sound goes to Google Gemini: fastest, most accurate).

🌐 Website: **[meetingreport.fr](https://meetingreport.fr/en/)** · [Français](https://meetingreport.fr/) · [Español](https://meetingreport.fr/es/) · [Deutsch](https://meetingreport.fr/de/) · [Italiano](https://meetingreport.fr/it/) · [Português](https://meetingreport.fr/pt/) · [Nederlands](https://meetingreport.fr/nl/)

This repository only hosts the installers (see [Releases](https://github.com/meetingreport/downloads/releases)); it contains no source code.

## ⬇ Download

| What | File | For |
|---|---|---|
| **MeetingReport for Windows** | [MeetingReport-Setup.exe](https://github.com/meetingreport/downloads/releases/latest/download/MeetingReport-Setup.exe) | Windows 10 / 11, x64 — installer; the voice model (870 MB) is downloaded during the installation |
| **Portable version** | [MeetingReport-Portable.zip](https://github.com/meetingreport/downloads/releases/latest/download/MeetingReport-Portable.zip) | No installation (company PC, USB stick): unzip, then start `meeting_report.exe` |
| **MeetingReport Mobile** | [MeetingReport-Mobile.apk](https://github.com/meetingreport/downloads/releases/latest/download/MeetingReport-Mobile.apk) | Android — open it from the phone, or scan the QR code shown by the PC |

Current versions: **MeetingReport 1.5.0** and **MeetingReport Mobile 3.11** — see the [release notes](https://github.com/meetingreport/downloads/releases).

Then follow the **[quick start](https://meetingreport.fr/en/quick_start.html)** (about 15 minutes, only once).

## ✨ What it does

- 🎙️ **Records** a meeting with the phone, or **imports** a Teams or Zoom recording, a call, an audio or video file.
- 🖥️ **Transcribes on your PC** (whisper.cpp), without Internet, and **separates the voices**.
- 🧑‍🤝‍🧑 **Names the speakers** when they introduce themselves ("My name is…").
- 📝 Produces **Word and PDF minutes**: summary, decisions, action items (who, what, when), open points, full transcript as an appendix — also with **your own Word templates**.
- 🌍 Meetings in **7 languages** (English, French, Spanish, German, Italian, Portuguese, Dutch); window in **11 languages**.
- 📱 Sends the minutes back to the **phone**, and by **e-mail** if you wish.

## 🔒 Privacy and security

- In **Everything on this PC** and **Expert** modes, the **audio stays on your PC**: transcription and voice separation run locally. In **full cloud AI** mode, the sound goes to Google Gemini with your paid key; if Gemini refuses it, the PC transcribes it locally.
- Before any text goes to an AI, your PC **masks names, phone numbers, e-mails, addresses, IBANs and card numbers**; the exact text sent is written in the PC's log. Some e-mail addresses, phone numbers and postal addresses still get through: see the measures on the **[validation page](https://meetingreport.fr/en/validation.html)**.
- The AI is **optional** and uses **your own key** (Google Gemini or Anthropic Claude): about €0.14 per hour of meeting with Gemini Flash (review and summary included). In "Everything on this PC" mode, nothing is sent over the Internet.
- The publisher never receives your audio, transcripts or minutes.

Details: **[security page](https://meetingreport.fr/en/security.html)** (file hashes, network, components) · **[validation page](https://meetingreport.fr/en/validation.html)** (measured quality of the three modes) · **[privacy policy](https://meetingreport.fr/en/privacy.html)**.

### Check your download (SHA-256, version 1.5.0)

```
7e3e73d079e1e431bfcbb1dd2f247b5e23249e9ccaed2696a59cd473b99b6319  MeetingReport-Setup.exe
d1bd68265184e6fbd92de4355b448afa5013b1655876a4c66cca77e5b1d79276  MeetingReport-Portable.zip
71a4ddf2f733ba5191d616b8374099fcbbde4a1eb6650a074720ff82ac024410  MeetingReport-Mobile.apk
```

In PowerShell: `Get-FileHash .\MeetingReport-Setup.exe -Algorithm SHA256`

> 🛡️ The installer is not code-signed yet: Windows may show **"Windows protected your PC"**. Click **More info**, then **Run anyway** — and only download MeetingReport from this page or from meetingreport.fr.

## 🧰 What you need

- A **Windows 10/11 PC** (8 GB of RAM minimum, 16 GB recommended)
- An **Android phone** with MeetingReport Mobile
- The **same Wi-Fi** for the phone and the PC — or [Tailscale](https://meetingreport.fr/en/tailscale.html) (free, optional) away from the office
- Optional: an AI key (Gemini or Claude), a Gmail address

## 🇫🇷 En français

MeetingReport transforme vos réunions en comptes rendus Word et PDF en quelques minutes. Le téléphone Android enregistre, votre PC Windows transcrit sur place et reconnaît qui parle, et une IA facultative rédige le résumé, les décisions et les actions. L'audio ne quitte jamais votre PC, et les données personnelles sont masquées avant l'IA.
👉 **[meetingreport.fr](https://meetingreport.fr/)** · [démarrage rapide](https://meetingreport.fr/demarrage_rapide.html) · [sécurité](https://meetingreport.fr/securite.html) · [confidentialité](https://meetingreport.fr/confidentialite.html)

## 📬 Contact

**[contact@meetingreport.fr](mailto:contact@meetingreport.fr)** — questions, adaptation for your company, security reports.

MeetingReport™ is published by Stéphane LEPINE (France) — a trademark whose registration has been applied for at the INPI. The open source components and their licences are listed on the [security page](https://meetingreport.fr/en/security.html) and shipped in the program's `licenses` folder.
