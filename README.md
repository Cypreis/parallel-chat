# Parallel chat

A local chat app that answers a question as a set of side-by-side **cards**,
one per part of the answer, instead of one long reply. Every card has its own
follow-up thread, so you can dig into one part without losing the others.

- **Cards, not a wall of text.** A question is split into the parts that
  matter (options to compare, steps, angles), each written in its own card.
- **A thread per card.** Ask a follow-up on any card. The model either
  answers in that card's thread or opens a new card beside it.
- **Three ways to look at it.** *Fit* shows every card at once. *Strip* is a
  row of full-height columns (1/4, 1/3, 1/2, Full, or *Focus*, with the
  current card centred between readable neighbours). *Flow* is one growing
  chat where follow-up cards nest under the card they came from.
- **Links and decisions.** Cards link to related cards, even across chats.
  A decision is a rule the model must follow, in one chat or in all of
  them. Pin one from a reply, a card or selected text, pick the cards it
  changes, and those are marked *Out of date* until you refresh them.
- **Answer length and thinking level.** Auto, Brief, Medium or Detailed;
  and how long the model reasons (Anthropic and ChatGPT), from the pickers
  in the message box or in Settings.
- **Diagrams, charts and math.** Cards can hold Mermaid diagrams, Vega-Lite
  charts, small SVG drawings and LaTeX formulas, drawn in the page (the
  libraries come with `npm install` and load only when a card needs them).
- **Optional planning model.** In fan-out generation, a small fast model
  can decide which cards to make while the answer model writes them
  (Settings → Answers → Planning model). Off until you set it.
- **Saved cards.** The bookmark on a card saves it. **Saved** (top bar or
  sidebar, key `S`) opens a whiteboard of every saved card: drag them
  anywhere, sort them into folders you make (the bookmark asks which folder as you save), hide a card's follow-ups with its small
  button. Cards saved from the same question are joined by a dashed line, a
  card and its sub-card by a thick one.
- **Files.** Attach text, code, CSV, JSON, Markdown, PDF or Word files with
  the paperclip, by dropping them on the page or by pasting them. The model
  reads a chat's files with every answer and reply in that chat.
- **Notes.** Private notes on a chat or on any card. The model never sees
  them.
- **Your chats, organised.** Search every chat (titles, questions, cards,
  notes, file names), rename, pin to the top, sort into groups (drag a chat
  onto a group), export as Markdown, or delete for good.
- **Your keys stay with you.** It runs on your machine and talks to the model
  provider you choose with your own API key.

## Interface and interaction guide

Parallel chat is arranged around a board of answer cards rather than a
transcript. The board is the largest part of the window; navigation and
controls sit around its edges so you can keep several parts of an answer in
view. The interface follows the operating system's light or dark appearance,
uses compact controls and rounded surfaces, and respects the system's reduced
motion preference.

### The first screen and the question box

With no chat open, the main area shows the prompt “What do you want to work
through?”, a short explanation of the card format, three example questions,
and a row of layout choices. The examples fill and send the question for you.
The layout choices preview Fit, Strip and Flow; they select how the answer
board is displayed, not a different kind of model.

The composer is docked along the bottom of the main area. It contains a
multiline question field, an attachment button, an answer-length picker, and
the send/stop control. Enter sends; Shift+Enter inserts a line break. The
composer grows as you type. A model-and-thinking picker sits just below it,
alongside the current provider/model label. If no provider is connected,
clicking that label opens Settings.

Sending a question from the start screen creates a chat. In Fit and Strip, each
new question also starts a new chat. In Flow, the main composer instead says
“Ask a follow-up” and continues the open chat; use **New chat** when you want
to start another topic. While a new answer is being planned, placeholder cards
show that work is underway. As text arrives, the cards stream in place. You can
stop a running answer, and a failed answer or card displays an error with an
available retry action. If an error appears to be about credentials, it also
offers a shortcut to model settings.

The paperclip, drag-and-drop, and paste can attach text, code, CSV, JSON,
Markdown, PDF, and Word documents. Attachments shown in the composer go with
the next question. The **Files** panel adds documents to the currently open
chat instead, so they are read for that chat's future answers, replies, and
refreshes. The panel shows file sizes and extracted text on demand, and lets
you remove a file so the model stops receiving it. Long documents are
truncated; the Files panel reports the amount sent.

### The chat frame

On a wide screen, a vertical sidebar occupies the left side of the window. It
contains the **New chat** button, a chat search field, **Saved cards**, grouped
chat history, **Settings**, **Shortcuts**, and a provider/model badge. Chat
rows are numbered and show the question or custom chat title. Small marks can
indicate an active stream, an answer finished while you were elsewhere, a
selected card, or a link to a card in the open chat.

