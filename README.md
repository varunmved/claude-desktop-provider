# claude-desktop-provider

A small CLI to switch Claude Desktop's third-party inference gateway target —
e.g. between a local model and OpenRouter — without clicking through the app's
Developer Mode settings every time.

## Why this is safe to run

- **No credentials ever pass through this repo.** The script never reads,
  stores, or transmits an API key. It only copies a config directory that
  Claude Desktop itself already wrote to your machine, after you configured
  it once through the app's own UI.
- **Your saved profiles live outside the repo**, in `~/.claude-desktop-profiles`,
  which is *not* tracked by git. That directory does contain your API keys
  (whatever you entered into Claude Desktop's Gateway config), so don't move
  it into this folder or otherwise commit it. `.gitignore` here is a backstop,
  not a substitute for keeping it out.
- **No network calls.** Everything is local file copies plus quitting/
  relaunching the Claude Desktop app via `osascript`/`open`.
- Profile names are restricted to `[a-zA-Z0-9_-]` to keep path handling
  boring and predictable.

## Setup (once per target, via the app UI)

1. Claude Desktop → Help → Troubleshooting → Enable Developer Mode
2. Developer → Configure Third-Party Inference → Connection: Gateway
3. Enter the base URL / API key for the target, Apply Changes, restart the
   app, choose "Continue with Gateway", confirm it actually works
4. Quit Claude Desktop, then: `./claude-provider save <name>`
5. Reconfigure the UI for the next target and repeat step 4 with a new name

## Install on PATH (optional)

Symlink it into a directory already on your `PATH` so you can run
`claude-provider` from anywhere instead of `./claude-provider`:

```
ln -sf "$(pwd)/claude-provider" ~/.local/bin/claude-provider
```

`~/.local/bin` is on `PATH` by default on most setups; add it in your shell
rc file if it isn't. Using a symlink (not a copy) means `git pull` picks up
script updates automatically, everywhere it's invoked from.

## Usage

```
./claude-provider save <name>   # snapshot the currently-applied gateway config
./claude-provider use <name>    # restore a saved snapshot and restart the app
./claude-provider list          # list saved snapshots
./claude-provider off           # clear the local gateway config entirely
```

Going back to plain Anthropic (claude.ai sign-in) doesn't need this tool at
all — that's a separate app data directory. Just launch Claude Desktop and
pick "Continue with Claude.ai" at the start screen. If that option isn't
showing, run `./claude-provider off`.

## How it works

Claude Desktop's Developer Mode UI writes gateway settings into
`~/Library/Application Support/Claude-3p/configLibrary/`. That format is
undocumented and could change between app releases, so this script doesn't
try to reproduce it. Instead it treats the directory as a black box: let the
app write valid files via its own UI, then snapshot/restore that directory
on command. Only `configLibrary` is swapped — chat history, skills, and MCP
connectors configured in Gateway mode persist across `use` calls.

## Platform

macOS only, as written (uses `osascript` to quit the app). Adapting to
Windows/Linux mainly means swapping the config path and the quit/relaunch
commands.

## License

MIT — see [LICENSE](LICENSE).
