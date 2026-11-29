---
title: "Configurar atualização sem senha"
date: 2026-11-29
originalDate: 2026-11-19
updatedDate: 2026-11-29
platform: "chatgpt"
sourceUrl: "https://chatgpt.com/c/6aff03f0-c9a8-83ea-aa76-7d0249ed483c"
sourceId: "6aff03f0-c9a8-83ea-aa76-7d0249ed483c"
messageCount: 10
tags:
  - "ChatGPT"
url: "https://chatgpt.com/c/6aff03f0-c9a8-83ea-aa76-7d0249ed483c"
projectName: ""
---
## You
`2026-11-29 17:35` | `id:261129-1735` ^261129-173503

Thinking about creating a utility script that (in the current tmux session) creates a new pane (unfocused) to the left and runs the update script there. At the end of the script the pane would either:

1. persist, allowing further usage
2. go to a "press any key to close pane" state, waiting to capture any input in that pane to close it
3. auto close it when the script finishes

The above options should be choseable by a cli flag for the script

---

## ChatGPT
`2026-11-29 17:35` | `id:261129-1735` ^261129-173512

I like this idea. It's a very natural use case for tmux, and you can implement all three behaviors with a relatively small Bash script.

Fortunately, tmux already provides almost everything we need:

- `split-window -h`: creates a side-by-side pane.
- `-b`: places the new pane **before** the current pane (to its left).
- `-d`: creates the pane without focusing it.
- `-c "#{pane_current_path}"`: starts the new pane in the current pane's working directory.

I'd build this as a standalone utility, perhaps called `tmux-update`.

## 1. Proposed CLI

I'd use three mutually exclusive flags:

| Command | Behavior |
|---|---|
| `tmux-update -p` | Keep the pane open with an interactive shell after updating |
| `tmux-update -w` | Wait for a keypress, then close the pane |
| `tmux-update -c` | Close the pane automatically when updating finishes |

I'd make `-w` the default. This way, you can see the update output and errors before the pane disappears.

## 2. Implementation

Here's how I'd implement it. One useful design decision: the same script handles both creating the pane and executing the update inside it. We don't need a separate worker script.

Create `~/.local/bin/tmux-update`:
```bash
#!/usr/bin/env bash

# The update command to execute inside the new pane.
UPDATE_CMD="${UPDATE_CMD:-$HOME/.local/bin/update}"

# Internal worker mode: this script is running inside the new pane.
if [[ "${1:-}" == "--_worker" ]]; then
 mode="$2"

 echo "Starting system update..."
 echo

 "$UPDATE_CMD"
 status=$?

 echo
 if [[ $status -eq 0 ]]; then
 echo "Update completed successfully."
 else
 echo "Update failed (exit code: $status)."
 fi

 case "$mode" in
 persist)
 echo
 echo "Starting interactive shell..."
 exec "${SHELL:-/bin/bash}" -il
 ;;
 wait)
 echo
 read -r -n 1 -s -p "Press any key to close this pane..."
 echo
 ;;
 close)
 ;;
 esac

 exit "$status"
fi

# Normal mode: parse CLI arguments.
mode="wait"

while [[ $# -gt 0 ]]; do
 case "$1" in
 -p|--persist)
 mode="persist"
 ;;
 -w|--wait)
 mode="wait"
 ;;
 -c|--close)
 mode="close"
 ;;
 -h|--help)
 echo "Usage: tmux-update [OPTION]"
 echo
 echo "Options:"
 echo " -p, --persist Keep pane open with interactive shell"
 echo " -w, --wait Wait for a keypress before closing (default)"
 echo " -c, --close Close pane automatically"
 echo " -h, --help Show this help"
 exit 0
 ;;
 *)
 echo "Unknown option: $1"
 exit 1
 ;;
 esac
 shift
done

# Make sure we're running inside tmux.
if [[ -z "${TMUX:-}" ]]; then
 echo "Error: This command must be run inside a tmux session."
 exit 1
fi

# Resolve this script's absolute path.
SCRIPT_PATH="$(readlink -f -- "${BASH_SOURCE[0]}")"

# Safely construct the command passed to tmux.
printf -v PANE_COMMAND '%q ' "$SCRIPT_PATH" --_worker "$mode"

# Create an unfocused pane to the left of the current pane.
tmux split-window \
 -h \
 -b \
 -d \
 -c "#{pane_current_path}" \
 "$PANE_COMMAND"
```

Make it executable:

```bash
chmod +x ~/.local/bin/tmux-update
```

I'm assuming your previous user-level update wrapper is located at `~/.local/bin/update`. If it's somewhere else, just change `UPDATE_CMD` at the beginning of the script.

## 3. Usage

<box border radius="lg" gap={3} padding={3}>
 <box gap={1}>
 **Default: wait for keypress**

 ```bash
 tmux-update
 ```

 <badge color="success">Default behavior</badge>
 <text color="secondary" size="sm">The pane displays the update output and waits for a keypress before closing.</text>
 </box>
 <divider color="subtle"/>
 <box gap={1}>
 **Persist**

 ```bash
 tmux-update -p
 ```

 <text color="secondary" size="sm">After updating, the pane becomes an interactive login shell. You can continue using it normally.</text>
 </box>
 <divider color="subtle"/>
 <box gap={1}>
 **Auto-close**

 ```bash
 tmux-update -c
 ```

 <text color="secondary" size="sm">The pane disappears as soon as the update command finishes.</text>
 </box>
</box>

## 4. A few implementation details worth highlighting

**Why use an internal worker mode?**

The script has two responsibilities:

1. The main process parses arguments and asks tmux to create a pane.
2. The worker process runs inside that pane, executes the update, and handles the chosen closing behavior.

This keeps everything self-contained.

**Why not use `set -e` here?**

You might have noticed that I deliberately omitted it.

That's because we want to capture the update command's exit status:

```bash
"$UPDATE_CMD"
status=$?
```

This lets us display an appropriate success or failure message and still execute the selected pane behavior.

**Why use `-d`?**

This is important for your use case:

```bash
tmux split-window -h -b -d
```

- `-h`: horizontal split (side-by-side panes).
- `-b`: new pane before the current pane (left).
- `-d`: don't switch focus to the newly created pane.

Your original pane remains active throughout.

---

## 5. Possible future improvements

A few ideas I'd consider eventually, but wouldn't implement yet:

- **Custom pane size:** `-s 40%` to control how much space the update pane occupies.
- **Custom command:** `tmux-update -p neofetch` or other commands, instead of always running the update utility.
- **Logging:** Save update output to a log file.
- **Multiple tasks:** Allow running several maintenance commands in the same pane.

For now, I think the implementation above strikes a good balance: simple, self-contained, and easy to extend.

One small detail: if you use `-p`, the interactive shell inherits the pane's current working directory, so you can immediately continue working from where you launched `tmux-update`.