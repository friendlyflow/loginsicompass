# Changelog

## 0.2.7

Built on sicompass-ui 0.2.14.

- Ctrl+M lists the keys that work on the line you are on. It was `m`. Ctrl+Shift+M lists what each mode of the login screen is for.
- Every key in a field says what it did: Up, Down, Delete and the keys that select too. A typed key is heard once, whatever Orca's echo is set to, and a password says a `*` for each character.
- On a desktop that lets Orca hear the keyboard, the field you type in is a real text field to Orca, so its own echo by character, word and sentence works. A password is never handed over.
- The mark before a row is said, and shown in braille, by its letters: `ra` for the arrow right, nothing for the dash, and `la` before the name of a group. An empty row says "blank".
- Colours show as they are written. They were too light. The field you type in has a border instead of a filled block.

## 0.2.6

Built on sicompass-ui 0.2.8.

- The login screen draws only when something changed: a key, the mouse, the caret blinking, and at least once a second. In between it sleeps until input comes, so while it waits it uses next to no processor time.

## 0.2.5

Built on sicompass-ui 0.2.7.

- A reduce motion checkbox, after shoulder-surfing protection. It is shared with the app and the superkey like the other accessibility settings, and holds every animation still.

## 0.2.4

Built on sicompass-ui 0.2.5.

- A mouse and a touch screen work on the login screen. A click uses a line at once: a click on the password field starts typing there with the caret where you clicked, a click on a choice picks it, and a click on Suspend, Restart or Shut down presses it. A right click, or a click beside the list, is Escape.
- In the password field a double click signs in, as Enter does.
- The beginner's manual has a line about the mouse, in all four languages.
- A screen magnifier follows the line you are on and the caret.

## 0.2.3

Built on sicompass-ui 0.2.3.

- Tab opens the login screen's own beginner's manual, in four languages: what the password field, the user list and the session list are for, and how to leave the manual. Its first line says Tab opens it again, and it is announced as the beginner's manual mode.
- PgUp and PgDn move one screen with the cursor at the same height, and they and Home and End are spoken.
- The row you are on is marked with an outline, as in the app.

## 0.2.2

Built on sicompass-ui 0.2.2.

- The list looks like the app's: icons in the prefixes, a back arrow on the parent line, links and buttons that stand out, and a rounded border on the row you are on.
- Packages for Debian, Ubuntu, Mint, Fedora, RHEL and openSUSE: a `.deb`, an `.rpm` and an archive, built on Ubuntu 22.04 and installed in a bare system before they are published. They install the greeter and leave choosing it to you.
- The packages carry the Bootstrap Icons licence.

## 0.2.1

- The accessibility settings (screen reader, font size, colours, language) are
  shared with the session, both ways: a change made here is the session's too,
  and the other way round. They are offered on the login screen.
- The login screen speaks on first use. Orca starts in its own session, reads
  the focused row as soon as it listens, follows cursor moves, and its quitting
  by itself is logged.
- A wrong password is shown and said. The password row is a password field to
  the screen reader, and a show-password box sits under it.
- The last row is "loginsicompass version", and the window is named
  loginsicompass.
- Fixed a deadlock during login.
- The Nix build includes the locale bundles.
