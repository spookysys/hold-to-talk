# hold-to-talk - local voice typing for Linux

**Hold the Super key, speak, and release to insert your words.**

**Your voice never leaves your computer.** Recognition runs on your own CPU.
Nothing is sent to a cloud service, and it works without a network connection.

hold-to-talk is local speech-to-text and push-to-talk dictation for Linux on
Wayland. It types into any window that pastes with Shift+Insert: a terminal with
an AI coding agent such as Claude Code, Codex, OpenCode, or Gemini CLI, an
editor, a browser, a chat window. It needs no plugin for each application.
Before it pastes, it returns to the window where the hold started.

The author uses it with Claude Code in a terminal, on GNOME Wayland
(Fedora 44). German and English are tested. Other applications are not tested
one by one. The one requirement is that Shift+Insert pastes in your
application.

The project is named hold-to-talk. The command is `voice`.

Speech recognition runs locally through
[sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx), using
[Nemotron 3.5 ASR streaming](https://huggingface.co/nvidia/nemotron-3.5-asr-streaming-0.6b).
It needs no API key or speech service.

- See a live caption and microphone level while you speak.
- Keep Super shortcuts: a tap opens the GNOME overview; Super plus another key cancels dictation and keeps the shortcut.
  The text of a canceled dictation goes to the clipboard.
- Insert only after release. The caption never edits your text.
- Keep the speech model in memory for one hour after the last dictation, then free it.

## Privacy

- No audio and no text leaves your computer. Recognition needs no network
  connection; only the installation downloads files.
- Audio is never stored. It goes from the microphone to the model in memory.
- Each recognized text goes to the focused application, to the clipboard and
  the primary selection, and to the systemd journal. `voice history` and
  `voice log` read the journal. The destination application controls what
  happens to the text after insertion.
- To keep the text out of the journal, set `log_text = false` in the
  [settings](#settings) and run `voice restart`. The journal then records only
  that a dictation occurred, and how many characters it had.
- The journal cannot delete the entries of one service. To delete the texts
  that it holds, delete all archived journal entries of the computer:

  ```sh
  sudo journalctl --rotate --vacuum-time=1s
  ```

  This removes the log entries of every service and every user, not only those
  of hold-to-talk.

## Requirements

- **Tested setup:** Fedora 44 with GNOME 50 on Wayland, PipeWire, and systemd.
- **Wayland with XWayland.** The caption is an XWayland window. X11 sessions
  are not supported.
- **GNOME 50** for window restoration, through the included GNOME Shell
  extension. Other Wayland desktops have no restoration yet: hold-to-talk does
  not paste there, and the text stays in the clipboard for a manual paste.
- **[keyd](https://github.com/rvaiya/keyd)**, running as a system service.
  Version 2.6.0 is tested.
- **[uv](https://docs.astral.sh/uv/).** The installer uses it to install the
  program with Python 3.13. uv downloads that Python if it is absent.
- **The system Python** (`/usr/bin/python3`) with PyGObject and Tkinter, for
  the extension setup and the caption.
- **Memory:** about 800 MB while the model is loaded, and 35 to 45 MB while it
  is not.
- **Disk and network:** the installation downloads Python dependencies, the
  keyd source, and a model archive of about 475 MB. The model takes about
  650 MB on disk.
- **Administrator access** for the system part.

## Use

After installation:

1. Focus the field where you want the text.
2. Hold the **left Super key** (usually the Windows key).
3. Speak when the caption box appears, after about 0.3 seconds.
4. Release Super. hold-to-talk restores the original window, then pastes the recognized text.

On the first use, and after the model has unloaded, the caption shows a loading
bar. Speak as usual. The text appears when the model is ready, a few seconds later.

If you speak more than one language, list them in the [settings](#settings).
The caption then shows them, with the chosen one marked. While the caption is
visible, press Space or the arrow keys, still holding Super, to choose another
language. It applies to what you say next; the text so far stays. hold-to-talk
remembers the choice for the next dictation. Before the caption appears,
Super+Space still switches the keyboard layout as usual.

To cancel, press Escape while holding Super. The text is not pasted; it goes
to the clipboard, and the caption says so for 5 seconds.
Any other key or a mouse button also cancels, and still performs its Super
shortcut. Shift, Ctrl, and Alt do not cancel.
A touchpad tap does not count as a mouse button; press the touchpad down.

The microphone starts at key-down. It continues for 0.3 seconds after release
to capture the last syllable. If no words showed before the release, the caption
closes at once; a short word that comes late is still pasted. If earlier text
becomes ready during a new hold, it waits for release before pasting.

Dictation replaces both the clipboard and the primary selection, which some
terminals use. **The dictated text stays there; the old clipboard is not restored.**

### Dictate prompts to AI coding assistants

Use voice input to explain a bug, describe a change, or draft a longer prompt.
Focus your coding assistant's text field, then hold Super and speak.
Check the recognized text before you submit a prompt, especially code
identifiers and commands.

See [Voice typing for AI coding assistants on Linux](docs/voice-typing-ai-coding-assistants.md)
for a complete workflow and example prompts.

## Install

See [Requirements](#requirements) first. The installation has two parts: a
user part, and a system part that needs administrator access.

**Read this before you run the system part.** keyd reads every key that you
type; that is how it remaps keys. The system installer builds keyd 2.6.0 from
the upstream source with one patch, [keys/keyd-guard.patch](keys/keyd-guard.patch).
A systemd override then runs this patched keyd in place of the packaged one.
The patch adds one command that sends the paste shortcut only while Super is
not held. Without it, a new hold could begin between an outside check and the
paste, and the paste would arrive with Super held. The patch is short; read it
before you trust it. `keys/build-keyd.sh` checks the source archive against a
fixed checksum. The packaged keyd and your key mappings stay in place.

### 1. Install the packages

The installers need `pw-record`, `wl-copy`, `gdbus`, `git`, `uv`, a C compiler,
`make`, `curl`, `patch`, `tar`, `bzip2`, and `sha256sum`, and the system Python
with PyGObject and Tkinter. On Fedora:

```sh
sudo dnf install git uv gcc make curl patch tar bzip2 pipewire-utils wl-clipboard python3-gobject python3-tkinter
```

### 2. Install keyd

The installer does not install keyd itself. It needs the keyd service and the
`keyd` group that a keyd installation provides.

keyd is not in Fedora's own repositories. The keyd project names a
[COPR repository](https://copr.fedorainfracloud.org/coprs/alternateved/keyd/)
that a volunteer maintains:

```sh
sudo dnf copr enable alternateved/keyd
sudo dnf install keyd
sudo systemctl enable --now keyd
```

On other distributions, use the distribution's package or build keyd from
source, as the [keyd README](https://github.com/rvaiya/keyd#installation) describes.

### 3. Get the source

```sh
git clone https://github.com/spookysys/hold-to-talk.git
cd hold-to-talk
```

### 4. Check the keyd configuration

The left Super key must activate an `overlay` layer. Add these entries to your
keyboard's existing file under `/etc/keyd/`:

```ini
[global]
overload_tap_timeout = 300

[main]
leftmeta = overload(overlay, leftmeta)

[overlay:M]
```

Merge the entries with existing sections rather than replacing your key mappings.
`:M` preserves Super in shortcuts. The tap timeout must be 300: the installer
accepts no other value, and hold-to-talk waits the same 0.3 seconds.

If no keyd configuration exists, the system installer creates a default file.
If an existing configuration lacks these entries, it stops and prints what to add.

### 5. Install both parts

Run the user installer as your normal user, then the system installer as root:

```sh
./install.sh
pkexec ./install-system.sh "$(id -un)"
voice status
```

If `pkexec` is unavailable, use `sudo ./install-system.sh "$(id -un)"`.
The `voice` command is installed in `~/.local/bin`; include that directory in your `PATH`.

The user installer builds the key helper and the patched keyd, and installs
the program and the model. It also installs and enables the GNOME Shell
extension that restores the window; you do not enable it yourself.
It enables `voice.service`, which starts automatically when you log in.
After the first extension installation or an extension update, log out and back in.
The installer leaves a running daemon in place until that login.
Otherwise, it restarts the service immediately.

The system installer installs the key helper `voice-keys` and the patched keyd,
adds the systemd override, and restarts keyd.
See [the key helper design](keys/README.md) for details and tests.

### 6. Test it

Open a text editor and click in the text. Hold the left Super key, say a
sentence, and release the key. The caption shows a loading bar the first time.
Your sentence appears in the editor a few seconds later.

## Update or restart

To download and install updates, run these commands in your clone:

```sh
git pull --ff-only
./install.sh
pkexec ./install-system.sh "$(id -un)"
```

Update both parts together: the daemon and the key helper use the same paste protocol.
The installers restart affected services, except when the GNOME extension needs
a new login. The user installer prints that requirement.

To reload the **already installed** version or changed settings:

```sh
voice restart
```

Restarting does not download or install updates.

## Commands

| Command | Purpose |
|---|---|
| `voice status` | Show service state, model state, and daemon memory use. |
| `voice start` | Start the user service. |
| `voice stop` | Stop the user service. |
| `voice restart` | Restart the installed program. |
| `voice unload` | Request that the model be freed. |
| `voice log` | Follow local logs, including recognized text. |
| `voice history [N]` | Show the last N dictations, 10 if not given. |
| `voice transcribe FILE.wav` | Test recognition without the keyboard or clipboard. |

The transcription command requires a 16 kHz, mono, 16-bit PCM WAV file.
Run `voice` without arguments to list the commands.

## Settings

Create `~/.config/voice/config.toml` to override the defaults. All settings are optional.
Run `voice restart` after you edit the file.

```toml
languages = ["auto"]       # for example ["en", "de", "nb", "auto"]
threads = 2
keep_minutes = 60
idle_minutes = 60
log_text = true
```

`languages` lists the languages to choose from during a dictation. Codes are two
letters, such as "de", "en", or "nb" for Norwegian Bokmål. "auto" lets the model
guess; it can guess wrong, for example Swedish for Norwegian, and hold-to-talk
cannot show its guess. The [model card](https://huggingface.co/nvidia/nemotron-3.5-asr-streaming-0.6b)
lists the languages and their accuracy. The first entry applies until you
choose another one.
Increasing the thread count is not necessarily faster on a small CPU.

`keep_minutes` and `idle_minutes` decide when the model leaves memory. Both
count from the last dictation.

- For `keep_minutes`, the model stays loaded, also when the kernel moves it to swap.
- After `keep_minutes`, hold-to-talk frees the model when 128 MB or more of the
  daemon is in swap.
- After `idle_minutes`, hold-to-talk frees the model in every case.

With the defaults, the two times are equal: the model stays for one hour, and
then it is freed. To keep the model longer while memory is free, raise
`idle_minutes`. A `keep_minutes` value above `idle_minutes` has no effect.

On a computer with little memory, the kernel can move the idle model to swap
within seconds. The model stays loaded, and `voice status` shows how much of
it is in swap. The text of the next dictation can then come later than usual,
while the kernel brings the model back. With compressed swap (zram), that is
faster than a new load from disk. After the model is freed, the next dictation
shows the loading bar, and its text follows a few seconds later.

`log_text = false` keeps the recognized text out of the journal; see
[Privacy](#privacy). `voice history` then has no new texts to show.

The hold time before a dictation starts is not a setting that you can change.
It must equal keyd's `overload_tap_timeout`, and the system installer accepts
only 300 milliseconds there.

## Limitations

hold-to-talk remembers the window when the daemon receives key-down. Before each
paste, the extension activates that window and confirms its focus. This is a
best-effort check: another focus change after confirmation can still redirect
paste. It does not remember a browser tab, document, or field within the window.

If the window has closed or the extension is unavailable, hold-to-talk does not paste
anywhere else. The text remains in the clipboard, and the caption says why for
5 seconds. A later dictation or copy can replace that clipboard text.

Paste requests run in sequence, with at least one second between them.
Applications do not confirm text delivery; a stalled application can still read a later clipboard value.
See [open issues and outstanding hardware checks](ISSUES.md).

Measurements on an Intel i3-1215U with 8 GB RAM, from November 2026: the daemon
uses 35 to 45 MB while the model is not loaded, and about 800 MB while it is
loaded (822 MB on 2026-11-30, with the part in swap included). Idle CPU use is
0%, and the text is usually inserted 0.4 to 0.6 seconds after the release.
Other computers give other numbers.

## Troubleshooting

- **Nothing happens:** run `voice status`, then `voice log` for diagnostics.
- **The installer rejects the key mapping:** merge the printed entries into your existing keyd configuration, then rerun it.
- **The caption says "log out and back in to restore windows":** GNOME Shell loads a new or updated extension only at login. `voice status` also reports it.
- **The caption says "window changed":** the original window closed or did not take the focus. Paste the text from the clipboard.
- **A dictation is missing or appears twice:** run `voice history` to see your last dictations.
- **The caption works but paste fails:** install both parts again and check the log for key helper errors.
- **`voice` is not found:** check that `~/.local/bin` is in your `PATH`.

## How it works

```text
keyboard -> keyd -> voice-keys -> voice -> clipboard + Shift+Insert
```

keyd handles the keyboard. The key helper `voice-keys` is a system service. It
reports holds, releases, and cancellation events to the daemon. The daemon is
the user service `voice.service`. It streams microphone audio to the local
model and displays captions in a separate process.

The daemon has no access to input devices or `/dev/uinput`.
It uses a GNOME Shell extension to restore the original window.
The extension exposes opaque window tokens, not titles or field contents.
The key helper requests the guarded paste through keyd after release.
See [window restoration](docs/focus-safe-insertion.md) for its remaining race.

## Development

```sh
uv run pytest
```

The tests use simulated recognition and clipboard data, local sockets, and a
fake keyd command. `./keys/build-keyd.sh` also runs upstream keyboard simulations
and tests the guarded command. An isolated GNOME test is available in
`tests/gnome_integration.py`.
Real keyboard and Firefox checks remain necessary.

Bug reports should include your desktop, session type, and reproduction steps.
Remove dictated text from logs before sharing them.

## Uninstall

```sh
gnome-extensions disable hold-to-talk@spookysys.github.io
rm -r ~/.local/share/gnome-shell/extensions/hold-to-talk@spookysys.github.io
systemctl --user disable --now voice.service
rm ~/.config/systemd/user/voice.service
systemctl --user daemon-reload
uv tool uninstall voice
rm -r ~/.local/share/voice
sudo systemctl disable --now "voice-keys@$(id -un).socket"
sudo systemctl stop "voice-keys@$(id -un).service"
sudo rm /usr/local/libexec/voice-keys /etc/systemd/system/voice-keys@.socket /etc/systemd/system/voice-keys@.service
sudo rm /etc/systemd/system/keyd.service.d/voice.conf
sudo systemctl daemon-reload
sudo systemctl restart keyd
sudo rm /usr/local/libexec/voice-keyd
sudo rm -r /usr/local/share/voice
```

These commands restore the packaged keyd. Some data stays until you remove it:

```sh
rm -r ~/.config/voice        # your settings, if you made any
rm -r ~/.local/state/voice   # the language that you chose last
```

The clone holds the build results in `build/` and `keys/voice-keys`; delete
them, or delete the clone. The journal still holds the recognized texts;
[Privacy](#privacy) says how to delete them.

If `/etc/keyd/default.conf` starts with `# Written by hold-to-talk`, remove
that generated file and run `sudo keyd reload`. Keep any configuration you maintained yourself.

## License

MIT. See [LICENSE](LICENSE). Model and dependency licenses apply separately.
