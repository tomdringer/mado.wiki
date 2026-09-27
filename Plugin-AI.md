# AI Plugin

A built-in Claude Code panel. Runs an embedded AI assistant directly in the sidebar — no browser, no switching apps.

![AI plugin](images/ai.png)

---

## Setup

The AI panel ships with Mado. To activate it, open `~/.config/mado/config.toml` and add:

```toml
[[plugins]]
id       = "ai"
command  = "mado-claude"
kind     = "pixel"
icon     = "\uF086"
position = "top-right"
```

The `mado-claude` binary is included in the Mado app bundle — no separate install needed.

You will need an Anthropic API key:

```sh
export ANTHROPIC_API_KEY="sk-ant-..."
```

Add this to your shell profile (`~/.zshrc`, `~/.bashrc`, etc.) so it is available in all Mado panes.

---

## Usage

Type in the panel and press `Return` to send a message. The panel supports full keyboard input including special characters, arrow keys, and Ctrl combinations.

| Action | How |
|--------|-----|
| Send message | `Return` |
| New line | `Shift+Return` |
| Copy response | Click and drag to select, then `Cmd+C` |
| Paste | `Cmd+V` |
| Interrupt | `Ctrl+C` |

---

## FAQ

**The panel is blank after adding the config.**
Restart Mado after editing `config.toml`. If it remains blank, check that `ANTHROPIC_API_KEY` is set in your shell environment (`echo $ANTHROPIC_API_KEY`).

**Can I use a different AI CLI?**
Yes — replace `command = "mado-claude"` with any terminal-based AI tool. Use `kind = ""` (PTY mode) for CLI tools that run in a terminal:
```toml
[[plugins]]
id      = "ai"
command = "/usr/local/bin/sgpt"
kind    = ""
icon    = "\uF086"
position = "top-right"
```

**Is my API key stored anywhere by Mado?**
No. Mado passes the key through the environment variable — it is never read or stored by Mado itself.

**How do I change the panel size?**
Adjust `top_right_panel_width` in `config.toml`. Changes apply immediately on save:
```toml
top_right_panel_width = 700.0
```
