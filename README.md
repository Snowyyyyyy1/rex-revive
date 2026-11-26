# rex-revive

Bring back the coding agents in your [Rex](https://www.superlogical.com/rex) tabs after the Rex server restarts.

Rex restores your sessions, tabs, and splits after a restart, but every tab comes back as an empty shell. rex-revive remembers what ran in each tab and puts it back:

| Running in the tab | After a restart |
| --- | --- |
| Claude Code | Reopens on its conversation: `claude --resume <id>` |
| Codex | Reopens on its conversation: `codex resume <id>` |
| pi | Reopens on its session: `pi --session <id>` |
| Gemini CLI | Reopens on its session: `gemini --resume <id>` |
| Droid | Reopens on its session: `droid --resume <id>` |
| Amp | Reopens on its thread: `amp threads continue <T-id>` |
| Cursor Agent | Reopens on its chat: `cursor-agent --resume <id>` |
| opencode | Reopens on its session: `opencode -s <ses_id>` |
| Any other program | Typed at the prompt, not run. Press Enter if you want it. |
| An idle shell | Left alone |

Chats come back in the same tab and split, in the same folder, with their options such as `--model`. Any number of chats can share one folder: each one comes back on its own conversation.

## Install

```sh
git clone https://github.com/Snowyyyyyy1/rex-revive
cd rex-revive
./install.sh --add-to-config --pi
```

- `--add-to-config` loads the command palette actions from Rex's `init.lua`.
- `--pi` installs a small pi extension (see [pi](#pi)). Leave it out if you don't use pi.
- `--gemini`, `--droid`, `--amp`, and `--opencode` do the same for Gemini CLI, Droid, Amp, and opencode (see [Gemini CLI, Droid, Amp, and opencode](#gemini-cli-droid-amp-and-opencode)). Leave out the ones you don't use. Once installed, each is kept up to date by a plain `./install.sh`.
- `--no-service` copies the files without starting the watcher.

Without `--add-to-config` and the `require` line, the question after a restart can't be shown, and every chat comes back on its own.

The installer copies rex-revive to `~/Library/Application Support/rex-revive/app` (macOS) or `~/.local/share/rex-revive` (Linux) and starts it as a login service: a launchd agent, or a systemd user service. Run `./install.sh` again to update.

Requirements: Rex with a recent Lua API (control API revision 17 or later for the questions, such as **Choose Chats to Reopen…**), and `lsof`.

**The log** (macOS: `~/Library/Logs/rex-revive.log`; Linux: `journalctl --user -u rex-revive`) has a line for each restore, each closed chat, and each reopened one, and says why the watcher stopped. An `Error: interrupted` line is the watcher being stopped: the line after it says by what.

## Using it

There is nothing to do day to day. rex-revive saves what runs in each tab a few seconds after any change, and at least once a minute.

When the Rex server starts again, every chat comes back in its tab. If you turned the question on (below), the Rex app first asks **Rex restarted · Reopen chats**. Each row shows the chat's title and how long ago it was active, the most recently active first. Every chat is ticked, except one idle for more than two weeks. Other programs, such as `npm run dev`, are listed after the chats, marked "typed, not run": they come back typed at the prompt, waiting for Return. Untick what you don't want, then press **⌘↩** or click **Reopen**. If you close the question, or don't answer within a minute, or no Rex app is open, everything comes back, and a notification such as "Reopened 6 chats." says so. Rex has no way for a script to show a notice inside the app, so that notification is the system's. With no chats to reopen, there is no question: programs come back on their own.

The question is off by default: every chat comes back without asking, because Rex 0.1.0-preview.25 and later resume the agents that report themselves (Claude Code, through the hook `rex skill setup` installs), and a question would list chats that are already back. To be asked, choose **Choose What Happens After a Restart…** in the command palette, or run `rex do "$S" mode=settings ask=true` (see below). The setting stays through updates.

**Titles.** Claude Code: your rename (`/rename`), else Claude's own title, else your first prompt. Codex: the thread's name, else your first prompt; this needs `sqlite3`, which macOS has. pi keeps no title, so it's your first prompt.

**Closed chats.** Close a tab with a chat in it, or quit the agent, and rex-revive remembers the chat: the last 20, newest first. So does a chat you leave unticked after a restart. Press **⇧⌘T** to reopen the chat closed last, in the session you're in and the chat's folder. It comes back in its own tab if its agent quit there, in its old place if it was one pane of a split, else in a new tab. Press it again for the one before. Rex has no default for ⇧⌘T, and rex-revive binds it only when your `init.lua` doesn't bind it before `require("rex_revive")`. To give the key back, add `rex.unbind("shift+cmd+t", "revive_reopen_last")` after that line.

From the command palette (search for "revive"):

- **Choose Chats to Reopen…** lists the saved chats that aren't open, recent ones ticked, and reopens the ones you tick.
- **Reopen a Closed Chat…** lists the closed chats and reopens the one you pick, as ⇧⌘T does.
- **Reopen the Last Closed Chat** (⇧⌘T) reopens the chat closed last.
- **Reopen Chats and Programs in Their Tabs** brings back everything at once.
- **Save Open Chats and Programs Now** saves right away.
- **Preview What a Restart Brings Back…** lists every tab a restart would bring back and the command it would type there; a chat rex-revive can't identify shows as "typed, not run". Pick one to show its tab.
- **Reopen Chats from an Earlier Save…** lists earlier saves, then the chats of the one you pick that aren't open now, and reopens the ones you tick, each in its own session. rex-revive copies a save into its history every half hour at most, only when something changed, and keeps the last 48.
- **Choose What Happens After a Restart…** asks which chats to reopen after a restart, or reopens them all.

From a terminal:

```sh
S="$HOME/Library/Application Support/rex-revive/app/revive.lua"   # Linux: ~/.local/share/rex-revive/revive.lua

rex do "$S" mode=status                      # what is saved, and the last restore
rex do "$S" mode=save                        # save now
rex do "$S" mode=restore dry_run=true        # show what a restore would type
rex do "$S" mode=restore                     # bring back what isn't running
rex do "$S" mode=restore only=claude:ID      # bring back just these chats (agent:id, comma separated)
rex do "$S" mode=restore programs=false      # chats only, no other programs
rex do "$S" mode=choices                     # the chats a restore would bring back, as JSON
rex do "$S" mode=closed                      # the closed chats, newest first, as JSON
rex do "$S" mode=reopen                      # the chat closed last (key=agent:ID for another; session=ID
                                             #   for the session, else the chat's own)
rex do "$S" mode=settings ask=true           # ask which chats to reopen after a restart (ask=false, the default: reopen every chat)
```

## How it works

Rex keeps each tab's block ID across a restart. rex-revive records, per block, what runs in it, and after a restart types the right command into the same block.

**Which conversation is a chat on?**

- **Claude Code** writes `~/.claude/sessions/<pid>.json` for each running chat, with its session ID.
- **pi** writes nothing of the kind and hides its command line, so the extension (`install.sh --pi`) writes `~/.pi/agent/rex-revive/<pid>.json` the same way, with pi's options.
- **Codex** holds its session file, `~/.codex/sessions/…/rollout-…-<id>.jsonl`, open while it runs.
- **Gemini CLI** and **Droid** do neither, so a SessionStart hook (`install.sh --gemini`, `--droid`) writes `~/.gemini/rex-revive/<pid>.json` or `~/.factory/rex-revive/<pid>.json`.
- **Amp** does neither either, so a plugin (`install.sh --amp`) writes `~/.local/share/amp/rex-revive/<pid>.json`.
- **opencode** keeps all sessions in one database, so a TUI plugin (`install.sh --opencode`) writes `~/.local/share/opencode/rex-revive/<pid>.json` with the session the TUI shows.
- **Cursor Agent** holds its chat's store open, `~/.cursor/chats/…/<id>/store.db`, from the chat's first message on. It needs nothing installed.
- Failing those, the session named on the command line (`--resume <id>`, `-r <id>`, `resume <id>`, `--session <id>`, `threads continue <T-id>`, `-s <ses_id>`).

A pid can be reused, so a pid record only counts when its start time matches the process's own. A chat whose conversation isn't certain comes back typed, not run.

**Safety**

- It only types into a tab that sits at an idle shell. A busy tab is left alone.
- It never opens a chat twice: not if it already runs in a Rex tab, and not if it runs anywhere else on the machine.
- It restores once per server start. Running it again on the same server only saves.
- Programs other than chats are typed, never run.
- A save older than 30 days is never restored on its own.
- `dry_run=true` shows what a restore would do, without doing it.

## pi

pi hides which session it is on: it keeps no file open and blanks its command line. Without the extension, rex-revive sees that a tab runs pi, but not which session, so pi comes back typed as `pi`, not resumed.

The extension is about 50 lines ([integrations/pi-rex-revive.ts](integrations/pi-rex-revive.ts)). It writes one small JSON file per running pi and removes it when pi quits. It makes no network calls and prints nothing. pi chats started before you install it aren't covered.

## Gemini CLI, Droid, Amp, and opencode

Like pi, none of them shows which session a running agent is on: they keep no file open and write no record of their own.

- **Gemini CLI and Droid** run hooks from `settings.json` (`~/.gemini/settings.json`, `~/.factory/settings.json`). `install.sh --gemini` and `--droid` add one SessionStart hook, [integrations/agent-hook.sh](integrations/agent-hook.sh), next to any hooks you have. They back up the file first (`settings.json.rex-revive-backup`) and need `jq`. The hook runs on start, `/resume`, and `/clear`, finds the agent among its parent processes, and writes its pid, session ID, and start time.
- **Amp** loads plugins from `~/.config/amp/plugins`. `install.sh --amp` copies [integrations/amp-rex-revive.ts](integrations/amp-rex-revive.ts) there. It writes amp's pid and thread ID when a session starts and when the thread changes, and removes the file when amp quits. amp runs plugins in a child process, so the plugin records its parent, the amp in your tab. Amp marks its plugin API as experimental.
- **opencode** loads a TUI plugin from each folder in `~/.config/opencode/plugins` that holds a `tui.js`. `install.sh --opencode` copies [integrations/opencode-rex-revive.js](integrations/opencode-rex-revive.js) to `plugins/rex-revive/tui.js`. Every second it checks which session the TUI shows (a subagent's session counts as the one that started it) and writes the TUI's pid and that session's ID; on the home screen, and when opencode quits, it removes the file. Checked against opencode 2.3.2.

None of them makes network calls or prints anything. Chats started before you install them aren't covered. `./uninstall.sh` removes the hooks and the plugins.

Titles: Gemini CLI's first prompt; Amp's thread title, else its first prompt; Droid's session title; Cursor Agent's first prompt (its own chat name stays "New Agent"); opencode's session title. The last two need `sqlite3`.

## Limits

- A chat that was in the middle of a reply reopens, but the reply in progress is gone.
- Only this machine's tabs are saved. For a remote Rex server, install rex-revive on that machine.
- A chat that you moved out of Rex, or that ran elsewhere while Rex restarted, isn't brought into Rex: its tab is an idle shell now, and the saves say so.
- On macOS, `ps` gives a command line as one string, so an option value with a space in it (`--add-dir "My Projects"`) is cut at the space when a chat reopens. pi is not affected: its extension records the exact options.
- The saves hold the command line of each program in your tabs, as your shell history does. A secret passed as an argument is saved with it.

## Uninstall

```sh
./uninstall.sh          # stop the service, remove the files and the pi extension; keep the saves
./uninstall.sh --purge  # remove the saves too
```

If you added `require("rex_revive")` to `init.lua`, remove that line too.

## Development

```sh
test/e2e.sh          # unit tests, then end-to-end tests on a throwaway Rex server
test/e2e.sh --unit   # unit tests only
```

The end-to-end test needs Rex, `jq`, `sqlite3`, and a C compiler. It runs its own Rex server on its own socket, with fake agents in a throwaway home folder, and never touches your Rex server or your chats.

## Acknowledgements

The idea comes from [fazxes/rex-durable](https://github.com/fazxes/rex-durable). rex-revive is a separate implementation.

rex-revive is not made by or affiliated with Superlogical.

## License

[MIT](LICENSE)
