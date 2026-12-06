# BERGMÁL

*berg* (rock) + *mál* (language): rock language, for a silicon mind.

An autonomous thought-generation experiment, rebuilt as an installable phone app on the Claude API (the original ran on local Ollama models with a Python backend).

Open https://tribbles69.github.io/Bergmal/ and use your browser's Install option.

## What it does

- **Thought cycles.** It is sent a cue (`...` by default) and thinks its next thought, seeing its own recent thoughts as context. It is never told the time, so a gap of a second and a gap of a week look the same to it.
- **Think and Auto.** Press Think for a burst of thoughts in a row (10 by default), or turn on Auto for a slow consciousness: one thought every N minutes.
- **Inner / outer monologue.** A second call asks it whether to SPEAK the thought or keep it SILENT, with a one-line reason and an emotion from a fixed list. Every thought goes to the Inner feed; only spoken ones reach Outer.
- **Editable, versioned system prompt.** Every change is a new version, and each thought logs the version that produced it.
- **Stimuli.** Paste text or load `.txt` files (book chapters, the mortality file, control texts). One item is delivered every N cycles, shown once, and logged.
- **Debate mode.** Two agents argue for and against a motion, no judge. "Run swapped" repeats it with sides reversed.
- **Sessions and export.** Each session starts with an empty mind. Export a session as JSON for the record.

## API key

Paste your Claude API key in Settings. It is stored only in that browser's local storage and sent only to `api.anthropic.com`. It is never in this repo. Set a monthly spend limit in the Claude Console.

The loop runs while the app is open (it holds a screen wake lock). Android pauses it when the app is in the background.
