# magpie

```
  [Pica]  magpie  v1.0.0

          Remembers everything you copy.
          Press a key combo to paste
          something from earlier.
```

**magpie remembers everything you copy, so you can paste it again later.** Copied a link an hour
ago, then copied something else? Press **⌃⌥V** (control + option + V) in any app, type a word,
press Enter, and it's back on your clipboard.

Pica the magpie keeps the shiny things. Passwords are skipped, and nothing ever leaves your computer.

## Get it

With [pca](https://github.com/dpatel7-dev/Project-CLI-Access): open pca, pick **magpie**, press **I**. Or:

```sh
curl -fsSL https://djp7.pythonanywhere.com/magpie/install.sh | sh
```

Then start it once:

```sh
magpie on
```

That's it. From now on magpie keeps what you copy, also after you restart. It needs no
administrator and changes no settings on your Mac except its own key combo.

## Using it

| To | Do this |
| --- | --- |
| Paste something from earlier | Click the **magpie in the menu bar** (top right of the screen), or press **⌃⌥V** in any app. The side panel slides in at the right. Type to find it, **Enter** copies it, then **⌘V**. |
| Pick one of the first nine | **⌘1** … **⌘9** in the panel |
| Do more with one | Click it once (or use the arrows): Copy, Copy changed… (with a preview of each), Pin, Name it, Open, To my devices, Forget |
| See everything | `magpie app` (or open **Magpie** from Spotlight): search, filters, pictures, pins |
| In Terminal | `magpie`: type to find, arrows to choose, Enter copies it. Or `magpie copy 3`, `magpie list homework` |
| Something doesn't work | `magpie doctor` checks every part |
| Keep something forever | ★ in the window, ⌘P in the picker, or `magpie pin 3`. Give it a name: ⋯ › *Give it a name* |
| Change it as you copy it | ⋯ › *Copy it as*: a link without trackers, tidy spaces, UPPERCASE, one line, sorted lines, pretty JSON… or `magpie copy 2 --as url` |
| Copy several at once | click them in the window, then *Copy them together* |
| Send it to your phone | ⋯ › *Send to my other devices* (needs [pigeon](https://github.com/dpatel7-dev/pigeon)) |
| Stop for a while | *Pause for 30 min* in the window, or `magpie pause 1h` |
| Forget things | 🗑 in the window, `magpie forget 3`, or `magpie forget all` (pinned things stay) |

### The side panel and the key combo

The panel is a small floating strip of Apple's frosted glass at the right of the screen. It doesn't
take over: the app you were using stays the active one, and you can leave the panel open while you
work. Esc closes it.

`magpie on` puts a magpie in the menu bar; clicking it always opens the panel. It also claims
**⌃⌥V** for the whole Mac (macOS lets apps do that without any permission). Change it with
`magpie key cmd+shift+b`. If another app already uses that combo, `magpie doctor` says so.

There's also a spare: a macOS "service" with the same key combo, in **System Settings › Keyboard ›
Keyboard Shortcuts › Services › General › Magpie: pick something you copied**.

### On Windows

`magpie on` starts magpie when you sign in (no window, no administrator) and puts a **magpie by the
clock**, at the bottom right of the screen (if you can't see it, it's under the **^** arrow; you can
drag it out). Click it, or press **Ctrl+Alt+V** in any app, and the side panel opens at the right of
the screen: type to find something, **Enter** copies it, then **Ctrl+V** pastes. Press the combo again
(or Esc) to hide it. Change the combo with `magpie key ctrl+alt+b`; `magpie doctor` says if another
app already has it.

The panel is an Edge (or Chrome, or Brave) app window that stays at the side, with no taskbar button.
`magpie off` stops it all; `magpie uninstall` removes it.

## What's kept, and what isn't

- **Never read:** anything a password manager marks as secret (1Password, Bitwarden, Apple's
  Passwords and others mark what they copy), and anything copied in those apps.
- **Not kept:** things that look like a password, an API key, a sign-in token, a private key or a
  card number. You can see how many were skipped at the bottom of the window.
- **Kept:** the last 500 things (change it in settings), plus everything pinned. Repeats move to the
  top. Text over 200 KB is kept cut short.
- **Where:** `~/.magpie`, readable by you only. Pictures are PNG files in `~/.magpie/images`.

magpie's window is a page served only to this computer (127.0.0.1) at a secret address, so other
websites can't read your history.

## How it works

A small JavaScript-for-Automation program (macOS's own scripting, nothing to install) checks the
clipboard's change counter a few times a second, which costs next to nothing, and tells magpie what
was copied and from which app. The side panel is another small one: a floating panel with a web view
inside, and the menu bar icon. magpie's full window opens in Chrome, Edge or Brave as an app window if
you have one. On Windows a small PowerShell helper does the same job: it asks Windows for the
clipboard's change number, so it only reads the clipboard when something new was copied, notes
which app was in front, and skips copies that apps mark as private. On Linux magpie checks the
clipboard every second while it's running (`magpie app`).

No dependencies: just Node.js 18+.

```sh
npm test
```

MIT licensed.
