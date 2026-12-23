# KVMGlide downloads

KVMGlide lets one mouse and keyboard work on all your computers. Push the pointer past the edge of one screen and it glides onto the next, and the keyboard follows. What you copy on one computer you can paste on the others: text, pictures and files. It is free, with no account, ads or tracking.

Get the newest version from [Releases](https://github.com/devliquid/kvmglide-releases/releases/latest) and install it on each computer:

- **Windows:** `KVMGlide-<version>-Setup.exe`
- **Linux:** `KVMGlide-x86_64.AppImage`. Make it executable (`chmod +x`), then open it.

**What it needs**

- Windows 10 or 11, 64-bit, with Microsoft Edge WebView2, which Windows 11 and most Windows 10 PCs already have. Setup tells you when it is missing.
- Or 64-bit Linux with an X11 desktop, such as Linux Mint. Wayland is not supported yet.
- All computers on the same home network. They do not need the internet to work together.

**First time**

1. Open KVMGlide on two computers and click Connect on one of them.
2. Check that both show the same number, and say yes on both.
3. Drag the monitors in the window to match how they stand on your desk.

**Good to know**

- No computer is the main one: the mouse and keyboard of each can work on all.
- Ctrl+Alt+Home brings the pointer back. Ctrl+Alt+End locks it to one screen, for games.
- Everything between the computers is encrypted, and only computers you connected yourself can take part. Passwords that a password manager marks as private are not shared.
- On Windows it installs a background service, so it can also work on the lock screen and permission prompts. After a restart, sign in once with that computer's own keyboard.
- It looks for a new version once a day (you can turn that off) and updates when you say so. Every update is checked against its SHA-256 file.
- The files are not signed, so Windows may show a "Windows protected your PC" notice the first time.

The open-source parts it uses are listed in `LICENSES.txt`, which comes with it.

More free apps: https://games.kb3dprints.com/#apps
