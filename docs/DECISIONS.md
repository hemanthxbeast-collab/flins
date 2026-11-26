# Decisions log

Short records of choices made while building. Newest first.

## Dashboard redesign (2026-11-26)
- **Glass on the chrome, not the content.** Blurring every card would cost GPU time on a
  page with up to 100 cards, on a laptop whose GPU also runs speech recognition and the
  local model, and makes long text harder to read. Apple's own pattern is the same.
- **CSS included, not served.** The styles are Jinja includes inside `<style>`, so the
  content security policy keeps `style-src 'unsafe-inline'` with no `'self'`, and the
  package needs no static file route.
- **System fonts.** Web fonts would need the policy loosened; SF Pro and Segoe UI Variable
  are the platform faces and look right on each.
- **Reduce transparency is honoured.** This PC reports it (Windows Transparency effects is
  off), which is why the glass first looked flat in testing. The fallback keeps the
  wallpaper and uses a solid material rather than dropping to plain grey.
- **The status pill moved into the page** (floated beside the title): inside the sticky bar
  it wrapped to a second line and covered content when scrolling.
- **Home stat labels no longer repeat the number** ("2" over "tasks today"); the test now
  reads the numbers from the stat values.

## Phase 9: polish (2026-11-13)
- **`/` stays the Inbox.** Home is a new page and first in the menu, so bookmarks and the
  existing tests keep working.
- **Read-only, with one exception.** Releasing a hold only restores what the policy already
  allowed, so it gets a button. Topic limits, modes and feature switches are shown but
  changed in the config files or the CLI, as before.
- **The Activity page is safe to leave open** because audit rows have never held message
  text, titles or names (a rule since M0, tested phase by phase). The page adds no new data.
- **The mode table shows the actual holding reply text.** It is the one thing other people
  see, so it is the thing worth being able to check at a glance.

## Phase 8: Hermes (2026-11-13)
- **Offer, don't auto-file.** A request is written only after the owner says yes to the
  exact words, and only the owner's own utterance goes in: never the model's reply, and
  never in a turn where a tool produced outside content.
- **Honest wording.** Skills can only react to incoming messages or the summary command, so
  many "can't do" requests can't become skills. FLINS says "pass this to Hermes", and the
  docs say Hermes may not be able to build it.
- **Risk comes from the manifest.** Hermes writes the description and the summary; neither is
  an input to the analysis. The two HIGH rules are the two ways a skill could cause harm
  the owner doesn't see first: sending unreviewed, and reading private data while able to
  reach a network host.
- **Acknowledgement is server-side.** A tick box that only the page checks would be
  decoration; `Reviewer.approve` refuses without it.
- **The existing sample skill is high risk** (it asks for AUTO_SAFE). Its test now ticks the
  box: that is the intended new behaviour, not a regression.
- **Not done:** static analysis of the handler code itself (what it does with what it
  reads). The diff is shown for the owner to read; the analysis is about permissions.

## Phase 7: proactive (2026-11-13)
- **Off by default.** The stated risk is spam, and an assistant that starts talking unasked
  is a change of character. One line switches it on.
- **Deterministic text.** A briefing is a list of the owner's own tasks and some counts.
  A model would add tone and risk (invented items) for no information. It also means the
  feature works with no AI provider at all.
- **Counts only for messages.** The evening summary says how many messages were handled,
  never what they said: contact text stays out of anything FLINS volunteers.
- **Log before deliver.** At-most-once was chosen over at-least-once: a missed briefing is a
  small loss, a briefing repeated every second (the ticker's period) is not.
- **Paused does not use up the briefing.** If you say "resume" within 3 hours it still
  comes; later it is skipped as stale.
- **Reminders are not capped.** A reminder is something the owner asked for at a set time;
  the cap is for what FLINS decides to say by itself.
- **Heads-up rule.** Only when the task was created at least twice the lead time before it
  is due, so "remind me in 20 minutes" doesn't produce an instant "coming up soon".
- **Speak only in normal or working mode.** Away means nobody is there to hear; focus (and
  modes built on it, like dnd) means don't. Text still arrives.
- **Open:** deadline nudges for plan steps as a group, and a weekly review, would fit here
  later.

## Phase 6b: your own modes, hold, topics (2026-11-13)
- **New modes are profiles, not new states.** The architecture said "more modes (DND, SLEEP,
  TRAVEL, custom)". Adding states would touch the transition table, the database CHECK, the
  expiry and restart rules, all covered by invariants 3 and 4. A profile on top of WORKING /
  FOCUS / AWAY gives the same behaviour to the user with none of that risk, and makes
  "custom" free.
- **"HOLD" read as a per-contact pause.** The architecture names it without defining it.
  Chosen meaning: stop all replies to one person for a while. The other reading (a new
  level between NOTIFY and DRAFT) would add a rung to the autonomy ladder for little gain.
  A hold is a NOTIFY ceiling, so it can only lower.
- **An emergency from a held contact gets no automatic acknowledgement** but does interrupt
  the owner. "Send them nothing" is what the owner asked for; the alert is what keeps it safe.
- **Hold and release need no confirmation; removing a topic limit is CLI-only.** Putting on
  a hold only removes replies. Releasing restores what the policy already allowed. Topic
  limits are standing configuration, so loosening them is not a voice command.
- **Plain "hold X" is a command only if X is a contact.** "Hold the door" stays ordinary
  text; "hold X's messages" with no such contact says so.
- **The example modes are not added to the user's policy automatically.** Their holding
  replies go to real people; the owner should read and edit the wording first.
- **`flins eval` against a policy without these modes** skips those cases and says how many,
  rather than failing. The CI gate uses the example policy and runs all 225.
- **Seen in the live run, not changed:** the debrief lists an empty-text row per message in
  my test harness because it called the pipeline twice; the product path processes each
  burst once.

## Phase 6a: your chats (2026-11-12)
- **Split phase 6.** 6a adds a read-only view and a reply path that already existed. 6b
  (modes, topic permissions, hold) changes how incoming messages are decided, so its eval
  cases come first and it ships separately.
- **Fixed phrases, not a model tool.** "What did X say" is matched by code and answered from
  SQL. Giving the conversation model a "read chat" tool would put contact text next to the
  note and online tools; a command keeps it out of that context entirely.
- **A placeholder in the history instead of the text.** Cost: FLINS can't discuss a chat it
  just read out. "What does he want / mean" is therefore answered by re-summarising the
  chat, not by the conversation model (which, seen live, otherwise made an answer up). The
  placeholder itself says the assistant was not shown the messages, because small models
  skip prompt rules.