The sidebar search matches chat titles, questions, card titles and bodies,
private notes, and attached-file names. Without a search, chats are grouped
into Pinned, named groups, and Ungrouped sections. sections can be folded;
drag a chat onto a group to move it. Each chat's overflow menu can rename, pin or
unpin, move into a group, export as Markdown, or delete it (with confirmation).
You can also rename the current chat by clicking its title in the top bar.

At medium window widths the sidebar becomes a narrow icon rail; on small
screens it is hidden until opened as an overlay. Its open/collapsed state is
remembered on desktop. The top bar keeps the board view control and compact
buttons for Saved, Files, Notes, and Decisions. On narrow screens some button
labels collapse to icons to leave room for the board.

For chats with more than one question in Flow, the question row has previous
and next controls and a “current of total” counter. In Fit and Strip, the
question is shown in a bubble above the cards. The pin beside the bubble, or a
tap on the bubble, keeps it expanded; otherwise it can fold away to make more
room. Flow instead places each question on the board as a small question card
before the answer cards it produced.

### Three board layouts

Choose a layout from the top bar or press `v` to cycle through them.

| Layout | What it looks like | How it behaves |
| --- | --- | --- |
| **Fit** | A compact board of cards arranged in rows. | Cards share the available row width. Short answers take less room; longer answers, tables, code, and diagrams get more space. As cards arrive, the layout makes room and can add rows. On a narrow board Fit automatically behaves as a horizontal Strip. |
| **Strip** | A horizontal ribbon of tall cards, with a small card-title overview above it. | Scroll or drag the board sideways, or choose a card from the overview. The width control sets cards to 1/4, 1/3, 1/2, or Full width. **Focus** centers the current card at about half width and leaves readable portions of its neighbours visible. Selecting a different card makes it current. |
| **Flow** | A continuous horizontal canvas containing question cards and answer cards. | Follow-up cards are placed beside the card they came from, making the line of inquiry visible. Related cards form compact, expandable families; on narrow screens the family layout flattens into a scrollable strip. Card size follows the amount and type of content, and short answers can appear as squares. |

In Strip and Flow, use a trackpad, touch, or a drag on the open canvas to move
horizontally. The current card is remembered per chat, and scrolling position
is restored when you return to it. In Strip, a card can also be resized through
its width button or the width picker. Per-card widths last for the current
browser session; the board's default width and view are remembered. The
**Square short cards** setting controls Flow's compact square treatment.

### Cards, threads, and links

A card is a self-contained answer with its own heading, formatted body, and
reply composer. Markdown, tables, code blocks, math, Mermaid diagrams,
Vega-Lite charts, and small SVG drawings render in the card. Long content
scrolls inside its card instead of moving the whole page. A card being written
has a streaming treatment; stopped, failed, and out-of-date cards have distinct
status treatments. A failed card can be retried. When a decision changes, a
card selected for that decision is marked **Out of date** and gets a **Refresh**
button; it is not silently rewritten.

Each card is a self-contained answer. Its generated title labels it in the
Strip overview, related-card links, and other navigation; the card itself
prioritizes the formatted answer, status, and controls. Header actions are
easier to see on hover or keyboard focus. They include selecting the card,
saving it, copying it as Markdown, opening its private note, pinning a
decision, changing its Strip width, and inspecting the context sent to its
thread. While it is streaming, the header also offers **Stop**. If a card came
from another card, its origin is shown above it; follow that link to return to
the source.

Each card has a separate conversation thread. On a longer card, the reply box
appears when the card is hovered or focused; on a short Flow square it opens
from the reply button. A reply is displayed with its own user and assistant
messages below the answer; it does not overwrite the card. Assistant messages
can be copied or pinned as decisions. Select text in an answer or assistant
reply to reveal a small contextual toolbar:

- **Ask about this** starts a follow-up with the passage quoted. In Flow, a
  small prompt opens beside the selection.
- **Pin as decision** starts a rule using the selected text.
- **Add to note** appends the selection to that card's private note as a quote.

In Flow, the card's reply box can let the model decide whether the follow-up
belongs in the existing thread or deserves a new card. Enter uses that
decision; Ctrl+Enter forces a new card; Alt+Enter forces a reply in the same
thread. Elsewhere, a card reply stays in its thread. Follow-up cards retain a
link to their source, so the relationship remains visible.

Select multiple cards with their checkboxes (or `x` on the current card) to
show a selection bar above the main composer. **Ask** sends a question to the
selected cards' threads. **Synthesize** is available for two or more cards and
asks for a new card bringing them together. Clear the selection with the
bar's close control.

