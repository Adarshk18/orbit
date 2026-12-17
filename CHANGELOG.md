# What's new in Orbit

## 0.3.1 (17 December 2026)

- **Fixed: the mic stopped after the first long sentence** with "Orbit's speech recognizer stopped: Specified method
  is not supported". If you have 0.3.0, please update.
- **Instant steps.** "Open Notepad", "YouTube kholo", "यूट्यूब खोलो", "new tab", "neeche scroll karo", "go back":
  Orbit does these the moment it hears them, before the AI answers, and the AI carries on with the rest of the
  sentence. "Open Notepad" on its own needs no AI call at all. Only exact app and site names count, so a word cut off
  while you're still speaking never opens the wrong thing. You can turn this off in Settings.
- **Live words (optional, free, on your PC).** Settings > Language & voice > Voice recognition > "On this PC + live
  words" shows what you're saying about every 0.3 s, roughly a second sooner than before. English only for now
  (Hinglish comes out garbled), so it's off by default. Orbit still acts on its accurate text, not the live words.
- **Realtime voice (optional, experimental, free tier).** "Realtime: Google Gemini free tier" streams your speech to Google's live
  transcription and gets the words back while you're still talking, in Hindi, English or Hinglish. It needs a free
  Google AI Studio API key and costs nothing, but Google may use free-tier audio to improve its products. Only your
  speech is sent, not the silence in between, and Orbit goes back to listening on your PC if the connection fails.
- **Looks again as soon as an app has settled,** instead of always waiting the same time after each step: quicker
  when little changes, a bit longer while a window or page is still loading.
- **Shows how fast it started:** the bar shows how long after your first word the first step happened.
- The zips are bigger (about 190 MB and 130 MB) because they include the live-words model.

## 0.3.0 (17 December 2026)

- **Swoop is now Orbit.** Speech recognition kept hearing "Swoop" as "soup"; "Orbit" is heard right in English and
  in Hindi. Your Swoop settings and API keys move over by themselves, and saying "Swoop" still works.
- **Works while you talk.** Orbit starts on the first clear words of an instruction instead of waiting for you to
  finish. It opens the app or page right away and waits for the end of the sentence before typing, sending or
  deleting.
- **No more stopping and repeating.** While a spoken task runs, and for a few seconds after, what you say goes
  straight to it, even if you ticked "only act when I start with Orbit".
- **Replies in English or Hinglish.** Never in Devanagari, unless you ask Orbit to type Hindi text that way.
- **Guide mode.** "Show me how…" or "sikhao…": Orbit points at each step and waits for you to do it.
- **Remembers what worked** and uses it for similar requests next time (never what you typed).
- **File jobs in one step** with a PowerShell command that Orbit always shows you to approve first.
- **Time, AI calls and tokens** shown after every task.
- **Safer and steadier:** text on web pages that tries to give the AI orders is flagged and not followed, and a task
  that keeps repeating the same steps is stopped.
- **Better in Chrome, Edge, Teams, VS Code and other Chromium apps**, which used to show Orbit only one or two
  buttons on the first look.
- **Start when I sign in** (Settings): Orbit waits in the tray after every restart.
- **Speech is recognized on your PC.** No sound leaves it, and Windows' online speech setting isn't needed any more.
- Typing into Windows 11 Notepad no longer garbles text.

## 0.2.0 (16 December 2026)

- **Open mic.** Click the mic once and it stays on until you click it again. Give instruction after instruction,
  even while Swoop is still working: what you say during a task is added to it, or done right after it.
- **Knows when you're talking to someone else.** Phone calls, people chatting and videos are ignored ("Not for me").
  Optional: only act when you start with "Swoop".
- **Quick voice commands:** "stop" / "ruko" / "bas" stops a task, "yes" / "haan" / "kar do" approves, "no" / "nahi"
  declines, "mic off" stops listening. Casual words like "okay" never approve anything.
- Clear messages, and the right Windows Settings page, when online speech recognition or microphone access is off.

## 0.1.0 (15 December 2026)

First version.

- Command bar on Alt+Shift+Space (switches to a free shortcut if another app has it). Type or speak in any
  language; Swoop replies in your language and script, and can read replies aloud.
- Clicks, types, opens apps, websites and Settings pages; draws circles, arrows and notes to show you things.
- Your input always wins: Swoop pauses when you use the mouse or keyboard; stop with Esc Esc, the stop button or the shortcut.
- Asks before sending, buying, deleting, closing apps, typing into password fields and opening files.
- Works with Google Gemini, OpenAI, Anthropic, Groq, OpenRouter, DeepSeek, Kimi, MiniMax, Claude Code, Ollama and LM Studio.
  Keys are stored in Windows Credential Manager.
