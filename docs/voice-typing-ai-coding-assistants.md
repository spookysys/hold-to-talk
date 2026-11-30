# Voice typing for AI coding assistants on Linux

Use hold-to-talk to dictate a prompt into an AI coding assistant on Linux Wayland.
Hold the left Super key, speak, and release to paste the recognized text.
Speech recognition runs on your computer, without an API key or speech service.

This is useful when a prompt needs more explanation than code: describe a bug,
explain the intended behavior, or ask for a review. You can speak the explanation
and type exact names afterward.

[hold-to-talk is open source](https://github.com/spookysys/hold-to-talk).
It provides local speech-to-text and push-to-talk voice input through the clipboard.
It does not require an integration with a particular AI assistant.

## Set up voice input

Follow the [installation guide](../README.md#install). It lists the dependencies,
key mapping, and two installation commands. Read its first paragraphs:
the system installer runs a patched keyd through a service override.

The tested setup is GNOME 50 Wayland (Fedora 44). Automatic window restoration
requires the included GNOME extension. Other desktops need manual pasting.
The author uses hold-to-talk every day with Claude Code in a terminal. Other
assistants are not tested one by one. The one requirement is that Shift+Insert
pastes in the application that you use.

After installation, check the service:

```sh
voice status
```

On the first use, the caption shows a loading bar while you speak. The text
appears when the model is ready, a few seconds later.

## Dictate a prompt

Open a new prompt in your coding assistant. Hold the left Super key and speak,
then release it. hold-to-talk restores the original window before requesting paste.

For example:

> Please review this change for bugs. Focus on cancellation and error handling.
> Explain any problems before changing the code.

The caption shows the recognized words while you speak. Nothing is inserted
into the prompt until release. hold-to-talk pastes text; it does not press Enter
or submit the prompt for you.

Read the result before sending. Correct names, paths, and code identifiers with
the keyboard. Speech is useful for explaining intent; exact syntax still needs
inspection.

For a planning request, try:

> I want users to cancel an upload without losing the rest of the form.
> Explain how the current upload works, then suggest the smallest change.

For a bug report, try:

> The Save button stays disabled after I change the project name.
> Find the condition that controls it. Explain the cause before editing anything.

These are example prompts, not recorded recognition results or compatibility tests.

## Keep control of the interaction

To cancel a dictation, press Escape while holding Super. The text is not
pasted; it goes to the clipboard. Any other key or a mouse button also cancels,
and still performs its Super shortcut. Shift, Ctrl, and Alt do not cancel.

Use the keyboard to edit the pasted text. Submit the prompt only when you are
satisfied with it. A focus change after restoration can still redirect the paste.
Changing tabs or fields within the same window is not detected.

The dictated text stays in the clipboard and primary selection. The previous
clipboard is not restored. Recognized text also appears in the local systemd
journal, unless you turn that off; see [Privacy](../README.md#privacy).
Local recognition does not change the privacy policy of the AI assistant
where you submit the prompt.

## If it does not paste

Run `voice status` and inspect `voice log`. The log includes recognized text
unless `log_text` is off.
Check the same clipboard shortcut in a normal text editor. If it works there
but not in the assistant, investigate that application's paste behavior.

The model is freed after an idle time. The next dictation loads it again, and
its text appears a few seconds later. The [README](../README.md#settings)
explains the settings, service commands, and update procedure.

Applications do not confirm paste delivery. A stalled application can read a later
clipboard value. See [known limitations](../ISSUES.md) before relying on unattended
input.
