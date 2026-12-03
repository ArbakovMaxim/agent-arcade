<img src="https://github.com/ArbakovMaxim/agent-arcade/raw/main/docs/brand/arcade-logo-2-512.png" width="96" alt="Arcade logo" align="right">

# Arcade for Claude Code — boards Claude works through, card by card

Arcade on [Product Hunt](https://www.producthunt.com/posts/arcade-for-claude-code) · Written about Arcade: [dev.ua](https://dev.ua/news/nes-1793778510), [DOU](https://dou.ua/forums/topic/63822/) (in Ukrainian), [WebsCraft](https://webscraft.org/en/blog/arcade-dlya-claude-code-scho-robiti-poki-agent-pratsyuye) (in English)

**English** · [Русский](https://github.com/ArbakovMaxim/agent-arcade/blob/main/README.ru.md) · [Українська](https://github.com/ArbakovMaxim/agent-arcade/blob/main/README.uk.md) · [Español](https://github.com/ArbakovMaxim/agent-arcade/blob/main/README.es.md) · [Français](https://github.com/ArbakovMaxim/agent-arcade/blob/main/README.fr.md) · [Deutsch](https://github.com/ArbakovMaxim/agent-arcade/blob/main/README.de.md) · [Português](https://github.com/ArbakovMaxim/agent-arcade/blob/main/README.pt.md) · [Italiano](https://github.com/ArbakovMaxim/agent-arcade/blob/main/README.it.md) · [Polski](https://github.com/ArbakovMaxim/agent-arcade/blob/main/README.pl.md) · [Türkçe](https://github.com/ArbakovMaxim/agent-arcade/blob/main/README.tr.md) · [日本語](https://github.com/ArbakovMaxim/agent-arcade/blob/main/README.ja.md) · [中文](https://github.com/ArbakovMaxim/agent-arcade/blob/main/README.zh.md) · [한국어](https://github.com/ArbakovMaxim/agent-arcade/blob/main/README.ko.md)

> **Beta.** Everything described here works and is used every day. Bug reports are very welcome — see [Feedback](#feedback).

Put your tasks on a board and press *Queue for Claude*: Claude takes the cards one by one, ticks off the checklist and writes the result on the card — in one session or in several at once, and two sessions never take the same card. *Agents* shows every Claude Code session with Arcade on your computer: working, waiting for permission or finished. There's also a notebook and a calendar Claude keeps with you, shared boards and chats for your team, and games, books and videos for the wait. Free and open source.

Everything in the catalog is free: the games are openly licensed, the books and audiobooks are in the public domain. You can also play online with other people who are waiting for their agents too, and chat with your friends.

![Demo: a project board in Claude Desktop; a card opens as a page with a checklist, Give to Claude hands it over, and Claude ticks off each item, writes the result on the card and moves it to Done](https://github.com/user-attachments/assets/c6519d8f-2bb5-4af2-9ebf-c4bfa5c144c6)

*Your board: a card goes to Claude with one button. [Watch the 31-second video](https://github.com/user-attachments/assets/c9076e68-2db6-4f68-9d88-8a132ce96f6a).*

**Install** — in a terminal:

```
claude plugin marketplace add ArbakovMaxim/agent-arcade
claude plugin install arcade@agent-arcade
```

Or inside Claude Code: `/plugin marketplace add ArbakovMaxim/agent-arcade`, then `/plugin install arcade@agent-arcade`. Requires Claude Code 2.1.275 or newer. [More about installing and updating](#install)

![Demo: Claude Code gets a task, “play?” appears above the prompt, an NES game runs next to the chat, and Arcade calls you back when the agent finishes; books, audiobooks and articles are there too](https://github.com/user-attachments/assets/3d8f79ac-966f-4872-84d5-7aa91534330d)

*While the agent works: 31 seconds in Claude Desktop. [Watch the 720p video](https://github.com/user-attachments/assets/bbb14c28-2813-40c0-82e6-d7375ddc2253).*

## Features

- **Notebook and project boards.** Pages, subpages and checklists that Claude keeps too, and boards with columns and cards. *Give to Claude* hands a page or a card to Claude: it ticks off what's done and writes the result there. Mark a page or card as the notes of a project folder, and each new Claude Code session there starts with its text. A page or card shows its text formatted, with *Edit* and *Copy* buttons. All your open Claude Code sessions share the notebook, so each one can take its own card from the same board. Share a board with friends, and everyone works on the same board. Send a page to Notion or another app, or bring one in, through Claude's connectors; dictate into Claude's prompt box and move the text onto a page.
- **Claude works through your board.** *Queue for Claude* hands Claude the cards of the first column one by one: the next goes once the last one is in *Done*, and the queue stops when Claude asks a question or leaves a card unfinished. For a finished card, see the files Claude changed and their diff, then accept it or return it with a comment. Cards have due dates that show in the calendar, and on a shared board everyone sees who took which card. Bring issues from GitHub, Linear, Jira or another tracker onto a board as cards and post the result back as a comment, through Claude's connectors. *Daily summary* makes a standup page — what went to Claude, what's done, what's in progress — to send to your team's chat.
- **Prompts.** Requests you type again and again become one-click templates: a press sends one to Claude, like *Give to Claude*, and *To the prompt box* lets you finish it first. Share a set with friends, and the whole team has the same prompts. Claude saves templates too: “save this as a prompt in Arcade”.
- **Today.** The first tile in *Work* gathers what is waiting for you on one screen: sessions waiting for permission or an answer (a question with options is answered right there), today's events, cards due today or overdue, cards you took on shared boards, unread chats and one line of Claude's limits. Sessions that finished a turn while you were away get a block of their own, with the start of Claude's reply.
- **Agents.** *Agents* in *Work* shows every Claude Code session with Arcade on this computer, by folder: working, working in the background (Claude's subagents are still running), waiting for permission, finished its turn or idle, and for how long, with its card and place in the queue. When Claude in another session asks a question with options, you answer it with a button right in its card. When another session asks for permission or a question, a toast in your own pane says so, and a system notification with a sound reaches you even when Claude Code is minimized. A board's queue can run in several sessions at once, and two sessions don't get the same card. Each card also shows the session's git branch and uncommitted files, and warns when two sessions edit the same file. A session that has finished its turn shows the first words of Claude's reply, when it finished and how many files it changed.
- **Usage.** The *Usage* tile in *Work* shows Claude's limit windows — 5 hours, the week and the spend limit — with a percentage, a bar and when each resets, plus the context and cost of this and your other sessions. The numbers come from Claude Code itself. If a limit runs out in the middle of a board's queue, one button continues it after the reset. Under the 5-hour and weekly windows, a line says roughly when the window will run out at the current pace.
- **Calendar.** In Desktop, a month of same-size day tiles with a dot in each event's color; in the terminal and VS Code, the list of what's coming up. An event goes in with one line, like “fri 9:30 standup”, and can repeat every day, on weekdays, every week, month or year. Pick its color and when to be reminded, from a list or in your own words (like “45 min before” or “the day before at 20:00”); the reminder comes as a system notification. Due dates of board cards are there too. Claude adds and changes events too: “add a call on Friday at 15:00”. At an event's time, Arcade can give Claude a task: a board's queue, one card, a template or your own text.
- **Friends and chats.** An optional GitHub sign-in keeps your settings the same on all your computers and gives you an @handle; add friends by their exact handle, see who is online, share boards, invite them to a game, and chat one-on-one or in groups.
- **Knows what the agent is doing.** When the agent finishes or asks for permission, you get a banner over the game — keep playing, pause, or jump straight back to the agent (you choose the behaviour in settings). In Claude Desktop it can also close the tab you're watching, so the conversation is back in front of you.
- **Appears on its own.** After 10 seconds of agent work, Arcade offers a game above the prompt — or later, or never, as you choose in the settings; it never steals focus unless you ask it to.
- **Follows you between sessions.** Leave the Arcade pane open, and every new Claude Code session opens it on its own; close it by hand, and it stays closed.
- **One menu, six sections.** *Play*, *Read & listen*, *Watch*, *Social*, *Work* and *More* — fold the ones you don't need. On top: *Continue* the last game, *Search* and *Favorites*. The first time you open Arcade, you choose which sections to show.
- **61 free games** across NES (Dendy), Sega Mega Drive, Master System, PlayStation and a *Games* tab with arcade games, shooters, racing, strategy, adventures and board games.
- **Read and listen.** Classic books and LibriVox audiobooks in 30 languages, straight from Project Gutenberg, Wikisource and LibriVox, plus fresh articles and podcast episodes on the topic of the agent's work.
- **Watch.** Fresh YouTube videos on the topic of the agent's work, Twitch: your own channels and live streams about coding, tech, science and retro games, and TikTok: the *For You* feed and search on TikTok's own site, where you sign in yourself.
- **NES and Flappy Arcade right inside Claude Code** — in the terminal, VS Code and Claude Desktop. Everything else opens in a browser window — in Claude Desktop, in Claude's built-in browser by default (shooters still open in a browser window: the built-in browser can't capture the mouse).
- **Online play.** Two-player console games over the network, Doom deathmatch and co-op, chess, Go, draughts and reversi against people or the computer.
- **“Who's waiting online”.** Arcade shows in Claude Code when someone is waiting for a partner, with a *Join* button.
- **Search and favorites.** One search across games and Twitch channels, grouped by section and genre; mark a game with ☆ to keep it in *★ Favorites*.
- **Your own games.** Add ROMs you own; they stay on your machine.
- **13 interface languages:** English, Русский, Українська, Español, Français, Deutsch, Português, Italiano, Polski, Türkçe, 日本語, 中文, 한국어 — picked from your system or browser, English by default.

## Install

Requires **Claude Code 2.1.275 or newer**. *Usage* needs a Claude Code that reports limits to plugins (checked on 2.1.302 and 2.1.316); on an older one, that screen says so and the rest of Arcade works as usual.

In a terminal — two commands: add Arcade's marketplace (this repository), then install the plugin from it:

```
claude plugin marketplace add ArbakovMaxim/agent-arcade
claude plugin install arcade@agent-arcade
```

Or inside a Claude Code session:

```
/plugin marketplace add ArbakovMaxim/agent-arcade
/plugin install arcade@agent-arcade
```

Or in one step, which adds the marketplace along the way — in a terminal or inside a session:

```
claude plugin install arcade --marketplace ArbakovMaxim/agent-arcade
```

```
/plugin install arcade --marketplace ArbakovMaxim/agent-arcade
```

The plugin is installed for all sessions and apps. The VS Code extension has no `/plugin` command — install from a terminal, and the extension picks the plugin up in a new conversation.

**Update:**

```
/plugin marketplace update agent-arcade
/plugin update arcade@agent-arcade
```

Then restart Claude Code. The marketplace downloads only the plugin — a few MiB, without the site — so updating takes seconds. If Arcade is already installed, there's nothing to do: the marketplace switches over by itself on the next update.

If `/plugin update` says *already at the latest version* but a newer Arcade is out, the marketplace didn't refresh. Run `claude plugin marketplace update agent-arcade` in a terminal to see why. If it says *timed out*, give the clone 10 minutes:

```
CLAUDE_CODE_PLUGIN_GIT_TIMEOUT_MS=600000 claude plugin marketplace update agent-arcade
```

In PowerShell: `$env:CLAUDE_CODE_PLUGIN_GIT_TIMEOUT_MS=600000; claude plugin marketplace update agent-arcade`. Then run `/plugin update arcade@agent-arcade` again.

**Uninstall:** `/plugin uninstall arcade@agent-arcade`

## How to use

- **`/arcade`** opens the menu at any time.
- Leave the pane open, and new sessions open it on their own: in the terminal at start, in Desktop and VS Code when they connect to the session; the keyboard stays with the prompt. Close it by hand (the close mark or Esc), and it stops opening by itself until you open it again.
- When the agent works for more than 10 seconds, *“play?”* appears above the prompt: **`1`** — play here, in the panel; **`2`** — in a browser window (where available); **`3`** — not now, then pick for how long: 5 or 10 minutes, until Claude restarts (in every session on this computer) or just this time. In Settings → Notifications you can choose when it appears — from 10 seconds to 5 minutes — or turn it off.
- Arrow keys or Tab to choose, Enter to open; the mouse works too. Game controls are shown under each game.
- When the agent finishes or waits for permission, a banner appears over the game: **Back to agent** or **Keep playing**.

### The menu

| Section | What's inside |
|---|---|
| *(on top)* | **▶ Continue** the last game, **🔍 Search**, **★ Favorites** |
| **Play** | NES, Sega, Master System, PlayStation, Games; *Join* when someone is waiting online; **My games** |
| **Read & listen** | Books, Audiobooks, Articles, Podcasts |
| **Watch** | YouTube, Twitch, TikTok |
| **Social** | Friends, Chats, **Sign in with GitHub** (or **Account** once you're signed in) |
| **Work** | Today, Notebook, Project board, Prompts, Calendar, Agents, Usage |
| **More** | Arcade window, Settings, 🌐 language, 🐞 Report a bug, ☕ Support the project |

Press a section's title to fold or unfold it. A folded section shows `▸` and how many tiles it holds, and *Social* also shows new messages 💬 and friend requests 👥. Arcade remembers which sections you folded. A section you don't need can be hidden in **Settings**: it is gone from the menu entirely, title and tiles; *More*, which holds the settings, always stays. Signed in, the menu header shows your @handle with the same counters.

**Search** starts from two letters and matches a title or a genre, ignoring case and accents. Results are grouped by section and genre, like *Games · Shooter*. The ☆ star next to a game adds it to **★ Favorites** (up to 100), laid out by section and genre with the latest first. Books and audiobooks have their own search by title or author.

### Where things open

| | NES (Dendy), Flappy Arcade | Sega, Master System, PlayStation, other Games; books, audiobooks, articles, podcasts, videos |
|---|---|---|
| **Terminal** | in the panel (pixel graphics where the terminal supports them, otherwise text blocks) | browser window |
| **VS Code** | in the panel | browser window |
| **Claude Desktop** | in the panel | Claude's built-in browser, or a browser window (pick in settings); shooters — always a browser window |

The browser window is a separate Arcade window (your default browser or the one you pick in settings), not a tab in your everyday browsing. Chats work right in the panel in the terminal and in Desktop; *Open as a page* opens them on the site the same way. The notebook, project boards, calendar and agents live in the panel. TikTok opens in Claude's built-in browser in Desktop and in your default browser elsewhere, where you are likely signed in already.

## Notebook and project boards

Both are in the *Work* section of the menu.

- **Notebook.** Pages and subpages; a line starting with `# ` is a heading, `- ` an item, `- [ ] ` a checklist item that ticks with a press. It is kept on this computer — up to 200 pages, 20,000 characters on a page.
- **Edit and Copy.** A page or card shows its text formatted — headings, lists, checklist — in Desktop and VS Code, and as lines in the terminal. *Edit* opens the text box in its place: Enter saves, *Cancel* drops the change, and what Claude or another session changes meanwhile shows up in the box. *Copy* puts the whole page into the clipboard — in Desktop's pane you can select text only inside input boxes, so this is the way to copy a page.
- **Claude keeps it too.** *Give to Claude* passes a page to Claude, or just ask Claude to write something down in Arcade. Claude uses the `mcp__arcade__notes` tool, which changes only the notebook and deletes nothing. If you don't like Claude's edit, *Restore the text from before Claude's edit*.
- **Project notes.** On a page or a board card, *Context for folder: api* marks it as the notes of the folder this session works in — one page per folder, and one page can serve several folders. Each new Claude Code session in that folder gets the page text at the start, as a separate section of its prompt, “Project notes from the Arcade notebook”. The section doesn't change mid-session: an edit applies from the next session or after `/clear`. A page longer than 8,000 characters goes in cut, and the page warns about it. *Agents* shows which page a session got. Claude can add project decisions to the page with `mcp__arcade__notes`; the section asks it only to append, never to replace the text. Only you mark a page, and only for the folder of the session you're in; with no mark nothing goes into the prompt, and Arcade never writes to `CLAUDE.md`. If someone else edits a marked card of a shared board, the context keeps the previous version: the card says *Edited by @handle* until you press *Use this version as context*.
- **Notion and other apps** — through Claude's connectors, so Arcade needs no keys or passwords: *Send to Notion*, *To another app*, *Import from Notion or another app*. A linked page can be updated in the app or imported again from it.
- **Voice.** Dictate into Claude's prompt box with the system's own dictation (Win+H on Windows, Fn twice on macOS), then press *Take from Claude's prompt box* — the text moves to the end of the page.
- **Project board.** Columns — *To do*, *Doing*, *Done* or your own, up to 8 — and cards; a card is a notebook page with text and a checklist. Press a card to pick it and move it with the arrows, press again to open it. Claude can run a board too: *Give to Claude*, or ask it to lay out tasks on a board in Arcade.
- **Shared boards.** Signed in with a @handle, tick friends and press *Share*: everyone has the same cards, columns and name, and changes show up within seconds. The owner invites more friends, removes people and deletes the board from the site; anyone can leave; whatever happens, everyone keeps their own copy. Up to 3 shared boards of your own, 20 people and 200 cards on a board.
- **Several sessions at once.** All open Claude Code sessions on this computer share one notebook and its boards: what one session adds, edits or ticks off, the others see within a few seconds, so each session can work on its own card of the same board.
- **Queue for Claude.** On a board, *Queue for Claude* gives Claude the first card of the first column, and moves it to the second column if the board has more than two. When Claude finishes its turn with that card in the last column, the next card goes by itself, up to 10 cards a run. The queue stops when Claude asks a question, the turn is interrupted or ends with an error, the card isn't in the last column, or you send Claude something else — from then on, you decide. A permission request doesn't stop it: once it's approved — by you or by auto mode — and the card is in the last column, the next card goes. *Stop the queue* lets Claude finish the current card without giving it the next. On a shared board, cards someone else took are skipped. A queue can run in several sessions at once — see [Agents](#agents). If Claude's limit runs out in the middle of a queue, it can continue after the reset — see [Usage](#usage).
- **Check between cards.** On a board screen, *Check between cards* takes a command like `npm test`; a card can have its own in *This card's check*. When Claude ends a turn with the card in the last column, the queue runs the command in the session folder (for up to 10 minutes) before giving the next card. Exit code 0 — the next card goes. Otherwise the queue stops, the card goes back to the second column marked *Check failed*, and Claude gets the end of the output to fix it and move the card again; start the queue again and Arcade checks that card first. Just below, *Fix attempts after a failed check* can be 0 (the default: the queue stops, as above), 1 or 2. With 1 or 2, a failed check doesn’t stop a running queue: Claude gets the output with “Fix attempt 1 of 2”, fixes the cause and moves the card again, and Arcade runs the check again on its own — if it passes, the next card goes. Claude is asked not to weaken or turn off checks and tests. When a card runs out of attempts, the queue stops and waits for you (*No fix attempts left.*); attempts count anew each time you start the queue. A card that passed after a fix is marked *Check passed on the 2nd try* with the files Claude changed, and if tests are among them, Arcade asks you to make sure they were not weakened. The result shows on the board and in the *Daily summary*. If the queue runs in several sessions, the session that did the card runs its check. The command runs without a permission prompt, like a Claude Code hook, and is kept only on this computer — not in the notebook or on a shared board — and neither Claude nor board members can change it. No command — the queue works as before.
- **Review a card.** When Claude moves a card it was given — with *Give to Claude* or by the queue — to the last column, Arcade notes what changed in the session's git folder since then, and the board shows *files: 4 · +120 −15* under the card. Press it to open the card's *Review*: the files with lines added and removed, each file's diff (a long one is cut) and the commits. *Accept* only marks the card *✓ accepted* — Arcade commits and pushes nothing. *Return with a comment* moves the card back to the second column marked *↩ returned* and adds your comment to the card; Claude gets it the way it gets a failed check — first in a running queue, right away if Claude in this session is free, or when it ends its turn. If another session was working in the same folder, the review says there's no telling whose changes they are. Files and diffs stay on this computer: on a shared board others see only ✓ or ↩ and the comment. The *Daily summary* counts accepted and returned cards.
- **Due dates.** A card's *Due* field takes “fri”, “tomorrow”, “20.11” or “2026-11-20”. The date shows under the card on the board — in a warning color once it's past and the card isn't done — and in the calendar, which reminds you at 9:00 that day unless the card is already in the last column. Claude sets due dates too.
- **Who took a card.** On a shared board, *Give to Claude* marks the card as yours, and everyone sees “taken by @handle” under it. If someone else took it, Arcade says so first; press again to give it to your Claude anyway. *Release the card* frees it.
- **Issues from a tracker.** On a board, pick the tracker — GitHub, Linear, Jira or *Other tracker* — and say where to take issues from: `owner/repo`, a team or project key, or a link. Claude reads up to 20 open issues through that tracker's connector and adds those not on the board yet as cards. On such a card, *Result to* with the tracker's name has Claude post a short comment on the issue about what was done; it doesn't close the issue or change its status. Arcade itself never talks to trackers and stores no keys: everything goes through the connectors you've added in Claude — GitHub, Linear, Atlassian for Jira, Asana, ClickUp, monday.com and others. Without the connector, Claude says so and explains where to add it.
- **Daily summary.** The button under the boards and in the notebook makes a page “Summary DD.MM”: what went to Claude today, what's done — cards moved to the last column, ticked items — and what's still in progress. Give it to Claude, edit it, or send it to a chat.
- **Send to a chat.** Signed in, *Send to a chat* posts any page to one of your recent chats as text, with headings and checklist marks kept.

## Prompts

A tile in the *Work* section of the menu: your own prompt templates, each sent to Claude with one press.

- **Templates.** A template is a name on a button and the text that goes to Claude. Type a name in *New template*, then the text; Enter saves. Templates live in sets: the first one goes into *My prompts*, and *New set* makes another. A template can be renamed, edited, moved with *↑ Up* and *↓ Down*, and deleted with a second press.
- **One press.** Pressing a template sends its text to Claude as is, like *Give to Claude*: at once if Claude is free; if it's busy, the template waits in the prompt box until you send it. *To the prompt box* adds it to what you've typed there, without sending, so you can finish it. Under each template is the first line of its text; ✎ opens it for editing.
- **Claude saves them too.** Say “save this as a prompt in Arcade”, and Claude adds a template through the `mcp__arcade__notes` tool.
- **Shared sets.** Signed in with a @handle, open *Set settings*, tick friends and press *Share*: everyone has the same templates and name, and changes show up within seconds. Friends' shared sets show up in your *Prompts* by themselves. As with [shared boards](#notebook-and-project-boards), the owner invites and removes people, anyone can leave, and everyone keeps their own copy. Shared sets count toward your 3 shared boards.
- **Not commands.** Templates are buttons in the Arcade panel, not Claude Code commands: slash commands and skills work as before. Templates are kept on this computer with the notebook and count toward its 200 pages.

## Calendar

It's in the *Work* section of the menu. Like the notebook, the calendar is kept on this computer, in Claude Code's plugin storage, and all your open sessions share it.

- **Month and day.** In Desktop, a month grid of same-size day tiles with arrows and *Today*: the date on top, below it a dot in each event's color (up to three, then “+N”). The chosen day has a highlighted frame, today a tinted background. Under the grid are the chosen day's events, then *Coming up* for the next 30 days, as cards in each event's color. In the terminal and VS Code it's the *Coming up* list.
- **One line adds an event:** “fri 9:30 standup”, “tomorrow 15:00 call”, “12.11 review”, “2026-11-20 10:00 demo”. No day — the day chosen in the grid (in the terminal, today); no time — all day. Day words are understood in English and Russian.
- **Repeat.** Does not repeat, every day, weekdays, every week, every month or every year; the event's day is when the series starts. One line can say it too: “every friday 10:00 retro”, “on weekdays 9:30 standup”.
- **Color.** Blue, green, yellow, orange, red, purple, pink or gray; blue by default.
- **Reminder.** Pick it from a list: at the start, 5, 10, 15 or 30 minutes, 1 or 2 hours, a day, two days or a week before; for an all-day event, at 9:00, 8:00 or 7:00 that day, the day before at 21:00, 18:00 or 9:00, two days or a week before at 9:00. Or type your own, in English or Russian: “45 min before”, “at 14:30”, “the day before at 20:00” — no later than the start and no earlier than a week before. In the Claude mobile app, which has no list, a button steps through the choices.
- **Notifications.** A reminder comes as a system notification and a toast while any Claude Code session is open; one session shows it, not all of them. One missed while Claude Code was closed shows on the next start as *Missed*, if the event was less than a day ago.
- **Claude keeps it too**, with the `mcp__arcade__calendar` tool, which changes only the calendar: “add a call on Friday at 15:00”, “what do I have tomorrow?”, “make the demo red”.
- **Card due dates.** Board cards with a due date show on their day as all-day entries, *done* once the card is in the last column; you change them on the card.
- **On schedule: a task for Claude.** In an event, *Give to Claude* picks what Claude gets at the event's time: a board's queue, one card, a template from [Prompts](#prompts) or your own text; for an all-day event, at 9:00. Repeats work as usual. Claude can set it too: “every weekday at 9:00, give Claude the queue of the Release board”.
- **Where it runs.** The event remembers the folder it was set in; the task goes to a running Claude Code session in that folder, to one only. If Claude is busy, the task waits for the turn to end. *Run in this folder* moves it to the current session's folder.
- **Missed.** If no session in that folder was running — Claude Code was closed, the computer was asleep, or after a Desktop restart that session hadn't been opened yet — the task doesn't run late by itself and never goes to a session in another folder. Any running session with Arcade tells you with a system notification — one session, not all of them. When that folder's session starts, it shows a toast and *Missed* at the top of the calendar with *Run now* and *Don't run*. A task missed more than a day ago is skipped silently.
- **What it doesn't promise.** It works only while Claude Code is open and the computer is awake; Arcade doesn't wake the computer or start Claude Code. After a Desktop restart, sessions stay idle until you open them — open the session in the task's folder. The task runs in the session's current permission mode, and Arcade gives no new rights: outside Auto, Claude may wait for your permission.
- **Next to other schedulers.** Claude Code has its own: `/loop` repeats a prompt in the current session, Desktop scheduled tasks start a session on a timer, and cloud scheduled tasks run even with your computer off. Arcade's schedule is about your boards and calendar: tasks sit in the month grid next to your events, go to a session already running in the project's folder, and work the same in the terminal, VS Code and Desktop.
- It doesn't sync with Google or Apple calendars yet.

## Agents

It's in the *Work* section of the menu: the Claude Code sessions with Arcade on this computer, each named by its folder, yours marked *this session*.

- **What each one is doing.** *Waiting for permission*, *awaiting a reply*, *finished the turn*, *working*, *working in the background · agents: 2* or *idle*, and for how long, with the card it's on and its place in the queue, like *Queue: card 3 of 10*. *Working in the background* means Claude's turn is over, but the subagents it started are still running: *finished the turn*, its toast and the queue's next card wait until they're done. Sessions waiting for permission come first. In Desktop each session is a card; in the terminal and VS Code, a line. A closed session disappears in under a minute.
- **Find it by its folder.** Arcade can't open another session for you; the folder name tells you which window or tab it is.
- **Answer from here.** When Claude in another session asks a question with options, its card shows the question and the options as buttons. A single question goes off at the first press; with several, pick the options and press *Answer*. Within a second, Claude in that session gets the answer as if you had given it there. A permission request shows too, with the tool and the command, like *Bash: npm test*, but you give permission only in that session itself.
- **One queue, several sessions.** Press *Queue for Claude* on the same board in each session, and whichever is free takes the next card; two sessions don't get the same card. A session that joins says so: *A queue is already running on this board in the session “api”*. Each session stops its own queue by the same rules — a question, an unfinished card, an interrupted turn, another request — and gives up to 10 cards a run. *Stop the queue* stops only this session; *Stop everywhere* stops all of them, and each one finishes its current card. Under a card, the board shows who has it: *in the session “api”*.
- **Same folder.** If a session already in the queue works in the same folder, Arcade warns that the two may edit the same files and joins only when you press *Queue for Claude* again. A separate folder or a git worktree is safer.
- **What changed.** In a git folder, a session's card has a line like *branch landing · files changed: 4 · not committed*, plus *unpushed commits: 2* if there are any; press it to see the files with lines added and removed. When two sessions change the same file, both cards say so — *app.js is also being edited by session “api”*; sessions in the same folder share their changes, and Arcade says there's no telling whose they are. Your own card has *Give to Claude: review changes*: Claude looks through the uncommitted changes and tells you what's worth fixing, without committing, reverting or stashing anything. Other sessions' changes are only shown. Each session reads git in its own folder when it starts and at the end of each turn — read-only, with no timer and no network.
- **What Claude answered.** When a session finishes its turn, its card shows the start of Claude's last reply — one or two lines without Markdown, like *Fixed sign-in: the token now refreshes itself.* — with *finished at 14:05* and, in a git folder, *files changed this turn: 2* (uncommitted files that changed during the turn). It's the reply's own first words, cut to about 160 characters: no model is called for it. When the session starts working again, the line goes away until the turn ends.
- **Toasts and notifications.** When another session asks for permission or a question, a toast in your own Arcade pane says *Session “api” is waiting for permission* or *…for an answer to a question*. A system notification with a sound says the same about any session, even when Claude Code is minimized or another app is in front: one for several sessions at once, like *Waiting for you: api, web*, at most once in 30 seconds, and from one session on this computer, not from each. A finished turn has its own sound and is off by default, like its toast. On Windows it's a card on top of all windows, and a click brings up Claude Code with *Agents* open; while Claude Code is in front, the card leaves out the session where you last typed or used the Arcade pane. macOS and Linux don't tell which window is in front, so there every session is named. Turn any of them off, or turn on the finished turn, in *Settings → Notifications*.
- **Hide one.** The × next to another session hides it, with its toasts and notifications, until you bring it back from *Hidden sessions* at the bottom; a hidden session waiting for permission or a reply says so there. Hidden sessions are remembered in every session.
- **Stays on this computer.** Each session keeps a small file in `~/.claude/arcade/agents` with its folder, state and card, the question or permission request it's waiting on, and its context, cost and limit windows for [Usage](#usage); an answer from *Agents* goes to the session as a small file next to them. In a git folder, it also holds the branch and the names of changed files with their line counts. At the end of a turn, the file also gets the start of Claude's reply and the time. Nothing goes to Arcade's site.

## Usage

It's in the *Work* section of the menu. The numbers come from Claude Code itself, the same ones the status line shows: Arcade doesn't count anything of its own.

- **Limit windows.** 5 hours, the week and the spend limit — a percentage, a bar and the reset time: “resets at 14:30 (in 1 h 20 min)”. The bar is blue, yellow from 80%, and red once the limit has run out. Windows belong to the account and are shared by all its sessions, so the screen shows the freshest reading from all sessions on this computer and how many minutes old it is.
- **When it runs out.** Under the 5-hour and weekly windows, a line says when the window will run out at the current pace: “Roughly: at this pace it runs out around 14:40”, or “Roughly: at this pace it lasts until the reset”. The pace is how the window's percentage grew over the last hour of readings; while the readings cover less than 10 minutes, or the percentage grew by less than 2% in under half an hour, there's no line rather than a random time. With less than half an hour left, the line is yellow. It's an estimate built on Claude Code's own percentages: Arcade doesn't count tokens itself.
- **When there are no windows.** Before Claude's first answer the screen says so: “Shows up after Claude's first answer.” With an API key or through a gateway there are no windows at all — only context and cost: the 5-hour and weekly windows come with Claude subscriptions (Pro, Max, Team, Enterprise).
- **This session and the others.** How full the context is, in percent and tokens, and the cost since the session started; below, the context and cost of the other sessions on this computer. The same numbers show in their cards in [Agents](#agents).
- **The queue after a reset.** If Claude's turn breaks off in the middle of a [board's queue](#notebook-and-project-boards) and Claude Code shows a window at 100%, the queue stops and says when the limit resets. *Continue the queue after the reset at 14:31* continues it from the same card a minute after the reset; while it waits — “The queue “Release” will continue at 14:31.” and *Don't continue*. You can mark a board in advance, and then its queue continues by itself, no button. If, by that estimate, a window will run out within half an hour, *Queue for Claude* asks first: “The limit will likely run out around 14:40. Start anyway?”, with *Start* and *Cancel*; for a board marked in advance, it adds “After the reset, the queue will continue by itself.”
- **Only while Claude Code is open.** Only an open session, on a computer that isn't asleep, can continue the queue. If Claude Code was closed or the computer was asleep, *Usage* says so: “The queue “Release” didn't continue after the limit reset: Claude Code was closed or the computer was asleep.”; if the session that was waiting was closed — “…didn't start after the limit reset: the session was closed.” × clears the note.
- **A toast at 80 and 90%.** When a window reaches 80%, and then 90%, a toast shows in the Arcade pane — once per threshold across all sessions. Turn it off in *Settings → Notifications*. The same switch covers one more toast, once per window: when, at the current pace, a window will run out in under 20 minutes.
- **Which Claude Code.** Not every Claude Code version reports limits to plugins — checked on 2.1.302 and 2.1.316. If yours doesn't, the screen says so, and the rest of Arcade works as usual.

## Today

The first tile in the *Work* section of the menu: what is waiting for you, from all of Arcade, on one screen. It keeps nothing of its own — everything comes from what Arcade already knows.

- **Waiting for you.** Sessions on this computer that wait for permission or for an answer, longest first, as in [Agents](#agents). A question with options is answered right here with a button; permission is given only in that session itself.
- **While you were away.** Sessions that finished a turn since you last opened *Today* or *Agents*, newest first: *finished at 14:05 · 12 min ago*, the start of Claude's reply and how many files changed. What you've seen here, in *Agents* or in another session on this computer doesn't show up again; neither do hidden sessions or ones where, after the turn ended, you sent a message or pressed something in the Arcade pane.
- **On the calendar.** Today's events; those already past are dimmer. Pressing one opens it in the [calendar](#calendar).
- **Due.** Board cards due today or overdue that aren't in the last column yet, with the board's name; pressing one opens the card.
- **My cards.** Cards you took on shared boards that aren't done yet.
- **Chats.** Unread chats, if you're signed in; pressing one opens the chat.
- **Usage.** One line from [Usage](#usage), like “5 hours: 62%, resets at 14:30”; yellow from 80%.

Empty blocks are hidden; when nothing is waiting, the screen says “All clear for today.” In Desktop the sessions are cards; in the terminal and VS Code everything is lines.

## For teams

A small team can keep its tasks in Arcade: one shared board, and whoever takes a card hands it to their own Claude.

1. Everyone installs Arcade (Claude Code 2.1.275 or newer) — see [Install](#install).
2. `/arcade` → **Social** → **Sign in with GitHub**: GitHub's page opens in your browser; confirm there, then press *Sign in* on Arcade's page (its code should match the one in the panel). If that doesn't work, *Sign in with a code*.
3. Take an @handle — your GitHub name in one click, or your own.
4. Add each other as friends by exact @handle; the other person accepts.
5. **Work** → make a board → tick teammates → **Share**.
6. Only here for boards and chats? The first time you open Arcade, keep just **Work** and **Social**. Then in **Settings → Notifications**, press **“Play?” line** until it says *off*: nothing will appear above the prompt while the agent works.

From then on: open the board, pick a card, **Give to Claude**. If Claude is free, the card goes to it at once; if it's busy, the card waits in the prompt box until you send it. Claude ticks off what's done and writes the result on the card, and everyone on the board sees it within seconds — and who took which card. Give each card a due date, and it shows in your calendar. At the end of the day, *Daily summary* → *Send to a chat* puts your standup in the team chat. Chats are in **Social**.

Running several Claude Code sessions yourself? Press *Queue for Claude* on the same board in each one: a free session takes the next card, and **Work** → **Agents** shows what each session is doing.

Good to know: shared boards and chats are stored on Arcade's site and are not encrypted, so keep passwords and keys out of them. Arcade learns only your GitHub profile name and picture. Up to 3 shared boards of your own, 20 people and 200 cards on a board. *Delete account* (press twice) makes the site forget you and your settings.

## Account, friends and chats

Signing in is optional — without it everything else works as before.

- **Sign in with GitHub** (in *Social*): GitHub’s sign-in page opens in your regular browser; confirm there, then press *Sign in* on Arcade’s page — its code should match the one in the panel. If signing in through the browser doesn’t work, use *Sign in with a code*: Arcade shows a code, you enter it on GitHub’s page. Arcade learns only your GitHub profile name and picture — no email, no access to repositories.
- **Sync.** Your language, keys, notifications, panel size, what to do with the game when the agent signals, the Desktop browser options, your topics, Twitch channels, favorites, folded and hidden sections and Flappy Arcade best become the same on all your computers. Your own games, the browser and the graphics mode stay per computer.
- **@handle.** Take your GitHub name in one click or make up your own: 4 to 32 characters — Latin letters, digits and `_`. You can change it up to 5 times a day.
- **Friends.** Add a friend by their exact @handle: they accept the request on their side, and you appear in each other's lists. There are no suggestions as you type, so nobody can browse who is on Arcade. Declining and removing are silent.
- **Online and game invitations.** While the Arcade menu is open, your friends see you as *online*, and you see them; to stay unseen, turn off *Show friends that I am online* on the *Friends* screen. *Invite* next to a friend offers the online games: a board game opens a private room for two, a Doom game its lobby. The game opens for you at once; your friend gets a notification and *Accept* at the top of the menu, and the invitation is valid for 10 minutes. You can invite where online games open in a browser — the built-in one in Desktop or a browser window.
- **Chats.** One-on-one with a friend, groups of friends, or a group with all your friends in one press. Write right in the Arcade panel or open the chats page on the site. Your own message can be edited or deleted from the ⋮ menu next to it; on the site, a right click opens the same menu. Messages are stored on Arcade's site and are not encrypted — don't write passwords or keys there.
- **Avatars and message notifications.** Pick one of 24 ready-made avatars in *Account* — chats only show it; without one, the first letter of your @handle. A group’s owner picks its picture from the same 24. Your GitHub picture is never shown to others. When a friend writes, a card pops up in the bottom left on top of all windows (Windows) or a system notification appears (macOS, Linux); a click on the card opens that chat.
- **Sign out** stops syncing on this computer; **Delete account** (press twice) makes the site forget you and your settings.

## The catalog

| Tab | What's inside |
|---|---|
| **NES (Dendy)** | 28 homebrew games — platformers, puzzles, shooters, racing: Thwaite, Nova the Squirrel, Super Uwol, Lala the Magical and more |
| **Sega** | 11 Mega Drive games: Miniplanets, Tank Battle, Battle 4Tris, Pong and more |
| **Master System** | 4 games: Balloon Master, SkyHaul, Food Fighter, Escape from Monster Dimension |
| **PlayStation** | Hello Pong |
| **Games → Arcade games** | Flappy Arcade — Arcade's own one-button game: plays right in the panel and in the Arcade window; the course of the day is the same for everyone, your best score is kept |
| **Games → Shooters** | Freedoom Phase 1 and 2 (free Doom replacements), FreeDM deathmatch, Blasphemer (free Heretic replacement), BlasphDM deathmatch, OpenArena — arena shooter on the Quake III engine against bots (GPL-2.0) |
| **Games → Racing** | HexGL — futuristic anti-gravity racing |
| **Games → Strategy** | OpenTTD — transport tycoon (GPL-2.0); Micropolis — the open-source code of the classic 1989 city builder, your city is saved in the browser (micropolisJS, GPL-3.0 with additional terms and the Micropolis Public Name License); Warzone 2100 — real-time strategy with a campaign and skirmish against the computer, you design your own units, saves stay in the browser (GPL-2.0-or-later) |
| **Games → Adventures** | Four free classic 90s adventures in ScummVM (GPL-3.0-or-later): Beneath a Steel Sky, Flight of the Amazon Queen, Lure of the Temptress and Nippon Safes, Inc. — freeware game data with permission to redistribute; save at any moment with F5 |
| **Games → Board games** | Chess — against people or the computer (Stockfish, levels 1–10), online with clocks; Go on 9×9, 13×13 and 19×19 boards; Russian draughts, Reversi; *Resign* in all of them |
| **Books** | Public-domain classics in 30 languages — you pick the language (it starts with the interface language). Sections are the same for every language: Popular, Fiction, Poetry, Drama, Adventure, Detective stories and more; search by title or author. The list comes from Project Gutenberg and Wikisource on demand — Arcade keeps no books of its own; a book you open stays in *My books* in your browser. The bookmark is set automatically: open a book again and you're back where you stopped. Your own EPUB, FB2 and TXT open in the Arcade window too |
| **Audiobooks** | LibriVox recordings in the same languages and sections, with search: listen online straight from archive.org, or download a book to your browser to listen offline. The player in the Arcade window remembers the chapter, the place and the speed; your own MP3, M4A, M4B, OGG and Opus files open there too and stay in your browser |
| **Articles** | Fresh articles from 106 curated English-language blogs and publications — Simon Willison, InfoQ, The Cloudflare Blog, Ars Technica, Krebs on Security and more |
| **Podcasts** | Fresh episodes of 65 English-language podcasts — Software Engineering Daily, Security Now, Talk Python To Me, Darknet Diaries and more; an episode remembers where you stopped |
| **YouTube** | Fresh videos from 153 curated channels across 24 directions, from AI, web and DevOps to science, space and retro computing |
| **Twitch** | *My channels* — any Twitch channel by name or link, live ones first; *Live now* and *Full catalog* — 26 curated English-language channels, no 18+ channels; no sign-up needed |

Each game's card links to its license and source code.

**Topics.** Articles, Podcasts and YouTube start with topics: Haiku suggests three about what the agent is working on, plus *Launches and keynotes*. Under *Your own topic* you can type what you want to watch, read or listen to, in any language; your last five topics stay as *My topics* tiles.

## Online play

- **Consoles.** Two-player games on NES, Sega, Master System and PlayStation have an **Online** button: create a room or join someone's. Inputs are synchronised frame by frame through Arcade's server.
- **Doom.** **FreeDM** and **BlasphDM** are deathmatch lobbies with 5-minute rounds for up to four players; **Freedoom** and **Blasphemer** have co-op via **Online**. Newcomers wait for the next round — the engine doesn't allow joining a match in progress.
- **Board games.** *Find an opponent*, *Invite a friend* by link, or *Against the computer*. The game is stored on the server: make a move, go back to your agent, open the link later — the board is where you left it. Signed in with an @handle, your opponent sees it next to your colour.
- **Who's waiting.** Once a minute Arcade checks whether anyone is waiting for a partner and shows it in Claude Code — for example *“play? Waiting online: FreeDM (1)”* — with a **Join** button in the menu.

## Your own games

- **`/arcade-add <file>`** adds a NES, Mega Drive or Master System ROM (up to 4 MB). The plugin keeps a copy in `~/.claude/arcade` and never uploads it.
- **PlayStation discs and Doom WADs** (for example a `doom.wad` you own) — in the Arcade window: **Open your own file**. They stay in that browser only.

Only add files you have the rights to.

## Settings

Open **Settings** in the *More* section of the `/arcade` menu:

- **Main menu sections** — show or hide any section except *More*; a hidden section is gone from the menu entirely until you bring it back here. The same choice is offered the first time you open Arcade.
- **Language** — one of 13 (also right in the menu: 🌐).
- **Open games** — here in the panel, in a browser window, or in a specific browser; in Claude Desktop — in Claude's built-in browser or in a browser window.
- **Graphics** (terminal) — pixels in terminals that show images (kitty, Ghostty, Rio), text blocks everywhere.
- **Panel size** — normal or full width.
- **When the agent finishes** — banner and keep playing, pause with a banner, or straight back to the agent.
- **When the agent asks for permission** — the same three options.
- **When the browser opens** (Claude Desktop) — close the Arcade menu so the browser gets the full height, or keep the menu above it.
- **Agent finished while you watch** (Claude Desktop) — close the tab Arcade opened for a video, a stream, TikTok, an article or an episode, so the chat with Claude is in front of you again, or just let you know.
- **Notifications while playing in the window.**
- **Message notifications** — a card in the bottom left when a friend writes in a chat (a system notification on macOS and Linux).
- **A session is waiting for permission or a reply** and **A session finished its turn** — a toast in the Arcade pane about the other sessions on this computer, and a system notification about any of them (see [Agents](#agents)); the first is on by default, the second off.
- **System notification about sessions** — that notification itself, seen even when Claude Code is minimized; on by default.
- **Sound for session notifications** — *waiting for you* and *finished* sound different; on by default.
- **Volume and sounds** — how loud those sounds are, from 10 to 100%, and which sound plays for *waiting for you* and for *finished the turn*: the default one, one of five made for Arcade, a system sound, or a `.wav` or `.mp3` file of up to 5 MB that you put in `~/.claude/arcade/sounds` (on macOS also `.aiff` and `.m4a`); *Open folder* opens that folder. *Play* lets you hear your choice. A sound plays for at most 10 seconds; if a file is gone or won't play, the default sound plays instead. *Repeat “waiting for you”*, off by default, plays it again every 5, 10, 30 or 60 seconds while the session waits, at most 10 times, and stops when you answer or hide the session; on Windows the card also comes back if it went away by itself, and closing the card stops the repeat. *Sound for session notifications* still turns them all off.
- **Claude usage limit at 80 and 90%** — a toast in the Arcade pane when a limit window reaches 80% and 90% (see [Usage](#usage)); on by default. The same switch covers the toast when, at the current pace, a window will run out in under 20 minutes.
- **Phone notifications** — when a Claude Code session has been waiting for your answer for more than 2 minutes, Arcade's site sends a notification to your phone: *Session “api” is waiting for you*. The same when a board queue finishes or stops and you have been away for 2 minutes: *Queue on board “Sprint” finished, cards done: 2* or *Queue on board “Sprint” stopped: Claude usage limit until 14:30*; if you stopped it yourself, nothing is sent. It carries only the session or board name, how many cards were done or why the queue stopped — no question text, card titles or code — comes at most once every 5 minutes and 30 times a day, and only one session on the computer sends it. *Connect a phone* shows a one-time code: open the site's `/push` page in the phone's browser and enter it there, with no sign-in on the phone. Android Chrome works as is; on iPhone, add that page to the Home Screen first and enter the code there (iOS 16.4 or later). Tapping the notification opens that page; you can't answer from the phone. It needs signing in with GitHub on the computer and is off by default. *Send from this computer* turns it on or off for one computer, *Turn off on all phones* forgets every phone, and the `/push` page turns off that phone.
- **Key test and key remapping** (terminal).
- **Terms and privacy** — the site's Terms of Use and Privacy Policy, opened in your usual browser.

## What the plugin does on your computer

Arcade runs inside Claude Code with the access Claude Code gives plugins. All of its code is in this repository, and `claude plugin validate ./mod` lists every event it hooks and every call it makes. In short:

- **The agent's tools.** Arcade sees when a tool starts and finishes and when the agent asks for permission — that's how it knows when to show its banner. To notice a permission request, it asks Claude Code how it would decide on the agent's call: that check runs nothing and opens no dialog. Arcade never changes or blocks the agent's tool calls and approves none of them itself. Its own tools, `mcp__arcade__notes` (changes only the notebook and deletes nothing) and `mcp__arcade__calendar` (changes only the calendar), and opening a game in Desktop's built-in browser go through Claude Code's usual permission check like any other call, so Claude Code may ask you before Claude uses them. Your allow and deny rules apply as they are. To let Claude use the notebook and the calendar without asking, add `mcp__arcade__notes` and `mcp__arcade__calendar` to `permissions.allow` in `~/.claude/settings.json`; Arcade never writes that setting itself.
- **Interrupting the agent.** Only in Claude Desktop, when you open something in the built-in browser while the agent is working: Desktop doesn't let a plugin open the browser by itself. Arcade waits for the current tool to finish (after 10 seconds it cuts it off, but it waits as long as a permission prompt is on screen), interrupts the agent and asks Claude to open the page and get back to work. To avoid this, choose a browser window in *Settings → Open games*.
- **Your conversation.** For topics, Haiku in your own session gets the end of the conversation, a few thousand characters; this counts toward your Claude usage. Arcade's site never sees the conversation. Arcade types into the prompt box or submits it only when you ask — for example *Give to Claude* in the notebook, the next card of a *Queue for Claude* you started, or the task of an event set with *Give to Claude*, at its time — or to open a page as described above. When a turn ends, the start of Claude's reply, up to about 160 characters, goes into the session's small file in `~/.claude/arcade/agents` for *Agents* and *Today*, on this computer only; no model is called for it.
- **Usage.** After every turn and every half minute, Arcade asks Claude Code for its own reading of limits, context and cost — what the status line shows. It costs nothing and doesn't count toward your Claude usage.
- **Programs it runs.** Your browser for the Arcade window (on Windows with its own profile in `%LOCALAPPDATA%\claude-arcade`); your usual browser for a link — TikTok outside Desktop, signing in with GitHub, an app's page linked from the notebook, *Support the project*, *Terms and privacy* (PowerShell `Start-Process` on Windows, `open` on macOS, `xdg-open` on Linux, only for web addresses on https); notifications, calendar reminders, session notifications and the card for a new chat message among them — PowerShell on Windows, `osascript` on macOS, `notify-send` on Linux; the system clipboard for *Copy* in Desktop — PowerShell `Set-Clipboard` on Windows, `pbcopy` on macOS, `wl-copy`, `xclip` or `xsel` on Linux, with the text on standard input; a check of which browsers are installed (Windows) or which OS this is (`uname`). Also read-only `git` (`rev-parse`, `status` and `diff --numstat`) in each session's own folder, when it starts and at the end of each turn, for *Agents*; and for a card's *Review*, read-only `git` (`rev-parse`, `status`, `diff` and `log`) in the session's folder when the card goes to Claude and when it reaches the last column. And the *Check between cards* command you set on a board, in the session's folder, when a queue card reaches the last column. For the sounds of session notifications and *Play* in *Volume and sounds*: PowerShell on Windows, `afplay` on macOS, `paplay` on Linux (stopped by `timeout` after 10 seconds), with the sound file as an argument or in an environment variable; for *Open folder* there: `explorer.exe` on Windows, `open` on macOS, `xdg-open` on Linux.
- **Files.** It writes only into `~/.claude/arcade`: the ROMs you add with `/arcade-add`, as `roms/<sha256>.b64`; each session's small mark for *Agents* and *Usage*, `agents/s<N>.json`, and the answers sent from *Agents*, `agents/a<N>.json`; the *Not now* delay of the “play?” banner, `ask-later.json`, and which launch of Claude Code is the current one, `ask-later-run.json`; the details of a card's *Review* — file names, diffs and commit subjects — `review/r<N>.json`, for the last 40 cards. None of them is a build, start-up, settings or instructions file, and nothing runs them. It reads only the file you name to `/arcade-add`, these files and its own, and — for a card's *Review* — the files in the session's folder that had already changed when the card went to Claude (up to 256 KB each), so that only later changes count. Settings, the notebook, the calendar and favorites live in Claude Code's plugin storage. It also reads the sound files you put in `~/.claude/arcade/sounds` and, on Windows, the list of sounds in `C:\Windows\Media`; if `~/.claude/arcade/sounds` doesn't exist yet, *Open folder* creates it with a `README.txt` inside — a note on which files to put there.
- **Environment variables.** It reads `HOME` or `USERPROFILE`, `LANG`, `LC_ALL`, `LC_MESSAGES`, `LOCALAPPDATA`, `OS` and `WINDIR`, and changes none.
- **Network.** The plugin itself talks only to Arcade's site (`agent-arcade.fefaodessa.workers.dev`), the RSS feeds of YouTube channels and the feeds of the blogs and podcasts it shows — their list comes from Arcade's site, with a copy in the plugin. Pictures in the Desktop panel, such as Twitch avatars, load straight from those services. Games, books and videos are loaded by the page you open in the browser.

## Notes for the plugin directory review

The Claude plugin directory's automatic check holds some of Arcade's code for a person to look at. Each point below says what that code does; the section above says the same for users.

- **Files it writes** (`laterSet`, the marks of *Agents*, `addMine`, `openSoundFolder`, `rvSave`). Only the files listed under *Files* above, all in `~/.claude/arcade`. `ask-later.json` holds when the *Not now* delay of the “play?” banner ends — `{ v, until }`, or `{ v, launch }` for “until Claude restarts”; `ask-later-run.json` holds which launch of Claude Code is the current one — `{ v, id, at }`. `sounds/README.txt` is a plain-text note for you, written only when *Open folder* creates `~/.claude/arcade/sounds`; Arcade doesn't read it back. `review/r<N>.json` holds one card's *Review* — `{ v, id, at, files, more, commits }`: the changed files with their diffs and the commit subjects — and is read back only to show that review. None of these files is read by Claude Code or any other program.
- **Tools it calls itself** (`desktopCall`). Only Claude Desktop's built-in browser — `mcp__Claude_Browser__tabs_context`, `navigate`, `tabs_select`, `preview_start` and `tabs_close` — and `mcp__ccd_view__show_pane`, to show a game or page you opened from Arcade in that browser, or to close the tab Arcade opened if you chose that in *Settings*. Each call follows your press or that setting, carries a consent text saying so, and goes through Claude Code's usual permission check. Arcade calls no shell, agent or other tool.
- **Prompts it submits** (`askClaude`, `giveClaude`). `askClaude` sends “Open in the built-in browser: <address>” with the address of the page you chose to open; when it had to interrupt the agent for that, it adds “Then get back to the work you were doing before”, and, if a tool was cut off, a line asking Claude to check what it managed to do. Everything else Arcade sends or types into the prompt box is what you gave Claude yourself: a notebook page, a board, a prompt template, a card of a *Queue for Claude* you started, the output of *Check between cards*, a card you returned with *Return with a comment*, with your comment, the task of an event set with *Give to Claude*.
- **Programs it starts** (`windowCommand`, `openUrlCommand`, `notifyCommand`, `popupCommand`, `soundPreviewCommand`, `openSoundFolder`, `clipboardCommand`, the browser check, `uname`, `git`). The list and the reasons are under *Programs it runs* above. Each command is fixed text in `hooks/browsers.js`, `hooks/popup.js` and `hooks/register.js`; addresses and texts go as separate arguments, in environment variables or on standard input, never pasted into a command string. A sound file's path goes the same way — in an environment variable on Windows, as an argument on macOS and Linux — and the Windows player plays a `.wav` or `.mp3` file only if it is up to 5 MB and lies in a folder named `sounds`; otherwise it plays the standard Windows sound. The only command Arcade doesn't write itself is the one you type into a board's *Check between cards*.
- **Network** (`fetchWithin`, `accountFetch`). Hosts: Arcade's site, `https://www.youtube.com/feeds/videos.xml` and the blog and podcast feeds from the list above. To Arcade's site go requests for its lists (catalog, channels, feeds, books, Twitch, game rooms) and, when you use them, your account, synced settings, favorites, friends, chats, shared boards and bug reports, and, with phone notifications on, a request for a pairing code and the name of a session that's waiting for you or of a board whose queue finished or stopped (with the number of cards done or a stop reason from a fixed list), with the session key in the `Authorization` header; for *Your own topic*, a short English search query written by Haiku. Feeds get plain GET requests. What comes back is shown in the pane: Arcade calls tools, starts programs and sends prompts only for the reasons listed above, never because a reply asked for it.
- **The permission hook** (`classic.PermissionRequest`). It decides nothing: it copies the tool name, its input and the permission mode to show “waiting for permission” in *Agents* and the banner, and passes the event on unchanged (`passOn(askEvent)`).
- **Telemetry** (`telemetry.log` with `{ to: 'collector' }`). It reads only `tool_decision` rows — their permission mode and tool use id — to clear “waiting for permission” once a call is decided. It stores and sends nothing and returns `next(e)` unchanged.
- **`prompt.submit`.** It only notes that a prompt is a background task's notification, so the timer and the “play?” banner treat it as the same turn, and returns `next(e)` unchanged.
- **`prompt.compose`.** Only in a session whose folder you marked a notebook page for (see *Project notes* above), it adds one section last — `arcade:project-notes`, scope `session` — with the page's title, id and text, up to 8,000 characters, and leaves the other sections as they are. The text is taken at the session's first prompt and stays the same until the session ends. With no mark, and in `bare` mode, it returns what `next(e)` gave, unchanged.
- **`command.run`** (`/arcade`, `/arcade-add`). These answer Arcade's own two commands: `/arcade` opens the Arcade pane, `/arcade-add <path>` copies the ROM you name into `~/.claude/arcade/roms` and adds it to *My games*. The `{}` they return only means the command is handled; they don't touch permissions, the permission mode or any setting.
- **Tools and commands it adds.** `mcp__arcade__notes` and `mcp__arcade__calendar` (see *The agent's tools* above), `/arcade` and `/arcade-add`.
- **`hooks/vendor/jsnes.mjs`.** The minified ES module build of [JSNES](https://github.com/bfirsh/jsnes) 2.1.0, the NES emulator, Apache-2.0 (`third_party/jsnes/LICENSE.txt`). Changes: the identifier `$` renamed to `Q_`, a license comment on the first line, and one control byte written as `\x1a`. Its reflective `constructor.JSON_PROPERTIES` lists the fields the emulator saves and loads for a save state.
- **Data that looks encoded** (`hooks/roms/*.mjs`). Three free NES games as base64 — robotfindskitten (zlib), Concentration Room and Thwaite (GPL-3.0); each file names its source commit, and the sources and licenses are in `third_party/`.
- **Archives** (`third_party/*/*-src.tar.gz`). Those games' source code, shipped as their licenses ask. The plugin's code never opens them.
- **`.claude-plugin/icon.png`.** The plugin's icon, a plain PNG; `docs/README.ru.md` only mentions it. Nothing runs it.
- **The credential.** The only one is the Arcade session key you get by signing in with GitHub on Arcade's site. It is kept in Claude Code's plugin storage and sent only to Arcade's site, as a Bearer header. Arcade never sees your GitHub token. Signing in is optional: without it, everything but the account features works.
- **`hooks/account.js`.** Plain JavaScript that `hooks/register.js` imports: it builds the sign-in and account requests and checks the site's replies. It makes no calls of its own.
- **The name.** Arcade for Claude Code is not affiliated with Arcade.dev or `arcadeai-labs`.

## Privacy

The site's [Privacy Policy](https://agent-arcade.fefaodessa.workers.dev/privacy) and [Terms of Use](https://agent-arcade.fefaodessa.workers.dev/terms) have the details; in the plugin they are under *Settings → Terms and privacy*. In short:

- No ads, no analytics, no tracking. Games that came with analytics had it removed (see each game's `NOTICE`).
- Your own ROMs, WADs, books and audiobook files never leave your machine or browser.
- Book and audiobook lists and Project Gutenberg books come through Arcade's site, which fetches them from Project Gutenberg, Wikisource and archive.org and keeps them only in Cloudflare's cache — lists for six hours, a book for a week. Wikisource pages and LibriVox recordings the window loads straight from those sites.
- Online play goes through Arcade's server on Cloudflare: messages are relayed between players in a room and not stored — except moves of board games, which are kept so you can come back; a game untouched for a month is deleted.
- Topics are suggested by Haiku in your own Claude Code session; Arcade's site never sees your conversation — only a short English search query when you use *Your own topic*. An article's address goes after `#`, so it never reaches Arcade's server.
- A search for *Your own topic* goes through YouTube API Services, and videos play in YouTube's own player, so the [YouTube Terms of Service](https://www.youtube.com/t/terms) and the [Google Privacy Policy](https://policies.google.com/privacy) apply too. Haiku in your own session picks up to six videos from their titles and short descriptions; Arcade's site keeps search results in a shared cache for a day.
- Signed in, the site keeps your synced settings, favorites, @handle, friends, chats and shared boards, and game invitations for 10 minutes. Who is online it holds only in memory, for a minute and a half. The session key goes only to Arcade's site.
- Phone notifications, if you turn them on, carry only the name of the session that's waiting or of the board whose queue finished or stopped, with how many cards were done or why it stopped (from a short fixed list: usage limit, error, failed check, card not in the last column, board deleted) — never the question text, card titles, code or file names. Arcade's site sends them encrypted through your phone browser's push service (Google, Apple, Mozilla or Microsoft), which sees the time but not the text. For each phone, at most 5, the site keeps the push subscription its browser created and when it was connected, plus today's count and the last time for the limits, until you turn it off.
- The notebook and the calendar stay on your computer. Shared boards are stored on Arcade's site and are not encrypted, like chats. Pages go to Notion or another app only when you ask, through your own Claude connectors; tracker issues and comments too — Arcade never talks to GitHub, Linear, Jira or other trackers itself.
- A page marked as project notes goes only into the prompt of new Claude Code sessions in its folder — to Claude, like anything you type there. Which folder has which page, and the copy each session got, are kept in Claude Code's plugin storage on this computer; they aren't synced and never go to Arcade's site. The page's title also goes into the session's file for *Agents*.
- *Agents* sees your other sessions through small files in `~/.claude/arcade/agents` — each session's folder, state and card, the text of the question or permission request it's waiting on, with the command, and its context, cost and limit windows. Answers sent from *Agents* go next to them. They stay on this computer and never go to Arcade's site; on a shared board your friends see only “taken by @handle”, as before. In a git folder, a session's file also holds its branch and the names of changed files with line counts — read by git in that session's own folder and sent nowhere; Arcade never commits, reverts or stashes anything. The same files hold the start of Claude's last reply in each session, taken as is without a model; it stays on this computer too.
- A card's *Review* — the names of changed files, line counts, diffs and commit subjects — stays on this computer: the counts in Claude Code's plugin storage, the diffs in `~/.claude/arcade/review` for the last 40 cards. None of it goes to Arcade's site; on a shared board others see only ✓ or ↩ and the comment you wrote.
- A bug report carries your text, the Arcade version, where it is open, the interface language and the OS — nothing else; without signing in it goes unsigned, and the site keeps no address.
- Some games can reach the internet only when you ask them to — for example OpenTTD's optional survey and its *Online Content* button.

## Platforms and status

Arcade is in **beta**: the features are in place, and work goes on in the details — see the [changelog](https://github.com/ArbakovMaxim/agent-arcade/blob/main/CHANGELOG.md).

- Checked live on Windows, macOS and Linux.
- Works in the terminal, in VS Code and in Claude Desktop.

## Licenses

- **Games:** every game has its own free license (MIT, GPL, BSD, Apache, Creative Commons and others) — the license text and source live next to the game and are linked from its card.
- **Books and audiobooks:** public domain; Arcade does not store them — books come from Project Gutenberg and Wikisource, recordings from LibriVox (archive.org), at the moment you open them.
- **Emulators and engines:** JSNES (Apache-2.0), EmulatorJS (GPL-3.0) with its cores, PrBoom (GPL-2.0), doom-wasm by Cloudflare and Chocolate Doom/Heretic (GPL-2.0), OpenTTD (GPL-2.0), micropolisJS (GPL-3.0 with additional terms), ScummVM (GPL-3.0-or-later), Stockfish (GPL-3.0) — the chess computer. The Genesis Plus GX core used for Sega and Master System is for non-commercial use only.
- **Inside the plugin:** the JSNES 2.1.0 emulator (Apache-2.0) and three NES homebrew games for playing offline — *Thwaite* and *Concentration Room* by Damian Yerrick (GPL-3.0-or-later) and *robotfindskitten* by Damian Yerrick after Leonard Richardson's game (zlib). The games are stored as data in `mod/hooks/roms/`; their source code (`.tar.gz`) and license texts are in `mod/third_party/`.
- **Arcade's own code** (the plugin and the site) — **GNU AGPL-3.0** ([LICENSE](https://github.com/ArbakovMaxim/agent-arcade/blob/main/LICENSE)), © 2026 Max Arbakov. You are free to use, study and change it. If you distribute a modified version — or run it as an online service for other people — you must publish your full source code under the same license and keep the copyright notices. Third-party components keep their own licenses. The Arcade logo, which is also the plugin icon, is not covered by this license: it may be used only to refer to the Arcade project.

## Support the project

Arcade is free. If it makes your waits more fun, you can buy the project a coffee — entirely voluntary: **[ko-fi.com/agentarcade](https://ko-fi.com/agentarcade)**. The same link is at the bottom of the `/arcade` menu (*☕ Support the project*) and in the Arcade window. Nothing in Arcade depends on it, and it never interrupts a game.

## Feedback

Found a bug? The quickest way is right in Arcade: **More → 🐞 Report a bug**. Describe what broke, and the report goes straight to the author of Arcade with the version, the surface, the language and the OS.

You can also open an [issue](https://github.com/ArbakovMaxim/agent-arcade/issues) — for bugs and for ideas. Please mention your OS, your Claude Code surface (terminal, VS Code or Desktop) and the game.

Pull requests are welcome. By sending one you agree that your contribution is licensed under AGPL-3.0 and that the author may also offer Arcade under other terms (for example, a commercial license).

## Author

Arcade is made by Max Arbakov — [Luar web studio](https://www.luar.it.com/en): websites, mobile apps and CRM systems.

## For developers

```
mod/     the Claude Code plugin (hooks, panel UI, tests)
site/    the website on Cloudflare Workers: catalog, Arcade window, network rooms, accounts, friends, chats, bug reports
tools/   build helpers: translations, heretic-wasm
.github/ GitHub Actions that build doom-wasm, heretic-wasm, OpenTTD and ScummVM for the browser
```

- Run the plugin from the repository: `claude --plugin-dir ./mod`
- Plugin tests: `claude plugin validate ./mod`, then `claude plugin test` in `mod/`
- Site tests: `npm test` in `site/`; build: `node build.mjs`; deploy happens automatically from `main` via Cloudflare Workers Builds.
- Work happens in `main`, and pull requests go there too. The default branch `plugin` is a copy of `main` without `site/` that a GitHub Action updates on every push: the plugin marketplace downloads it instead of the whole repository.
- Translations: `node tools/i18n/collect.mjs`, then `node tools/i18n/check.mjs` — see [tools/i18n/README.md](https://github.com/ArbakovMaxim/agent-arcade/blob/main/tools/i18n/README.md).

Detailed documentation (in Russian): [mod/docs/README.ru.md](https://github.com/ArbakovMaxim/agent-arcade/blob/main/mod/docs/README.ru.md) — the plugin, [site/README.md](https://github.com/ArbakovMaxim/agent-arcade/blob/main/site/README.md) — the site, adding games and network play.