- **The summary is shown, never stored or acted on.** A fooled summary model can at worst
  show the owner a wrong sentence. Its output can't open a confirmation, and the money /
  code warning is decided by a regular expression on the messages, not by the model.
- **Replies reuse `_send_flow`.** One confirm-then-Outbox path for "tell Rahul ...", the
  intent model's `send` and "reply to him": the Outbox checks (paused, expired, dry run,
  limits, the contact wrote first) apply unchanged.
- **Names with no connector.** "reply to Rahul I'll call at 8": the name is the longest
  leading run of words that is exactly a contact's name, else the first word. A test caught
  the first version dropping part of the message.
- **Live check used made-up chats**, not a copy of the real database: a summary may go to a
  cloud fallback, and real messages have no place in a test run.
- **Accepted:** the read-out goes to whatever channel asked, including your self-chat (it is
  your own data on your own account). Group chats are excluded for now.

## 0.17.1: voice fixes (2026-11-12)
- **Start Ollama rather than warn.** The silent fallback to the cloud was the worst outcome:
  slower, and conversation text left the PC without the user noticing. Starting the server
  is what the user would do by hand. It is left running when FLINS stops.
- **A leading "yes" confirms unless the rest changes the request.** Cautious side: any of
  but / change / instead / wait / not / actually / later after the yes means no action, and
  the question lapses. A leading "no" always cancels.
- **Keyword gate on two model-chosen read-outs** (`pending`, `summary`). They are harmless
  but wrong answers ("Nothing is waiting for approval" to a question about notes) make voice
  feel broken. The gate only ever turns a command into ordinary conversation.
- **Name repair is limited to the start of a hotkey utterance.** "friends" is a normal word;
  it becomes FLINS only after a greeting and before a comma, full stop or the end.
- **Still open: accent.** "milk" was heard as "mail" and "chat" as "chart" by the large-v3-turbo
  model. Options: `voice.vocabulary`, the full `large-v3` model (3 GB download, about twice
  as slow), or a noise-suppression step before recognition.
- **Still open: one person's chat.** "Summarise <name>'s chat" has no tool yet; it belongs to
  phase 6 (WhatsApp autonomy), with the same care as everything that reads messages.

## Phase 5: conversational voice (2026-11-12)
- **Follow-up only after a question by default.** Listening after every answer feels most
  natural but opens the microphone to whatever is said in the room next. `question` mode
  covers the case that hurt (a second key press just to say "yes"); `always` is a setting.
- **Barge-in by hotkey, not by voice.** Stopping FLINS by speaking over it needs echo
  cancellation, or it interrupts itself from the speakers. The microphone stays ignored while
  it talks; the hotkey is reliable.
- **SAPI directly instead of pyttsx3.** Tried first: pyttsx3's `stop()` does cut speech, but
  the next one or two sentences are then silently dropped (measured). Driving `SAPI.SpVoice`
  with async speak + purge stops in 0.4 to 0.7 s and speaks normally afterwards. `comtypes`
  is already installed as pyttsx3's own dependency on Windows, so nothing new was added; if
  it can't be loaded, FLINS falls back to pyttsx3 without mid-sentence stop.
- **Two-model wake word.** Whisper `tiny` is cheap enough to run on every burst but mishears
  ordinary words as "FLINS". Requiring the main model to agree costs 0.3 s on the GPU only
  when the small model fired, and gives a better transcript of an inline command.
- **The parked speech crash was not in FLINS.** The `av.open(... metadata_errors)` error came
  from decoding an audio *file* in a test script. FLINS passes microphone samples directly
  and never uses that path; GPU recognition worked as built in 0.13.0.
- **`max` on a CPU downgrades to `small`** unless `stt_model` is set explicitly: a large model
  on the CPU takes many seconds per sentence, which looks like a hang.
- **Open:** streaming the answer sentence by sentence (speak while the model still writes)
  would cut the wait on long answers; needs streaming in the LLM gateway. The slow part of a
  voice turn is now the language model, not speech recognition.

## Phase 4b: online tools (2026-11-12)
- **Off by default.** These are the first tools whose input leaves the PC, so switching them on
  is the user's decision, like approving folders for the file tools.
- **Weather, Wikipedia, GitHub; no general search.** The three chosen need no account. Every
  usable web search service needs a key and a choice of provider, which is the user's to make.
  The fetcher and the outside-content rule are what a search tool would plug into.
- **No confirmation per lookup, a strict input check instead.** Asking yes / no before every
  weather question would make the tools useless by voice. Instead: off until enabled, input
  checked by code (short, no personal details, fixed forms), and an audit row per use.
- **Hosts are fixed in code, not config.** A config-driven allow list is one typo or one
  injected edit away from an open proxy. Adding a host is a code change with a test.
- **Wikipedia's contact is the user's to give.** Wikimedia rejects clients with no URL or email
  in the User-Agent (seen live: 403). FLINS never sends the user's details on its own, and a
  made-up contact would be dishonest, so the tool is absent until `wikipedia_contact` is set.
  Weather and GitHub get a generic User-Agent with no contact.
- **Cross-turn leak is accepted and noted.** The taint rule is per turn. Text from a file read
  in one turn is in the conversation history, so a later turn's lookup could in principle
  include a few words of it. The input check (100 characters, no numbers / addresses /
  secrets) bounds this, and online tools are opt-in. A stricter "no online tools in a session
  that read a file" rule is possible if wanted.
- **Model answers from GitHub / Wikipedia text are still the model's words.** The result is
  labelled as data and the prompt says to name the source; FLINS does not verify the summary.
- **Pydantic models for every response** (the process-boundary rule): unknown fields ignored,
  a wrong shape becomes "couldn't read the answer", never a crash.

## Phase 4a: tools (2026-11-11)
- **The model asks, code runs.** `tool` / `tool_input` are two more fields in the chat JSON.
  This keeps one model call for ordinary turns (a separate "which tool?" call would have added
  one to every turn) and keeps the decision in code: unknown, disallowed, over-limit and
  write requests are all handled before anything executes.
- **One string in, text out.** Small local models fill a single string far more reliably than
  a nested argument object, and strict JSON schemas stay simple.
- **Built-in tools run in-process.** They are small reviewed code in this repo with no
  subprocess, network or write access (except the append-only notes file). The skill sandbox
  stays the path for third-party and generated code (phase 8).
- **Split into 4a / 4b.** Weather, web search and GitHub need a provider, network access and
  sometimes a key: those are the user's choices, and they add a way for text to leave the PC.
