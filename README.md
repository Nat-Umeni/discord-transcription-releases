# Discord Live Captions

A Discord bot that sits in a voice call and captions it live into a thread, so
Deaf and hard-of-hearing members can follow meetings and events.

- **Live captions**, one message per speaker turn, growing as they talk.
- **Note-takers fix captions** as they go: right-click → Apps → Fix caption
  to change words, re-credit the speaker or add tone tags like `[laughs]`.
- **Typed messages** in the call's chat are copied in, so people who'd rather
  type can take part.
- **A transcript** (`.txt` and `.md`) is posted when captions stop, for
  anyone who missed the call.
- **Opting out:** anyone with the server's no-captions role is never
  captioned; their audio isn't even decoded.
- **Green and private:** speech is turned into text on the host's own CPU by
  a small speech model via
  [sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx)). No cloud AI, no
  LLMs, no GPU. Audio is never sent anywhere or stored.

## Running it

Download the zip for your system from the public
[releases repository](https://github.com/Nat-Umeni/discord-transcription-releases/releases/latest)
(`discord-live-captions-windows-x64.zip` or `discord-live-captions-linux-x64.zip`),
unzip it and follow [`HOW-TO-RUN.txt`](build/HOW-TO-RUN.txt) inside: make
the Discord bot, invite it, start the program and paste the bot token. The
first start downloads the speech model (about 660 MB): it isn't in the zip,
because it's NVIDIA's, under their own licence.

It updates itself: it checks for a new release when it starts and once a day,
and installs it once no captions are running.
