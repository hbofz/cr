# cr

Run Claude Code over SSH without losing it when the connection drops. Close the lid, the agent keeps working, and you pick it up from the Claude app on your phone or by reconnecting.

`cr` starts `claude` in its own tmux session with Remote Control on, and cleans up sessions you abandon.

## Install

Needs Linux, bash, tmux, jq, and Claude Code logged in with a claude.ai account. With an API key or another provider, sessions still survive, just without Remote Control.

```sh
git clone https://github.com/hbofz/cr ~/.local/share/cr
ln -s ~/.local/share/cr/cr ~/.local/bin/cr
cr install    # cleanup timer (systemd user unit)
```

Then in `~/.bashrc` on the server, after your PATH setup:

```bash
if [ -n "${SSH_CONNECTION:-}" ] && command -v cr >/dev/null; then
  claude() { cr --auto "$@"; }
  if shopt -q login_shell; then cr login; fi
fi
```

For zsh, use `[[ -o login ]]` instead of `shopt -q login_shell`.

## Use

Type `claude` as usual. Over SSH, interactive sessions open in cr. `-p`, subcommands, pipes and scripts run plain claude, and nothing changes off SSH.

| | |
|---|---|
| Ctrl-Z | back to your shell, the session keeps running |
| `cr a` | reattach |
| `cr ls` | list sessions |
| `command claude` | skip cr |

Your environment and SSH agent come along, and when Claude exits you see its last screen. `cr --help` has the rest.

## Cleanup

Every 10 minutes, `cr reap` kills sessions that are detached, have been idle or waiting for 2 hours, run no commands, and haven't changed on screen. `claude --resume` brings the conversation back. To change the limit, `systemctl --user edit cr-reap.service`:

```ini
[Service]
Environment=CR_IDLE_LIMIT=3600
```

## Tips

- **Dead connections look attached** for about two hours, which delays cleanup. `ClientAliveInterval 60` in `sshd_config` fixes that. `cr a` takes over either way.
- **Ghostty:** set `shell-integration-features = ssh-terminfo` so the server knows your terminal.
- **WSL2:** cr can't outlive the WSL VM. Set `instanceIdleTimeout=-1` in `.wslconfig` (plus `vmIdleTimeout=-1` on Windows 11) and start WSL at boot.
- **`env VAR=... claude`** skips the shell function. Use `f() ( export VAR=...; claude "$@" )`.
- Hold Shift to select text. Claude's Ctrl-B needs Ctrl-B twice.

## Tests

`./test.sh` runs cr against a fake `claude` on a private tmux server. Tested on Debian 13 (tmux 3.5a, Claude Code 2.1.332); the tmux setup also on Ubuntu 22.04 and 24.04.
