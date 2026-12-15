# Swoop for Windows

**Tell your Windows PC what to do, in any language, and watch it happen.**

Press **Alt+Shift+Space**, type or say what you want ("YouTube kholo aur lo-fi music chalao",
"नोटपैड खोलो और 'नमस्ते दुनिया' लिखो", "turn on dark mode"), and Swoop clicks, types and opens apps for you,
right on your screen. You can watch it work and take over at any moment.

![Swoop's command bar in the middle of a task](docs/images/command-bar.png)

### [⬇ Download Swoop for Windows (zip, about 70 MB)](https://github.com/Adarshk18/swoop/releases/latest/download/Swoop-win-x64.zip)

Free. Works on Windows 10 (version 2004 or newer) and Windows 11, 64-bit. Nothing to install: unzip and run.
All versions are on the [Releases page](https://github.com/Adarshk18/swoop/releases).

---

## What Swoop can do

- **Any language, typed or spoken:** Hindi, English, Hinglish, Bengali, Tamil, Marathi, Urdu, Spanish, Japanese and more.
  Swoop replies in the language and script you used.
- **An open mic.** Click the mic once and it stays on until you click it again. Give one instruction after another,
  even while Swoop is still working. Swoop can tell when you're talking to someone else (a phone call, people
  chatting, a video playing) and ignores whatever isn't meant for it.
- **Does things for you:** opens apps and websites, searches, fills in text, changes Windows settings, works in
  your browser, Notepad, File Explorer, Office and most other apps.
- **Shows you how:** ask "Where are the Wi-Fi settings?" and Swoop circles and labels things on screen instead of clicking.
- **You stay in control:** move the mouse or type and Swoop pauses. It asks before anything risky.
- **Your choice of AI:** Google Gemini, OpenAI, Anthropic Claude, Groq, OpenRouter, DeepSeek, Kimi, MiniMax, or a
  model running on your own PC.

---

## Set it up (about 5 minutes)

### 1. Download and unzip

1. Click the **Download** link above.
2. Open your Downloads folder, right-click **Swoop-win-x64.zip** and choose **Extract All…**, then **Extract**.
   (Don't run Swoop from inside the zip without extracting it.)
3. Optional: move the extracted **Swoop** folder somewhere permanent, such as Documents.

The folder has three files: **Swoop.exe** (the app), **START-HERE.txt** (these steps in short) and **LICENSE**.

### 2. Run Swoop

Double-click **Swoop.exe**.

Windows may show **"Windows protected your PC"**. That appears for any new app that isn't code-signed yet.
Click **More info**, then **Run anyway**.

Swoop starts in the **notification area** at the bottom right of the taskbar (click **^** if you don't see the
orange icon), and a setup guide opens.

![The setup guide](docs/images/setup-guide.png)

### 3. Connect an AI model (one time)

Swoop needs an AI model to think with. **Nothing is built in and no account comes with Swoop**: you connect your own,
and your key stays on your PC.

**Easiest: Google Gemini**

1. Go to **https://aistudio.google.com/apikey** and sign in with your Google account.
2. Click **Create API key** and copy the key.
3. In Swoop's setup guide click **Open Settings** (or right-click the Swoop tray icon and choose **Settings…**).
4. Under **Model**, set **Provider** to **Google Gemini**.
5. Paste the key into **API key**, click **Save**, then **Test connection**. You should see a check mark.

**Other choices** (same place in Settings):

| Provider | Where to get a key |
|---|---|
| Google Gemini | [aistudio.google.com/apikey](https://aistudio.google.com/apikey) |
| OpenAI | [platform.openai.com/api-keys](https://platform.openai.com/api-keys) |
| Groq (very fast) | [console.groq.com/keys](https://console.groq.com/keys) |
| OpenRouter (many models, one key) | [openrouter.ai/settings/keys](https://openrouter.ai/settings/keys) |
| Anthropic (Claude) | [platform.claude.com/settings/keys](https://platform.claude.com/settings/keys) |
| DeepSeek | [platform.deepseek.com/api_keys](https://platform.deepseek.com/api_keys) |
| Kimi (Moonshot) | [platform.moonshot.ai/console/api-keys](https://platform.moonshot.ai/console/api-keys) |
| MiniMax | [platform.minimax.io](https://platform.minimax.io) |
| Claude Code | If you have a Claude subscription: install Claude Code, run `claude` once in a terminal to sign in, and pick **Claude Code** in Settings. No key needed. |
| Ollama or LM Studio | Runs a model on your own PC, free, but needs a powerful PC (a good graphics card). |

API providers charge for what you use (some have free tiers with limits); check your provider's pricing page.

Your key is saved encrypted in **Windows Credential Manager**, never in a file. Never post your key anywhere or share it.

### 4. Open Swoop and give it a job

Press **Alt+Shift+Space** anywhere. (If another app already uses that shortcut, Swoop picks a free one and tells you which.)

Type what you want and press **Enter**. Try:

- `YouTube kholo aur lo-fi music chalao`
- `नोटपैड खोलो और 'नमस्ते दुनिया' लिखो`
- `Open Settings and turn on dark mode`
- `Show me where the Wi-Fi settings are`
- `Search the web for the weather in Mumbai`

### 5. Talk to it (optional)

Click the **mic** button in the bar. It turns orange and **stays on until you click it again**.

![The open mic, listening for the next instruction](docs/images/command-bar-listening.png)

- Just speak. Each instruction runs when you pause. Keep giving more: "YouTube kholo", then "lo-fi music search karo", then "pehla video chalao".
- Talk to people around you as usual: Swoop shows **"Not for me"** and does nothing when the words weren't meant for it.
- To be sure Swoop knows you're talking to it, start with **"Swoop, …"** (for example "Swoop, open Notepad").
- Hiding the bar (Esc, or the shortcut) also turns the mic off.

| Say | What happens |
|---|---|
| "stop", "ruko", "bas" | Stops the current task |
| "yes", "haan", "kar do" | Approves the question Swoop is asking |
| "no", "nahi", "mat karo" | Declines it |
| "mic off", "stop listening", "mic band karo" | Turns the mic off |

The first time, Swoop may say it needs **Online speech recognition**. It opens the right Windows Settings page:
switch **Online speech recognition** on, then click the mic again.

The open mic understands English and Hinglish (English (India) is used when your PC is set to India). For Hindi in
Devanagari or other languages, choose the language in **Settings > Language & voice > Voice language**. The mic then
uses Windows voice typing, which stops after each instruction.

---

## Staying in control

- **Your input always wins:** move the mouse or press a key and Swoop pauses.
- **Stop any time:** press **Esc twice**, click the stop button, press the shortcut, or say "stop".
- **Asks first:** before sending messages or emails, posting, buying, deleting, closing apps, typing into password
  fields or opening files, Swoop shows a card and waits for your OK.

  ![Swoop asking before sending an email](docs/images/command-bar-confirm.png)

- Swoop can't control apps that run as administrator.

## Privacy

- What Swoop sees of your screen (the list of buttons and text in the window you're using, and a screenshot only when
  needed) goes **only to the AI provider you chose**, to decide the next step. Swoop saves no screenshots.
- While the mic is on, **Windows' online speech service** hears what is said near your PC, and phrases that aren't
  dropped right away go to your AI model to decide whether they were meant for Swoop. Turn the mic off for private
  conversations, or tick **"only act when I start with Swoop"** in Settings so nothing else goes to the model.
- Settings are stored in `%LOCALAPPDATA%\Swoop` and keys in Windows Credential Manager. Nothing is sent to the
  makers of Swoop.

## Settings worth knowing

![Swoop's settings](docs/images/settings.png)

- **Model:** switch provider or model at any time (also from the model button in the bar).
- **Voice language:** the language Swoop listens in.
- **Speak replies aloud:** Swoop reads its answers out (not while the mic is on, so it doesn't hear itself).
- **Shortcut:** choose another key combination for opening Swoop.
- **Custom instructions:** for example "Always reply in Hinglish" or "Use Chrome for web pages".

## Start Swoop with Windows (optional)

Press **Win+R**, type `shell:startup` and press Enter. Right-click **Swoop.exe**, choose **Show more options >
Create shortcut**, and move the shortcut into the folder that opened.

## Troubleshooting

| Problem | Fix |
|---|---|
| "Windows protected your PC" | Click **More info**, then **Run anyway**. |
| Nothing happens when I press Alt+Shift+Space | Another app may have taken it. Click the Swoop tray icon; Swoop also tells you which shortcut it switched to. Change it in Settings. |
| "Online speech recognition" message | Windows Settings > Privacy & security > Speech: turn on **Online speech recognition**. |
| "Windows is blocking the microphone" | Windows Settings > Privacy & security > Microphone: turn on **Microphone access** and **Let desktop apps access your microphone**. |
| The mic stops after each instruction | Your voice language isn't available for the open mic. Pick English (India) or English (United States) in Swoop's Settings. |
| The model gives an error | Open Settings and click **Test connection**. Check the key, your internet, and your provider's usage limits. |
| Swoop can't click inside an app | Apps running as administrator can't be controlled. Games and some web apps work through screenshots, which is slower. |
| My antivirus warns about Swoop | Swoop controls the mouse and keyboard, which some antivirus tools flag. Only download it from this page. |

## Updating and removing

- **Update:** download the new zip from the [Releases page](https://github.com/Adarshk18/swoop/releases), close
  Swoop (right-click the tray icon > **Quit Swoop**) and replace the old folder.
- **Remove:** quit Swoop (tray icon > **Quit Swoop**) and delete its folder. To remove its settings too, delete `%LOCALAPPDATA%\Swoop`; saved keys
  are under **Windows Credentials** in Credential Manager, named `Swoop/…`.

## License and credits

Swoop is free to use under the [MIT license](LICENSE). It is based on
[Freefall](https://github.com/kendrekaran/freefall), an open-source macOS app (MIT).
Swoop is an independent project, not affiliated with Microsoft, Google, OpenAI or Anthropic.

What's new: see the [changelog](CHANGELOG.md).
