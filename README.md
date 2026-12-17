# Orbit for Windows

**Tell your Windows PC what to do, in any language, and watch it happen.**

Press **Alt+Shift+Space**, type or say what you want ("YouTube kholo aur lo-fi music chalao",
"नोटपैड खोलो और 'नमस्ते दुनिया' लिखो", "turn on dark mode"), and Orbit clicks, types and opens apps for you,
right on your screen. You can watch it work and take over at any moment.

![Orbit's command bar in the middle of a task](docs/images/command-bar.png)

### [⬇ Download Orbit for Windows (zip, about 190 MB)](https://github.com/Adarshk18/orbit/releases/latest/download/Orbit-win-x64.zip)

Free. Works on Windows 10 (version 2004 or newer) and Windows 11, 64-bit. Nothing to install: unzip and run.
If you already have the [.NET 10 Desktop Runtime](https://dotnet.microsoft.com/download/dotnet/10.0), the
[smaller zip (about 130 MB)](https://github.com/Adarshk18/orbit/releases/latest/download/Orbit-win-x64-needs-dotnet10.zip)
works too. All versions are on the [Releases page](https://github.com/Adarshk18/orbit/releases).

> **Orbit used to be called Swoop.** Speech recognition kept hearing "Swoop" as "soup", so it has a new name that's
> easy to say and hear. Coming from Swoop? Quit Swoop (tray icon > **Quit Swoop**), unzip Orbit and run it: it picks
> up your settings and API keys by itself. Saying "Swoop" still works too.

---

## What Orbit can do

- **Any language, typed or spoken:** Hindi, English, Hinglish, Bengali, Tamil, Marathi, Urdu, Spanish, Japanese and more.
  Orbit replies in English, or in Hinglish when you speak Hindi or Hinglish.
- **An open mic that keeps up with you.** Click the mic once and it stays on until you click it again. Orbit starts
  working while you're still speaking, and while you're talking with it you can add to the task ("and save it",
  "no, the other one") without stopping or saying its name again. It can tell when you're talking to someone else
  (a phone call, people chatting, a video playing) and ignores whatever isn't meant for it.
- **Does things for you:** opens apps and websites, searches, fills in text, changes Windows settings, works in
  your browser, Notepad, File Explorer, Office and most other apps.
- **Instant steps:** "open Notepad", "YouTube kholo", "new tab", "scroll down", "go back" happen the moment you say
  them, before the AI even answers. The AI then does the rest of the sentence.
- **Faster voice if you want it, still free:** live words on your PC show what you're saying as you speak (English),
  or realtime voice with a free Google Gemini key returns your words while you're still talking (Hindi, English,
  Hinglish).
- **Teaches you:** ask "Show me how to turn on dark mode" or "sikhao" and Orbit points at each step on screen and
  waits for you to do it, instead of clicking for you.
- **Gets faster at your tasks:** when a task works, Orbit remembers the route (apps, shortcuts and buttons, never what
  you typed) and uses it the next time you ask for something similar.
- **File jobs in one step:** making, renaming, moving or finding files can be done with one PowerShell command, which
  Orbit always shows you to approve first.
- **Shows what each task took:** time, number of AI calls and tokens, after every task.
- **You stay in control:** move the mouse or type and Orbit pauses. It asks before anything risky.
- **Your choice of AI:** Google Gemini, OpenAI, Anthropic Claude, Groq, OpenRouter, DeepSeek, Kimi, MiniMax, or a
  model running on your own PC.

---

## Set it up (about 5 minutes)

### 1. Download and unzip

1. Click the **Download** link above.
2. Open your Downloads folder, right-click **Orbit-win-x64.zip** and choose **Extract All…**, then **Extract**.
   (Don't run Orbit from inside the zip without extracting it.)
3. Optional: move the extracted folder somewhere permanent, such as Documents.

The folder has **Orbit.exe** (the app), **START-HERE.txt** (these steps in short), the licenses, and two folders,
**models** (Orbit's speech recognizer) and **runtimes**. Keep them all together.

### 2. Run Orbit

Double-click **Orbit.exe**.

Windows may show **"Windows protected your PC"**. That appears for any new app that isn't code-signed yet.
Click **More info**, then **Run anyway**.

Orbit starts in the **notification area** at the bottom right of the taskbar (click **^** if you don't see the
orange icon), and a setup guide opens.

![The setup guide](docs/images/setup-guide.png)

### 3. Connect an AI model (one time)

Orbit needs an AI model to think with. **Nothing is built in and no account comes with Orbit**: you connect your own,
and your key stays on your PC.

**Easiest: Google Gemini**

1. Go to **https://aistudio.google.com/apikey** and sign in with your Google account.
2. Click **Create API key** and copy the key.
3. In Orbit's setup guide click **Open Settings** (or right-click the Orbit tray icon and choose **Settings…**).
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

### 4. Open Orbit and give it a job

Press **Alt+Shift+Space** anywhere. (If another app already uses that shortcut, Orbit picks a free one and tells you which.)

Type what you want and press **Enter**. Try:

- `YouTube kholo aur lo-fi music chalao`
- `नोटपैड खोलो और 'नमस्ते दुनिया' लिखो`
- `Open Settings and turn on dark mode`
- `Show me how to turn on dark mode`
- `Search the web for the weather in Mumbai`

### 5. Talk to it (optional)

Click the **mic** button in the bar. It turns orange and **stays on until you click it again**.

![The open mic, listening for the next instruction](docs/images/command-bar-listening.png)

- Just speak. Orbit starts on your first clear words and finishes when you pause. Keep giving more: "YouTube kholo", then "lo-fi music search karo", then "pehla video chalao".
- While a spoken task runs, and for a few seconds after, what you say goes straight to it: "and make it louder", "no, the second one".
- Talk to people around you as usual: Orbit shows **"Not for me"** and does nothing when the words weren't meant for it.
- To be sure Orbit knows you're talking to it, start with **"Orbit, …"** (for example "Orbit, open Notepad").
- Hiding the bar (Esc, or the shortcut) also turns the mic off.

| Say | What happens |
|---|---|
| "stop", "ruko", "bas" | Stops the current task |
| "yes", "haan", "kar do" | Approves the question Orbit is asking |
| "no", "nahi", "mat karo" | Declines it |
| "mic off", "stop listening", "mic band karo" | Turns the mic off |

The first time, Windows asks **"Allow Orbit to access your microphone?"**. Click **Allow**: Orbit can't hear anything
until you do.

Orbit understands speech by itself, on your PC: **no sound leaves your computer**, and no Windows speech setting is
needed. English understands Hinglish. For Hindi in Devanagari, choose Hindi in **Settings > Language & voice > Voice
language**; if you switch between languages, choose **Any language** (it takes a few seconds longer per instruction).

**Voice recognition** (same Settings page) has three choices, all free:

| Choice | What it does |
|---|---|
| **On this PC** (default) | Offline. The words appear about once a second while you speak. |
| **On this PC + live words** | Also shows what you're saying about every 0.3 s. Offline. Live words are English only; Orbit still acts on the accurate text. |
| **Realtime: Google Gemini free tier** (experimental) | Streams your speech to Google and gets the words back while you're still talking, in Hindi, English or Hinglish. Needs a free API key from [Google AI Studio](https://aistudio.google.com/apikey) (Settings > Model: pick Google Gemini, paste the key, click Save; you can switch back to your usual model afterwards and the key stays saved). Google may use free-tier audio to improve its products. If it can't connect, Orbit listens on your PC instead. |

---

## Staying in control

- **Your input always wins:** move the mouse or press a key and Orbit pauses.
- **Stop any time:** press **Esc twice**, click the stop button, press the shortcut, or say "stop".
- **Asks first:** before sending messages or emails, posting, buying, deleting, closing apps, typing into password
  fields or opening files, Orbit shows a card and waits for your OK.

  ![Orbit asking before sending an email](docs/images/command-bar-confirm.png)

- Orbit can't control apps that run as administrator.

## Privacy

- What Orbit sees of your screen (the list of buttons and text in the window you're using, and a screenshot only when
  needed) goes **only to the AI provider you chose**, to decide the next step. Orbit saves no screenshots.
- While the mic is on, Orbit turns speech into text **on your PC** (no sound is sent anywhere), unless you choose
  realtime voice, which sends your speech (not the silence in between) to Google. Phrases that aren't
  dropped right away go to your AI model as text, to decide whether they were meant for Orbit. Turn the mic off for private
  conversations, or tick **"only act when I start with Orbit"** in Settings so nothing else goes to the model.
- Settings are stored in `%LOCALAPPDATA%\Orbit` and keys in Windows Credential Manager. Nothing is sent to the
  makers of Orbit.

## Settings worth knowing

![Orbit's settings](docs/images/settings.png)

- **Model:** switch provider or model at any time (also from the model button in the bar).
- **Voice language:** the language Orbit listens in.
- **Voice recognition:** on this PC, with live words, or Google's realtime voice (see [Talk to it](#5-talk-to-it-optional)).
- **Instant steps:** on by default; untick it if you'd rather the AI decide every step.
- **Speak replies aloud:** Orbit reads its answers out (not while the mic is on, so it doesn't hear itself).
- **Shortcut:** choose another key combination for opening Orbit.
- **Custom instructions:** for example "Always reply in Hinglish" or "Use Chrome for web pages".
- **Start Orbit when I sign in to Windows:** Orbit then waits in the tray after every restart, ready for
  Alt+Shift+Space. You can also switch it off in Windows Settings > Apps > Startup.

## Troubleshooting

| Problem | Fix |
|---|---|
| "Windows protected your PC" | Click **More info**, then **Run anyway**. |
| Nothing happens when I press Alt+Shift+Space | Another app may have taken it. Click the Orbit tray icon; Orbit also tells you which shortcut it switched to. Change it in Settings. |
| "Windows is blocking the microphone" | Windows Settings > Privacy & security > Microphone: turn on **Microphone access** and **Let desktop apps access your microphone**. |
| The mic is on but Orbit doesn't react | Look for Windows' **"Allow Orbit to access your microphone?"** box (it may be behind other windows) and click **Allow**. Windows asks again if you move Orbit to another folder. If **"Only act when I start with “Orbit”"** is ticked in Settings, begin with "Orbit, …". |
| "No sound is reaching the microphone" | The microphone is muted or not the one you use. Unmute it, or pick the right one in Windows Settings > System > Sound > Input. |
| Orbit hears the wrong words | Speak a little closer to the microphone, and check that the voice language in Orbit's Settings is the one you speak (English also covers Hinglish). |
| The model gives an error | Open Settings and click **Test connection**. Check the key, your internet, and your provider's usage limits. |
| Orbit can't click inside an app | Apps running as administrator can't be controlled. Games and some web apps work through screenshots, which is slower. |
| My antivirus warns about Orbit | Orbit controls the mouse and keyboard, which some antivirus tools flag. Only download it from this page. |

## Updating and removing

- **Update:** download the new zip from the [Releases page](https://github.com/Adarshk18/orbit/releases), close
  Orbit (right-click the tray icon > **Quit Orbit**) and replace the old folder.
- **Remove:** quit Orbit (tray icon > **Quit Orbit**), untick **Start Orbit when I sign in** if you turned it on, and
  delete its folder. To remove its settings too, delete `%LOCALAPPDATA%\Orbit` (and `%LOCALAPPDATA%\Swoop` if you
  used Swoop); saved keys are under **Windows Credentials** in Credential Manager, named `Orbit/…` (and `Swoop/…`).

## License and credits

Orbit is free to use under the [MIT license](LICENSE). It is based on
[Freefall](https://github.com/kendrekaran/freefall), an open-source macOS app (MIT).
Orbit is an independent project, not affiliated with Microsoft, Google, OpenAI or Anthropic.

What's new: see the [changelog](CHANGELOG.md).
