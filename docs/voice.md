# Voice conversation in Onigio

Talk to the Onigio agent instead of typing. You speak, it answers out loud, and you can cut in at any time. Voice works on the web at [onigio.com/ask](https://onigio.com/ask) and in the desktop app, which uses the same interface.

Chinese and English are what we use and tune voice for. Other languages may be recognized, but we do not promise them yet.

## Start and stop

| Where | How to start |
| --- | --- |
| Ask (classic chat) | the **Voice conversation** button |
| Agent workspace | the **Voice mode** button in the composer, or type `/voice` |
| Any message | **Read aloud** under the answer |
| Typing box | the **Voice input** microphone, for dictation |

In the agent workspace, voice needs a connected session: an agent on this computer, on a remote computer, or in the cloud. `/voice stop` turns it off and `/voice settings` lets you choose a voice for the next time you start.

To end a conversation, any of these works:

- Press **Hang up**, or `Esc`.
- Just say so, the way you would to a person: "that's all, bye", 「嗯，好，那退出吧」, 「先停在这里」. Requests that merely contain the word, such as "how do I exit vim", are treated as normal requests.
- Say nothing. After a quiet spell the assistant says it will hang up, and stops if you speak. The default is 2 minutes; in the browser you can pick never, 1, 2, 5, 10 or 30 minutes from the top line of the voice window. Time spent while the assistant is still thinking or running tools does not count.

## While you talk

- **It keeps listening.** You do not hold a button. Tap the pet or the button to end your sentence early, or to interrupt the answer. **Redo** drops the sentence you are in the middle of.
- **You can interrupt.** Start talking while it reads and it stops. It first turns its own voice down, then decides whether that was really you. If what it hears matches what it is saying, that is its own echo coming back through your speakers, and it keeps going. The browser's echo cancellation, noise suppression and automatic gain are on.
- **Short commands work.** "Continue" picks up an interrupted answer. 「不对，我是说…」 ("no, I mean...") replaces the part it was interrupted on.
- **You see what it heard.** What it recognized appears in the pet's speech bubble for about two seconds.
- **You can read along.** The spoken answer is shown with the sentence being read highlighted. **Show full answer** opens the whole text. The highlight is timed from the text, so it can run slightly ahead of or behind the voice.
- **The pet reacts.** It shows listening, thinking, speaking, being interrupted and not hearing you, and its mouth follows the voice. If voice drops, tap the pet to start again.
- **You can see where the time goes.** The top line shows the delay, for example "1.8 s"; click it to see each step.
- **New sessions get a name.** A session started by voice is named after your first spoken turn.

## Read aloud and dictation

- **Read aloud** speaks a single answer. Code blocks, tables and formulas are not read out character by character. It says something like "the code is on screen" instead.
- **Voice input** records up to one minute. Press **Stop & transcribe**, and the text lands in the typing box for you to check before sending. If nothing was heard, or the model is still loading, it tells you for a few seconds instead of failing silently.

## Desktop app: on-device voice

The first time you use voice in the desktop app, it asks whether to download on-device voice models. Choose **Download**, or **Use the cloud this time**. Settings › Voice downloads the models later.

On-device voice keeps your audio on your computer. A GPU helps: on integrated graphics or CPU only, speech can come out slower than real time, and recognition falls back to the cloud if it takes too long.

### In the next desktop release

These are built but not in the current download (1.1.2). They need the next desktop release:

- **Pick the recognition model** in Settings › Voice. Your speech is recognized once, by the model you chose.

  | Purpose | Models |
  | --- | --- |
  | Live captions | X-ASR 480 ms zh-en, Zipformer bilingual |
  | Recognition | SenseVoice-Small, Paraformer-zh-small, Qwen3-ASR-0.6B |
  | Speech | Kokoro-82M, Qwen3-TTS 0.6B / 1.7B |

  Models download from ModelScope or Hugging Face, depending on where you are. Interrupted downloads resume. Each model shows its size before you download it.
- **On-device read aloud and dictation.** The **Read aloud** button and the typing-box microphone use the local models when they are installed.
- **"Only answer my voice".** Read three short sentences to enrol your voice. After that, other people talking near you neither interrupt the assistant nor get sent to it. The voiceprint is stored only on your computer.
- **Personal lexicon.** Works like a keyboard dictionary:
  - It learns words you correct in dictation before sending, and words you add by hand.
  - It imports Sogou `.scel`, Microsoft Pinyin `.dat` and Rime dictionaries or plain word lists, and exports to Rime.
  - It stays on your computer, and you can clear it.
  - It currently works with Qwen3-ASR only.
- **Hang up when quiet** in Settings › Voice. This is the same choice as the browser's quiet-time menu.
- **Load timing.** Load voice models when the app starts, or when first used and released after 30 minutes idle.

## Where your audio goes

Without on-device models, the text to read aloud and the speech you record go to Onigio's voice service. If that service is unavailable, they are handled by Alibaba Cloud DashScope or Volcano Engine speech services instead. With on-device models, recognition and speech stay on your computer.

## Known limits

- **Not yet tested end to end on real hardware:** voice on all three kinds of agent session (this computer, a remote computer, the cloud).
- **Not yet tuned on real hardware:** the echo and interruption thresholds, especially with loud speakers.
- **Phones and tablets:** voice in mobile browsers is not verified. The microphone only works over HTTPS.
- **Captions while you speak:** these need on-device recognition. Cloud recognition shows the text when you finish a sentence.
- **If the cloud voice service is down:** read aloud falls back to the browser's own voice, and dictation has no fallback.

Found something off? [Open an issue](https://github.com/stareing/onigio/issues/new/choose) with your browser or app version.
