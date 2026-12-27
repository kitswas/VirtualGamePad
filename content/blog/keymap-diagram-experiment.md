---
title: "Why the keymap diagram stayed out of the server"
date: 2026-12-26
draft: false
toc: true
description: "An experiment to draw the active keymap over a keyboard, mouse and gamepad: portable USB HID bindings, layout-aware keycap legends, and why the server keeps its plain mapping lists."
---

In the PC server, keyboard and mouse bindings live in a list under **Preferences > Keymap**. A list is precise, but it does not show the shape of a profile: which keys are crowded, or where each gamepad control actually lands.

So I tried a diagram. The plan was to render the active keymap profile over a full-size keyboard and mouse diagram above the mapping lists. Clicking a control on the diagram would focus its mapping field, and the field you are editing would highlight on the diagram. The lists would stay the editing surface.

This post is about what the experiment taught, and why the server still ships the plain mapping lists.

## One portable name for a binding

Profiles used to store raw native key codes -- a Windows virtual-key code or a Linux `evdev` code. Those mean nothing on the other platform, and they tie a binding to the platform it was recorded on.

The experiment moved profiles to a new schema that stores USB HID physical usage IDs instead. In the profile file a binding is now a readable token such as `key:0x0004` or `mouse:left`. Old profiles are migrated from their native codes when loaded; the new format keeps reading the old schema.

A HID usage describes a **physical key on the keyboard**, not the character printed on it. Capturing input maps Qt's physical scan or `evdev` codes to the HID usage, and injection maps it back to Linux `evdev` or Windows scan codes. The Windows keyboard injector now sends scan codes directly, so the active layout does not remap physical keys on the way out. One identity works on Windows and Linux, and under any keyboard layout.

That part worked, and it outlived the diagrams.

## The keycap problem

Drawing the keyboard is where things got uncomfortable.

A HID usage tells you _where_ a key is, not _what it types_. On a US QWERTY keyboard, usage `0x04` is the key that types **A**. On AZERTY, the physical key in that position types **Q**. The character comes from the active OS layout, and the diagram has no layout-independent way to know it.

The first version used a fixed reference legend from the USB HID Keyboard/Keypad page -- the US QWERTY layout -- and drew the action labels over it. This was simple, deterministic and portable. It was also misleading. On AZERTY, QWERTZ or an Indic layout, the reference labels sit on keys that type something else entirely. The screenshot below shows the mismatch between the fixed labels and the active layout. A full-size ANSI/ISO keyboard shape is only an approximation of real hardware too; keyboards vary in ways the diagram cannot promise.

![Mismatch between fixed reference labels and the active layout](../../static/assets/VGP_Keymap_Experiment_Mismatch.png)

_Mismatch between fixed/reference labels and the active layout._

The next try asked the OS for the legend of each physical key:

- **Windows** can translate a scan code into a key name (`GetKeyNameTextW`), but that returned English key names rather than the active layout's characters. The working version used `MapVirtualKeyExW` and `ToUnicodeEx` with the flag that reads layout characters without changing dead-key state. That matters: a hover or a repaint must not change what the next keystroke does.
- **Linux** can do the same with `libxkbcommon`, but only as an optional dependency. Users without it fall back to built-in labels, so the diagram is either a new packaging requirement or different on different installs.

Legends were resolved once when the diagram was created instead of on every paint. That kept painting cheap, so I added refresh hooks for locale, input-method and application-activation changes. Even then the labels could go stale when the layout changed while the settings window was open, and they could disagree with the display names saved in the profile, which are user data, not a live view of the OS.

Indic layouts and IMEs made the gap obvious. After switching Windows to Bengali, even the OS's own virtual keyboard shows layout- or IME-specific legends; there is no single, tidy character to paint on each keycap.

![Windows virtual keyboard after switching to Bengali](../../static/assets/VGP-Keymap-Experiment-Bengali-OS.png)

_Windows virtual keyboard after switching to Bengali; keycap legends are layout/IME-specific._

Once the lookup used the active layout's characters, it worked for AZERTY, Bengali and Hindi too:

![Keyboard diagram with layout-aware keycap legends on AZERTY](../../static/assets/VGP-Keymap-Experiment-AZERTY.png)

_Layout-aware keycap legends on AZERTY._

![Keyboard diagram with layout-aware keycap legends on Bengali](../../static/assets/VGP-Keymap-Experiment-Bengali.png)

_Keyboard diagram with Bengali keycap legends._

![Keyboard diagram with layout-aware keycap legends on Hindi](../../static/assets/VGP-Keymap-Experiment-Hindi.png)