Cards can also link to one another, including cards in different chats. A link
chip opens a side peek with the related card, its chat, and its thread; choose
**Open chat** there to navigate to its source. Related chats are marked in the
sidebar while the linked card's chat is open.

### Saved cards: a separate whiteboard

Click a card's bookmark to save it; a small menu lets you choose an existing
folder, no folder, or create a folder as you save. **Saved** opens a full-board
whiteboard with filters for folders and unfiled cards. Cards are placed in
columns initially, then can be dragged anywhere. Drag a card's corner to
resize it; double-click the resize handle to fit the text again. Position and
size are retained.

The whiteboard draws a light dashed connector between cards from the same
question and a stronger connector between a card and a saved follow-up/sub-card.
A control on a saved card shows or hides its follow-up conversation. Other
controls move it to a folder, open it in its chat, or remove it from Saved
without deleting the original answer. Folder menus let you rename or delete a
folder; deleting a folder leaves its cards saved.

### Notes, decisions, and context

The **Notes** panel contains a private note for the whole chat and a list of
notes on its cards. Notes save as you type and are not included in the model's
context. The note icon on each card opens an inline editor; selected answer
text can be appended as a quote.

**Decisions** are different: they are explicit rules the model is asked to
follow. Pin one from a card, a reply, or selected text, then choose whether it
applies to this chat or all chats. The form can mark specific existing cards
out of date. Those cards show the decision and must be refreshed deliberately
to be rewritten; future answers, replies, and refreshes in scope receive the
rule. The panel lists chat-scoped and global decisions, shows which cards are
affected, and allows a decision to be edited or unpinned. Unpinning stops
future use of the rule and clears its out-of-date marks.

The card's context button explains what its thread sees, including relevant
conversation context, chat files, and applicable decisions. It is a useful
way to understand what information a reply or refresh is based on.

### Model and answer controls

The model badge below the composer opens a quick picker for connected
providers and their models. Anthropic and ChatGPT also expose thinking-level
choices beside their models. The full **Settings** dialog is opened from the
sidebar and includes provider connection/sign-in and model selection,
answer length, thinking level, an optional planning model, the maximum number
of cards per answer, generation mode, and interface preferences.

Answer length is **Auto**, **Brief**, **Medium**, or **Detailed**. The same
choice is available beside the main composer and in Settings. Thinking level
is **Auto**, **Low**, **Medium**, **High**, or **Max**; provider support varies.
Generation can be **Single call** (one request produces the answer) or
**Fan-out** (the answer is written as separate cards, which can stream in
parallel). The maximum-card setting limits how many cards an answer can make.
In fan-out mode only, an optional planning model can choose the card breakdown
while the answer model writes it. It is off until configured.

The settings dialog also includes **Square short cards**, shell-style editing
keys, and a reset action. Reset asks for confirmation before clearing chats
and decisions. The app shows a reconnecting banner if its local server
connection drops; saved chat data remains on the server while the page
reconnects.

### Keyboard and command discovery

Press `?` (or choose **Shortcuts**) for a searchable list of shortcuts. The
command palette opens with `:` or Ctrl+Shift+P and can jump to a chat or card
or run a command. Typing `/` in the main composer opens matching slash
commands; Tab completes one and Enter runs it.

Useful shortcuts include:

| Key | Action |
| --- | --- |
| `/` | Focus the main question box |
| `n` | Start a new chat |
| `v` | Cycle Fit, Strip, and Flow |
| `z` | Toggle Focus in Strip |
| `b` | Collapse, expand, or open the sidebar |
| `h` / `l` or Left / Right | Move to the previous or next card |
| `j` / `k` or Down / Up | Scroll the current card |
| `+` / `-` | Widen or narrow the current Strip card |
| `x` | Select or deselect the current card |
| `S` | Open or close Saved |
| `f` / `N` / `d` | Open Files / Notes / Decisions |
| `L` / `M` / `T` | Choose answer length / model / thinking level |
| `Escape` | Close the topmost menu, panel, or dialog |

Shortcuts apply when focus is not in a text field; the searchable help dialog
lists the full set and identifies the text-box editing shortcuts separately.

Providers: **Anthropic** (Claude), **ChatGPT** (sign in with your ChatGPT
plan, no API key), **OpenAI**, **Google Gemini**, **xAI**, **Mistral**,
**Groq**, **OpenRouter**, **Together AI**, **Hugging Face**, **OpenCode**
(Zen and Go), **DeepSeek**, **Qwen** (Alibaba Cloud Model Studio), and **a
local model** (any OpenAI-compatible server: Ollama, LM Studio, llama.cpp;
give its address, no key needed). Only the ChatGPT sign-in is OAuth: the
other services offer API keys, not a sign-in for apps like this one. Apart
from Anthropic, these were only tested against a local fake, not the real
services.