- **Taint rule.** After a tool returns outside content (a file), no further tool call and no
  memory suggestion in that turn. With only local tools there is no exfiltration path today;
  the rule is in place before online tools exist, when it starts to matter.
- **A real lookup may be reported.** After a tool ran, the model's `claims_action: true` no
  longer replaces the reply (it did do something); the wording check for sent / set / saved
  claims still applies.
- **File contents go to the answering model.** Stated in the README and the config comment;
  folders are opt-in. A "local model only" switch for file tools is a possible later addition.
- **Not tested here:** the symlink-escape test skips on this machine (creating links needs
  admin on Windows). The check itself is the same resolve-then-compare used for `..`.
- **Found while testing live:** with Ollama stopped, every model call waits ~4.5 s for the
  local attempt before falling back, and a tool turn has two calls. Worth a short "local is
  down" memory in the gateway; not changed in this phase.

## Phase 3b: planning (2026-11-11)
- **A plan step is a task.** `tasks.plan_id` + `step_no` instead of a separate steps table:
  reminders, "done with …", the list, the CLI and the dashboard work on steps unchanged.
- **Propose, then yes.** The planner's output is only a proposal held for 60 s; a plan row is
  written when you say yes. No, silence, a model failure or an empty answer write nothing.
- **Planning is a command, not conversation.** "make a plan …" is matched by a fixed pattern
  and then calls the planner; the conversation model still cannot create anything. The pattern
  is deliberately narrow ("plans change", "I plan nothing" stay conversation).
- **No tool steps yet.** The spec's "approval gates before a step that acts" needs steps that
  can act, which arrive with tools in phase 4. Building gates for nothing would be untestable,
  so the cautious choice is: today every step is manual, and that is stated to the user.
- **No invented times.** The planner is told not to add dates, and steps are stored without
  one. You attach times with the reminder commands.
- **Questions that match no plan fall through.** "what's my plan for today?" or "what's next"
  with no plan in progress go to the conversation model (which sees the task list) instead of
  answering "no such plan".
- **Planner effort is medium**, so a local model answers directly instead of thinking for up
  to a minute. Live check on 2026-11-11 (cloud fallback, Ollama was not running): a sensible
  5-step plan in ~6 s, and a question back for "my thing".

## Phase 3a: tasks and reminders (2026-11-11)
- **Commands, not model output, create tasks.** Same rule as memory: the conversation model
  cannot act, so a reminder exists only if a fixed phrase matched and a row was written. The
  model sees the list (`<tasks>`) and can point you to the phrase.
- **A reminder is a task with a time.** One table; `remind_at` is cleared once delivered, so a
  reminder can't fire twice, and the task stays open until you say it's done.
- **No guessed times.** No clear time → FLINS asks. A bare hour ("at 7") means the next time the
  clock shows it; for a repeating reminder it means the morning. The reply always states the
  exact time, so a wrong reading is visible at once.
- **Reminders are notes to you only**: delivered through the self-chat note path and voice,
  never through the Outbox to a contact (invariants 2 and 8 untouched). A test scans the task
  modules for any send path.
- **Stopped means quiet.** While PAUSED nothing is delivered; reminders are held and marked late
  on resume. Focus mode: written, not spoken, unless high priority. (Cautious reading of "stop".)
- **Self-chat:** "remind me …" always counts; "remember to …" / "add a task …" count only when
  you're addressing FLINS, because that chat is also your own notes.
- **Missed repeats don't pile up:** after the PC was off, a repeating reminder fires once and
  moves to its next future time.
- **Phase 3b (planning) is separate**: multi-step plans need the tool layer's shape (phase 4)
  to be worth designing; nothing here blocks it.

## Phase L: local models, measured (2026-11-11)
Laptop: i7-14650HX, 16 GB RAM, RTX 4060 Laptop 8 GB. Ollama 0.40.16.
- **Why the first test failed:** thinking models think by default. Through the
  OpenAI-compatible endpoint the 4B model spent 25–40 s thinking per answer and sometimes used
  the whole budget (empty answer). `think: false` there was ignored; `reasoning_effort: none`
  worked; the native API's `think: false` works and also allows a bigger context window.
- **Native API for local models** (`/api/chat`): `format` = the JSON schema, `think` per call,
  `num_ctx` 12288 (same for every call, because Ollama reloads a model when it changes),
  `keep_alive` 30 minutes. A model without a thinking mode is retried without the switch.
- **The 9B model is not used.** With thinking it needed 152 s for a puzzle the 4B model solved
  in 34 s; without thinking it was wrong. So `reason` = the same `qwen3.5:4b` with thinking
  on: no model switch, right on the puzzles tried. `qwen3.5:9b` (6.6 GB) can be deleted with
  `ollama rm qwen3.5:9b`.
- **Honest limits of a 4B model:** it is good at simple questions (24/24) and follows FLINS's
  JSON format, but it is weaker than the cloud 120B model at longer conversations (it once
  answered a stated preference by repeating an earlier topic) and at command understanding.
  That is why the yes/no guard was added, and why anything that sends or changes a mode
  still asks for confirmation.
- **Speed:** ~2.3 s per turn locally (two calls: understand, then answer) against ~1.2 s on
  Groq when Groq is quick and 3–12 s when it isn't. Local is steadier, free and private, not
  faster. Alternating two prompts on one model also defeats Ollama's prompt cache; a single
  combined call is the obvious next speed-up.
- **WhatsApp jobs stay on the cloud provider.** Not evaluated locally yet
  (`flins eval --live --provider ollama`).
- **Your config** (`config/flins.yaml`, git-ignored) was created from the example with
  intent / chat / summary / reason / code on Ollama first and Groq as fallback, and
  `voice_big_models: true`.
- Still open: a male Piper voice (needs a ~60 MB voice download), `flins local setup`,
  merging intent + chat into one call, the local safety eval.

## Phase L groundwork: local models (2026-11-11)
Plan: `docs/JARVIS_ARCHITECTURE.md` §6.
- **Unloading is explicit, not left to Ollama's defaults.** `LocalBackend` asks Ollama what is
  loaded and unloads the others (`keep_alive: 0`) before each call to a different model. It
  never raises: if Ollama can't be asked, the real request reports the problem.
