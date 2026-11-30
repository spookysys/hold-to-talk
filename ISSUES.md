# Open issues

## Focus can change after window restoration

The daemon retains a destination for each dictation. The GNOME extension
restores that window and confirms its focus before the key helper requests paste.
A focus change between confirmation and key delivery can still redirect text.
The design accepts this: no supported GNOME 50 operation that delivers text to
one chosen window was found, and restoration reduces the problem.
A browser tab or field change within the same window is not detected.

See [window restoration](docs/focus-safe-insertion.md) for the implementation,
source findings, and remaining checks. When restoration fails, the text stays in
the clipboard and the caption shows the reason. On the real keyboard, a paste
into the window that had the focus works. Focus changes during a dictation and
Firefox are not checked yet.

## Applications do not confirm paste delivery

Paste operations run in sequence. Each queued dictation keeps its own
destination and paste request.
The key helper confirms command completion, not receipt by the focused application.
`voice/output.py::insert` waits one second before another dictation can replace
its clipboard text. Automatic restoration does not remove the text.

An application stalled beyond that interval could read a later dictation instead.
A delivery confirmation from the application would be needed to remove this
assumption. Test GTK, Qt, browsers, and terminals with delayed clipboard reads
on Wayland. Do not describe keyd command completion as confirmed text delivery.

## Language keys need a hardware check

During a dictation, voice-keys binds Space, Left, and Right in keyd, and the
release drops the bindings. `keys/test-keyd-select.c` runs this through keyd's
real key handling, and `tests/test_keys.py` checks the key helper. On the real
keyboard, Space and the arrows change the language during a dictation. Still to
check on the keyboard: Super+Space before the caption switches the layout;
Space and the arrows reach no application during a dictation; after the
release, Super+Space and Super+arrows work.
A `keyd bind reset` also drops runtime bindings that the user made.

## The hold time is fixed at 300 milliseconds

`hold_ms` in the daemon must equal `overload_tap_timeout` in keyd, so that a
long hold does not open the overview on release. `install-system.sh` accepts only 300 for the keyd value,
so the README does not offer `hold_ms` as a setting. To make the time
adjustable, the installer must read `hold_ms` and compare it with the keyd
configuration.

## The journal keeps recognized texts

The daemon logs each recognized text for `voice history`. `log_text = false`
stops that. The journal cannot delete the entries of one service, so texts that
are already there stay until all archived journal entries are deleted. The
README gives the command. A text store that hold-to-talk owns could be cleared
alone; none exists yet.

## A swapped model is not yet measured

The model stays for `keep_minutes` also when the kernel moves it to swap. The
reason is that compressed swap (zram) comes back faster than a load from disk.
Measure the first dictation after a long pause on the 8 GB laptop: with the
model in swap, and with the model freed. Record both times beside
`keep_minutes` in `voice/daemon.py`.

## No demonstration recording

The README has no recording of a real dictation. A recording must show one
continuous shot of 20 to 30 seconds: the empty destination field, the hold,
the caption, the release, and the inserted text. Rules for it:

- Load the model first, and use a window with no private content.
- Show the real recognition result, also when it has a mistake.
- Do not show a replay or a simulated key event as a live dictation.
- Name the desktop and the application that the recording shows. One recorded
  application is not a test of all applications.