### Sign in with ChatGPT

Settings → ChatGPT → **Sign in with ChatGPT** opens OpenAI's sign-in page.
When you finish, it sends you back to `http://localhost:1455/auth/callback`,
and the app picks up the sign-in by itself. If that port is busy (Codex CLI
signing in at the same time) or the page does not load, paste the address
from the browser bar into the box Settings shows.

This is the same sign-in and backend that Codex CLI uses
(`chatgpt.com/backend-api/codex`). Requests count toward your plan's limits,
and the sign-in is meant for your own personal use. Tokens are kept like
keys, in `.keys.json`, refreshed before they expire and never sent to the
page.

### OpenCode

**OpenCode (Zen)** and **OpenCode Go** (the subscription) are two providers:
paste your OpenCode Console API key into either, from
<https://opencode.ai/zen> or <https://opencode.ai/go>. Every chat model is
called through OpenCode's OpenAI-compatible endpoint, and its model list is
read from the gateway. Free models are left out, since OpenCode serves them
only to its own app. Note: OpenCode's model list is public, so a wrong key is
only noticed on the first question.

## Run it

Needs [Node.js](https://nodejs.org) 22 or newer.

```bash
git clone <this repository>
cd parallel-chat
npm install
npm start
```

Open <http://127.0.0.1:4317>, then click the badge at the bottom of the
sidebar (or **Settings**), choose a provider and paste your API key.

`npm install` is only needed for Anthropic: it fetches the official SDK.
DeepSeek and Qwen work without any dependency.

## API keys

Pick one of these:

- **In the app** (Settings → provider → API key, or Sign in with ChatGPT).
  It is saved at once to `.keys.json` in this folder (readable only by you
  on macOS and Linux), so it survives restarts until you remove it.
- **In `.env`.** Copy `.env.example` to `.env` and fill in
  `ANTHROPIC_API_KEY`, `OPENAI_API_KEY`, `GEMINI_API_KEY`, `XAI_API_KEY`,
  `MISTRAL_API_KEY`, `GROQ_API_KEY`, `OPENROUTER_API_KEY`, `TOGETHER_API_KEY`,
  `HF_TOKEN`, `OPENCODE_API_KEY` (and `OPENCODE_GO_API_KEY` if it differs),
  `DEEPSEEK_API_KEY`, `DASHSCOPE_API_KEY`, or `LOCAL_LLM_URL` for a local
  server. (ChatGPT has no key: sign in from Settings.)

What happens to a key:

- It goes from the page to this local server only, which sends it to the
  provider you chose. It is never sent back to the page (the app shows only
  its last four characters), never written to the logs, and removed from
  error messages.
- `.env`, `.keys.json` and `.data/` (your chats) are in `.gitignore`, so they
  are never committed.

With no key the app starts anyway and tells you to add one; it never makes
up answers.

## Settings

All optional, in the environment or in `.env`:

| Variable | Default | What it does |
| --- | --- | --- |
| `PORT` | `4317` | Port to listen on |
| `HOST` | `127.0.0.1` | Address to listen on |
| `PC_MODEL` | `claude-opus-5-5` | Anthropic model used at start |
| `PC_MODE` | `fanout` | `fanout` writes the cards in parallel; `single` in one call |
| `PC_MAX_CARDS` | `6` | Cards one answer may create (1 to 10) |
| `PC_DATA_DIR` | `.data` | Where chats and settings are kept; `off` keeps everything in memory |
| `PC_CONCURRENCY` | `8` | Streams at once per provider; the rest wait their turn (0: no limit) |
| `PC_RETRIES` | `2` | Retries of a request that failed with the service's trouble (5xx, overload, 429 with Retry-After) |
| `PC_COALESCE_MS` | `40` | Streamed text is merged into one event per this many ms (0: one event per piece) |
| `DASHSCOPE_REGION` | `intl` | Qwen region: `intl`, `us`, `cn` or `hk` |

The server has no login. Keep it on `127.0.0.1` (the default); do not expose
it on a network you do not trust.

## Keyboard

Press `?` in the app for every shortcut. A few: `/` to write, `v` to switch
view, `z` for Focus, arrow keys to move between cards, `+` / `-` to resize the
current card.

## Develop

```bash
npm test
```

The tests use a scripted stand-in model (`test/support/mock.mjs`), so they
need no key and no network. `protocol.md` describes the HTTP API, the event
stream and the data model. There is no build step: the server is plain
Node.js modules and the page is plain HTML, CSS and JavaScript in `public/`.

## Licence

[MIT](LICENSE)