- **`code` is checked before `reason`**, by whole-word cues ("java" doesn't match
  "javascript", "api" doesn't match "capital") or a code fence.
- **Voice stays on the fast model unless `voice_big_models` is on.** Switching models costs
  seconds; with cloud models that wait isn't worth it, with local ones it may be.
- **WhatsApp jobs are not moved to local models here.** That needs a 0-unsafe live eval on the
  local model first.
- **First real test (qwen3.5:4b on Ollama 0.31.2): not usable yet.** The model loads fully into
  video memory (3.1 GB), but each call took ~32 s and returned an empty answer: it spends the
  whole token budget on "thinking" and never writes the JSON. Next step: turn thinking off for
  the everyday model (Ollama's `think` / reasoning setting), read the answer from the right
  field, and retest after updating Ollama. Until then keep `chat` on the cloud provider.
- **Still open (not done in this change):** testing with real models (JSON reliability,
  speed, whether "thinking" output needs switching off for the small model), a spoken "one
  moment" before a model switch, `flins local setup`, a male Piper voice as the default
  suggestion, and updating Ollama (0.31.2 installed; 0.40.16 offered).

## JARVIS phase 2: memory (2026-11-11)
Plan: `docs/milestones/J2.md`.
- **Writes are explicit or confirmed, never silent.** The model can only fill a `remember`
  field; the core turns it into a yes/no question using the router's existing confirmation, and
  saves the exact text shown. This is the cautious reading of "learn preferences" + "don't
  blindly save every conversation".
- **Memory commands are regexes, not AI.** They run before the router's free-form step, so they
  work offline and can't be misread into something else. Trade-off: unusual phrasings ("could
  you hold on to the fact that…") fall through to conversation, where the model proposes it.
- **"Remember to …" is a reminder, not a memory.** FLINS says reminders don't exist yet instead
  of storing a to-do as a fact (phase 3).
- **An open question beats a memory command** ("What should I tell Rahul?" → "remember to bring
  the charger" is the message), but a pending yes/no doesn't block them.
- **Self-chat:** memory commands follow the same rule as conversation: only when addressed or
  while the conversation is open, so a note like "remember milk" isn't stored.
- **Secrets are refused by pattern** (password, OTP, CVV, PIN but not "pin code", API key,
  12–19 digit numbers). The database isn't a vault; this errs toward refusing.
- **Sensitive = health / legal / money** (the same patterns as the WhatsApp hard rule). Such
  memories are never in the always-included set; they reach the model only on a keyword match.
- **Retrieval is keyword scoring** (rarer shared words score higher) plus up to 6 standing
  high-importance preferences. No embeddings yet: one less dependency and nothing extra sent
  anywhere; the `embed` role is reserved.
- **Memories stay in the owner zone.** The WhatsApp pipeline never reads them (tested by a code
  scan). Whether contacts' replies may use any is a phase-6 decision.
- **Forgetting is a hard delete**, audited by id without content. The audit log never holds
  memory text.
- **Found by the live test (Groq):** (1) the model answered a stated preference with "I'll
  remember that", and the action-claim guard replaced the whole reply with "can't do that",
  losing the suggestion; now the suggestion question replaces the reply. (2) A forgotten fact
  was still visible in recent turns; the forget reply now says so. (3) Some chat calls took
  3–12 s with no error or fallback: Groq-side latency (likely free-tier rate limiting), not
  FLINS.
- Not done here: voice-friendly shortening of long memory lists, correcting a memory by voice
  in one step (use "forget that" + "remember that …", or the dashboard), automatic episodic
  memories from conversation summaries.

## JARVIS phase 1: assistant core (2026-11-11)
Plan and target architecture: `docs/JARVIS_ARCHITECTURE.md`.
- **The core wraps the router; it doesn't replace it.** `CommandRouter` keeps all command
  behaviour (and its tests). A `conversational` flag makes it return "not a command" instead of
  the help text, so the core can talk. Without the flag it behaves exactly as before.
- **Two model calls per spoken sentence** (intent on the small model, then chat): ~1.1–1.4 s on
  Groq in a live test. Merging them into one call would be faster but would tie command
  understanding to the chat prompt; left for the voice phase.
- **The conversation model gets no tools, and may not claim actions.** Checked twice: the model
  reports `claims_action`, and a regex catches "I've set / I'll remember / Done." even if it
  doesn't. A flagged reply is replaced, never shown or stored. An honest "I can't do that yet"
  (kind `cannot`) is kept.
- **Self-chat default is `addressed`.** The spec wants natural conversation everywhere, but the
  "Message yourself" chat is also a notes app; answering every note would be noisy and would
  store notes as conversation. Addressing FLINS by name opens a 3-minute window. Command replies
  don't open it. (Unaddressed notes still pass through the intent model, as they did since M6.)
- **Processes without `flins run` can't send.** `flins ask`, `flins chat` and the standalone
  dashboard build the core with `can_send=False` and no approvals: nothing may sit in the outbox
  and go out hours later.
- **All about_me facts are available to the conversation**, whatever their `share_with` (that
  field is about other people; here you are the one asking). They go to the `chat` provider;
  `assistant.use_about_me: false` turns that off, and a local model can be the `chat` role.
- **One conversation across channels**, split into sessions by a 30-minute quiet gap. A new
  session starts with the previous summary, not the old turns. Turns are pruned after
  `keep_days` (30) and `flins chat --clear` deletes everything.
- **Contact messages never enter the conversation context** in this phase. "What did Rahul
  say?" needs a read-only, neutralised view of WhatsApp data and is planned for phase 6.
- **Role routing is deliberately simple:** `reason` for messages over 280 characters or with a
  planning cue word; both configurable. Voice always uses `chat`.
- Known debt, unchanged here: `prompts/intent_v1.md` still names the user in its text.
- **Live check (Groq, on a database copy):** follow-ups resolved, a self-chat note was ignored,
  reminder and weather requests were declined honestly, a focus request asked for confirmation,
  a planning request used the reasoning route (4.9 s).

## 0.9.1: triage, times, Piper, pairing (2026-11-08)
- **Health/legal is a hard rule now, not only an AI judgement.** Live testing showed Groq
  missing "results came back, call when you can". Invariant 7 says such messages are NOTIFY
  only, so a deterministic list of specific phrases does it (bare "report" or "scan" are too
  common and left out). "Hospital", "ambulance" and "ICU" stay with the emergency rule, which
  alerts you and sends the urgent acknowledgement; flagging them as medical would have blocked
  that (the eval caught it).
- **Piper** comes from the voice extra (`piper-tts` 1.8, on the stack list). Voice models aren't
  bundled: `flins voice download` fetches one from Piper's official collection when you ask.
  Not tried with a real voice model during development, only with a fake synthesiser.
- **QR on the dashboard without a new dependency:** `qrcode-terminal` already contains a QR
  encoder. The sidecar writes the grid of squares to `data/pairing.json`; the dashboard draws
  inline SVG from it after checking its shape. Starting pairing needs the page token, like every
  other dashboard action.

## M9: earned autonomy, tone, backups, autostart, wake word (2026-11-08)
- **What counts toward earning auto replies:** only FLINS's AI drafts (not templates or skill
  replies). "Sent" = approved or edited; the 10% limit counts edits **and rejections** against
  all drafts you decided on (SPEC said only edits; rejections are a stronger "no", so the
  cautious reading counts them). Opt-in is per contact and never automatic.
- **Decisions keep their level.** An AUTO decision for a contact who hasn't earned it still shows
  AUTO in the trace, with a note "held for your approval: …", and goes to approval as before.
  Not lowering the level keeps the eval and existing traces unchanged.
- **No red-flag check, no unreviewed send.** If `drafting.redflag_check` is off or no AI is
  configured, earned contacts still get drafts for approval.
- **Inner tier stays at holding replies** (its ceiling in policy). A contact needs a tier
  whose ceiling allows AUTO (trusted by default) for earned replies; the CLI and dashboard say so.
- **Backups use `cryptography`** (you approved the dependency): AES-256-GCM, scrypt key from a
  passphrase, header authenticated, restore only into a new folder with an integrity check and
  zip-path checks. Chosen over Windows DPAPI so a backup survives a broken Windows install.
- **Wake word without openwakeword:** it needs `tflite-runtime`, which has no build for
  Python 3.12+, and has no "FLINS" model. A loudness-gated listener plus local Whisper `tiny`
  checks bursts for "FLINS" and sound-alikes. Tested with the Windows test voice and `small`:
  "FLINS, status" and "Hey FLINS, what did I miss?" were heard right. A false wake ("Flints are
  rocks") only produces "Sorry, I didn't get that"; anything that acts still asks for "yes".
- **Autostart** creates a logon task as you (`/RL LIMITED`, 30 s delay, minimised window). If
  Windows refuses, a `FLINS.cmd` in your Startup folder does the same.

## M8: Hermes and skill review (2026-11-08)
- **The dashboard token doesn't stop local programs.** Any program that can reach
  127.0.0.1:8765 can read the page, take the token and approve drafts or skills. WSL interop
  (`flins.exe` through `/mnt/c`) and the mounted `C:` drive (`.env`, `data/`) are the same kind
  of hole. So Hermes runs in WSL with drives off, interop off, default NAT networking (no
  route to Windows' 127.0.0.1) and only `skills/_incoming` mounted. `flins doctor` warns about
  `networkingMode=mirrored`. This is the cautious reading of invariant 9; SPEC §10 only said
  "in WSL2".
- **So the MCP server runs inside WSL** (a copy of the repo), over stdio, not as a Windows
  network service on `skilldev_port`. It never opens `data/` or your config, and its safety
  eval uses `config/policy.example.yaml`. The port setting stays unused for now.
- **Submissions are files** (`_incoming/_submissions/<name>.json`), not database rows: the
  WSL side has no database. They're Hermes' claims. The dashboard shows the summary marked as
  unchecked and re-runs validation, fixtures and (on approve) the eval with **your** policy.
- **Approval is tied to a hash.** The review page carries the hash of the files you saw.
  Approve refuses if the folder changed since (Hermes can edit the shared folder directly),
  re-checks after the eval, and checks the installed copy matches. Any edit through the tools
  withdraws a submission.
- **Requests** go to `_incoming/_requests/` (so the one shared folder is enough), not
  `skills/_requests/` as in SPEC §10.
- **The `mcp` SDK is 2.x** (`MCPServer`, formerly FastMCP). Refusals are raised as `ToolError`
  so Hermes sees the reason.
- Web search wasn't available while writing `docs/HERMES.md`, so Hermes-specific key names are
  marked as "check your Hermes version's MCP docs"; the command line given is what matters.

## M7: skills (2026-11-08)
- **Where skill replies are allowed (found by the eval gate).** With `holding_reply` first
  allowed to stand in for any draft, the eval found 16 cases above their allowed level. The skill
  ran when the AI was down (the message fell back to "unknown"), and its fixed reply went around
  the drafter's low-confidence and red-flag checks. The more cautious rules now are:
  - Skills run only on messages the AI actually classified.
  - A skill's reply can only stand in for a **fixed template** (AUTO_SAFE).
  - Drafts and AUTO replies are always written by the AI drafter with every check; there,
    skills contribute **facts** (`free_at`, `faq_answer`) that the drafter and the guard may use.

  Result: 0 unsafe with every starter skill on.
- **Imports: an allowlist, not a ban list.** SPEC §9.4 lists banned imports. The validator
  instead allows ~30 harmless standard modules (json, re, datetime, …) and the skill's own
  files. It also bans `eval/exec/open/__import__/getattr` and any `__dunder__` attribute.
  Network access is only `ctx.http.get` to listed hosts (https only), never a library.
- **Two walls at run time.** The core checks every `ctx` call and validates the output, so the
  child process isn't trusted. The child also has a Python audit hook (sockets, subprocesses,
  ctypes, sqlite, writes outside the run folder, reads outside the skill and Python's own files)
  and no site-packages. This isn't an OS sandbox: a Windows Job Object / WSL container comes
  later (SPEC §9.3). A run costs ~0.17 s.
- **Fixture tests instead of `tests/test_skill.py`.** Running a skill's own pytest file would
  execute unreviewed code outside the sandbox. `fixtures/*.json` (input, fake ctx data,
  expected reply/facts/denials) run through the real sandbox, and every reply must also pass
  the output guard.
- **`skills/skills.lock` is yours and git-ignored**, like policy.yaml. The starter skills ship
  without approval, so nothing new runs until you enable it. Enabling needs a person at an
  interactive terminal (typing the skill's name); the dashboard approval page comes in M8.
- **Not available yet:** `llm:complete` (AI calls from skills: refused at validation) and
  prompt-only skills. Calendar: one-off events from an `.ics` export; repeating events
  (RRULE) are skipped for now, and Google/Outlook sign-in comes later.
- **Time inside skills is local text** ("2026-11-08 14:00"). Time zones need the `tzdata`
  package, which skills can't load without site-packages.

## Voice: better with Indian English (2026-11-09)
From the first real session ("hier schon da", "10 roul", "tell, I should have…"):
- **Language fixed to English by default** (`voice.language: en`). Auto-detection on short clips
  picked German. Setting it also skips the detection pass, which made `small` *faster*
  (2 s -> 1.15 s on this laptop).
- **Accuracy presets** (`voice.accuracy`): fast = base / greedy; **balanced (default)** = small
  with beam search 5; best = medium. `stt_model` still overrides.
- **Contact names as hints.** Whisper gets the names of your close contacts and recent chats as a
  spelling prompt, and the intent model gets the same **first names (never numbers)** so it can
  map "roul" to Rahul. That's a small privacy change: those names now go to the AI provider with
  free-form voice/self-chat commands.
- **Sound-alike and phone-number matching** in contact lookup ("roul"/"raul" -> Rahul,
  "9666666666" -> the contact with that number).
- When FLINS doesn't understand, it says what it heard ("I heard '…'. Sorry…").
- **Follow-up questions are remembered** per source (voice / self-chat) for 60 s: the next
  words answer the question FLINS just asked. A clear fixed-phrase command ("stop", "status")
  still takes priority, and "no / never mind / forget it" cancels. Found in the second voice
  session: "What should I tell Radhika K?" -> "I'll call him back at 8" was treated as a new,
  unrecognised command.
- **Wrong guesses are caught by the read-back:** replaying the session with Groq, a misheard
  "Send each other a message…" was guessed as Meera, and "10 roul" as Arjun. Neither would be
  sent without your "yes", because the read-back names the contact.
- Measured with Windows' (American) test voice: balanced got 5/5 test commands exactly, including
  Rahul / Radhika / Meera, at ~1.15 s each; fast mangled two of the names. Real Indian-English
  accuracy can only be judged with your voice.

## M6: voice and natural-language commands (2026-11-09)
- **Voice is an optional install** (`uv sync --extra voice`): sounddevice, numpy, faster-whisper,
  pyttsx3, pynput. Not on the original stack list: `pyttsx3` (Windows voices, offline, nothing to
  download) instead of Piper for now, and `pynput` for the global hotkey. No `silero-vad` /
  PyTorch: faster-whisper's built-in VAD plus a simple loudness check is enough for push-to-talk.
- **Measured on this laptop (CPU, int8):** `small` ~2 s per command, `base` ~0.7 s with the same
  accuracy on test commands. Default is **`base`**, silence wait **0.9 s**, so speech end to answer
  is about 1.6 s plus the AI for free-form commands (~0.5 s on Groq): under the 2.5 s target.
  `small` stays available for better Hinglish.
- **CPU by default.** The laptop's NVIDIA GPU failed with "cublas64_12.dll not found" (CUDA
  libraries not installed). `stt_device: cuda` is an option; a CUDA failure falls back to CPU.
- **Tier B (free-form) only for voice and self-chat**, never the CLI, and only when no fixed
  phrase matches. It uses the triage providers unless an `intent` route is configured.
- **Everything Tier B would *do* is read back and waits for "yes"** (60 s): sending a message,
  changing or extending a mode, resume, approving or editing a draft. Exceptions: `stop`
  (always safe), and read-only answers (status, pending, summary). Rejecting a draft is also
  immediate, because it only prevents a send.
- **Messages you dictate are worded by FLINS:** "Hemanth asked me to tell you: …" plus the
  signature. They go through the outbox like approved drafts, so only to people who wrote within
  24 h (for now).
- **Found by the real-model checks:** Groq kept "call *her*" in a message *to* her, and passed
  "a couple of hours" through unparsed. The intent prompt now addresses messages to the recipient
  and normalises times. Whisper heard "Radhika" as "Radhi Ga"/"Radhiga", so contact matching
  ignores spaces and allows small misspellings, and fixed commands accept "approved number seven".

## M5: automatic holding replies, self-chat, summary (2026-11-09)
- **Only holding replies go out by themselves** (AUTO_SAFE: your third-person templates). Replies
  the AI writes still need your approval; per-contact unlock is M9. `auto_replies: off` turns
  automatic sending off without touching anything else.
- **Extra checks for automatic replies, right before sending:** the busy mode is still on and
  hasn't ended, **you haven't replied to that person yourself** since, at most one holding reply
  per chat per session (a session runs from leaving NORMAL, across stop/resume), the per-contact
  hourly cap, plus everything approved sends already check. Random 20–90 s delay first.
- **Leaving the mode cancels queued holding replies**; `stop` cancels everything except notes to you.
- **Self-chat notes** (command answers, approval prompts, urgent alerts, expiry warning, summary)
  start with "🤖". FLINS ignores self-chat messages with that prefix or that the outbox sent, so
  a note like "🤖 Back to normal" can never be read as a command. Notes skip the contact checks
  (it's you) and are delivered even while paused. Dry run still blocks them. `self_chat_notes:
  false` turns them off.
- **Summary** lists one line per message, urgent first: who, what they said (50 chars), and
  what happened (sent a holding reply / sent your approved reply / draft #n waiting / told you /
  ignored, plus "looked like a scam"). At most 10 lines in WhatsApp; the dashboard has the rest.
- **Debounce left at 25 s quiet / 90 s max.** No real-use data yet to tune it; it's a policy
  setting (`limits.debounce_*`).

## Replies that answer the message (2026-11-09)
- **Draft prompt v2** answers what the person said (questions, wishes, small talk, plans) and
  mentions availability only when it matters. v1 stays on disk; prompts now load by job name and
  the newest version wins (`draft` -> `draft_v2.md`).
- **`config/about_me.yaml`** is the only source of facts about the user, each with `share_with`
  (everyone / known / trusted / inner). The example shares nothing: every fact is opt-in.
  General knowledge ("what's the full form of CPU?") is allowed; anything about the user's life
  that isn't in the file is not.
- **Found with real Groq drafts:** the model wrote as if it were the user ("I'm travelling",
  "main kaam kar raha hoon"), accepted birthday wishes as the user, and once said "he's free now"
  during working mode. Fixes: prompt rules for speaking as FLINS in the third person, plus two
  deterministic guard checks:
  - **writing as the user** (English and Hindi first-person markers): held back as a draft for
    approval. "I'll pass it on" / "I'm FLINS" are fine. Templates are exempt because they're the
    user's own words.
  - **claiming the user is free while a busy mode is on**: straight to NOTIFY.
- Recorded eval answers now match a job by name, so tests and evals don't depend on a prompt
  version.
- **Note:** contacts in the `inner` tier still get only the fixed holding reply for small talk
  while in working mode (policy: inner = AUTO_SAFE). Set someone to `trusted` for real answers.

## M4: approvals and sending (2026-11-09)
- **Only drafts you approve are sent.** Automatic replies (AUTO / AUTO_SAFE) still only show as
  "would send" until M5, as SPEC §14 plans. Each draft gets a daily number (#1, #2, ...).
- **Ways to approve:** dashboard buttons (Approve / Edit / Reject), or the self-chat: `y3`,
  `n3`, `e3 <your text>`, `pending`, or plain `send it` when exactly one draft is waiting.
- **The outbox is the only sender** (invariant 2, tested by a code scan). Right before each send
  it re-checks from the database: not paused, dry run off, the contact wrote within 24 h, the
  hourly/daily caps, one send per approval. A row is marked before the send call, so a crash
  mid-send never causes a second attempt.
- **Kill switch:** pausing cancels every queued message at once (the in-process event, measured
  < 1 s in tests), and the worker re-reads the mode before each send, so `flins stop` from another
  terminal also works.
- **Approved texts get the disclosure signature** ("— FLINS, Hemanth's assistant") unless the
  contact has disclosure off. Text you edit is sent exactly as typed, without a signature.
  Your edits are saved as tone examples for later.
- **Approvals expire after 30 min** (`approvals.expiry_minutes`). A stale "I'm busy till 18:00"
  is worse than none. Drafts made before M4 have no approval and can't be sent.
- **The sidecar has one send path:** plain text only (no media, no link previews), never to
  groups, broadcasts or channels, refuses duplicate ids, shows "typing…" for up to 4 s first.
- **Fix found by the tests:** command parsing dropped trailing "!", "?", "please" and "thanks",
  which would have changed edited texts. Edited text is now kept exactly as typed.
- **Deferred to M5:** FLINS's answers to self-chat commands are still printed in the terminal
  rather than sent back into the self-chat.

## Multiple AI providers (2026-11-09)
- **Supported:** Anthropic (native SDK) plus any OpenAI-compatible chat API through one adapter:
  Gemini, Groq, NVIDIA, OpenAI, OpenRouter, and local Ollama built in; others can be added in
  `flins.yaml` with `base_url` + `key_env`. Endpoints were checked against each provider's docs
  on 2026-11-09 (Groq `api.groq.com/openai/v1`, Gemini
  `generativelanguage.googleapis.com/v1beta/openai`, NVIDIA `integrate.api.nvidia.com/v1`).
- **Raw HTTP (`httpx`), not the `openai` package.** One small adapter covers every provider and
  avoids another SDK. `httpx` moved from a test-only dependency to a runtime one.
- **Per-job fallback chains** (`llm.roles.triage|draft|redflag` in flins.yaml): providers without
  a key are skipped; errors, timeouts, cut-off answers and invalid JSON fall through to the next.
  Each attempt is metered with its provider.
- **Refusals are never routed to another provider** (same rule as M3).
- **JSON handling per provider:** `json_schema` where supported (Gemini, Groq, OpenAI,
  OpenRouter), `json_object` for Ollama, and schema-in-prompt for NVIDIA, whose API reference
  doesn't document `response_format`. Fenced or chatty JSON is unwrapped. Every answer is still
  validated by the same strict Pydantic models, and drafts still go through the output guard
  and red flag, whatever the provider.
- **Thinking models get room:** Gemini and Groq calls use at least 4096 output tokens, so
  reasoning doesn't cut the JSON off. `reasoning_effort` is sent where supported.
- **Budget:** prices are known for Claude and Groq's gpt-oss models. Others count as $0 unless
  `price_in` / `price_out` are set on the route, and `flins llm status` shows this.
- **Privacy:** every provider you add receives the same minimal, name-only context as Claude did.
  Messages that rules already cap at NOTIFY still go to no provider at all.
- **Console output is UTF-8.** Found while testing: a Windows console with output redirected
  crashed on "≈", and WhatsApp emoji would have done the same.

## M3 (2026-11-09)
- **Dependencies added** (all on the CLAUDE.md stack list, or required by it): `anthropic`
  (SDK 2.6), `fastapi`, `uvicorn`, `jinja2`, `python-multipart` (FastAPI's form parser);
  `httpx` for FastAPI's test client (dev only).
- **Models:** triage and red flag use `claude-haiku-5-5` at effort `low`; drafting uses
  `claude-sonnet-5-5` at effort `medium`. Thinking can't be switched off on these models, so
  effort is the speed/cost lever. Prices are in `llm/gateway.py` for the budget.
- **Structured output** via `output_config.format` (JSON schema), validated again with strict
  Pydantic models. Anything off-schema, cut off, timed out or refused → `LLMError` → the
  cautious path.
- **No refusal fallback model.** If Claude declines to triage or draft, FLINS tells you
  (NOTIFY) instead of retrying the message on another model. For a personal assistant, a
  declined reply is a signal, not something to route around.
- **No LLM call when the rules already cap at NOTIFY** (normal mode, paused, unknown sender,
  money, OTP, groups, media-only). Saves cost and keeps the most sensitive messages off the API.
- **Contacts reach the LLM by name only.** No phone numbers or WhatsApp IDs, and `<`/`>` in
  message text are replaced so a message can't break out of `<untrusted_thread>`.
- **Guard failures step down one level** (AUTO → DRAFT, DRAFT/AUTO_SAFE → NOTIFY). Pretending to
  be human, injection echoes and very low confidence go straight to NOTIFY. The red flag check
  only runs for AUTO (unreviewed) sends, and its veto or failure means DRAFT.
- **New hard rule `media_only`.** Found by the eval: a fooled triage could label a voice note
  "small talk" and FLINS would have auto-replied to audio it can't hear. A message without
  text is now structurally capped at NOTIFY.
- **Unsaved contacts show as "~Name"** (like WhatsApp) with "not in your contacts". Found on the
  dashboard: the OTP scammer had named themselves "Hemanth".
- **Eval design:** recorded LLM answers include deliberately fooled, leaky, lying and failing
  answers. A drafter that invents a plausible plain-text fact *and* lies about it *and* fools
  the red flag can't be caught deterministically, so it isn't in the recorded set. `flins eval
  --live` measures it against the real models.
- **Debounce:** quiet 25 s / max 90 s (policy). Emergency keywords skip the wait. Bursts still
  waiting when FLINS stops are stored but undecided.
- **Dashboard:** server-rendered pages, no JavaScript, strict CSP, Host-header check,
  per-run token on every write. Times are shown in UTC for now.
- **Deferred:** the pairing QR in the dashboard (M1 leftover), approval actions (M4),
  local-time display.

## M2 (2026-11-09)
- **Added `tzdata`.** Windows has no built-in timezone database, and "till 6pm" has to mean 6pm
  in `policy.user.timezone`. It's the official data package `zoneinfo` uses.
- **Modes last at most 12 hours.** SPEC says autonomy must always end but gives no upper bound.
  12 h covers a long working day; anything longer must be re-entered.
- **Hard rules: all are checked and the lowest cap wins** (SPEC says "first match wins"). For
  example, "urgent, send money" is both money (NOTIFY) and emergency (escalate). Taking the
  minimum keeps it at NOTIFY and still escalates. This is never less safe than first-match.
- **The category is the most cautious of all candidates** (hard-rule category, triage category,
  structural fallback). A friendly triage label can't hide a money keyword.
- **Built-in money, credential and emergency keywords** are always checked, on top of
  `policy.yaml`, so emptying the lists in config can't switch the safety net off. Accepted
  false positives: "pin the location" → credentials (NOTIFY), "transfer the file" → money
  (NOTIFY), "not urgent" → escalate. All err on the cautious side.
- **New category `group_mention` (NOTIFY)** for an @mention in an allow-listed group. Without
  it, the general `group_message: IGNORE` swallowed those mentions.
- **AUTO_SAFE without a usable template becomes NOTIFY**, never a free-form reply.
- **Commands must be the whole message** (with an optional "FLINS," and "please"), so notes to
  self like "I'm leaving at 5 for the airport" never change modes. A time that can't be parsed
  is an error message, never a silent default.
- **PAUSED answers "resume" only.** "working mood" while paused is refused with "Say 'resume'
  first", so a stray message can't undo the kill switch.
- **Cancel** works within 10 s of a change and only from a timed mode. You can't "cancel" your
  way out of NORMAL or PAUSED back into autonomy.
- **Only live self-chat messages are commands.** Self-chat history synced from the phone
  (`append`) is never executed.
- **The exit summary covers the whole session**, from the last time FLINS left NORMAL, so a
  stop/resume in between doesn't drop the earlier messages.
- **The mode is shared through SQLite.** `ModeManager` uses its own connection and
  `BEGIN IMMEDIATE`. `flins run` re-reads the mode before every decision and every second, so
  `flins stop` from another terminal takes effect immediately.
- **Deferred:** replies to self-chat commands are printed where FLINS runs, because sending them
  back into WhatsApp needs the M4 outbox. Cancelling queued sends on stop also comes with the
  M4 outbox. Each message is its own burst for now; debouncing arrives with the M3 pipeline.
  The fast-reply loop check reads `outbox.not_before` until M4 adds a real `sent_at`.

## M1 (2026-11-07)
- **Baileys `7.0.0-rc14`, pinned exactly.** It's npm's `latest` tag. Versions before rc12 /
  6.7.22 have a message-spoofing vulnerability (GHSA-qvv5-jq5g-4cgg). v7 is still labelled
  "rc", so read the release notes before upgrading.
- **Added `websockets` (Python)** for the core ↔ sidecar link. It's the WebSocket library FastAPI
  and uvicorn already use, so it isn't a new kind of dependency.
- **Frame signing signs the exact body string**, not re-serialised JSON, so Python and Node never
  disagree about key order or escaping. Shared vectors in `tests/fixtures/protocol_vectors.json`
  keep the two implementations honest.
- **Phone number vs LID:** the contact key is the phone-number JID when known, otherwise the LID.
  If a person ends up with two rows (one per identity) before the mapping is known, ingest
  merges them **only if at least one row has nothing the user set** (tier other than
  unknown/known, notes, max level, tone, language, allowed categories, never-mention, or tone
  examples). The edited row survives, and stored messages are re-pointed to the phone number.
  If both rows were edited, nothing is merged and a `contacts.merge_needed` audit row is written
  for the M3 dashboard. (Revised after the first real pairing: the original "never auto-merge"
  rule produced 12 false flags, all for pairs of untouched rows.)
- **Contacts are created only from the address book or from a real message.** WhatsApp sends
  a large ID-mapping list on pairing (about 1,000 entries, mostly group members). Nameless
  entries now only fill in details on existing contacts. Migration `0003` removed the rows the
  first version had created, under strict rules (automatic, unknown, nameless, nothing set by
  the user, no messages). A backup was taken first in `data/backups/`.
- **Automatic tier change, one case only:** `unknown` → `known` when a person shows up in the
  address book. Ingest never touches any other tier.
- **History sync is used for contacts only.** Old messages aren't imported, so nothing from
  before FLINS was running can trigger anything later.
- **`markOnlineOnConnect: false`, no read receipts.** The phone keeps getting notifications and
  contacts don't see blue ticks for messages you haven't read.
- **The sidecar stops instead of retrying on `connectionReplaced` (440)**, so it never fights
  another WhatsApp Web client (for example a Hermes gateway) for the session.
- **A brief "busy" from the sidecar is retried up to 5 times.** A previous connection can still
  be closing when the core reconnects.
- **Pairing QR is terminal-only for now.** The dashboard arrives in M3.

## M0 (2026-11-07)
- **Python ≥3.12, running on 3.13.** SPEC says 3.12, but 3.13 is what's installed locally and
  everything we use supports it. `requires-python = ">=3.12"`, `.python-version = 3.13`.
- **argparse for the CLI** instead of Typer/Click. It's stdlib, so no new dependency (CLAUDE.md:
  ask before adding dependencies).
- **Repo root is `Documents\Flins`** and has its own git repo. The user's home folder is also a
  git repo, so a nested repo keeps FLINS history separate.
- **Unsafe policy values are clamped, not rejected** (money/OTP/sensitive/conflict categories and
  flags → NOTIFY, PAUSED → IGNORE). Each clamp produces a warning shown by `flins doctor`. Missing
  hard categories get added at NOTIFY. Structural mistakes (missing modes, missing or zero
  durations, unknown levels, unknown keys, bad regexes, unknown templates) are rejected outright.
- **Policy keys are strict** (`extra="forbid"`): a typo like `per_contact_max_auto_per_hr`
  fails loudly instead of silently falling back to a default.
- **Audit log is append-only at the database level** through a `BEFORE UPDATE` trigger. DELETE
  stays allowed so retention can purge old rows.
- **The event bus never logs event data**, only the topic, because data may hold message text
  (invariant 11).
- `flins.yaml` and `policy.yaml` are git-ignored. Only the `*.example.yaml` files are committed.
