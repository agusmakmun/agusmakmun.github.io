---
layout: post
title:  "Set up 9router locally in 2 minutes and use it with Claude Code (with token saver)"
date:   2026-12-16 12:00:00 +0700
categories: [ai, claude-code, devops, tools]
---

9router is a local router that sits between Claude Code and your model provider. Once it runs, you point Claude Code at it with a few env vars, and you get extras like token saving on top.

Total time: about 2 minutes.

### 1. Install and run

```bash
npm install -g 9router
9router
```

When prompted, **select your browser**, then follow the **local setup** flow.

Full quick start: <https://github.com/decolua/9router#-quick-start>

### 2. Connect Claude as a provider

Open the dashboard:

<http://localhost:20128/dashboard/providers>

Select **Claude**, then click **Connect**.

### 3. Point Claude Code at 9router

Add this to `~/.zshrc` (or `~/.bashrc`):

```bash
export ANTHROPIC_BASE_URL="http://localhost:20128/v1"
export ANTHROPIC_AUTH_TOKEN="sk-xxx"
export ANTHROPIC_API_KEY="" # must be empty, otherwise it conflicts with the Anthropic login
export ANTHROPIC_DEFAULT_OPUS_MODEL="cc/claude-opus-5-5"
export ANTHROPIC_DEFAULT_SONNET_MODEL="cc/claude-sonnet-5-5"
export ANTHROPIC_DEFAULT_HAIKU_MODEL="cc/claude-haiku-5-5"
```

Replace `sk-xxx` with the key shown in your 9router dashboard.

Reload your shell:

```bash
source ~/.zshrc   # or: source ~/.bashrc
```

### 4. Use it

```bash
claude
```

Claude Code now routes all requests through 9router.

### 5. Turn on Token Saver

For token savings, open <http://localhost:20128/dashboard/token-saver> and enable at least these:


| Option | What it does |
|---|---|
| **Compress tool output** (RTK) | `git`/`grep`/`ls`/`tree`/logs output gets 60-90% fewer input tokens |
| **Compress LLM output** (Caveman) | Terse-style system prompt, ~65% fewer output tokens (up to 87%). Levels: Lite / Full / Ultra |
| **Lazy senior dev** (Ponytail) | Biases the model toward minimal code: YAGNI, reuse stdlib, deletion over addition |
| **Compress context** (Headroom) | Compresses prompts via `/v1/compress` before routing. Optional, needs a separate install (see below) |

Start with **Full** on Caveman and Ponytail.

#### Do I need to install RTK, Headroom, Caveman, Ponytail?

- **RTK, Caveman, Ponytail:** nothing to install. They are built into 9router, just flip the toggle.
- **Headroom:** optional, runs as its own local service (needs Python and pip):

  ```bash
  pip install "headroom-ai[proxy]"
  headroom proxy --port 8787
  ```

  Keep that terminal running. In the Token Saver page, the Headroom row should stop saying "Not installed" and use `http://localhost:8787`. If Headroom is down, 9router sends the original request unchanged, so nothing breaks.

- **RTK CLI (optional, separate):** the standalone `rtk` command is a different thing from the 9router toggle. Install it only if you want local tracking with `rtk gain`:

  ```bash
  brew install rtk-ai/tap/rtk
  rtk init -g   # installs the Claude Code hook, then restart claude
  rtk gain      # shows tokens saved
  ```

  Without `rtk init -g`, `rtk gain` shows "No tracking data yet". Don't run both RTK paths at once, or the same output may be compressed twice.

### 6. Disable it (back to normal Claude Code)

Remove or comment out the exports in `~/.zshrc` / `~/.bashrc`, then clear them from the current shell:

```bash
unset ANTHROPIC_BASE_URL ANTHROPIC_AUTH_TOKEN ANTHROPIC_API_KEY ANTHROPIC_DEFAULT_OPUS_MODEL ANTHROPIC_DEFAULT_SONNET_MODEL ANTHROPIC_DEFAULT_HAIKU_MODEL
source ~/.zshrc   # or: source ~/.bashrc
```

Then run `claude` again. It uses your normal Anthropic login.

### Troubleshooting

- **Auth conflict or login prompt:** make sure `ANTHROPIC_API_KEY` is set to an empty string, not unset to a real key.
- **Connection refused:** `9router` must be running (port `20128`).
- **Env vars not applied:** run `source ~/.zshrc` or open a new terminal.

### References

- [9router quick start](https://github.com/decolua/9router#-quick-start)
- [RTK (Rust Token Killer)](https://github.com/rtk-ai/rtk)
- [9router on npm](https://www.npmjs.com/package/9router)
- [RTK install docs](https://www.rtk-ai.app/docs/getting-started/installation/)
- [Headroom](https://github.com/headroomlabs-ai/headroom)
- [Caveman](https://github.com/JuliusBrussee/caveman)
- [Ponytail](https://github.com/DietrichGebert/ponytail)
