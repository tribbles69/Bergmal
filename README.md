# BERGMÁL

*berg* (rock) + *mál* (language): rock language, for a silicon mind.

An autonomous thought-generation experiment, rebuilt as an installable phone app on the Claude API (the original ran on local Ollama models with a Python backend).

Open https://tribbles69.github.io/Bergmal/ and use your browser's Install option.

## What it does

- **Two minds, A and B (Pair mode).** They take turns. Each has its own model, system prompt, short-term memory (its last few thoughts) and long-term notes it rewrites itself every N thoughts. Neither can see the other's inner log. Whatever one sends out arrives in the other's next thought. Solo mode runs A alone.
- **Inner / outer.** Each thought is private. A second call then asks whether it wants to say something (it writes the actual words, which need not repeat the thought), why, and optionally a feeling in its own words. Thoughts go to the Inner feed; only what is said reaches Outer and the other mind.
- **Faces.** Each mind also sets a face after every thought (eyes, brows, mouth, gaze, 0–10). The other always sees it, in words, whether or not anything was said. Outer shows both live faces and every turn.
- **No clock.** Neither mind is ever told the time. Press **Think** for a burst of rounds, or turn on **Auto** for one round every N minutes.
- **Shared stimuli.** Paste text or load `.txt` files. One item is delivered every N rounds, to both minds.
- **Aaron-only controls (Minds tab).** Edit or wipe either mind's prompt and notes, change models, memory size and timing. Every change is versioned and logged; the minds never see these controls.
- **Debate mode.** Two agents argue for and against a motion, no judge, kept apart from the minds' memories.
- **Sessions and export.** New sessions start with empty short-term memory; long-term notes can carry over. Export a session as JSON.

## API key

Paste your Claude API key in Settings. It is stored only in that browser's local storage and sent only to `api.anthropic.com`. It is never in this repo. Set a monthly spend limit in the Claude Console.

The loop runs while the app is open (it holds a screen wake lock). Android pauses it when the app is in the background.
