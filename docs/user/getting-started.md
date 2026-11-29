# Getting started

![Main window with fixture data: tmux sidebar with badges, terminal, permission card and Claude key strip](../assets/integration.webp)

## 1. Connect to a host

On the welcome screen, select a saved host from the sidebar or use **Quick Switcher** (⌘K).

To add a host, tap **Add your first host** or **New Host** on the welcome screen, or use the **+**
in the sidebar (⌘N). Enter a name, address, port and username, then choose an authentication method.

- **SSH key** uses a key from the library. **Add or Import SSH Key** opens the library inside the
  editor and selects the key you add. For a new key, add the public key to the server before testing.
- **Password** stores the password in the Keychain.
- **Ask each time** prompts when you connect and clears the password from memory on disconnect.

Tap **Test Connection**, verify the server's fingerprint if prompted, and complete authentication.
Keyboard-interactive prompts, such as one-time codes, appear during the check. With **Attach to
tmux** on, select an existing session from the results or enter a name for a new one. Tap **Save**
after the check succeeds. Changing the server or credentials requires another check.

## 2. Keys

Open **Settings → SSH → Keys**, then tap **Add Key**. The same library is available from the host
editor and the app menu.

- **Generate ed25519 key** / **Generate ECDSA P-256 key**: created on the iPad.
- **Import from Files…** / **Paste private key…**: supported formats are
  - OpenSSH (`-----BEGIN OPENSSH PRIVATE KEY-----`), plain or passphrase-protected;
  - PKCS#1 RSA (`-----BEGIN RSA PRIVATE KEY-----`), including legacy OpenSSL `DEK-Info`
    encryption (this is the format of AWS-generated `.pem` files);
  - PKCS#8 (`PRIVATE KEY` / `ENCRYPTED PRIVATE KEY`);
  - SEC1 (`EC PRIVATE KEY`).

  Encrypted keys ask for their passphrase once; the key is then stored decrypted in the iPad's
  Keychain (this device only, available after first unlock).

Copy or share a key's public line from the list and append it to `~/.ssh/authorized_keys` on the
server:

```sh
mkdir -p ~/.ssh && chmod 700 ~/.ssh
echo '<public key line>' >> ~/.ssh/authorized_keys
chmod 600 ~/.ssh/authorized_keys
```

For a cloud instance that was created with a `.pem` key pair, importing that `.pem` is enough.

## 3. First connection: trust on first use

On the first connection to a host the app shows the server's host key fingerprint and asks
whether to trust it. Compare it with the server's own fingerprint before accepting, for example:

```sh
ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub
```

Accepted keys are remembered. If a host's key later **changes**, the connection is refused with a
separate warning, and the old entry is replaced only if you explicitly confirm (expected after a
server reinstall; otherwise treat it as a possible man-in-the-middle).

## 4. tmux

**Attach to tmux** is on by default. Shuai opens the named session or creates it if needed.
An optional **Startup command** runs when tmux creates the session. If tmux is unavailable, Shuai
opens a shell and shows a notice. You can turn off tmux per host.

- **Navigate.** Browse hosts, sessions, windows and panes in the sidebar, or jump with Quick
  Switcher (⌘K). Expand a host or session with its chevron. The sidebar remembers your choices.
- **Manage sessions.** Touch and hold a session, window or pane for its available actions. Touch and
  hold a host for **Host Details**, connection actions and AI integration.
- **Reconnect.** When a connection drops, Shuai retries and reattaches to the same tmux session.
  Output remains available while it retries. Use **Retry now** or **Cancel** in the connection
  banner. To disconnect or reconnect manually, open the terminal's status menu or use ⌘W / ⌘R.
  Loss detection can take about 45–60 seconds.

With the sidebar collapsed, the window tab strip can show the current session's windows, a session
picker and a **+** button for a new window. **Settings → Terminal → Window tabs → Automatic** hides
the strip when there is one window and one session. **Always** shows it whenever the sidebar is
collapsed or Full Screen is active and the tmux tree is available.

**Full Screen** (⌃⌘F) collapses the sidebar and hides the navigation and system bars. Open the
status handle to show the sidebar, open Quick Switcher, manage the connection or exit full screen.

## 5. Keyboard bars

Above the software keyboard there are two rows:

- **Standard row**: Esc, Ctrl, Alt (sticky: tap for the next key, double-tap to lock), Tab, arrow
  keys (auto-repeat), `/ | ~ -`.
- **Claude strip**: **Yes** sends `1`, **Always** sends `2`, **No** sends Esc, **⇧Tab** cycles
  Claude's mode, **Esc** interrupts, **^C**, **/**.
  - Yes/Always pick option 1/2 of Claude's permission dialog. In a two-option dialog option 2 is
    "No", so read the screen before tapping Always. **No** sends Esc, the dialog's own cancel, and
    can never approve anything.
  - Outside a dialog, `1` and `2` are typed into the prompt as visible text.

With a hardware keyboard attached the bar switches to a compact floating style automatically.
Settings > Keyboard > **With a hardware keyboard** can hide it (Show is the default); it is hidden
only while no software keyboard is up, so touch use keeps Esc and Ctrl. Without the bar, answer a
permission card with ⌘↩ (Allow) or ⌘⌫ (Deny); outside the AI integration `1`, `2` and Esc are
typed directly (on a keyboard without Esc use Ctrl-[, or remap Caps Lock or Globe to Escape in
iPadOS Settings).
Settings > Keyboard has **Accessory bar** (Docked above keyboard / Floating) and
**Option key sends Alt (Esc prefix)** (on by default; applies to sessions opened afterwards).

Hardware shortcuts are listed in [Keyboard shortcuts](keyboard-shortcuts.md).

## 6. Terminal

- Scroll with touch, a trackpad or a mouse wheel to review output. When tmux handles mouse input,
  it uses the server's mouse bindings. At the shell prompt, the keyboard's up and down arrow keys
  still navigate command history.
- Pinch or use ⌘+ / ⌘− to zoom. **Settings → Terminal** sets the default font size and the theme
  for the terminal and the app. The themes are Ristretto (default), Dark and Light.
- The terminal supports inline input methods such as Chinese pinyin, CJK and emoji, mouse reporting
  and bracketed paste.
- OSC 52 clipboard writes from the server ask for permission. OSC 9/777 notifications appear as
  in-app banners.

## Next

- [Claude Code integration](claude-integration.md): badges, permission cards, Codex.
- [Notifications](notifications.md): background push through ntfy.
- [Privacy & security](privacy-security.md).
