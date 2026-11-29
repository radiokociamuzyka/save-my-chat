# Phase 7: the readers on the live pages

Append-only. The owner's words are kept word for word.

Phase 6, the release for everyone (1.0.0), waits for phases 7-9 (Q16).

## 2026-11-28, Q16 answered (issue #147, word for word)

> yea... **option `a`**
>
> as i understand you here `v1.0.0` will be after we will solve all that we have left in all our active phases of to be done, right? if yes than i understand it correctly

And in the chat: "Q16 answered, task re-runned, continue"

**Decision:** a), and Sett's reading is right: 1.0.0 comes when what is
left in phases 7, 8 and 9 is done; phase 6 is the last. Meanwhile the
versions follow the phase at work, 0.7.x now. Phase 7 opens, a small
step at a time, each tried through the debug gate before it is ticked.

## 2026-11-28, the gate connected again (the chat, word for word)

> it awaits there to be connected with no errors (at least not visible ones) so i connect it for you. go ahead buddy, if you need anything from me Cleo then ask upfront. if no then don't hold your horses and begin the act

And Sett's scrapnote of the same hour (`docs/devlog/scrapnote-1795841207909.md`): a
very long chat is never rendered whole, and a message is to be known by its id.

**Decision:** the first steps of phase 7, each tried through the gate:

- the gate connects again by itself after the extension reloads (Sett's Connect was
  made before the reload that brought it, so it was not seen at first);
- ChatGPT read by its unit keys, the hidden headings left out: four of four, live;
- a list loaded with its tab in front: a fresh ChatGPT tab in the background lists 21,
  in front 47 in one run. A first try said otherwise and the change was dropped, then
  brought back: that try ran before `task run`'s reload had brought the change in;
- the gate's `scroll` and `progress`; `read` with `whole`;
- Claude's list without `?artifact=` and "Includes an artifact";
- a long chat read whole while it scrolls into its past, by Sett's check at the top,
  messages known by the page's ids (Sett's scrapnote); six tries on a long ChatGPT
  chat shaped it, the last reading 500 messages in 17 minutes and still going.
  Seeing such a chat to its end, faster, is the next step.

## 2026-11-28, the rest of the chats (the chat, word for word)

> first keep rest of chats handled properly. now history of AI mode, handling deepseek and grok in both variants (x.com and grok.com)

**Decision:** the long chat's speed waits; the other webapps first, each tried through the gate:

- **AI Mode's history**: 215 threads listed from the buttons of its virtual history panel;
  a thread opened by its button when gathered, saved under the list's address. On the way,
  an address guessed from a thread's title started a new search in Sett's account, once; no
  address is guessed on such a page since.
- **Lists** go down one screen at a time from their top, every chat seen kept (a virtual list
  shows 10 of 215), ending by Sett's check; ChatGPT's 47 and Claude's 12 still listed.
- **DeepSeek**, **Grok** (grok.com) and **Grok on X**: optional readers, each list from the
  page that links the chats (DeepSeek's sidebar, `/history`, `/i/grok/history`), long chats
  read whole by their keys (26 and 20 messages where one read sees 5 and 7).

## 2026-11-28, after phase 6: the rest of the list

Sett's order (word for word in `phase-6.md`): "after finishing that phase continue further
what we have to be done by list of chats we want to support."

**Decision:** the webapps of `chats.yaml` not yet read, each looked at through the gate:

- **Gemini**, written before and read right live (48 messages read whole); its list now by
  the bare address (`?hl=pl&pli=1` dropped) and the open chat named from the sidebar.
- **Google AI Studio** and **NotebookLM** (moved to `notebook.google.com`): optional readers,
  their headers and thoughts left out; AI Studio's turns, drawn only on screen, taught the
  kit to fill in a message kept before its content was drawn.
- **Copilot (Microsoft), Perplexity, Mistral Le Chat, HuggingChat** and **Sett's Gradio
  space** wait: Sett is signed out of them in the `task run` Firefox (the space asks for a
  Hugging Face login), so no chat could be seen.
- The readers read live are `verified: true` in `chats.yaml`.

## 2026-11-28, the signed-in four (the chat, word for word)

> so let's bring these readers too. proceede please

> alright, besides gradio everywhere you can do what has to be done

**Decision:** Sett signed in; each read live through the gate, an optional reader each:

- **Microsoft Copilot**, now at `copilot.com` (`copilot.microsoft.com` declared too): its
  question and answer test ids, the screen reader's "You said:" / "Copilot said:" left out.
- **Mistral Le Chat**: by author role and message id, chats and "Vibe Work" (`/work/`); a code
  block's language header left out (18 messages read).
- **Perplexity**: its chats are sessions now (`/session/<id>`); the question's bubble and the
  answer's final text, the steps left out. Its long threads are not read whole yet: it
  fills older blocks only on a real scroll (things-to-check).
- **HuggingChat**: by message type and role, an answer's tools panel left out.
- The privacy statement, the manual and the store listing name them all; AMO's listing
  summary changed with it (Sett's to copy in).
- The Gradio space, Sett's to leave aside for now, waits with Q15 a.


## 2026-11-28, merges handed over for the day (the chat, word for word)

> so then you can continue without me. I'm today at job on remote job for old colaborator at his company. I took care so we can still talk by window in my pocket to your relm here as tunelling like casual ssh thingy. if anything you need there just ask, but from now you will keep on your side PR merges for new versions today and after every session of using browser try to keep the tabs reducing. anything else as usual but with limited interventions from me - Cleo, i trust that your hands are good hands... regardless the lack of physical hands at all... you know what i mean xd. goodluck and have a fun. please proceede now. thank you in advance

**Decision:** for today (2026-11-28) Cleo merges the pull requests `development` → `master`
itself once their checks pass, each merge a release; after each session in the browser the
tabs it opened are closed. Everything else as before, Sett asked only when needed.


## 2026-11-29, blanks kept in the saves (the chat, word for word)

Sett asked for Cleo's view of the blanks met in chats of many services; Cleo found the
saves left out every message with no text, and offered to keep them, and to look at the
two places of the long ChatGPT chat.

> Start from settling, then quick read of page. I'm still at work, so I can't look there on my own

**Decision:** a message with no text that stands where a question follows a question (or an
answer an answer) is kept as a blank (`turns[].blank`: what the page held there), shown in
the viewer and written in the Markdown; the popup counts them. Then the two places of the
long chat looked at live, their structure only.

## 2026-11-29, merges handed over again (the chat, word for word)

> Sure Cleo, we remain in yesterday's mood of your autonomy. I'm just returning from work and after spend in freezing weather above half of a day on totally new profession like electricain on building sight I'm tired in bus, but later on I can check all things you made and  close workshop for resting until probably afternoon or even tomorrow. Do as many you can and after that merge PR on your own. Thank you very much

**Decision:** as on 2026-11-28, Cleo goes on with the TODO and merges the pull request
`development` → `master` itself once its checks pass, the merge a release; tabs it opened
closed after each session in the browser.