_Keyboard diagram with Hindi keycap legends._

Dropping the OS lookup again and going back to the fixed HID reference legends only brought the mismatch back. We could keep making the diagram more accurate, but by then the keyboard was clearly the wrong thing to draw.

## The gamepad detour

Look at what the diagram is for. A keycap legend describes the keyboard already sitting in front of you. The new information -- the thing you came to Preferences to check -- is which **gamepad control** is mapped to which keyboard or mouse output. The keycap legends competed with the action labels drawn on top of them, crowding out the actual answer.

A gamepad has fixed geometry. An Xbox-style controller is the same shape on every platform, so there is no OS layout to query and no keycap legend to keep in sync. That made a gamepad diagram look like the right experiment, so I prototyped three layouts inspired by modern emulator controller settings:

- **Split** -- compact grouped mapping fields on the left, a clean controller diagram on the right that highlights whichever field has focus.
- **Surround** -- mapping fields arranged around a centered controller diagram, with triggers above and View/Menu below.
- **Diagram-first** -- a large controller with mapping labels overlaid directly on it, and compact fields underneath.

![Prototype A: grouped mapping fields left, clean gamepad diagram right](../../static/assets/VGP-Keymap-Prototype-Split.png)

_Prototype A -- Split: grouped fields beside a clean diagram._

![Prototype B: mapping fields surrounding a centered gamepad diagram](../../static/assets/VGP-Keymap-Prototype-Surround.png)

_Prototype B -- Surround: fields frame the diagram._

![Prototype C: large gamepad diagram with mapping labels on top, fields below](../../static/assets/VGP-Keymap-Prototype-Diagram-First.png)

_Prototype C -- Diagram-first: mapping labels overlaid on the controller._

The new UI looked good. It also made the maintenance cost obvious:

- The controller needs its own artwork, renderer dependency and theme handling.
- Each control needs a geometry and hit-test region, and labels need fitting, elision and placement rules that survive window resizing.
- Selection and focus have to stay in sync in both directions across 24 bindings, and every new binding or profile feature now has a second representation to keep updated.
- The plain mapping fields already tell you the same values in a compact, accessible, native form.

Is the new UI cool? Yes. Is it a maintenance nightmare? Also yes. For a one-maintainer app, a diagram is a second interface to maintain on top of the real one. I shelved the gamepad diagram as well and removed the diagram code from the server. The prototype stays in the git history as a design artifact, not in the shipped application.

## Full circle: layout-aware labels without the diagram

Removing the diagram did not remove the label problem. Profiles at that point still stored a display name next to each binding token, captured from whatever layout was active when the binding was recorded. Load that profile on another machine or layout and the list lies: the stored name describes the old layout, not the key it is bound to now.

The fix removed display names from profiles entirely. Profiles store only portable tokens (`key:0x...`, `mouse:...`), and Preferences derives the label when it opens or a key is captured:

- **Windows** reads the active layout's characters with `MapVirtualKeyExW` and `ToUnicodeEx` -- the same lookup the diagram needed -- using the flag that does not disturb dead-key state. Named keys use `GetKeyNameTextW`.
- **Linux** uses `libxkbcommon` when available; without it Preferences falls back to built-in labels.
- Older profile display-name sections are ignored and dropped on the next save.

So the layout-aware lookup came back after all, but as plain text in the mapping fields, not as painted keycaps. There is no geometry, hit-testing or repaint refresh hooks; labels are resolved only when Preferences opens or a key is captured.

## Keepers

The experiment was not wasted, but the useful result was smaller than the diagrams:

- The portable HID binding identity stayed. Profiles use schema v2 tokens (`key:0x...`, `mouse:...`), migrate older native-code profiles on load, and no longer store display names.
- Preferences labels keys using the active OS layout: Windows queries the layout directly; Linux uses `libxkbcommon` when available and falls back to built-in labels. Only the plain mapping fields need it.
- Thumbstick buttons are labelled **L3** and **R3**. The press gesture belongs to the mobile client; the server only maps the binding.
- The server keeps the plain tabbed mapping lists under **Preferences > Keymap**. No diagram geometry, hit testing or extra renderer dependency ships. The prototype stays in git history.

The lesson I am taking away: a HID usage is a good identity for a **binding**, but it is not a portable description of what a key **types**. A stored label is data from one layout; resolve it at display time instead. And a prototype that looks impressive is not automatically worth its upkeep: the mapping list needed the layout-aware labels, not a diagram.
