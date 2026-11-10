
**Core Commands & Search**

- man *`<command>`*: Open the default manual page for a command (e.g., man grep).
- man *`<section>`* *`<command>`*: Open a specific section's manual page (e.g., man 2 open).
- man -k *`<keyword>`* or apropos *`<keyword>`*: Search all man page descriptions for a keyword.
- man -f *`<command>`* or whatis *`<command>`*: Show a one-line summary of what a command does.
- man -a *`<command>`*: Display all matching man pages sequentially across all sections.

<br>
<br>

**The 8 Standard Man Sections**

| Section | Content Type | Examples |
|:-------:|:-------------|:---------|
| 1 | User Commands (standard CLI tools) | ls, grep, mkdir |
| 2 | System Calls (kernel-level functions) | open, fork, read |
| 3 | C Library Functions (programming libraries) | printf, malloc |
| 4 | Special Files (devices in /dev) | null, zero, sdX |
| 5 | File Formats & Conventions (config files) | /etc/passwd, /etc/hosts |
| 6 | Games & entertainment | fortune, cmatrix |
| 7 | Miscellaneous (protocols, macros, overviews) | regex, man, ip |
| 8 | System Administration (root/sudo commands) | iptables, fdisk, reboot |

<br>

**Pager Navigation (Inside a Man Page)**

Man pages default to using the less terminal pager for viewing.

- Spacebar: Page down (one full screen).
- b: Page up (one full screen).
- j / Down Arrow: Scroll down one line.
- k / Up Arrow: Scroll up one line.
- g: Jump to the very beginning of the page.
- G: Jump to the very end of the page.
- /pattern: Search forward for a word or regex pattern.
- ?pattern: Search backward for a pattern.
- n: Jump to the next search match.
- N: Jump to the previous search match.
- q: Quit and exit the man page.

<br>

**Syntax Conventions**

- bold text: Type this exactly as shown.
- italic or underlined text: Replace this with an actual argument or variable (e.g., filename).
- [ option ]: Elements inside square brackets are optional.
- { choice1 | choice2 }: Braces group choices; you must choose exactly one option separated by the pipe.
- argument ...: The ellipsis indicates that you can repeat this argument multiple times.
